# Gap Analysis — Qilin vs MITRE Officiel

**Date :** 2026-10
**Référence MITRE :** [S1242](https://attack.mitre.org/software/S1242/) (logiciel Qilin/Agenda) — pas de fiche groupe G####
**Base ATT&CK :** Enterprise **v20** (13 oct. 2026)
**Techniques dans ma layer :** 52 (officiel S1242) + 17 (apport éditeurs)

---

## Résultats globaux

| Catégorie | Nombre |
|-----------|--------|
| Techniques officielles S1242 (v20) | 52 |
| Techniques éditeurs non couvertes par S1242 | 17 |
| **Couverture totale de ma layer** | **~69 techniques** |

> Particularité Qilin : MITRE ne documente que le **logiciel (S1242)**, pas de **groupe**. La couverture S1242 est donc centrée sur le binaire (chiffrement, évasion, découverte) et **sous-représente** la chaîne d'intrusion humaine (accès initial, credential access avancé, exfiltration, C2), bien documentée par les éditeurs. Ma layer complète ce volet humain — c'est là que se situe l'essentiel de l'apport.

---

## ⚠️ Note de migration ATT&CK v18 → v20 (impacte tout le repo et les rapports Talos)

Les tableaux ATT&CK du rapport **Cisco Talos (oct. 2025)** utilisent la taxonomie v18. En v20 (13 oct. 2026), plusieurs IDs sont **révoqués** :

| ID Talos (ancien) | Statut v20 | Remplacement v20 |
|---|---|---|
| T1562.001 Disable or Modify Tools | **Révoqué** | **T1685** (Defense Impairment, TA0112) |
| T1070.001 Clear Windows Event Logs | **Révoqué** | **T1685.005** |
| T1086 PowerShell (déjà déprécié) | **Révoqué** | **T1059.001** |
| T1222 (générique) | Conservé | + sous-technique T1222.001/.002 |

Nouvelles tactiques v20 : **Stealth (TA0005)** et **Defense Impairment (TA0112)**. Ce dossier et la layer Navigator sont déjà en v20.

---

## Techniques confirmées par MITRE S1242 (extrait)

| ID | Technique | Tactique |
|----|-----------|----------|
| T1190 | Exploit Public-Facing Application | Initial Access |
| T1566.001/.002 | Spearphishing (Attachment/Link) | Initial Access |
| T1486 | Data Encrypted for Impact | Impact |
| T1490 | Inhibit System Recovery | Impact |
| T1489 | Service Stop | Impact |
| T1491.001 | Internal Defacement (wallpaper) | Impact |
| T1529 | System Shutdown/Reboot | Impact |
| T1688 | Safe Mode Boot | Defense Impairment |
| T1685 / T1685.005 | Disable Tools / Clear Event Logs | Defense Impairment |
| T1548.002 | Bypass UAC | Privilege Escalation |
| T1055.001 | DLL Injection | Stealth |
| T1480.002 | Mutual Exclusion (mutex) | Stealth |
| T1673 | Virtual Machine Discovery | Discovery |
| T1021.004 | SSH | Lateral Movement |

*(liste complète des 52 dans [ttps-mapping.md](./ttps-mapping.md))*

---

## Techniques importantes NON couvertes par S1242 (apport de mes recherches)

| ID | Technique | Pourquoi manquée | Source |
|----|-----------|-----------------|--------|
| T1133 | External Remote Services | Accès VPN/RDP — hors binaire, donc absent de S1242 | Talos, MoxFIVE |
| T1110.003 | Password Spraying | Spray NTLM sur comptes VPN | Talos |
| T1003.003 | NTDS | `ntdsutil ifm` — chaîne humaine | Arctic Wolf |
| T1555.003 / T1552.001 | Creds navigateurs / dans fichiers | SharpDecryptPwd, WebBrowserPassView | Talos |
| T1048 / T1567.002 | Exfiltration (alt. protocol / cloud) | Cyberduck, Rclone→MEGA, ProtonDrive | Talos, Arctic Wolf |
| T1071.001 / T1573.002 / T1090 | C2 web / chiffré / proxy | Cobalt Strike, SystemBC | Talos |
| T1219 | Remote Access Tools | AnyDesk, ScreenConnect, Ngrok, MeshAgent | Talos, Arctic Wolf |
| T1014 | Rootkit (BYOVD) | dark-kill/dark.sys, HRSword | Talos, MoxFIVE |
| T1657 | Financial Theft | « Call Lawyer », WikiLeaksV2 | MoxFIVE |
| T1498 | Network DoS | DDoS intégré au panel (triple extorsion) | MoxFIVE |

---

## Points de vigilance (confidence modeling)

1. **RaaS = TTPs variables par affilié** : ne pas figer l'accès initial/exfil/RMM en IOC durable ; prioriser le cœur ransomware et les comportements.
2. **Hashes et extensions volatils** : builds par affilié, extension aléatoire par campagne → **détection comportementale** plutôt que signatures statiques ; hashes à jour sur MalwareBazaar / GitHub Talos.
3. **IOCs réseau périssables** : IP VPN/C2 à hunter puis bloquer **après validation** (réutilisation d'hébergeurs type Vultr/Tor).
4. **`ocsp.verisign.com`** : header Host usurpé par Cobalt Strike → **ne pas bloquer** le domaine (légitime) ; détecter le **mismatch SNI/Host**.
5. **Chevauchement d'affiliés** : certains affiliés opèrent aussi sous d'autres RaaS (migration post-RansomHub) → attribution prudente.
