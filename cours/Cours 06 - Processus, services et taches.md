# Cours 6 : processus, services et tâches planifiées

## 1. Les trois mécanismes ⭐
| | **Processus** | **Service** | **Tâche planifiée** |
|---|---|---|---|
| **C'est quoi ?** | Un programme **en cours d'exécution** | Une fonction **en arrière-plan** | Un lancement **automatique** |
| **Qui le lance ?** | L'utilisateur ou un autre processus | Windows, souvent au démarrage | Un **déclencheur** (heure, événement) |
| **Exemple** | `chrome.exe`, `notepad.exe` | Windows Update, Event Log | Une sauvegarde chaque soir à 22 h |
| **Pour l'ouvrir** | `Ctrl + Shift + Esc` | `services.msc` | `taskschd.msc` |

👉 L'image, dans un restaurant : le processus est un **plat en préparation**, le service est le **frigo** qui tourne toujours, la tâche planifiée est la **livraison de 6 h**.

**Une tâche planifiée = déclencheur + action :**
- **Déclencheur** (quand ?) : une heure, le démarrage, l'ouverture de session ou un événement.
- **Action** (quoi ?) : lancer un programme, une commande ou un script.

## 2. L'identité d'un processus ⭐
| Mot | Sens |
|---|---|
| **PID** (*Process ID*) | Le **numéro** du processus. Il change à chaque lancement |
| **Processus parent** | Celui qui **a créé** l'autre |
| **Processus enfant** | Celui qui **a été créé** |
| **PPID** (*Parent Process ID*) | Le numéro du **parent**, enregistré chez l'enfant |

**Exemple : tu ouvres le Bloc-notes depuis l'Explorateur**
```
explorer.exe   PID 4200              ← parent
     ↓ crée
notepad.exe    PID 5100, PPID 4200   ← enfant
```
👉 **Le PPID de l'enfant = le PID du parent.**

## 3. Pourquoi le parent est important en sécurité ⭐
Le **nom** seul ne suffit pas. L'analyste SOC cherche :
- **qui** a lancé le programme ;
- dans quel **contexte** ;
- avec quels **privilèges**.

| Chaîne observée | Avis |
|---|---|
| `explorer.exe` → `notepad.exe` | ✅ Normal |
| `winword.exe` → `powershell.exe` → script inconnu | ⚠️ À examiner |
| Processus inhabituel → outil système avec droits élevés → commande inconnue | 🚨 Suspect |

👉 `powershell.exe` est un programme **légitime** de Windows. C'est **Word qui le lance** qui n'est pas habituel : cela peut venir d'un document piégé reçu par phishing.

## 4. Les indices suspects ⭐
| Élément | Indices |
|---|---|
| **Processus** | Nom **presque identique** à un composant Windows, **emplacement inhabituel**, CPU ou mémoire très élevés sans raison, programme inconnu avec des droits élevés |
| **Service** | Service inconnu **récemment installé**, service de sécurité **arrêté** ou modifié |
| **Tâche planifiée** | Tâche inconnue qui lance souvent **PowerShell** ou un script, droits élevés sans raison |

**Exemple :** le vrai `svchost.exe` est normalement dans `C:\Windows\System32`. Méfie-toi de `scvhost.exe` (lettres inversées) ou d'un `svchost.exe` dans `Downloads`.

## 5. Les commandes PowerShell ⭐
```powershell
Get-Process          # les processus actifs
Get-Service          # les services et leur état
Get-ScheduledTask    # les tâches planifiées
```
Pour voir le nom, le PID et le **PID du parent** :
```powershell
Get-CimInstance Win32_Process | Select-Object Name, ProcessId, ParentProcessId
```
Ces commandes **lisent** seulement les informations : tu peux les essayer sur ton PC.

## 6. Les pièges d'examen ⚠️
| Ne confonds pas | La différence |
|---|---|
| **Programme** et **processus** | Le fichier sur le disque / son **exécution** |
| **PID** et **PPID** | Son propre numéro / celui de son **parent** |
| **Service** et **tâche planifiée** | Souvent actif **en continu** / lancée **par un déclencheur** |
| **Suspect** et **malveillant** | À vérifier / prouvé |

> **💡 À comprendre**
>
> - Les services et les tâches planifiées servent aussi à la **persistance** : l'attaquant fait relancer son programme après chaque redémarrage. Tu verras la même idée sous Linux avec **cron** (cours 16).
> - Le gestionnaire de tâches montre **le présent**. Pour voir un processus déjà terminé, il faut les **journaux** : l'événement **4688** (cours 11).

## ✅ À retenir
1. Processus = programme en cours. Service = arrière-plan. Tâche = déclencheur + action.
2. PID = numéro du processus. PPID = numéro du parent.
3. On analyse le **parent**, l'**emplacement** et les **privilèges**, pas seulement le nom.
4. `services.msc`, `taskschd.msc`, `Get-Process`, `Get-Service`, `Get-ScheduledTask`.

## 🧠 Petit test
1. `cmd.exe` a le PID 3100 et lance `ping.exe` (PID 3250). Quel est le PPID de `ping.exe` ?
2. Tu ouvres 3 fois le Bloc-notes, dans 3 fenêtres séparées. Combien de programmes et combien de processus, en général ?
3. Excel lance `powershell.exe`. Est-ce une preuve d'attaque ?
4. Quelle commande PowerShell affiche les services ?
5. Un script inconnu se lance chaque jour à 3 h. Où vas-tu chercher ?

<details><summary>Réponses</summary>

1. **3100**, le PID de `cmd.exe`.
2. **1 programme** et **3 processus**, chacun avec son PID. Avec le nouveau Bloc-notes de Windows 11 et ses onglets, le nombre peut être différent.
3. **Non**, mais c'est suspect : il faut examiner le script, l'utilisateur et le document ouvert.
4. `Get-Service`
5. Dans le **Planificateur de tâches** (`taskschd.msc`) ou avec `Get-ScheduledTask`.
</details>
