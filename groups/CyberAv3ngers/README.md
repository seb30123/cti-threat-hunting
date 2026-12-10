# CyberAv3ngers / Shahid Kaveh (IRGC-CEC) — CTI Profile (focus IA & OT, 2026)

| Champ | Valeur |
|-------|--------|
| **Nom** | CyberAv3ngers |
| **Aliases** | Soldiers of Soloman (MITRE) · **GreenJuliett** (Recorded Future) · **Bauxite** · persona de l'unité **Shahid Kaveh** |
| **Type** | APT étatique iranien sous persona « hacktiviste » — sabotage OT/ICS, opérations psychologiques |
| **Rattachement** | Unité **Shahid Kaveh** du Centre électronique et cyber du CGRI (**IRGC-CEC**) — attribution officielle française du 9 nov. 2026 |
| **ID MITRE** | [G1027](https://attack.mitre.org/groups/G1027/) (**ATT&CK for ICS**) · backdoor [IOControl S9046](https://attack.mitre.org/software/S9046/) · campagne [C0031](https://attack.mitre.org/campaigns/C0031/) (Unitronics) |
| **Actif depuis** | 2020 au moins |
| **Théâtre** | Guerre États-Unis/Israël–Iran (depuis le 28 févr. 2026) ; Golfe ; **Europe et France** |

> **Pourquoi ce groupe maintenant :** dans la nuit du **11 au 12 octobre 2026**, les consignes de dégivrage de contrôleurs de froid ont été modifiées sur **environ 700 sites en France** : grande distribution, boucheries, un abattoir, des usines agroalimentaires. Bilan : au moins 15 départs de feu et des pertes estimées à plusieurs dizaines de millions d'euros. Le **9 novembre**, le C4 (ANSSI, COMCYBER, DGA, DGSE, DGSI) a attribué l'attaque à l'unité **Shahid Kaveh** de l'IRGC-CEC. Le parquet de Paris a ouvert une information judiciaire et l'Iran rejette l'accusation. Recorded Future suit sous le nom **GreenJuliett** un élément probable de cette unité, qui **intègre l'IA à sa chaîne d'attaque OT** : passerelle LiteLLM, échanges avec une infrastructure hébergeant Claude.

## Résumé

CyberAv3ngers est le visage « hacktiviste » d'une unité militaire iranienne spécialisée dans les équipements industriels exposés sur Internet : automates (Unitronics en 2023), HMI, superviseurs de froid, pare-feu de bordure OT. Son mode opératoire est techniquement simple : moteur de recherche d'actifs (FOFA), identifiants faibles ou par défaut, interface web du superviseur, modification de paramètres. Mais il produit des **effets physiques à grande échelle**, en soutien d'objectifs politiques liés au conflit avec Israël et les États-Unis.

L'IA joue un rôle d'**accélérateur de savoir-faire industriel**, plus que d'arme autonome. Les opérateurs utilisaient déjà ChatGPT en 2024 pour trouver des identifiants PLC par défaut et écrire des scripts Modbus. En 2026, l'unité installe une infrastructure LLM partagée.

## Fichiers

| Fichier | Description |
|---------|-------------|
| [`profile.md`](./profile.md) | Identité, attribution française, contexte Iran 2026, attaque des frigos, section IA |
| [`ttps-mapping.md`](./ttps-mapping.md) | 24 techniques **ATT&CK for ICS** + 16 **Enterprise**, détection |
| [`gap-analysis.md`](./gap-analysis.md) | Écarts G1027 ↔ 2026 ; nécessité d'une double matrice |
| [`iocs.csv`](./iocs.csv) | Équipements, alertes CERT-FR, comportements, IOControl |
| [`MITRE_ATT&CK_LAYER_EXAMPLE/navigator-layer-ics.json`](./MITRE_ATT&CK_LAYER_EXAMPLE/navigator-layer-ics.json) | Layer ICS (domaine `ics-attack`) |
| [`MITRE_ATT&CK_LAYER_EXAMPLE/navigator-layer-enterprise.json`](./MITRE_ATT&CK_LAYER_EXAMPLE/navigator-layer-enterprise.json) | Layer Enterprise (bordure, IA, IOControl) |
| [`MITRE_ATT&CK_LAYER_EXAMPLE/G1027-ics-layer.json`](./MITRE_ATT&CK_LAYER_EXAMPLE/G1027-ics-layer.json) | Layer officielle MITRE G1027 |
| [`sources/links.md`](./sources/links.md) | Sources [R1]–[R14] |

## Techniques ATT&CK — Résumé (v20.1)

| Matrice / Tactique | Nb |
|--------------------|----|
| **ICS** — Initial Access | 2 |
| ICS — Execution | 2 |
| ICS — Persistence | 2 |
| ICS — Evasion | 1 |
| ICS — Discovery | 1 |
| ICS — Lateral Movement | 1 |
| ICS — Collection | 1 |
| ICS — Command & Control | 3 |
| ICS — Inhibit Response Function | 3 |
| ICS — Impair Process Control | 1 |
| ICS — Impact | 7 |
| **Enterprise** — Reconnaissance | 3 |
| Enterprise — Resource Development | 1 |
| Enterprise — Initial Access | 1 |
| Enterprise — Persistence | 1 |
| Enterprise — Stealth | 5 |
| Enterprise — Discovery | 3 |
| Enterprise — Command & Control | 2 |
| **TOTAL** | **40** (24 ICS + 16 Enterprise ; 3 liées à l'IA) |

*Actualisation : 10 décembre 2026. Sources publiques uniquement.*
