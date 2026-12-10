# IA offensive et conflits géopolitiques — Synthèse CTI (décembre 2026)

**Date :** 10 décembre 2026 · **Base ATT&CK :** v20.1 (Enterprise + ICS) · **Périmètre :** Russie–Ukraine, Moyen-Orient (Iran), Chine
**Dossiers associés :** [`APT29-MidnightBlizzard`](../groups/APT29-MidnightBlizzard/) · [`CyberAv3ngers`](../groups/CyberAv3ngers/) · [`SaltTyphoon`](../groups/SaltTyphoon/) · existants : [`APT28-FancyBear`](../groups/APT28-FancyBear/), [`APT44-SandSworm`](../groups/APT44-SandSworm/), [`NoName057`](../groups/NoName057/)

---

## 1. Jugements clés

1. **L'IA est passée d'assistant à orchestrateur.** En 2026, au moins un service étatique, APT29 / Midnight Blizzard (GTG-20006), a piloté par IA la quasi-totalité d'une opération d'espionnage, avec une **boucle automatique de reconstruction du malware dès sa détection** (Anthropic, sept. 2026). *Confiance : élevée sur le fait, moyenne-haute sur l'attribution.*
2. **Le seuil agentique est franchi à grande échelle.** Des frameworks offensifs autonomes (ARTEX, CAIRN, PentAGI, HexStrike…) sont observés dans de vraies intrusions depuis fin août 2026. Microsoft nomme des utilisateurs étatiques chinois et nord-coréens d'ARTEX. Recorded Future dénombre près de 3 000 serveurs ARTEX dans 58 pays (19 nov.). *Confiance : élevée.*
3. **L'IA compresse le temps plus qu'elle n'invente de nouvelles techniques.** Le vrai changement porte sur le tempo, le volume et l'abaissement du savoir-faire nécessaire, notamment en OT. Les invariants restent humains et structurels : identité, infrastructure, objectifs. *Confiance : élevée.*
4. **La France est désormais une cible d'effets cyber-physiques étatiques.** L'attaque de près de 700 sites de froid alimentaire (11-12 oct. 2026) a été attribuée officiellement à l'unité **Shahid Kaveh** (IRGC-CEC) le 9 novembre ; l'Iran dément. *Confiance : élevée (attribution souveraine).*
5. **La détection par signature perd sa valeur.** Quand un implant peut être régénéré en minutes, la défense doit s'appuyer sur la vitesse, la séquence, l'identité et l'exposition, et réduire ses délais de correctif à quelques heures sur la bordure. *Confiance : élevée.*

---

## 2. État de la menace IA (décembre 2026)

| Date | Fait | Source |
|------|------|--------|
| Juil. 2025 | **LAMEHUG / PROMPTSTEAL** (APT28) : premier malware appelant un LLM à l'exécution (Qwen via Hugging Face) contre la défense ukrainienne | CERT-UA, GTIG, MITRE S9035 |
| Nov. 2025 | **GTG-1002** : première campagne d'espionnage orchestrée par IA (RPC) | Anthropic |
| Févr. 2026 | Distillation : 3 laboratoires chinois, environ 24 000 comptes frauduleux | Anthropic |
| Févr. 2026 | APT42 (Iran) utilise Gemini pour la reconnaissance et des personas de phishing | GTIG |
| Juil. 2026 | Publication d'**ARTEX** sur GitHub (Autumn-27) | GTIG, Microsoft |
| Sept. 2026 | Rapport Anthropic : **GTG-20006 (Midnight Blizzard)**, **GTG-10007** (Chine, essaims d'agents), opérations d'influence russes et iraniennes | Anthropic |
| Sept.-oct. 2026 | ATT&CK v20 / v20.1 : nouvelles techniques IA (T1698, T1699, T1700, T1608.007, T1685.007) | MITRE |
| 30 oct. 2026 | « ARTEX and Friends » : frameworks agentiques en intrusion réelle depuis fin août | GTIG/Mandiant |
| 13 nov. 2026 | Alerte FBI sur ARTEX ; plus de 1 600 consoles exposées | FBI (via presse) |
| 16 nov. 2026 | GTIG : « l'activité agentique franchit un seuil » ; première exploitation entièrement automatisée (`exploit_agent`), dont des cibles médias et éducation **françaises** | GTIG |
| 20 nov. 2026 | Recorded Future : GreenJuliett (IRGC) intègre l'IA à sa chaîne OT | Recorded Future |
| 25 nov. 2026 | Microsoft : Salt Typhoon, Crystal Typhoon, Storm-0940, Onyx/Pearl Sleet, Storm-3358 utilisent ARTEX | Microsoft |
| 4 déc. 2026 | *NYT* : ARTEX soupçonné dans des brèches CIA, FBI et USDA (acteurs liés à la Chine ; Pékin dément) | NYT via Reuters |
| Déc. 2026 | FBI : initiative **Countershift** (90 jours) contre les cyberattaques pilotées par IA | FBI (via presse) |

### Techniques IA dans ATT&CK v20.1

| ID | Technique | Tactique | Exemple 2026 |
|----|-----------|----------|--------------|
| T1588.007 | Artificial Intelligence | Resource Development | APT29 (Claude orchestrateur), CyberAv3ngers (LiteLLM), Salt Typhoon (ARTEX) |
| T1682 | Query Public AI Services | Reconnaissance | CyberAv3ngers (ChatGPT, identifiants PLC) ; APT42 (Gemini) |
| T1683 | Generate Content | Resource Development | Opérations d'influence russes et iraniennes |
| T1698 / T1699 | Indirect / Direct Prompt Injection | Execution | Contournement de garde-fous, attaques contre les agents d'entreprise |
| T1608.007 | AI Result Poisoning | Resource Development | Manipulation des moteurs de recherche IA |
| **T1685.007** | **Impair Autonomous Defenses** | Defense Impairment | **UAC-0099 « GuardBreaker »** : texte sur les armes nucléaires inséré dans un script pour faire refuser l'analyse par un outil de sécurité à base de LLM (ESET, via presse). *Mapping de l'auteur.* |
| T1700 | AI-Enabled Exfiltration | Exfiltration | Agents d'entreprise détournés pour exfiltrer |

---

## 3. Théâtre Russie–Ukraine

**Situation (début décembre 2026).** La guerre se poursuit.
- La trêve limitée à Kherson (27 oct.–1er nov.) a pris fin.
- Des pourparlers trilatéraux se sont tenus à Abu Dhabi (10-11 nov.). Début décembre, aucune date n'est fixée pour le round suivant : Moscou parle d'enlisement, Kyiv et ses partenaires appellent la Russie à s'engager.
- Le 16 novembre, l'UE a sanctionné 30 personnes et 2 entités pour activités hybrides, dont **NoName057(16)**.

**Dimension cyber.**
- **APT29 / Midnight Blizzard (SVR)** : opération GTG-20006, orchestrée par IA, contre plus de 20 organisations (gouvernement et renseignement ukrainiens, diplomatie européenne, filière drones) ; campagne CaptiveCrunch sur les Wi-Fi d'hôtels. → [dossier](../groups/APT29-MidnightBlizzard/)
- **APT28 (GRU)** : LAMEHUG / PROMPTSTEAL, le LLM *dans* le malware. → mise à jour à faire du dossier existant.
- **UAC-0099** : contre-mesure anti-IA (« GuardBreaker ») contre les outils d'analyse à base de LLM.
- **1er-2 novembre** : piratage des applications d'alerte des deux pays.
  - Kyiv impute le piratage d'*Air Alert* à la Russie, sans élément technique publié.
  - Un groupe se présentant comme basé à Kyiv (DC8044) revendique celui de l'application russe.
  - Aucune attribution indépendante.
- **Influence** : un ancien responsable régional de Sputnik utilisait Claude pour produire des contenus sur la Moldavie (Anthropic).

**Lecture :** la Russie couvre l'ensemble du spectre (LLM embarqué, orchestration, influence, anti-IA). Les cibles suivent les enjeux de la négociation et du front : diplomatie européenne, drones, sécurité.

---

## 4. Théâtre Moyen-Orient (Iran)

**Situation (début décembre 2026).**
- Guerre déclenchée le 28 février 2026 par des frappes américano-israéliennes coordonnées ; riposte iranienne par missiles et drones.
- Cessez-le-feu de deux semaines le 8 avril, puis mémorandum d'entente le 17 juin, qui s'est ensuite effondré.
- En novembre, les analystes décrivent un **conflit « gelé »** : blocus naval américain, perturbations dans le détroit d'Ormuz, frappe américaine reconnue à Qeshm le 17 novembre.

**Dimension cyber.**
- **CyberAv3ngers / Shahid Kaveh (IRGC-CEC)** : attaque des contrôleurs de froid en France (~700 sites), attribuée par la France le 9 novembre et démentie par l'Iran ; intégration de l'IA à la chaîne OT (GreenJuliett) ; ciblage des FortiGate dans le Golfe et en Israël. → [dossier](../groups/CyberAv3ngers/)
- **APT42 / CALANQUE ION** : Gemini pour la reconnaissance et des personas de phishing de type « rapport-building » (GTIG).
- **MuddyWater** : opération Olalampo (janvier 2026), quatre nouvelles familles de malware présentant des indices de code généré par IA (Recorded Future).
- **RedKitten, Nimbus Manticore, Dust Specter (APT34)** : développement assisté par LLM observé par plusieurs éditeurs.
- **Influence** : GTG-34001 (comptes iraniens alignés sur l'État utilisant Claude pour l'opinion publique, Anthropic) ; Storm-2035.

**Lecture :** l'IA comble le déficit de savoir-faire industriel et accélère des effets peu coûteux mais très visibles contre des pays perçus comme alignés. L'Europe, et la France en premier lieu, est devenue un terrain de démonstration.

---

## 5. Théâtre Chine

**Situation (début décembre 2026).**
- Rivalité technologique et de renseignement avec les États-Unis : accusations du département de la Justice en août, brèches CIA/FBI/USDA rendues publiques fin novembre ; Pékin dément et dénonce une « désinformation ».
- Taïwan : 2,63 millions de tentatives d'intrusion par jour en 2025 selon son Bureau de la sécurité nationale ; la Chine accuse en retour Taïwan d'opérations psychologiques.
- Le *FT* rapporte que les laboratoires d'IA américains seraient vulnérables aux acteurs étatiques chinois.

**Dimension cyber.**
- **Salt Typhoon** : espionnage télécom mondial, Europe incluse (Norvège, Royaume-Uni ; Italie non confirmée) ; cité par Microsoft parmi les utilisateurs d'ARTEX, **sans intrusion rattachée**. → [dossier](../groups/SaltTyphoon/)
- **Storm-0940 / UNC7228** : cas ARTEX le plus documenté (password spraying à machine speed, accès privilégié en moins de 3 h, compromission de la chaîne d'approvisionnement ConnectWise).
- **GTG-1002, GTG-10007** : orchestration par Claude, essaims d'agents, recherche autonome de vulnérabilités dans un EDR.
- **DeepSeek** : volume d'attaques doublé selon TeamT5 ; **LEAKY CASTLE** : exploitation des données volées par LLM (GTIG) ; distillation à grande échelle.

**Lecture :** la Chine dispose de l'écosystème IA offensif le plus large : outils open source domestiques (ARTEX), modèles nationaux peu bridés, sous-traitants. L'IA sert d'abord le **volume** (reconnaissance, identifiants, n-day) ; la persistance dans les réseaux reste un travail humain et furtif.

---

## 6. Comparatif des trois acteurs

| Dimension | APT29 / Midnight Blizzard | CyberAv3ngers / Shahid Kaveh | Salt Typhoon |
|-----------|---------------------------|------------------------------|--------------|
| État / service | Russie / SVR | Iran / IRGC-CEC | Chine / MSS-APL + sous-traitants |
| Objectif | Espionnage diplomatique et défense | Sabotage cyber-physique, intimidation | Espionnage d'interception télécom |
| Vecteur dominant | Identité cloud (*device code*), phishing, Wi-Fi d'hôtels | Équipements OT exposés, identifiants faibles | CVE de bordure, identifiants volés |
| Maturité IA | **Orchestration de bout en bout + évasion auto** (confirmé) | Infrastructure LLM (indicateurs) ; ChatGPT 2024 (confirmé) | ARTEX (cité, non rattaché à un incident) |
| Matrice ATT&CK | Enterprise (+ Mobile) | **ICS** + Enterprise | Enterprise (réseau, conteneurs) |
| Couverture MITRE | **21/30** techniques 2026 absentes de G0016 | G1027 sans l'attaque française ; ICS seulement | G1045 riche ; IA et outillage absents |
| Exposition France | Diplomatie, défense, voyageurs | **Victime directe** (~700 sites) | Opérateurs télécom européens |
| Priorité de détection | Device code, enregistrement d'appareils, exports de boîtes | Exposition OT, dérive de consignes, Modbus | Diff de config réseau, SPAN, Guest Shell, patch |

---

## 7. Recommandations transverses (par priorité)

1. **Réduire l'exposition** : aucune interface de supervision OT ni de gestion réseau joignable depuis Internet ; recherche continue de ses propres actifs sur Shodan, Censys et FOFA.
2. **Patcher la bordure en heures** : avec l'automatisation des n-day, les équipements de bordure (Cisco, Ivanti, Fortinet, PAN-OS, Citrix) passent avant tout le reste.
3. **Durcir l'identité** : MFA résistante au phishing ou passkeys, blocage du flux *device code*, contrôle de l'enregistrement d'appareils, surveillance des exports de boîtes.
4. **Détecter le tempo machine** : règles de vitesse et de séquence, identités privilégiées connectées depuis des ASN d'hébergeurs, sortie vers webhook/OAST/tunnels depuis les serveurs.
5. **Abandonner la dépendance aux hashes** : privilégier l'EDR comportemental et une détection orientée infrastructure ; considérer les IOCs de fichiers comme jetables.
6. **Protéger ses propres agents IA** : contrôler les hooks et fichiers de configuration des agents (ex. `.claude/settings.json`, détourné par un acteur nord-coréen selon GTIG), défendre contre l'injection de prompt (T1698/T1699) et l'*Impair Autonomous Defenses* (T1685.007), protéger les clés LLM contre le LLMJacking.
7. **Automatiser la défense avec prudence** : appliquer l'« earned autonomy » (Recorded Future) : n'automatiser que les actions à haute confiance, faible conséquence et réversibles.
8. **Préparer la continuité OT** : modes dégradés manuels pour les procédés critiques (froid, eau, énergie).

---

## 8. Impact sur ce dépôt

| Action | Détail |
|--------|--------|
| ✅ Ajout | APT29-MidnightBlizzard, CyberAv3ngers, SaltTyphoon (ATT&CK v20.1) |
| 🔄 À mettre à jour | **APT28** : LAMEHUG / PROMPTSTEAL (S9035) et migration v18 → v20 (T1562.001 → T1685, T1070.001 → T1685.005, T1574.002 → T1574.001) |
| 🔄 À mettre à jour | **NoName057** : sanctions UE du 16 nov. 2026 |
| 🔄 À mettre à jour | **APT44 / LockBit / Lapsus$** : remapping v20 (Stealth TA0005 / Defense Impairment TA0112) |
| ➕ Candidats | **Volt Typhoon** (déjà « À faire »), **APT42 / CALANQUE ION** (IA + Iran), **Storm-0940** (cas ARTEX de référence) |

---

## Sources principales

| Source | URL |
|--------|-----|
| Anthropic — Threat Intelligence Report, Sept. 2026 | https://anthropic.com/threat-intelligence-report-september-2026 |
| Google GTIG — AI Threat Tracker (16 nov. 2026) | https://cloud.google.com/blog/topics/threat-intelligence/agentic-threat-activity-crosses-a-significant-threshold |
| Google GTIG — ARTEX and Friends (30 oct. 2026) | https://cloud.google.com/blog/topics/threat-intelligence/artex-and-friends-enter-agentic-offensive-frameworks |
| Microsoft (via Help Net Security) — ARTEX (25 nov. 2026) | https://www.helpnetsecurity.com/2026/11/27/artex-ai-pentest-framework-china-north-korea-state-hackers/ |
| Recorded Future — AI Joins the Industrial Attack Workflow (20 nov. 2026) | https://www.recordedfuture.com/blog/ai-industrial-attack-workflow |
| Recorded Future — Iran's AI asymmetric playbook (16 juil. 2026) | https://www.recordedfuture.com/research/iran-ai-asymmetric-playbook |
| IT-Connect — rapport C4 / Shahid Kaveh (10 nov. 2026) | https://www.it-connect.fr/frigos-supermarches-france-impute-iran-cgri-shahid-kaveh/ |
| Brussels Times — position iranienne | https://www.brusselstimes.com/2401787/iran-deems-french-cyberattack-accusations-baseless |
| The Record — applications d'alerte Ukraine/Russie | https://therecord.media/ukraine-hackers-russia-alert-system |
| Kyiv Independent — pourparlers (déc. 2026) | https://kyivindependent.com/officials-from-europe-ukraine-us-meet-to-align-positions-ahead-of-peace-talks-with-russia/ |
| Global Sanctions — sanctions UE du 16 nov. 2026 | https://globalsanctions.com/2026/11/eu-adds-30-people-and-2-entities-to-its-russia-hybrid-activities-cyber-sanctions-lists/ |
| Al Jazeera — conflit « gelé » avec l'Iran (17 nov. 2026) | https://www.aljazeera.com/news/2026/11/17/is-the-us-israel-war-on-iran-turning-into-a-frozen-conflict |
| USIP — Mémorandum États-Unis–Iran (17 juin 2026) | https://www.usip.org/iran |
| Khaleej Times / Reuters — NYT, ARTEX et agences américaines | https://www.khaleejtimes.com/world/americas/china-linked-hackers-used-ai-breach-us-agencies |
| CyberScoop — Taïwan NSB | https://cyberscoop.com/taiwan-china-cyberattacks-2025-energy-hospitals-nsb-report/ |
| TechTimes — TeamT5 / DeepSeek | https://www.techtimes.com/articles/325650/20260826/chinese-state-hackers-doubled-attack-volume-outsourcing-deepseek.htm |
| Hacks.gr — UAC-0099 « GuardBreaker » (ESET) | https://en.hacks.gr/rosofili-omada-evale-odigies-gia-pyrinika-se-malware-gia-na-mperdepsei-ai-scanners/ |
| Industrial Cyber — CERT-UA / LAMEHUG | https://industrialcyber.co/ransomware/ukraine-pins-ai-powered-lamehug-malware-attacks-on-defense-sector-to-russian-backed-apt28-group/ |

*Analyse fondée exclusivement sur des sources publiques. Les positions des États mis en cause (démentis russes, iraniens et chinois) sont signalées quand elles existent.*
