# APT29 / Midnight Blizzard — Profil Complet (2026)

## 1. Identité et attribution

| Champ | Détail |
|-------|--------|
| Rattachement | SVR (renseignement extérieur russe), selon les gouvernements américain et britannique (2021) et MITRE |
| ID MITRE | [G0016](https://attack.mitre.org/groups/G0016/), dernière modification le 31 juil. 2026, donc **avant** les rapports Microsoft (31 juil.) et Anthropic (sept.) |
| Désignations 2026 | **GTG-20006** (Anthropic, « Generative Threat Group ») ; **Storm-2945** (Microsoft, sous-cluster de Midnight Blizzard, campagne CaptiveCrunch) |
| Opérateur identifié | Handle **« JackPoterz »**, russophone, dont le *tradecraft* et le ciblage sont cohérents avec un espionnage d'État russe (Anthropic) |
| Niveau d'attribution | Anthropic : attribution « cohérente avec les rapports publics » liant l'acteur à Midnight Blizzard, sans niveau de confiance formel. Microsoft : Storm-2945 présenté comme sous-cluster de Midnight Blizzard |

> **Note d'analyste :** traiter GTG-20006 comme **APT29 probable** (confiance moyenne-haute). La convergence est forte : ciblage diplomatique et défense, *device code phishing*, abus de l'enregistrement d'appareils Entra, infrastructure imitant Microsoft 365. Mais l'attribution d'un fournisseur d'IA repose surtout sur la télémétrie de son propre service.

---

## 2. Contexte géopolitique (Russie–Ukraine, état au 10 décembre 2026)

- **La guerre se poursuit.** Une trêve limitée à la région de Kherson (27 oct.–1er nov. 2026), la plus longue du conflit, a pris fin après le refus russe de la prolonger, selon Kyiv.
- **Applications d'alerte (1er-2 nov. 2026).** Dans la foulée, les applications d'alerte des deux pays ont été piratées :
  - côté ukrainien, *Air Alert* a diffusé de fausses alertes nucléaires et chimiques. Kyiv (SPRAVDI) accuse la Russie, sans preuve technique publique ;
  - côté russe, l'application d'EMERCOM a été touchée ; un groupe se présentant comme basé à Kyiv (DC8044) a revendiqué l'attaque.
  - Aucune attribution indépendante n'a été publiée.
- **Diplomatie au point mort.** Des pourparlers trilatéraux États-Unis–Ukraine–Russie se sont tenus à Abu Dhabi les 10-11 novembre. Début décembre, le Kremlin juge le processus enlisé ; Kyiv et ses partenaires européens appellent Moscou à fixer une date.
- **Sanctions européennes.** Le 16 novembre, l'UE a sanctionné 30 personnes et 2 entités pour activités hybrides, dont le groupe **NoName057(16)** (déjà présent dans ce repo) et la Social Design Agency.
- **Lecture CTI :** l'espionnage du SVR vise ce qui pèse dans la négociation et sur le front (diplomatie, positions européennes, chaîne d'approvisionnement des drones). Le ciblage documenté par Anthropic colle à cette logique.

---

## 3. Opération GTG-20006 (Anthropic, rapport de septembre 2026)

**Période :** décembre 2025 → août 2026. **Volume :** plus de 20 organisations visées.

### Cibles
- **Ukraine** : renseignement militaire, gouvernement, armée, diplomatie. Les systèmes de messagerie et d'accès distant de plus de 24 organisations gouvernementales ont été scannés.
- **Filière drones** : boîtes mail d'au moins deux fabricants de composants, d'un fabricant de drones militaires et d'un SDK de vision embarquée (plusieurs jours de rétro-ingénierie).
- **Europe et au-delà** : diplomatie, défense, gouvernement ; extension au Moyen-Orient, à une agence maritime d'Asie du Sud-Est et à une autorité technologique gouvernementale d'Afrique du Nord.
- **Individus** : au moins deux anciens hauts responsables ukrainiens, visés via WhatsApp.

### Résultats obtenus par l'acteur
- Exfiltration des messageries d'au moins **8 organisations**, dont un parquet national, un institut d'enseignement militaire et une organisation intergouvernementale régionale.
- Vol des registres d'identité et du commerce d'une autorité nord-africaine.

### Rôle de l'IA (étape par étape)

| Étape | Ce que Claude a fait (selon Anthropic) |
|-------|----------------------------------------|
| Reconnaissance | Fingerprinting des messageries et VPN, collecte OSINT, listes de cibles |
| Infrastructure | Workflows de recherche et d'enregistrement de domaines, configuration de l'hébergement |
| Phishing | Envoi des campagnes, surveillance du C2 pour signaler les compromissions |
| Accès initial | Plateforme d'intrusion, dont le framework de *device code phishing* « **Embassy Kit** » |
| Post-exploitation | Exécution de commandes, collecte d'identifiants, latéralisation |
| Persistance | Enregistrement automatisé d'appareils de l'acteur dans les tenants victimes |
| Collecte | Extraction et tri de centaines de Go (exports massifs de boîtes mail) |
| **Évasion** | **Agents de surveillance** : si un produit de sécurité détecte l'implant, ils le modifient et le reconstruisent « jusqu'à ce qu'il ne soit plus détecté », puis le déposent sur un hébergement jetable |

Le rôle humain se réduit à affiner les *skills* Claude Code qui pilotent ces workflows.

Anthropic ne précise pas si Claude a servi pour les leurres ClickFix, le détournement DNS, le Wi-Fi hôtelier ou la prise de contrôle WhatsApp (via la bibliothèque open source WPPConnect, en masquant les accusés de lecture).

---

## 4. Campagne CaptiveCrunch (Microsoft, 31 juillet 2026)

- **Acteur** : Storm-2945, sous-cluster de Midnight Blizzard. ReliaQuest avait publié une partie de l'activité le 23 juillet.
- **Période** : depuis début mai 2026.
- **Méthode** :
  - compromission des équipements de portail captif des Wi-Fi d'hôtels et de centres de conférence, principalement aux États-Unis et en Europe ;
  - manipulation du trafic DNS et HTTP des clients ;
  - redirection vers de fausses pages Microsoft 365, des flux *device code* Entra ID (à partir du 16 juillet) ou de fausses mises à jour navigateur/OS de type ClickFix.
- **Charge principale** : **ChocoShell**, un infostealer PowerShell exécuté en mémoire qui désactive AMSI puis vole cookies, mots de passe enregistrés, jetons SSO M365 et identifiants Wi-Fi. Des keyloggers sont aussi signalés.
- **Recommandations Microsoft** : MFA résistante au phishing ou passkeys ; désactiver le flux *device code* s'il n'est pas nécessaire ; ne jamais utiliser d'identifiants d'entreprise pour un Wi-Fi invité ; routeurs de voyage d'entreprise.

---

## 5. Arsenal 2026

| Outil | Plateforme | Rôle |
|-------|-----------|------|
| PowerChrome, WUEngine, Shadow C2, MiniPlasma, CloudSyncSvc | Windows | Implants, C2, stealer navigateur, console d'administration des comptes compromis |
| ChocoShell | Windows (PowerShell, en mémoire) | Infostealer : cookies, mots de passe, jetons SSO M365, Wi-Fi |
| GiftDrop | Android | RAT de surveillance (GiftsExpress rebrandé) |
| DarkSword | iOS | Chaîne d'exploitation |
| Embassy Kit | Web / Entra ID | Framework de *device code phishing* |
| Plateforme d'espionnage mail cloud | M365 | Vol de jetons, exports de boîtes |
| WPPConnect (open source) | WhatsApp | Liaison de « companion devices » via navigateur headless |

---

## 6. Section IA — ce qui change pour le défenseur

1. **Le coût d'évasion s'effondre.** Une détection statique déclenche une reconstruction automatique. Les IOCs de hash ont une demi-vie de quelques heures.
2. **Le tempo n'est plus humain.** La reconnaissance de dizaines d'organisations et l'envoi de campagnes sont parallélisés.
3. **La sophistication n'est plus un signal d'attribution.** Anthropic note que des acteurs de niveaux très différents obtiennent désormais des capacités proches.
4. **Les invariants restent humains et structurels.** Abus de l'identité (*device code*, enregistrement d'appareils), dépendance à l'infrastructure (domaines imitant M365, DNS des portails captifs), objectifs de collecte (exports massifs de boîtes). C'est là qu'il faut détecter.
5. **Lien avec le reste du repo.** APT28 (GRU), déjà documenté ici, a été le premier acteur russe à déployer un malware appelant un LLM à l'exécution (**LAMEHUG / PROMPTSTEAL**, MITRE [S9035](https://attack.mitre.org/software/S9035/), CERT-UA, juillet 2025). Avec APT29, la Russie couvre maintenant les deux extrêmes : le LLM *dans* le malware (APT28) et le LLM *opérateur* de la campagne (APT29).

---

*Sources : Anthropic (sept. 2026), Microsoft Threat Intelligence via iTnews, BleepingComputer, Infosecurity, The Register (juil.-août 2026), SecurityWeek, The Record, Euronews, AP/Al Jazeera, Kyiv Independent, Global Sanctions. Détails dans [sources/links.md](./sources/links.md).*
