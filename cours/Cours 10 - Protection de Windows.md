# Cours 10 : la protection de Windows

C'est la **partie II** du chapitre 2. On connaît les points d'entrée, on apprend maintenant à les **fermer**.

## 1. L'UAC ⭐
**UAC** (*User Account Control*, contrôle de compte d'utilisateur) demande une **confirmation** ou un **mot de passe administrateur** avant une action sensible, comme installer un logiciel.

👉 L'image : une banque qui te demande **« Confirmez-vous ? »** avant un gros virement.

| Ton compte (mon ajout) | Ce que l'UAC demande en général |
|---|---|
| **Administrateur** | Cliquer sur « Oui » |
| **Standard** | Les identifiants d'un administrateur |

⚠️ Si une fenêtre UAC apparaît alors que tu n'as **rien lancé**, réponds **Non**.

## 2. Le pare-feu Microsoft Defender ⭐
Il contrôle les connexions **entrantes** (*inbound*) et **sortantes** (*outbound*).

| Profil | Quand ? |
|---|---|
| **Domain** | Réseau de l'entreprise, avec Active Directory |
| **Private** | Réseau de confiance, comme la maison |
| **Public** | Café, aéroport : le plus **prudent** |

**Une règle** autorise ou bloque selon l'**IP**, le **port**, le **protocole** ou l'**application**.

**L'exemple du cours :** `Block-Inbound-TCP-3389`
```
Block     → bloquer
Inbound   → les connexions qui entrent
TCP 3389  → le port du Bureau à distance (RDP)
```
👉 **Principe du moindre accès réseau :** autoriser **uniquement les communications nécessaires** et bloquer le reste.

## 3. L'antivirus Microsoft Defender
| Fonction | Rôle |
|---|---|
| **Protection en temps réel** | Surveille **en continu** fichiers, applications et processus |
| **Analyse antivirus** | Examine les fichiers du système pour trouver des malwares |

Sur la diapo, la menace bloquée est **EICAR** : un fichier de test **sans danger**, créé pour vérifier que l'antivirus marche.

## 4. Les stratégies de sécurité ⭐
| | **Stratégie locale** | **Stratégie de domaine (GPO)** |
|---|---|---|
| **S'applique à** | **Un** ordinateur | Les PC et utilisateurs concernés de l'entreprise |

**Mots de passe :** longueur minimale, complexité, historique (ne pas réutiliser les anciens), durée de vie.

**Verrouillage du compte :** bloquer après plusieurs échecs, par exemple **5**. Cela protège contre la **force brute** (essayer beaucoup de mots de passe).

⚠️ Si le seuil est à **0**, le compte n'est **jamais verrouillé**.

## 5. L'audit ⭐
**Auditer = enregistrer** les événements pour surveiller les activités sensibles.

| Catégorie | Exemple |
|---|---|
| **Ouverture de session** | Connexion réussie ou échouée |
| **Gestion des comptes** | Un compte est créé |
| **Gestion des groupes** | Un membre est ajouté |
| **Accès aux objets** | Un fichier sensible est ouvert |
| **Utilisation des privilèges** | Un droit sensible est utilisé |

On peut enregistrer les **succès** (*Success*), les **échecs** (*Failure*) ou les deux.

⚠️ **Sans audit activé, pas d'événement.** C'est le lien avec le cours 11.

## 6. Le durcissement (*hardening*) ⭐⭐
**Définition :** renforcer la sécurité du système en **réduisant sa surface d'attaque** et en **limitant les risques d'exploitation des vulnérabilités**.

**Les 8 bonnes pratiques :**
| N° | Pratique | En bref |
|---|---|---|
| 1 | **Mises à jour** | Installer les correctifs |
| 2 | **Comptes et privilèges** | Moindre privilège, peu d'administrateurs |
| 3 | **Réseau** | Pare-feu actif, connexions limitées |
| 4 | **Antivirus** | À jour et en temps réel |
| 5 | **Services inutiles** | Les arrêter, fermer les ports |
| 6 | **Accès** | Mots de passe robustes et MFA |
| 7 | **Audit** | Activer et surveiller les journaux |
| 8 | **Données** | Permissions NTFS et **BitLocker** |

👉 L'image : protéger une **maison**. Réparer la serrure, donner peu de clés, fermer les fenêtres, installer une caméra et un coffre-fort.

## 7. Deux outils d'évaluation ⭐
| | **Defender Vulnerability Management** | **PingCastle** |
|---|---|---|
| **Analyse** | Les **postes Windows** | **Active Directory** |
| **Trouve** | Vulnérabilités et logiciels obsolètes | Mauvaises configurations |
| **Donne** | Niveau d'exposition, corrections, rapports | Score de risque, rapport, recommandations |

⚠️ Pour PingCastle, un score **élevé** veut dire **plus de risque**. Ces outils **trouvent** les problèmes, mais il faut ensuite les **corriger**.

## 8. Les pièges d'examen ⚠️
| Ne confonds pas | La différence |
|---|---|
| **Pare-feu** et **antivirus** | Filtre le **réseau** / cherche des **malwares** |
| **UAC** et **pare-feu** | Contrôle les **actions sensibles** / les **connexions** |
| **EFS** et **BitLocker** | Chiffre des **fichiers** / un **disque entier** |
| **Mot de passe fort** et **verrouillage** | Difficile à deviner / limite le **nombre d'essais** |

> **💡 À comprendre**
>
> - Aucune protection ne suffit seule. On met plusieurs couches : c'est la **défense en profondeur**. Si le phishing vole un mot de passe, la MFA peut encore bloquer l'attaquant.
> - Le verrouillage a un **défaut** : un attaquant peut faire exprès de se tromper pour bloquer des employés. Un seuil trop bas peut donc gêner l'entreprise.

## ✅ À retenir
1. UAC = confirmation avant une action sensible.
2. Pare-feu = 3 profils : Domain, Private, Public.
3. Stratégie locale = un PC. GPO = l'entreprise.
4. Hardening = réduire la surface d'attaque, avec 8 pratiques.
5. Defender Vulnerability Management = postes. PingCastle = Active Directory.

## 🧠 Petit test
1. Tu te connectes au Wi-Fi d'un café. Quel profil de pare-feu choisir ?
2. Un attaquant essaie 1 000 mots de passe sur un compte. Quelle stratégie le ralentit ?
3. On vole un PC portable éteint. Quelle protection empêche de lire le disque ?
4. Quel outil utiliser pour trouver trop d'administrateurs dans Active Directory ?
5. Pourquoi l'antivirus seul ne suffit-il pas ? Donne deux raisons.

<details><summary>Réponses</summary>

1. **Public**.
2. Le **verrouillage du compte**.
3. **BitLocker**.
4. **PingCastle**.
5. Par exemple : il ne corrige pas les **mauvaises configurations** et il peut rater un malware **nouveau**. Il n'empêche pas non plus l'utilisation d'un **mot de passe volé**.
</details>
