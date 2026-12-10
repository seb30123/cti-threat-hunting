# CTI Threat Intelligence 

![Status](https://img.shields.io/badge/Status-En%20cours-orange)

Repo Mapping MITRE ATT&CK sur des groupes de hackers réels.  
Chaque dossier contient un profil complet, un tableau de mapping TTPs, une layer ATT&CK Navigator et les sources utilisées.

---

## Groupes analysés

| Groupe | Origine | Motivation | Statut | Techniques mappées |
|--------|---------|------------|--------|-------------------|
| [APT28 / Fancy Bear](./groups/APT28-FancyBear/) |  Russie (GRU) | Espionnage / Sabotage | Complet | 20 |
| [APT44 / Sandsworm Team](./groups/APT44-SandSworm/) |  Russie (GRU) | Sabotage / Espionnage / Extorsion | Complet | 48 |
| [LockBit](./groups/LockBit/) |  International | Cybercrime |  Complet | 34 |
| [Lapsus$](./groups/Lapsus$/) |  UK/Brésil | Extorsion|   Complet | 26 |
| [Noname057](./groups/NoName057/) |  Russie | Hacktivist pro-russe / Sabotage |  Complet | 18 |
| [APT29 / Midnight Blizzard](./groups/APT29-MidnightBlizzard/) |  Russie (SVR) | Espionnage — opération orchestrée par IA (2026) |  Complet | 30 (2026) |
| [CyberAv3ngers / Shahid Kaveh](./groups/CyberAv3ngers/) |  Iran (IRGC-CEC) | Sabotage OT — attaque des frigos en France (2026) |  Complet | 40 (ICS + Ent.) |
| [Salt Typhoon](./groups/SaltTyphoon/) |  Chine | Espionnage télécom — ARTEX (2026) |  Complet | 62 |
| [LazarusGroup](./groups/LazarusGroup/) |  Corée du Nord | Espionnage / Sabotage / Extorsion |  Complet | 41 |
| Volt Typhoon |  Chine | * |  À faire | — |
| BlackCat/ ALPHV | * | * |  À faire | — |
| TA505 | * | *|  À faire | — |
| Cl0p | * | * |  À faire | — |

---

## Rapports transverses

| Rapport | Description |
|---------|-------------|
| [IA offensive et conflits géopolitiques (déc. 2026)](./reports/2026-12_IA-et-conflits.md) | Synthèse IA × Russie–Ukraine × Moyen-Orient × Chine, exposition de la France, techniques IA d'ATT&CK v20.1, recommandations |

> **Note ATT&CK :** les dossiers ajoutés en décembre 2026 utilisent **ATT&CK v20.1** (Stealth TA0005 / Defense Impairment TA0112). Les dossiers antérieurs utilisent encore des IDs révoqués (T1562.001 → T1685, T1070.001 → T1685.005, T1574.002 → T1574.001) : remapping à prévoir.

---

## Structure du repo

```
cti-threat-intelligence/
├── README.md                        ← Ce fichier
├── groups/
│   ├── APT28-FancyBear/
│   │   ├── README.md
│   │   ├── profile.md
│   │   ├── ttps-mapping.md
│   │   ├── gap-analysis.md
│   │   ├── navigator-layer.json
│   │   ├── iocs.csv
│   │   └── sources/links.md
|   |   └── MITRE_ATT&CK_LAYER_EXAMPLE/*.json
|   ├── APT28-FancyBear/
|   |   ├── README.md
|   |   ├── profile.md
|   |   ├── ttps-mapping.md
|   |   ├── gap-analysis.md
|   |   ├── navigator-layer.json
|   |   ├── iocs.csv
|   |   └── sources/links.md
|   |   └── MITRE_ATT&CK_LAYER_EXAMPLE/*.json
|   ├── LockBit/
|   |   ├── README.md
|   |   ├── profile.md
|   |   ├── ttps-mapping.md
|   |   ├── gap-analysis.md
|   |   ├── navigator-layer.json
|   |   ├── iocs.csv
|   |   └── sources/links.md
|   |   └── MITRE_ATT&CK_LAYER_EXAMPLE/*.json
|   ├── Lapsus$/
|   |   ├── README.md
|   |   ├── profile.md
|   |   ├── ttps-mapping.md
|   |   ├── gap-analysis.md
|   |   ├── navigator-layer.json
|   |   ├── iocs.csv
|   |   └── sources/links.md
|   |   └── MITRE_ATT&CK_LAYER_EXAMPLE/*.json
|   ├── Noname057/
|   |   ├── README.md
|   |   ├── profile.md
|   |   ├── ttps-mapping.md
|   |   ├── gap-analysis.md
|   |   ├── navigator-layer.json
|   |   ├── iocs.csv
|   |   └── sources/links.md
|   |   └── MITRE_ATT&CK_LAYER_EXAMPLE/*.json
|   ├── LazarusGroup/
|   |   ├── README.md
|   |   ├── profile.md
|   |   ├── ttps-mapping.md
|   |   ├── gap-analysis.md
|   |   ├── navigator-layer.json
|   |   ├── iocs.csv
|   |   └── sources/links.md
|   |   └── MITRE_ATT&CK_LAYER_EXAMPLE/*.json
│   └── (autres groupes à venir)
└── 
```
 
---
## Structure de la construction des fichiers :

La création de ces fichiers par groupe  commence par le téléchargement de la matrice MITRE présente dans le fichier [MITRE_ATT&CK_LAYER_EXAMPLE](./groups/APT28-FancyBear/MITRE_ATT&CK_LAYER_EXAMPLE/). Ensuite, nous ajoutons au fur et à mesure les sources que nous trouverons dans le fichier [links.md](./groups/APT28-FancyBear/sources/links.md) pour garder une trace de notre documentation. Après cela, nous allons structurer le contenu du groupe ciblé, au sein de [ttps-mapping.md](./groups/APT28-FancyBear/ttps-mapping.md) que nous avons trouvé sur le site MITRE ATT&CK, ce qui nous permettra de faire une comparaison avec ce que nous avons pu trouver durant les recherches. Tout cela sera présenté dans [gap_analysis.md](./groups/APT28-FancyBear/gap-analysis.md). Il y aura aussi les techniques trouvées durant nos recherches non référencées sur la matrice MITRE. Enfin, nous allons lister l'ensemble des IOCs trouvés dans un fichier csv [iocs.csv](./groups/APT28-FancyBear/iocs.csv) et faire le profil du groupe à l'aide des informations que l'on a récupérés [profile.md](./groups/APT28-FancyBear/profile.md). 


*Toutes les données sont issues de sources publiques.*
