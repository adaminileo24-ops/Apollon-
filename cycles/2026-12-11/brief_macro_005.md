# BRIEF MACRO n° 005 — arrêté au 2026-12-09

*Produit par `apollon_macro.py` le 2026-12-11T09:52:54+00:00. Aucune valeur de ce document n'est saisie à la main : chacune porte sa série, sa date et sa profondeur. Bloc à copier tel quel.*

**Grille de scénarios (R-029, §11), déclarée avant toute lecture de données et empreintée :** `[-2.0, -1.0, -0.5, 0.0, 0.5, 1.0, 2.0]` · empreinte SHA-256 `6aaeb3863c875923…` · symétrique : True · horizon 60 séances (3 mois pour les séries mensuelles).

---

## 1. CONCLUSION, ÉNONCÉE D'ABORD

**40 candidats déclarés d'avance (10 instruments × 2 directions × 2 règles de confirmation). 40 évalués. 0 thèse(s) survivent aux quinze critères.**

**Abstention. Aucune thèse ne survit.** Ce n'est pas un silence : c'est un résultat, produit par le même portier que celui qui aurait admis une thèse. Le détail des échecs, critère par critère, figure au §6. La Section Macro ne transmet rien à la Section Risque ce cycle.

**Position détenue (contrôle 9, E-020) — 100 % cash, testée sur la même grille.** Espérance excédentaire du cash : +0.000 % de NAV. Référence 60/40 : +1.242 % (hors dérive : -0.213 %). **Écart du cash contre la référence : -1.242 % de NAV** sur 60 séances.

---

## 2. CE QUI A CHANGÉ — MÉCANISME, PAS CONTENU

Fait, étiqueté : les briefs 001 à 004 étaient rédigés par un agent. Celui-ci est produit par un moteur. Le paramètre libre de la Section Macro — la grille de scénarios — n'est plus accessible à l'agent : il est déclaré en tête de fichier, symétrique par construction, et son empreinte SHA-256 est vérifiée avant chaque usage. Sur le brief 004, ce paramètre avait porté le ratio annoncé de 1,29:1 à 3,0:1.

---

## 3. M1 · M2 · M3 · M4 — ÉTAT DES SÉRIES (FAIT)

Toutes les valeurs sont des FAITS lus dans le dépôt. Le retard est compté en séances ouvrées depuis la date d'arrêté unique. Les couples obligatoires sont vérifiés par le rendu : ce bloc ne peut pas être émis si un membre d'un couple manque.

| série | rôle déclaré | valeur | date | retard | n obs | profondeur | pct 1 an | pct 5 ans | pct complet |
|---|---|---:|---|---:|---:|---:|---:|---:|---:|
| BAMLC0A0CM | risque_credit_ig | 0.95 | 2026-12-09 | 0 | 785 | 3.00 ans | 96.8 | REFUSÉ (insuffisante, -38 %) | 80.9 |
| BAMLH0A0HYM2 | risque_credit_hy | 3.65 | 2026-12-09 | 0 | 786 | 3.00 ans | 98.0 | REFUSÉ (insuffisante, -38 %) | 95.4 |
| CPIAUCSL | inflation_globale | 337.2 | 2026-11-01 | 38 | 119 | 9.92 ans | 91.7 | 98.3 | 99.2 |
| CPILFESL | inflation_sous_jacente | 340.7 | 2026-11-01 | 38 | 119 | 9.92 ans | 100.0 | 100.0 | 100.0 |
| DCOILBRENTEU | prix_energie | 101.4 | 2026-12-08 | 1 | 2533 | 9.98 ans | 62.7 | 83.8 | 91.9 |
| DCOILWTICO | prix_energie_wti | 84.21 | 2026-12-08 | 1 | 2497 | 9.98 ans | 40.1 | 67.9 | 83.7 |
| DEXJPUS | devise_usdjpy | 160.6 | 2026-12-04 | 3 | 2491 | 9.97 ans | 88.1 | 96.8 | 98.4 |
| DEXUSEU | devise_eurusd | 1.084 | 2026-12-04 | 3 | 2491 | 9.97 ans | 1.2 | 39.1 | 24.2 |
| DFF | politique_monetaire | 3.89 | 2026-12-09 | 0 | 3649 | 9.99 ans | 100.0 | 32.2 | 71.2 |
| DFII10 | taux_reel_10a | 2.81 | 2026-12-09 | 0 | 2497 | 9.99 ans | 89.7 | 97.9 | 99.0 |
| DGS10 | taux_nominal_10a | 4.92 | 2026-12-09 | 0 | 2497 | 9.99 ans | 79.4 | 95.6 | 97.8 |
| DGS2 | taux_nominal_2a | 4.78 | 2026-12-09 | 0 | 2497 | 9.99 ans | 90.1 | 86.7 | 93.3 |
| DGS30 | taux_nominal_30a | 5.31 | 2026-12-09 | 0 | 2497 | 9.99 ans | 82.5 | 96.5 | 98.2 |
| DTWEXBGS | dollar_large | 124.6 | 2026-12-04 | 3 | 2489 | 9.97 ans | 99.6 | 87.5 | 93.5 |
| INDPRO | activite_industrielle | 102.2 | 2026-10-01 | 69 | 119 | 9.83 ans | 91.7 | 98.3 | 94.1 |
| NASDAQ100 | prix_actions_tech | 2.685e+04 | 2026-12-09 | 0 | 2512 | 9.99 ans | 40.5 | 88.1 | 94.0 |
| OVXCLS | volatilite_implicite_petrole | 37.04 | 2026-12-09 | 0 | 2513 | 9.99 ans | 9.1 | 42.1 | 54.4 |
| PAYEMS | emploi | 1.592e+05 | 2026-11-01 | 38 | 120 | 9.92 ans | 91.7 | 98.3 | 99.2 |
| SP500 | prix_actions | 7258 | 2026-12-09 | 0 | 2511 | 9.99 ans | 42.9 | 88.6 | 94.3 |
| T10Y2Y | pente_courbe | 0.14 | 2026-12-09 | 0 | 2497 | 9.99 ans | 0.4 | 49.2 | 27.6 |
| T10YIE | point_mort_10a | 2.11 | 2026-12-09 | 0 | 2497 | 9.99 ans | 0.8 | 2.0 | 38.5 |
| T5YIFR | point_mort_5a5a | 2.08 | 2026-12-09 | 0 | 2497 | 9.99 ans | 2.0 | 3.4 | 31.8 |
| UNRATE | chomage | 4 | 2026-11-01 | 38 | 119 | 9.92 ans | 8.3 | 53.3 | 47.9 |
| VIXCLS | volatilite_implicite | 20.73 | 2026-12-09 | 0 | 2545 | 9.99 ans | 79.8 | 70.6 | 71.4 |
| VXDCLS | volatilite_implicite_dow | 16.79 | 2026-12-09 | 0 | 2514 | 9.99 ans | 65.9 | 57.1 | 56.9 |
| VXVCLS | volatilite_implicite_3m | 22.08 | 2026-12-09 | 0 | 2511 | 9.99 ans | 81.3 | 68.0 | 69.7 |

**Couples obligatoires contrôlés :** CPIAUCSL/CPILFESL, DGS10/DFII10, DGS10/T10YIE, BAMLH0A0HYM2/BAMLC0A0CM, UNRATE/PAYEMS, VIXCLS/SP500 — 0 manquement(s).

**Inflation en trois chiffres (contrôle 2, E-005).** Global +3.73 % sur un an (CPIAUCSL, 2026-11-01) · sous-jacent +2.93 % (CPILFESL) · **écart hors sous-jacent +81 pb**. Contribution énergie NON publiée : `CPIENGSL` est absente du dépôt. Lacune nommée avec le code FRED qui la comble (R-028) ; elle n'est pas présentée comme une limite de méthode. L'écart ci-dessus est l'écart global/sous-jacent, pas la contribution énergie.

---

## 4. IDENTITÉS COMPTABLES ET REDONDANCES (vérifiées numériquement)

| identité | vérifiable | n dates | résidu absolu max | tolérance | vérifiée |
|---|:---:|---:|---:|---:|:---:|
| T10YIE = DGS10 - DFII10 | oui | 2497 | 0.0000 | 0.02 | OUI |
| T10Y2Y = DGS10 - DGS2 | oui | 2497 | 0.0000 | 0.02 | OUI |

**Redondances détectées (11) — deux séries liées ne comptent jamais pour deux confirmations indépendantes :**

- identité comptable : T10YIE = DGS10 - DFII10 — T10YIE, DGS10, DFII10 (résidu max 0.0000)
- identité comptable : T10Y2Y = DGS10 - DGS2 — T10Y2Y, DGS10, DGS2 (résidu max 0.0000)
- corrélation des variations à 60 séances : BAMLC0A0CM / BAMLH0A0HYM2 = +0.937 sur 725 points (seuil 0.9)
- corrélation des variations à 60 séances : DGS10 / DGS30 = +0.966 sur 2437 points (seuil 0.9)
- corrélation des variations à 60 séances : INDPRO / PAYEMS = +0.916 sur 116 points (seuil 0.9)
- corrélation des variations à 60 séances : INDPRO / UNRATE = -0.920 sur 115 points (seuil 0.9)
- corrélation des variations à 60 séances : NASDAQ100 / SP500 = +0.904 sur 2451 points (seuil 0.9)
- corrélation des variations à 60 séances : PAYEMS / UNRATE = -0.983 sur 116 points (seuil 0.9)
- corrélation des variations à 60 séances : VIXCLS / VXDCLS = +0.929 sur 2451 points (seuil 0.9)
- corrélation des variations à 60 séances : VIXCLS / VXVCLS = +0.958 sur 2451 points (seuil 0.9)
- corrélation des variations à 60 séances : VXDCLS / VXVCLS = +0.933 sur 2451 points (seuil 0.9)

---

## 5. GRILLE, σ MESURÉ, ET DOUBLE CONFRONTATION DES PROBABILITÉS

σ est **mesuré** sur chaque série, jamais choisi. Les probabilités sont les **fréquences historiques** dans chaque bande, jamais un jugement. L'effectif de chaque bande est publié ; sous 20 observations la bande est déclarée NON ESTIMABLE. La colonne « emp./gauss. » est la double confrontation exigée par §11.5 : tout écart supérieur à un facteur 2 est déclaré (⚠).

**BAMLH0A0HYM2** (niveau) — σ à 60 pas = **0.46616** · estimateurs croisés : racine-h 0.54357, blocs disjoints 0.55464 (écart relatif 19.0 %) · dérive d'échantillon -0.01395 (-0.03 σ) · 726 variations chevauchantes, 12 blocs indépendants · 2023-12-11 → 2026-12-09

| kσ | borne basse | borne haute | n | n indép. | p empirique | p gaussienne | emp./gauss. | estimable |
|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| -2.0 | −∞ | -0.6992 | 34 | 1 | 0.0468 | 0.0668 | 0.70 | oui |
| -1.0 | -0.6992 | -0.3496 | 89 | 1 | 0.1226 | 0.1598 | 0.77 | oui |
| -0.5 | -0.3496 | -0.1165 | 194 | 3 | 0.2672 | 0.1747 | 1.53 | oui |
| +0.0 | -0.1165 | +0.1165 | 195 | 3 | 0.2686 | 0.1974 | 1.36 | oui |
| +0.5 | +0.1165 | +0.3496 | 83 | 1 | 0.1143 | 0.1747 | 0.65 | oui |
| +1.0 | +0.3496 | +0.6992 | 81 | 1 | 0.1116 | 0.1598 | 0.70 | oui |
| +2.0 | +0.6992 | +∞ | 50 | 1 | 0.0689 | 0.0668 | 1.03 | oui |

**DCOILBRENTEU** (log) — σ à 60 pas = **0.24906** · estimateurs croisés : racine-h 0.25158, blocs disjoints 0.31970 (écart relatif 28.4 %) · dérive d'échantillon +0.01699 (+0.07 σ) · 2473 variations chevauchantes, 41 blocs indépendants · 2016-12-13 → 2026-12-08

| kσ | borne basse | borne haute | n | n indép. | p empirique | p gaussienne | emp./gauss. | estimable |
|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| -2.0 | −∞ | -0.3736 | 83 | 1 | 0.0336 | 0.0668 | 0.50 | oui |
| -1.0 | -0.3736 | -0.1868 | 159 | 3 | 0.0643 | 0.1598 | 0.40 ⚠ | oui |
| -0.5 | -0.1868 | -0.0623 | 499 | 8 | 0.2018 | 0.1747 | 1.16 | oui |
| +0.0 | -0.0623 | +0.0623 | 784 | 13 | 0.3170 | 0.1974 | 1.61 | oui |
| +0.5 | +0.0623 | +0.1868 | 589 | 10 | 0.2382 | 0.1747 | 1.36 | oui |
| +1.0 | +0.1868 | +0.3736 | 216 | 4 | 0.0873 | 0.1598 | 0.55 | oui |
| +2.0 | +0.3736 | +∞ | 143 | 2 | 0.0578 | 0.0668 | 0.87 | oui |

**DCOILWTICO** — non scénarisable : convention log inapplicable : 1 observation(s) non strictement positive(s), minimum -36.98 le 2020-04-20. Le prix a été négatif : aucun log-rendement n'existe. La série est déclarée NON SCÉNARISABLE plutôt que corrigée en silence.

**DEXJPUS** (log) — σ à 60 pas = **0.04138** · estimateurs croisés : racine-h 0.04340, blocs disjoints 0.03674 (écart relatif 18.1 %) · dérive d'échantillon +0.00792 (+0.19 σ) · 2431 variations chevauchantes, 41 blocs indépendants · 2016-12-13 → 2026-12-04

| kσ | borne basse | borne haute | n | n indép. | p empirique | p gaussienne | emp./gauss. | estimable |
|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| -2.0 | −∞ | -0.0621 | 108 | 2 | 0.0444 | 0.0668 | 0.66 | oui |
| -1.0 | -0.0621 | -0.0310 | 249 | 4 | 0.1024 | 0.1598 | 0.64 | oui |
| -0.5 | -0.0310 | -0.0103 | 390 | 6 | 0.1604 | 0.1747 | 0.92 | oui |
| +0.0 | -0.0103 | +0.0103 | 498 | 8 | 0.2049 | 0.1974 | 1.04 | oui |
| +0.5 | +0.0103 | +0.0310 | 531 | 9 | 0.2184 | 0.1747 | 1.25 | oui |
| +1.0 | +0.0310 | +0.0621 | 471 | 8 | 0.1937 | 0.1598 | 1.21 | oui |
| +2.0 | +0.0621 | +∞ | 184 | 3 | 0.0757 | 0.0668 | 1.13 | oui |

**DEXUSEU** (log) — σ à 60 pas = **0.03466** · estimateurs croisés : racine-h 0.03451, blocs disjoints 0.03238 (écart relatif 7.0 %) · dérive d'échantillon +0.00137 (+0.04 σ) · 2431 variations chevauchantes, 41 blocs indépendants · 2016-12-13 → 2026-12-04

| kσ | borne basse | borne haute | n | n indép. | p empirique | p gaussienne | emp./gauss. | estimable |
|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| -2.0 | −∞ | -0.0520 | 142 | 2 | 0.0584 | 0.0668 | 0.87 | oui |
| -1.0 | -0.0520 | -0.0260 | 317 | 5 | 0.1304 | 0.1598 | 0.82 | oui |
| -0.5 | -0.0260 | -0.0087 | 508 | 8 | 0.2090 | 0.1747 | 1.20 | oui |
| +0.0 | -0.0087 | +0.0087 | 611 | 10 | 0.2513 | 0.1974 | 1.27 | oui |
| +0.5 | +0.0087 | +0.0260 | 328 | 5 | 0.1349 | 0.1747 | 0.77 | oui |
| +1.0 | +0.0260 | +0.0520 | 305 | 5 | 0.1255 | 0.1598 | 0.79 | oui |
| +2.0 | +0.0520 | +∞ | 220 | 4 | 0.0905 | 0.0668 | 1.35 | oui |

**DGS10** (niveau) — σ à 60 pas = **0.42162** · estimateurs croisés : racine-h 0.41603, blocs disjoints 0.38157 (écart relatif 10.5 %) · dérive d'échantillon +0.06384 (+0.15 σ) · 2437 variations chevauchantes, 41 blocs indépendants · 2016-12-13 → 2026-12-09

| kσ | borne basse | borne haute | n | n indép. | p empirique | p gaussienne | emp./gauss. | estimable |
|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| -2.0 | −∞ | -0.6324 | 123 | 2 | 0.0505 | 0.0668 | 0.76 | oui |
| -1.0 | -0.6324 | -0.3162 | 284 | 5 | 0.1165 | 0.1598 | 0.73 | oui |
| -0.5 | -0.3162 | -0.1054 | 371 | 6 | 0.1522 | 0.1747 | 0.87 | oui |
| +0.0 | -0.1054 | +0.1054 | 519 | 9 | 0.2130 | 0.1974 | 1.08 | oui |
| +0.5 | +0.1054 | +0.3162 | 564 | 9 | 0.2314 | 0.1747 | 1.32 | oui |
| +1.0 | +0.3162 | +0.6324 | 375 | 6 | 0.1539 | 0.1598 | 0.96 | oui |
| +2.0 | +0.6324 | +∞ | 201 | 3 | 0.0825 | 0.0668 | 1.23 | oui |

**DGS2** (niveau) — σ à 60 pas = **0.49790** · estimateurs croisés : racine-h 0.42568, blocs disjoints 0.45062 (écart relatif 17.0 %) · dérive d'échantillon +0.08647 (+0.17 σ) · 2437 variations chevauchantes, 41 blocs indépendants · 2016-12-13 → 2026-12-09

| kσ | borne basse | borne haute | n | n indép. | p empirique | p gaussienne | emp./gauss. | estimable |
|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| -2.0 | −∞ | -0.7468 | 115 | 2 | 0.0472 | 0.0668 | 0.71 | oui |
| -1.0 | -0.7468 | -0.3734 | 228 | 4 | 0.0936 | 0.1598 | 0.59 | oui |
| -0.5 | -0.3734 | -0.1245 | 323 | 5 | 0.1325 | 0.1747 | 0.76 | oui |
| +0.0 | -0.1245 | +0.1245 | 734 | 12 | 0.3012 | 0.1974 | 1.53 | oui |
| +0.5 | +0.1245 | +0.3734 | 460 | 8 | 0.1888 | 0.1747 | 1.08 | oui |
| +1.0 | +0.3734 | +0.7468 | 376 | 6 | 0.1543 | 0.1598 | 0.97 | oui |
| +2.0 | +0.7468 | +∞ | 201 | 3 | 0.0825 | 0.0668 | 1.23 | oui |

**DGS30** (niveau) — σ à 60 pas = **0.36359** · estimateurs croisés : racine-h 0.39183, blocs disjoints 0.32591 (écart relatif 20.2 %) · dérive d'échantillon +0.05779 (+0.16 σ) · 2437 variations chevauchantes, 41 blocs indépendants · 2016-12-13 → 2026-12-09

| kσ | borne basse | borne haute | n | n indép. | p empirique | p gaussienne | emp./gauss. | estimable |
|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| -2.0 | −∞ | -0.5454 | 128 | 2 | 0.0525 | 0.0668 | 0.79 | oui |
| -1.0 | -0.5454 | -0.2727 | 276 | 5 | 0.1133 | 0.1598 | 0.71 | oui |
| -0.5 | -0.2727 | -0.0909 | 338 | 6 | 0.1387 | 0.1747 | 0.79 | oui |
| +0.0 | -0.0909 | +0.0909 | 620 | 10 | 0.2544 | 0.1974 | 1.29 | oui |
| +0.5 | +0.0909 | +0.2727 | 482 | 8 | 0.1978 | 0.1747 | 1.13 | oui |
| +1.0 | +0.2727 | +0.5454 | 386 | 6 | 0.1584 | 0.1598 | 0.99 | oui |
| +2.0 | +0.5454 | +∞ | 207 | 3 | 0.0849 | 0.0668 | 1.27 | oui |

**DTWEXBGS** (log) — σ à 60 pas = **0.02595** · estimateurs croisés : racine-h 0.02389, blocs disjoints 0.02432 (écart relatif 8.6 %) · dérive d'échantillon +0.00090 (+0.03 σ) · 2429 variations chevauchantes, 40 blocs indépendants · 2016-12-13 → 2026-12-04

| kσ | borne basse | borne haute | n | n indép. | p empirique | p gaussienne | emp./gauss. | estimable |
|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| -2.0 | −∞ | -0.0389 | 159 | 3 | 0.0655 | 0.0668 | 0.98 | oui |
| -1.0 | -0.0389 | -0.0195 | 386 | 6 | 0.1589 | 0.1598 | 0.99 | oui |
| -0.5 | -0.0195 | -0.0065 | 351 | 6 | 0.1445 | 0.1747 | 0.83 | oui |
| +0.0 | -0.0065 | +0.0065 | 546 | 9 | 0.2248 | 0.1974 | 1.14 | oui |
| +0.5 | +0.0065 | +0.0195 | 472 | 8 | 0.1943 | 0.1747 | 1.11 | oui |
| +1.0 | +0.0195 | +0.0389 | 304 | 5 | 0.1252 | 0.1598 | 0.78 | oui |
| +2.0 | +0.0389 | +∞ | 211 | 4 | 0.0869 | 0.0668 | 1.30 | oui |

**NASDAQ100** (log) — σ à 60 pas = **0.08950** · estimateurs croisés : racine-h 0.11342, blocs disjoints 0.08619 (écart relatif 31.6 %) · dérive d'échantillon +0.04213 (+0.47 σ) · 2452 variations chevauchantes, 41 blocs indépendants · 2016-12-13 → 2026-12-09

| kσ | borne basse | borne haute | n | n indép. | p empirique | p gaussienne | emp./gauss. | estimable |
|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| -2.0 | −∞ | -0.1342 | 107 | 2 | 0.0436 | 0.0668 | 0.65 | oui |
| -1.0 | -0.1342 | -0.0671 | 185 | 3 | 0.0754 | 0.1598 | 0.47 ⚠ | oui |
| -0.5 | -0.0671 | -0.0224 | 195 | 3 | 0.0795 | 0.1747 | 0.46 ⚠ | oui |
| +0.0 | -0.0224 | +0.0224 | 360 | 6 | 0.1468 | 0.1974 | 0.74 | oui |
| +0.5 | +0.0224 | +0.0671 | 596 | 10 | 0.2431 | 0.1747 | 1.39 | oui |
| +1.0 | +0.0671 | +0.1342 | 699 | 12 | 0.2851 | 0.1598 | 1.78 | oui |
| +2.0 | +0.1342 | +∞ | 310 | 5 | 0.1264 | 0.0668 | 1.89 | oui |

**SP500** (log) — σ à 60 pas = **0.06941** · estimateurs croisés : racine-h 0.08949, blocs disjoints 0.06229 (écart relatif 43.7 %) · dérive d'échantillon +0.02910 (+0.42 σ) · 2451 variations chevauchantes, 41 blocs indépendants · 2016-12-13 → 2026-12-09

| kσ | borne basse | borne haute | n | n indép. | p empirique | p gaussienne | emp./gauss. | estimable |
|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| -2.0 | −∞ | -0.1041 | 114 | 2 | 0.0465 | 0.0668 | 0.70 | oui |
| -1.0 | -0.1041 | -0.0521 | 168 | 3 | 0.0685 | 0.1598 | 0.43 ⚠ | oui |
| -0.5 | -0.0521 | -0.0174 | 190 | 3 | 0.0775 | 0.1747 | 0.44 ⚠ | oui |
| +0.0 | -0.0174 | +0.0174 | 302 | 5 | 0.1232 | 0.1974 | 0.62 | oui |
| +0.5 | +0.0174 | +0.0521 | 761 | 13 | 0.3105 | 0.1747 | 1.78 | oui |
| +1.0 | +0.0521 | +0.1041 | 710 | 12 | 0.2897 | 0.1598 | 1.81 | oui |
| +2.0 | +0.1041 | +∞ | 206 | 3 | 0.0840 | 0.0668 | 1.26 | oui |

**VIXCLS** (log) — σ à 60 pas = **0.34756** · estimateurs croisés : racine-h 0.62333, blocs disjoints 0.30649 (écart relatif 103.4 %) · dérive d'échantillon +0.01161 (+0.03 σ) · 2485 variations chevauchantes, 41 blocs indépendants · 2016-12-13 → 2026-12-09

| kσ | borne basse | borne haute | n | n indép. | p empirique | p gaussienne | emp./gauss. | estimable |
|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| -2.0 | −∞ | -0.5213 | 73 | 1 | 0.0294 | 0.0668 | 0.44 ⚠ | oui |
| -1.0 | -0.5213 | -0.2607 | 373 | 6 | 0.1501 | 0.1598 | 0.94 | oui |
| -0.5 | -0.2607 | -0.0869 | 596 | 10 | 0.2398 | 0.1747 | 1.37 | oui |
| +0.0 | -0.0869 | +0.0869 | 613 | 10 | 0.2467 | 0.1974 | 1.25 | oui |
| +0.5 | +0.0869 | +0.2607 | 387 | 6 | 0.1557 | 0.1747 | 0.89 | oui |
| +1.0 | +0.2607 | +0.5213 | 259 | 4 | 0.1042 | 0.1598 | 0.65 | oui |
| +2.0 | +0.5213 | +∞ | 184 | 3 | 0.0740 | 0.0668 | 1.11 | oui |

---

## 6. TEST D'ASYMÉTRIE — DÉFINITION UNIQUE (R-030), L'ESPÉRANCE DÉCIDE

> Test d'admission : **espérance calculée sur la grille symétrique complète, les deux queues incluses**. Le rapport gain maximal / perte maximale est publié **pour information** et ne peut fonder aucune admission seul (T-001, faute E-018). Le rapport gain maximal / perte du scénario central est **interdit**. Une seule formulation, appliquée à tous les candidats, position détenue comprise.

| candidat | verdict | espérance % NAV | sans dérive | 1re moitié | 2e moitié | gain max | perte max | ratio (info) | critères échoués |
|---|:---:|---:|---:|---:|---:|---:|---:|---:|---|
| M005-DCOILBRENTEU-HAUSSE-ALIGNE | REFUSEE | +0.267 | +0.131 | +0.251 | +0.186 | +5.09 | -3.21 | 1.58:1 | 16_arete_conditionnelle_mesuree |
| M005-DCOILBRENTEU-HAUSSE-CONTRARIEN | REFUSEE | +0.267 | +0.131 | +0.251 | +0.186 | +5.09 | -3.21 | 1.58:1 | 16_arete_conditionnelle_mesuree |
| M005-DCOILBRENTEU-BAISSE-ALIGNE | REFUSEE | -0.267 | -0.131 | -0.251 | -0.186 | +3.21 | -5.09 | 0.63:1 | 11_invalidation_non_deja_survenue, 12_esperance_positive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DCOILBRENTEU-BAISSE-CONTRARIEN | REFUSEE | -0.267 | -0.131 | -0.251 | -0.186 | +3.21 | -5.09 | 0.63:1 | 11_invalidation_non_deja_survenue, 12_esperance_positive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DCOILWTICO-HAUSSE-ALIGNE | REFUSEE | n/d | n/d | n/d | n/d | n/d | n/d | n/d | 5_bandes_estimables, 12_esperance_positive, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DCOILWTICO-HAUSSE-CONTRARIEN | REFUSEE | n/d | n/d | n/d | n/d | n/d | n/d | n/d | 5_bandes_estimables, 12_esperance_positive, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DCOILWTICO-BAISSE-ALIGNE | REFUSEE | n/d | n/d | n/d | n/d | n/d | n/d | n/d | 5_bandes_estimables, 11_invalidation_non_deja_survenue, 12_esperance_positive, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DCOILWTICO-BAISSE-CONTRARIEN | REFUSEE | n/d | n/d | n/d | n/d | n/d | n/d | n/d | 5_bandes_estimables, 11_invalidation_non_deja_survenue, 12_esperance_positive, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DEXJPUS-HAUSSE-ALIGNE | REFUSEE | -0.008 | -0.067 | -0.077 | +0.035 | +0.62 | -0.71 | 0.87:1 | 10_invalidation_fait_date, 11_invalidation_non_deja_survenue, 12_esperance_positive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DEXJPUS-HAUSSE-CONTRARIEN | REFUSEE | -0.008 | -0.067 | -0.077 | +0.035 | +0.62 | -0.71 | 0.87:1 | 10_invalidation_fait_date, 11_invalidation_non_deja_survenue, 12_esperance_positive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DEXJPUS-BAISSE-ALIGNE | REFUSEE | +0.008 | +0.067 | +0.077 | -0.035 | +0.71 | -0.62 | 1.15:1 | 10_invalidation_fait_date, 11_invalidation_non_deja_survenue, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DEXJPUS-BAISSE-CONTRARIEN | REFUSEE | +0.008 | +0.067 | +0.077 | -0.035 | +0.71 | -0.62 | 1.15:1 | 10_invalidation_fait_date, 11_invalidation_non_deja_survenue, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DEXUSEU-HAUSSE-ALIGNE | REFUSEE | -0.063 | -0.075 | -0.034 | -0.077 | +0.50 | -0.61 | 0.82:1 | 10_invalidation_fait_date, 11_invalidation_non_deja_survenue, 12_esperance_positive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DEXUSEU-HAUSSE-CONTRARIEN | REFUSEE | -0.063 | -0.075 | -0.034 | -0.077 | +0.50 | -0.61 | 0.82:1 | 10_invalidation_fait_date, 11_invalidation_non_deja_survenue, 12_esperance_positive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DEXUSEU-BAISSE-ALIGNE | REFUSEE | +0.063 | +0.075 | +0.034 | +0.077 | +0.61 | -0.50 | 1.22:1 | 10_invalidation_fait_date, 11_invalidation_non_deja_survenue, 16_arete_conditionnelle_mesuree |
| M005-DEXUSEU-BAISSE-CONTRARIEN | REFUSEE | +0.063 | +0.075 | +0.034 | +0.077 | +0.61 | -0.50 | 1.22:1 | 10_invalidation_fait_date, 11_invalidation_non_deja_survenue, 16_arete_conditionnelle_mesuree |
| M005-DGS10-HAUSSE-ALIGNE | REFUSEE | +0.013 | -0.022 | -0.049 | +0.064 | +0.49 | -0.57 | 0.86:1 | 11_invalidation_non_deja_survenue, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DGS10-HAUSSE-CONTRARIEN | REFUSEE | +0.013 | -0.022 | -0.049 | +0.064 | +0.49 | -0.57 | 0.86:1 | 11_invalidation_non_deja_survenue, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DGS10-BAISSE-ALIGNE | REFUSEE | -0.013 | +0.022 | +0.049 | -0.064 | +0.57 | -0.49 | 1.17:1 | 12_esperance_positive, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DGS10-BAISSE-CONTRARIEN | REFUSEE | -0.013 | +0.022 | +0.049 | -0.064 | +0.57 | -0.49 | 1.17:1 | 12_esperance_positive, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DGS2-HAUSSE-ALIGNE | REFUSEE | -0.005 | -0.017 | -0.022 | +0.004 | +0.13 | -0.17 | 0.78:1 | 11_invalidation_non_deja_survenue, 12_esperance_positive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DGS2-HAUSSE-CONTRARIEN | REFUSEE | -0.005 | -0.017 | -0.022 | +0.004 | +0.13 | -0.17 | 0.78:1 | 11_invalidation_non_deja_survenue, 12_esperance_positive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DGS2-BAISSE-ALIGNE | REFUSEE | +0.005 | +0.017 | +0.022 | -0.004 | +0.17 | -0.13 | 1.29:1 | 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DGS2-BAISSE-CONTRARIEN | REFUSEE | +0.005 | +0.017 | +0.022 | -0.004 | +0.17 | -0.13 | 1.29:1 | 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DGS30-HAUSSE-ALIGNE | REFUSEE | +0.018 | -0.039 | -0.104 | +0.130 | +0.77 | -0.97 | 0.80:1 | 11_invalidation_non_deja_survenue, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DGS30-HAUSSE-CONTRARIEN | REFUSEE | +0.018 | -0.039 | -0.104 | +0.130 | +0.77 | -0.97 | 0.80:1 | 11_invalidation_non_deja_survenue, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DGS30-BAISSE-ALIGNE | REFUSEE | -0.018 | +0.039 | +0.104 | -0.130 | +0.97 | -0.77 | 1.25:1 | 12_esperance_positive, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DGS30-BAISSE-CONTRARIEN | REFUSEE | -0.018 | +0.039 | +0.104 | -0.130 | +0.97 | -0.77 | 1.25:1 | 12_esperance_positive, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DTWEXBGS-HAUSSE-ALIGNE | REFUSEE | -0.064 | -0.072 | -0.083 | -0.048 | +0.35 | -0.48 | 0.74:1 | 10_invalidation_fait_date, 11_invalidation_non_deja_survenue, 12_esperance_positive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DTWEXBGS-HAUSSE-CONTRARIEN | REFUSEE | -0.064 | -0.072 | -0.083 | -0.048 | +0.35 | -0.48 | 0.74:1 | 10_invalidation_fait_date, 11_invalidation_non_deja_survenue, 12_esperance_positive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DTWEXBGS-BAISSE-ALIGNE | REFUSEE | +0.064 | +0.072 | +0.083 | +0.048 | +0.48 | -0.35 | 1.36:1 | 10_invalidation_fait_date, 11_invalidation_non_deja_survenue, 16_arete_conditionnelle_mesuree |
| M005-DTWEXBGS-BAISSE-CONTRARIEN | REFUSEE | +0.064 | +0.072 | +0.083 | +0.048 | +0.48 | -0.35 | 1.36:1 | 10_invalidation_fait_date, 11_invalidation_non_deja_survenue, 16_arete_conditionnelle_mesuree |
| M005-NASDAQ100-HAUSSE-ALIGNE | REFUSEE | +0.290 | -0.034 | +0.446 | +0.199 | +1.49 | -1.39 | 1.08:1 | 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree |
| M005-NASDAQ100-HAUSSE-CONTRARIEN | REFUSEE | +0.290 | -0.034 | +0.446 | +0.199 | +1.49 | -1.39 | 1.08:1 | 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree |
| M005-NASDAQ100-BAISSE-ALIGNE | REFUSEE | -0.290 | +0.034 | -0.446 | -0.199 | +1.39 | -1.49 | 0.93:1 | 11_invalidation_non_deja_survenue, 12_esperance_positive, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-NASDAQ100-BAISSE-CONTRARIEN | REFUSEE | -0.290 | +0.034 | -0.446 | -0.199 | +1.39 | -1.49 | 0.93:1 | 11_invalidation_non_deja_survenue, 12_esperance_positive, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-SP500-HAUSSE-ALIGNE | REFUSEE | +0.174 | -0.043 | +0.206 | +0.158 | +1.12 | -1.11 | 1.01:1 | 8_confirmations_independantes, 9_test_execute_et_vrai, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree |
| M005-SP500-HAUSSE-CONTRARIEN | REFUSEE | +0.174 | -0.043 | +0.206 | +0.158 | +1.12 | -1.11 | 1.01:1 | 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree |
| M005-SP500-BAISSE-ALIGNE | REFUSEE | -0.174 | +0.043 | -0.206 | -0.158 | +1.11 | -1.12 | 0.99:1 | 11_invalidation_non_deja_survenue, 12_esperance_positive, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-SP500-BAISSE-CONTRARIEN | REFUSEE | -0.174 | +0.043 | -0.206 | -0.158 | +1.11 | -1.12 | 0.99:1 | 8_confirmations_independantes, 9_test_execute_et_vrai, 11_invalidation_non_deja_survenue, 12_esperance_positive, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |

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
| 8_confirmations_independantes | 2 |
| 9_test_execute_et_vrai | 2 |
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

- `BAMLC0A0CM` : percentile REFUSÉ sur 5 ans — profondeur réelle 785 obs / 3.00 ans (début 2023-12-11). R-011 : un percentile calculé sur une série tronquée est sans valeur.
- `BAMLH0A0HYM2` : percentile REFUSÉ sur 5 ans — profondeur réelle 786 obs / 3.00 ans (début 2023-12-11). R-011 : un percentile calculé sur une série tronquée est sans valeur.
- `BAMLH0A0HYM2` : instrument NON ADMISSIBLE — P&L non calculable depuis le dépôt : l'OAS est un spread, et le dépôt ne contient pas le rendement de l'indice, donc pas la duration de spread. Aucune valeur ne peut être produite sans un chiffre extérieur aux données (E-002).
- `BAMLC0A0CM` : instrument NON ADMISSIBLE — P&L non calculable depuis le dépôt : l'OAS est un spread, et le dépôt ne contient pas le rendement de l'indice, donc pas la duration de spread. Aucune valeur ne peut être produite sans un chiffre extérieur aux données (E-002).
- Retards sur la date d'arrêté unique (E-014) : DCOILBRENTEU 1 séance(s), DCOILWTICO 1 séance(s), DEXJPUS 3 séance(s), DEXUSEU 3 séance(s), DTWEXBGS 3 séance(s)

**Vérification tierce (R-032) : NON SATISFAITE pour ce brief.** Le moteur ne dispose d'aucune source extérieure au dépôt. Trois estimateurs **internes** de σ sont publiés côte à côte au §5 ; ce sont des contrôles de cohérence interne, **pas** une vérification tierce, et ils ne sont pas présentés comme telle.

**Ce que ce moteur ne peut pas faire.** Il ne prouve aucune capacité prédictive : la règle de confirmation est une règle de percentile, déclarée et symétrique, pas un modèle validé hors échantillon. Il ne corrige pas la multiplicité : 40 candidats sont évalués et aucune pénalité de sélection n'est appliquée à l'espérance — c'est une limite déclarée, pas un oubli. Il ne voit ni les événements politiques, ni les décisions de banques centrales : le dépôt ne contient que des séries FRED, et toute affirmation de politique monétaire non adossée à `DFF` est refusée (critère 15, faute E-006).

---

*Fin du brief 005. Produit mécaniquement. Ne constitue pas un conseil en investissement.*