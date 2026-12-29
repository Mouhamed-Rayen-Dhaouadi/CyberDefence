# Cours 3 : le SOC

## 1. C'est quoi ?
**SOC** = *Security Operations Center* : le centre qui **surveille, détecte, analyse et répond** aux incidents de sécurité, **24h/24 et 7j/7**.

👉 L'image : le **centre d'appels des pompiers**. Il surveille, reçoit les alertes, vérifie si c'est un vrai feu et envoie une équipe.

**Les 3 piliers ⭐ :**
| Pilier | Question |
|---|---|
| **Personnes** (*People*) | **Qui** travaille ? |
| **Processus** (*Process*) | **Comment** on travaille ? |
| **Technologies** (*Technology*) | **Avec quoi** ? |

## 2. Les personnes ⭐
| Niveau | Nom | Rôle |
|---|---|---|
| **Tier 1 (L1)** | *Alert Analyst* | Surveille les alertes et fait le **tri initial** (*triage*) |
| **Tier 2 (L2)** | *Incident Responder* | **Comprend** l'attaque et **limite** son impact |
| **Tier 3 (L3)** | *Threat Hunter* | **Cherche** les attaques cachées et améliore la détection |
| **Management** | *SOC Manager* | Gère l'efficacité et la **stratégie** du SOC |

👉 L'image, à l'hôpital : L1 = l'**accueil des urgences**, L2 = le **médecin**, L3 = le **spécialiste** qui cherche une maladie sans symptôme, Manager = le **directeur**.

Si L1 ne peut pas régler un cas, il le passe à L2 : c'est l'**escalade**.

## 3. Le processus : 8 étapes ⭐
Ce cycle est **inspiré du NIST** (organisme américain qui publie des normes).

| Étape | Ce qu'on fait |
|---|---|
| **1. Collecte des logs** | Récupérer les journaux (*logs* = traces d'activité) |
| **2. Surveillance** | Observer en continu |
| **3. Détection** | Repérer un incident possible avec des règles |
| **4. Classification** | Évaluer la gravité : vrai incident ou faux positif ? |
| **5. Investigation** | Comprendre l'origine, la portée et l'impact |
| **6. Réponse** | **Contenir** : agir vite pour limiter les dégâts |
| **7. Remédiation** | **Réparer** : supprimer la menace, corriger la faille, restaurer |
| **8. Retour d'expérience** | Apprendre pour s'améliorer (*Lessons Learned*) |

👉 **Exemple :** un PC envoie des données la nuit (1 à 3). L'alerte est jugée grave (4). On trouve un phishing (5). On isole le PC (6). On nettoie et on change le mot de passe (7). On forme les employés (8).

## 4. Les technologies : SIEM et SOAR ⭐
**SIEM** = *Security Information and Event Management*. Il **collecte** les données de tous les équipements, les **corrèle** (fait le lien entre elles) et crée des **alertes**. C'est le **cœur technologique** du SOC.

```
Trafic réseau, logs système, données des PC, infos sur les menaces…
                              ↓
                            SIEM
                              ↓
                           Alertes
```

**SOAR** = *Security Orchestration, Automation and Response* :
- **Orchestration** : faire travailler les outils ensemble.
- **Automation** : exécuter des tâches avec peu d'intervention humaine.
- **Response** : appliquer la réponse prévue, grâce à un **playbook** (une procédure écrite à l'avance).

| | SIEM | SOAR |
|---|---|---|
| **But principal** | **Détecter** et alerter | **Automatiser** la réponse |
| **Image** | L'alarme | Le plan d'urgence qui se lance seul |

Les deux sont **complémentaires**, et le SOAR **ne remplace pas** les analystes.

## 5. Les indicateurs (KPI) ⭐
**KPI** = un chiffre qui mesure l'efficacité.

| KPI | Ce qu'il mesure | Le but |
|---|---|---|
| **MTTD** (*Mean Time To Detect*) | Temps moyen pour **détecter** | ⬇️ Bas |
| **MTTR** (*Mean Time To Respond*) | Temps moyen pour **répondre** | ⬇️ Bas |
| **Taux de faux positifs** | Part des **fausses alertes** : reflète la **qualité des règles** | ⬇️ Bas |
| **Incidents détectés / résolus** | L'activité et les résultats | À comparer ensemble |
| **Disponibilité des outils** | Les outils fonctionnent-ils ? | ⬆️ Haute |
| **Couverture des actifs** | Part des machines **surveillées** | ⬆️ Haute |

```
10h00 : attaque  →  10h40 : détection  →  11h10 : réponse
        └ 40 min pour détecter ┘ └ 30 min pour répondre ┘
```
Le **MTTD** et le **MTTR** sont les **moyennes** de ces durées sur plusieurs incidents.

## 6. Les pièges d'examen ⚠️
| Ne confonds pas | La différence |
|---|---|
| **L2** et **L3** | L2 **réagit** à un incident / L3 **cherche** sans attendre d'alerte |
| **Réponse** et **remédiation** | Limiter les dégâts tout de suite / réparer |
| **Faux positif** et **faux négatif** (mon ajout) | Alerte **sans** attaque / attaque **sans** alerte |

> **💡 À comprendre**
>
> - **Trop de faux positifs est dangereux :** les analystes se fatiguent et peuvent rater la vraie alerte. Mais des règles trop strictes créent des faux négatifs. Il faut un **équilibre**.
> - Un nombre d'incidents détectés qui **augmente** n'est pas forcément mauvais : le SOC **voit** peut-être mieux. Un KPI ne se lit jamais seul.

## ✅ À retenir
1. SOC = surveiller, détecter, analyser, répondre, 24h/24 et 7j/7.
2. 3 piliers : personnes, processus, technologies.
3. L1 **trie**, L2 **enquête et répond**, L3 **chasse**, le Manager **dirige**.
4. SIEM = centralise et corrèle. SOAR = automatise avec des playbooks.
5. MTTD = détecter. MTTR = répondre.

## 🧠 Petit test
1. Une analyste cherche des traces d'attaque alors qu'aucune alerte n'existe. Quel niveau ?
2. On débranche un serveur infecté du réseau. Réponse ou remédiation ?
3. Trois attaques sont détectées après 20, 40 et 60 minutes. Quel est le MTTD ?
4. Un outil bloque automatiquement une adresse IP en suivant une procédure. SIEM ou SOAR ?
5. 90 alertes sur 100 sont fausses. Que faut-il améliorer ?

<details><summary>Réponses</summary>

1. **Tier 3** (Threat Hunter).
2. **Réponse** : on limite les dégâts, on n'a pas encore réparé.
3. (20 + 40 + 60) ÷ 3 = **40 minutes**.
4. **SOAR**, avec un playbook.
5. Les **règles de détection** : il y a trop de faux positifs.
</details>
