# Cours 16 : les journaux et la persistance sous Linux

## 1. Un log, c'est quoi ? ⭐
Un **log** (journal) est un enregistrement **chronologique** des événements du système, d'une application ou d'un service.

👉 L'image : le **carnet de bord** d'un bateau.

**On y trouve :** connexions réussies ou échouées, déconnexions, démarrages et arrêts de services, erreurs, changements de configuration, événements réseau.

**Le monitoring** = surveiller en permanence les services et les logs pour détecter les **anomalies**.

## 2. Les 4 sources de journaux ⭐
| Source | Contenu |
|---|---|
| **Authentification** | SSH, sudo, échecs de connexion |
| **Système** | Démarrage, services, erreurs |
| **Applicatifs** | Serveurs Web, applications |
| **Audit** | Accès aux fichiers, commandes, opérations sensibles, **selon les règles configurées** |

## 3. Les fichiers de `/var/log/` ⭐⭐
| Fichier | Contenu |
|---|---|
| `syslog` | Événements **généraux** (Debian/Ubuntu) |
| `auth.log` | **Authentification** (Debian/Ubuntu) |
| `kern.log` | **Noyau** |
| `dmesg` | Démarrage et **matériel** |
| `apache2/` | Serveur **Web** Apache |
| `ufw.log` | **Pare-feu**, si sa journalisation est activée |

Sur Red Hat et Fedora, `auth.log` s'appelle `secure` (mon ajout).

## 4. Lire une ligne de log ⭐⭐
```
Nov 9 09:17:24   soc    sshd[2854]:     Failed password for invalid user admin from 192.168.1.55
horodatage       hôte   service[PID]    message
```
| Champ | Question |
|---|---|
| **Horodatage** | **Quand ?** |
| **Hôte** | Sur **quelle machine ?** |
| **Service** et **PID** | **Quel programme ?** |
| **Message** | **Que s'est-il passé ?** |

**L'exemple avec sudo :**
```
sudo[2862]: alice : ... USER=root ; COMMAND=/bin/systemctl restart apache2
```
👉 `alice` a redémarré Apache avec les droits **root**. Le log dit **qui** a fait **quoi**.

**Filtrer les connexions SSH :**
```bash
cat /var/log/auth.log | grep "sshd" | grep -E 'Accepted|Failed'
```
Dans la capture du cours, l'IP `10.14.94.82` échoue avec `root`, `admin` et `support` en moins d'une minute : c'est une **force brute** probable.

## 5. Les 8 niveaux de gravité ⭐⭐
| N° | Nom | Sens |
|---|---|---|
| **0** | Emergency | Système **inutilisable** |
| **1** | Alert | Agir **immédiatement** |
| **2** | Critical | Erreur critique |
| **3** | Error | Erreur de fonctionnement |
| **4** | Warning | Problème **possible** |
| **5** | Notice | Normal, mais important |
| **6** | Informational | Activité normale |
| **7** | Debug | Détails techniques |

⚠️ Le piège : plus le numéro est **petit**, plus c'est **grave**.

```bash
journalctl -p err        # niveau 3 et plus grave (0 à 3)
journalctl -p warning    # niveau 4 et plus grave (0 à 4)
```
**journalctl** lit les journaux de **systemd**.

👉 Un événement **peu grave** peut être suspect s'il est lié à d'autres. C'est le travail du **SIEM** : centraliser et **corréler** (relier) les logs.

## 6. Surveiller les services ⭐
On vérifie leur **état**, leur **disponibilité**, leurs **ressources**, leur **démarrage** et la présence de services **inconnus**.

**L'enquête du cours :**
```
systemctl list-units --type=service --state=running
   ssh.service        active running
   backdoor.service   active running      ← inconnu !

systemctl status backdoor.service
   Loaded: /etc/systemd/system/backdoor.service; enabled
   ExecStart=/usr/bin/.badproc
```
| Indice | Pourquoi |
|---|---|
| Nom **inconnu** | Ce n'est pas un service standard |
| **enabled** | Il revient à **chaque démarrage** |
| `/usr/bin/.badproc` | Le **point** au début du nom **cache** le fichier |

📌 La diapo parle d'un « répertoire caché ». En fait, c'est le **fichier** qui est caché : `/usr/bin` est un dossier normal. Pour voir les fichiers cachés : `ls -a`.

## 7. La persistance avec Cron ⭐⭐
**La persistance** = garder l'accès au système **après** le piratage.

**Cron** exécute des tâches **automatiquement**. C'est utile pour les sauvegardes, mais un attaquant peut le détourner.

**Le format :**
```
*  *  *  *  *   commande
│  │  │  │  └── jour de la semaine
│  │  │  └───── mois
│  │  └──────── jour du mois
│  └─────────── heure
└────────────── minute
```

**L'exemple du cours (`crontab -l`) :**
| Ligne | Sens | Avis |
|---|---|---|
| `0 2 * * * /usr/bin/backup.sh` | Tous les jours à **2 h 00** | ✅ Sauvegarde légitime |
| `*/5 * * * * /tmp/update.sh` | Toutes les **5 minutes** | 🚨 Suspect |

👉 Trois indices : dossier **`/tmp`**, exécution **très fréquente**, nom **rassurant** (« update »).

**Les vérifications :**
```bash
crontab -l          # tâches de l'utilisateur actuel
ls -l /etc/cron*    # tâches du système
```
⚠️ `crontab -l` montre seulement **tes** tâches. Pour un autre compte : `sudo crontab -u alice -l` (mon ajout).

## 8. Les pièges d'examen ⚠️
| Ne confonds pas | La différence |
|---|---|
| **Niveau 0** et **niveau 7** | Le plus grave / le moins grave |
| **auth.log** et **syslog** | Connexions / événements généraux |
| **running** et **enabled** | Tourne maintenant / démarre avec le PC |
| `*/5 * * * *` et `5 * * * *` | Toutes les 5 minutes / à la minute 5 de chaque heure |
| **Cron** et **service** | Tâche à une heure précise / programme en arrière-plan |

> **💡 À comprendre**
>
> - Les deux persistances du cours ont un équivalent Windows : **Cron ↔ tâche planifiée**, **service systemd ↔ service Windows** (cours 6). Les clés **Run** du registre (cours 8) ont le même but.
> - Un attaquant root peut **modifier** les logs locaux. Une copie dans le SIEM permet de comparer.

## ✅ À retenir
1. Les logs sont en général dans `/var/log/`.
2. Une ligne = quand, où, quel programme, quoi.
3. 8 niveaux : 0 = le plus grave, 7 = le moins grave.
4. Service inconnu + `enabled` = persistance possible.
5. Script dans `/tmp` lancé par Cron = à vérifier.

## 🧠 Petit test
1. Quel fichier ouvrir pour chercher des échecs SSH sur Ubuntu ?
2. Un log de niveau 2 et un log de niveau 5 : lequel traiter d'abord ?
3. Que veut dire `30 1 * * * /home/ali/script.sh` ?
4. Que montre `journalctl -p err` ?
5. Un service suspect est `disabled`, mais `running`. Que se passe-t-il après un redémarrage ?

<details><summary>Réponses</summary>

1. `/var/log/auth.log`.
2. Le niveau **2** (Critical).
3. Lancer le script tous les jours à **1 h 30**.
4. Les niveaux **0 à 3** : les erreurs et plus grave.
5. En principe, il **ne redémarre pas** seul. Mais autre chose peut le relancer, comme une tâche Cron : il faut vérifier.
</details>
