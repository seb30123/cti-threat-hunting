# Gap Analysis — CyberAv3ngers vs MITRE Officiel

**Date :** 2026-12-10
**Références MITRE :** [G1027](https://attack.mitre.org/groups/G1027/) (ATT&CK for ICS, modifié le 7 oct. 2026) · [S9046 IOControl](https://attack.mitre.org/software/S9046/) (modifié le 20 oct. 2026) · [C0031](https://attack.mitre.org/campaigns/C0031/)
**Base ATT&CK :** ICS v20.1 + Enterprise v20.1

---

## Résultats globaux

| Catégorie | Nombre |
|-----------|--------|
| Techniques ICS officielles G1027 | 17 |
| Techniques ICS d'IOControl non couvertes par G1027 | 4 |
| Techniques ICS ajoutées (attaque France 2026) | 3 (+ T0846.001 déjà présente via IOControl, enrichie) |
| **Total ICS (ma layer)** | **24** |
| Techniques Enterprise d'IOControl (officiel S9046) | 9 |
| Techniques Enterprise ajoutées (bordure, infrastructure, IA) | 7 |
| **Total Enterprise (ma layer)** | **16** |

> **Lecture :** G1027 a été mis à jour le 7 octobre 2026, quelques jours **avant** l'attaque française. Il ne contient donc ni la manipulation de paramètres de procédé (T0836), ni l'impact économique (T0828), ni la reconnaissance FOFA et Modbus. Surtout, **G1027 n'existe pas dans la matrice Enterprise** : un SOC qui ne travaille qu'en Enterprise ne voit pas l'acteur.

---

## Ajouts ICS issus de l'attaque française (non présents dans G1027)

| ID | Technique | Justification | Source |
|----|-----------|---------------|--------|
| **T0836** | Modify Parameter | Consignes de dégivrage modifiées sur environ 700 sites | C4 / ANSSI |
| T0831 | Manipulation of Control | Températures fixées hautes à distance | C4 / ANSSI |
| T0828 | Loss of Productivity and Revenue | Pertes estimées à des dizaines de millions d'euros | C4, Recorded Future |
| T0846.001 | Port Scan | Scans Modbus/502 (Schneider). Déjà attribuée au logiciel IOControl (S9046), mais absente de la fiche groupe G1027 | C4 / ANSSI |

## Techniques officielles G1027 confirmées en 2026

| ID | Technique | Confirmation 2026 |
|----|-----------|-------------------|
| T0883 | Internet Accessible Device | Superviseurs exposés |
| T0886 | Remote Services | Interface web HTTP/HTTPS |
| T1694.001 | Default Credentials (ex-T0812) | Mots de passe faibles ou par défaut |
| T0879 | Damage to Property | Au moins 15 départs de feu |
| T0826 | Loss of Availability | Rayons retirés |

## Ajouts Enterprise (absents de toute fiche MITRE de l'acteur)

| ID | Technique | Justification | Source |
|----|-----------|---------------|--------|
| T1596.005 | Scan Databases | Moteur FOFA | C4 / ANSSI |
| T1595.002 | Vulnerability Scanning | FortiGate dans 6 pays du Golfe et du Levant | Recorded Future |
| T1190 | Exploit Public-Facing Application | Ciblage FortiGate | Recorded Future |
| T1090.003 | Multi-hop Proxy | Réseau d'anonymisation | Recorded Future |
| **T1588.007** | Artificial Intelligence | LiteLLM, échanges avec infrastructure Claude (indicateurs) | Recorded Future |
| **T1682** | Query Public AI Services | ChatGPT 2024 : identifiants PLC, scripts Modbus | OpenAI via Recorded Future |
| T1572 | Protocol Tunneling | Chisel (à confirmer) | Recorded Future |

---

## Points de vigilance (confidence modeling)

1. **Persona ≠ unité.** CyberAv3ngers, GreenJuliett, Bauxite et Shahid Kaveh se recouvrent sans être forcément identiques. Garder l'unité (attribution étatique française) comme pivot.
2. **Revendications.** Le groupe a par le passé publié des revendications **fausses ou exagérées** (MITRE G1027). Vérifier chaque revendication CyberbanNews.
3. **Vague européenne de novembre 2026.** Recorded Future juge l'unité ou un affilié « probablement » derrière deux vagues européennes, sans lien d'infrastructure indépendant : à traiter en MEDIUM.
4. **IA = indicateurs.** LiteLLM et les échanges avec Claude ne prouvent pas un usage malveillant confirmé. Seul l'usage de ChatGPT en 2024 est confirmé (bannissement par OpenAI).
5. **Mise à jour MITRE attendue.** T0836, T0828, l'ajout d'une fiche Enterprise et le rattachement à Shahid Kaveh sont probables dans une future version.
