# Cours 8 : le registre Windows

## 1. C'est quoi ?
Le **registre** est une **base de données hiérarchique** (organisée en niveaux, comme des dossiers). Il stocke les **paramètres** de Windows, des applications et des utilisateurs.

👉 L'image : le **grand carnet de réglages** de l'ordinateur. Windows et les programmes le consultent pour savoir comment se comporter.

**Ce qu'il contient ⭐ :**
| Fonction | Exemple |
|---|---|
| **Configuration système** | Réglages de Windows et du matériel |
| **Configuration des applications** | Les préférences d'un logiciel |
| **Gestion des utilisateurs** | Les réglages propres à chaque profil |
| **Sécurité** | Politiques, services, programmes au démarrage |

## 2. L'organisation ⭐
| Mot | Sens | Image |
|---|---|---|
| **Hive** (ruche) | Un **grand ensemble** du registre | L'armoire |
| **Key** (clé) | Regroupe des sous-clés et des valeurs | Un tiroir |
| **Subkey** (sous-clé) | Une clé **dans** une autre clé | Un dossier dans le tiroir |
| **Value** (valeur) | Le **réglage** : un nom, un type, une donnée | Une fiche |

**Une valeur a toujours 3 parties.** Exemple dans la capture du cours :
```
Nom : System      Type : REG_DWORD      Donnée : 1
```
**Les types visibles :** `REG_SZ` = du texte, `REG_DWORD` = un nombre, `REG_BINARY` = des données binaires.

## 3. Les 5 ruches ⭐
| Ruche | Abréviation | Contenu |
|---|---|---|
| `HKEY_LOCAL_MACHINE` | **HKLM** | Tout **l'ordinateur** |
| `HKEY_CURRENT_USER` | **HKCU** | L'utilisateur **connecté** |
| `HKEY_CLASSES_ROOT` | **HKCR** | Les associations de fichiers (`.docx` → Word) |
| `HKEY_USERS` | **HKU** | **Tous** les profils chargés |
| `HKEY_CURRENT_CONFIG` | **HKCC** | Le matériel actuel |

👉 **Pour les retenir :** **LM** = *Local Machine* = la machine. **CU** = *Current User* = toi.

## 4. Le démarrage automatique : la clé `Run` ⭐
Un programme inscrit dans une clé **`Run`** se lance **à l'ouverture de session**.

```powershell
# Pour l'utilisateur connecté
reg query "HKCU\Software\Microsoft\Windows\CurrentVersion\Run"

# Pour tout l'ordinateur
reg query "HKLM\Software\Microsoft\Windows\CurrentVersion\Run"
```

| | HKCU `Run` | HKLM `Run` |
|---|---|---|
| **Concerne** | Un seul utilisateur | **Tous** les utilisateurs |
| **Droits pour modifier** (mon ajout) | Un compte simple suffit en général | Il faut être **administrateur** |

- `reg query` **lit** seulement : tu peux l'essayer sur ton PC.
- `regedit` ouvre l'**Éditeur du Registre**. ⚠️ Ne modifie rien au hasard : une erreur peut empêcher Windows de fonctionner.

## 5. Le lien avec la sécurité ⭐
**Le risque :** une modification **non autorisée** peut :
1. changer la **configuration** du système ;
2. perturber les **protections** ;
3. lancer un **programme malveillant** automatiquement.

**Un artefact** = une **trace** utile à une enquête. Dans le registre, on peut chercher les programmes au démarrage, les services et les paramètres modifiés.

**Exemple d'enquête** (inventé) :
```
Nom : WindowsUpdater
Donnée : C:\Users\Sami\AppData\Local\Temp\upd.exe
```
🚨 **Deux indices :** le nom **imite** Windows, et le programme est dans un dossier **temporaire**. C'est suspect, mais il faut vérifier le fichier avant de conclure.

## 6. Les pièges d'examen ⚠️
| Ne confonds pas | La différence |
|---|---|
| **HKLM** et **HKCU** | Toute la machine / l'utilisateur connecté |
| **HKCU** et **HKU** | L'utilisateur connecté / tous les profils chargés |
| **Clé** et **valeur** | Le contenant / le réglage |
| **Registre** et **journaux** | Des **réglages** / des **événements** passés |

⚠️ Une entrée dans `Run` n'est **pas toujours malveillante** : beaucoup de logiciels normaux l'utilisent.

> **💡 À comprendre**
>
> - La clé `Run` est un moyen de **persistance** très connu, comme les services et les tâches planifiées du cours 6. Une bonne enquête vérifie donc **ces trois endroits**.
> - **HKCU `Run` intéresse les attaquants** parce qu'un compte simple suffit souvent pour la modifier : pas besoin d'élévation de privilèges.

## ✅ À retenir
1. Registre = base de données **hiérarchique** des paramètres.
2. Ruche → clé → sous-clé → valeur (nom, type, donnée).
3. HKLM = machine. HKCU = utilisateur connecté.
4. `Run` = démarrage automatique, donc **persistance** possible.
5. `regedit` pour ouvrir, `reg query` pour lire.

## 🧠 Petit test
1. Un programme doit se lancer pour tous les utilisateurs du PC. Dans quelle ruche est la clé `Run` ?
2. Quelles sont les 3 parties d'une valeur ?
3. Quelle ruche dit que les `.pdf` s'ouvrent avec Adobe Reader ?
4. Tu trouves OneDrive dans HKCU `Run`. Est-ce une attaque ?
5. On supprime un malware, mais il revient à chaque ouverture de session. Où chercher ?

<details><summary>Réponses</summary>

1. **HKLM**.
2. Le **nom**, le **type** et la **donnée**.
3. **HKCR**.
4. **Probablement non** : c'est souvent normal. On vérifie quand même le chemin du programme.
5. Dans les clés **`Run`** (HKCU et HKLM), les **tâches planifiées** et les **services**.
</details>
