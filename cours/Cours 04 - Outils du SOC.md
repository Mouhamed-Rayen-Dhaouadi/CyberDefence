# Cours 4 : les outils du SOC

## 1. EDR, NDR, XDR ⭐
Ces trois outils font la même chose, **détecter et répondre** (*Detection and Response*), mais pas au même endroit.

| Outil | Ce qu'il surveille | Exemples |
|---|---|---|
| **EDR** (*Endpoint*) | Les **terminaux** : PC, serveurs | Microsoft Defender for Endpoint, CrowdStrike Falcon, SentinelOne |
| **NDR** (*Network*) | Le **trafic réseau** | Darktrace, Vectra AI, Zeek |
| **XDR** (*Extended*) | **Plusieurs sources** : terminaux, réseau, e-mails, cloud | Cortex XDR, Trend Micro XDR, Microsoft Defender XDR |

👉 L'image : EDR = un **garde dans chaque bureau**, NDR = les **caméras des couloirs**, XDR = la **salle de contrôle** qui réunit tout.

## 2. IDS et IPS ⭐
| | IDS (*Intrusion Detection System*) | IPS (*Intrusion Prevention System*) |
|---|---|---|
| **Action** | **Détecte** et alerte | Détecte et **bloque** |
| **Image** | Une alarme | Un garde qui ferme la porte |

**Les 2 méthodes de détection :**
| Méthode | Principe | Limite |
|---|---|---|
| **Par signature** | Compare avec des attaques **connues** | Rate souvent les attaques nouvelles |
| **Par anomalie** | Repère ce qui n'est **pas normal** | Crée plus de faux positifs |

**Outils :** Suricata, Snort, Zeek.

## 3. Le firewall (pare-feu)
Il **autorise ou refuse** les communications selon des règles : adresse IP, port, protocole, parfois application.

- Il filtre le trafic **entrant et sortant**.
- Il sépare le **LAN** (réseau interne), la **DMZ** (zone des serveurs visibles de l'extérieur) et le **WAN** (Internet).
- Il **enregistre** les connexions autorisées ou bloquées.

**Outils :** FortiGate, Palo Alto NGFW, Cisco Secure Firewall, pfSense.

## 4. La Threat Intelligence
C'est le **renseignement sur les menaces** : elle donne du **contexte** aux alertes.

| | IOC ⭐ | TTP ⭐ |
|---|---|---|
| **Sens** | *Indicators of Compromise* : les **traces** | *Tactics, Techniques and Procedures* : les **méthodes** |
| **Exemples** | IP, domaine, URL, empreinte de fichier (*hash*) | Phishing, puis vol de mots de passe |
| **Image** | L'empreinte du voleur | Sa façon de travailler |

**Ressources :** MITRE ATT&CK, MISP, OpenCTI, VirusTotal.

## 5. Les sources de logs
| Source | Ce qu'on y voit |
|---|---|
| **Système** (Windows, Linux) | Connexions, processus, changements de droits |
| **Active Directory / IAM** (gestion des identités) | Échecs de connexion, comptes créés, groupes modifiés |
| **Firewall** | Flux autorisés ou bloqués |
| **IDS/IPS** | Scans, signatures d'attaque |
| **EDR / antivirus** | Malwares, exécutions suspectes |
| **Serveur Web** | Requêtes HTTP, erreurs |
| **Applications, bases de données** | Accès refusés, opérations sensibles |
| **Cloud** | Ressources modifiées, accès inhabituels |
| **DNS, proxy, VPN** | Sites demandés, connexions à distance |

Un bon log est **pertinent**, bien **horodaté** (heure exacte), **intègre** (non modifié) et **conservé** assez longtemps.

## 6. La chaîne complète ⭐
```
1. Sources de logs  → firewall, serveurs, AD, EDR, IDS/IPS
2. SIEM             → centralise, corrèle, crée l'alerte
3. Investigation    → preuves + Threat Intelligence
4. SOAR             → automatise et coordonne la réponse
5. EDR/Firewall/IPS → isole le PC, bloque le flux
```
👉 Phrase pour l'examen : « Ces outils ne sont pas concurrents, ils sont **complémentaires**. »

> **💡 À comprendre**
>
> - L'EDR, le firewall et l'IPS sont **au début et à la fin** de la chaîne : ils fournissent les logs, puis ils appliquent la réponse.
> - Un attaquant change facilement d'adresse **IP** (IOC), mais difficilement de **méthode** (TTP). Détecter les TTP est donc plus durable.

## ✅ À retenir
1. EDR = terminaux, NDR = réseau, XDR = plusieurs sources.
2. IDS **alerte**, IPS **bloque**.
3. Signature = connu. Anomalie = inhabituel.
4. IOC = traces. TTP = méthodes.
5. Logs → SIEM → investigation → SOAR → blocage.
