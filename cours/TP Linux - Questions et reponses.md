# TP Linux : questions et réponses

Le TP compte **35 questions**. Voici des réponses courtes, à redire avec **tes mots**. Je n'ai pas exécuté le TP : le signe 🖥️ marque ce que tu dois lire sur **ta** machine virtuelle.

## Exercice 1 : reconnaissance du système
1. **Quelle distribution et quelle version ?** 🖥️ `cat /etc/os-release` (lignes `NAME` et `VERSION`). `uname -a` donne surtout la version du **noyau**.
2. **Utilisateur courant et groupes ?** `whoami` pour l'utilisateur, `id` pour ses groupes.
3. **Processus et service ?** Un processus est un programme **en cours d'exécution**. Un service est un programme **en arrière-plan**, géré par systemd. Un service actif utilise en général un ou plusieurs processus.
4. **Pourquoi éviter root partout ?** Une application piratée donnerait **tous les droits** à l'attaquant. On applique le **moindre privilège**.

## Exercice 2 : permissions et comptes ⭐
5. **Interpréter 640 et 750 :**

| | Propriétaire | Groupe | Autres |
|---|---|---|---|
| **640** (fichier) | `rw-` lire, modifier | `r--` lire | `---` rien |
| **750** (dossier) | `rwx` tout | `r-x` lister, entrer | `---` rien |

6. **Risque des droits excessifs ?** N'importe qui peut modifier ou supprimer des données, ou changer un script exécuté par root.
7. **Permissions Unix et ACL ?** Elles limitent **qui** accède aux données. Une **ACL** (liste de contrôle d'accès) est plus précise : elle donne un droit à **un utilisateur précis**.
8. **Fichier et répertoire ?** `x` sur un fichier = **exécuter**. `x` sur un dossier = **entrer**. `w` sur un dossier, avec `x`, permet de créer et supprimer des fichiers.

## Exercice 3 : configuration de sécurité ⭐
**A. Privilèges**

9. **Pourquoi sudo plutôt que root ?** Les droits sont donnés **pour une commande**, à des personnes choisies, et l'action est **enregistrée** avec le nom de l'utilisateur.
10. **Risque d'une règle sudo trop large ?** Une **élévation de privilèges**. Exemple : `NOPASSWD: ALL` permet tout, sans mot de passe.

**B. Pare-feu**

11. **Est-il actif, avec quelles règles ?** 🖥️ `sudo ufw status verbose`. Lis `Status` et `Default` (entrant et sortant).
12. **Risque des connexions entrantes ?** Elles peuvent atteindre un service vulnérable ou permettre une force brute.
13. **Pourquoi un filtrage strict sur un réseau public ?** Les autres machines sont **inconnues**. On bloque l'entrant par défaut et on autorise seulement le nécessaire.

**C. Mises à jour et services**

14. **Pourquoi mettre à jour ?** Pour corriger des **failles connues**, que les attaquants exploitent.
15. **Service en écoute et surface d'attaque ?** Chaque port ouvert est une **porte possible**. Plus il y en a, plus la surface est grande.
16. **Pourquoi analyser avant de désactiver ?** Un autre service peut en **dépendre**. On risque une panne.

## Exercice 4 : audit ⭐⭐
17. **Rôle de journald ?** Il **collecte et centralise** les journaux du noyau, des services et du système. On les lit avec `journalctl`.
18. **Rôle d'auditd ?** Il trace des actions **précises** selon des règles : quel utilisateur, quel programme, quel fichier. Les journaux classiques sont moins détaillés.
19. **Règle temporaire ou persistante ?** `auditctl` : perdue au **redémarrage**. `/etc/audit/rules.d/` : **conservée**.
20. **Risque sans journalisation ?** Pas de preuves : on ne peut ni détecter ni **reconstruire** l'attaque.

## Exercice 5 : événements ⭐⭐
**A. Authentification**

21. **Pourquoi plusieurs échecs rapprochés sont-ils suspects ?** Ils peuvent montrer une **force brute**.
22. **Erreur de saisie ou attaque ?**

| Erreur probable | Attaque probable |
|---|---|
| 1 à 3 échecs | Beaucoup d'échecs, très rapides |
| Un seul compte | Plusieurs comptes, parfois inexistants |
| IP et heure habituelles | IP inconnue, heure étrange |

23. **Utilité de l'IP et de l'horodatage ?** L'IP indique **d'où** vient la connexion. L'heure permet la **chronologie** et la corrélation. ⚠️ L'IP n'identifie pas toujours la vraie personne (VPN, machine piratée).

**B. Comptes**

24. **Compte non autorisé ?** C'est un moyen de **persistance** : l'attaquant revient avec un compte qui paraît normal.
25. **Pourquoi surveiller les groupes privilégiés ?** Un ajout à `sudo` donne des droits administrateur : **élévation de privilèges**.
26. **Une commande sudo réussie est-elle une attaque ?** **Non.** C'est souvent un travail normal. On vérifie **qui, quand, quelle commande et pourquoi**.
27. **Précautions avant de supprimer un compte ?** Vérifier son propriétaire, **sauvegarder** ses données, chercher ses processus et ses tâches Cron, garder les **preuves**. En enquête, on le **verrouille** d'abord.

## Exercice 6 : processus
28. **Parent et enfant ?** Le parent **lance** l'enfant. Le **PPID** de l'enfant est le PID du parent.
29. **Pourquoi surveiller les commandes ?** Pour détecter les abus, **enquêter** et respecter les règles de l'entreprise.
30. **Pourquoi `execve` produit-il tant d'événements ?** C'est l'appel système qui **lance un programme**. Un simple script peut en lancer des centaines.
31. **Que contient un événement d'audit ?** L'heure, **uid**, **auid**, PID et PPID, le programme (`exe`), le résultat (`success`) et la clé (`key`).

👉 **auid** = l'utilisateur de la connexion **d'origine**. Il reste le même après `sudo` : on sait donc qui est derrière root.

## Exercice 7 : Sysmon for Linux
32. **Pourquoi complète-t-il les autres ?** Il réunit processus, réseau et fichiers dans des événements **détaillés et structurés**.
33. **Quelles informations en plus sur un processus ?** Le chemin, la **ligne de commande**, l'utilisateur et le **processus parent**.
34. **Pourquoi adapter la configuration ?** Pour réduire le **bruit**, le stockage et la charge, et garder les événements utiles.
35. **Quand corréler ?** Par exemple : connexion SSH (`auth.log`) → programme lancé (Sysmon) → fichier modifié (auditd).

## La synthèse du rapport ⭐
**Le plan :** état du poste → événements produits → éléments suspects et **limites** → au moins **3 recommandations**.

Exemples, à choisir selon **tes résultats** :
| Si tu observes | Recommande |
|---|---|
| Pare-feu inactif | L'activer, avec l'entrant bloqué par défaut |
| Mises à jour en attente | Les installer |
| Root autorisé en SSH | `PermitRootLogin no` |
| Pas de règle d'audit | Règles persistantes sur les fichiers sensibles |

## ⚠️ Deux commandes du TP à corriger
**1. Le compte de test :** Ubuntu et Debian refusent en général les **majuscules** avec `adduser`. Utilise plutôt :
```bash
sudo adduser tp_soc_user
```
Garde ensuite ce nom dans les commandes `id`, `getent` et `deluser`.

**2. La suppression de la règle d'audit :** il manque `-p wa`. La règle doit être **identique** à celle créée :
```bash
sudo auditctl -W "$HOME/TP_Linux_Security/confidentiel.txt" -p wa -k tp_linux_file
```

> **💡 À comprendre**
>
> - Beaucoup de réponses reposent sur **trois idées** : moindre privilège, réduction de la surface d'attaque, traçabilité. Si tu bloques à l'examen, pars de l'une d'elles.
> - Le TP demande de ne **pas inventer** d'événements. Si Sysmon n'est pas installé, écris-le et présente une recherche documentaire : c'est accepté par l'énoncé.

## ✅ Avant de rendre le rapport
1. Fais un **snapshot** (copie de l'état de la VM) avant de commencer.
2. Ajoute une **capture** pour chaque manipulation importante.
3. Explique chaque résultat, pas seulement la commande.
4. Fais le **nettoyage** à la fin : compte, règle et dossier de test.
