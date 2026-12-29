# Cours 1 : les cybermenaces

## 1. Le panorama des cybermenaces
En anglais : ***Cyber Threat Landscape***. C'est **l'ensemble des menaces, des attaquants, des techniques et des vulnérabilités** qui peuvent toucher les systèmes, les réseaux et les données d'une organisation.

👉 L'image : la **carte des dangers** d'un quartier. Elle montre qui sont les voleurs, comment ils entrent et quelles portes sont fragiles.

**Pourquoi un SOC en a besoin :** pour **détecter** les attaques, **analyser** les alertes et **réagir** vite.

**Trois mots à ne pas confondre** (mon ajout, utile à l'écrit) :
| Mot | Sens | Image |
|---|---|---|
| **Vulnérabilité** | Une faiblesse | Une fenêtre mal fermée |
| **Menace** | Un danger possible | Un voleur dans le quartier |
| **Risque** | La probabilité que ça arrive et les dégâts causés | La chance d'être volé, et la perte |

## 2. Les 7 catégories ⭐
| Catégorie | En une phrase | Exemple |
|---|---|---|
| **1. Malware** | Un logiciel malveillant qui compromet un système | Il vole les mots de passe enregistrés |
| **2. Phishing** (hameçonnage) | Un faux message qui imite une entreprise de confiance | Un faux e-mail Microsoft demande ton mot de passe |
| **3. Intrusion** | Entrer dans un système sans autorisation | Connexion à un serveur depuis un pays inhabituel |
| **4. DDoS** | Noyer un service sous le trafic pour le rendre indisponible | Un site de vente devient inaccessible |
| **5. Mouvement latéral** | Passer d'une machine piratée à une autre, dans le même réseau | Du PC d'un employé vers un serveur interne |
| **6. Élévation de privilèges** | Obtenir plus de droits qu'au départ | Un compte standard devient administrateur |
| **7. Exfiltration** | Envoyer des données volées vers l'extérieur | Copie de fichiers confidentiels vers un serveur externe |

**Les malwares cités dans le cours :**
- **Cheval de Troie** : il se cache dans un logiciel qui a l'air normal.
- **Ransomware** : il bloque tes fichiers et demande une rançon.
- **Logiciel espion** (*spyware*) : il te surveille en secret.
- **Infostealer** : il vole des informations, comme les mots de passe.

**Les 3 portes d'entrée d'une intrusion :** une **vulnérabilité**, un **mot de passe compromis** ou une **mauvaise configuration**.

## 3. Comment elles s'enchaînent
Une vraie attaque combine souvent plusieurs catégories :
```
Phishing → Malware → Élévation de privilèges → Mouvement latéral → Exfiltration
(entrer)   (s'installer)  (devenir admin)       (aller plus loin)    (voler)
```
👉 L'image : un voleur trompe le gardien, entre, vole le passe-partout, visite les autres bureaux, puis sort avec les dossiers.

## 4. Les pièges d'examen ⚠️
| Ne confonds pas | La différence |
|---|---|
| **Mouvement latéral** et **élévation de privilèges** | Changer de **machine** / gagner des **droits** |
| **Intrusion** et **exfiltration** | L'attaquant **entre** / les données **sortent** |
| **DDoS** et les autres | Le but est de **bloquer** le service, pas de voler |

> **💡 À comprendre**
>
> - Chaque étape laisse une **trace différente**. Tu les retrouveras au cours 11 : échec de connexion Windows = événement **4625**, privilèges spéciaux donnés à une session = **4672**.
> - Le SOC n'a pas besoin de tout voir : **détecter une seule étape** peut suffire à arrêter l'attaque avant le vol des données.

## ✅ À retenir
1. Panorama = menaces + attaquants + techniques + vulnérabilités.
2. 7 catégories : malware, phishing, intrusion, DDoS, mouvement latéral, élévation de privilèges, exfiltration.
3. Latéral = autre **machine**. Élévation = plus de **droits**. Exfiltration = données qui **sortent**.
4. DDoS = le service devient **indisponible**.

## 🧠 Petit test
Quelle est la catégorie ?
1. Un pirate utilise le compte d'un employé pour passer de son PC au serveur de fichiers.
2. Un SMS de « ta banque » te demande ton code.
3. Un utilisateur simple exploite une faille et devient administrateur.
4. À 3 h du matin, 40 Go de données partent vers un serveur inconnu.
5. Quelle est la différence entre une vulnérabilité et une menace ?

<details><summary>Réponses</summary>

1. **Mouvement latéral** : il change de machine.
2. **Phishing**, ici par SMS.
3. **Élévation de privilèges** : il gagne des droits.
4. **Exfiltration** probable : il faut enquêter pour confirmer.
5. La vulnérabilité est une **faiblesse** du système. La menace est un **danger** qui peut l'exploiter.
</details>
