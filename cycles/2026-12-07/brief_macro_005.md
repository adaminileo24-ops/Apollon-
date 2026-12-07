# BRIEF MACRO n° 005 — arrêté au 2026-12-03

*Produit par `apollon_macro.py` le 2026-12-07T16:59:21+00:00. Aucune valeur de ce document n'est saisie à la main : chacune porte sa série, sa date et sa profondeur. Bloc à copier tel quel.*

**Grille de scénarios (R-029, §11), déclarée avant toute lecture de données et empreintée :** `[-2.0, -1.0, -0.5, 0.0, 0.5, 1.0, 2.0]` · empreinte SHA-256 `6aaeb3863c875923…` · symétrique : True · horizon 60 séances (3 mois pour les séries mensuelles).

---

## 1. CONCLUSION, ÉNONCÉE D'ABORD

**40 candidats déclarés d'avance (10 instruments × 2 directions × 2 règles de confirmation). 40 évalués. 0 thèse(s) survivent aux quinze critères.**

**Abstention. Aucune thèse ne survit.** Ce n'est pas un silence : c'est un résultat, produit par le même portier que celui qui aurait admis une thèse. Le détail des échecs, critère par critère, figure au §6. La Section Macro ne transmet rien à la Section Risque ce cycle.

**Position détenue (contrôle 9, E-020) — 100 % cash, testée sur la même grille.** Espérance excédentaire du cash : +0.000 % de NAV. Référence 60/40 : +1.265 % (hors dérive : -0.200 %). **Écart du cash contre la référence : -1.265 % de NAV** sur 60 séances.

---

## 2. CE QUI A CHANGÉ — MÉCANISME, PAS CONTENU

Fait, étiqueté : les briefs 001 à 004 étaient rédigés par un agent. Celui-ci est produit par un moteur. Le paramètre libre de la Section Macro — la grille de scénarios — n'est plus accessible à l'agent : il est déclaré en tête de fichier, symétrique par construction, et son empreinte SHA-256 est vérifiée avant chaque usage. Sur le brief 004, ce paramètre avait porté le ratio annoncé de 1,29:1 à 3,0:1.

---

## 3. M1 · M2 · M3 · M4 — ÉTAT DES SÉRIES (FAIT)

Toutes les valeurs sont des FAITS lus dans le dépôt. Le retard est compté en séances ouvrées depuis la date d'arrêté unique. Les couples obligatoires sont vérifiés par le rendu : ce bloc ne peut pas être émis si un membre d'un couple manque.

| série | rôle déclaré | valeur | date | retard | n obs | profondeur | pct 1 an | pct 5 ans | pct complet |
|---|---|---:|---|---:|---:|---:|---:|---:|---:|
| BAMLC0A0CM | risque_credit_ig | 0.93 | 2026-12-03 | 0 | 782 | 2.99 ans | 94.8 | REFUSÉ (insuffisante, -38 %) | 77.1 |
| BAMLH0A0HYM2 | risque_credit_hy | 3.48 | 2026-12-03 | 0 | 783 | 2.99 ans | 96.4 | REFUSÉ (insuffisante, -38 %) | 91.1 |
| CPIAUCSL | inflation_globale | 337.5 | 2026-10-01 | 63 | 118 | 9.83 ans | 100.0 | 100.0 | 100.0 |
| CPILFESL | inflation_sous_jacente | 339.9 | 2026-10-01 | 63 | 118 | 9.83 ans | 100.0 | 100.0 | 100.0 |
| DCOILBRENTEU | prix_energie | 98.28 | 2026-12-01 | 2 | 2530 | 9.98 ans | 59.5 | 81.7 | 90.9 |
| DCOILWTICO | prix_energie_wti | 86.72 | 2026-12-01 | 2 | 2494 | 9.98 ans | 48.0 | 73.1 | 86.4 |
| DEXJPUS | devise_usdjpy | 159.3 | 2026-11-23 | 8 | 2485 | 9.95 ans | 70.6 | 93.1 | 96.5 |
| DEXUSEU | devise_eurusd | 1.089 | 2026-11-23 | 8 | 2485 | 9.95 ans | 0.4 | 46.3 | 29.0 |
| DFF | politique_monetaire | 3.89 | 2026-12-03 | 0 | 3647 | 9.98 ans | 100.0 | 31.7 | 71.2 |
| DFII10 | taux_reel_10a | 2.95 | 2026-12-03 | 0 | 2495 | 9.98 ans | 100.0 | 100.0 | 100.0 |
| DGS10 | taux_nominal_10a | 5.08 | 2026-12-03 | 0 | 2495 | 9.98 ans | 90.5 | 98.1 | 99.0 |
| DGS2 | taux_nominal_2a | 4.86 | 2026-12-03 | 0 | 2495 | 9.98 ans | 98.0 | 90.7 | 95.3 |
| DGS30 | taux_nominal_30a | 5.42 | 2026-12-03 | 0 | 2495 | 9.98 ans | 91.7 | 98.3 | 99.2 |
| DTWEXBGS | dollar_large | 124 | 2026-11-27 | 4 | 2486 | 9.97 ans | 98.8 | 85.2 | 92.2 |
| INDPRO | activite_industrielle | 102.2 | 2026-10-01 | 63 | 119 | 9.83 ans | 91.7 | 98.3 | 94.1 |
| NASDAQ100 | prix_actions_tech | 2.761e+04 | 2026-12-03 | 0 | 2510 | 9.98 ans | 46.8 | 89.4 | 94.7 |
| OVXCLS | volatilite_implicite_petrole | 41.76 | 2026-12-03 | 0 | 2511 | 9.98 ans | 12.7 | 54.4 | 68.0 |
| PAYEMS | emploi | 1.592e+05 | 2026-11-01 | 32 | 120 | 9.92 ans | 91.7 | 98.3 | 99.2 |
| SP500 | prix_actions | 7406 | 2026-12-03 | 0 | 2509 | 9.98 ans | 53.6 | 90.7 | 95.3 |
| T10Y2Y | pente_courbe | 0.22 | 2026-12-03 | 0 | 2495 | 9.98 ans | 2.0 | 53.1 | 37.1 |
| T10YIE | point_mort_10a | 2.13 | 2026-12-03 | 0 | 2495 | 9.98 ans | 1.6 | 2.8 | 41.1 |
| T5YIFR | point_mort_5a5a | 2.11 | 2026-12-03 | 0 | 2495 | 9.98 ans | 6.3 | 6.3 | 35.6 |
| UNRATE | chomage | 4 | 2026-11-01 | 32 | 119 | 9.92 ans | 8.3 | 53.3 | 47.9 |
| VIXCLS | volatilite_implicite | 18.46 | 2026-12-03 | 0 | 2543 | 9.98 ans | 64.7 | 56.0 | 59.4 |
| VXDCLS | volatilite_implicite_dow | 15.94 | 2026-12-03 | 0 | 2512 | 9.98 ans | 52.8 | 47.9 | 49.6 |
| VXVCLS | volatilite_implicite_3m | 20.31 | 2026-12-03 | 0 | 2509 | 9.98 ans | 56.3 | 51.9 | 56.6 |

**Couples obligatoires contrôlés :** CPIAUCSL/CPILFESL, DGS10/DFII10, DGS10/T10YIE, BAMLH0A0HYM2/BAMLC0A0CM, UNRATE/PAYEMS, VIXCLS/SP500 — 0 manquement(s).

**Inflation en trois chiffres (contrôle 2, E-005).** Global +4.08 % sur un an (CPIAUCSL, 2026-10-01) · sous-jacent +2.87 % (CPILFESL) · **écart hors sous-jacent +121 pb**. Contribution énergie NON publiée : `CPIENGSL` est absente du dépôt. Lacune nommée avec le code FRED qui la comble (R-028) ; elle n'est pas présentée comme une limite de méthode. L'écart ci-dessus est l'écart global/sous-jacent, pas la contribution énergie.

---

## 4. IDENTITÉS COMPTABLES ET REDONDANCES (vérifiées numériquement)

| identité | vérifiable | n dates | résidu absolu max | tolérance | vérifiée |
|---|:---:|---:|---:|---:|:---:|
| T10YIE = DGS10 - DFII10 | oui | 2495 | 0.0000 | 0.02 | OUI |
| T10Y2Y = DGS10 - DGS2 | oui | 2495 | 0.0000 | 0.02 | OUI |

**Redondances détectées (11) — deux séries liées ne comptent jamais pour deux confirmations indépendantes :**

- identité comptable : T10YIE = DGS10 - DFII10 — T10YIE, DGS10, DFII10 (résidu max 0.0000)
- identité comptable : T10Y2Y = DGS10 - DGS2 — T10Y2Y, DGS10, DGS2 (résidu max 0.0000)
- corrélation des variations à 60 séances : BAMLC0A0CM / BAMLH0A0HYM2 = +0.937 sur 722 points (seuil 0.9)
- corrélation des variations à 60 séances : DGS10 / DGS30 = +0.966 sur 2435 points (seuil 0.9)
- corrélation des variations à 60 séances : INDPRO / PAYEMS = +0.916 sur 116 points (seuil 0.9)
- corrélation des variations à 60 séances : INDPRO / UNRATE = -0.920 sur 115 points (seuil 0.9)
- corrélation des variations à 60 séances : NASDAQ100 / SP500 = +0.904 sur 2449 points (seuil 0.9)
- corrélation des variations à 60 séances : PAYEMS / UNRATE = -0.983 sur 116 points (seuil 0.9)
- corrélation des variations à 60 séances : VIXCLS / VXDCLS = +0.929 sur 2449 points (seuil 0.9)
- corrélation des variations à 60 séances : VIXCLS / VXVCLS = +0.958 sur 2449 points (seuil 0.9)
- corrélation des variations à 60 séances : VXDCLS / VXVCLS = +0.933 sur 2449 points (seuil 0.9)

---

## 5. GRILLE, σ MESURÉ, ET DOUBLE CONFRONTATION DES PROBABILITÉS

σ est **mesuré** sur chaque série, jamais choisi. Les probabilités sont les **fréquences historiques** dans chaque bande, jamais un jugement. L'effectif de chaque bande est publié ; sous 20 observations la bande est déclarée NON ESTIMABLE. La colonne « emp./gauss. » est la double confrontation exigée par §11.5 : tout écart supérieur à un facteur 2 est déclaré (⚠).

**BAMLH0A0HYM2** (niveau) — σ à 60 pas = **0.46242** · estimateurs croisés : racine-h 0.54368, blocs disjoints 0.53166 (écart relatif 17.6 %) · dérive d'échantillon -0.01968 (-0.04 σ) · 723 variations chevauchantes, 12 blocs indépendants · 2023-12-08 → 2026-12-03

| kσ | borne basse | borne haute | n | n indép. | p empirique | p gaussienne | emp./gauss. | estimable |
|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| -2.0 | −∞ | -0.6936 | 34 | 1 | 0.0470 | 0.0668 | 0.70 | oui |
| -1.0 | -0.6936 | -0.3468 | 90 | 2 | 0.1245 | 0.1598 | 0.78 | oui |
| -0.5 | -0.3468 | -0.1156 | 194 | 3 | 0.2683 | 0.1747 | 1.54 | oui |
| +0.0 | -0.1156 | +0.1156 | 195 | 3 | 0.2697 | 0.1974 | 1.37 | oui |
| +0.5 | +0.1156 | +0.3468 | 83 | 1 | 0.1148 | 0.1747 | 0.66 | oui |
| +1.0 | +0.3468 | +0.6936 | 81 | 1 | 0.1120 | 0.1598 | 0.70 | oui |
| +2.0 | +0.6936 | +∞ | 46 | 1 | 0.0636 | 0.0668 | 0.95 | oui |

**DCOILBRENTEU** (log) — σ à 60 pas = **0.24902** · estimateurs croisés : racine-h 0.25147, blocs disjoints 0.23918 (écart relatif 5.1 %) · dérive d'échantillon +0.01738 (+0.07 σ) · 2470 variations chevauchantes, 41 blocs indépendants · 2016-12-09 → 2026-12-01

| kσ | borne basse | borne haute | n | n indép. | p empirique | p gaussienne | emp./gauss. | estimable |
|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| -2.0 | −∞ | -0.3735 | 83 | 1 | 0.0336 | 0.0668 | 0.50 | oui |
| -1.0 | -0.3735 | -0.1868 | 155 | 3 | 0.0628 | 0.1598 | 0.39 ⚠ | oui |
| -0.5 | -0.1868 | -0.0623 | 499 | 8 | 0.2020 | 0.1747 | 1.16 | oui |
| +0.0 | -0.0623 | +0.0623 | 785 | 13 | 0.3178 | 0.1974 | 1.61 | oui |
| +0.5 | +0.0623 | +0.1868 | 589 | 10 | 0.2385 | 0.1747 | 1.37 | oui |
| +1.0 | +0.1868 | +0.3735 | 216 | 4 | 0.0874 | 0.1598 | 0.55 | oui |
| +2.0 | +0.3735 | +∞ | 143 | 2 | 0.0579 | 0.0668 | 0.87 | oui |

**DCOILWTICO** — non scénarisable : convention log inapplicable : 1 observation(s) non strictement positive(s), minimum -36.98 le 2020-04-20. Le prix a été négatif : aucun log-rendement n'existe. La série est déclarée NON SCÉNARISABLE plutôt que corrigée en silence.

**DEXJPUS** (log) — σ à 60 pas = **0.04142** · estimateurs croisés : racine-h 0.04343, blocs disjoints 0.03749 (écart relatif 15.9 %) · dérive d'échantillon +0.00789 (+0.19 σ) · 2425 variations chevauchantes, 40 blocs indépendants · 2016-12-09 → 2026-11-23

| kσ | borne basse | borne haute | n | n indép. | p empirique | p gaussienne | emp./gauss. | estimable |
|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| -2.0 | −∞ | -0.0621 | 106 | 2 | 0.0437 | 0.0668 | 0.65 | oui |
| -1.0 | -0.0621 | -0.0311 | 251 | 4 | 0.1035 | 0.1598 | 0.65 | oui |
| -0.5 | -0.0311 | -0.0104 | 390 | 6 | 0.1608 | 0.1747 | 0.92 | oui |
| +0.0 | -0.0104 | +0.0104 | 496 | 8 | 0.2045 | 0.1974 | 1.04 | oui |
| +0.5 | +0.0104 | +0.0311 | 529 | 9 | 0.2181 | 0.1747 | 1.25 | oui |
| +1.0 | +0.0311 | +0.0621 | 469 | 8 | 0.1934 | 0.1598 | 1.21 | oui |
| +2.0 | +0.0621 | +∞ | 184 | 3 | 0.0759 | 0.0668 | 1.14 | oui |

**DEXUSEU** (log) — σ à 60 pas = **0.03449** · estimateurs croisés : racine-h 0.03453, blocs disjoints 0.03243 (écart relatif 6.5 %) · dérive d'échantillon +0.00159 (+0.05 σ) · 2425 variations chevauchantes, 40 blocs indépendants · 2016-12-09 → 2026-11-23

| kσ | borne basse | borne haute | n | n indép. | p empirique | p gaussienne | emp./gauss. | estimable |
|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| -2.0 | −∞ | -0.0517 | 135 | 2 | 0.0557 | 0.0668 | 0.83 | oui |
| -1.0 | -0.0517 | -0.0259 | 318 | 5 | 0.1311 | 0.1598 | 0.82 | oui |
| -0.5 | -0.0259 | -0.0086 | 508 | 8 | 0.2095 | 0.1747 | 1.20 | oui |
| +0.0 | -0.0086 | +0.0086 | 610 | 10 | 0.2515 | 0.1974 | 1.27 | oui |
| +0.5 | +0.0086 | +0.0259 | 326 | 5 | 0.1344 | 0.1747 | 0.77 | oui |
| +1.0 | +0.0259 | +0.0517 | 304 | 5 | 0.1254 | 0.1598 | 0.78 | oui |
| +2.0 | +0.0517 | +∞ | 224 | 4 | 0.0924 | 0.0668 | 1.38 | oui |

**DGS10** (niveau) — σ à 60 pas = **0.42177** · estimateurs croisés : racine-h 0.41582, blocs disjoints 0.39213 (écart relatif 7.6 %) · dérive d'échantillon +0.06381 (+0.15 σ) · 2435 variations chevauchantes, 41 blocs indépendants · 2016-12-09 → 2026-12-03

| kσ | borne basse | borne haute | n | n indép. | p empirique | p gaussienne | emp./gauss. | estimable |
|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| -2.0 | −∞ | -0.6327 | 123 | 2 | 0.0505 | 0.0668 | 0.76 | oui |
| -1.0 | -0.6327 | -0.3163 | 284 | 5 | 0.1166 | 0.1598 | 0.73 | oui |
| -0.5 | -0.3163 | -0.1054 | 371 | 6 | 0.1524 | 0.1747 | 0.87 | oui |
| +0.0 | -0.1054 | +0.1054 | 518 | 9 | 0.2127 | 0.1974 | 1.08 | oui |
| +0.5 | +0.1054 | +0.3163 | 563 | 9 | 0.2312 | 0.1747 | 1.32 | oui |
| +1.0 | +0.3163 | +0.6327 | 375 | 6 | 0.1540 | 0.1598 | 0.96 | oui |
| +2.0 | +0.6327 | +∞ | 201 | 3 | 0.0825 | 0.0668 | 1.24 | oui |

**DGS2** (niveau) — σ à 60 pas = **0.49803** · estimateurs croisés : racine-h 0.42559, blocs disjoints 0.47475 (écart relatif 17.0 %) · dérive d'échantillon +0.08623 (+0.17 σ) · 2435 variations chevauchantes, 41 blocs indépendants · 2016-12-09 → 2026-12-03

| kσ | borne basse | borne haute | n | n indép. | p empirique | p gaussienne | emp./gauss. | estimable |
|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| -2.0 | −∞ | -0.7470 | 115 | 2 | 0.0472 | 0.0668 | 0.71 | oui |
| -1.0 | -0.7470 | -0.3735 | 228 | 4 | 0.0936 | 0.1598 | 0.59 | oui |
| -0.5 | -0.3735 | -0.1245 | 323 | 5 | 0.1326 | 0.1747 | 0.76 | oui |
| +0.0 | -0.1245 | +0.1245 | 734 | 12 | 0.3014 | 0.1974 | 1.53 | oui |
| +0.5 | +0.1245 | +0.3735 | 459 | 8 | 0.1885 | 0.1747 | 1.08 | oui |
| +1.0 | +0.3735 | +0.7470 | 375 | 6 | 0.1540 | 0.1598 | 0.96 | oui |
| +2.0 | +0.7470 | +∞ | 201 | 3 | 0.0825 | 0.0668 | 1.24 | oui |

**DGS30** (niveau) — σ à 60 pas = **0.36374** · estimateurs croisés : racine-h 0.39177, blocs disjoints 0.32502 (écart relatif 20.5 %) · dérive d'échantillon +0.05778 (+0.16 σ) · 2435 variations chevauchantes, 41 blocs indépendants · 2016-12-09 → 2026-12-03

| kσ | borne basse | borne haute | n | n indép. | p empirique | p gaussienne | emp./gauss. | estimable |
|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| -2.0 | −∞ | -0.5456 | 128 | 2 | 0.0526 | 0.0668 | 0.79 | oui |
| -1.0 | -0.5456 | -0.2728 | 276 | 5 | 0.1133 | 0.1598 | 0.71 | oui |
| -0.5 | -0.2728 | -0.0909 | 338 | 6 | 0.1388 | 0.1747 | 0.79 | oui |
| +0.0 | -0.0909 | +0.0909 | 619 | 10 | 0.2542 | 0.1974 | 1.29 | oui |
| +0.5 | +0.0909 | +0.2728 | 481 | 8 | 0.1975 | 0.1747 | 1.13 | oui |
| +1.0 | +0.2728 | +0.5456 | 386 | 6 | 0.1585 | 0.1598 | 0.99 | oui |
| +2.0 | +0.5456 | +∞ | 207 | 3 | 0.0850 | 0.0668 | 1.27 | oui |

**DTWEXBGS** (log) — σ à 60 pas = **0.02586** · estimateurs croisés : racine-h 0.02391, blocs disjoints 0.02460 (écart relatif 8.2 %) · dérive d'échantillon +0.00079 (+0.03 σ) · 2426 variations chevauchantes, 40 blocs indépendants · 2016-12-09 → 2026-11-27

| kσ | borne basse | borne haute | n | n indép. | p empirique | p gaussienne | emp./gauss. | estimable |
|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| -2.0 | −∞ | -0.0388 | 165 | 3 | 0.0680 | 0.0668 | 1.02 | oui |
| -1.0 | -0.0388 | -0.0194 | 382 | 6 | 0.1575 | 0.1598 | 0.99 | oui |
| -0.5 | -0.0194 | -0.0065 | 349 | 6 | 0.1439 | 0.1747 | 0.82 | oui |
| +0.0 | -0.0065 | +0.0065 | 547 | 9 | 0.2255 | 0.1974 | 1.14 | oui |
| +0.5 | +0.0065 | +0.0194 | 473 | 8 | 0.1950 | 0.1747 | 1.12 | oui |
| +1.0 | +0.0194 | +0.0388 | 301 | 5 | 0.1241 | 0.1598 | 0.78 | oui |
| +2.0 | +0.0388 | +∞ | 209 | 3 | 0.0862 | 0.0668 | 1.29 | oui |

**NASDAQ100** (log) — σ à 60 pas = **0.08939** · estimateurs croisés : racine-h 0.11336, blocs disjoints 0.08973 (écart relatif 26.8 %) · dérive d'échantillon +0.04238 (+0.47 σ) · 2450 variations chevauchantes, 41 blocs indépendants · 2016-12-09 → 2026-12-03

| kσ | borne basse | borne haute | n | n indép. | p empirique | p gaussienne | emp./gauss. | estimable |
|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| -2.0 | −∞ | -0.1341 | 107 | 2 | 0.0437 | 0.0668 | 0.65 | oui |
| -1.0 | -0.1341 | -0.0670 | 181 | 3 | 0.0739 | 0.1598 | 0.46 ⚠ | oui |
| -0.5 | -0.0670 | -0.0223 | 195 | 3 | 0.0796 | 0.1747 | 0.46 ⚠ | oui |
| +0.0 | -0.0223 | +0.0223 | 358 | 6 | 0.1461 | 0.1974 | 0.74 | oui |
| +0.5 | +0.0223 | +0.0670 | 598 | 10 | 0.2441 | 0.1747 | 1.40 | oui |
| +1.0 | +0.0670 | +0.1341 | 701 | 12 | 0.2861 | 0.1598 | 1.79 | oui |
| +2.0 | +0.1341 | +∞ | 310 | 5 | 0.1265 | 0.0668 | 1.89 | oui |

**SP500** (log) — σ à 60 pas = **0.06937** · estimateurs croisés : racine-h 0.08948, blocs disjoints 0.07149 (écart relatif 29.0 %) · dérive d'échantillon +0.02924 (+0.42 σ) · 2449 variations chevauchantes, 41 blocs indépendants · 2016-12-09 → 2026-12-03

| kσ | borne basse | borne haute | n | n indép. | p empirique | p gaussienne | emp./gauss. | estimable |
|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| -2.0 | −∞ | -0.1041 | 115 | 2 | 0.0470 | 0.0668 | 0.70 | oui |
| -1.0 | -0.1041 | -0.0520 | 166 | 3 | 0.0678 | 0.1598 | 0.42 ⚠ | oui |
| -0.5 | -0.0520 | -0.0173 | 187 | 3 | 0.0764 | 0.1747 | 0.44 ⚠ | oui |
| +0.0 | -0.0173 | +0.0173 | 302 | 5 | 0.1233 | 0.1974 | 0.62 | oui |
| +0.5 | +0.0173 | +0.0520 | 761 | 13 | 0.3107 | 0.1747 | 1.78 | oui |
| +1.0 | +0.0520 | +0.1041 | 712 | 12 | 0.2907 | 0.1598 | 1.82 | oui |
| +2.0 | +0.1041 | +∞ | 206 | 3 | 0.0841 | 0.0668 | 1.26 | oui |

**VIXCLS** (log) — σ à 60 pas = **0.34756** · estimateurs croisés : racine-h 0.62293, blocs disjoints 0.31062 (écart relatif 100.5 %) · dérive d'échantillon +0.01121 (+0.03 σ) · 2483 variations chevauchantes, 41 blocs indépendants · 2016-12-09 → 2026-12-03

| kσ | borne basse | borne haute | n | n indép. | p empirique | p gaussienne | emp./gauss. | estimable |
|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| -2.0 | −∞ | -0.5213 | 73 | 1 | 0.0294 | 0.0668 | 0.44 ⚠ | oui |
| -1.0 | -0.5213 | -0.2607 | 373 | 6 | 0.1502 | 0.1598 | 0.94 | oui |
| -0.5 | -0.2607 | -0.0869 | 596 | 10 | 0.2400 | 0.1747 | 1.37 | oui |
| +0.0 | -0.0869 | +0.0869 | 615 | 10 | 0.2477 | 0.1974 | 1.25 | oui |
| +0.5 | +0.0869 | +0.2607 | 385 | 6 | 0.1551 | 0.1747 | 0.89 | oui |
| +1.0 | +0.2607 | +0.5213 | 257 | 4 | 0.1035 | 0.1598 | 0.65 | oui |
| +2.0 | +0.5213 | +∞ | 184 | 3 | 0.0741 | 0.0668 | 1.11 | oui |

---

## 6. TEST D'ASYMÉTRIE — DÉFINITION UNIQUE (R-030), L'ESPÉRANCE DÉCIDE

> Test d'admission : **espérance calculée sur la grille symétrique complète, les deux queues incluses**. Le rapport gain maximal / perte maximale est publié **pour information** et ne peut fonder aucune admission seul (T-001, faute E-018). Le rapport gain maximal / perte du scénario central est **interdit**. Une seule formulation, appliquée à tous les candidats, position détenue comprise.

| candidat | verdict | espérance % NAV | sans dérive | 1re moitié | 2e moitié | gain max | perte max | ratio (info) | critères échoués |
|---|:---:|---:|---:|---:|---:|---:|---:|---:|---|
| M005-DCOILBRENTEU-HAUSSE-ALIGNE | REFUSEE | +0.270 | +0.130 | +0.251 | +0.207 | +5.09 | -3.21 | 1.58:1 | 16_arete_conditionnelle_mesuree |
| M005-DCOILBRENTEU-HAUSSE-CONTRARIEN | REFUSEE | +0.270 | +0.130 | +0.251 | +0.207 | +5.09 | -3.21 | 1.58:1 | 16_arete_conditionnelle_mesuree |
| M005-DCOILBRENTEU-BAISSE-ALIGNE | REFUSEE | -0.270 | -0.130 | -0.251 | -0.207 | +3.21 | -5.09 | 0.63:1 | 11_invalidation_non_deja_survenue, 12_esperance_positive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DCOILBRENTEU-BAISSE-CONTRARIEN | REFUSEE | -0.270 | -0.130 | -0.251 | -0.207 | +3.21 | -5.09 | 0.63:1 | 11_invalidation_non_deja_survenue, 12_esperance_positive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DCOILWTICO-HAUSSE-ALIGNE | REFUSEE | n/d | n/d | n/d | n/d | n/d | n/d | n/d | 5_bandes_estimables, 12_esperance_positive, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DCOILWTICO-HAUSSE-CONTRARIEN | REFUSEE | n/d | n/d | n/d | n/d | n/d | n/d | n/d | 5_bandes_estimables, 12_esperance_positive, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DCOILWTICO-BAISSE-ALIGNE | REFUSEE | n/d | n/d | n/d | n/d | n/d | n/d | n/d | 5_bandes_estimables, 11_invalidation_non_deja_survenue, 12_esperance_positive, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DCOILWTICO-BAISSE-CONTRARIEN | REFUSEE | n/d | n/d | n/d | n/d | n/d | n/d | n/d | 5_bandes_estimables, 11_invalidation_non_deja_survenue, 12_esperance_positive, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DEXJPUS-HAUSSE-ALIGNE | REFUSEE | -0.007 | -0.067 | -0.079 | +0.035 | +0.62 | -0.71 | 0.87:1 | 8_confirmations_independantes, 9_test_execute_et_vrai, 10_invalidation_fait_date, 11_invalidation_non_deja_survenue, 12_esperance_positive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DEXJPUS-HAUSSE-CONTRARIEN | REFUSEE | -0.007 | -0.067 | -0.079 | +0.035 | +0.62 | -0.71 | 0.87:1 | 10_invalidation_fait_date, 11_invalidation_non_deja_survenue, 12_esperance_positive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DEXJPUS-BAISSE-ALIGNE | REFUSEE | +0.007 | +0.067 | +0.079 | -0.035 | +0.71 | -0.62 | 1.15:1 | 10_invalidation_fait_date, 11_invalidation_non_deja_survenue, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DEXJPUS-BAISSE-CONTRARIEN | REFUSEE | +0.007 | +0.067 | +0.079 | -0.035 | +0.71 | -0.62 | 1.15:1 | 8_confirmations_independantes, 9_test_execute_et_vrai, 10_invalidation_fait_date, 11_invalidation_non_deja_survenue, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DEXUSEU-HAUSSE-ALIGNE | REFUSEE | -0.061 | -0.075 | -0.032 | -0.075 | +0.50 | -0.61 | 0.82:1 | 10_invalidation_fait_date, 11_invalidation_non_deja_survenue, 12_esperance_positive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DEXUSEU-HAUSSE-CONTRARIEN | REFUSEE | -0.061 | -0.075 | -0.032 | -0.075 | +0.50 | -0.61 | 0.82:1 | 8_confirmations_independantes, 9_test_execute_et_vrai, 10_invalidation_fait_date, 11_invalidation_non_deja_survenue, 12_esperance_positive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DEXUSEU-BAISSE-ALIGNE | REFUSEE | +0.061 | +0.075 | +0.032 | +0.075 | +0.61 | -0.50 | 1.22:1 | 8_confirmations_independantes, 9_test_execute_et_vrai, 10_invalidation_fait_date, 11_invalidation_non_deja_survenue, 16_arete_conditionnelle_mesuree |
| M005-DEXUSEU-BAISSE-CONTRARIEN | REFUSEE | +0.061 | +0.075 | +0.032 | +0.075 | +0.61 | -0.50 | 1.22:1 | 10_invalidation_fait_date, 11_invalidation_non_deja_survenue, 16_arete_conditionnelle_mesuree |
| M005-DGS10-HAUSSE-ALIGNE | REFUSEE | +0.010 | -0.025 | -0.052 | +0.060 | +0.48 | -0.57 | 0.85:1 | 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DGS10-HAUSSE-CONTRARIEN | REFUSEE | +0.010 | -0.025 | -0.052 | +0.060 | +0.48 | -0.57 | 0.85:1 | 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DGS10-BAISSE-ALIGNE | REFUSEE | -0.010 | +0.025 | +0.052 | -0.060 | +0.57 | -0.48 | 1.18:1 | 11_invalidation_non_deja_survenue, 12_esperance_positive, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DGS10-BAISSE-CONTRARIEN | REFUSEE | -0.010 | +0.025 | +0.052 | -0.060 | +0.57 | -0.48 | 1.18:1 | 11_invalidation_non_deja_survenue, 12_esperance_positive, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DGS2-HAUSSE-ALIGNE | REFUSEE | -0.007 | -0.018 | -0.024 | +0.003 | +0.13 | -0.17 | 0.76:1 | 12_esperance_positive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DGS2-HAUSSE-CONTRARIEN | REFUSEE | -0.007 | -0.018 | -0.024 | +0.003 | +0.13 | -0.17 | 0.76:1 | 12_esperance_positive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DGS2-BAISSE-ALIGNE | REFUSEE | +0.007 | +0.018 | +0.024 | -0.003 | +0.17 | -0.13 | 1.31:1 | 11_invalidation_non_deja_survenue, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DGS2-BAISSE-CONTRARIEN | REFUSEE | +0.007 | +0.018 | +0.024 | -0.003 | +0.17 | -0.13 | 1.31:1 | 11_invalidation_non_deja_survenue, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DGS30-HAUSSE-ALIGNE | REFUSEE | +0.015 | -0.041 | -0.105 | +0.127 | +0.76 | -0.96 | 0.79:1 | 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DGS30-HAUSSE-CONTRARIEN | REFUSEE | +0.015 | -0.041 | -0.105 | +0.127 | +0.76 | -0.96 | 0.79:1 | 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DGS30-BAISSE-ALIGNE | REFUSEE | -0.015 | +0.041 | +0.105 | -0.127 | +0.96 | -0.76 | 1.26:1 | 11_invalidation_non_deja_survenue, 12_esperance_positive, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DGS30-BAISSE-CONTRARIEN | REFUSEE | -0.015 | +0.041 | +0.105 | -0.127 | +0.96 | -0.76 | 1.26:1 | 11_invalidation_non_deja_survenue, 12_esperance_positive, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DTWEXBGS-HAUSSE-ALIGNE | REFUSEE | -0.066 | -0.072 | -0.084 | -0.050 | +0.35 | -0.48 | 0.73:1 | 8_confirmations_independantes, 9_test_execute_et_vrai, 10_invalidation_fait_date, 11_invalidation_non_deja_survenue, 12_esperance_positive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DTWEXBGS-HAUSSE-CONTRARIEN | REFUSEE | -0.066 | -0.072 | -0.084 | -0.050 | +0.35 | -0.48 | 0.73:1 | 10_invalidation_fait_date, 11_invalidation_non_deja_survenue, 12_esperance_positive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DTWEXBGS-BAISSE-ALIGNE | REFUSEE | +0.066 | +0.072 | +0.084 | +0.050 | +0.48 | -0.35 | 1.36:1 | 10_invalidation_fait_date, 11_invalidation_non_deja_survenue, 16_arete_conditionnelle_mesuree |
| M005-DTWEXBGS-BAISSE-CONTRARIEN | REFUSEE | +0.066 | +0.072 | +0.084 | +0.050 | +0.48 | -0.35 | 1.36:1 | 8_confirmations_independantes, 9_test_execute_et_vrai, 10_invalidation_fait_date, 11_invalidation_non_deja_survenue, 16_arete_conditionnelle_mesuree |
| M005-NASDAQ100-HAUSSE-ALIGNE | REFUSEE | +0.292 | -0.035 | +0.447 | +0.199 | +1.49 | -1.38 | 1.08:1 | 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree |
| M005-NASDAQ100-HAUSSE-CONTRARIEN | REFUSEE | +0.292 | -0.035 | +0.447 | +0.199 | +1.49 | -1.38 | 1.08:1 | 8_confirmations_independantes, 9_test_execute_et_vrai, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree |
| M005-NASDAQ100-BAISSE-ALIGNE | REFUSEE | -0.292 | +0.035 | -0.447 | -0.199 | +1.38 | -1.49 | 0.93:1 | 8_confirmations_independantes, 9_test_execute_et_vrai, 11_invalidation_non_deja_survenue, 12_esperance_positive, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-NASDAQ100-BAISSE-CONTRARIEN | REFUSEE | -0.292 | +0.035 | -0.447 | -0.199 | +1.38 | -1.49 | 0.93:1 | 11_invalidation_non_deja_survenue, 12_esperance_positive, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-SP500-HAUSSE-ALIGNE | REFUSEE | +0.175 | -0.043 | +0.206 | +0.157 | +1.12 | -1.11 | 1.01:1 | 8_confirmations_independantes, 9_test_execute_et_vrai, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree |
| M005-SP500-HAUSSE-CONTRARIEN | REFUSEE | +0.175 | -0.043 | +0.206 | +0.157 | +1.12 | -1.11 | 1.01:1 | 8_confirmations_independantes, 9_test_execute_et_vrai, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree |
| M005-SP500-BAISSE-ALIGNE | REFUSEE | -0.175 | +0.043 | -0.206 | -0.157 | +1.11 | -1.12 | 0.99:1 | 8_confirmations_independantes, 9_test_execute_et_vrai, 11_invalidation_non_deja_survenue, 12_esperance_positive, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-SP500-BAISSE-CONTRARIEN | REFUSEE | -0.175 | +0.043 | -0.206 | -0.157 | +1.11 | -1.12 | 0.99:1 | 8_confirmations_independantes, 9_test_execute_et_vrai, 11_invalidation_non_deja_survenue, 12_esperance_positive, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |

**Décompte des échecs par critère** (un candidat peut échouer sur plusieurs) :

| critère | candidats en échec |
|---|---:|
| 1_series_presentes | 0 |
| 2_domaine_ouvert | 0 |
| 3_instrument_calculable | 0 |
| 4_profondeur_suffisante | 0 |
| 5_bandes_estimables | 4 |
| 6_couples_complets | 0 |
| 7_lecture_conforme_table | 0 |
| 8_confirmations_independantes | 12 |
| 9_test_execute_et_vrai | 12 |
| 10_invalidation_fait_date | 12 |
| 11_invalidation_non_deja_survenue | 26 |
| 12_esperance_positive | 22 |
| 13_esperance_non_portee_par_derive | 20 |
| 14_esperance_stable_dans_le_temps | 30 |
| 16_arete_conditionnelle_mesuree | 40 |
| 15_enonce_sans_affirmation_politique_non_etayee | 0 |

**Critères MORTS par construction** — un critère qu'aucune donnée ne peut franchir n'est pas un critère exigeant, c'est un critère éteint. « Aucune thèse ne passe parce qu'aucune n'est bonne » et « aucune thèse ne passe parce qu'un critère est mort » ne se pilotent pas pareil.

| critère | candidats concernés | motif |
|---|---:|---|
| 10_invalidation_fait_date | 12 | aucune série à publication mensuelle datée dans le dossier déclaré de l'instrument : le critère ne peut pas être franchi, quelle que soit la donnée |
| 5_bandes_estimables | 4 | série non scénarisable : voir le motif de distribution |

**Séries NON SCÉNARISABLES** (aucune grille ne peut leur être appliquée) :

- `DCOILWTICO` : convention log inapplicable : 1 observation(s) non strictement positive(s), minimum -36.98 le 2020-04-20. Le prix a été négatif : aucun log-rendement n'existe. La série est déclarée NON SCÉNARISABLE plutôt que corrigée en silence.

---

## 7. DÉCLENCHEURS

Aucun déclencheur pré-engagé n'est émis. Un déclencheur est une position différée : il exige les trois contrôles du §5 de la doctrine, dont la **fréquence historique de franchissement**. Le moteur publie cette fréquence pour tout seuil qu'il émet (§8 ci-dessous) et n'en engage aucun tant qu'aucune thèse n'est transmise.

---

## 8. PROBABILITÉS ASSIGNÉES — CALCULÉES (R-031), JAMAIS ESTIMÉES À VUE

Aucune prédiction émise ce cycle : aucune thèse n'a été transmise. Une prédiction émise sans thèse serait une inscription décorative au registre (interdit n° 3 du §7 de la doctrine).

**État du registre de calibration** — 0 lignes · 0 résolues mécaniquement · 0 ouvertes · 0 non résolubles mécaniquement (—).

**Score de Brier : non calculable.** aucune prédiction résolue mécaniquement à ce jour : le score de Brier n'est pas calculable et n'est pas remplacé par une approximation. Une section qui prédit sans jamais mesurer ses prédictions n'apprend rien — et ce moteur publie l'écart plutôt que de le combler.

---

## 9. CE QUI INVALIDERAIT CE BRIEF — ÉCRIT AVANT LES FAITS

1. **La grille.** Toute exécution ultérieure dont l'empreinte de grille diffère de `6aaeb3863c875923…` invalide toute comparaison avec ce brief.
2. **Les identités comptables.** Si un résidu dépasse la tolérance 0.02, la structure de redondance publiée au §4 est fausse et le décompte des confirmations indépendantes avec elle.
3. **Les bandes.** Toute bande retombant sous 20 observations rend l'espérance correspondante non estimable.
4. **Les invalidations de thèse** figurent dans chaque fiche du §6 : publication mensuelle datée, testée par le code.
5. **La stabilité temporelle.** Une thèse dont l'espérance cesse d'être positive sur l'une des deux moitiés de l'échantillon est retirée à l'exécution suivante, sans décision d'agent.

---

## 10. SOURCES, RÉSERVES DE QUALITÉ, ET CE QUE CE MOTEUR NE FAIT PAS

**Source unique : dépôt Apollon `data/history/*.csv`, 26 séries FRED.** Aucune valeur n'a d'autre origine. Portée temporelle complète publiée série par série au §3 (E-004).

- `BAMLC0A0CM` : percentile REFUSÉ sur 5 ans — profondeur réelle 782 obs / 2.99 ans (début 2023-12-08). R-011 : un percentile calculé sur une série tronquée est sans valeur.
- `BAMLH0A0HYM2` : percentile REFUSÉ sur 5 ans — profondeur réelle 783 obs / 2.99 ans (début 2023-12-08). R-011 : un percentile calculé sur une série tronquée est sans valeur.
- `BAMLH0A0HYM2` : instrument NON ADMISSIBLE — P&L non calculable depuis le dépôt : l'OAS est un spread, et le dépôt ne contient pas le rendement de l'indice, donc pas la duration de spread. Aucune valeur ne peut être produite sans un chiffre extérieur aux données (E-002).
- `BAMLC0A0CM` : instrument NON ADMISSIBLE — P&L non calculable depuis le dépôt : l'OAS est un spread, et le dépôt ne contient pas le rendement de l'indice, donc pas la duration de spread. Aucune valeur ne peut être produite sans un chiffre extérieur aux données (E-002).
- Retards sur la date d'arrêté unique (E-014) : DCOILBRENTEU 2 séance(s), DCOILWTICO 2 séance(s), DEXJPUS 8 séance(s), DEXUSEU 8 séance(s), DTWEXBGS 4 séance(s)

**Vérification tierce (R-032) : NON SATISFAITE pour ce brief.** Le moteur ne dispose d'aucune source extérieure au dépôt. Trois estimateurs **internes** de σ sont publiés côte à côte au §5 ; ce sont des contrôles de cohérence interne, **pas** une vérification tierce, et ils ne sont pas présentés comme telle.

**Ce que ce moteur ne peut pas faire.** Il ne prouve aucune capacité prédictive : la règle de confirmation est une règle de percentile, déclarée et symétrique, pas un modèle validé hors échantillon. Il ne corrige pas la multiplicité : 40 candidats sont évalués et aucune pénalité de sélection n'est appliquée à l'espérance — c'est une limite déclarée, pas un oubli. Il ne voit ni les événements politiques, ni les décisions de banques centrales : le dépôt ne contient que des séries FRED, et toute affirmation de politique monétaire non adossée à `DFF` est refusée (critère 15, faute E-006).

---

*Fin du brief 005. Produit mécaniquement. Ne constitue pas un conseil en investissement.*