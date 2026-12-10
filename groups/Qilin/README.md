# Qilin — CTI Profile

| Champ | Valeur |
|-------|--------|
| **Nom** | Qilin |
| **Aliases** | Agenda (nom d'origine), Qilin.B, Water Galura (Trend Micro) ; affiliés liés : Moonstone Sleet (RPDC) |
| **Type** | Ransomware-as-a-Service (RaaS), double/triple extorsion |
| **ID MITRE** | [S1242](https://attack.mitre.org/software/S1242/) (logiciel Qilin/Agenda — pas de fiche groupe G#### à ce jour) |
| **Origine présumée** | Russophone (forum RAMP, encodage windows-1251 dans les scripts — possible false flag) |
| **Actif depuis** | Juillet 2022 (sous le nom **Agenda**, en Go) ; rebrandé **Qilin** et réécrit en **Rust** |
| **Motivation** | Extorsion financière |
| **Modèle** | RaaS ; partage affilié **80-85 %** ; recrutement sur RAMP ; panel avec options avancées |

> **Pourquoi ce groupe maintenant :** Qilin est l'opération RaaS la **plus active de 2026** (MoxFIVE : ~1 500 victimes cumulées, **500+ sur le seul 1er semestre 2026**) et **n°2 du T3 2026** (363 attaques, juste derrière The Gentlemen). ransomware.live recense **2 531 victimes** cumulées, revendications toujours actives au 26 oct. 2026. La montée en puissance s'est accélérée début 2025 avec l'absorption d'affiliés d'autres RaaS (post-RansomHub).

## Résumé

Qilin (ex-Agenda) est un RaaS apparu mi-2022, réécrit en Rust pour la performance et l'évasion, et devenu la plateforme d'extorsion dominante en 2025-2026. Le groupe se distingue par un **panel affilié riche** (options de chiffrement, arrêt de services, **reboot en Safe Mode**, **DDoS** intégré), un service de **pression juridique « Call Lawyer »** (menace réglementaire GDPR/CCPA/HIPAA en négociation) et un site de fuite clear-web **WikiLeaksV2**. L'accès initial repose surtout sur des **identifiants valides** (VPN/RDP exposés, dark web) et l'exploitation d'équipements de bordure (PAN-OS **CVE-2026-0257**, FortiOS, Veeam, SAP). Chiffrement multi-plateforme Windows/Linux/ESXi. La **France est le 4e pays le plus touché** (109 victimes sur ransomware.live).

## Fichiers

| Fichier | Description |
|---------|-------------|
| [`profile.md`](./profile.md) | Identité, modèle RaaS, panel, victimologie, France, arsenal, timeline |
| [`ttps-mapping.md`](./ttps-mapping.md) | 52 techniques ATT&CK v20 (S1242) + apport éditeurs + CVE + détection |
| [`gap-analysis.md`](./gap-analysis.md) | Comparaison MITRE S1242 + note migration v18 → v20 |
| [`MITRE_ATT&CK_LAYER_EXAMPLE/navigator-layer.json`](./MITRE_ATT&CK_LAYER_EXAMPLE/navigator-layer.json) | Layer ATT&CK Navigator (v20) |
| [`MITRE_ATT&CK_LAYER_EXAMPLE/S1242-enterprise-layer.json`](./MITRE_ATT&CK_LAYER_EXAMPLE/S1242-enterprise-layer.json) | Layer officielle MITRE S1242 |
| [`iocs.csv`](./iocs.csv) | IOCs (réseau, comportementaux, artefacts, détections) |
| [`sources/links.md`](./sources/links.md) | Sources complètes [R1]–[R8] |

## Techniques ATT&CK — Résumé (v20)

| Tactic | Nb |
|--------|----|
| Initial Access | 3 |
| Execution | 7 |
| Persistence | 2 |
| Privilege Escalation | 1 |
| Defense Impairment *(TA0112)* | 6 |
| Stealth *(TA0005)* | 9 |
| Credential Access | 1 |
| Discovery | 13 |
| Lateral Movement | 3 |
| Command & Control | 2 |
| Impact | 5 |
| **TOTAL (officiel S1242)** | **52** |

*Actualisation : octobre 2026. Toutes les données sont issues de sources publiques.*
