# The Gentlemen — Profil Complet

## 1. Identité et attribution

| Champ | Détail |
|-------|--------|
| Type | RaaS (Ransomware-as-a-Service), cybercriminel pur, double extorsion |
| Origine | Russophone — chat interne en russe, patterns d'activité MSK ; certains membres possiblement en Asie centrale/SE |
| Opérateur/leader | **« hastalamuerte »** (RAMP), alias **« zeta88 »** (admin du chat, ~1 900 messages) |
| Historique opérateur | Ancien affilié **Qilin** sous l'alias **ArmCorp** ; départ formalisé par un litige de commission (~48 000 $) — RAMP, 22 juil. 2025 |
| Effectif | ~20 membres ; membres identifiés dans la fuite : Protagor, Wick, qbit, mAst3r, quant, Kunder |
| Filiation | Successeur présumé de **Black Basta** (confiance moyenne-haute, Ransom-ISAC) |
| ID MITRE | [G1058](https://attack.mitre.org/groups/G1058/) / ransomware [S9051](https://attack.mitre.org/software/S9051/) |
| Tracking éditeurs | Storm-2697 (Microsoft), GOLD SHERWOOD (Sophos CTU), Spikey Scorpius (Unit 42) |

### Note sur l'attribution

L'attribution MITRE (G1058) est solide et récente (créée sept. 2026, modifiée 30 sept. 2026). En revanche, plusieurs rapports documentent un **écosystème partagé** avec d'autres opérations (INC Ransom, affiliés dissidents type « Azazel »/LEAKNED), ce qui brouille la frontière entre TTPs du cœur Gentlemen et TTPs d'affiliés mutualisant l'infrastructure. Maintenir la divergence d'attribution explicite dans le confidence modeling : les TTPs restent prioritaires indépendamment du label final.

---

## 2. Modèle opérationnel du RaaS

1. **Le cœur** (hastalamuerte/zeta88) développe l'encrypteur Go, le panel C2 (« G-BOT »), le framework EDR-killer **GentleKiller**, et fournit aux affiliés des accès FortiGate, scripts et outils.
2. **Les affiliés** (pentesters, courtiers d'accès) sont recrutés via **BreachForums** (partenariat mai 2026) et **RAMP** ; dépôt d'entrée, ciblage centralisé.
3. **Split** : **90 % affilié / 10 % opérateur** (argument de recrutement agressif vs 70-80 % du marché).
4. **Ciblage** : centralisé, principalement selon la **(mis)configuration FortiGate** de la cible (pas selon la géographie) ; critères = revenu élevé, probabilité de paiement, intégration LDAP, nombre d'utilisateurs.
5. **Règle** : pas de ciblage Russie/CEI.

### Infrastructure & communication
- Panel C2 maison **G-BOT** (proxy SOCKS par beacon) ; **Velociraptor** (v0.76) détourné en C2 ; **SystemBC** (SOCKS5 chaîné, RC4).
- Communication interne : Mattermost → **Rocket.Chat auto-hébergé sur Tor** (nov. 2025) → projet de migration vers un chat en Rust.
- DLS (Data Leak Site) sur Tor derrière un redirecteur.

---

## 3. Chronologie (2025–2026)

| Période | Événement |
|---------|-----------|
| **17 juil. 2025** | Premier échantillon Windows soumis à VirusTotal (DLS déjà embarquée) |
| **22 juil. 2025** | Arbitrage public sur RAMP (litige avec Qilin) |
| **Sept. 2025** | Ouverture du RaaS aux affiliés ; TrendAI publie la 1re analyse (9 sept.) |
| 10 sept. 2025 | Nouveau locker ESXi |
| 21 sept. 2025 | Ajout du flag timer Windows + self-spread WMI |
| Nov. 2025 | Cybereason relie l'échantillon à hastalamuerte ; migration Rocket.Chat |
| **Avr. 2026** | Rapport DFIR Check Point ; incident Anderlues (Belgique, ~1 mois de paralysie) |
| **2 mai 2026** | Breach de l'hébergeur 4VPS → compromission partielle du chat |
| **4-8 mai 2026** | **Fuite du corpus Rocket.Chat** (22 rooms, 3 366 messages, nov. 2025 → avr. 2026) |
| Mai 2026 | Microsoft MSTIC publie l'analyse de l'encrypteur Go auto-propagateur |
| **Juin 2026** | ESET publie « Killing me gently » sur le framework GentleKiller ; **juin = mois record (117 victimes)** |
| Juil. 2026 | Unit 42 et Sophos CTU publient ; 683 victimes cumulées DLS fin juillet |
| **Sept.-oct. 2026** | Intégration MITRE ATT&CK **v20** (G1058/S9051) ; **#1 du T3 2026 (383 attaques)** |
| **Oct. 2026** | Revendications KFC (10 oct.) et Deloitte (9 oct.) — non vérifiées ; activité soutenue jusqu'au 24 oct. |

---

## 4. Victimologie

### Chiffres clés (ransomware.live, oct. 2026)
- **1 000+ victimes** revendiquées cumulées, **77+ pays**, 13+ secteurs
- **Juin 2026 : 117 victimes** (mois record) ; T3 2026 : 383 attaques (#1 mondial)
- Taux de **confirmation ~11 %** (600 revendiquées / 68 confirmées sur jan-juil 2026, Comparitech) — typique de l'inflation des DLS
- Rançons : paliers ~65-120 k$ (déchiffrement/suppression données), jusqu'à 100-225 k$ « all options » ; un règlement documenté à 190 k$

### Top secteurs
Manufacturing (195) · Technology (130) · Professional Services (121) · Healthcare (98) · Retail & E-commerce (74)

### Top pays
États-Unis (203) · Royaume-Uni (45) · Thaïlande (44) · Allemagne (41) · **France (41)**

---

## 5. Lien avec la France

La France est le **5e pays le plus ciblé** (41 victimes revendiquées). Comparitech recense 32 attaques en France sur 2026 dont 4 confirmées.

| Victime (revendiquée) | Secteur / note |
|---|---|
| **HAFA** | Confirmée (jan. 2026) — lubrifiants |
| Au Vieux Campeur | Distribution sport |
| Aforpa | Formation automobile |
| GEB SAS | Chimie/bâtiment |
| OSP Holding France | Holding |
| EURO-PRIM (Grenoble) | — |
| SAS H2O Michel | — |
| Agospap (Paris) | Action sociale |
| Groupe Aprosep (Guyane) | DOM |
| **KFC** (10 oct. 2026) | Revendication, entité/pays non précisés, **non vérifiée** |

> Les revendications DLS ne valent pas confirmation : plusieurs listings recyclent d'anciennes victimes ou relèvent d'affiliés mutualisant l'infra. À corréler avant diffusion.

---

## 6. Arsenal et outils

| Outil | Type | Description |
|-------|------|-------------|
| **Encrypteur The Gentlemen** | Ransomware (Go) | Multi-plateforme Win/Linux/ESXi/BSD/NAS ; chiffrement Curve25519 + XChaCha20 ; packing Garble/Themida/Enigma |
| **GentleKiller** | EDR killer (BYOVD) | Framework maison, ≥8 variantes, >400 process / 48 produits de sécurité ciblés |
| **HexKiller / ThrottleBlood / HavocKiller** | EDR killers tiers | Intégrés au catalogue (abus de drivers signés vulnérables) |
| **OxideHarvest** | Infostealer (Rust) | Vol de secrets navigateurs (affilié « quant ») |
| **NetExec (nxc)** | Post-exploitation | Framework principal de latéralisation |
| **Mimikatz / Impacket / DonPAPI** | Credential access | LSASS, DPAPI, LSA secrets |
| **Advanced IP Scanner / Nmap / SoftPerfect** | Discovery | Reconnaissance réseau |
| **PsExec / WMI / PuTTY** | Lateral movement | Déploiement et pivot |
| **AnyDesk / Datto RMM / Cloudflared / Splashtop** | Remote access | Persistence et accès distant |
| **rclone / Restic / MinIO (mc) / MEGAsync / FileZilla / WinSCP** | Exfiltration | Exfil vers cloud/SFTP (double extorsion) |
| **SystemBC / Chisel / Velociraptor / G-BOT** | C2 / tunneling | Proxy SOCKS, tunnels, panel maison |
| **LLM commerciaux (ChatGPT, Claude, Gemini via OpenRouter)** | Support | Aide à l'outillage, recon et négociation (usage documenté, pas de malware autonome) |

---

*Sources : MITRE G1058/S9051, Microsoft MSTIC (mai 2026), Trend Micro (sept. 2025), Check Point DFIR (avr. 2026), ESET WeLiveSecurity (juin 2026), Unit 42 (juil. 2026), Group-IB (mars 2026), Sophos CTU (sept. 2026), Huntress (mai 2026), Intel 471 (août 2026), Ransom-ISAC (mai 2026), ransomware.live, Comparitech. Détails dans [sources/links.md](./sources/links.md).*
