# CyberAv3ngers / Shahid Kaveh — Profil Complet (2026)

## 1. Identité et attribution

| Champ | Détail |
|-------|--------|
| Rattachement | Unité **Shahid Kaveh**, Centre électronique et cyber du CGRI (IRGC-CEC). Selon IT-Connect, qui cite le rapport C4, elle est dirigée par Reza Salarvand et Mahdi Lashgarian |
| Personas | CyberAv3ngers (revendication Unitronics, nov. 2023), Soldiers of Soloman ; propagande relayée par **CyberbanNews** |
| Désignations éditeurs | GreenJuliett (Recorded Future), Bauxite |
| ID MITRE | [G1027](https://attack.mitre.org/groups/G1027/) — **uniquement dans ATT&CK for ICS** (modifié le 7 oct. 2026) |
| Outil attribué | [IOControl S9046](https://attack.mitre.org/software/S9046/) : backdoor Linux ARM32 pour IoT/OT (caméras, routeurs, pare-feu, PLC, HMI, systèmes de carburant Orpak/Gasboy), C2 MQTT et DNS-over-HTTPS |

### Attribution française (9 novembre 2026)

- **Rapport du C4** (Centre de coordination des crises cyber : ANSSI, COMCYBER, DGA, DGSE, DGSI), référence **CERTFR-2026-CTI-009**. L'attaque y est qualifiée d'« inédite par son ampleur et son niveau d'agressivité ».
- Le ministre des Affaires étrangères Jean-Noël Barrot désigne le CGRI comme responsable et annonce des sanctions « à l'échelle européenne ». L'ambassadeur d'Iran est convoqué.
- Le parquet de Paris ouvre une **information judiciaire** visant le chef de l'unité et ses deux adjoints, avec demande de mandats d'arrêt internationaux.
- **Faisceau technique cité :** infrastructure commune avec d'autres attaques de Shahid Kaveh, schéma d'intrusion similaire, traces de farsi, usage de FOFA.
- **Position iranienne :** Téhéran rejette des accusations « sans fondement et unilatérales » et accuse Paris de projeter ses propres défaillances.
- **Nuance Recorded Future :** l'éditeur rattache GreenJuliett à Shahid Kaveh mais n'a **pas relié de façon indépendante** son infrastructure à l'attaque française.

> **Note d'analyste :** attribution étatique officielle (souveraine, multi-services) → **HIGH** pour l'unité. Le rattachement fin à la persona CyberAv3ngers et à GreenJuliett repose sur la presse et un éditeur → MEDIUM-HIGH.

---

## 2. Contexte géopolitique (Moyen-Orient, état au 10 décembre 2026)

- **Guerre de 2026.** Le 28 février, les États-Unis et Israël lancent des frappes coordonnées sur l'Iran (opérations *Epic Fury* / *Roaring Lion*). L'Iran riposte par des tirs de missiles et de drones.
- **Trêves et mémorandum.** Un cessez-le-feu de deux semaines est annoncé le 8 avril. Un mémorandum d'entente États-Unis–Iran est signé le 17 juin, en marge du G7 à Évian et Versailles, avec une fenêtre de négociation de 60 jours. Il **s'effondre ensuite**.
- **Novembre 2026.** Les analystes parlent d'un **conflit « gelé »** (« ni guerre ni paix ») : blocus naval américain des ports iraniens, trafic perturbé dans le détroit d'Ormuz, frappe américaine reconnue sur un site de lancement du CGRI à Qeshm le 17 novembre.
- **Dimension cyber.** Les personas pro-iraniennes (Handala, Cyber Isnaad Front, CyberAv3ngers…) visent Israël, le Golfe et, de plus en plus, l'Europe. Les coupures d'Internet en Iran ont limité une partie de leur efficacité.
- **Lecture CTI :** l'Iran compense une asymétrie militaire par des **effets cyber-physiques peu coûteux et très visibles** contre des pays perçus comme alignés. La France est un cas d'école : intimidation, impact économique, et revendication sur un canal de propagande dès le 13 octobre.

---

## 3. L'attaque des contrôleurs de froid (France, 11-13 octobre 2026)

| Élément | Détail |
|---------|--------|
| Date | Nuit du 11 au 12 octobre 2026, puis seconde vague visant Copeland/Dixell la nuit suivante |
| Périmètre | Environ **700 sites** : Intermarché/Netto, Coopérative U, Carrefour, Leclerc, Casino, Metro, Monoprix, boucheries, un abattoir, usines agroalimentaires |
| Équipements | Régulateurs **Danfoss AK-SM / AK-SC** (souvent en fin de vie), superviseurs **Copeland XWEB** et **Dixell XWEB** ; petites installations hydroélectriques Schneider Electric touchées, avec des effets moindres |
| Vecteur | Interfaces web (HTTP/HTTPS) **exposées sur Internet**, mal sécurisées, mots de passe faibles (ANSSI) |
| Action | Consignes de dégivrage modifiées et fixées à des températures élevées |
| Effets | Au moins 15 départs de feu, rayons retirés de la vente, pertes estimées à des dizaines de millions d'euros |
| Réponse | Alerte **CERTFR-2026-ALE-012** (12 oct., mise à jour le 13) : retirer l'exposition Internet, réinitialiser aux paramètres d'usine les contrôleurs compromis, rétablir l'accès uniquement via connexion sécurisée |
| Point clé | Le 21 octobre devant le Sénat, l'ANSSI a **écarté** la piste des vulnérabilités publiées par Claroty sur l'AK-SM 800A. L'intrusion s'explique par l'exposition et les identifiants faibles, pas par un exploit |
| Débordement européen | En novembre 2026, une vague plus large touche d'autres pays européens (Axios). Sur la base des seules sources consultées, l'attribution de ces cas reste à confirmer |

---

## 4. Activité GreenJuliett (Recorded Future, août-octobre 2026)

- **Chaîne observée** : opérateurs → réseau de proxies d'anonymisation → cibles.
- **Cibles principales** :
  - **PLC exposés** (cœur de métier, jusqu'au 30 octobre au moins) ;
  - **pare-feu FortiGate** en bordure d'OT, scannés ou ciblés à Bahreïn, en Israël, en Jordanie, au Koweït, en Arabie saoudite et au Qatar ;
  - caméras et IoT en cours d'intégration.
- **Recommandations** : retirer les contrôleurs d'Internet, restreindre les interfaces d'administration FortiGate, chercher dans les journaux depuis **août**, bloquer les serveurs de frameworks offensifs IA.

---

## 5. Arsenal

| Outil / technique | Rôle |
|-------------------|------|
| FOFA | Moteur de recherche d'actifs exposés pour constituer les listes de cibles |
| Scans Modbus TCP/502 | Repérage d'automates (notamment Schneider Electric) |
| Interfaces web des superviseurs | Point d'entrée de l'attaque des frigos |
| **IOControl** (S9046) | Backdoor ARM32 : persistance par scripts RC, C2 MQTT et DoH, packing, nettoyage |
| Proxies d'anonymisation | Masquage de l'origine |
| Chisel (à confirmer) | Tunneling, relevé dans la chaîne agentique observée par Recorded Future |
| LLM (ChatGPT en 2024, LiteLLM et Claude en 2026) | Recherche industrielle, scripts, accès partagé à plusieurs modèles |

---

## 6. Section IA — ce qui change pour le défenseur

1. **L'IA comble le « fossé de savoir-faire » OT.** Ce qui freinait historiquement les attaques industrielles, c'était la connaissance des équipements et des protocoles. Recorded Future note que l'IA raccourcit le temps nécessaire pour identifier des types d'équipements vulnérables et écrire des scripts de ciblage. Claroty a reproduit avec un LLM une recherche ICS en 28 minutes.
2. **D'expérimentation à infrastructure.** En 2024, OpenAI bannit des comptes CyberAv3ngers (ChatGPT : identifiants PLC par défaut, scripts Modbus). En 2026, Recorded Future observe une **passerelle LiteLLM** (accès d'équipe multi-modèles), des applications de chat persanophones auto-hébergées et des **échanges avec une infrastructure hébergeant Claude**. Ce sont des indicateurs, pas des abus confirmés.
3. **L'IA n'était pas nécessaire pour l'attaque française.** Exposition et mots de passe faibles suffisaient. Le risque futur tient au **volume** : des agents qui sondent des milliers d'environnements augmentent mécaniquement la probabilité de réussir quelque part.
4. **Frameworks agentiques.** Recorded Future suit 8 frameworks offensifs IA. Les serveurs ARTEX observés sont passés de 1 506 (21 oct.) à 2 978 (19 nov.) dans 58 pays. Il s'agit de serveurs observés, pas d'attaques confirmées.
5. **Défense : « earned autonomy ».** Recorded Future recommande de laisser un agent défensif agir sans validation humaine uniquement sur des actions à haute confiance, faible conséquence et réversibles (par exemple bloquer un serveur de framework confirmé), puis d'élargir progressivement.

---

*Sources : C4/ANSSI via IT-Connect, CERT-FR via RefIndustry/Tech-Insider, Recorded Future (juil. et nov. 2026), Axios, France 24, franceinfo, Brussels Times/Gulf News (position iranienne), Al Jazeera, USIP, MITRE ATT&CK for ICS. Détails dans [sources/links.md](./sources/links.md).*
