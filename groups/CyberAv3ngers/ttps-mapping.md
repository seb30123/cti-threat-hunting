# TTPs Mapping — CyberAv3ngers / Shahid Kaveh (IRGC-CEC)

**Dernière mise à jour :** 2026-12-10
**Base ATT&CK :** **for ICS v20.1** + Enterprise v20.1
**Techniques identifiées :** 40 (24 ICS + 16 Enterprise), dont 3 liées à l'IA
**Sources :** MITRE G1027 / S9046, rapport C4 (CERTFR-2026-CTI-009), alerte CERTFR-2026-ALE-012, Recorded Future (juil. et nov. 2026)

> **Pourquoi deux matrices :** MITRE ne décrit CyberAv3ngers que dans ATT&CK for ICS. Or la reconnaissance (FOFA, FortiGate), l'infrastructure (proxies), l'IA et la backdoor IOControl relèvent d'ATT&CK Enterprise. Une seule matrice laisserait un angle mort.
>
> **Note v20.1 (ICS) :** T0812 *Default Credentials* est révoqué et remplacé par **T1694.001** ; T0855 *Unauthorized Command Message* est remplacé par **T1692.001**.

---

## Légende

| Niveau | Signification |
|--------|---------------|
| **HIGH** | Officiel MITRE, rapport étatique (C4/ANSSI) ou source primaire explicite |
| **MEDIUM** | Source éditeur unique ou rattachement indirect |
| **IA ✅** | Usage d'un LLM documenté |

---

## Table 1 — ATT&CK for ICS

| # | Technique | ID | Tactique | Comportement observé (2025-2026) | Source | Confiance | IA | Dans MITRE ? |
|---|-----------|----|----------|----------------------------------|--------|-----------|----|--------------|
| 1 | Internet Accessible Device | [T0883](https://attack.mitre.org/techniques/T0883/) | Initial Access | Superviseurs web de réfrigération exposés sur Internet (2026) — confirmé par le rapport C4 | MITRE G1027 + C4 (R2) | HIGH |  | Oui |
| 2 | Remote Services | [T0886](https://attack.mitre.org/techniques/T0886/) | Initial Access | Accès à l'interface web HTTP/HTTPS du superviseur (2026) — confirmé par le rapport C4 | MITRE G1027 + C4 (R2) | HIGH |  | Oui |
| 3 | Execution through API | [T0871](https://attack.mitre.org/techniques/T0871/) | Execution | Attribué par MITRE (Unitronics 2023, AA23-335A…) | MITRE G1027 | HIGH |  | Oui |
| 4 | Unix Shell | [T1701.003](https://attack.mitre.org/techniques/T1701/003/) | Execution | Backdoor IOControl (ARM32, MQTT/DoH) | MITRE S9046 (IOControl) | HIGH |  | Oui |
| 5 | Modify Program | [T0889](https://attack.mitre.org/techniques/T0889/) | Persistence | Attribué par MITRE (Unitronics 2023, AA23-335A…) | MITRE G1027 | HIGH |  | Oui |
| 6 | Default Credentials | [T1694.001](https://attack.mitre.org/techniques/T1694/001/) | Persistence | Mots de passe faibles / par défaut sur les contrôleurs (2026) — confirmé par le rapport C4 | MITRE G1027 + C4 (R2) | HIGH |  | Oui |
| 7 | Command Message | [T1692.001](https://attack.mitre.org/techniques/T1692/001/) | Evasion | Attribué par MITRE (Unitronics 2023, AA23-335A…) | MITRE G1027 | HIGH |  | Oui |
| 8 | Port Scan | [T0846.001](https://attack.mitre.org/techniques/T0846/001/) | Discovery | Backdoor IOControl (ARM32, MQTT/DoH) ; 2026 : Scans Modbus TCP/502 visant notamment des équipements Schneider Electric (énergie/eau) | MITRE S9046 (IOControl) + C4 / ANSSI (R2) | HIGH |  | Oui |
| 9 | Program Download | [T0843](https://attack.mitre.org/techniques/T0843/) | Lateral Movement | Attribué par MITRE (Unitronics 2023, AA23-335A…) | MITRE G1027 | HIGH |  | Oui |
| 10 | Program Upload | [T0845](https://attack.mitre.org/techniques/T0845/) | Collection | Attribué par MITRE (Unitronics 2023, AA23-335A…) | MITRE G1027 | HIGH |  | Oui |
| 11 | DNS | [T0869.001](https://attack.mitre.org/techniques/T0869/001/) | Command & Control | Backdoor IOControl (ARM32, MQTT/DoH) | MITRE S9046 (IOControl) | HIGH |  | Oui |
| 12 | Publish/Subscribe Protocols | [T0869.002](https://attack.mitre.org/techniques/T0869/002/) | Command & Control | Backdoor IOControl (ARM32, MQTT/DoH) | MITRE S9046 (IOControl) | HIGH |  | Oui |
| 13 | Commonly Used Port | [T0885](https://attack.mitre.org/techniques/T0885/) | Command & Control | Attribué par MITRE (Unitronics 2023, AA23-335A…) | MITRE G1027 | HIGH |  | Oui |
| 14 | Modify Alarm Settings | [T0838](https://attack.mitre.org/techniques/T0838/) | Inhibit Response Function | Attribué par MITRE (Unitronics 2023, AA23-335A…) | MITRE G1027 | HIGH |  | Oui |
| 15 | Change Credential | [T0892](https://attack.mitre.org/techniques/T0892/) | Inhibit Response Function | Attribué par MITRE (Unitronics 2023, AA23-335A…) | MITRE G1027 | HIGH |  | Oui |
| 16 | Block Communications | [T1695](https://attack.mitre.org/techniques/T1695/) | Inhibit Response Function | Attribué par MITRE (Unitronics 2023, AA23-335A…) | MITRE G1027 | HIGH |  | Oui |
| 17 | Modify Parameter | [T0836](https://attack.mitre.org/techniques/T0836/) | Impair Process Control | Modification des consignes de dégivrage des contrôleurs de froid (≈700 sites FR, 11-12 oct. 2026) | C4 / ANSSI (R2) | HIGH |  | **Non** |
| 18 | Loss of Availability | [T0826](https://attack.mitre.org/techniques/T0826/) | Impact | Rayons froids retirés de la vente (2026) — confirmé par le rapport C4 | MITRE G1027 + C4 (R2) | HIGH |  | Oui |
| 19 | Loss of Control | [T0827](https://attack.mitre.org/techniques/T0827/) | Impact | Attribué par MITRE (Unitronics 2023, AA23-335A…) | MITRE G1027 | HIGH |  | Oui |
| 20 | Loss of Productivity and Revenue | [T0828](https://attack.mitre.org/techniques/T0828/) | Impact | Pertes alimentaires et matérielles estimées à des dizaines de M€ | C4 / ANSSI (R2), Recorded Future (R1) | HIGH |  | **Non** |
| 21 | Loss of View | [T0829](https://attack.mitre.org/techniques/T0829/) | Impact | Attribué par MITRE (Unitronics 2023, AA23-335A…) | MITRE G1027 | HIGH |  | Oui |
| 22 | Manipulation of Control | [T0831](https://attack.mitre.org/techniques/T0831/) | Impact | Prise de contrôle des régulateurs : températures fixées hautes | C4 / ANSSI (R2) | HIGH |  | **Non** |
| 23 | Damage to Property | [T0879](https://attack.mitre.org/techniques/T0879/) | Impact | Au moins 15 départs de feu (2026) — confirmé par le rapport C4 | MITRE G1027 + C4 (R2) | HIGH |  | Oui |
| 24 | Loss of Safety | [T0880](https://attack.mitre.org/techniques/T0880/) | Impact | Attribué par MITRE (Unitronics 2023, AA23-335A…) | MITRE G1027 | HIGH |  | Oui |

---

## Table 2 — ATT&CK Enterprise (bordure, infrastructure, IA, IOControl)

| # | Technique | ID | Tactique | Comportement observé (2025-2026) | Source | Confiance | IA | Dans MITRE ? |
|---|-----------|----|----------|----------------------------------|--------|-----------|----|--------------|
| 1 | Vulnerability Scanning | [T1595.002](https://attack.mitre.org/techniques/T1595/002/) | Reconnaissance | Scans de pare-feu FortiGate en bordure d'OT (Bahreïn, Israël, Jordanie, Koweït, Arabie saoudite, Qatar ; août-oct. 2026) | Recorded Future (R1) | HIGH |  | **Non** |
| 2 | Scan Databases | [T1596.005](https://attack.mitre.org/techniques/T1596/005/) | Reconnaissance | Recherche de cibles exposées via le moteur FOFA | C4 / ANSSI (R2) | HIGH |  | **Non** |
| 3 | Query Public AI Services | [T1682](https://attack.mitre.org/techniques/T1682/) | Reconnaissance | ChatGPT utilisé pour rechercher identifiants PLC par défaut, lister PLC/électriciens en Jordanie, écrire des scripts Modbus TCP | OpenAI 2024 via Recorded Future (R1, R3) | HIGH | ✅ | **Non** |
| 4 | Artificial Intelligence | [T1588.007](https://attack.mitre.org/techniques/T1588/007/) | Resource Development | Passerelle LiteLLM et applis de chat persanophones auto-hébergées ; échanges avec infrastructure hébergeant Claude (indicateurs, abus non confirmé) | Recorded Future (R1) | MEDIUM | ✅ | **Non** |
| 5 | Exploit Public-Facing Application | [T1190](https://attack.mitre.org/techniques/T1190/) | Initial Access | Ciblage pour exploitation des FortiGate exposés | Recorded Future (R1) | MEDIUM |  | **Non** |
| 6 | RC Scripts | [T1037.004](https://attack.mitre.org/techniques/T1037/004/) | Persistence | Comportement de la backdoor IOControl | MITRE S9046 (IOControl) | HIGH |  | Oui |
| 7 | Software Packing | [T1027.002](https://attack.mitre.org/techniques/T1027/002/) | Stealth | Comportement de la backdoor IOControl | MITRE S9046 (IOControl) | HIGH |  | Oui |
| 8 | Encrypted/Encoded File | [T1027.013](https://attack.mitre.org/techniques/T1027/013/) | Stealth | Comportement de la backdoor IOControl | MITRE S9046 (IOControl) | HIGH |  | Oui |
| 9 | File Deletion | [T1070.004](https://attack.mitre.org/techniques/T1070/004/) | Stealth | Comportement de la backdoor IOControl | MITRE S9046 (IOControl) | HIGH |  | Oui |
| 10 | Clear Persistence | [T1070.009](https://attack.mitre.org/techniques/T1070/009/) | Stealth | Comportement de la backdoor IOControl | MITRE S9046 (IOControl) | HIGH |  | Oui |
| 11 | Deobfuscate/Decode Files or Information | [T1140](https://attack.mitre.org/techniques/T1140/) | Stealth | Comportement de la backdoor IOControl | MITRE S9046 (IOControl) | HIGH |  | Oui |
| 12 | System Owner/User Discovery | [T1033](https://attack.mitre.org/techniques/T1033/) | Discovery | Comportement de la backdoor IOControl | MITRE S9046 (IOControl) | HIGH |  | Oui |
| 13 | System Information Discovery | [T1082](https://attack.mitre.org/techniques/T1082/) | Discovery | Comportement de la backdoor IOControl | MITRE S9046 (IOControl) | HIGH |  | Oui |
| 14 | System Time Discovery | [T1124](https://attack.mitre.org/techniques/T1124/) | Discovery | Comportement de la backdoor IOControl | MITRE S9046 (IOControl) | HIGH |  | Oui |
| 15 | Multi-hop Proxy | [T1090.003](https://attack.mitre.org/techniques/T1090/003/) | Command & Control | Réseau d'anonymisation (proxies) entre opérateurs et cibles | Recorded Future (R1) | HIGH |  | **Non** |
| 16 | Protocol Tunneling | [T1572](https://attack.mitre.org/techniques/T1572/) | Command & Control | Tunneling Chisel (relevé par Recorded Future dans la chaîne agentique observée) | Recorded Future (R1) | MEDIUM | ✅ | **Non** |
---

## Détection & Hunting (défensif, IT + OT)

1. **Inventaire d'exposition (T0883)** — Rechercher ses propres superviseurs de froid, PLC et HMI sur Shodan, Censys ou FOFA. Toute interface Danfoss AK-SM/AK-SC, Copeland/Dixell XWEB ou Unitronics joignable depuis Internet est à retirer immédiatement (CERTFR-2026-ALE-012).
2. **Changement de consignes (T0836)** — Superviser les écarts de paramètres (consignes de dégivrage, seuils de température) et les modifications hors fenêtre de maintenance. Une modification simultanée sur plusieurs sites constitue un signal fort.
3. **Authentification OT (T1694.001)** — Changer tous les identifiants par défaut ou faibles. Journaliser et alerter sur les connexions web aux superviseurs depuis des IP externes ou d'hébergeurs.
4. **Modbus TCP/502 (T0846.001)** — Bloquer le port 502 en entrée depuis Internet. Alerter sur les scans 502 et sur les écritures Modbus (fonctions 5/6/15/16) depuis des sources inattendues.
5. **Bordure OT (T1595.002/T1190)** — Restreindre les interfaces d'administration FortiGate à des adresses connues, maintenir le firmware à jour, chercher dans les journaux depuis **août 2026** (Recorded Future).
6. **IOControl (S9046)** — Sur les équipements Linux ARM (routeurs, caméras, pare-feu) : nouveaux scripts RC, connexions MQTT sortantes inhabituelles, DNS-over-HTTPS depuis des équipements qui ne devraient pas en faire.
7. **Frameworks IA offensifs** — Bloquer et alerter sur les connexions depuis les serveurs ARTEX et autres frameworks connus, avec un flux dynamique : environ 90 nouveaux serveurs par jour, un sur six seulement stable sur 30 jours.
8. **Plan de continuité** — Préparer un mode dégradé manuel du froid (thermomètres, rondes), car l'impact visé est physique et économique.
