# Gap Analysis — APT29 / Midnight Blizzard vs MITRE Officiel

**Date :** 2026-12-10
**Référence MITRE :** [G0016](https://attack.mitre.org/groups/G0016/) (dernière modification : 31 juil. 2026)
**Base ATT&CK :** Enterprise v20.1

---

## Résultats globaux

| Catégorie | Nombre |
|-----------|--------|
| Techniques officielles G0016 (historique complet depuis 2008) | 66 |
| Techniques observées en 2025-2026 (ma layer) | 30 |
| Dont déjà présentes dans G0016 | 9 |
| **Dont absentes de G0016** | **21** |
| Dont documentées comme **assistées par IA** | 16 |

> **Lecture :** la page MITRE d'APT29 décrit surtout l'APT29 d'avant 2025 (SolarWinds, famille Duke, abus du cloud). Elle a été figée le 31 juillet 2026, juste avant la publication de CaptiveCrunch par Microsoft (31 juillet) et le rapport Anthropic (septembre). **Plus des deux tiers de l'activité 2026 n'y figurent pas encore.** C'est attendu, puisque MITRE suit la publication avec un décalage, mais cela crée un angle mort pour quiconque construit sa couverture de détection à partir de la seule page officielle.

---

## Techniques 2026 confirmées dans G0016 (9)

| ID | Technique | Remarque 2026 |
|----|-----------|---------------|
| T1587.001 | Malware | Nouveaux implants Windows, Android et iOS |
| T1566.002 | Spearphishing Link | Campagnes envoyées par agents IA |
| T1566.003 | Spearphishing via Service | WhatsApp |
| T1204.002 | Malicious File | Fausses mises à jour |
| T1059.001 | PowerShell | ChocoShell en mémoire |
| T1098.005 | Device Registration | Désormais automatisé par IA |
| T1036.005 | Match Legitimate Name | Noms de mises à jour Microsoft |
| T1528 | Steal Application Access Token | *Device code phishing* (« Embassy Kit ») |
| T1114.002 | Remote Email Collection | Exports massifs |

---

## Techniques 2026 NON couvertes par G0016 (21)

| ID | Technique | Pourquoi c'est important | Source |
|----|-----------|--------------------------|--------|
| **T1588.007** | Artificial Intelligence | IA utilisée comme **orchestrateur** de l'opération, pas seulement comme assistant | Anthropic |
| **T1027** | Obfuscated Files or Information | Boucle de reconstruction automatique jusqu'à non-détection | Anthropic |
| T1595 / T1593 / T1589.002 | Reconnaissance | Reconnaissance parallélisée sur plus de 24 organisations | Anthropic |
| T1583.001 / T1583.003 / T1608.001 | Infrastructure | Domaines et hébergement acquis et configurés par workflows IA, staging jetable | Anthropic |
| **T1584.002** | DNS Server (compromission) | Détournement DNS des portails captifs via 3 prestataires hôteliers | Anthropic, Microsoft |
| **T1557** | Adversary-in-the-Middle | Wi-Fi invités transformés en point d'interception | Microsoft |
| T1189 | Drive-by Compromise | Fausses mises à jour servies par le portail | Microsoft |
| **T1204.004** | Malicious Copy and Paste (ClickFix) | Leurres ClickFix multi-plateformes | Anthropic, Microsoft |
| T1685 | Disable or Modify Tools | Désactivation d'AMSI ; gel des mises à jour de sécurité | Microsoft, Anthropic |
| T1539 / T1555.003 | Cookies et identifiants navigateur | ChocoShell, stealer navigateur | Microsoft |
| T1056.001 | Keylogging | CaptiveCrunch | The Register |
| T1550.001 | Application Access Token | Réutilisation des jetons M365 | Anthropic |
| T1125 | Video Capture | Flux de caméras via failles d'autorisation | Anthropic |
| T1213 | Data from Information Repositories | Registres d'identité et du commerce volés | Anthropic |
| T1567 | Exfiltration Over Web Service | Centaines de Go | Anthropic |
| T1071.001 | Web Protocols | Shadow C2 | Anthropic |

---

## Points de vigilance (confidence modeling)

1. **Attribution fournisseur d'IA.** GTG-20006 → Midnight Blizzard est une attribution « cohérente » sans niveau de confiance formel. À traiter en **MEDIUM-HIGH** et à recouper avec la télémétrie Microsoft/Mandiant.
2. **Storm-2945 ≠ tout APT29.** C'est un sous-cluster. Ne pas généraliser CaptiveCrunch à toute l'activité SVR.
3. **IOCs à durée de vie courte.** La boucle de reconstruction rend les hashes quasi inutiles. Les domaines restent exploitables quelques semaines, mais **l'abus d'identité est le meilleur invariant**.
4. **Mobile hors matrice.** GiftDrop, DarkSword et l'abus de WhatsApp relèvent d'ATT&CK Mobile : ajouter une couverture MDM et MTD pour les personnels exposés (diplomates, défense).
5. **Mise à jour du repo.** Le dossier APT28 existant devrait intégrer LAMEHUG/PROMPTSTEAL ([S9035](https://attack.mitre.org/software/S9035/)) et la migration v18 → v20 (T1562.001 → T1685, etc.).
