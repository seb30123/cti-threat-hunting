# TTPs Mapping — Lazarus Group

**Dernière mise à jour :** 2026-03
**Evidence cutoff :** Mars 2026
**Techniques identifiées :** 41 Enterprise
**Sources :** MITRE G0032, FBI PSA (Bybit fév. 2025), ESET Virus Bulletin 2025, Sekoia TDR, SentinelOne Labs, Palo Alto Unit 42, Picus Security, Wilson Center, CSIS

---

## ⚠️ Note analytique fondamentale sur Lazarus

Lazarus est le **groupe APT le plus complexe** à mapper :

1. **Umbrella term** — plusieurs sous-groupes avec TTPs partiellement distincts
2. **Triple motivation** — espionnage + financier + sabotage = TTPs extrêmement larges
3. **Multi-plateforme** — Windows + macOS + Linux + mobile — TTPs spécifiques à chaque plateforme
4. **Évolution rapide** — nouveaux malwares/TTPs tous les trimestres (BeaverTail → OtterCookie → Tropidoor → WeaselStore → ClickFix → AI voice...)

Le mapping ci-dessous couvre les TTPs core + les campagnes 2023-2026 (Contagious Interview, ClickFake Interview, Bybit).

---

## Légende

| Niveau | Signification |
|--------|---------------|
| **HIGH** | Documenté dans sources primaires (MITRE, FBI, ESET, Microsoft, Mandiant) |
| **MEDIUM** | Documenté dans sources secondaires ou partiellement corroboré |

---

## Table de mapping

| # | Comportement observé | Source | Technique ATT&CK | ID | Tactic | Confiance |
|---|---------------------|--------|------------------|----|--------|-----------|
| 1 | Recherche LinkedIn ciblée de développeurs crypto, ingénieurs aérospatial, employés financiers | MITRE G0032, ESET 2025 | Gather Victim Identity Info | T1589 | Reconnaissance | HIGH |
| 2 | Collecte d'emails d'employés (incl. comptes personnels) pour social engineering | MITRE G0032, Microsoft MSTIC | Gather Victim Identity Info: Email Addresses | T1589.002 | Reconnaissance | HIGH |
| 3 | Monitoring plateformes CTI publiques (Validin, VirusTotal) pour traquer leur propre détection | SentinelOne Labs sept. 2025 | Search Open Technical Databases | T1596 | Reconnaissance | HIGH |
| 4 | Acquisition de domaines ressemblant à recruteurs légitimes ou plateformes crypto | MITRE G0032, Infoblox | Acquire Infrastructure: Domains | T1583.001 | Resource Development | HIGH |
| 5 | Obtention de certificats SSL pour domaines C2 | MITRE G0032, Infoblox | Obtain Capabilities: Digital Certificates | T1588.004 | Resource Development | HIGH |
| 6 | Développement de malwares propriétaires (BeaverTail, InvisibleFerret, Tropidoor, WeaselStore) | ESET 2025, MITRE G0032 | Develop Capabilities: Malware | T1587.001 | Resource Development | HIGH |
| 7 | Création de faux profils LinkedIn, Upwork, Crypto Jobs List (AI-enhanced personas) | MITRE G1052, ESET 2025 | Establish Accounts: Social Media | T1585.001 | Resource Development | HIGH |
| 8 | Spearphishing via offres d'emploi (Operation Dream Job) + pièces jointes malveillantes | MITRE G0032, ESET | Phishing: Spearphishing Attachment | T1566.001 | Initial Access | HIGH |
| 9 | Spearphishing via liens malveillants sur LinkedIn, X, plateformes freelance | MITRE G0032, Sekoia | Phishing: Spearphishing Link | T1566.002 | Initial Access | HIGH |
| 10 | Compromission supply chain (CyberLink installer 2023, Safe{Wallet} 2025, npm packages 2025) | Microsoft MSTIC, FBI PSA | Supply Chain Compromise | T1195 | Initial Access | HIGH |
| 11 | Compromission de relation de confiance — Bybit via Safe{Wallet} tiers | FBI PSA Bybit 2025, Wilson Center | Trusted Relationship | T1199 | Initial Access | HIGH |
| 12 | Exécution PowerShell pour charges malveillantes | MITRE G0032 | Command and Scripting Interpreter: PowerShell | T1059.001 | Execution | HIGH |
| 13 | User execution — téléchargement repo GitHub piégé durant fake job interview | ESET, Sekoia | User Execution: Malicious File | T1204.002 | Execution | HIGH |
| 14 | **ClickFix** : faux CAPTCHAs demandant copier-coller commandes curl dans le terminal | Sekoia mars 2025, ESET | User Execution: Malicious Copy and Paste | T1204.004 | Execution | HIGH |
| 15 | Scheduled tasks pour persistence malware | MITRE G0032 | Scheduled Task/Job: Scheduled Task | T1053.005 | Persistence | HIGH |
| 16 | Registry Run keys pour persistence Windows | MITRE G0032 | Boot or Logon Autostart: Registry Run Keys | T1547.001 | Persistence | HIGH |
| 17 | LaunchAgents macOS pour persistence sur macOS (campagnes AppleJeus, RustBucket) | MITRE G0032, ESET | Boot or Logon Autostart: Launch Agent | T1547.013 | Persistence | HIGH |
| 18 | DLL Side-Loading (documenté AhnLab 2022 — mi.dll) | MITRE G0032, AhnLab ASEC | Hijack Execution Flow: DLL Side-Loading | T1574.002 | Privilege Escalation | HIGH |
| 19 | Exploitation de vulnérabilités pour élévation de privilèges (ex: Chrome 0-day fév. 2025) | Fortinet, MITRE | Exploitation for Privilege Escalation | T1068 | Privilege Escalation | HIGH |
| 20 | Obfuscation de code (JavaScript, payloads multi-stages) | MITRE G0032, ESET | Obfuscated Files or Information | T1027 | Defense Evasion | HIGH |
| 21 | Signed binary proxy execution — exécution via binaires légitimes signés | MITRE G0032 | Signed Binary Proxy Execution | T1218 | Defense Evasion | HIGH |
| 22 | Masquerading — malware déguisé en logiciel de vidéoconférence légitime (fake Willo website) | Sekoia, ESET | Masquerading | T1036 | Defense Evasion | HIGH |
| 23 | Deobfuscate/decode files — payloads chiffrés déchiffrés à l'exécution | MITRE G0032 | Deobfuscate/Decode Files or Information | T1140 | Defense Evasion | HIGH |
| 24 | Désactivation d'outils de sécurité sur endpoints compromis | MITRE G0032 | Impair Defenses: Disable or Modify Tools | T1562.001 | Defense Evasion | HIGH |
| 25 | Vol de credentials via infostealer BeaverTail (browsers, keychain) | ESET Virus Bulletin 2025 | Credentials from Web Browsers | T1555.003 | Credential Access | HIGH |
| 26 | Vol de session tokens AWS (bypass MFA sur Safe{Wallet} — Bybit heist) | Wilson Center, CSIS | Steal Web Session Cookie | T1539 | Credential Access | HIGH |
| 27 | Keylogging sur endpoints compromis (InvisibleFerret) | ANY.RUN, MITRE | Input Capture: Keylogging | T1056.001 | Credential Access | HIGH |
| 28 | Enumération de fichiers et dossiers locaux (wallets crypto, keychains) | ESET 2025 | File and Directory Discovery | T1083 | Discovery | HIGH |
| 29 | Enumération des processus en cours (détection de sandboxes, AV) | MITRE G0032 | Process Discovery | T1057 | Discovery | HIGH |
| 30 | SMB/Admin Shares pour lateral movement post-intrusion | MITRE G0032 | Remote Services: SMB/Admin Shares | T1021.002 | Lateral Movement | HIGH |
| 31 | RDP pour lateral movement dans réseaux compromis | MITRE G0032 | Remote Services: RDP | T1021.001 | Lateral Movement | HIGH |
| 32 | Vol de wallets crypto (MetaMask, keychain macOS, local files) | ESET, ANY.RUN | Data from Local System | T1005 | Collection | HIGH |
| 33 | Screenshots des écrans victimes (InvisibleFerret) | ANY.RUN | Screen Capture | T1113 | Collection | HIGH |
| 34 | HTTP/HTTPS pour C2 communications | MITRE G0032, Infoblox | Application Layer Protocol: Web Protocols | T1071.001 | Command & Control | HIGH |
| 35 | Chiffrement custom des communications C2 (ex: FALLCHILL, HOPLIGHT) | US-CERT MAR, MITRE | Encrypted Channel: Custom Cryptographic Protocol | T1573.001 | Command & Control | HIGH |
| 36 | Ingress tool transfer — téléchargement de payloads additionnels (InvisibleFerret → Tropidoor/TsunamiKit) | ESET 2025 | Ingress Tool Transfer | T1105 | Command & Control | HIGH |
| 37 | Exfiltration vers services cloud contrôlés (Dropbox, GitHub raw files) | MITRE G0032, ESET | Exfiltration Over Web Service | T1567 | Exfiltration | HIGH |
| 38 | Exfiltration over C2 channel (données volées transmises aux C2 Lazarus) | MITRE G0032 | Exfiltration Over C2 Channel | T1041 | Exfiltration | HIGH |
| 39 | Data destruction / wiper (Sony 2014, DarkSeoul 2013, OlympicDestroyer 2018*) | MITRE G0032 | Data Destruction | T1485 | Impact | HIGH |
| 40 | Data encrypted for impact — WannaCry ransomware (2017) | MITRE G0032 | Data Encrypted for Impact | T1486 | Impact | HIGH |
| 41 | **Manipulation de transactions crypto** — injection JS dans Safe{Wallet} UI pour rediriger fonds vers wallets Lazarus (Bybit heist) | Wilson Center, CSIS, Cyber Florida | Financial Theft | T1657 | Impact | HIGH |

---

## Spécificités Lazarus — Techniques phares

| Technique | Pourquoi c'est emblématique |
|-----------|----------------------------|
| **T1195 (Supply Chain Compromise)** | Signature Lazarus — CyberLink 2023, Safe{Wallet} 2025, 67+ npm packages malveillants 2025 |
| **T1199 (Trusted Relationship)** | Bybit heist — compromission Safe{Wallet} tiers puis injection JS spécifique à Bybit |
| **T1566.003 (Spearphishing via Service)** | Operation Dream Job / Contagious Interview — faux recruteurs LinkedIn |
| **T1204.004 (ClickFix)** | Innovation 2024-2025 — demande à la victime de copier-coller une commande curl |
| **T1539 (Steal Web Session Cookie)** | Bypass MFA via tokens AWS volés (Bybit) — technique centrale post-MFA |
| **T1657 (Financial Theft)** | Unique parmi les APT étatiques — vol direct de $6,75 Mds cumulés |
| **T1486 (Data Encrypted for Impact)** | WannaCry — seul APT étatique avec un ransomworm mondial documenté |

---

## Innovations 2025 à surveiller

1. **AI-enhanced personas** : profils LinkedIn avec images générées par IA, voix AI (Vapi, Bland) pour vishing
2. **ClickFix sur Linux** : extension du vecteur au-delà de Windows/macOS (GitLab, sept. 2025)
3. **Wagemole** : faux IT workers infiltrés dans entreprises occidentales — hybride APT + fraude employment
4. **AI voice vishing** : évolution directe du vishing Lazarus avec AI pour imiter humains
5. **Monitoring CTI platforms** : Lazarus surveille Validin, VirusTotal pour traquer leur propre détection (SentinelOne sept. 2025) — méta-intelligence

