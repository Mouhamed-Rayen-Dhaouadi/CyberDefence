# Cours 9 : les comptes et Active Directory

## 1. Les 4 idées de base
| Idée | Question |
|---|---|
| **Identité** | **Qui** es-tu ? (le SID) |
| **Comptes et privilèges** | **Que** peux-tu faire ? |
| **Contrôle d'accès** | Peux-tu ouvrir **cette ressource** ? (les ACL du cours 7) |
| **Moindre privilège** | As-tu **seulement** les droits nécessaires ? |

## 2. Le SID ⭐
**SID** (*Security Identifier*) = l'**identifiant unique** d'un utilisateur ou d'un groupe.

👉 L'image : ton **numéro de carte d'identité**. Deux personnes peuvent avoir le même nom, mais pas le même numéro.

Pour voir ton SID (cette commande lit seulement) :
```powershell
whoami /user
```
Exemple : `S-1-5-21-…-1001`

⚠️ **Piège classique :** Windows donne les droits au **SID**, pas au nom. Si tu supprimes le compte `Sami` puis le recrées, il reçoit généralement un **nouveau SID** et perd ses anciens accès.

## 3. Les 3 types de comptes ⭐
| Compte | Ce qu'il peut faire |
|---|---|
| **Standard** | Utiliser les applications et les ressources autorisées |
| **Administrateur** | Modifier le système et les paramètres protégés |
| **SYSTEM** | Faire tourner les fonctions **internes de Windows**, avec des droits **très élevés** |

👉 L'image, dans un immeuble : standard = un **locataire**, administrateur = le **gérant**, SYSTEM = la **machinerie** de l'immeuble.

⚠️ Aucune personne ne se connecte normalement avec SYSTEM : c'est un compte pour Windows et ses services.

## 4. Le moindre privilège ⭐
**Donner à chaque utilisateur ou processus uniquement les droits nécessaires à son travail.**

**Pourquoi ? 4 raisons :**
1. Réduire les dégâts si un compte est **piraté**.
2. Limiter les **modifications non autorisées**.
3. Réduire le risque d'**élévation de privilèges**.
4. Protéger les **données sensibles**.

## 5. Compte local ou compte de domaine ⭐
| | **Compte local** | **Compte de domaine** |
|---|---|---|
| **Géré par** | **Un seul** ordinateur | **Active Directory**, au même endroit pour tous |
| **Adapté à** | Un poste individuel | Une entreprise |
| **Pour 200 PC** | À gérer PC par PC | Un seul endroit |

## 6. Domaine et Active Directory ⭐
| Mot | Sens |
|---|---|
| **Domaine** | Un environnement où comptes, PC et règles sont **centralisés** |
| **Contrôleur de domaine (DC)** | Le **serveur** qui vérifie l'identité et applique les règles |
| **AD DS** | Le **service d'annuaire** de Microsoft (*Active Directory Domain Services*) |
| **GPO** (*Group Policy Object*) | Une **règle** appliquée à beaucoup de PC ou d'utilisateurs |

👉 L'image, dans une école : domaine = l'**école**, AD = le **registre des élèves**, DC = le **bureau** qui vérifie les cartes, GPO = le **règlement intérieur**.

**Comment ça marche :**
```
1. L'employé tape son nom et son mot de passe
2. Le contrôleur de domaine vérifie son identité   → AUTHENTIFICATION
3. L'employé ouvre les ressources permises         → AUTORISATION
```

**Les 4 rôles d'AD DS :** gérer les identités, centraliser l'authentification, contrôler les accès, appliquer des politiques (GPO).

## 7. Les groupes
- **Utilisateur** : une identité qui se connecte.
- **Groupe** : des utilisateurs avec les **mêmes besoins** d'accès.
- **Groupe privilégié** : il a des droits **sensibles**, comme *Administrators* ou *Domain Admins*.

## 8. Risques et bonnes pratiques ⭐
| Erreur | Exemple |
|---|---|
| **Privilèges excessifs** | Un employé ordinaire est administrateur |
| **Comptes inactifs** | Le compte d'un ancien employé marche encore |
| **Mauvaise gestion des groupes** | Un ajout à un groupe privilégié **sans justification** |

**Bonnes pratiques :** moindre privilège, peu de membres dans les groupes privilégiés, mots de passe robustes et **MFA** (une 2e preuve d'identité, comme un code), surveillance des connexions et des groupes sensibles.

## 9. La surface d'attaque Windows ⭐
C'est **l'ensemble des points d'entrée possibles** pour un attaquant.

| Point d'entrée | Problème | Cours |
|---|---|---|
| **Comptes** | Compte piraté, trop de droits | 9 |
| **Processus et applications** | Logiciel vulnérable ou malveillant | 6 |
| **Fichiers et registre** | Mauvaises permissions, réglages modifiés | 7 et 8 |
| **Réseau** | Ports ouverts, protocoles vulnérables | 10 |

👉 Ce tableau **résume toute la partie I** du chapitre.

## 10. Les pièges d'examen ⚠️
| Ne confonds pas | La différence |
|---|---|
| **Authentification** et **autorisation** | **Qui** es-tu ? / **Qu'as-tu le droit** de faire ? |
| **Domaine** et **contrôleur de domaine** | L'environnement / le **serveur** |
| **Administrateur local** et **du domaine** | Contrôle **un PC** / peut contrôler **tout le domaine** |
| **ACL** et **GPO** | Accès à **un objet** / règle pour **beaucoup de PC** |

> **💡 À comprendre**
>
> - **Active Directory est une cible majeure** parce qu'il centralise tout. Ce qui aide l'administrateur aide aussi l'attaquant : un compte *Domain Admin* volé peut lui donner tout le domaine.
> - Un bon indice pour le SOC : un ajout à un groupe privilégié. Il laisse l'événement **4728** ou **4732** (cours 11).

## ✅ À retenir
1. SID = identifiant unique. Les droits sont liés au **SID**, pas au nom.
2. Standard < Administrateur < SYSTEM.
3. Local = un PC. Domaine = centralisé par Active Directory.
4. DC = serveur qui authentifie. GPO = règle pour beaucoup de machines.
5. Surface d'attaque = comptes, processus, fichiers et registre, réseau.

## 🧠 Petit test
1. On supprime le compte `Lina`, puis on le recrée. Pourquoi ne peut-elle plus ouvrir ses anciens dossiers ?
2. Une entreprise veut bloquer les clés USB sur 300 PC. Quel outil d'AD utiliser ?
3. Le mot de passe de Karim est correct, mais il ne peut pas ouvrir le dossier RH. Problème d'authentification ou d'autorisation ?
4. Un employé est parti il y a 6 mois, mais son compte marche encore. Quel est le risque ?
5. Quelle est la différence entre un compte administrateur et SYSTEM ?

<details><summary>Réponses</summary>

1. Son **SID a changé** : les anciennes permissions sont liées à l'ancien SID.
2. Une **GPO**.
3. **Autorisation** : son identité est vérifiée, mais il n'a pas les droits.
4. L'ancien employé ou un attaquant peut l'utiliser, souvent sans que personne ne le remarque.
5. L'administrateur est utilisé par une **personne**. SYSTEM est utilisé par **Windows et ses services**.
</details>
