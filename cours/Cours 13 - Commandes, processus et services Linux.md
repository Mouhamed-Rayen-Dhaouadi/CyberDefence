# Cours 13 : commandes, processus et services Linux

## 1. Le Shell et le terminal ⭐
| Mot | Définition |
|---|---|
| **Terminal** | La **fenêtre** où tu écris tes commandes |
| **Shell** | Le programme qui **interprète** (comprend) la commande et la fait exécuter |

👉 L'image : le terminal est le **téléphone**, le Shell est l'**interprète** qui traduit pour le noyau.
```
Toi → Terminal → Shell (ex. bash) → Noyau → Matériel
```

## 2. Les commandes de base ⭐
| Commande | Rôle |
|---|---|
| `pwd` | Afficher le **dossier actuel** |
| `whoami` | Afficher **mon** utilisateur |
| `who` | Afficher **tous** les utilisateurs connectés |
| `date` | Afficher la date et l'heure |
| `uname` | Afficher les infos du système (`uname -a` = tout) |
| `man` | Afficher le **manuel** d'une commande |
| `sudo` | Exécuter avec les droits **administrateur** |
| `clear` | Effacer l'écran |
| `exit` | Quitter la session |

## 3. Les commandes de fichiers ⭐
| Commande | Rôle |
|---|---|
| `ls` | **Lister** le contenu (`ls -l` = avec détails) |
| `cd` | **Changer** de dossier |
| `mkdir` | Créer un **dossier** |
| `touch` | Créer un **fichier vide** |
| `cat` | Afficher **tout** le fichier |
| `head` / `tail` | Afficher le **début** / la **fin** (10 lignes par défaut) |
| `cp` | **Copier** |
| `mv` | **Déplacer** ou **renommer** |
| `rm` | **Supprimer** |

⚠️ `rm` ne passe pas par une corbeille : le fichier est difficile à récupérer.

**L'exemple du cours, avec le tube `|` :**
```bash
ls -l Documents/ | grep OS
```
👉 Le tube `|` envoie le résultat de `ls` à `grep`, qui garde seulement les lignes contenant « OS ».

**Pourquoi les fichiers texte comptent dans un SOC ⭐ :** ils servent à lire les **logs**, vérifier les **configurations**, chercher des **IOC** (traces d'attaque : IP, domaines) et **automatiser** avec des scripts Bash.

## 4. Les processus ⭐
Un **processus** est un programme **en cours d'exécution**. Il possède :
- un **PID** : son numéro unique à un instant donné ;
- un **PPID** : le numéro de son **parent** ;
- un **propriétaire** (l'utilisateur) ;
- de la mémoire et du processeur (CPU) ;
- un **état**.

**Lire `ps aux` :**
```
USER   PID  %CPU  %MEM  ...  STAT  ...  COMMAND
root     1   0.0   0.3  ...  Ss    ...  /sbin/init
```
| Colonne | Sens |
|---|---|
| **USER** | Qui l'a lancé |
| **PID** | Son numéro |
| **%CPU / %MEM** | Processeur et mémoire utilisés |
| **STAT** | Son état : `R` actif, `S` en attente, `Z` zombie (mon ajout) |
| **COMMAND** | La commande lancée |

👉 Le **PID 1** est le premier processus lancé par le noyau (souvent **systemd**). Les noms entre `[ ]` sont en général des tâches du **noyau** (mon ajout).

## 5. Parent et enfant ⭐
```
bash      PID 1000            ← parent
 └─ python3   PID 1200, PPID 1000   ← enfant
```
Pour voir ce lien :
```bash
ps -eo pid,ppid,comm
```
👉 En enquête, cela répond à : **« Qui a lancé ce programme ? »**

## 6. Les comportements suspects ⭐⭐
| Signe | Pourquoi c'est suspect |
|---|---|
| Programme inconnu dans **`/tmp`** | Tout le monde peut y écrire |
| Processus **root** sans raison | Il a tous les droits |
| **CPU ou mémoire** anormaux | Minage de cryptomonnaie possible |
| **Parent inattendu** | Un serveur Web qui lance un Shell, par exemple |
| **Service de sécurité arrêté** | L'attaquant veut se cacher |

⚠️ Inhabituel **ne veut pas dire** piraté : c'est un signal à vérifier.

## 7. Les services ⭐⭐
Un **service** tourne en arrière-plan. **systemd** gère les services sur beaucoup de distributions, et **`systemctl`** est la commande pour lui parler.

| Commande | Effet |
|---|---|
| `systemctl status ssh` | Voir l'**état** |
| `systemctl start ssh` | Démarrer **maintenant** |
| `systemctl stop ssh` | Arrêter **maintenant** |
| `systemctl restart ssh` | Redémarrer |
| `systemctl enable ssh` | Lancer **à chaque démarrage** du PC |
| `systemctl disable ssh` | Ne plus lancer au démarrage |
| `systemctl list-units --type=service` | Lister les services chargés |
| `systemctl --failed` | Voir les services **en échec** |

## 8. Les pièges d'examen ⚠️
| Ne confonds pas | La différence |
|---|---|
| **start** et **enable** | Maintenant / au prochain démarrage |
| **stop** et **disable** | Arrêter maintenant / ne plus lancer au démarrage |
| **ps aux** et **top** | Une **photo** / une **vidéo** en temps réel |
| **PID** et **PPID** | Son numéro / celui de son parent |
| **whoami** et **who** | Moi / tous les connectés |
| **Terminal** et **Shell** | La fenêtre / l'interprète |

> **💡 À comprendre**
>
> - `systemctl enable` est aussi une technique de **persistance** : un malware installé comme service revient à chaque démarrage. C'est l'équivalent Linux de l'événement **4697** (cours 11).
> - La logique parent/enfant est la même que sous Windows (cours 6) : seul l'outil change, `ps` au lieu du **4688** ou de Sysmon 1.

## ✅ À retenir
1. Terminal = fenêtre. Shell = interprète.
2. `ps aux` = photo des processus, `top` = temps réel.
3. Le PPID montre **qui a lancé** le processus.
4. `start` = maintenant, `enable` = au démarrage.
5. Un programme inconnu dans `/tmp` est à vérifier.

## 🧠 Petit test
1. Tu veux voir les dernières lignes d'un gros fichier de logs. Quelle commande ?
2. Tu fais `systemctl start ssh`, puis tu redémarres le PC. SSH est-il forcément lancé ?
3. Un processus a le PID 2500 et le PPID 900. Quel numéro chercher pour savoir qui l'a lancé ?
4. Le serveur Web `apache2` a lancé `bash`. Est-ce normal ?
5. Comment renommer `a.txt` en `b.txt` ?

<details><summary>Réponses</summary>

1. `tail fichier`.
2. **Non** : il faut aussi `systemctl enable ssh`, s'il n'est pas déjà activé.
3. Le PID **900**.
4. C'est **suspect** (parent inattendu) : peut-être une faille Web exploitée. Il faut vérifier.
5. `mv a.txt b.txt`.
</details>
