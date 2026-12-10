# TTPs Mapping — The Gentlemen (G1058)

**Derniere mise a jour :** 2026-10
**Evidence cutoff :** Octobre 2026
**Base ATT&CK :** Enterprise **v20** (publiee le 13 oct. 2026)
**Techniques identifiees :** 61 (union G1058 groupe + S9051 ransomware)
**Sources :** MITRE G1058 & S9051, Microsoft MSTIC, Trend Micro, Check Point, ESET, Unit 42, Group-IB, Sophos, Huntress, Intel 471

> **Note v20 :** ATT&CK v20 a scinde l'ancien *Defense Evasion* en deux tactiques : **Stealth (TA0005)** et **Defense Impairment (TA0112)**. Les IDs type `T1562.*` / `T1070.001` utilises dans les autres dossiers du repo sont **revoques** et remplaces (T1562.001 -> T1685, T1070.001 -> T1685.005, etc.). Ce dossier utilise directement la taxonomie v20.

---

## Legende

| Niveau | Signification |
|--------|---------------|
| **HIGH** | Technique attribuee a G1058/S9051 par MITRE v20 et/ou corroboree par >=2 sources primaires |
| **MEDIUM** | Documentee par une seule source editeur, ou attribuee a l'ecosysteme partage (INC/affilies) |

---

## Table de mapping (officiel MITRE v20)

| # | Technique | ID | Tactique | Source(s) | Confiance |
|---|-----------|----|----------|-----------|-----------|
| 1 | Domains | [T1583.001](https://attack.mitre.org/techniques/T1583/001/) | Resource Development | Sophos, ESET, Check Point, Trend Micro | HIGH |
| 2 | Establish Accounts | [T1585](https://attack.mitre.org/techniques/T1585/) | Resource Development | Huntress, Trend Micro | HIGH |
| 3 | Social Media Accounts | [T1585.001](https://attack.mitre.org/techniques/T1585/001/) | Resource Development | Sophos, Check Point | HIGH |
| 4 | Tool | [T1588.002](https://attack.mitre.org/techniques/T1588/002/) | Resource Development | Intel 471, Sophos, ESET, Unit 42, Trend Micro | HIGH |
| 5 | Written Content | [T1683.001](https://attack.mitre.org/techniques/T1683/001/) | Resource Development | Microsoft, Intel 471, Sophos, Check Point, Huntress, Trend Micro | HIGH |
| 6 | Audio-Visual Content | [T1683.002](https://attack.mitre.org/techniques/T1683/002/) | Resource Development | Microsoft, Check Point, Unit 42 | HIGH |
| 7 | Valid Accounts | [T1078](https://attack.mitre.org/techniques/T1078/) | Initial Access | Intel 471, Unit 42, Huntress | HIGH |
| 8 | Exploit Public-Facing Application | [T1190](https://attack.mitre.org/techniques/T1190/) | Initial Access | Intel 471, ESET, Unit 42, Trend Micro | HIGH |
| 9 | Windows Management Instrumentation | [T1047](https://attack.mitre.org/techniques/T1047/) | Execution | Microsoft, Check Point | HIGH |
| 10 | Cron | [T1053.003](https://attack.mitre.org/techniques/T1053/003/) | Execution | Check Point | HIGH |
| 11 | Scheduled Task | [T1053.005](https://attack.mitre.org/techniques/T1053/005/) | Execution | Microsoft, Check Point, Huntress | HIGH |
| 12 | PowerShell | [T1059.001](https://attack.mitre.org/techniques/T1059/001/) | Execution | Microsoft, Trend Micro, Check Point, Huntress | HIGH |
| 13 | Windows Command Shell | [T1059.003](https://attack.mitre.org/techniques/T1059/003/) | Execution | Trend Micro, Check Point, Huntress | HIGH |
| 14 | Hypervisor CLI | [T1059.012](https://attack.mitre.org/techniques/T1059/012/) | Execution | Check Point | HIGH |
| 15 | Native API | [T1106](https://attack.mitre.org/techniques/T1106/) | Execution | Check Point | HIGH |
| 16 | Service Execution | [T1569.002](https://attack.mitre.org/techniques/T1569/002/) | Execution | Microsoft | HIGH |
| 17 | ESXi Administration Command | [T1675](https://attack.mitre.org/techniques/T1675/) | Execution | Check Point | HIGH |
| 18 | Network Logon Script | [T1037.003](https://attack.mitre.org/techniques/T1037/003/) | Persistence | Trend Micro | HIGH |
| 19 | RC Scripts | [T1037.004](https://attack.mitre.org/techniques/T1037/004/) | Persistence | Check Point | HIGH |
| 20 | Modify Registry | [T1112](https://attack.mitre.org/techniques/T1112/) | Persistence | Check Point | HIGH |
| 21 | Windows Service | [T1543.003](https://attack.mitre.org/techniques/T1543/003/) | Persistence | Microsoft, Check Point | HIGH |
| 22 | Registry Run Keys / Startup Folder | [T1547.001](https://attack.mitre.org/techniques/T1547/001/) | Persistence | Microsoft, Check Point | HIGH |
| 23 | Exploitation for Privilege Escalation | [T1068](https://attack.mitre.org/techniques/T1068/) | Privilege Escalation | Unit 42 | HIGH |
| 24 | Group Policy Modification | [T1484.001](https://attack.mitre.org/techniques/T1484/001/) | Privilege Escalation | Trend Micro, Check Point | HIGH |
| 25 | Windows Permissions | [T1222.001](https://attack.mitre.org/techniques/T1222/001/) | Defense Impairment | Microsoft, Check Point | HIGH |
| 26 | Disable or Modify Tools | [T1685](https://attack.mitre.org/techniques/T1685/) | Defense Impairment | Microsoft, Trend Micro, Check Point, Huntress | HIGH |
| 27 | Clear Windows Event Logs | [T1685.005](https://attack.mitre.org/techniques/T1685/005/) | Defense Impairment | Microsoft, Trend Micro, Check Point | HIGH |
| 28 | Windows Host Firewall | [T1686.003](https://attack.mitre.org/techniques/T1686/003/) | Defense Impairment | Microsoft, Check Point, Trend Micro | HIGH |
| 29 | Downgrade Attack | [T1689](https://attack.mitre.org/techniques/T1689/) | Defense Impairment | Check Point | HIGH |
| 30 | Prevent Command History Logging | [T1690](https://attack.mitre.org/techniques/T1690/) | Defense Impairment | Check Point | HIGH |
| 31 | Obfuscated Files or Information | [T1027](https://attack.mitre.org/techniques/T1027/) | Stealth | Microsoft | HIGH |
| 32 | Software Packing | [T1027.002](https://attack.mitre.org/techniques/T1027/002/) | Stealth | ESET | HIGH |
| 33 | Command Obfuscation | [T1027.010](https://attack.mitre.org/techniques/T1027/010/) | Stealth | Trend Micro | HIGH |
| 34 | Masquerading | [T1036](https://attack.mitre.org/techniques/T1036/) | Stealth | ESET | HIGH |
| 35 | Invalid Code Signature | [T1036.001](https://attack.mitre.org/techniques/T1036/001/) | Stealth | ESET | HIGH |
| 36 | Masquerade Task or Service | [T1036.004](https://attack.mitre.org/techniques/T1036/004/) | Stealth | Microsoft, Check Point | HIGH |
| 37 | Match Legitimate Resource Name or Location | [T1036.005](https://attack.mitre.org/techniques/T1036/005/) | Stealth | ESET | HIGH |
| 38 | Clear Command History | [T1070.003](https://attack.mitre.org/techniques/T1070/003/) | Stealth | Microsoft | HIGH |
| 39 | File Deletion | [T1070.004](https://attack.mitre.org/techniques/T1070/004/) | Stealth | Microsoft, Trend Micro, Check Point | HIGH |
| 40 | Clear Network Connection History and Configurations | [T1070.007](https://attack.mitre.org/techniques/T1070/007/) | Stealth | Microsoft, Trend Micro, Check Point | HIGH |
| 41 | Hidden Files and Directories | [T1564.001](https://attack.mitre.org/techniques/T1564/001/) | Stealth | Microsoft, Check Point | HIGH |
| 42 | File/Path Exclusions | [T1564.012](https://attack.mitre.org/techniques/T1564/012/) | Stealth | Microsoft, Trend Micro, Check Point, Huntress | HIGH |
| 43 | Delay Execution | [T1678](https://attack.mitre.org/techniques/T1678/) | Stealth | Microsoft, Trend Micro, Check Point | HIGH |
| 44 | Selective Exclusion | [T1679](https://attack.mitre.org/techniques/T1679/) | Stealth | Microsoft, Check Point | HIGH |
| 45 | Remote System Discovery | [T1018](https://attack.mitre.org/techniques/T1018/) | Discovery | Intel 471 | HIGH |
| 46 | File and Directory Discovery | [T1083](https://attack.mitre.org/techniques/T1083/) | Discovery | Microsoft | HIGH |
| 47 | Network Share Discovery | [T1135](https://attack.mitre.org/techniques/T1135/) | Discovery | Microsoft, Check Point | HIGH |
| 48 | Domain Trust Discovery | [T1482](https://attack.mitre.org/techniques/T1482/) | Discovery | Trend Micro | HIGH |
| 49 | Local Storage Discovery | [T1680](https://attack.mitre.org/techniques/T1680/) | Discovery | Check Point | HIGH |
| 50 | Remote Desktop Protocol | [T1021.001](https://attack.mitre.org/techniques/T1021/001/) | Lateral Movement | Trend Micro | HIGH |
| 51 | SMB/Windows Admin Shares | [T1021.002](https://attack.mitre.org/techniques/T1021/002/) | Lateral Movement | Microsoft, Check Point, Trend Micro | HIGH |
| 52 | Local Data Staging | [T1074.001](https://attack.mitre.org/techniques/T1074/001/) | Collection | Microsoft, Check Point, Huntress, Trend Micro | HIGH |
| 53 | Proxy | [T1090](https://attack.mitre.org/techniques/T1090/) | Command & Control | Huntress | HIGH |
| 54 | Remote Desktop Software | [T1219.002](https://attack.mitre.org/techniques/T1219/002/) | Command & Control | Trend Micro | HIGH |
| 55 | Data Encrypted for Impact | [T1486](https://attack.mitre.org/techniques/T1486/) | Impact | Sophos, ESET, Huntress, Trend Micro, Microsoft, Check Point | HIGH |
| 56 | Service Stop | [T1489](https://attack.mitre.org/techniques/T1489/) | Impact | Microsoft, Check Point, Trend Micro | HIGH |
| 57 | Inhibit System Recovery | [T1490](https://attack.mitre.org/techniques/T1490/) | Impact | Microsoft, Trend Micro, Check Point, Unit 42 | HIGH |
| 58 | Internal Defacement | [T1491.001](https://attack.mitre.org/techniques/T1491/001/) | Impact | Microsoft, Check Point | HIGH |
| 59 | System Shutdown/Reboot | [T1529](https://attack.mitre.org/techniques/T1529/) | Impact | Check Point | HIGH |
| 60 | Disk Content Wipe | [T1561.001](https://attack.mitre.org/techniques/T1561/001/) | Impact | Check Point | HIGH |
| 61 | Financial Theft | [T1657](https://attack.mitre.org/techniques/T1657/) | Impact | Microsoft, Sophos, ESET, Check Point, Unit 42, Trend Micro | HIGH |
---

## Apport exclusif des sources editeurs (non encore attribue a G1058/S9051 dans MITRE v20)

Ces techniques sont documentees par les rapports 2025-2026 mais pas (encore) portees sur les pages MITRE du groupe. A integrer en surveillance.

| ID | Technique | Tactique | Comportement documente | Source | Confiance |
|----|-----------|----------|------------------------|--------|-----------|
| T1133 | External Remote Services | Initial Access | VPN SSL FortiGate sans MFA, sessions multi-IP dans la 1re heure | Sophos | HIGH |
| T1110.001 | Password Guessing | Credential Access | Brute force VPN/panels web (969 identifiants obtenus) | Group-IB | MEDIUM |
| T1078.002 | Valid Accounts: Domain | Initial Access/Lateral | Credentials de domaine valides pour RDP/pivot | Trend Micro, Huntress, Sophos | HIGH |
| T1003.001 | OS Credential Dumping: LSASS | Credential Access | Dump LSASS, Mimikatz | Sophos, Group-IB | HIGH |
| T1003.004 | LSA Secrets | Credential Access | Impacket dpapi.py, DonPAPI (backup key DPAPI) | Group-IB | MEDIUM |
| T1555.003 | Credentials from Web Browsers | Credential Access | ChromeKB3.exe (extraction app-bound Chrome) | Group-IB | MEDIUM |
| T1557.001 | LLMNR/NBT-NS Poisoning + SMB Relay | Credential Access | Empoisonnement resolution de noms + relais SMB | Group-IB | MEDIUM |
| T1087.002 | Account Discovery: Domain | Discovery | NetExec, 1.bat (enumeration 60+ comptes/groupes) | Group-IB, Trend Micro | HIGH |
| T1069.002 | Permission Groups: Domain | Discovery | Enumeration groupes de domaine | Trend Micro | HIGH |
| T1615 | Group Policy Discovery | Discovery | Reconnaissance GPO (gpmc.msc/gpme.msc) | Trend Micro | MEDIUM |
| T1046 | Network Service Discovery | Discovery | Nmap (nmap-7.97-setup.exe), Advanced IP Scanner | Trend Micro | HIGH |
| T1021.004 | Remote Services: SSH | Lateral Movement | PuTTY (pivot SSH, scope incertain) | Trend Micro | MEDIUM |
| T1570 | Lateral Tool Transfer | Lateral Movement | Diffusion payload via NETLOGON/SYSVOL | Intel 471, Trend Micro | HIGH |
| T1572 | Protocol Tunneling | Command & Control | Chisel, Cloudflared (service Windows) | Group-IB, Sophos | HIGH |
| T1219 | Remote Access Tools | Command & Control | AnyDesk, Datto RMM, Splashtop | Sophos, Trend Micro | HIGH |
| T1098 / T1098.007 | Account Manipulation | Persistence | Ajout de comptes aux groupes admin local/domaine | Intel 471, Sophos | HIGH |
| T1136.002 | Create Account: Domain | Persistence | Creation compte de domaine (ex. MicrosoftSupporte) | Group-IB | MEDIUM |
| T1048.002 | Exfil Over Asymmetric Encrypted Non-C2 | Exfiltration | rclone/SFTP (avastrclone.exe), WinSCP | Group-IB, Sophos, Trend Micro | HIGH |
| T1567.002 | Exfiltration to Cloud Storage | Exfiltration | MEGAsync, Wasabi, Restic, MinIO (mc), FileZilla | Sophos | HIGH |
| T1059.006 | Command and Scripting: Python | Execution | Scripts Python (userpassfort.py, outillage) | Group-IB | MEDIUM |
| T1588.006 | Vulnerabilities | Resource Development | Acquisition/dev d'exploits (Fortinet, Veeam, ESXi) | Group-IB | HIGH |
| T1588.007 | Artificial Intelligence | Resource Development | Usage LLM commerciaux (OpenRouter) pour outillage/negociation | ESET, SOCRadar, CloudSEK | MEDIUM |
| T1682 | Query Public AI Services | Reconnaissance | ChatGPT/Claude/Gemini pour recon et redaction | SOCRadar, CloudSEK | MEDIUM |

---

## CVE exploitees / outillees (acces initial & escalade)

| CVE | Produit | Usage | Confiance |
|-----|---------|-------|-----------|
| **CVE-2024-55591** | FortiOS / FortiProxy | Auth bypass interface d'administration — **vecteur d'acces initial principal** | HIGH |
| CVE-2025-33073 | Windows SMB Client | Relais NTLM | HIGH |
| CVE-2025-32433 | Erlang/OTP SSH | Acces initial edge | HIGH |
| CVE-2025-55182 | React2Shell | Acces initial | MEDIUM |
| CVE-2025-7771 | ThrottleStop.sys (ThrottleBlood) | BYOVD — kill EDR/AV | HIGH |
| CVE-2024-37085 | VMware ESXi | Auth bypass via groupe AD "ESX Admins" | HIGH |
| CVE-2023-27532 | Veeam Backup & Replication | Extraction de credentials | MEDIUM |
| CVE-2025-32463 | Sudo (Linux) | LPE — partage en interne, usage non confirme | LOW |

---

## Variante ESXi / Linux / NAS (S9051)

| Comportement | Technique | Note |
|---|---|---|
| Lockers natifs Windows / Linux / ESXi / BSD / NAS | T1486 | Multi-plateforme (Go) |
| Persistence ESXi via crontab (@reboot, delai 60s) | T1053.003 | Binaire masque `/bin/.vmware-authd` |
| Arret propre des VM avant chiffrement | T1529 | `vim-cmd vmsvc/power.off` |
| Commandes d'administration ESXi | T1675 / T1059.012 | `esxcli`, `vmkfstools` |
| Persistence service ESXi | T1037.004 | RC scripts |
| Suppression des traces | T1690 | Redirection `/dev/null 2>&1` |

---

## Detection & Hunting (defensif)

Priorites de detection derivees du mapping ci-dessus (a cabler en regles SIEM/EDR) :

1. **Anti-recovery (impact imminent)** — `vssadmin delete shadows`, `wmic shadowcopy delete`, `bcdedit`. Alerte critique, declenchement IR immediat.
2. **Tamper Defender** — `Set-MpPreference -DisableRealtimeMonitoring`, `Add-MpPreference -ExclusionPath C:\`. Corroborer avec Tamper Protection.
3. **BYOVD** — activer la **Microsoft Vulnerable Driver Blocklist** / WDAC ; alerter sur le chargement des drivers listes (ThrottleBlood, G11, dmx, nogbc, eb, havoc). >400 noms de process EDR/AV cibles par GentleKiller.
4. **Escalade AD** — ajout de comptes aux groupes privilegies (`net ... /add /domain`), creation de comptes suspects (MicrosoftSupporte), modification GPO sur DC (hunt Intel 471 / Verity471).
5. **Persistence** — creation de taches `gentlemen*`, `Update*`, `WindowsConnSvc`, services `Def*`/`Update*`, cles Run `GupdateS`/`GupdateU`.
6. **Self-spread** — deploiement via NETLOGON/SYSVOL, PsExec vers `C$\Temp`, partage cache `share$`, reactivation SMB1.
7. **Exfiltration** — egress volumineux vers MEGA/Wasabi/SFTP, binaires rclone/restic renommes (`avastrclone.exe`).
8. **Acces initial** — logins VPN FortiGate depuis IP inhabituelles/sans MFA, comptes FortiGate hors referentiel (`support_fortinet`, `badmin`, `forti-api`), exposition CVE-2024-55591.

Requetes de chasse publiees : Microsoft Defender XDR (Advanced Hunting sur les SHA-256 encrypteur), Trend Vision One (`processCmd: /--password\s+(\w{8})\b/ AND objectFilePath: README-GENTLEMEN.txt`), Intel 471/Verity471 HUNTER (ajout groupe privilegie), SOC Prime Sigma (ESET/Check Point).

