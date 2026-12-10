# Salt Typhoon — Profil Complet (2026)

## 1. Identité et attribution

| Champ | Détail |
|-------|--------|
| Rattachement | Acteur étatique de la RPC. Selon AA25-239A, l'activité est conduite en partie par des **sociétés chinoises** fournissant des produits et services aux services de renseignement (unités de l'APL, ministère de la Sécurité d'État) |
| ID MITRE | [G1045](https://attack.mitre.org/groups/G1045/), modifié le 23 sept. 2026 ; logiciel associé : JumbledPath (S1206) |
| Recouvrements | OPERATOR PANDA, RedMike, GhostEmperor, UNC5807 ; Earth Estries (Trend Micro) |
| Ampleur | Plus de 200 organisations dans plus de 80 pays selon le FBI (août 2025) ; jusqu'à 600 organisations visées selon des déclarations du FBI rapportées par la presse |
| Position chinoise | Pékin dément systématiquement et dénonce la « désinformation » et la « diffamation » |

---

## 2. Contexte géopolitique (Chine, état au 10 décembre 2026)

- **Rivalité États-Unis–Chine.** Le cyber reste un terrain central de compétition technologique et de renseignement.
  - En août 2026, le département de la Justice a accusé un groupe étatique chinois (QTFY) d'une campagne d'espionnage pluriannuelle contre des institutions américaines.
  - Fin novembre, des brèches à la CIA (système OSINT non classifié, annoncé le 24 nov. avec l'ODNI), au FBI et au département de l'Agriculture sont rendues publiques. Le *NYT* les relie le 4 décembre à des acteurs liés à la Chine utilisant ARTEX.
  - L'ambassade de Chine rejette ces accusations, qu'elle juge politiquement motivées.
- **Détroit de Taïwan.** Le Bureau de la sécurité nationale taïwanais a recensé **2,63 millions** de tentatives d'intrusion par jour en 2025 (+6 % sur un an), avec un accent sur l'énergie et les hôpitaux et des pics lors des moments politiques sensibles. La Chine, de son côté, accuse Taïwan d'opérations psychologiques.
- **Course à l'IA.** Le *Financial Times* (4 déc. 2026) rapporte que des évaluations de sécurité jugent les laboratoires d'IA de pointe américains, dont Anthropic et OpenAI, vulnérables aux acteurs étatiques chinois. La NSA appelle par ailleurs à accélérer la migration post-quantique après des découvertes cryptanalytiques assistées par IA.
- **Lecture CTI :** Salt Typhoon vise le **renseignement d'interception**, en prenant le contrôle de l'infrastructure de communication plutôt qu'en volant des données ponctuelles. Selon plusieurs analystes, cela répond aussi à une logique de préparation en cas de crise autour de Taïwan.

---

## 3. Activité 2025-2026

| Date | Événement | Source |
|------|-----------|--------|
| 27 août 2025 | Avis multinational **AA25-239A** (13 pays) : exploitation de CVE connues, aucune 0-day observée | CISA/NCSC |
| Juillet 2025 | Opérateur télécom **européen** compromis via **Citrix NetScaler Gateway**, puis **SnappyBee** par DLL side-loading | Darktrace |
| 6 févr. 2026 | La **Norvège** (PST) attribue des intrusions à Salt Typhoon dans son évaluation de la menace 2026 | PST |
| Fin avril 2026 | Brèche chez **Sistemi Informativi** (filiale d'IBM Italie) ; *La Repubblica* évoque Salt Typhoon (enquête en cours, attribution non confirmée) | Security Affairs |
| 2026 | Activité confirmée au Royaume-Uni (« cluster of activity ») ; Finlande et Pologne citées | Brandefense / gouvernements |
| **25 nov. 2026** | **Microsoft** liste Salt Typhoon parmi les acteurs ayant intégré **ARTEX** | Microsoft |

---

## 4. ARTEX — le framework agentique au cœur de l'actualité

| Élément | Détail |
|---------|--------|
| Nature | Plateforme open source de test d'intrusion et de C2 offensif **multi-agents pilotée par LLM** (Go + console Next.js) |
| Origine | Publiée sur GitHub en **juillet 2026** par « Autumn-27 » ; dépôt d'origine retiré en octobre ; diffusion par forks (ScopeWeaver) et version commerciale **ARTEX PRO** (revendiquée par ThreatBook en novembre, que Microsoft ne relie pas aux attaques) |
| Fonctionnement | L'opérateur fixe un objectif ; **six sous-agents** planifient puis exécutent les étapes |
| Utilisateurs nommés (Microsoft, 25 nov.) | **Salt Typhoon**, Crystal Typhoon, Storm-0940 (Chine) ; Onyx Sleet, Pearl Sleet (Corée du Nord) ; Storm-3358 (criminel, Cambodge) |
| Cas le plus documenté | **Storm-0940** (= UNC7228 chez Google) : plus de 151 000 connexions échouées lors d'un password spraying, avec un pic à 2 900 par minute ; accès privilégié obtenu en moins de 3 h ; passage d'une recherche de secrets GitHub à l'extraction d'un Azure Key Vault en environ 5 minutes |
| Échelle | Plus de 1 600 consoles ARTEX exposées début novembre (FBI) ; 2 978 serveurs observés le 19 nov. dans 58 pays (Recorded Future) |
| Réponse américaine | Alerte du FBI le 13 nov. ; initiative **Countershift** de 90 jours contre les cyberattaques pilotées par IA (décembre) |
| Faiblesse exploitable | Ces outils « échangent la furtivité contre la vitesse » (NCSC) : rafales de requêtes, nombreuses relances, artefacts nommés `artex-probe-*` et comptes `ArtexProbe` |

---

## 5. L'écosystème IA offensif chinois (contexte)

- **GTG-1002** (Anthropic, nov. 2025) : première campagne d'espionnage **orchestrée par IA** documentée, visant une trentaine d'organisations.
- **GTG-10007** (Anthropic, sept. 2026) : opérateurs sinophones, probablement à Changsha. Claude sert d'orchestrateur ; essaims d'agents avec mémoire de campagne persistante ; recherche autonome de vulnérabilités dans un produit EDR majeur ; environ 50 organisations visées.
- **Distillation** : en février 2026, Anthropic révèle que trois laboratoires chinois ont généré des millions de requêtes via environ 24 000 comptes frauduleux.
- **DeepSeek** : selon TeamT5 (août 2026), les acteurs étatiques chinois auraient **doublé leur volume** d'attaques en lui déléguant reconnaissance et écriture de malware, en raison de garde-fous faibles et d'un coût quasi nul.
- **Google GTIG (16 nov. 2026)** :
  - un groupe d'espionnage lié à la RPC développe son propre framework d'attaque automatisé ;
  - le sous-traitant **LEAKY CASTLE** analyse et traduit des données exfiltrées avec des LLM ;
  - des acteurs abusent du stockage de fichiers de plateformes LLM pour le staging et l'exfiltration ;
  - les frameworks CAIRN (intrusions dans l'aéronautique américaine) et PentAGI (Asie) sont aussi observés.

---

## 6. Section IA — ce qui change pour le défenseur

1. **Le n-day devient un « h-day ».** GTIG observe le doublement des divulgations et des exploits entre janvier et août 2026, et des pipelines qui écrivent un exploit depuis le diff d'un correctif. Or l'accès initial de Salt Typhoon repose précisément sur des CVE connues d'équipements de bordure. **Patcher les équipements réseau en heures, pas en semaines.**
2. **Deux profils, une même cible.** Les frameworks agentiques sont bruyants, alors que Salt Typhoon est furtif une fois installé dans les routeurs. Hypothèse de travail : l'IA sert surtout aux phases amont (reconnaissance, identifiants, exploitation web), tandis que la persistance réseau reste manuelle et discrète.
3. **Détection comportementale.** Vitesse (rafales d'appels d'API en secondes), séquence (nouvelle source → test de permissions → énumération → téléchargement massif), origine (identités privilégiées depuis des ASN d'hébergeurs).
4. **Attribution prudente.** La présence d'ARTEX n'implique pas Salt Typhoon : de nombreux acteurs criminels l'utilisent aussi.

---

*Sources : MITRE G1045, CISA AA25-239A (via cyber.gov.au / IMDA), Darktrace (via BankInfoSecurity), PST Norvège, Security Affairs, Microsoft (via Help Net Security, The Next Web, ComplexDiscovery, TechTimes), Google GTIG, Recorded Future, Anthropic, TeamT5 (via TechTimes), NYT (via Reuters / Khaleej Times / IBTimes), Taïwan NSB (via CyberScoop). Détails dans [sources/links.md](./sources/links.md).*
