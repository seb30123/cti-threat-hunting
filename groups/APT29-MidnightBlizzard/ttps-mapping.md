# TTPs Mapping — APT29 / Midnight Blizzard (activité 2025-2026)

**Dernière mise à jour :** 2026-12-10
**Base ATT&CK :** Enterprise **v20.1** (5 nov. 2026)
**Périmètre :** opération GTG-20006 (Anthropic, déc. 2025-août 2026) et campagne CaptiveCrunch (Microsoft, mai-juil. 2026)
**Techniques identifiées :** 30, dont **16 documentées comme assistées par IA** et **21 absentes de G0016**

> Les techniques historiques d'APT29 (SolarWinds, Duke family…) se trouvent dans la layer officielle `G0016-enterprise-layer.json` (66 techniques). Ce fichier ne mappe que **ce qui a été observé en 2025-2026**. La colonne IA est cochée uniquement quand la source dit explicitement que l'étape a été réalisée ou automatisée avec un LLM.

---

## Légende

| Niveau | Signification |
|--------|---------------|
| **HIGH** | Décrit explicitement par une source primaire (Anthropic, Microsoft) |
| **MEDIUM** | Déduit d'une description moins précise, ou d'une source secondaire |
| **IA ✅** | Étape réalisée ou automatisée par un LLM selon la source |

---

## Table de mapping 2026

| # | Technique | ID | Tactique | Comportement observé (2025-2026) | Source | Confiance | IA | Dans MITRE ? |
|---|-----------|----|----------|----------------------------------|--------|-----------|----|--------------|
| 1 | Email Addresses | [T1589.002](https://attack.mitre.org/techniques/T1589/002/) | Reconnaissance | Constitution automatisée des listes de cibles de phishing | Anthropic (R1) | HIGH | ✅ | **Non** |
| 2 | Search Open Websites/Domains | [T1593](https://attack.mitre.org/techniques/T1593/) | Reconnaissance | Collecte d'informations publiques sur les cibles | Anthropic (R1) | HIGH | ✅ | **Non** |
| 3 | Active Scanning | [T1595](https://attack.mitre.org/techniques/T1595/) | Reconnaissance | Fingerprinting messagerie / accès distant de >24 organisations gouvernementales ukrainiennes | Anthropic (R1) | HIGH | ✅ | **Non** |
| 4 | Domains | [T1583.001](https://attack.mitre.org/techniques/T1583/001/) | Resource Development | Recherche et enregistrement de domaines par workflows IA (ms365-live[.]com, chathamhouse[.]eu…) | Anthropic (R1) | HIGH | ✅ | **Non** |
| 5 | Virtual Private Server | [T1583.003](https://attack.mitre.org/techniques/T1583/003/) | Resource Development | Configuration d'hébergement automatisée | Anthropic (R1) | MEDIUM | ✅ | **Non** |
| 6 | DNS Server | [T1584.002](https://attack.mitre.org/techniques/T1584/002/) | Resource Development | Identifiants admin de 3 prestataires hôteliers compromis puis enregistrements DNS modifiés (portails captifs) | Anthropic + Microsoft | HIGH |  | **Non** |
| 7 | Malware | [T1587.001](https://attack.mitre.org/techniques/T1587/001/) | Resource Development | Implants Windows (PowerChrome, WUEngine, Shadow C2, MiniPlasma, CloudSyncSvc), Android GiftDrop, chaîne iOS DarkSword | Anthropic (R1) | HIGH | ✅ | Oui |
| 8 | Artificial Intelligence | [T1588.007](https://attack.mitre.org/techniques/T1588/007/) | Resource Development | Claude / Claude Code (skills) utilisé comme couche d'orchestration de l'opération | Anthropic (R1) | HIGH | ✅ | **Non** |
| 9 | Upload Malware | [T1608.001](https://attack.mitre.org/techniques/T1608/001/) | Resource Development | Staging des implants reconstruits sur hébergement jetable | Anthropic (R1) | HIGH | ✅ | **Non** |
| 10 | Drive-by Compromise | [T1189](https://attack.mitre.org/techniques/T1189/) | Initial Access | Fausses pages de mise à jour navigateur/OS servies via portails captifs d'hôtels | Microsoft CaptiveCrunch (R2-R5) | HIGH |  | **Non** |
| 11 | Spearphishing Link | [T1566.002](https://attack.mitre.org/techniques/T1566/002/) | Initial Access | Phishing par lien ; envoi automatisé des campagnes | Anthropic + Microsoft | HIGH | ✅ | Oui |
| 12 | Spearphishing via Service | [T1566.003](https://attack.mitre.org/techniques/T1566/003/) | Initial Access | WhatsApp contre au moins deux ex-hauts responsables ukrainiens | Anthropic (R1) | MEDIUM |  | Oui |
| 13 | PowerShell | [T1059.001](https://attack.mitre.org/techniques/T1059/001/) | Execution | ChocoShell : infostealer PowerShell exécuté entièrement en mémoire | Microsoft CaptiveCrunch (R2-R5) | HIGH |  | Oui |
| 14 | Malicious File | [T1204.002](https://attack.mitre.org/techniques/T1204/002/) | Execution | Fausses mises à jour : msedgeupdate_v3.exe, fix_network.apk | Anthropic + Microsoft | HIGH |  | Oui |
| 15 | Malicious Copy and Paste | [T1204.004](https://attack.mitre.org/techniques/T1204/004/) | Execution | Leurres ClickFix (faux « réparation réseau », vérification web) | Anthropic + Microsoft | HIGH |  | **Non** |
| 16 | Device Registration | [T1098.005](https://attack.mitre.org/techniques/T1098/005/) | Persistence | Enregistrement automatisé d'appareils contrôlés par l'acteur dans les tenants victimes | Anthropic (R1) | HIGH | ✅ | Oui |
| 17 | Disable or Modify Tools | [T1685](https://attack.mitre.org/techniques/T1685/) | Defense Impairment | Désactivation d'AMSI (ChocoShell) ; charges conçues pour geler les mises à jour de sécurité | Anthropic + Microsoft | HIGH |  | **Non** |
| 18 | Obfuscated Files or Information | [T1027](https://attack.mitre.org/techniques/T1027/) | Stealth | Boucle agentique détection → modification → reconstruction des implants jusqu'à non-détection | Anthropic (R1) | HIGH | ✅ | **Non** |
| 19 | Match Legitimate Resource Name or Location | [T1036.005](https://attack.mitre.org/techniques/T1036/005/) | Stealth | Noms imitant des binaires légitimes (msedgeupdate_v3.exe, WUEngine.exe) | Anthropic (R1) | HIGH |  | Oui |
| 20 | Steal Application Access Token | [T1528](https://attack.mitre.org/techniques/T1528/) | Credential Access | Phishing « device code » Entra ID (framework « Embassy Kit »), vol de jetons M365 | Anthropic + Microsoft | HIGH | ✅ | Oui |
| 21 | Steal Web Session Cookie | [T1539](https://attack.mitre.org/techniques/T1539/) | Credential Access | Vol de cookies de session (ChocoShell) | Microsoft CaptiveCrunch (R2-R5) | HIGH |  | **Non** |
| 22 | Credentials from Web Browsers | [T1555.003](https://attack.mitre.org/techniques/T1555/003/) | Credential Access | Stealer de mots de passe navigateur | Anthropic + Microsoft | HIGH |  | **Non** |
| 23 | Adversary-in-the-Middle | [T1557](https://attack.mitre.org/techniques/T1557/) | Credential Access | Manipulation DNS/HTTP des réseaux Wi-Fi invités (portails captifs) — AitM | Microsoft CaptiveCrunch (R2-R5) | HIGH |  | **Non** |
| 24 | Application Access Token | [T1550.001](https://attack.mitre.org/techniques/T1550/001/) | Lateral Movement | Réutilisation des jetons M365 volés | Anthropic (R1) | MEDIUM | ✅ | **Non** |
| 25 | Keylogging | [T1056.001](https://attack.mitre.org/techniques/T1056/001/) | Collection | Keyloggers déployés via CaptiveCrunch | The Register (R5) | MEDIUM |  | **Non** |
| 26 | Remote Email Collection | [T1114.002](https://attack.mitre.org/techniques/T1114/002/) | Collection | Exports massifs de boîtes aux lettres (≥ 8 organisations, dont un parquet national) | Anthropic (R1) | HIGH | ✅ | Oui |
| 27 | Video Capture | [T1125](https://attack.mitre.org/techniques/T1125/) | Collection | Jetons de flux caméras récupérés via des failles d'autorisation de services de streaming | Anthropic (R1) | MEDIUM |  | **Non** |
| 28 | Data from Information Repositories | [T1213](https://attack.mitre.org/techniques/T1213/) | Collection | Vol des registres d'identité et du commerce d'une autorité gouvernementale nord-africaine | Anthropic (R1) | MEDIUM |  | **Non** |
| 29 | Web Protocols | [T1071.001](https://attack.mitre.org/techniques/T1071/001/) | Command & Control | Shadow C2 ; agents de surveillance du C2 signalant les compromissions | Anthropic (R1) | MEDIUM | ✅ | **Non** |
| 30 | Exfiltration Over Web Service | [T1567](https://attack.mitre.org/techniques/T1567/) | Exfiltration | Centaines de Go extraits et organisés avec l'aide de Claude | Anthropic (R1) | MEDIUM | ✅ | **Non** |
### Hors matrice Enterprise (mobile et messageries)

| Comportement | Matrice concernée | Source |
|---|---|---|
| RAT Android **GiftDrop** (rebrand de GiftsExpress), `fix_network.apk` | ATT&CK Mobile | Anthropic |
| Chaîne d'exploitation iOS **DarkSword** | ATT&CK Mobile | Anthropic |
| Prise de contrôle WhatsApp en « companion device » (WPPConnect, navigateur headless, accusés de lecture masqués) | Mobile / service tiers | Anthropic |

---

## Détection & Hunting (défensif)

L'IA rend les implants jetables. On détecte donc **ce que l'acteur ne peut pas régénérer** : l'abus d'identité, l'infrastructure et le volume de collecte.

1. **Device code phishing (T1528)** — Bloquer le flux *device code* via Conditional Access quand il n'est pas requis. Alerter sur `AuthenticationProtocol = deviceCode` pour des comptes qui ne l'utilisent jamais, surtout depuis des IP d'hébergeurs ou des Wi-Fi d'hôtels.
2. **Enregistrement d'appareils (T1098.005)** — Alerter sur l'ajout ou l'enregistrement d'appareils Entra hors processus MDM, et sur les rafales d'enregistrements après une connexion à risque.
3. **Exports de boîtes mail (T1114.002)** — Surveiller les opérations `MailItemsAccessed` en volume, les exports eDiscovery ou les accès Graph massifs, ainsi que l'attribution inhabituelle de permissions.
4. **Infrastructure imitant M365 (T1583.001)** — Surveiller DNS et proxy pour les domaines « look-alike » M365/OWA et think tanks (`ms365-live`, `m365-owa`, `chathamhouse[.]eu`…) ; recherche de domaines frais par similarité.
5. **Voyageurs et Wi-Fi invités (T1557/T1189)** — Alerter sur un résolveur DNS inhabituel côté poste nomade et sur des pages de « mise à jour » ou de « réparation réseau » servies hors domaines éditeurs. Imposer le VPN d'entreprise *avant* toute authentification.
6. **ClickFix (T1204.004)** — Alerter sur `powershell`/`mshta` lancés depuis `explorer.exe` juste après un collage dans la boîte Exécuter (RunMRU), et sur les longues commandes PowerShell encodées.
7. **Évasion générée par IA (T1027)** — Ne pas compter sur les hashes. Privilégier l'EDR comportemental : PowerShell en mémoire, désactivation d'AMSI, injection, binaires nommés comme des mises à jour Microsoft hors de leur chemin légitime (`msedgeupdate_v3.exe`, `WUEngine.exe`).
8. **Gel des mises à jour (T1685)** — Alerter sur la modification ou la désactivation de Windows Update/WSUS et des services de sécurité hors fenêtre de changement.
