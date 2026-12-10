# The Gentlemen — CTI Profile

| Champ | Valeur |
|-------|--------|
| **Nom** | The Gentlemen |
| **Aliases** | Storm-2697 (Microsoft), GOLD SHERWOOD (Sophos CTU), Spikey Scorpius (Unit 42, lien Qilin) |
| **Type** | Ransomware-as-a-Service (RaaS) — Cybercriminel, double extorsion |
| **ID MITRE** | [G1058](https://attack.mitre.org/groups/G1058/) (groupe) / [S9051](https://attack.mitre.org/software/S9051/) (ransomware) |
| **Opérateur présumé** | « hastalamuerte » / « zeta88 » — russophone, ex-affilié Qilin (alias ArmCorp) |
| **Actif depuis** | Mi-2025 (closed), RaaS ouvert aux affiliés **septembre 2025** |
| **Motivation** | Extorsion financière |
| **Modèle** | RaaS ; partage affilié **90 %** (vs 70-80 % du marché) ; recrutement via BreachForums / RAMP |
| **Filiation présumée** | Successeur de **Black Basta** (confiance moyenne-haute, Ransom-ISAC) |
| **Lignée technique** | Code/EDR-bypass réutilisé de LockBit 5.0, Babuk, Qilin, Medusa (Group-IB) |

> **Pourquoi ce groupe maintenant :** The Gentlemen est le **groupe de rançongiciel le plus actif du T3 2026** (383 attaques attribuées, devant Qilin 363 — Nord Security/Infosecurity, oct. 2026). Plus de **1 000 victimes** cumulées sur ransomware.live, revendications toujours actives au 24 oct. 2026 (dont la revendication de KFC le 10 oct. et de Deloidte le 9 oct., non vérifiées). Intégré à MITRE ATT&CK **v20** (sept.-oct. 2026).

## Résumé

The Gentlemen est une opération RaaS apparue mi-2025, passée d'un modèle fermé à un programme d'affiliés en septembre 2025. Le groupe se distingue par un **encrypteur Go multi-plateforme** (Windows, Linux, ESXi, BSD, NAS) à **propagation vers de type ver** (via NETLOGON/SYSVOL, PsExec, WMI), un **framework maison de neutralisation d'EDR (GentleKiller)** basé sur l'abus de pilotes vulnérables (BYOVD), et un **ciblage centralisé des pare-feu FortiGate** (CVE-2024-55591 comme vecteur d'accès principal). L'opération est organisée (~20 membres), communique en russe, et fait un usage notable d'outils d'IA commerciaux. La **France est le 5e pays le plus touché** (41 victimes sur ransomware.live).

## Fichiers

| Fichier | Description |
|---------|-------------|
| [`profile.md`](./profile.md) | Identité, leadership, modèle RaaS, victimologie, France, arsenal, timeline |
| [`ttps-mapping.md`](./ttps-mapping.md) | 61 techniques ATT&CK v20 (G1058+S9051) + apport éditeurs + CVE + détection |
| [`gap-analysis.md`](./gap-analysis.md) | Comparaison MITRE officiel + note migration v18 → v20 |
| [`MITRE_ATT&CK_LAYER_EXAMPLE/navigator-layer.json`](./MITRE_ATT&CK_LAYER_EXAMPLE/navigator-layer.json) | Layer ATT&CK Navigator (v20) |
| [`iocs.csv`](./iocs.csv) | IOCs documentés (hashes, drivers BYOVD, C2, artefacts, comportements) |
| [`sources/links.md`](./sources/links.md) | Sources complètes [R1]–[R12] |

## Techniques ATT&CK — Résumé (v20)

| Tactic | Nb |
|--------|----|
| Resource Development | 6 |
| Initial Access | 2 |
| Execution | 9 |
| Persistence | 5 |
| Privilege Escalation | 2 |
| Defense Impairment *(nouv. TA0112)* | 6 |
| Stealth *(ex-Defense Evasion, TA0005)* | 14 |
| Discovery | 5 |
| Lateral Movement | 2 |
| Collection | 1 |
| Command & Control | 2 |
| Impact | 7 |
| **TOTAL (officiel MITRE)** | **61** |

*Actualisation : octobre 2026. Toutes les données sont issues de sources publiques.*
