# Cours 15 : les comptes, SSH et le pare-feu

## 1. La commande `id` ⭐
Elle affiche **ton identité** et **tes groupes** :
```
uid=1000(kali) gid=1000(kali) groups=1000(kali),4(adm),27(sudo),136(wireshark)...
```
| Élément | Sens |
|---|---|
| **uid** | Numéro de l'**utilisateur** |
| **gid** | Numéro de son groupe **principal** |
| **adm** | Accès à certains **journaux** |
| **sudo** ⭐ | Peut lancer des commandes **administrateur** |
| **plugdev** | Accès à certains périphériques amovibles |
| **wireshark** | Peut éventuellement **capturer** le trafic réseau |

👉 **root** a toujours l'**uid 0** (mon ajout). Un autre compte avec l'uid 0 est très suspect.

## 2. root et sudo ⭐⭐
| | **root** | **sudo** |
|---|---|---|
| **C'est quoi ?** | Le **compte** administrateur | Une **commande** |
| **Rôle** | Il a presque tous les droits | Exécuter une commande avec les droits d'un autre compte, en général root |

👉 L'image : root a le **passe-partout**. sudo te le **prête** pour une tâche.

**L'exemple du cours :** `sudo su -` ouvre une session root. L'invite passe de `$` (utilisateur) à **`#`** (root).

**Les risques :** trop de droits sudo, commandes non autorisées, compte privilégié piraté.

## 3. Voir les ports ouverts ⭐
```bash
sudo ss -tulpn
```
| Lettre | Sens |
|---|---|
| **t** / **u** | TCP / UDP |
| **l** | Ports **en écoute** (*listening*) |
| **p** | Le **programme** qui utilise le port |
| **n** | Afficher les **numéros** |

**Lire l'adresse :** `0.0.0.0:631` = écoute sur **toutes** les interfaces, donc peut être visible du réseau. `127.0.0.1` = seulement **cette machine** (mon ajout).

## 4. La surface d'attaque ⭐
C'est l'**ensemble des points** qu'un attaquant peut exploiter.

👉 L'image : toutes les **portes et fenêtres** d'une maison.

**Les 6 composantes :** comptes trop puissants, services exposés, logiciels vulnérables, mauvaises permissions, processus et tâches automatiques, configuration faible.

## 5. PAM : les règles d'authentification ⭐
**PAM** (*Pluggable Authentication Modules*) = des **modules** qui appliquent les règles de connexion.

| Composant | Rôle |
|---|---|
| **pam_pwquality** | Vérifie la **qualité** du mot de passe |
| **pam_faillock** | **Verrouille** le compte après plusieurs échecs, selon la configuration |
| **/etc/pam.d/** | Dossier de configuration |

## 6. SSH : l'accès à distance ⭐⭐
**SSH** permet d'administrer un serveur à distance, avec une communication **chiffrée** (port 22).

**Les risques :** force brute, mots de passe faibles, accès direct à root, comptes inutilisés, configuration trop ouverte.

**Le fichier `/etc/ssh/sshd_config` du cours :**
| Réglage | Sens |
|---|---|
| `Port 22` | Port utilisé |
| `PermitRootLogin no` ⭐ | root **ne peut pas** se connecter directement |
| `PasswordAuthentication yes` | Mot de passe accepté |
| `PubkeyAuthentication yes` | **Clé publique** acceptée |
| `MaxAuthTries 3` | 3 essais au maximum par connexion |
| `PermitEmptyPasswords no` | Mots de passe vides interdits |

👉 Plus sûr : utiliser les **clés** et mettre `PasswordAuthentication no` (mon ajout). Teste d'abord ta clé, sinon tu peux perdre l'accès.

⚠️ Une ligne qui commence par `#` est un **commentaire** : elle n'est pas appliquée.

## 7. Lire les logs SSH ⭐⭐
```bash
sudo grep "ssh" /var/log/auth.log | tail -n 5
```
| Message | Sens |
|---|---|
| **Failed password** | Connexion **échouée** |
| **Accepted password** | Réussie par **mot de passe** |
| **Accepted publickey** | Réussie par **clé** |
| **Invalid user** | L'utilisateur **n'existe pas** |
| **session opened** | Session **ouverte** |

**L'enquête du cours :** la même IP `192.168.1.55` échoue avec `admin`, réussit avec `alice`, puis essaie `testuser`.
👉 Une seule IP teste **plusieurs comptes** : c'est à vérifier. Alice a peut-être perdu son mot de passe.

## 8. Le pare-feu UFW ⭐
Un **pare-feu** contrôle les communications selon des **règles**. **UFW** (*Uncomplicated Firewall*) simplifie sa gestion.
```
sudo ufw status
22         DENY    Anywhere     → SSH bloqué
80/tcp     ALLOW   Anywhere     → HTTP autorisé
443/udp    DENY    Anywhere     → 443 bloqué en UDP
```
⚠️ Le piège : `443/udp DENY` ne parle pas de **443/tcp**, utilisé par le HTTPS classique.

**Commandes utiles (mon ajout) :**
```bash
sudo ufw allow 22/tcp
sudo ufw enable
```
⚠️ À distance, autorise SSH **avant** d'activer UFW, sinon tu te bloques toi-même.

## 9. Lynis : l'audit ⭐
**Lynis** examine la configuration de Linux et donne des **avertissements** et des **suggestions** : authentification, services, durcissement (renforcement de la sécurité).

⚠️ Lynis **ne prouve pas** que le système est sécurisé. Il faut interpréter ses résultats selon le contexte.

## 10. Les pièges d'examen ⚠️
| Ne confonds pas | La différence |
|---|---|
| **root** et **sudo** | Un compte / une commande |
| **pam_pwquality** et **pam_faillock** | Qualité / verrouillage |
| **Failed password** et **Invalid user** | Échec de connexion / compte inexistant |
| **UFW** et **Lynis** | **Bloque** / **conseille** |
| **ssh** et **sshd** | Client / serveur (*daemon* = service) |

> **💡 À comprendre**
>
> - **Failed password** joue le rôle du **4625**, et **Accepted password** celui du **4624** (cours 11). La méthode d'enquête est la même sur les deux systèmes.
> - Ces outils se complètent, c'est la **défense en profondeur** : UFW limite l'accès, SSH refuse root, PAM verrouille, et les logs gardent la trace.

## ✅ À retenir
1. `id` = identité et groupes. Le groupe `sudo` est sensible.
2. `ss -tulpn` = ports en écoute et programmes.
3. SSH : `PermitRootLogin no`, et des clés si possible.
4. `/var/log/auth.log` = connexions.
5. UFW filtre, PAM contrôle l'authentification, Lynis audite.

## 🧠 Petit test
1. Quel réglage empêche root de se connecter directement en SSH ?
2. Tu vois 300 « Failed password », puis « Accepted password » depuis la même IP. Que conclure ?
3. Quel module PAM bloque un compte après plusieurs échecs ?
4. Un programme inconnu écoute sur `0.0.0.0:4444`. Quelle commande le montre, et pourquoi s'inquiéter ?
5. Lynis ne donne aucun avertissement. Le serveur est-il sûr ?

<details><summary>Réponses</summary>

1. `PermitRootLogin no`.
2. Une **force brute probablement réussie** : il faut enquêter vite.
3. **pam_faillock**.
4. `sudo ss -tulpn`. Il écoute sur **toutes** les interfaces : ce peut être une porte dérobée (accès caché).
5. **Pas forcément** : Lynis aide, mais ne prouve pas la sécurité.
</details>
