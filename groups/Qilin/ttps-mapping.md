# TTPs Mapping — Qilin / Agenda (S1242)

**Derniere mise a jour :** 2026-10
**Evidence cutoff :** Octobre 2026
**Base ATT&CK :** Enterprise **v20** (13 oct. 2026)
**Techniques identifiees :** 52 (MITRE S1242) + apport editeurs
**Sources :** MITRE S1242, Cisco Talos (oct. 2025), Arctic Wolf (juil. 2026), MoxFIVE (2026), SOCRadar, CyberFlorida

> **Note v20 :** Qilin n'a pas (encore) de fiche *groupe* G#### dans MITRE ; l'attribution officielle passe par le **logiciel S1242 (Qilin/Agenda)**. Les rapports Talos utilisent encore des IDs v18 (T1562.001, T1070.001) desormais revoques — ce dossier applique la taxonomie **v20** (T1685, T1685.005, nouvelles tactiques Stealth TA0005 / Defense Impairment TA0112).

---

## Legende

| Niveau | Signification |
|--------|---------------|
| **HIGH** | Technique attribuee a S1242 par MITRE v20 et/ou corroboree par >=2 sources primaires |
| **MEDIUM** | Documentee par une seule source editeur, ou variable selon l'affilie |

---

## Table de mapping (officiel MITRE S1242, v20)

| # | Technique | ID | Tactique | Source | Confiance |
|---|-----------|----|----------|--------|-----------|
| 1 | Exploit Public-Facing Application | [T1190](https://attack.mitre.org/techniques/T1190/) | Initial Access | MITRE S1242 | HIGH |
| 2 | Spearphishing Attachment | [T1566.001](https://attack.mitre.org/techniques/T1566/001/) | Initial Access | MITRE S1242 | HIGH |
| 3 | Spearphishing Link | [T1566.002](https://attack.mitre.org/techniques/T1566/002/) | Initial Access | MITRE S1242 | HIGH |
| 4 | Windows Management Instrumentation | [T1047](https://attack.mitre.org/techniques/T1047/) | Execution | MITRE S1242 | HIGH |
| 5 | Scheduled Task | [T1053.005](https://attack.mitre.org/techniques/T1053/005/) | Execution | MITRE S1242 | HIGH |
| 6 | PowerShell | [T1059.001](https://attack.mitre.org/techniques/T1059/001/) | Execution | MITRE S1242 | HIGH |
| 7 | Windows Command Shell | [T1059.003](https://attack.mitre.org/techniques/T1059/003/) | Execution | MITRE S1242 | HIGH |
| 8 | Native API | [T1106](https://attack.mitre.org/techniques/T1106/) | Execution | MITRE S1242 | HIGH |
| 9 | Malicious Link | [T1204.001](https://attack.mitre.org/techniques/T1204/001/) | Execution | MITRE S1242 | HIGH |
| 10 | Malicious File | [T1204.002](https://attack.mitre.org/techniques/T1204/002/) | Execution | MITRE S1242 | HIGH |
| 11 | Registry Run Keys / Startup Folder | [T1547.001](https://attack.mitre.org/techniques/T1547/001/) | Persistence | MITRE S1242 | HIGH |
| 12 | Winlogon Helper DLL | [T1547.004](https://attack.mitre.org/techniques/T1547/004/) | Persistence | MITRE S1242 | HIGH |
| 13 | Bypass User Account Control | [T1548.002](https://attack.mitre.org/techniques/T1548/002/) | Privilege Escalation | MITRE S1242 | HIGH |
| 14 | Modify Registry | [T1112](https://attack.mitre.org/techniques/T1112/) | Defense Impairment | MITRE S1242 | HIGH |
| 15 | File and Directory Permissions Modification | [T1222](https://attack.mitre.org/techniques/T1222/) | Defense Impairment | MITRE S1242 | HIGH |
| 16 | Group Policy Modification | [T1484.001](https://attack.mitre.org/techniques/T1484/001/) | Defense Impairment | MITRE S1242 | HIGH |
| 17 | Disable or Modify Tools | [T1685](https://attack.mitre.org/techniques/T1685/) | Defense Impairment | MITRE S1242 | HIGH |
| 18 | Clear Windows Event Logs | [T1685.005](https://attack.mitre.org/techniques/T1685/005/) | Defense Impairment | MITRE S1242 | HIGH |
| 19 | Safe Mode Boot | [T1688](https://attack.mitre.org/techniques/T1688/) | Defense Impairment | MITRE S1242 | HIGH |
| 20 | Encrypted/Encoded File | [T1027.013](https://attack.mitre.org/techniques/T1027/013/) | Stealth | MITRE S1242 | HIGH |
| 21 | Masquerade Task or Service | [T1036.004](https://attack.mitre.org/techniques/T1036/004/) | Stealth | MITRE S1242 | HIGH |
| 22 | Match Legitimate Resource Name or Location | [T1036.005](https://attack.mitre.org/techniques/T1036/005/) | Stealth | MITRE S1242 | HIGH |
| 23 | Dynamic-link Library Injection | [T1055.001](https://attack.mitre.org/techniques/T1055/001/) | Stealth | MITRE S1242 | HIGH |
| 24 | File Deletion | [T1070.004](https://attack.mitre.org/techniques/T1070/004/) | Stealth | MITRE S1242 | HIGH |
| 25 | Access Token Manipulation | [T1134](https://attack.mitre.org/techniques/T1134/) | Stealth | MITRE S1242 | HIGH |
| 26 | Execution Guardrails | [T1480](https://attack.mitre.org/techniques/T1480/) | Stealth | MITRE S1242 | HIGH |
| 27 | Mutual Exclusion | [T1480.002](https://attack.mitre.org/techniques/T1480/002/) | Stealth | MITRE S1242 | HIGH |
| 28 | Delay Execution | [T1678](https://attack.mitre.org/techniques/T1678/) | Stealth | MITRE S1242 | HIGH |
| 29 | LSASS Memory | [T1003.001](https://attack.mitre.org/techniques/T1003/001/) | Credential Access | MITRE S1242 | HIGH |
| 30 | System Service Discovery | [T1007](https://attack.mitre.org/techniques/T1007/) | Discovery | MITRE S1242 | HIGH |
| 31 | Query Registry | [T1012](https://attack.mitre.org/techniques/T1012/) | Discovery | MITRE S1242 | HIGH |
| 32 | System Network Configuration Discovery | [T1016](https://attack.mitre.org/techniques/T1016/) | Discovery | MITRE S1242 | HIGH |
| 33 | Remote System Discovery | [T1018](https://attack.mitre.org/techniques/T1018/) | Discovery | MITRE S1242 | HIGH |
| 34 | Process Discovery | [T1057](https://attack.mitre.org/techniques/T1057/) | Discovery | MITRE S1242 | HIGH |
| 35 | Domain Groups | [T1069.002](https://attack.mitre.org/techniques/T1069/002/) | Discovery | MITRE S1242 | HIGH |
| 36 | System Information Discovery | [T1082](https://attack.mitre.org/techniques/T1082/) | Discovery | MITRE S1242 | HIGH |
| 37 | File and Directory Discovery | [T1083](https://attack.mitre.org/techniques/T1083/) | Discovery | MITRE S1242 | HIGH |
| 38 | Local Account | [T1087.001](https://attack.mitre.org/techniques/T1087/001/) | Discovery | MITRE S1242 | HIGH |
| 39 | Domain Account | [T1087.002](https://attack.mitre.org/techniques/T1087/002/) | Discovery | MITRE S1242 | HIGH |
| 40 | Network Share Discovery | [T1135](https://attack.mitre.org/techniques/T1135/) | Discovery | MITRE S1242 | HIGH |
| 41 | Virtual Machine Discovery | [T1673](https://attack.mitre.org/techniques/T1673/) | Discovery | MITRE S1242 | HIGH |
| 42 | Local Storage Discovery | [T1680](https://attack.mitre.org/techniques/T1680/) | Discovery | MITRE S1242 | HIGH |
| 43 | SMB/Windows Admin Shares | [T1021.002](https://attack.mitre.org/techniques/T1021/002/) | Lateral Movement | MITRE S1242 | HIGH |
| 44 | SSH | [T1021.004](https://attack.mitre.org/techniques/T1021/004/) | Lateral Movement | MITRE S1242 | HIGH |
| 45 | Lateral Tool Transfer | [T1570](https://attack.mitre.org/techniques/T1570/) | Lateral Movement | MITRE S1242 | HIGH |
| 46 | File Transfer Protocols | [T1071.002](https://attack.mitre.org/techniques/T1071/002/) | Command & Control | MITRE S1242 | HIGH |
| 47 | Remote Desktop Software | [T1219.002](https://attack.mitre.org/techniques/T1219/002/) | Command & Control | MITRE S1242 | HIGH |
| 48 | Data Encrypted for Impact | [T1486](https://attack.mitre.org/techniques/T1486/) | Impact | MITRE S1242 | HIGH |
| 49 | Service Stop | [T1489](https://attack.mitre.org/techniques/T1489/) | Impact | MITRE S1242 | HIGH |
| 50 | Inhibit System Recovery | [T1490](https://attack.mitre.org/techniques/T1490/) | Impact | MITRE S1242 | HIGH |
| 51 | Internal Defacement | [T1491.001](https://attack.mitre.org/techniques/T1491/001/) | Impact | MITRE S1242 | HIGH |
| 52 | System Shutdown/Reboot | [T1529](https://attack.mitre.org/techniques/T1529/) | Impact | MITRE S1242 | HIGH |
---

## Apport exclusif des sources editeurs (hors S1242)

Qilin etant un RaaS, les TTPs varient par affilie ; ces comportements sont documentes 2025-2026 mais non portes sur S1242.

| ID | Technique | Tactique | Comportement documente | Source |
|----|-----------|----------|------------------------|--------|
| T1133 | External Remote Services | Initial Access | VPN/RDP exposes, creds dark web, portails sans MFA | Talos, MoxFIVE |
| T1110.003 | Password Spraying | Credential Access | Tentatives NTLM sur de multiples comptes VPN | Talos |
| T1003.003 | NTDS | Credential Access | `ntdsutil ifm create full` (extraction NTDS.dit) | Arctic Wolf |
| T1003.006 | DCSync (potentiel) | Credential Access | Harvest creds domaine (Mimikatz) | Talos |
| T1555.003 | Credentials from Web Browsers | Credential Access | SharpDecryptPwd, WebBrowserPassView, scripts GPO Chrome | Talos |
| T1552.001 | Credentials In Files | Credential Access | SharpDecryptPwd (WinSCP, FileZilla, TeamViewer, RDCMan...) | Talos |
| T1048 | Exfiltration Over Alternative Protocol | Exfiltration | Cyberduck->Backblaze, Rclone->MEGA, ProtonDrive, FileZilla | Talos, Arctic Wolf |
| T1567.002 | Exfiltration to Cloud Storage | Exfiltration | MEGA / Backblaze / ProtonDrive | Arctic Wolf |
| T1071.001 | Web Protocols (C2) | Command & Control | Cobalt Strike Beacon 4.x HTTPS, profil Malleable (Host: ocsp.verisign.com) | Talos |
| T1573.002 | Asymmetric Encrypted Channel | Command & Control | Cobalt Strike HTTPS/TLS | Talos |
| T1090 | Proxy | Command & Control | SystemBC avant deploiement ransomware | Talos |
| T1219 | Remote Access Tools | Command & Control | AnyDesk, ScreenConnect, Splashtop, TeamViewer, Ngrok, MeshAgent | Talos, Arctic Wolf |
| T1021.001 | Remote Desktop Protocol | Lateral Movement | RDP (secondaire a PsExec) | Talos, Arctic Wolf |
| T1569.002 | Service Execution (PsExec) | Execution | Diffusion encryptor via PsExec/C$ | Talos, Arctic Wolf |
| T1014 | Rootkit (BYOVD) | Stealth | dark-kill (dark.sys), DLL sideloading pour tuer drivers EDR | Talos, MoxFIVE |
| T1110 | Brute Force | Credential Access | Contre portails VPN/web | Talos |
| T1657 | Financial Theft | Impact | Double extorsion + service "Call Lawyer" (pression GDPR/HIPAA), WikiLeaksV2 | MoxFIVE |
| T1498 | Network Denial of Service | Impact | Capacite DDoS integree au panel affilie (triple extorsion) | MoxFIVE |

---

## CVE exploitees (acces initial)

| CVE | Produit | Usage | Confiance |
|-----|---------|-------|-----------|
| **CVE-2026-0257** | Palo Alto PAN-OS GlobalProtect | Auth bypass SSL VPN — campagne juin 2026 (Arctic Wolf) | HIGH |
| CVE-2024-21762 | FortiOS / FortiProxy | RCE (acces initial edge) | HIGH |
| CVE-2024-55591 | FortiOS / FortiProxy | Auth bypass | HIGH |
| CVE-2023-27532 | Veeam Backup & Replication | Extraction de credentials backup | MEDIUM |
| (n/c) | SAP NetWeaver | Vulnerabilites exploitees (sans CVE precisee) | MEDIUM |

---

## Variante ESXi / Linux

| Comportement | Technique | Note |
|---|---|---|
| Script PowerShell vCenter (disable HA/DRS, enable SSH, change root pw, exec sur tous les hotes ESXi) | T1673 / T1021.004 | Pivot hyperviseur |
| Locker Linux execute dans WSL | T1486 | Contournement EDR Windows |
| Reecriture Rust multi-plateforme (ex-Agenda en Go) | T1486 / T1027 | Performances + evasion |

---

## Detection & Hunting (defensif)

1. **Credential dumping** — `comsvcs.dll MiniDump` sur LSASS, `ntdsutil ifm`, Mimikatz, modification WDigest (`UseLogonCredential=1`). Alerte critique.
2. **Anti-recovery** — `vssadmin Delete Shadows /all /quiet`, VSS mis en Manual, ciblage Veeam. Declenchement IR.
3. **Clear logs massif** — PowerShell `GlobalSession.ClearLog()`, effacement enterprise-wide. 
4. **BYOVD / EDR kill** — `dark-kill`/`dark.sys`, HRSword via `mshta runas`, DLL sideloading ; activer la Microsoft Vulnerable Driver Blocklist / WDAC.
5. **Acces initial** — exploitation CVE-2026-0257 (GlobalProtect), logins VPN sans MFA, sessions depuis hostname `kali`, comptes NTLM spray.
6. **Persistence** — tache `TVInstallRestore`, `\MeshUserTask`, cle Run au nom aleatoire `[a-z]{6}`.
7. **C2** — beacon Cobalt Strike avec Host header `ocsp.verisign.com` (mismatch SNI/Host), SystemBC, Ngrok.
8. **Exfiltration** — Cyberduck/Rclone/ProtonDrive/FileZilla vers MEGA/Backblaze ; egress volumineux avant chiffrement.
9. **Staging** — executables dans `C:\PerfLogs\` ; payload `win.exe --password ... --no-admin`.

Requetes/signatures publiees : Snort SID 65446, ClamAV (Qilin / SystemBC / CobaltStrike), reglages Sigma via SOCRadar/Talos (GitHub Talos pour hashes a jour).

