# Cours 7 : NTFS et les permissions

## 1. Le système de fichiers
Il permet à Windows d'**organiser, stocker et retrouver** les données sur un disque.

| Mot | Sens |
|---|---|
| **Fichier** | Contient des données (document, image, programme) |
| **Répertoire** (dossier) | Regroupe des fichiers et d'autres dossiers |
| **Partition** | Une **division logique** du disque (`C:`, `D:`) |
| **Chemin** (*path*) | L'**adresse** du fichier : `C:\Users\Sami\Documents\rapport.docx` |

👉 L'image : une **bibliothèque**. La partition est une salle, le dossier une étagère, le fichier un livre.

## 2. NTFS
**NTFS** (*New Technology File System*) est le système de fichiers **principal de Windows**.

| Fonction | En quelques mots |
|---|---|
| **Gestion des fichiers** | Créer, modifier, organiser, supprimer |
| **Contrôle des accès** | Des permissions par utilisateur ou par groupe |
| **Sécurité des données** | Les permissions et le chiffrement **EFS** |
| **Fiabilité** | La **journalisation** aide à récupérer après une panne |

- **Chiffrement EFS** : rendre un fichier illisible sans la bonne clé.
- ⚠️ La **journalisation NTFS** note les changements du disque pour le **réparer**. Ce ne sont pas les journaux de sécurité du cours 11.

## 3. Les 4 permissions ⭐
| Permission | Ce qu'on peut faire | Exemple |
|---|---|---|
| **Read** | Lire | Ouvrir un rapport |
| **Write** | Créer et écrire | Ajouter un fichier dans un dossier |
| **Modify** | Lire, écrire **et supprimer** | Modifier ou supprimer un rapport |
| **Full Control** | Tout, **plus gérer les permissions** et **devenir propriétaire** | Administrer un dossier |

👉 L'image, avec un appartement : Read = **regarder**, Write = **ajouter un meuble**, Modify = **changer ou jeter** les meubles, Full Control = **changer la serrure**.

## 4. Les ACL ⭐
**ACL** (*Access Control List*) = la **liste** qui dit **qui** a le droit de faire **quoi**. Chaque ligne s'appelle une **ACE** (*Access Control Entry*).

👉 L'image : la **liste des invités** à l'entrée d'une fête.

```
Tu ouvres un fichier → Windows lit l'ACL → autorisé ou refusé
```

**L'héritage :** un fichier reçoit automatiquement les permissions de son **dossier parent**.

**Deux règles utiles (mon ajout) :**
- Les droits **s'additionnent** : Read par un groupe + Write par un autre = les deux.
- En général, un **refus** (*Deny*) passe **avant** une autorisation (*Allow*) du même niveau.

## 5. Lire une ACL : l'exemple du cours ⭐
Une diapo montre les permissions d'un fichier du dossier **Finance** (extrait) :

| Type | Qui | Accès | Hérité de |
|---|---|---|---|
| Allow | Rick | Full control | Non hérité |
| Allow | Rick | Read & execute | `Finance\` |
| Allow | **Everyone** | **Full control** | `Finance\` |
| Allow | SYSTEM | Full control | `Finance\` |

🚨 **Le problème :** ***Everyone*** (tout le monde) a le contrôle total sur un fichier financier. Et comme ce droit est **hérité**, les autres fichiers du dossier ont probablement le même problème. Il faut donc corriger **le dossier**.

## 6. Les commandes ⭐
```powershell
# Afficher les permissions
icacls "C:\Dossier"

# Donner le droit de lecture
icacls "C:\Dossier" /grant Utilisateur:R

# Activer l'héritage
icacls "C:\Dossier" /inheritance:e

# Afficher la sécurité du dossier avec PowerShell
Get-Acl "C:\Dossier" | Format-List
```
**Les lettres :** `R` = Read, `W` = Write, `M` = Modify, `F` = Full Control.

⚠️ La 1re et la 4e **lisent** seulement. La 2e et la 3e **modifient** les droits : teste-les sur un dossier d'essai.

## 7. Risques et bonnes pratiques ⭐
**3 risques des droits excessifs :** accès à des données **confidentielles**, fichiers **modifiés ou supprimés**, attaque **plus grave** si le compte est piraté.

**5 bonnes pratiques :**
1. Appliquer le **moindre privilège** : seulement les droits nécessaires.
2. Ne pas donner **Full Control** à tout le monde.
3. Donner les droits à des **groupes**, pas à chaque personne.
4. **Vérifier régulièrement** les dossiers sensibles.
5. Protéger les dossiers des **scripts et programmes lancés par des services privilégiés**.

## 8. Les pièges d'examen ⚠️
| Ne confonds pas | La différence |
|---|---|
| **Write** et **Modify** | Modify permet aussi de **lire et supprimer** |
| **Modify** et **Full Control** | Full Control permet aussi de **changer les permissions** |
| **ACL** et **ACE** | La liste / une ligne de la liste |

> **💡 À comprendre**
>
> - **La pratique n°5 évite une élévation de privilèges :** si un utilisateur simple peut remplacer un programme lancé par le compte **SYSTEM**, son faux programme s'exécutera avec les droits de SYSTEM.
> - La fenêtre de sécurité avancée a aussi un onglet **Auditing** : il permet d'**enregistrer** qui accède au fichier. L'ACL contrôle l'accès, l'audit garde la trace (cours 11).

## ✅ À retenir
1. NTFS = fichiers + permissions + chiffrement EFS + journalisation.
2. Read < Write < Modify < Full Control, du moins puissant au plus puissant.
3. ACL = qui peut faire quoi. Les droits peuvent être **hérités**.
4. `icacls` et `Get-Acl` affichent les permissions.
5. Moindre privilège, groupes et vérifications régulières.

## 🧠 Petit test
1. Une employée doit lire et corriger des rapports, et supprimer les anciens. Quelle permission ?
2. Dans l'exemple, Rick a Full control et Read & execute. Quel est son accès réel ?
3. Que fait `icacls "D:\Notes" /grant Sami:M` ?
4. Pourquoi donner des droits à un groupe plutôt qu'à 50 personnes ?
5. Un stagiaire peut changer les permissions d'un dossier. Quel droit a-t-il sans doute, et est-ce normal ?

<details><summary>Réponses</summary>

1. **Modify**.
2. **Full control** : les autorisations s'additionnent.
3. Elle donne à Sami le droit **Modify** sur `D:\Notes`.
4. C'est plus simple et on fait moins d'erreurs : quand une personne change de poste, on la retire juste du groupe.
5. Sans doute **Full Control**. Ce n'est généralement pas normal : cela ne respecte pas le moindre privilège.
</details>
