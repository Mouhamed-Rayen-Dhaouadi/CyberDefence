# Cours 14 : les fichiers et les permissions Linux

## 1. Le système de fichiers
C'est la **méthode de rangement** des données sur un disque, un SSD ou une clé USB. Il organise les fichiers, gère l'**espace**, les **permissions** et l'intégrité (données non abîmées).

👉 L'image : la façon de classer les livres dans une **bibliothèque**.

| Système | À retenir |
|---|---|
| **ext2** | Ancien, **sans** journalisation |
| **ext3** | ext2 **avec** journalisation |
| **ext4** ⭐ | Très répandu, performant et fiable |
| **XFS** | Gros volumes, serveurs |
| **FAT32** | Clés USB, compatible partout |
| **NTFS** | Windows |
| **ISO 9660** | CD/DVD |
| **Swap** | Aide la **RAM** quand elle est pleine |

**Journalisation** (ici) = noter les modifications pour **réparer** le disque après une coupure. Ce ne sont pas les logs de sécurité.

Le cours met Swap dans ce tableau, mais c'est plutôt un **espace mémoire sur le disque** (mon ajout).

## 2. L'arborescence ⭐
Windows a `C:` et `D:`. Linux a **une seule racine** : `/`.

| Dossier | Contenu |
|---|---|
| `/` | La racine |
| `/bin` | Commandes essentielles |
| **`/etc`** ⭐ | Fichiers de **configuration** |
| `/home` | Dossiers des **utilisateurs** |
| **`/root`** ⭐ | Dossier personnel de l'**administrateur** |
| **`/var`** ⭐ | Données variables, dont les **logs** (`/var/log`) |
| **`/tmp`** ⭐ | Fichiers **temporaires** |
| `/dev` | Périphériques |
| `/boot` | Démarrage |
| `/proc` | Infos **virtuelles** sur les processus et le noyau |
| `/usr` | Applications et bibliothèques |
| `/media` | Clés USB et autres supports amovibles |

## 3. Les fichiers sensibles ⭐⭐
| Fichier | Rôle | Risque s'il est modifié ou lu |
|---|---|---|
| `/etc/passwd` | Infos sur les **comptes** | Compte ajouté |
| `/etc/shadow` | **Hachages** des mots de passe | Mots de passe cassés |
| `/etc/sudoers` | Droits **sudo** | Élévation de privilèges |
| `/etc/ssh/sshd_config` | Configuration du **serveur SSH** | Accès affaibli |
| `/etc/crontab` | **Tâches planifiées** | Persistance |
| `/var/log/auth.log` | **Connexions** et authentification | Traces effacées |

**Hachage** = empreinte d'un mot de passe, qu'on ne peut pas inverser directement.

La colonne « Risque » est mon ajout. Le cours dit qu'une modification **non autorisée** peut indiquer une configuration sensible changée ou une **persistance**.

## 4. Les permissions ⭐⭐
**Trois droits :**
| Droit | Sur un **fichier** | Sur un **dossier** |
|---|---|---|
| **r** (*read*) | Lire le contenu | Lister le contenu |
| **w** (*write*) | Modifier | Créer, supprimer, renommer |
| **x** (*execute*) | Exécuter | **Entrer** dans le dossier |

**Trois catégories :** **u** (*user*, le propriétaire), **g** (*group*, le groupe), **o** (*others*, les autres).

## 5. Lire `ls -l` ⭐⭐
```
-rwxr-x---  1  nizar  dev  1024  Nov 4 10:30  script.sh
```
```
-      rwx            r-x       ---
type   propriétaire   groupe    autres
```
| Partie | Sens |
|---|---|
| `-` | Fichier ordinaire (`d` = dossier) |
| `rwx` | `nizar` peut lire, modifier, exécuter |
| `r-x` | Le groupe `dev` peut lire et exécuter |
| `---` | Les autres n'ont **aucun** droit |

## 6. Les permissions en chiffres ⭐⭐
**r = 4, w = 2, x = 1.** On additionne :

| Chiffre | Droits | Calcul |
|---|---|---|
| **7** | `rwx` | 4+2+1 |
| **6** | `rw-` | 4+2 |
| **5** | `r-x` | 4+1 |
| **4** | `r--` | 4 |
| **3** | `-wx` | 2+1 |
| **2** | `-w-` | 2 |
| **1** | `--x` | 1 |
| **0** | `---` | 0 |

**L'exemple du cours :** `chmod 754 fichier.txt`
```
7 = rwx → propriétaire : tout
5 = r-x → groupe : lire et exécuter
4 = r-- → autres : lire seulement
```

## 7. chmod et chown ⭐
| Commande | Change | Exemple |
|---|---|---|
| **chmod** (*change mode*) | Les **permissions** | `chmod 755 script.sh` |
| **chown** (*change owner*) | Le **propriétaire** et/ou le groupe | `sudo chown admin script.sh` |

⚠️ **`chmod 777`** donne tous les droits à **tout le monde** : à éviter (mon ajout).

## 8. Les pièges d'examen ⚠️
| Ne confonds pas | La différence |
|---|---|
| **/etc/passwd** et **/etc/shadow** | Comptes / hachages des mots de passe |
| **/** et **/root** | Racine du système / dossier de l'administrateur |
| **chmod** et **chown** | Droits / propriétaire |
| **x** sur fichier et dossier | Exécuter / entrer |
| **ext2** et **ext3** | Sans / avec journalisation |

> **💡 À comprendre**
>
> - **Supprimer un fichier dépend du dossier, pas du fichier** : il faut `w` et `x` sur le dossier qui le contient. C'est une question piège classique.
> - Comme avec NTFS (cours 7), on applique le **moindre privilège** : seulement les droits nécessaires. Mais NTFS permet des droits plus détaillés que le simple `rwx`.

## ✅ À retenir
1. Une seule racine : `/`.
2. `/etc` = configuration, `/var/log` = logs, `/tmp` = temporaire.
3. `/etc/shadow` contient les hachages des mots de passe.
4. r = 4, w = 2, x = 1, dans l'ordre propriétaire, groupe, autres.
5. `chmod` = droits, `chown` = propriétaire.

## 🧠 Petit test
1. Traduis `rw-r-----` en chiffres.
2. Que donne `chmod 640` au groupe ?
3. Quelle commande donne le fichier `rapport.txt` à l'utilisateur `sami` ?
4. Le fichier `/etc/crontab` a changé cette nuit sans raison connue. Que soupçonner ?
5. Un dossier a le droit `r`, mais pas `x`. Peut-on y entrer avec `cd` ?

<details><summary>Réponses</summary>

1. **640** (4+2 = 6, 4, 0).
2. La **lecture** seulement (`r--`).
3. `sudo chown sami rapport.txt`.
4. Une **persistance** par tâche planifiée. Il faut vérifier qui l'a modifié.
5. **Non** : il faut le droit `x` pour entrer.
</details>
