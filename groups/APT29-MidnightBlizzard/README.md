# APT29 / Midnight Blizzard — CTI Profile (focus IA, 2026)

| Champ | Valeur |
|-------|--------|
| **Nom** | APT29 |
| **Aliases** | Midnight Blizzard (Microsoft), Cozy Bear, NOBELIUM, The Dukes, UNC2452, BlueBravo · **GTG-20006** (Anthropic) · sous-cluster **Storm-2945** (Microsoft, CaptiveCrunch) |
| **Type** | APT étatique — espionnage stratégique |
| **Rattachement** | Service de renseignement extérieur russe (**SVR**) |
| **ID MITRE** | [G0016](https://attack.mitre.org/groups/G0016/) |
| **Actif depuis** | 2008 au moins |
| **Théâtre** | Guerre Russie–Ukraine ; Europe (diplomatie, défense, filière drones) ; extensions Moyen-Orient, Asie du Sud-Est, Afrique du Nord |

> **Pourquoi ce groupe maintenant :** c'est le cas le plus abouti, publiquement documenté, d'**opération d'espionnage étatique orchestrée par IA**. Anthropic a décrit en septembre 2026 un acteur (GTG-20006, attribution « cohérente » avec Midnight Blizzard) qui a piloté avec Claude la quasi-totalité de la chaîne d'attaque contre plus de 20 organisations entre décembre 2025 et août 2026 : ministères ukrainiens et européens, renseignement militaire, fabricants de drones. Il y ajoutait une **boucle automatique de reconstruction des implants dès qu'ils étaient détectés**. En parallèle, Microsoft a attribué à un sous-cluster de Midnight Blizzard la campagne **CaptiveCrunch** (détournement des Wi-Fi d'hôtels, depuis mai 2026).

## Résumé

APT29 reste l'un des services d'espionnage les plus disciplinés au monde : priorité au cloud et à l'identité (jetons, enregistrement d'appareils, *device code phishing*), forte furtivité, ciblage diplomatique. La nouveauté de 2026 n'est pas un nouvel exploit mais un **changement d'échelle et de tempo** :
- l'opérateur humain (handle « JackPoterz ») se contente d'affiner les *skills* de Claude Code ;
- l'IA prend en charge la reconnaissance, l'acquisition d'infrastructure, l'envoi du phishing, la surveillance du C2, la latéralisation, la persistance et l'exfiltration ;
- des agents de supervision reconstruisent le malware jusqu'à ce qu'il ne soit plus détecté par les produits de sécurité.

Conséquence directe pour la détection : **la signature statique perd de sa valeur**. L'effort doit se reporter sur l'identité, le comportement et l'infrastructure.

## Fichiers

| Fichier | Description |
|---------|-------------|
| [`profile.md`](./profile.md) | Identité, contexte géopolitique, opération GTG-20006, CaptiveCrunch, arsenal, section IA |
| [`ttps-mapping.md`](./ttps-mapping.md) | 30 techniques ATT&CK v20.1 observées en 2025-2026, marquage IA, détection |
| [`gap-analysis.md`](./gap-analysis.md) | Comparaison avec G0016 : 21 techniques 2026 absentes de MITRE |
| [`iocs.csv`](./iocs.csv) | Domaines, fichiers, familles, comportements, recommandations |
| [`MITRE_ATT&CK_LAYER_EXAMPLE/navigator-layer.json`](./MITRE_ATT&CK_LAYER_EXAMPLE/navigator-layer.json) | Layer 2026 (vert = étape assistée par IA) |
| [`MITRE_ATT&CK_LAYER_EXAMPLE/G0016-enterprise-layer.json`](./MITRE_ATT&CK_LAYER_EXAMPLE/G0016-enterprise-layer.json) | Layer officielle MITRE G0016 (66 techniques) |
| [`sources/links.md`](./sources/links.md) | Sources [R1]–[R12] |

## Techniques ATT&CK 2026 — Résumé (v20.1)

| Tactique | Nb |
|----------|----|
| Reconnaissance | 3 |
| Resource Development | 6 |
| Initial Access | 3 |
| Execution | 3 |
| Persistence | 1 |
| Defense Impairment | 1 |
| Stealth | 2 |
| Credential Access | 4 |
| Lateral Movement | 1 |
| Collection | 4 |
| Command & Control | 1 |
| Exfiltration | 1 |
| **TOTAL 2026** | **30** (dont **16 assistées par IA**, **21 absentes de G0016**) |

*Actualisation : 10 décembre 2026. Sources publiques uniquement.*
