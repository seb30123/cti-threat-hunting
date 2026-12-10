# Gap Analysis — Lazarus Group vs MITRE G0032 Officiel

**Date :** 2026-03
**Layer MITRE référence :** attack.mitre.org/groups/G0032/
**Techniques dans ma layer :** 41
**Evidence cutoff :** Mars 2026

---

## Résultats globaux

| Catégorie | Nombre |
|-----------|--------|
| Techniques dans ma layer | 41 |
| Confirmées directement par MITRE G0032 | ~30 |
| Issues de sources 2024–2026 (Bybit, ClickFix, DeceptiveDevelopment) | ~11 |
| Techniques MITRE officielles non couvertes (estimation) | 30–50+ |
| Taux de couverture estimé | **~45-50%** |

> **Note importante** : MITRE G0032 est l'une des pages groupe les plus denses de l'ATT&CK — plus de 80 techniques listées historiquement. Atteindre 100% est irréaliste dans un mapping focalisé sur les campagnes récentes. **Un taux de ~45-50% centré sur les campagnes 2023-2026 est adéquat pour un livrable CTI actionnable.**

---

## Particularité analytique de Lazarus

Lazarus est le groupe **le plus difficile à mapper** de toute cette série CTI :

### 1. Le problème du "umbrella term"
MITRE G0032 liste des techniques provenant de **tous les sous-groupes** (Lazarus core, APT38, Bluenoroff, Andariel, Famous Chollima/DeceptiveDevelopment, TraderTraitor, Moonstone Sleet...). Certaines techniques ne concernent qu'un sous-groupe spécifique.

**Décision méthodologique** : j'ai mappé les TTPs **actuellement actives** (2023-2026) et les **TTPs historiques signature** (Sony, WannaCry, SWIFT). Les TTPs très anciennes et abandonnées (ex: malware spécifiques 2009-2012) ne sont pas dans ma layer.

### 2. MITRE G1052 séparé (Contagious Interview)
MITRE a créé une page séparée **G1052 (Contagious Interview / DeceptiveDevelopment)** en 2025, **distincte** de G0032. Cela reflète la difficulté d'attribution : les campagnes fake job interview sont-elles Lazarus direct ou un groupe aligné mais distinct ?

Dans cette analyse, j'ai mappé les TTPs de **Contagious Interview comme faisant partie de Lazarus umbrella** car :
- ESET (Virus Bulletin 2025) a confirmé les liens code Tropidoor ↔ PostNapTea (Lazarus 2022)
- Sekoia attribue ClickFake Interview à Lazarus
- Le FBI attribue TraderTraitor (sous-ensemble) à Lazarus

### 3. L'aspect financier n'est pas standard dans ATT&CK
Le framework ATT&CK est historiquement construit pour l'**intrusion adverse**, pas le vol financier. Le Bybit heist pose un défi :
- **T1657 (Financial Theft)** a été ajouté récemment dans MITRE — partiellement grâce à Lazarus
- La manipulation de transactions crypto (injection JS dans Safe{Wallet} UI) n'a pas de technique ATT&CK parfaitement dédiée

---

## Techniques confirmées par MITRE G0032 ✅

| ID | Technique | Ma source | MITRE G0032 |
|----|-----------|-----------|-------------|
| T1589 | Gather Victim Identity Info | MITRE, ESET | ✅ |
| T1589.002 | Gather Victim Email Addresses | MITRE, Microsoft | ✅ |
| T1583.001 | Acquire Infrastructure: Domains | MITRE, Infoblox | ✅ |
| T1588.004 | Obtain Capabilities: Digital Certificates | MITRE, Infoblox | ✅ |
| T1587.001 | Develop Capabilities: Malware | MITRE, ESET | ✅ |
| T1585.001 | Establish Social Media Accounts | MITRE, ESET | ✅ |
| T1566.001 | Spearphishing Attachment | MITRE | ✅ |
| T1566.002 | Spearphishing Link | MITRE | ✅ |
| T1195 | Supply Chain Compromise | Microsoft MSTIC | ✅ |
| T1059.001 | PowerShell | MITRE | ✅ |
| T1204.002 | User Execution: Malicious File | ESET | ✅ |
| T1053.005 | Scheduled Task | MITRE | ✅ |
| T1547.001 | Registry Run Keys | MITRE | ✅ |
| T1547.013 | LaunchAgent (macOS) | MITRE, ESET | ✅ |
| T1574.002 | DLL Side-Loading | MITRE, AhnLab | ✅ |
| T1068 | Exploitation for Priv Escalation | Fortinet | ✅ |
| T1027 | Obfuscated Files | MITRE | ✅ |
| T1218 | Signed Binary Proxy Execution | MITRE | ✅ |
| T1036 | Masquerading | MITRE | ✅ |
| T1140 | Deobfuscate/Decode Files | MITRE | ✅ |
| T1562.001 | Impair Defenses | MITRE | ✅ |
| T1555.003 | Credentials from Browsers | ESET | ✅ |
| T1056.001 | Keylogging | ANY.RUN | ✅ |
| T1083 | File Discovery | ESET | ✅ |
| T1057 | Process Discovery | MITRE | ✅ |
| T1021.002 | SMB/Admin Shares | MITRE | ✅ |
| T1021.001 | RDP | MITRE | ✅ |
| T1005 | Data from Local System | ESET | ✅ |
| T1113 | Screen Capture | ANY.RUN | ✅ |
| T1071.001 | Web Protocols C2 | MITRE | ✅ |
| T1573.001 | Custom Crypto Protocol | US-CERT | ✅ |
| T1105 | Ingress Tool Transfer | ESET | ✅ |
| T1041 | Exfil Over C2 | MITRE | ✅ |
| T1567 | Exfil Over Web Service | MITRE, ESET | ✅ |
| T1485 | Data Destruction | MITRE | ✅ |
| T1486 | Data Encrypted for Impact | MITRE | ✅ |

---

## Techniques issues des sources récentes (2024-2026) 🆕

| ID | Technique | Source | Événement déclencheur |
|----|-----------|--------|----------------------|
| T1596 | Search Open Technical Databases | SentinelOne Labs sept. 2025 | Lazarus surveille Validin/VirusTotal |
| T1199 | Trusted Relationship | FBI PSA Bybit 2025 | Compromission Safe{Wallet} tiers |
| T1204.004 | User Execution: Malicious Copy/Paste | Sekoia mars 2025 | ClickFix tactic — curl commands via faux CAPTCHA |
| T1539 | Steal Web Session Cookie | Wilson Center, CSIS | Tokens AWS Safe{Wallet} — bypass MFA |
| T1657 | Financial Theft | FBI PSA, Wilson Center | Bybit $1,5 Mds — injection JS Safe UI |

---

## Techniques MITRE probablement manquées

MITRE G0032 étant très dense, ces techniques sont probablement listées mais non couvertes dans ma layer focalisée :

| ID | Technique | Pourquoi probablement présente | Priorité v2 |
|----|-----------|-------------------------------|-------------|
| T1078 | Valid Accounts | Utilisation credentials volés | HIGH |
| T1003 | OS Credential Dumping | Multiple sous-techniques probables | HIGH |
| T1087 | Account Discovery | Enumération AD dans campagnes espionnage | MEDIUM |
| T1016 | System Network Config Discovery | Post-compromission | MEDIUM |
| T1560 | Archive Collected Data | Avant exfiltration | MEDIUM |
| T1608 | Stage Capabilities | Staging de payloads | MEDIUM |
| T1055 | Process Injection | Technique classique APT | MEDIUM |
| T1543 | Create or Modify System Process | Services persistence | MEDIUM |
| T1190 | Exploit Public-Facing Application | Campagnes watering hole | HIGH |
| T1189 | Drive-by Compromise | Watering hole historique | MEDIUM |

---

## Leçons analytiques

### 1. Lazarus révèle les limites de l'umbrella term
Un groupe aussi vaste que Lazarus **ne peut pas être mappé efficacement comme une entité unique**. Les analystes CTI professionnels travaillent avec des **sous-clusters** (TraderTraitor pour crypto, APT38 pour banques, Andariel pour SK, etc.). Pour un apprentissage CTI, commencer par les sous-groupes actifs récemment est plus efficace.

### 2. Attribution technique vs attribution politique
Le FBI attribue le Bybit heist à **TraderTraitor** (précis). Les médias disent "Lazarus" (parapluie). Les deux sont vrais, mais à des niveaux de granularité différents. Un analyste CTI doit savoir pivoter entre les deux.

### 3. ATT&CK est en retard sur Lazarus
Plusieurs TTPs actives de Lazarus (ClickFix, Wagemole, AI voice vishing) n'ont été formalisées dans ATT&CK qu'en 2024-2025. Les sources primaires (ESET, Sekoia, SentinelOne, GTIG) précèdent MITRE de 6 à 18 mois.

### 4. Le volet financier reste sous-mappé
ATT&CK manque de techniques spécifiques pour :
- Manipulation de UI de wallet crypto (Bybit)
- Laundering cross-chain via DEX + mixers
- Money laundering-as-a-service
→ Ces activités sont documentées mais mappées de façon imparfaite à T1657 ou hors-framework.

---

## Actions pour la v2

- [ ] Documenter les TTPs spécifiques à TraderTraitor (sous-groupe crypto) séparément
- [ ] Créer une layer dédiée "Contagious Interview / G1052" avec TTPs spécifiques
- [ ] Ajouter T1078 (Valid Accounts) et T1003 (Credential Dumping) avec sources précises
- [ ] Documenter en détail le Bybit kill chain avec mapping ATT&CK complet sur chaque étape
- [ ] Suivre l'évolution MITRE pour ajout de techniques ClickFix/AI vishing/Wagemole

