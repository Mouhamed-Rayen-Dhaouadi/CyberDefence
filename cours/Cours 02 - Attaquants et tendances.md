# Cours 2 : les attaquants et les tendances

## 1. C'est quoi un agent de menace ?
En anglais : ***threat actor***. C'est **la personne ou le groupe qui est derrière une attaque**.

👉 Le cours 1 répondait à « **quoi ?** ». Ici, on répond à « **qui ?** » et « **pourquoi ?** ».

## 2. Les 8 agents de menace ⭐
| Agent | Motivation | Exemple |
|---|---|---|
| **Cybercriminels** | L'argent | Un ransomware avec demande de rançon (**LockBit**) |
| **États-nations (APT)** | Espionnage, sabotage, influence politique | Espionner un ministère étranger (**APT28**) |
| **Hacktivistes** | Une cause politique ou une idée | Modifier la page d'un site officiel pour protester (**Anonymous**) |
| **Menaces internes** (*insiders*) | Vengeance, profit, **négligence** | Un employé copie la base clients avant de partir |
| **Script kiddies** | Curiosité, défi, célébrité | Un étudiant lance un outil trouvé sur Internet sans le comprendre |
| **Cyberterroristes** | Créer la peur, perturber | Attaquer l'énergie, les transports ou la santé |
| **Concurrents industriels** | Espionnage économique | Voler un secret de fabrication |
| **Organisations criminelles** | L'argent, à **grande échelle** | Phishing massif pour voler des identifiants bancaires |

**APT** = *Advanced Persistent Threat*, une menace **avancée** (bons moyens techniques) et **persistante** (elle reste cachée longtemps).

## 3. Les 6 « chapeaux » ⭐
La couleur indique **l'intention** du hacker et s'il a une **autorisation**.

| Chapeau | Ce qu'il fait | Threat actor ? |
|---|---|---|
| ⚪ **White Hat** | Teste la sécurité **avec autorisation** (*pentester* = testeur d'intrusion) | Généralement non |
| ⚫ **Black Hat** | Attaque **illégalement** pour voler ou nuire | **Oui** |
| 🔘 **Gray Hat** | Cherche des failles **sans autorisation**, mais sans vouloir clairement nuire | **Ça dépend** |
| 🔵 **Blue Hat** | Testeur **externe invité avant la sortie** d'un logiciel | Non |
| 🔴 **Red Hat** | Traque les Black Hats, parfois avec des méthodes **offensives** | Généralement non |
| 🟢 **Green Hat** | **Débutant** qui apprend (Hack The Box, TryHackMe) | Non |

👉 L'image, avec ta maison :
- **White** : le serrurier que tu paies pour tester ta porte.
- **Black** : le cambrioleur.
- **Gray** : un inconnu qui force ta porte, puis te dit « elle est fragile ».

## 4. Les tendances en 2026
Le cours cite le rapport **ENISA Threat Landscape 2026** (ENISA = l'agence européenne de cybersécurité), qui porte sur les incidents de 2025.

| Tendance | En quelques mots |
|---|---|
| **Ransomware** | Bloquer les fichiers contre une rançon |
| **DDoS** | Rendre un service indisponible |
| **Intelligence artificielle** | Par exemple, écrire de faux messages plus crédibles |
| **Vulnérabilités non corrigées** | Des mises à jour qui n'ont pas été installées |
| **Chaîne d'approvisionnement** (*supply chain*) | Pirater un **fournisseur** pour atteindre ses clients |

**Les technologies les plus ciblées :** Cloud (AWS, Azure, Google Cloud), Microsoft 365, Active Directory, VPN, API REST, Docker et Kubernetes, objets connectés (IoT).

👉 **Pour les retenir :** beaucoup donnent accès à **plusieurs systèmes ou comptes à la fois**. Active Directory, par exemple, gère les comptes de toute l'entreprise.

## 5. Les pièges d'examen ⚠️
| Ne confonds pas | La différence |
|---|---|
| **White** et **Gray** | Avec autorisation / **sans** autorisation |
| **White** et **Blue** | Tests de sécurité en général / invité **avant la mise en production** |
| **Script kiddie** et **Green Hat** | Attaque sans comprendre / **apprend** légalement |
| **Hacktiviste** et **cyberterroriste** | Défendre une cause / créer la **peur** |
| **Cybercriminel** et **État-nation** | Argent / espionnage et politique |

⚠️ Une menace interne n'est **pas toujours volontaire** : la négligence compte aussi.

> **💡 À comprendre**
>
> - **La motivation aide l'enquête.** Des fichiers chiffrés avec une rançon font penser à un cybercriminel. Un accès discret pendant des mois fait plutôt penser à une APT. Ce sont des **indices**, pas des preuves.
> - **L'insider est difficile à détecter**, car il a déjà un compte et des droits valides. D'où le principe du **moindre privilège** (cours 9) : donner seulement les droits nécessaires.

## ✅ À retenir
1. Threat actor = **qui** attaque. Sa motivation = **pourquoi**.
2. Cybercriminel = argent, État-nation = espionnage, hacktiviste = idéologie, insider = de l'intérieur.
3. White = autorisé, Black = malveillant, Gray = sans autorisation, Blue = avant la sortie, Red = contre les Black Hats, Green = débutant.
4. 5 tendances : ransomware, DDoS, IA, failles non corrigées, supply chain.

## 🧠 Petit test
1. Un groupe reste caché 8 mois dans le réseau d'un ministère et copie des documents. Quel agent est le plus probable ?
2. Un employé envoie par erreur un fichier confidentiel à la mauvaise personne. Est-ce une menace interne ?
3. Une banque paie une experte pour attaquer son site. Quel chapeau ?
4. Des pirates modifient la mise à jour d'un logiciel utilisé par 500 entreprises. Quelle tendance ?
5. Pourquoi un Gray Hat peut-il avoir des problèmes avec la loi, même s'il veut aider ?

<details><summary>Réponses</summary>

1. Un **État-nation (APT)** : discret, long, et le but est l'espionnage.
2. **Oui**, par négligence.
3. **White Hat** : elle a l'autorisation.
4. Une attaque de la **chaîne d'approvisionnement**.
5. Parce qu'il teste le système **sans autorisation**.
</details>
