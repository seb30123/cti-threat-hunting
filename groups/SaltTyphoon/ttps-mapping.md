# TTPs Mapping — Salt Typhoon (G1045)

**Dernière mise à jour :** 2026-12-10
**Base ATT&CK :** Enterprise **v20.1**
**Techniques identifiées :** 62 (58 officielles G1045 + 4 ajouts 2025-2026), dont 3 liées à l'IA
**Sources :** MITRE G1045 (AA25-239A, Cisco Talos, Trend Micro…), Microsoft (ARTEX, nov. 2026), Darktrace (2025)

> **Note IA :** les 3 techniques marquées IA viennent de la mention de Salt Typhoon parmi les utilisateurs d'ARTEX (Microsoft, 25 nov. 2026). Microsoft associe ARTEX à la reconnaissance, aux attaques d'identifiants et à l'exploitation web **pour l'ensemble des acteurs listés**, sans intrusion précise rattachée à Salt Typhoon. D'où la confiance **MEDIUM**.

---

## Légende

| Niveau | Signification |
|--------|---------------|
| **HIGH** | Officiel MITRE G1045 |
| **MEDIUM** | Ajout éditeur ou mention sans incident rattaché |
| **IA ✅** | Lié à l'usage d'un framework agentique (ARTEX) |

---

## Table de mapping

| # | Technique | ID | Tactique | Comportement observé (2025-2026) | Source | Confiance | IA | Dans MITRE ? |
|---|-----------|----|----------|----------------------------------|--------|-----------|----|--------------|
| 1 | Network Topology | [T1590.004](https://attack.mitre.org/techniques/T1590/004/) | Reconnaissance | Attribué par MITRE (AA25-239A, Cisco Talos, Trend Micro…) | MITRE G1045 | HIGH |  | Oui |
| 2 | Active Scanning | [T1595](https://attack.mitre.org/techniques/T1595/) | Reconnaissance | Attribué par MITRE (AA25-239A, Cisco Talos, Trend Micro…) | MITRE G1045 | HIGH |  | Oui |
| 3 | Vulnerability Scanning | [T1595.002](https://attack.mitre.org/techniques/T1595/002/) | Reconnaissance | Reconnaissance réseau accélérée par ARTEX (activité associée par Microsoft aux acteurs listés) | Microsoft (R1) | MEDIUM | ✅ | **Non** |
| 4 | Virtual Private Server | [T1583.003](https://attack.mitre.org/techniques/T1583/003/) | Resource Development | Attribué par MITRE (AA25-239A, Cisco Talos, Trend Micro…) | MITRE G1045 | HIGH |  | Oui |
| 5 | Network Devices | [T1584.008](https://attack.mitre.org/techniques/T1584/008/) | Resource Development | Attribué par MITRE (AA25-239A, Cisco Talos, Trend Micro…) | MITRE G1045 | HIGH |  | Oui |
| 6 | Social Media Accounts | [T1585.001](https://attack.mitre.org/techniques/T1585/001/) | Resource Development | Attribué par MITRE (AA25-239A, Cisco Talos, Trend Micro…) | MITRE G1045 | HIGH |  | Oui |
| 7 | Develop Capabilities | [T1587](https://attack.mitre.org/techniques/T1587/) | Resource Development | Attribué par MITRE (AA25-239A, Cisco Talos, Trend Micro…) | MITRE G1045 | HIGH |  | Oui |
| 8 | Malware | [T1587.001](https://attack.mitre.org/techniques/T1587/001/) | Resource Development | Attribué par MITRE (AA25-239A, Cisco Talos, Trend Micro…) | MITRE G1045 | HIGH |  | Oui |
| 9 | Tool | [T1588.002](https://attack.mitre.org/techniques/T1588/002/) | Resource Development | Attribué par MITRE (AA25-239A, Cisco Talos, Trend Micro…) | MITRE G1045 | HIGH |  | Oui |
| 10 | Exploits | [T1588.005](https://attack.mitre.org/techniques/T1588/005/) | Resource Development | Attribué par MITRE (AA25-239A, Cisco Talos, Trend Micro…) | MITRE G1045 | HIGH |  | Oui |
| 11 | Artificial Intelligence | [T1588.007](https://attack.mitre.org/techniques/T1588/007/) | Resource Development | Intégration du framework agentique ARTEX dans l'outillage (nov. 2026) — aucune intrusion ARTEX précise publiquement rattachée à Salt Typhoon | Microsoft (R1) | MEDIUM | ✅ | **Non** |
| 12 | Valid Accounts | [T1078](https://attack.mitre.org/techniques/T1078/) | Initial Access | Attribué par MITRE (AA25-239A, Cisco Talos, Trend Micro…) | MITRE G1045 | HIGH |  | Oui |
| 13 | Exploit Public-Facing Application | [T1190](https://attack.mitre.org/techniques/T1190/) | Initial Access | Attribué par MITRE (AA25-239A, Cisco Talos, Trend Micro…) | MITRE G1045 | HIGH |  | Oui |
| 14 | Trusted Relationship | [T1199](https://attack.mitre.org/techniques/T1199/) | Initial Access | Attribué par MITRE (AA25-239A, Cisco Talos, Trend Micro…) | MITRE G1045 | HIGH |  | Oui |
| 15 | Unix Shell | [T1059.004](https://attack.mitre.org/techniques/T1059/004/) | Execution | Attribué par MITRE (AA25-239A, Cisco Talos, Trend Micro…) | MITRE G1045 | HIGH |  | Oui |
| 16 | Python | [T1059.006](https://attack.mitre.org/techniques/T1059/006/) | Execution | Attribué par MITRE (AA25-239A, Cisco Talos, Trend Micro…) | MITRE G1045 | HIGH |  | Oui |
| 17 | Network Device CLI | [T1059.008](https://attack.mitre.org/techniques/T1059/008/) | Execution | Attribué par MITRE (AA25-239A, Cisco Talos, Trend Micro…) | MITRE G1045 | HIGH |  | Oui |
| 18 | Container CLI/API | [T1059.013](https://attack.mitre.org/techniques/T1059/013/) | Execution | Attribué par MITRE (AA25-239A, Cisco Talos, Trend Micro…) | MITRE G1045 | HIGH |  | Oui |
| 19 | Software Deployment Tools | [T1072](https://attack.mitre.org/techniques/T1072/) | Execution | Attribué par MITRE (AA25-239A, Cisco Talos, Trend Micro…) | MITRE G1045 | HIGH |  | Oui |
| 20 | System Services | [T1569](https://attack.mitre.org/techniques/T1569/) | Execution | Attribué par MITRE (AA25-239A, Cisco Talos, Trend Micro…) | MITRE G1045 | HIGH |  | Oui |
| 21 | Deploy Container | [T1610](https://attack.mitre.org/techniques/T1610/) | Execution | Attribué par MITRE (AA25-239A, Cisco Talos, Trend Micro…) | MITRE G1045 | HIGH |  | Oui |
| 22 | SSH Authorized Keys | [T1098.004](https://attack.mitre.org/techniques/T1098/004/) | Persistence | Attribué par MITRE (AA25-239A, Cisco Talos, Trend Micro…) | MITRE G1045 | HIGH |  | Oui |
| 23 | Create Account | [T1136](https://attack.mitre.org/techniques/T1136/) | Persistence | Attribué par MITRE (AA25-239A, Cisco Talos, Trend Micro…) | MITRE G1045 | HIGH |  | Oui |
| 24 | Local Account | [T1136.001](https://attack.mitre.org/techniques/T1136/001/) | Persistence | Attribué par MITRE (AA25-239A, Cisco Talos, Trend Micro…) | MITRE G1045 | HIGH |  | Oui |
| 25 | Container Service | [T1543.005](https://attack.mitre.org/techniques/T1543/005/) | Persistence | Attribué par MITRE (AA25-239A, Cisco Talos, Trend Micro…) | MITRE G1045 | HIGH |  | Oui |
| 26 | Modify Authentication Process | [T1556](https://attack.mitre.org/techniques/T1556/) | Persistence | Attribué par MITRE (AA25-239A, Cisco Talos, Trend Micro…) | MITRE G1045 | HIGH |  | Oui |
| 27 | Sudo and Sudo Caching | [T1548.003](https://attack.mitre.org/techniques/T1548/003/) | Privilege Escalation | Attribué par MITRE (AA25-239A, Cisco Talos, Trend Micro…) | MITRE G1045 | HIGH |  | Oui |
| 28 | Network Boundary Bridging | [T1599](https://attack.mitre.org/techniques/T1599/) | Defense Impairment | Attribué par MITRE (AA25-239A, Cisco Talos, Trend Micro…) | MITRE G1045 | HIGH |  | Oui |
| 29 | Disable or Modify Tools | [T1685](https://attack.mitre.org/techniques/T1685/) | Defense Impairment | Attribué par MITRE (AA25-239A, Cisco Talos, Trend Micro…) | MITRE G1045 | HIGH |  | Oui |
| 30 | Clear Linux or Mac System Logs | [T1685.006](https://attack.mitre.org/techniques/T1685/006/) | Defense Impairment | Attribué par MITRE (AA25-239A, Cisco Talos, Trend Micro…) | MITRE G1045 | HIGH |  | Oui |
| 31 | Disable or Modify System Firewall | [T1686](https://attack.mitre.org/techniques/T1686/) | Defense Impairment | Attribué par MITRE (AA25-239A, Cisco Talos, Trend Micro…) | MITRE G1045 | HIGH |  | Oui |
| 32 | Network Device Firewall | [T1686.002](https://attack.mitre.org/techniques/T1686/002/) | Defense Impairment | Attribué par MITRE (AA25-239A, Cisco Talos, Trend Micro…) | MITRE G1045 | HIGH |  | Oui |
| 33 | Command Obfuscation | [T1027.010](https://attack.mitre.org/techniques/T1027/010/) | Stealth | Attribué par MITRE (AA25-239A, Cisco Talos, Trend Micro…) | MITRE G1045 | HIGH |  | Oui |
| 34 | Clear Command History | [T1070.003](https://attack.mitre.org/techniques/T1070/003/) | Stealth | Attribué par MITRE (AA25-239A, Cisco Talos, Trend Micro…) | MITRE G1045 | HIGH |  | Oui |
| 35 | Clear Network Connection History and Configurations | [T1070.007](https://attack.mitre.org/techniques/T1070/007/) | Stealth | Attribué par MITRE (AA25-239A, Cisco Talos, Trend Micro…) | MITRE G1045 | HIGH |  | Oui |
| 36 | Clear Persistence | [T1070.009](https://attack.mitre.org/techniques/T1070/009/) | Stealth | Attribué par MITRE (AA25-239A, Cisco Talos, Trend Micro…) | MITRE G1045 | HIGH |  | Oui |
| 37 | DLL | [T1574.001](https://attack.mitre.org/techniques/T1574/001/) | Stealth | SnappyBee chargé par DLL side-loading via logiciel légitime (opérateur télécom européen, 2025) | Darktrace (R4) | MEDIUM |  | **Non** |
| 38 | Network Sniffing | [T1040](https://attack.mitre.org/techniques/T1040/) | Credential Access | Attribué par MITRE (AA25-239A, Cisco Talos, Trend Micro…) | MITRE G1045 | HIGH |  | Oui |
| 39 | Password Guessing | [T1110.001](https://attack.mitre.org/techniques/T1110/001/) | Credential Access | Attribué par MITRE (AA25-239A, Cisco Talos, Trend Micro…) | MITRE G1045 | HIGH |  | Oui |
| 40 | Password Cracking | [T1110.002](https://attack.mitre.org/techniques/T1110/002/) | Credential Access | Attribué par MITRE (AA25-239A, Cisco Talos, Trend Micro…) | MITRE G1045 | HIGH |  | Oui |
| 41 | Password Spraying | [T1110.003](https://attack.mitre.org/techniques/T1110/003/) | Credential Access | Attaques d'identifiants accélérées par ARTEX (générique aux acteurs listés) | Microsoft (R1) | MEDIUM | ✅ | **Non** |
| 42 | Credentials In Files | [T1552.001](https://attack.mitre.org/techniques/T1552/001/) | Credential Access | Attribué par MITRE (AA25-239A, Cisco Talos, Trend Micro…) | MITRE G1045 | HIGH |  | Oui |
| 43 | System Network Configuration Discovery | [T1016](https://attack.mitre.org/techniques/T1016/) | Discovery | Attribué par MITRE (AA25-239A, Cisco Talos, Trend Micro…) | MITRE G1045 | HIGH |  | Oui |
| 44 | Remote System Discovery | [T1018](https://attack.mitre.org/techniques/T1018/) | Discovery | Attribué par MITRE (AA25-239A, Cisco Talos, Trend Micro…) | MITRE G1045 | HIGH |  | Oui |
| 45 | Network Service Discovery | [T1046](https://attack.mitre.org/techniques/T1046/) | Discovery | Attribué par MITRE (AA25-239A, Cisco Talos, Trend Micro…) | MITRE G1045 | HIGH |  | Oui |
| 46 | System Information Discovery | [T1082](https://attack.mitre.org/techniques/T1082/) | Discovery | Attribué par MITRE (AA25-239A, Cisco Talos, Trend Micro…) | MITRE G1045 | HIGH |  | Oui |
| 47 | Remote Desktop Protocol | [T1021.001](https://attack.mitre.org/techniques/T1021/001/) | Lateral Movement | Attribué par MITRE (AA25-239A, Cisco Talos, Trend Micro…) | MITRE G1045 | HIGH |  | Oui |
| 48 | SSH | [T1021.004](https://attack.mitre.org/techniques/T1021/004/) | Lateral Movement | Attribué par MITRE (AA25-239A, Cisco Talos, Trend Micro…) | MITRE G1045 | HIGH |  | Oui |
| 49 | Data from Local System | [T1005](https://attack.mitre.org/techniques/T1005/) | Collection | Attribué par MITRE (AA25-239A, Cisco Talos, Trend Micro…) | MITRE G1045 | HIGH |  | Oui |
| 50 | SNMP (MIB Dump) | [T1602.001](https://attack.mitre.org/techniques/T1602/001/) | Collection | Attribué par MITRE (AA25-239A, Cisco Talos, Trend Micro…) | MITRE G1045 | HIGH |  | Oui |
| 51 | Network Device Configuration Dump | [T1602.002](https://attack.mitre.org/techniques/T1602/002/) | Collection | Attribué par MITRE (AA25-239A, Cisco Talos, Trend Micro…) | MITRE G1045 | HIGH |  | Oui |
| 52 | Web Protocols | [T1071.001](https://attack.mitre.org/techniques/T1071/001/) | Command & Control | Attribué par MITRE (AA25-239A, Cisco Talos, Trend Micro…) | MITRE G1045 | HIGH |  | Oui |
| 53 | File Transfer Protocols | [T1071.002](https://attack.mitre.org/techniques/T1071/002/) | Command & Control | Attribué par MITRE (AA25-239A, Cisco Talos, Trend Micro…) | MITRE G1045 | HIGH |  | Oui |
| 54 | Proxy | [T1090](https://attack.mitre.org/techniques/T1090/) | Command & Control | Attribué par MITRE (AA25-239A, Cisco Talos, Trend Micro…) | MITRE G1045 | HIGH |  | Oui |
| 55 | Multi-hop Proxy | [T1090.003](https://attack.mitre.org/techniques/T1090/003/) | Command & Control | Attribué par MITRE (AA25-239A, Cisco Talos, Trend Micro…) | MITRE G1045 | HIGH |  | Oui |
| 56 | Non-Application Layer Protocol | [T1095](https://attack.mitre.org/techniques/T1095/) | Command & Control | Attribué par MITRE (AA25-239A, Cisco Talos, Trend Micro…) | MITRE G1045 | HIGH |  | Oui |
| 57 | Ingress Tool Transfer | [T1105](https://attack.mitre.org/techniques/T1105/) | Command & Control | Attribué par MITRE (AA25-239A, Cisco Talos, Trend Micro…) | MITRE G1045 | HIGH |  | Oui |
| 58 | Standard Encoding | [T1132.001](https://attack.mitre.org/techniques/T1132/001/) | Command & Control | Attribué par MITRE (AA25-239A, Cisco Talos, Trend Micro…) | MITRE G1045 | HIGH |  | Oui |
| 59 | Non-Standard Port | [T1571](https://attack.mitre.org/techniques/T1571/) | Command & Control | Attribué par MITRE (AA25-239A, Cisco Talos, Trend Micro…) | MITRE G1045 | HIGH |  | Oui |
| 60 | Protocol Tunneling | [T1572](https://attack.mitre.org/techniques/T1572/) | Command & Control | Attribué par MITRE (AA25-239A, Cisco Talos, Trend Micro…) | MITRE G1045 | HIGH |  | Oui |
| 61 | Traffic Duplication | [T1020.001](https://attack.mitre.org/techniques/T1020/001/) | Exfiltration | Attribué par MITRE (AA25-239A, Cisco Talos, Trend Micro…) | MITRE G1045 | HIGH |  | Oui |
| 62 | Exfiltration Over Unencrypted Non-C2 Protocol | [T1048.003](https://attack.mitre.org/techniques/T1048/003/) | Exfiltration | Attribué par MITRE (AA25-239A, Cisco Talos, Trend Micro…) | MITRE G1045 | HIGH |  | Oui |
---

## CVE exploitées (accès initial)

| CVE | Produit | Source |
|-----|---------|--------|
| **CVE-2023-20198** | Cisco IOS XE (interface web, contournement d'authentification) | AA25-239A |
| **CVE-2023-20273** | Cisco IOS XE (injection de commandes, élévation) | AA25-239A |
| **CVE-2018-0171** | Cisco IOS / IOS XE Smart Install (RCE) — usage confirmé par Cisco | AA25-239A, Cisco |
| **CVE-2024-21887** (+ CVE-2023-46805) | Ivanti Connect Secure / Policy Secure (chaîne bypass + injection) | AA25-239A, Tenable |
| **CVE-2024-3400** | Palo Alto PAN-OS GlobalProtect (injection de commandes) | AA25-239A |
| CVE-2023-48788 | FortiClient EMS (injection SQL) | Tenable |
| (non précisée) | Citrix NetScaler Gateway — opérateur européen, juillet 2025 | Darktrace |

> Cisco et Talos notent que, dans la plupart des incidents Cisco, l'accès a été obtenu par **identifiants volés** plutôt que par exploitation : un équipement à jour reste exposé si ses identifiants sont compromis.

---

## Détection & Hunting (défensif)

**Équipements réseau (persistance Salt Typhoon)**
1. **Configurations** — Comparer régulièrement les configurations des routeurs et commutateurs à une référence (`show running-config`), et alerter sur les nouvelles ACL, les comptes locaux, les clés SSH autorisées (T1098.004) et les services sur ports non standards (T1571).
2. **Duplication de trafic (T1020.001)** — Alerter sur la création de sessions SPAN/RSPAN/ERSPAN ou de miroirs de paquets non documentés.
3. **Conteneurs embarqués (T1610/T1543.005)** — Alerter sur l'activation de Guest Shell / IOx sur Cisco IOS XE hors usage approuvé.
4. **Tunnels et contournement de bordure (T1572/T1599)** — Repérer les tunnels GRE/IPsec inattendus et les modifications de pare-feu réseau (T1686.002).
5. **Nettoyage des traces (T1070.*, T1685.006)** — Centraliser les journaux des équipements hors de l'équipement lui-même (syslog et TACACS+ distants), pour que l'effacement local ne fasse pas disparaître la preuve.
6. **Exposition** — Retirer les interfaces de gestion d'Internet, désactiver Smart Install, appliquer les correctifs des CVE ci-dessus en priorité absolue.

**Frameworks agentiques (ARTEX & co., GTIG / Microsoft)**
7. **Vitesse** — Rafales d'appels d'API de gestion, de tests de permissions ou d'énumération en quelques secondes (bursts de 2 à 25 s ; 27 événements en 23 s).
8. **Artefacts** — Fichiers `artex-probe-*` (5 chiffres croissants), comptes contenant `ArtexProbe`, fichiers `.jsp` éphémères en zone web, modifications de `general_log`/`general_log_file`.
9. **Exfiltration** — URL `webhook.site` en rotation (491 dans une seule intrusion), `curl` récupérant des scripts PowerShell ou batch générés à la volée.
10. **Identité** — Password spraying à très haute fréquence (plus de 2 900 tentatives par minute dans le cas Storm-0940), authentifications réussies d'identités privilégiées ou de principaux de service depuis des ASN d'hébergeurs.
11. **Règles existantes (Google SecOps)** — Suspicious Webhook.Site Interaction, Suspicious Curl Invocation, Cmd Launching Curl, AWS GetCallerIdentity.
