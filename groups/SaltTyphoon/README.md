# Salt Typhoon — CTI Profile (focus IA, 2026)

| Champ | Valeur |
|-------|--------|
| **Nom** | Salt Typhoon |
| **Aliases** | OPERATOR PANDA, RedMike, GhostEmperor, UNC5807 (selon MITRE et AA25-239A) ; Earth Estries (Trend Micro) |
| **Type** | APT étatique — espionnage des télécommunications et des infrastructures réseau |
| **Rattachement** | République populaire de Chine. L'avis multinational AA25-239A (27 août 2025, 13 pays) met en cause des sociétés chinoises fournissant les services de renseignement (APL, MSS) |
| **ID MITRE** | [G1045](https://attack.mitre.org/groups/G1045/) (modifié le 23 sept. 2026) |
| **Actif depuis** | 2019 (Trésor américain) ou 2021 (AA25-239A) |
| **Théâtre** | Rivalité stratégique États-Unis–Chine, détroit de Taïwan ; opérateurs télécom mondiaux, **Europe** (Royaume-Uni, Norvège, Finlande, Pologne, Italie) |

> **Pourquoi ce groupe maintenant :**
> - Le 25 novembre 2026, **Microsoft** a cité Salt Typhoon parmi les acteurs étatiques ayant intégré **ARTEX** à leur outillage. ARTEX est un framework open source de test d'intrusion piloté par LLM, publié en juillet 2026 et capable d'enchaîner seul reconnaissance, attaques d'identifiants et exploitation web.
> - Le 4 décembre, le *New York Times* rapporte que des responsables américains soupçonnent des pirates liés à la Chine d'avoir utilisé ARTEX contre des systèmes de la **CIA, du FBI et du département de l'Agriculture**. Pékin dément.
> - **Nuance indispensable :** le billet Microsoft ne rattache **aucune intrusion ARTEX précise** à Salt Typhoon, et les brèches CIA/FBI ne lui sont pas publiquement attribuées.

## Résumé

Salt Typhoon est la campagne d'espionnage télécom la plus étendue connue : des centaines d'organisations dans plus de 80 pays (FBI, 2025). Elle repose sur l'exploitation de **vulnérabilités connues** d'équipements de bordure (Cisco IOS XE, Ivanti, PAN-OS, Cisco Smart Install) et sur des **identifiants volés**. Les intrusions se distinguent par une forte maîtrise des équipements réseau : duplication de trafic, conteneurs Guest Shell, tunnels, modification d'ACL et de pare-feu, effacement des traces. En 2026, l'activité confirmée touche la **Norvège** (PST, février) et, selon la presse italienne, une filiale d'IBM en Italie (avril, attribution non confirmée).

L'angle IA se situe à deux niveaux : l'adoption probable de frameworks agentiques (ARTEX) par les services chinois, et un écosystème chinois plus large qui industrialise l'IA offensive (GTG-1002, GTG-10007, DeepSeek, distillation).

## Fichiers

| Fichier | Description |
|---------|-------------|
| [`profile.md`](./profile.md) | Identité, contexte Chine, activité 2026, ARTEX, écosystème IA chinois |
| [`ttps-mapping.md`](./ttps-mapping.md) | 62 techniques (58 officielles + 4 ajouts), CVE, détection réseau et ARTEX |
| [`gap-analysis.md`](./gap-analysis.md) | Comparaison G1045 ; outillage absent de MITRE |
| [`iocs.csv`](./iocs.csv) | CVE, comportements réseau, artefacts ARTEX |
| [`MITRE_ATT&CK_LAYER_EXAMPLE/navigator-layer.json`](./MITRE_ATT&CK_LAYER_EXAMPLE/navigator-layer.json) | Layer CTI (bleu = officiel, vert = IA) |
| [`MITRE_ATT&CK_LAYER_EXAMPLE/G1045-enterprise-layer.json`](./MITRE_ATT&CK_LAYER_EXAMPLE/G1045-enterprise-layer.json) | Layer officielle MITRE G1045 |
| [`sources/links.md`](./sources/links.md) | Sources [R1]–[R14] |

## Techniques ATT&CK — Résumé (v20.1)

| Tactique | Nb |
|----------|----|
| Reconnaissance | 3 |
| Resource Development | 8 |
| Initial Access | 3 |
| Execution | 7 |
| Persistence | 5 |
| Privilege Escalation | 1 |
| Defense Impairment | 5 |
| Stealth | 5 |
| Credential Access | 5 |
| Discovery | 4 |
| Lateral Movement | 2 |
| Collection | 3 |
| Command & Control | 9 |
| Exfiltration | 2 |
| **TOTAL** | **62** (58 officielles + 4 ajouts, dont 3 liées à l'IA) |

*Actualisation : 10 décembre 2026. Sources publiques uniquement.*
