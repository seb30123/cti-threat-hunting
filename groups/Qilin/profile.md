# Qilin — Profil Complet

## 1. Identité et attribution

| Champ | Détail |
|-------|--------|
| Type | RaaS (Ransomware-as-a-Service), double/triple extorsion |
| Nom d'origine | **Agenda** (juil. 2022, écrit en Go) |
| Rebrand | **Qilin** — réécriture en **Rust** (perf. + évasion) ; variante **Qilin.B** |
| Origine présumée | Russophone — recrutement RAMP, encodage windows-1251 dans les scripts (possible false flag) |
| ID MITRE | [S1242](https://attack.mitre.org/software/S1242/) (logiciel) — **pas de fiche groupe G####** à ce jour |
| Tracking éditeurs | Agenda / Qilin.B / Water Galura (Trend Micro) |
| Affiliés notables | **Moonstone Sleet** (RPDC, lié par Microsoft 2025) parmi des acteurs financièrement motivés |

### Note sur l'attribution

Qilin est un **RaaS** : l'essentiel des TTPs observés relève du **comportement d'affiliés** hétérogènes, pas d'un acteur unique. MITRE ne décrit à ce jour que le **logiciel S1242**, ce qui explique l'absence de fiche groupe. Conséquence pour le confidence modeling : traiter les TTPs « périphériques » (accès initial, exfil, outils RMM) comme **variables par campagne**, et ne considérer comme stables que le cœur ransomware (chiffrement, anti-recovery, kill services/EDR, panel).

---

## 2. Modèle opérationnel du RaaS

1. **Les opérateurs** maintiennent l'encrypteur Rust multi-plateforme, le panel d'affiliés et l'infrastructure de fuite.
2. **Les affiliés** sont recrutés sur **RAMP** ; split **80-85 %** en leur faveur.
3. **Double/triple extorsion** : exfiltration avant chiffrement, publication sur le DLS Tor **et** le site clear-web **WikiLeaksV2** (depuis mai 2024), plus **DDoS** optionnel.

### Fonctions du panel affilié (différenciateur Qilin)
- Options d'exécution personnalisables (modes de chiffrement, ciblage).
- Arrêt de services et de processus (backup, BDD, sécurité).
- **Reboot en Safe Mode** pour chiffrer hors couverture EDR.
- **DDoS** intégré comme levier de pression.
- Service **« Call Lawyer »** : introduction d'un pseudo-conseil juridique en négociation, cadrant l'exposition de la victime en responsabilité réglementaire (GDPR, CCPA, HIPAA).

---

## 3. Chronologie (2022–2026)

| Période | Événement |
|---------|-----------|
| **Juil. 2022** | Apparition sous le nom **Agenda** (Go) |
| Fin 2022–2023 | Rebrand **Qilin**, réécriture en **Rust** |
| 2024 | Variante **Qilin.B** (anti-recovery et évasion renforcés) ; lancement de WikiLeaksV2 (mai 2024) |
| **Juin 2024** | Attaque **Synnovis** (labo de pathologie, NHS Londres) — report massif d'opérations/analyses, cas emblématique |
| **Début 2025** | Montée en puissance : absorption d'affiliés (contexte post-RansomHub) → Qilin devient dominant |
| 2025 | Service « Call Lawyer » ; campagnes Cobalt Strike + SystemBC documentées (Talos, oct. 2025) |
| **H1 2026** | **500+ victimes** sur le semestre (MoxFIVE) — opération RaaS la plus active |
| **Juin 2026** | Campagne d'exploitation **CVE-2026-0257** (PAN-OS GlobalProtect) → Qilin (Arctic Wolf) |
| **T3 2026** | **n°2 mondial** (363 attaques), derrière The Gentlemen |
| **Oct. 2026** | Activité soutenue : 2 531 victimes cumulées (ransomware.live), revendications jusqu'au 26 oct. |

---

## 4. Victimologie

### Chiffres clés
- **2 531 victimes** revendiquées cumulées (ransomware.live, oct. 2026) ; ~1 500 selon MoxFIVE dont **500+ au S1 2026**
- **n°2 du T3 2026** (363 attaques) ; une des opérations les plus actives sur 2025-2026
- Rançons variables ; exfiltration quasi systématique (double extorsion)

### Top secteurs (ransomware.live)
Manufacturing (520) · Professional Services (410) · Technology (279) · Healthcare (208) · Retail & E-commerce (186)

### Top pays (ransomware.live)
États-Unis (1 069) · Royaume-Uni (122) · Canada (116) · **France (109)** · Allemagne (103)

---

## 5. Lien avec la France

La France est le **4e pays le plus ciblé** (109 victimes revendiquées). Exemples de victimes revendiquées (noms issus du DLS, à corréler avant diffusion) :

| Victime (revendiquée) | Secteur / note |
|---|---|
| Savills France | Immobilier |
| Groupe Fenwick | Manutention/industrie |
| Groupe SFPI | Industrie |
| Stade Français | Sport |
| Mairie de Drancy / Commune du Tampon / Commune d'Eyguières | Collectivités |
| Cemoi | Agroalimentaire (chocolat) |
| Philippe Hottinguer Finance | Finance |
| Marc Dorcel | Média |
| Rivages du Monde | Tourisme/croisières |

> Collectivités territoriales et PME industrielles fortement représentées côté France — cohérent avec le ciblage opportuniste par équipements de bordure exposés.

---

## 6. Arsenal et outils

| Outil | Type | Description |
|-------|------|-------------|
| **Qilin / Qilin.B (Rust)** | Ransomware | Multi-plateforme Win/Linux/ESXi ; locker Linux exécutable dans WSL ; note `README-RECOVER-<id>.txt` |
| **Cobalt Strike** | C2 / post-exploitation | Beacon 4.x HTTPS, profil Malleable (Host `ocsp.verisign.com`), loader RC4 custom |
| **SystemBC** | Proxy / loader | Exécuté avant le ransomware |
| **Mimikatz / SharpDecryptPwd / WebBrowserPassView / BypassCredGuard** | Credential access | LSASS, WDigest, navigateurs, clients (WinSCP, FileZilla, TeamViewer, RDCMan…) |
| **comsvcs.dll (MiniDump) / ntdsutil** | Credential access | Dump LSASS, extraction NTDS.dit (IFM) |
| **dark-kill (dark.sys) / HRSword** | EDR killer (BYOVD) | Driver kernel + outil lancé via `mshta runas` |
| **SoftPerfect Network Scanner / NetExec / netscan** | Discovery | Reconnaissance réseau |
| **PsExec / RDP / SMB** | Lateral movement | Diffusion des encrypteurs |
| **AnyDesk / ScreenConnect / Splashtop / TeamViewer / Ngrok / MeshAgent / QuickAssist** | Remote access | Persistence et accès distant |
| **Cyberduck / Rclone / ProtonDrive / FileZilla** | Exfiltration | Vers Backblaze, MEGA, ProtonDrive (double extorsion) |

---

*Sources : MITRE S1242, Cisco Talos (oct. 2025), Arctic Wolf (juil. 2026), MoxFIVE (2026), SOCRadar, CyberFlorida, ransomware.live. Détails dans [sources/links.md](./sources/links.md).*
