# Questions d'entraînement

J'ai inventé ces questions à partir des cours : je ne connais pas le format exact de l'examen. Réponds d'abord **sans regarder**, puis vérifie avec le corrigé à la fin.

**Barème :** partie A sur 20 (1 point par question), partie B sur 20 (2 points par question), partie C sur 20 (10 points par cas).

## Partie A : QCM
Une seule bonne réponse par question.

**1.** Un attaquant passe d'un PC piraté à un serveur interne. C'est :  
A. Une exfiltration · B. Une élévation de privilèges · C. Un mouvement latéral · D. Un DDoS

**2.** Qui cherche les attaques cachées sans attendre une alerte ?  
A. Tier 3 · B. Tier 1 · C. Tier 2 · D. SOC Manager

**3.** Quelle méthode a le plus de chances de repérer une attaque nouvelle ?  
A. Par signature · B. Par hash connu · C. Par liste d'IP bloquées · D. Par anomalie

**4.** Où travaillent le noyau et ses pilotes ?  
A. En User Mode · B. En Kernel Mode · C. Dans le registre · D. Dans la DMZ

**5.** `winword.exe` a lancé `powershell.exe`. Que faire d'abord ?  
A. Rien, c'est toujours normal · B. Supprimer PowerShell · C. Réinstaller Windows · D. Examiner la commande et le document

**6.** Quelle permission NTFS permet de changer les permissions d'un dossier ?  
A. Write · B. Modify · C. Full Control · D. Read

**7.** Quelle clé `Run` concerne tous les utilisateurs du PC ?  
A. HKCU · B. HKLM · C. HKCR · D. HKCC

**8.** À quoi Windows attache-t-il les droits d'un compte ?  
A. Au SID · B. Au nom · C. Au PID · D. À l'adresse IP

**9.** Quel outil évalue la sécurité d'Active Directory ?  
A. Lynis · B. ClamAV · C. PingCastle · D. UFW

**10.** Quel événement indique la création d'un compte ?  
A. 4625 · B. 4720 · C. 4688 · D. 4697

**11.** Quel ID Sysmon correspond à une connexion réseau ?  
A. 3 · B. 1 · C. 11 · D. 5

**12.** Dans MITRE ATT&CK, une tactique est :  
A. Une adresse IP · B. Un antivirus · C. Une règle de pare-feu · D. L'objectif de l'attaquant

**13.** Quel port utilise le DNS ?  
A. 22 · B. 53 · C. 80 · D. 443

**14.** Quelle commande lance SSH à chaque démarrage du PC ?  
A. `systemctl start ssh` · B. `systemctl status ssh` · C. `systemctl enable ssh` · D. `systemctl restart ssh`

**15.** Que vaut `rwxr-x---` en chiffres ?  
A. 640 · B. 755 · C. 777 · D. 750

**16.** Quel fichier contient les hachages des mots de passe ?  
A. `/etc/shadow` · B. `/etc/passwd` · C. `/etc/crontab` · D. `/etc/ssh/sshd_config`

**17.** Quel composant verrouille un compte après plusieurs échecs ?  
A. pam_pwquality · B. UFW · C. pam_faillock · D. Lynis

**18.** Quel niveau de log est le plus grave ?  
A. 7 · B. 0 · C. 4 · D. 3

**19.** Quel outil cherche des rootkits ?  
A. rkhunter · B. UFW · C. crontab · D. top

**20.** Selon la procédure du cours, que faire en premier sur une machine infectée ?  
A. Supprimer le malware · B. Restaurer le système · C. Installer les mises à jour · D. Isoler la machine

## Partie B : questions courtes
Réponds en 2 ou 3 phrases.

**1.** Quelle est la différence entre un SIEM et un SOAR ?

**2.** Une attaque commence à 14h00, elle est détectée à 14h50, et la réponse arrive à 15h10. Combien de temps pour détecter, et combien pour répondre après la détection ?

**3.** Pourquoi Windows sépare-t-il le User Mode et le Kernel Mode ?

**4.** Explique le principe du moindre privilège avec un exemple.

**5.** Quelle est la différence entre authentification et autorisation ?

**6.** Cite trois endroits à vérifier sous Windows pour trouver une persistance.

**7.** Définis le hardening et cite trois mesures.

**8.** Pourquoi les horloges des machines doivent-elles être synchronisées ?

**9.** Que fait cette commande : `sudo auditctl -w /etc/sudoers -p wa -k sudo_conf` ?

**10.** Quelle est la différence entre `systemctl start` et `systemctl enable` ?

## Partie C : cas pratiques

**Cas 1 : le poste Windows**
```
02:10  4625 × 80   compte : comptable   source : 10.0.0.77
02:14  4624        compte : comptable   source : 10.0.0.77
02:15  4672        compte : comptable
02:18  4720        nouveau compte : support_it
02:19  4732        support_it ajouté au groupe Administrators
02:25  4697        nouveau service : WinUpdt
```
a) Raconte l'attaque dans l'ordre.  
b) Quelle technique MITRE correspond au début ?  
c) Quels sont les deux moyens de persistance possibles ?  
d) Que fait le SOC ? Donne 4 actions.  
e) Donne 2 mesures pour éviter que cela recommence.

**Cas 2 : le serveur Linux**
```
$ crontab -l
*/10 * * * * /tmp/.sys/update.sh

$ ps -eo pid,ppid,user,comm
3120   2990   www-data   sh
2990    850   www-data   apache2

$ sudo ss -tunp
ESTAB  192.168.1.20:51544  →  203.0.113.9:4444  users:(("sh",pid=3120))
```
a) Que fait la tâche Cron, et pourquoi est-elle suspecte ?  
b) Quel est le parent de `sh`, et pourquoi est-ce anormal ?  
c) Que peut représenter l'adresse `203.0.113.9` ?  
d) Par où l'attaquant est-il probablement entré ?  
e) Donne les 6 étapes de la réponse.

## Corrigé

**Partie A**

| Question | Réponse | Pourquoi |
|---|---|---|
| 1 | **C** | On change de machine |
| 2 | **A** | Le Tier 3 est le *Threat Hunter* |
| 3 | **D** | La signature connaît surtout les attaques déjà vues |
| 4 | **B** | Ils ont des droits très élevés |
| 5 | **D** | Le parent est inhabituel : on vérifie avant de conclure |
| 6 | **C** | Modify ne permet pas de changer les permissions |
| 7 | **B** | LM = *Local Machine* |
| 8 | **A** | Le SID est l'identifiant unique |
| 9 | **C** | Lynis est pour Unix/Linux |
| 10 | **B** | 4625 = échec, 4688 = processus, 4697 = service |
| 11 | **A** | 1 = processus, 11 = fichier |
| 12 | **D** | La technique est la méthode |
| 13 | **B** | 22 = SSH, 80 = HTTP, 443 = HTTPS |
| 14 | **C** | `start` agit seulement maintenant |
| 15 | **D** | 7 = rwx, 5 = r-x, 0 = --- |
| 16 | **A** | `/etc/passwd` contient les infos des comptes |
| 17 | **C** | pam_pwquality vérifie la qualité |
| 18 | **B** | 0 = Emergency |
| 19 | **A** | chkrootkit le fait aussi |
| 20 | **D** | On limite d'abord la propagation |

**Partie B**

1. Le **SIEM** centralise les logs, les corrèle et crée des alertes. Le **SOAR** automatise la réponse avec des playbooks. Ils sont complémentaires.
2. **50 minutes** pour détecter et **20 minutes** pour répondre. Le MTTD et le MTTR sont les **moyennes** de ces durées sur plusieurs incidents.
3. Pour **contrôler l'accès** aux ressources, **renforcer la sécurité** et **améliorer la stabilité**.
4. Donner seulement les droits nécessaires. Exemple : un comptable lit les factures, mais n'est pas administrateur de son PC.
5. L'authentification vérifie **qui** tu es. L'autorisation décide **ce que** tu peux faire.
6. Les clés **Run** du registre, les **services** et les **tâches planifiées**.
7. Renforcer un système en **réduisant sa surface d'attaque** et en limitant l'exploitation des vulnérabilités. Exemples : mises à jour, services inutiles désactivés, pare-feu actif.
8. Pour reconstruire la **chronologie** exacte d'une attaque sur plusieurs machines.
9. Elle surveille `/etc/sudoers` : les **écritures** (w) et les changements d'**attributs** (a). La clé `sudo_conf` sert à retrouver les événements.
10. `start` lance le service **maintenant**. `enable` le lance **à chaque démarrage** du système.

**Partie C, cas 1**

- **a)** 80 échecs, puis une connexion réussie : une force brute a probablement trouvé le mot de passe. La session reçoit des privilèges spéciaux. L'attaquant crée `support_it`, le met dans les administrateurs, puis installe un service.
- **b)** Force brute, **T1110**.
- **c)** Le compte `support_it` et le service `WinUpdt`, dont le nom imite Windows Update.
- **d)** Isoler le poste, garder les journaux, désactiver `support_it` et changer le mot de passe de `comptable`, puis analyser le service et la machine `10.0.0.77`.
- **e)** Par exemple : verrouillage du compte après plusieurs échecs et **MFA**. Et retirer les droits administrateur au compte `comptable` : c'est le moindre privilège.

**Partie C, cas 2**

- **a)** Elle lance un script **toutes les 10 minutes**. Il est dans `/tmp`, dans un dossier **caché** (`.sys`), avec un nom rassurant : c'est une persistance possible.
- **b)** Le parent est `apache2` (PID 2990). Un serveur Web ne lance normalement pas un Shell de cette façon.
- **c)** Un serveur **C2** (commande et contrôle) possible, car le Shell communique avec lui.
- **d)** Probablement par une **faille de l'application Web**, car le Shell tourne avec le compte du serveur Web (`www-data`).
- **e)** Isoler, préserver les preuves, identifier le processus, chercher la persistance, éradiquer, puis restaurer et renforcer.

## Ton score
| Total sur 60 | Conseil |
|---|---|
| **50 et plus** | Tu es prêt·e : relis seulement les pièges |
| **35 à 49** | Refais les cours des questions ratées |
| **Moins de 35** | Relis le résumé, puis recommence dans 2 jours |
