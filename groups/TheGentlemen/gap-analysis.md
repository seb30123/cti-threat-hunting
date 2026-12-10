# Gap Analysis — The Gentlemen vs MITRE Officiel

**Date :** 2026-10
**Références MITRE :** [G1058](https://attack.mitre.org/groups/G1058/) (groupe) · [S9051](https://attack.mitre.org/software/S9051/) (ransomware)
**Base ATT&CK :** Enterprise **v20** (13 oct. 2026)
**Techniques dans ma layer :** 61 (officiel MITRE) + 23 (apport éditeurs, cf. ttps-mapping.md)

---

## Résultats globaux

| Catégorie | Nombre |
|-----------|--------|
| Techniques officielles G1058 + S9051 (v20) | 61 |
| Dont attribuées au **groupe** (G1058) | 17 |
| Dont attribuées au **ransomware** (S9051) | 45 (chevauchement sur T1486) |
| Techniques éditeurs non encore dans MITRE | 23 |
| **Couverture totale de ma layer** | **84 techniques** |

> Particularité : contrairement aux autres dossiers du repo (où ma layer *sous-couvre* MITRE), ici l'attribution MITRE est **très récente et exhaustive** (G1058/S9051 créés sept. 2026). Ma layer **égale** l'officiel sur les 61 techniques et l'**étend** de 23 techniques issues des rapports 2025-2026 non encore portées sur les pages MITRE du groupe.

---

## ⚠️ Note de migration ATT&CK v18 → v20 (impacte TOUT le repo)

ATT&CK **v20** (13 oct. 2026) a restructuré l'ancienne tactique *Defense Evasion* en deux tactiques distinctes. Plusieurs IDs utilisés dans les dossiers **APT28 / APT44 / LockBit / Lapsus$** sont désormais **révoqués** et doivent être remappés :

| ID utilisé dans le repo (ancien) | Statut v20 | Remplacement v20 |
|---|---|---|
| T1562.001 Disable or Modify Tools | **Révoqué** | **T1685** (Defense Impairment) |
| T1562.004 Disable/Modify System Firewall | **Révoqué** | **T1686** / T1686.003 (Windows Host Firewall) |
| T1562.009 Safe Mode Boot | **Révoqué** | **T1688** |
| T1070.001 Clear Windows Event Logs | **Révoqué** | **T1685.005** |
| T1574.002 DLL Side-Loading | **Révoqué** | **T1574.001** |

Nouvelles tactiques : **Stealth (TA0005)** et **Defense Impairment (TA0112)**. À planifier : un passe de remapping sur les layers des 5 groupes déjà complétés.

---

## Techniques confirmées par MITRE (extrait, v20)

| ID | Technique | Niveau attribution |
|----|-----------|--------------------|
| T1190 | Exploit Public-Facing Application | G1058 |
| T1078 | Valid Accounts | G1058 |
| T1486 | Data Encrypted for Impact | G1058 + S9051 |
| T1657 | Financial Theft (double extorsion) | G1058 |
| T1588.002 | Tool (GentleKiller / BYOVD) | G1058 |
| T1683.001/.002 | Written / Audio-Visual Content (branding, wallpaper) | G1058 |
| T1490 | Inhibit System Recovery | S9051 |
| T1489 | Service Stop | S9051 |
| T1484.001 | Group Policy Modification | S9051 |
| T1037.003 | Network Logon Script (NETLOGON) | S9051 |
| T1675 / T1059.012 | ESXi Administration Command / Hypervisor CLI | S9051 |
| T1561.001 | Disk Content Wipe | S9051 |
| T1689 | Downgrade Attack (SMB1) | S9051 |

*(liste complète des 61 dans [ttps-mapping.md](./ttps-mapping.md))*

---

## Techniques importantes NON couvertes par MITRE (apport de mes recherches)

| ID | Technique | Pourquoi manquée | Source |
|----|-----------|-----------------|--------|
| T1133 | External Remote Services | Accès VPN FortiGate sans MFA — comportement non annoté par MITRE | Sophos |
| T1110.001 | Password Guessing | Brute force VPN (969 creds) — non porté sur G1058 | Group-IB |
| T1003.001 / .004 | LSASS / LSA Secrets | Mimikatz, Impacket dpapi.py — niveau affilié | Sophos, Group-IB |
| T1557.001 | LLMNR/NBT-NS + SMB Relay | Documenté Group-IB, absent de S9051 | Group-IB |
| T1572 | Protocol Tunneling | Chisel/Cloudflared — absent | Group-IB, Sophos |
| T1048.002 / T1567.002 | Exfiltration (SFTP / cloud) | rclone/MEGA/Wasabi — non annoté MITRE | Sophos, Group-IB |
| T1588.007 / T1682 | Artificial Intelligence | Usage LLM — technique v20 récente, pas encore sur G1058 | ESET, SOCRadar |

---

## Points de vigilance (confidence modeling)

1. **Écosystème partagé** : une partie des IOCs réseau (45.227.254.0/24, domaines) provient d'une infra **mutualisée INC/Gentlemen** → confiance MEDIUM, ne pas attribuer durement au cœur Gentlemen.
2. **Extension de chiffrement aléatoire** par build (.7mtzhh, .umc16h, .fjn1jw, .i8p14s…) → **ne pas traiter comme IOC statique** ; privilégier la détection comportementale (pattern extension aléatoire + README-GENTLEMEN.txt).
3. **IOCs réseau périssables** : IP C2 à hunter puis bloquer **après validation** uniquement (risque de faux positifs / réutilisation d'hébergeurs légitimes).
4. **Taux de confirmation ~11 %** : les revendications DLS surévaluent l'impact réel → corréler avant toute communication.
