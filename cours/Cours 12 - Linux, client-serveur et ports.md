# Cours 12 : Linux, client/serveur et ports

Ici commence le **chapitre 3**. Il suit la même logique que Windows : comprendre, protéger, surveiller.

## 1. Linux en entreprise
**Linux** est un système d'exploitation **libre** et **open source** (son code est public).

On le trouve sur les serveurs Web, les bases de données, le Cloud et les plateformes de cybersécurité.

**Une distribution** = une version de Linux prête à utiliser. **Dans un SOC ⭐ :**
| Distribution | Usage |
|---|---|
| **Ubuntu Server** | **Héberger** les outils de sécurité |
| **Kali Linux** | **Tester** la sécurité et chercher des failles |
| **Security Onion** | **Surveiller** le réseau et détecter les menaces |

## 2. L'architecture client/serveur ⭐
| | **Client** | **Serveur** |
|---|---|---|
| **Rôle** | **Demande** un service | **Traite** la demande et répond |
| **Exemple** | Ton navigateur | Le serveur d'un site Web |

👉 L'image : au restaurant, le client **commande** et la cuisine **prépare** le plat.
```
CLIENT  ── requête  (Request)  ──→  SERVEUR
        ←── réponse (Response) ───
```
**À retenir :**
- **Centralisation** : les données sont gérées sur le serveur.
- **Partage** : plusieurs clients utilisent le serveur **en même temps**.
- **Sécurité** : le serveur gère l'**authentification**, le **contrôle d'accès** et la protection des ressources.

⚠️ Le point faible : si le serveur tombe ou est piraté, **tous les clients** sont touchés.

## 3. Les ports ⭐
Un **port** est un **numéro de 0 à 65535**. Il permet à **plusieurs applications** d'utiliser la **même adresse IP**, avec TCP ou UDP.

👉 L'image : l'adresse IP est l'**adresse de l'immeuble**, le port est le **numéro de l'appartement**.

**TCP et UDP** (mon ajout) : TCP **vérifie** que les données arrivent, UDP est **plus rapide**, mais sans vérification.

**L'exemple du cours :**
```
Client, port 52913  ──→  Serveur, port 80
(port temporaire)        (port connu du service Web)
```

## 4. Les ports à connaître ⭐⭐
| Port | Service | Rôle |
|---|---|---|
| **20 / 21** | FTP | Transfert de fichiers |
| **22** | SSH | Connexion à distance **sécurisée** |
| **23** | Telnet | Connexion à distance **non sécurisée** |
| **25** | SMTP | **Envoyer** des e-mails |
| **53** | DNS | Nom de domaine → adresse IP |
| **67 / 68** | DHCP | Donner une adresse IP automatiquement |
| **80** | HTTP | Web **non chiffré** |
| **110** | POP3 | **Recevoir** des e-mails |
| **123** | NTP | Synchroniser l'**heure** |
| **143** | IMAP | **Consulter** ses e-mails sur le serveur |
| **161 / 162** | SNMP | Superviser les équipements réseau |
| **389** | LDAP | Service d'annuaire |
| **443** | HTTPS | Web **chiffré** (TLS) |

**Pour les retenir, par groupes :**
- **À distance** : 22 (sécurisé), 23 (dangereux).
- **Web** : 80 (non chiffré), 443 (chiffré).
- **E-mail** : 25 envoie, 110 reçoit, 143 consulte.
- **Réseau** : 53 noms, 67/68 adresses, 123 heure, 161/162 supervision.

👉 **Dans un SOC**, surveiller les ports aide à trouver des **services exposés** et des **connexions inhabituelles**.

## 5. Le rôle de Linux dans un SOC
Linux est à la fois le système des **serveurs de sécurité** et l'outil de travail des **analystes**.

| Rôle | Exemple |
|---|---|
| **Surveillance réseau** | Analyser le trafic |
| **Analyse des logs** | Lire les événements |
| **Détection d'intrusion** | Trouver une activité malveillante |
| **Investigation** | Examiner fichiers, processus, connexions |
| **Réponse** | Isoler et traiter la menace |
| **Automatisation** | Écrire des scripts |

## 6. L'architecture de Linux ⭐
```
USER SPACE      Applications, Shell, services
     ↕  appels système (System Calls)
KERNEL SPACE    Noyau, mémoire, processus, pilotes
     ↕
HARDWARE        Processeur, RAM, disque, réseau
```
👉 C'est la même idée que Windows (cours 5) : **User Space ≈ User Mode**, **Kernel Space ≈ Kernel Mode**.

**Les 6 fonctions du noyau ⭐ :** il gère les **processus**, la **mémoire**, les **fichiers**, les **périphériques**, les **utilisateurs et permissions**, et le **réseau**.

⚠️ Une faille du noyau peut permettre une **élévation de privilèges** ou une compromission profonde.

## 7. Les pièges d'examen ⚠️
| Ne confonds pas | La différence |
|---|---|
| **SSH** et **Telnet** | Chiffré / tout passe **en clair**, même le mot de passe |
| **HTTP** et **HTTPS** | Port 80 non chiffré / port 443 chiffré |
| **SMTP** et **POP3/IMAP** | Envoyer / recevoir ou consulter |
| **POP3** et **IMAP** | En général, télécharge les e-mails / les laisse sur le serveur |
| **DNS** et **DHCP** | Traduit un **nom** / donne une **adresse** |

> **💡 À comprendre**
>
> - **Un numéro de port n'est pas une preuve.** Un malware peut utiliser le port 443 pour ressembler à du Web normal. Le SOC regarde aussi **quel programme** communique et **avec qui**.
> - **NTP (123) paraît secondaire, mais il est essentiel** : sans la même heure partout, la chronologie d'une attaque est fausse (cours 11).

## ✅ À retenir
1. Ubuntu Server héberge, Kali teste, Security Onion surveille.
2. Client = demande. Serveur = répond.
3. Port = numéro de 0 à 65535 qui identifie un service.
4. 22 SSH, 23 Telnet, 53 DNS, 80 HTTP, 443 HTTPS.
5. User Space → appels système → Kernel Space → matériel.

## 🧠 Petit test
1. Le port 23 est ouvert sur un serveur. Quel est le problème, et par quoi le remplacer ?
2. Un serveur Web et un serveur SSH tournent sur la même machine. Comment le client choisit-il le bon ?
3. Tu tapes `esprit.tn` dans ton navigateur. Quel service trouve l'adresse IP, et sur quel port ?
4. Quelle distribution choisir pour surveiller le trafic d'un réseau ?
5. Comment une application Linux demande-t-elle au noyau d'ouvrir un fichier ?

<details><summary>Réponses</summary>

1. **Telnet** envoie tout en clair. On le remplace par **SSH** (port 22).
2. Grâce au **port** : 80 ou 443 pour le Web, 22 pour SSH.
3. Le **DNS**, port **53**.
4. **Security Onion**.
5. Par un **appel système** (*System Call*).
</details>
