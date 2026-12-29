# Résumé complet

Le fil conducteur de toute la matière : **comprendre → protéger → surveiller → enquêter**.

## 1. Les menaces et les attaquants (cours 1 et 2)
**Vulnérabilité** = faiblesse. **Menace** = danger possible. **Risque** = probabilité et dégâts.

**La chaîne classique d'une attaque :**
```
Phishing → Malware → Élévation de privilèges → Mouvement latéral → Exfiltration
```
Les 2 autres catégories : **intrusion** (entrer sans autorisation) et **DDoS** (rendre un service indisponible).

| Attaquant | Motivation principale |
|---|---|
| **Cybercriminel** | Argent |
| **État-nation (APT)** | Espionnage, sabotage, politique |
| **Hacktiviste** | Une cause |
| **Insider** | Vengeance, profit ou négligence |
| **Script kiddie** | Curiosité, défi |
| **Cyberterroriste** | Créer la peur |

**Chapeaux :** White = autorisé · Black = malveillant · Gray = sans autorisation · Blue = invité avant la sortie · Red = traque les Black Hats · Green = débutant.

## 2. Le SOC et ses outils (cours 3 et 4)
**SOC** = surveiller, détecter, analyser, répondre, 24h/24. **3 piliers :** personnes, processus, technologies.

| Rôle | Mission |
|---|---|
| **Tier 1** | Trie les alertes |
| **Tier 2** | Enquête et répond |
| **Tier 3** | Cherche les attaques cachées |
| **Manager** | Dirige |

**Les 8 étapes :** collecte → surveillance → détection → classification → investigation → réponse → remédiation → retour d'expérience.

| Outil | En un mot |
|---|---|
| **SIEM** | Centralise, corrèle, alerte |
| **SOAR** | Automatise la réponse (playbooks) |
| **EDR / NDR / XDR** | Terminaux / réseau / plusieurs sources |
| **IDS / IPS** | Alerte / bloque |
| **Firewall** | Autorise ou refuse le trafic |

**MTTD** = temps moyen pour détecter. **MTTR** = temps moyen pour répondre.
**Signature** = attaque connue. **Anomalie** = comportement inhabituel.
**IOC** = traces (IP, hash). **TTP** = méthodes.

## 3. Comprendre Windows (cours 5 à 9)
| Sujet | L'essentiel |
|---|---|
| **Architecture** | User Mode (applications) → appel système → Kernel Mode (noyau, pilotes) |
| **Processus** | PID = son numéro, PPID = celui du parent |
| **Service / tâche planifiée** | Arrière-plan / déclencheur + action |
| **NTFS** | Read < Write < Modify < Full Control. ACL = liste, ACE = une ligne |
| **Registre** | HKLM = machine, HKCU = utilisateur connecté, `Run` = démarrage automatique |
| **Comptes** | Standard < Administrateur < SYSTEM. Droits liés au **SID** |
| **Active Directory** | DC = serveur qui authentifie, GPO = règle pour beaucoup de PC |

**Authentification** = qui es-tu ? **Autorisation** = qu'as-tu le droit de faire ?

## 4. Protéger Windows (cours 10)
| Protection | Rôle |
|---|---|
| **UAC** | Confirme les actions sensibles |
| **Pare-feu** | 3 profils : Domain, Private, Public |
| **Antivirus Defender** | Cherche les malwares |
| **Verrouillage du compte** | Freine la force brute |
| **EFS / BitLocker** | Chiffre des fichiers / un disque entier |
| **PingCastle** | Évalue Active Directory |
| **Defender Vulnerability Management** | Évalue les postes |

**Hardening** (durcissement) = réduire la surface d'attaque et limiter l'exploitation des vulnérabilités.

## 5. Surveiller Windows (cours 11) ⭐⭐
| ID | Sens |
|---|---|
| **4624 / 4625** | Connexion réussie / échouée |
| **4672** | Privilèges spéciaux |
| **4688** | Processus créé |
| **4697** | Service installé |
| **4720** | Compte créé |
| **4728 / 4732** | Membre ajouté à un groupe |
| **Sysmon 1 / 3 / 11** | Processus / réseau / fichier |

**MITRE ATT&CK :** tactique = **pourquoi**, technique = **comment**. Force brute = **T1110**.

⚠️ Sans audit activé, pas d'événement.

## 6. Comprendre Linux (cours 12 à 14)
```
User Space → appels système → Kernel Space → matériel
```
**Ports :** 21 FTP · 22 SSH · 23 Telnet · 25 SMTP · 53 DNS · 67/68 DHCP · 80 HTTP · 110 POP3 · 123 NTP · 143 IMAP · 161/162 SNMP · 389 LDAP · 443 HTTPS.

| Besoin | Commande |
|---|---|
| Voir les processus | `ps aux` (photo), `top` (temps réel) |
| Voir parent et enfant | `ps -eo pid,ppid,comm` |
| Démarrer maintenant / au démarrage | `systemctl start` / `systemctl enable` |
| Voir les ports en écoute | `sudo ss -tulpn` |
| Changer les droits / le propriétaire | `chmod` / `chown` |

**Permissions :** r = 4, w = 2, x = 1, dans l'ordre propriétaire, groupe, autres. Exemple : `754` = `rwxr-xr--`.

**Fichiers sensibles :** `/etc/passwd` (comptes), `/etc/shadow` (hachages), `/etc/sudoers` (sudo), `/etc/ssh/sshd_config` (SSH), `/etc/crontab` (tâches).

## 7. Protéger Linux (cours 15)
| Protection | Rôle |
|---|---|
| **sudo** | Droits élevés pour une commande |
| **pam_pwquality / pam_faillock** | Qualité du mot de passe / verrouillage |
| **SSH** | `PermitRootLogin no`, clés plutôt que mots de passe |
| **UFW** | Pare-feu simple |
| **Lynis** | Audit et conseils, sans garantie |

## 8. Surveiller Linux et enquêter (cours 16 et 17) ⭐⭐
**Une ligne de log :** quand, quelle machine, quel programme, quoi.
**Fichiers :** `auth.log` = connexions, `syslog` = général, `kern.log` = noyau.
**Gravité :** de **0** (le plus grave) à **7** (le moins grave).

**Outils :** ClamAV = antivirus · chkrootkit et rkhunter = rootkits · Auditd = trace · Wazuh = SIEM.
```bash
sudo auditctl -w /etc/ssh/sshd_config -p wa -k ssh_config
```

**La réponse à un incident :**
```
Isoler → Préserver les preuves → Identifier → Chercher la persistance → Éradiquer → Restaurer
```

## 9. Windows et Linux côte à côte ⭐⭐
| Idée | Windows | Linux |
|---|---|---|
| **Compte très puissant** | SYSTEM, Administrateur | root |
| **Droits élevés ponctuels** | UAC | sudo |
| **Connexion échouée** | 4625 | `Failed password` |
| **Connexion réussie** | 4624 | `Accepted password` ou `publickey` |
| **Permissions** | ACL NTFS | rwx et ACL |
| **Tâche automatique** | Tâche planifiée | Cron |
| **Services** | `services.msc` | `systemctl` |
| **Pare-feu** | Microsoft Defender | UFW |
| **Trace détaillée** | Sysmon | Auditd, Sysmon for Linux |
| **Lire les journaux** | Observateur d'événements | `/var/log/`, `journalctl` |

## 10. Les 5 idées à placer dans une réponse ⭐
1. **Moindre privilège** : seulement les droits nécessaires.
2. **Surface d'attaque** : fermer ce qui ne sert pas.
3. **Défense en profondeur** : plusieurs protections, pas une seule.
4. **Traçabilité** : sans journaux, pas d'enquête.
5. **Contexte** : un événement seul est un indice, pas une preuve.

> **💡 À comprendre**
>
> - Le tableau Windows / Linux divise ton travail par deux : apprends **l'idée**, puis les deux noms.
> - La fiche du module annonce aussi la **surveillance réseau** (Wireshark, CVE/CVSS). Je n'ai pas trouvé ce chapitre sur Blackboard : demande à ton enseignant s'il est à l'examen.
