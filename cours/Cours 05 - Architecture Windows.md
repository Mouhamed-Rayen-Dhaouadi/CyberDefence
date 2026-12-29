# Cours 5 : l'architecture de Windows

Ici commence le **chapitre 2**. Son fil conducteur : **comprendre** Windows, le **protéger**, puis le **surveiller**.

## 1. Pourquoi étudier Windows ?
Il est **très utilisé en entreprise** : il gère les utilisateurs, les applications, les ressources et l'accès aux données. C'est donc une **cible privilégiée** des attaques.

## 2. Les deux modes ⭐
| | **User Mode** (utilisateur) | **Kernel Mode** (noyau) |
|---|---|---|
| **Qui y travaille ?** | Les applications : Word, Chrome | Le noyau, les pilotes, la gestion de la mémoire |
| **Droits** | **Limités** | **Très élevés** |
| **En cas de plantage** (mon ajout) | En général, **l'application** se ferme | **Tout Windows** peut s'arrêter (écran bleu) |

👉 L'image : un **restaurant**. Les clients restent en salle (User Mode). Seuls les cuisiniers entrent en cuisine (Kernel Mode). Le client passe par le **serveur** : c'est l'**appel système** (*system call*).

**Exemple : tu ouvres un fichier avec Word**
```
1. USER MODE      →  2. APPEL SYSTÈME  →  3. KERNEL MODE   →  4. RÉSULTAT
Word demande         la demande est       Windows traite      Word affiche
le fichier           transmise            la demande          le fichier
```

**Pourquoi séparer ? 3 raisons ⭐ :**
1. **Contrôler l'accès** aux ressources.
2. **Renforcer la sécurité**.
3. **Améliorer la stabilité**.

## 3. Les composants
### a) Le noyau (*kernel*)
C'est le **cœur** de Windows. Ses 4 fonctions :
| Il gère… | C'est-à-dire |
|---|---|
| **Les processus** | Il partage le processeur entre les programmes |
| **La mémoire** | Il la donne et la protège |
| **Les interruptions** | Il réagit au matériel (une touche appuyée) |
| **Les ressources** | Il coordonne l'accès au système et au matériel |

⚠️ Une faille à ce niveau est **très grave** : l'attaquant peut compromettre le système **en profondeur**.

### b) Les pilotes (*drivers*)
Ce sont des logiciels qui permettent à Windows de **parler au matériel** : carte réseau, disque, imprimante, carte graphique.
👉 L'image : un **traducteur** entre Windows et l'appareil. On les met à jour dans le **Gestionnaire de périphériques**.

### c) Les services système
Ce sont des programmes qui tournent **en arrière-plan** (sans fenêtre).
| Service | Rôle |
|---|---|
| **Windows Update** | Installer les mises à jour |
| **Windows Event Log** | Enregistrer les événements |
| **DHCP Client** | Aider à obtenir une adresse IP |
| **Windows Defender** | Protéger contre les menaces |

## 4. Les 4 couches ensemble ⭐
**Exemple : tu ouvres une page Web**
```
1. APPLICATION        Le navigateur demande la page
        ↓
2. API ET SERVICES    Ils transmettent la demande
        ↓
3. NOYAU ET PILOTES   Ils coordonnent l'échange avec le matériel
        ↓
4. MATÉRIEL           La carte réseau envoie et reçoit les données
```
**API Windows** = les fonctions que Windows met à la disposition des applications.

## 5. Le lien avec la sécurité ⭐
| Composant | Risque |
|---|---|
| **Noyau** | Une vulnérabilité donne un contrôle profond |
| **Pilotes** | Un pilote ancien ou vulnérable |
| **Services** | Une mauvaise configuration, un accès non autorisé |

**Les 3 protections :** mettre à jour, configurer correctement, **désactiver ce qui est inutile**.

**Les 5 mécanismes à connaître :**
| Mécanisme | But |
|---|---|
| **Isolation des processus** | Une application ne touche pas aux autres sans autorisation |
| **Contrôle des privilèges** | Limiter les droits des utilisateurs et des programmes |
| **Protection du noyau** | Réduire les risques liés aux pilotes |
| **Surveillance** | Utiliser les journaux |
| **Réduction de la surface d'attaque** | Moins de points d'entrée pour l'attaquant |

## 6. Les pièges d'examen ⚠️
| Ne confonds pas | La différence |
|---|---|
| **Noyau** et **pilote** | Gère tout le système / fait fonctionner **un appareil** |
| **Pilote** et **service** | Parle au **matériel** / fournit une **fonction en arrière-plan** |
| **User Mode** et **compte utilisateur** | Une zone d'exécution / une identité |

⚠️ Même lancé par un **administrateur**, Word reste en **User Mode**.

> **💡 À comprendre**
>
> - Des attaquants installent parfois un **pilote légitime mais vulnérable** pour atteindre le noyau et arrêter l'antivirus. Cette technique s'appelle **BYOVD** (*Bring Your Own Vulnerable Driver*).
> - C'est une **élévation de privilèges** (cours 1) : passer d'une zone limitée à une zone très puissante.

## ✅ À retenir
1. **User Mode** = applications, droits limités. **Kernel Mode** = noyau et pilotes, droits élevés.
2. Ils communiquent par des **appels système**.
3. Le noyau gère les processus, la mémoire, les interruptions et les ressources.
4. Application → API et services → noyau et pilotes → matériel.
5. Protéger = mettre à jour, bien configurer, désactiver l'inutile.

## 🧠 Petit test
1. Chrome plante, mais Windows continue de fonctionner. Pourquoi ?
2. Ton imprimante n'est pas reconnue. Quel composant vérifier en premier ?
3. Comment Word demande-t-il au noyau de lire un fichier ?
4. Pourquoi une faille du noyau est-elle plus grave qu'une faille dans une application ?
5. Pourquoi désactiver un service inutile ?

<details><summary>Réponses</summary>

1. Chrome tourne en **User Mode**, séparé du noyau.
2. Le **pilote** de l'imprimante.
3. Par un **appel système**.
4. Le noyau a des **privilèges très élevés** : l'attaquant peut contrôler tout le système.
5. Pour **réduire la surface d'attaque** : un service arrêté offre un point d'entrée en moins.
</details>
