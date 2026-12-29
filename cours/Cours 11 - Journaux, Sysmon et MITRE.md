# Cours 11 : journaux, Sysmon et MITRE ATT&CK

C'est la **partie III** : **surveiller** Windows. Les numéros d'événements sont à apprendre par cœur.

## 1. La journalisation
C'est **enregistrer les événements** du système, des applications et des utilisateurs.

👉 L'image : la **caméra de surveillance**. Elle n'arrête pas le voleur, mais elle montre ce qu'il a fait.

**À quoi ça sert ?** Traçabilité, détection, enquête, audit et conformité (respect des règles).

## 2. Les sources ⭐
| Journal | Contenu |
|---|---|
| **Security** | Connexions, comptes, privilèges |
| **System** | Démarrage, services, pilotes, erreurs système |
| **Application** | Événements et erreurs des applications |
| **PowerShell** | Commandes et scripts, selon les réglages |
| **Sysmon** | Détails sur les processus, le réseau et les fichiers |

On les lit dans l'**Observateur d'événements** (*Event Viewer*) :
```powershell
eventvwr.msc
```

**Un événement contient :** l'**Event ID** (son numéro), le **fournisseur** (la source), le **niveau** de gravité, l'**horodatage** (date et heure) et la **description**. L'onglet *Details* donne la version **XML** (texte structuré).

## 3. Les Event ID à connaître ⭐⭐
| ID | Sens | Pourquoi le surveiller |
|---|---|---|
| **4624** | Connexion **réussie** | Heure ou lieu inhabituel |
| **4625** | Connexion **échouée** | Répétée = force brute possible |
| **4720** | **Compte créé** | Compte caché de l'attaquant ? |
| **4728 / 4732** | Membre **ajouté à un groupe** | Élévation de privilèges ? |
| **4672** | **Privilèges spéciaux** donnés à une session | Qui a des droits forts ? |
| **4697** | **Service installé** | Persistance ? |
| **4688** | **Processus créé** | Commande suspecte ? |

**Pour les retenir :**
- 46**24** réussit, 46**25** échoue : « **5 = échec** ».
- **472x / 473x** = comptes et groupes.
- **4728** = groupe **global** (domaine), **4732** = groupe **local** (mon ajout).

## 4. Lire un 4688 : l'exemple du cours ⭐
```
Nouveau processus : C:\Windows\System32\ftp.exe
Créateur (parent) : C:\Windows\System32\cmd.exe
Ligne de commande : ftp -s:ftp.txt
```
👉 `cmd.exe` a lancé `ftp.exe` (transfert de fichiers) avec un **script** (`ftp.txt`). Cela peut être normal, ou une **exfiltration** : il faut lire `ftp.txt`.

⚠️ L'événement 4688 et la **ligne de commande** doivent être **activés** dans les réglages d'audit (cours 10).

## 5. La chronologie ⭐
L'**ordre** des événements raconte l'attaque :
```
09:01  4625 × 30   30 échecs de connexion
09:03  4624        une connexion réussie
09:04  4672        la session a des privilèges spéciaux
09:06  4720        un compte est créé
09:07  4732        il est ajouté au groupe Administrators
```
👉 Lecture probable : **force brute réussie**, puis création d'un **compte de persistance**.

⚠️ Les horloges des machines doivent être **synchronisées**, sinon l'ordre est faux.

## 6. Sysmon ⭐
**Sysmon** est un outil de **Microsoft** qui donne plus de **détails** : ligne de commande, processus parent, empreinte du fichier (*hash*). Il n'est pas actif par défaut.

Son journal : `Microsoft-Windows-Sysmon/Operational`

| ID Sysmon | Sens |
|---|---|
| **1** | Création d'un **processus** |
| **3** | Connexion **réseau** |
| **11** | Création ou écrasement d'un **fichier** |

**Windows Security ou Sysmon ?**
| | Windows Security | Sysmon |
|---|---|---|
| **Création de processus** | **4688** | **1** |
| **Détails** | De base | Plus riches |
| **Installation** | Intégré à Windows | À installer ou activer, puis à configurer |

👉 Chaque outil a **sa propre numérotation**. Sysmon ne remplace pas le journal Security : par exemple, les échecs de connexion restent dans **4625**.

**La configuration :** un fichier **XML** choisit quoi enregistrer. Le **filtrage** réduit le bruit (les événements inutiles).

## 7. MITRE ATT&CK ⭐
C'est un **référentiel** (une grande liste organisée) des méthodes des attaquants.

| Mot | Question | Exemple |
|---|---|---|
| **Tactique** | **Pourquoi ?** L'objectif | Persistance |
| **Technique** | **Comment ?** La méthode | Force brute (**T1110**) |

**Le mapping** = associer un événement à une technique :
| Événement | Technique | Source |
|---|---|---|
| **4625** répété | Force brute, **T1110** | Le cours |
| **4720** | Création de compte, T1136 | Mon ajout |
| **4688** ou Sysmon **1** avec PowerShell | PowerShell, T1059.001 | Mon ajout |

⚠️ Un événement seul **ne prouve pas** une attaque : tout dépend du **contexte**.

## 8. Les pièges d'examen ⚠️
| Ne confonds pas | La différence |
|---|---|
| **4688** et **Sysmon 1** | Même action, **deux sources** |
| **4720** et **4732** | Créer un compte / l'ajouter à un groupe |
| **Tactique** et **technique** | Objectif / méthode |
| **Security** et **System** | Connexions et comptes / services et pilotes |

> **💡 À comprendre**
>
> - Un **4672** est normal quand un administrateur se connecte. Il devient intéressant s'il concerne un compte **inattendu** ou s'il suit une série de **4625**.
> - Un attaquant peut **effacer les journaux** du PC. C'est pour cela qu'on les envoie vite vers un **SIEM** (cours 3) : une copie reste en sécurité.

## ✅ À retenir
1. 4624 = réussi, 4625 = échoué, 4688 = processus.
2. 4720 = compte, 4728/4732 = groupe, 4672 = privilèges, 4697 = service.
3. Sysmon : 1 = processus, 3 = réseau, 11 = fichier.
4. Tactique = pourquoi. Technique = comment.
5. On analyse une **suite** d'événements, pas un seul.

## 🧠 Petit test
1. Tu vois 200 événements 4625 en 2 minutes sur un compte. Quelle attaque et quelle technique MITRE ?
2. Quel événement chercher ensuite pour savoir si l'attaquant a réussi ?
3. Quel ID Sysmon montre qu'un programme contacte une adresse IP ?
4. Un service inconnu est installé à 2 h du matin. Quel Event ID, et quel objectif possible ?
5. Il n'y a aucun 4688 sur un PC. Cela prouve-t-il qu'aucun programme n'a été lancé ?

<details><summary>Réponses</summary>

1. **Force brute**, technique **T1110**.
2. Un **4624** sur le même compte, juste après, si possible avec la même source.
3. L'ID **3** (Network Connection).
4. **4697**. Objectif possible : la **persistance**.
5. **Non** : l'audit de création de processus n'est peut-être pas activé.
</details>
