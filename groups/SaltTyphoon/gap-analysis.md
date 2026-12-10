# Gap Analysis — Salt Typhoon vs MITRE Officiel

**Date :** 2026-12-10
**Référence MITRE :** [G1045](https://attack.mitre.org/groups/G1045/) (modifié le 23 sept. 2026)
**Base ATT&CK :** Enterprise v20.1

---

## Résultats globaux

| Catégorie | Nombre |
|-----------|--------|
| Techniques officielles G1045 | 58 |
| Techniques ajoutées (2025-2026) | 4 |
| **Couverture totale de ma layer** | **62** |
| Logiciels attribués par MITRE | 1 (JumbledPath S1206) |

> **Lecture :** contrairement à APT29, la fiche Salt Typhoon est **riche et récente** : elle intègre l'avis AA25-239A et la taxonomie v20, avec les nouvelles techniques réseau et conteneurs (T1059.013, T1543.005, T1610). L'écart porte sur deux points : **l'outillage** (un seul logiciel attribué) et **l'IA** (ARTEX, novembre 2026, postérieur à la dernière mise à jour).

---

## Techniques ajoutées (non présentes dans G1045)

| ID | Technique | Justification | Source | Confiance |
|----|-----------|---------------|--------|-----------|
| **T1588.007** | Artificial Intelligence | Intégration d'ARTEX dans l'outillage | Microsoft, 25 nov. 2026 | MEDIUM |
| T1595.002 | Vulnerability Scanning | Reconnaissance accélérée par ARTEX (générique) | Microsoft | MEDIUM |
| T1110.003 | Password Spraying | Attaques d'identifiants accélérées par ARTEX (générique) | Microsoft | MEDIUM |
| T1574.001 | DLL (side-loading) | SnappyBee chez un opérateur européen | Darktrace (2025) | MEDIUM |

> T1110.001 (Password Guessing) et T1110.002 (Password Cracking) sont déjà dans G1045 : l'ajout porte sur le *spraying* à haute fréquence propre aux frameworks agentiques.

## Outillage documenté mais absent de G1045

| Outil | Description | Source |
|-------|-------------|--------|
| SnappyBee (Deed RAT) | Backdoor modulaire chargée par DLL side-loading | Darktrace (2025) |
| GhostSpider, Demodex | Backdoor modulaire et rootkit kernel associés à Earth Estries / GhostEmperor | Trend Micro (2024), Kaspersky (2021) |
| ARTEX (framework) | Orchestrateur agentique LLM (outil tiers, non spécifique) | Microsoft, Google GTIG |

---

## Points de vigilance (confidence modeling)

1. **ARTEX ≠ Salt Typhoon.** Six acteurs nommés, dont un criminel. Microsoft n'attribue aucune intrusion ARTEX précise à Salt Typhoon. La présence d'artefacts ARTEX dans un réseau ne permet **pas** d'attribuer à Salt Typhoon.
2. **CIA / FBI / USDA.** Le *NYT* parle d'acteurs « liés à la Chine » utilisant ARTEX ; l'alerte du FBI ne relie pas publiquement ARTEX à ces brèches. **Ne pas attribuer à Salt Typhoon.**
3. **Italie (avril 2026).** Attribution de presse (*La Repubblica*) non confirmée officiellement : LOW-MEDIUM.
4. **Sous-traitants.** L'écosystème de sociétés privées travaillant pour l'APL et le MSS rend probables des recouvrements avec d'autres « Typhoon ».
5. **Mise à jour du repo.** Volt Typhoon, déjà dans la liste « À faire » du README, est le candidat naturel pour compléter le volet Chine (pré-positionnement dans les infrastructures critiques plutôt qu'espionnage télécom).
