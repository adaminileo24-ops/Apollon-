# BRIEF MACRO n° 005 — arrêté au 2026-12-17

*Produit par `apollon_macro.py` le 2026-12-18T23:05:54+00:00. Aucune valeur de ce document n'est saisie à la main : chacune porte sa série, sa date et sa profondeur. Bloc à copier tel quel.*

**Grille de scénarios (R-029, §11), déclarée avant toute lecture de données et empreintée :** `[-2.0, -1.0, -0.5, 0.0, 0.5, 1.0, 2.0]` · empreinte SHA-256 `6aaeb3863c875923…` · symétrique : True · horizon 60 séances (3 mois pour les séries mensuelles).

---

## 1. CONCLUSION, ÉNONCÉE D'ABORD

**40 candidats déclarés d'avance (10 instruments × 2 directions × 2 règles de confirmation). 40 évalués. 0 thèse(s) survivent aux quinze critères.**

**Abstention. Aucune thèse ne survit.** Ce n'est pas un silence : c'est un résultat, produit par le même portier que celui qui aurait admis une thèse. Le détail des échecs, critère par critère, figure au §6. La Section Macro ne transmet rien à la Section Risque ce cycle.

**Position détenue (contrôle 9, E-020) — 100 % cash, testée sur la même grille.** Espérance excédentaire du cash : +0.000 % de NAV. Référence 60/40 : +1.170 % (hors dérive : -0.273 %). **Écart du cash contre la référence : -1.170 % de NAV** sur 60 séances.

---

## 2. CE QUI A CHANGÉ — MÉCANISME, PAS CONTENU

Fait, étiqueté : les briefs 001 à 004 étaient rédigés par un agent. Celui-ci est produit par un moteur. Le paramètre libre de la Section Macro — la grille de scénarios — n'est plus accessible à l'agent : il est déclaré en tête de fichier, symétrique par construction, et son empreinte SHA-256 est vérifiée avant chaque usage. Sur le brief 004, ce paramètre avait porté le ratio annoncé de 1,29:1 à 3,0:1.

---

## 3. M1 · M2 · M3 · M4 — ÉTAT DES SÉRIES (FAIT)

Toutes les valeurs sont des FAITS lus dans le dépôt. Le retard est compté en séances ouvrées depuis la date d'arrêté unique. Les couples obligatoires sont vérifiés par le rendu : ce bloc ne peut pas être émis si un membre d'un couple manque.

| série | rôle déclaré | valeur | date | retard | n obs | profondeur | pct 1 an | pct 5 ans | pct complet |
|---|---|---:|---|---:|---:|---:|---:|---:|---:|
| BAMLC0A0CM | risque_credit_ig | 0.99 | 2026-12-17 | 0 | 785 | 3.00 ans | 98.8 | REFUSÉ (insuffisante, -38 %) | 89.7 |
| BAMLH0A0HYM2 | risque_credit_hy | 3.71 | 2026-12-17 | 0 | 786 | 3.00 ans | 96.4 | REFUSÉ (insuffisante, -38 %) | 96.2 |
| CPIAUCSL | inflation_globale | 337.2 | 2026-11-01 | 46 | 119 | 9.92 ans | 91.7 | 98.3 | 99.2 |
| CPILFESL | inflation_sous_jacente | 340.7 | 2026-11-01 | 46 | 119 | 9.92 ans | 100.0 | 100.0 | 100.0 |
| DCOILBRENTEU | prix_energie | 83.33 | 2026-12-15 | 2 | 2533 | 9.98 ans | 30.2 | 52.0 | 75.0 |
| DCOILWTICO | prix_energie_wti | 77.73 | 2026-12-15 | 2 | 2497 | 9.98 ans | 27.8 | 48.0 | 72.4 |
| DEXJPUS | devise_usdjpy | 161.3 | 2026-12-11 | 4 | 2491 | 9.97 ans | 89.3 | 97.5 | 98.7 |
| DEXUSEU | devise_eurusd | 1.079 | 2026-12-11 | 4 | 2491 | 9.97 ans | 0.4 | 33.3 | 20.0 |
| DFF | politique_monetaire | 4.14 | 2026-12-17 | 0 | 3650 | 9.99 ans | 100.0 | 36.2 | 72.4 |
| DFII10 | taux_reel_10a | 2.86 | 2026-12-17 | 0 | 2498 | 9.99 ans | 91.3 | 98.3 | 99.1 |
| DGS10 | taux_nominal_10a | 4.99 | 2026-12-17 | 0 | 2498 | 9.99 ans | 84.9 | 97.0 | 98.5 |
| DGS2 | taux_nominal_2a | 4.81 | 2026-12-17 | 0 | 2498 | 9.99 ans | 94.0 | 88.3 | 94.1 |
| DGS30 | taux_nominal_30a | 5.38 | 2026-12-17 | 0 | 2498 | 9.99 ans | 88.5 | 97.7 | 98.8 |
| DTWEXBGS | dollar_large | 125.2 | 2026-12-11 | 4 | 2489 | 9.97 ans | 99.6 | 89.0 | 94.3 |
| INDPRO | activite_industrielle | 102.3 | 2026-11-01 | 46 | 120 | 9.92 ans | 83.3 | 96.7 | 93.3 |
| NASDAQ100 | prix_actions_tech | 2.741e+04 | 2026-12-17 | 0 | 2513 | 9.99 ans | 45.6 | 89.1 | 94.5 |
| OVXCLS | volatilite_implicite_petrole | 40.3 | 2026-12-17 | 0 | 2514 | 9.99 ans | 9.5 | 52.0 | 64.8 |
| PAYEMS | emploi | 1.592e+05 | 2026-11-01 | 46 | 120 | 9.92 ans | 91.7 | 98.3 | 99.2 |
| SP500 | prix_actions | 7197 | 2026-12-17 | 0 | 2512 | 9.99 ans | 39.7 | 87.9 | 93.9 |
| T10Y2Y | pente_courbe | 0.18 | 2026-12-17 | 0 | 2498 | 9.99 ans | 2.8 | 51.4 | 33.1 |
| T10YIE | point_mort_10a | 2.13 | 2026-12-17 | 0 | 2498 | 9.99 ans | 5.6 | 3.6 | 41.2 |
| T5YIFR | point_mort_5a5a | 2.15 | 2026-12-17 | 0 | 2498 | 9.99 ans | 27.0 | 13.8 | 42.7 |
| UNRATE | chomage | 4 | 2026-11-01 | 46 | 119 | 9.92 ans | 8.3 | 53.3 | 47.9 |
| VIXCLS | volatilite_implicite | 20.38 | 2026-12-17 | 0 | 2546 | 9.99 ans | 76.6 | 68.6 | 69.6 |
| VXDCLS | volatilite_implicite_dow | 16.97 | 2026-12-17 | 0 | 2515 | 9.99 ans | 66.7 | 59.0 | 57.9 |
| VXVCLS | volatilite_implicite_3m | 22.01 | 2026-12-17 | 0 | 2512 | 9.99 ans | 79.0 | 67.8 | 69.2 |

**Couples obligatoires contrôlés :** CPIAUCSL/CPILFESL, DGS10/DFII10, DGS10/T10YIE, BAMLH0A0HYM2/BAMLC0A0CM, UNRATE/PAYEMS, VIXCLS/SP500 — 0 manquement(s).

**Inflation en trois chiffres (contrôle 2, E-005).** Global +3.73 % sur un an (CPIAUCSL, 2026-11-01) · sous-jacent +2.93 % (CPILFESL) · **écart hors sous-jacent +81 pb**. Contribution énergie NON publiée : `CPIENGSL` est absente du dépôt. Lacune nommée avec le code FRED qui la comble (R-028) ; elle n'est pas présentée comme une limite de méthode. L'écart ci-dessus est l'écart global/sous-jacent, pas la contribution énergie.

---

## 4. IDENTITÉS COMPTABLES ET REDONDANCES (vérifiées numériquement)

| identité | vérifiable | n dates | résidu absolu max | tolérance | vérifiée |
|---|:---:|---:|---:|---:|:---:|
| T10YIE = DGS10 - DFII10 | oui | 2498 | 0.0000 | 0.02 | OUI |
| T10Y2Y = DGS10 - DGS2 | oui | 2498 | 0.0000 | 0.02 | OUI |

**Redondances détectées (11) — deux séries liées ne comptent jamais pour deux confirmations indépendantes :**

- identité comptable : T10YIE = DGS10 - DFII10 — T10YIE, DGS10, DFII10 (résidu max 0.0000)
- identité comptable : T10Y2Y = DGS10 - DGS2 — T10Y2Y, DGS10, DGS2 (résidu max 0.0000)
- corrélation des variations à 60 séances : BAMLC0A0CM / BAMLH0A0HYM2 = +0.939 sur 725 points (seuil 0.9)
- corrélation des variations à 60 séances : DGS10 / DGS30 = +0.966 sur 2438 points (seuil 0.9)
- corrélation des variations à 60 séances : INDPRO / PAYEMS = +0.916 sur 117 points (seuil 0.9)
- corrélation des variations à 60 séances : INDPRO / UNRATE = -0.920 sur 116 points (seuil 0.9)
- corrélation des variations à 60 séances : NASDAQ100 / SP500 = +0.905 sur 2452 points (seuil 0.9)
- corrélation des variations à 60 séances : PAYEMS / UNRATE = -0.983 sur 116 points (seuil 0.9)
- corrélation des variations à 60 séances : VIXCLS / VXDCLS = +0.929 sur 2452 points (seuil 0.9)
- corrélation des variations à 60 séances : VIXCLS / VXVCLS = +0.958 sur 2452 points (seuil 0.9)
- corrélation des variations à 60 séances : VXDCLS / VXVCLS = +0.933 sur 2452 points (seuil 0.9)

---

## 5. GRILLE, σ MESURÉ, ET DOUBLE CONFRONTATION DES PROBABILITÉS

σ est **mesuré** sur chaque série, jamais choisi. Les probabilités sont les **fréquences historiques** dans chaque bande, jamais un jugement. L'effectif de chaque bande est publié ; sous 20 observations la bande est déclarée NON ESTIMABLE. La colonne « emp./gauss. » est la double confrontation exigée par §11.5 : tout écart supérieur à un facteur 2 est déclaré (⚠).

**BAMLH0A0HYM2** (niveau) — σ à 60 pas = **0.47594** · estimateurs croisés : racine-h 0.53963, blocs disjoints 0.53590 (écart relatif 13.4 %) · dérive d'échantillon -0.00165 (-0.00 σ) · 726 variations chevauchantes, 12 blocs indépendants · 2023-12-19 → 2026-12-17

| kσ | borne basse | borne haute | n | n indép. | p empirique | p gaussienne | emp./gauss. | estimable |
|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| -2.0 | −∞ | -0.7139 | 33 | 1 | 0.0455 | 0.0668 | 0.68 | oui |
| -1.0 | -0.7139 | -0.3570 | 85 | 1 | 0.1171 | 0.1598 | 0.73 | oui |
| -0.5 | -0.3570 | -0.1190 | 193 | 3 | 0.2658 | 0.1747 | 1.52 | oui |
| +0.0 | -0.1190 | +0.1190 | 195 | 3 | 0.2686 | 0.1974 | 1.36 | oui |
| +0.5 | +0.1190 | +0.3570 | 89 | 1 | 0.1226 | 0.1747 | 0.70 | oui |
| +1.0 | +0.3570 | +0.7139 | 76 | 1 | 0.1047 | 0.1598 | 0.66 | oui |
| +2.0 | +0.7139 | +∞ | 55 | 1 | 0.0758 | 0.0668 | 1.13 | oui |

**DCOILBRENTEU** (log) — σ à 60 pas = **0.24949** · estimateurs croisés : racine-h 0.25197, blocs disjoints 0.24730 (écart relatif 1.9 %) · dérive d'échantillon +0.01647 (+0.07 σ) · 2473 variations chevauchantes, 41 blocs indépendants · 2016-12-20 → 2026-12-15

| kσ | borne basse | borne haute | n | n indép. | p empirique | p gaussienne | emp./gauss. | estimable |
|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| -2.0 | −∞ | -0.3742 | 83 | 1 | 0.0336 | 0.0668 | 0.50 | oui |
| -1.0 | -0.3742 | -0.1871 | 162 | 3 | 0.0655 | 0.1598 | 0.41 ⚠ | oui |
| -0.5 | -0.1871 | -0.0624 | 498 | 8 | 0.2014 | 0.1747 | 1.15 | oui |
| +0.0 | -0.0624 | +0.0624 | 783 | 13 | 0.3166 | 0.1974 | 1.60 | oui |
| +0.5 | +0.0624 | +0.1871 | 589 | 10 | 0.2382 | 0.1747 | 1.36 | oui |
| +1.0 | +0.1871 | +0.3742 | 216 | 4 | 0.0873 | 0.1598 | 0.55 | oui |
| +2.0 | +0.3742 | +∞ | 142 | 2 | 0.0574 | 0.0668 | 0.86 | oui |

**DCOILWTICO** — non scénarisable : convention log inapplicable : 1 observation(s) non strictement positive(s), minimum -36.98 le 2020-04-20. Le prix a été négatif : aucun log-rendement n'existe. La série est déclarée NON SCÉNARISABLE plutôt que corrigée en silence.

**DEXJPUS** (log) — σ à 60 pas = **0.04137** · estimateurs croisés : racine-h 0.04312, blocs disjoints 0.03928 (écart relatif 9.8 %) · dérive d'échantillon +0.00806 (+0.19 σ) · 2431 variations chevauchantes, 41 blocs indépendants · 2016-12-20 → 2026-12-11

| kσ | borne basse | borne haute | n | n indép. | p empirique | p gaussienne | emp./gauss. | estimable |
|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| -2.0 | −∞ | -0.0621 | 108 | 2 | 0.0444 | 0.0668 | 0.66 | oui |
| -1.0 | -0.0621 | -0.0310 | 246 | 4 | 0.1012 | 0.1598 | 0.63 | oui |
| -0.5 | -0.0310 | -0.0103 | 390 | 6 | 0.1604 | 0.1747 | 0.92 | oui |
| +0.0 | -0.0103 | +0.0103 | 496 | 8 | 0.2040 | 0.1974 | 1.03 | oui |
| +0.5 | +0.0103 | +0.0310 | 531 | 9 | 0.2184 | 0.1747 | 1.25 | oui |
| +1.0 | +0.0310 | +0.0621 | 476 | 8 | 0.1958 | 0.1598 | 1.23 | oui |
| +2.0 | +0.0621 | +∞ | 184 | 3 | 0.0757 | 0.0668 | 1.13 | oui |

**DEXUSEU** (log) — σ à 60 pas = **0.03478** · estimateurs croisés : racine-h 0.03424, blocs disjoints 0.03675 (écart relatif 7.3 %) · dérive d'échantillon +0.00119 (+0.03 σ) · 2431 variations chevauchantes, 41 blocs indépendants · 2016-12-20 → 2026-12-11

| kσ | borne basse | borne haute | n | n indép. | p empirique | p gaussienne | emp./gauss. | estimable |
|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| -2.0 | −∞ | -0.0522 | 142 | 2 | 0.0584 | 0.0668 | 0.87 | oui |
| -1.0 | -0.0522 | -0.0261 | 319 | 5 | 0.1312 | 0.1598 | 0.82 | oui |
| -0.5 | -0.0261 | -0.0087 | 510 | 8 | 0.2098 | 0.1747 | 1.20 | oui |
| +0.0 | -0.0087 | +0.0087 | 610 | 10 | 0.2509 | 0.1974 | 1.27 | oui |
| +0.5 | +0.0087 | +0.0261 | 332 | 6 | 0.1366 | 0.1747 | 0.78 | oui |
| +1.0 | +0.0261 | +0.0522 | 299 | 5 | 0.1230 | 0.1598 | 0.77 | oui |
| +2.0 | +0.0522 | +∞ | 219 | 4 | 0.0901 | 0.0668 | 1.35 | oui |

**DGS10** (niveau) — σ à 60 pas = **0.42157** · estimateurs croisés : racine-h 0.41604, blocs disjoints 0.38700 (écart relatif 8.9 %) · dérive d'échantillon +0.06361 (+0.15 σ) · 2438 variations chevauchantes, 41 blocs indépendants · 2016-12-20 → 2026-12-17

| kσ | borne basse | borne haute | n | n indép. | p empirique | p gaussienne | emp./gauss. | estimable |
|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| -2.0 | −∞ | -0.6324 | 123 | 2 | 0.0505 | 0.0668 | 0.76 | oui |
| -1.0 | -0.6324 | -0.3162 | 284 | 5 | 0.1165 | 0.1598 | 0.73 | oui |
| -0.5 | -0.3162 | -0.1054 | 374 | 6 | 0.1534 | 0.1747 | 0.88 | oui |
| +0.0 | -0.1054 | +0.1054 | 518 | 9 | 0.2125 | 0.1974 | 1.08 | oui |
| +0.5 | +0.1054 | +0.3162 | 563 | 9 | 0.2309 | 0.1747 | 1.32 | oui |
| +1.0 | +0.3162 | +0.6324 | 375 | 6 | 0.1538 | 0.1598 | 0.96 | oui |
| +2.0 | +0.6324 | +∞ | 201 | 3 | 0.0824 | 0.0668 | 1.23 | oui |

**DGS2** (niveau) — σ à 60 pas = **0.49780** · estimateurs croisés : racine-h 0.42570, blocs disjoints 0.49273 (écart relatif 16.9 %) · dérive d'échantillon +0.08628 (+0.17 σ) · 2438 variations chevauchantes, 41 blocs indépendants · 2016-12-20 → 2026-12-17

| kσ | borne basse | borne haute | n | n indép. | p empirique | p gaussienne | emp./gauss. | estimable |
|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| -2.0 | −∞ | -0.7467 | 115 | 2 | 0.0472 | 0.0668 | 0.71 | oui |
| -1.0 | -0.7467 | -0.3734 | 228 | 4 | 0.0935 | 0.1598 | 0.59 | oui |
| -0.5 | -0.3734 | -0.1245 | 323 | 5 | 0.1325 | 0.1747 | 0.76 | oui |
| +0.0 | -0.1245 | +0.1245 | 736 | 12 | 0.3019 | 0.1974 | 1.53 | oui |
| +0.5 | +0.1245 | +0.3734 | 459 | 8 | 0.1883 | 0.1747 | 1.08 | oui |
| +1.0 | +0.3734 | +0.7467 | 376 | 6 | 0.1542 | 0.1598 | 0.96 | oui |
| +2.0 | +0.7467 | +∞ | 201 | 3 | 0.0824 | 0.0668 | 1.23 | oui |

**DGS30** (niveau) — σ à 60 pas = **0.36355** · estimateurs croisés : racine-h 0.39190, blocs disjoints 0.33282 (écart relatif 17.8 %) · dérive d'échantillon +0.05767 (+0.16 σ) · 2438 variations chevauchantes, 41 blocs indépendants · 2016-12-20 → 2026-12-17

| kσ | borne basse | borne haute | n | n indép. | p empirique | p gaussienne | emp./gauss. | estimable |
|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| -2.0 | −∞ | -0.5453 | 128 | 2 | 0.0525 | 0.0668 | 0.79 | oui |
| -1.0 | -0.5453 | -0.2727 | 276 | 5 | 0.1132 | 0.1598 | 0.71 | oui |
| -0.5 | -0.2727 | -0.0909 | 340 | 6 | 0.1395 | 0.1747 | 0.80 | oui |
| +0.0 | -0.0909 | +0.0909 | 619 | 10 | 0.2539 | 0.1974 | 1.29 | oui |
| +0.5 | +0.0909 | +0.2727 | 482 | 8 | 0.1977 | 0.1747 | 1.13 | oui |
| +1.0 | +0.2727 | +0.5453 | 386 | 6 | 0.1583 | 0.1598 | 0.99 | oui |
| +2.0 | +0.5453 | +∞ | 207 | 3 | 0.0849 | 0.0668 | 1.27 | oui |

**DTWEXBGS** (log) — σ à 60 pas = **0.02603** · estimateurs croisés : racine-h 0.02374, blocs disjoints 0.02657 (écart relatif 11.9 %) · dérive d'échantillon +0.00105 (+0.04 σ) · 2429 variations chevauchantes, 40 blocs indépendants · 2016-12-20 → 2026-12-11

| kσ | borne basse | borne haute | n | n indép. | p empirique | p gaussienne | emp./gauss. | estimable |
|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| -2.0 | −∞ | -0.0391 | 159 | 3 | 0.0655 | 0.0668 | 0.98 | oui |
| -1.0 | -0.0391 | -0.0195 | 382 | 6 | 0.1573 | 0.1598 | 0.98 | oui |
| -0.5 | -0.0195 | -0.0065 | 352 | 6 | 0.1449 | 0.1747 | 0.83 | oui |
| +0.0 | -0.0065 | +0.0065 | 544 | 9 | 0.2240 | 0.1974 | 1.13 | oui |
| +0.5 | +0.0065 | +0.0195 | 475 | 8 | 0.1956 | 0.1747 | 1.12 | oui |
| +1.0 | +0.0195 | +0.0391 | 302 | 5 | 0.1243 | 0.1598 | 0.78 | oui |
| +2.0 | +0.0391 | +∞ | 215 | 4 | 0.0885 | 0.0668 | 1.32 | oui |

**NASDAQ100** (log) — σ à 60 pas = **0.08987** · estimateurs croisés : racine-h 0.11379, blocs disjoints 0.08259 (écart relatif 37.8 %) · dérive d'échantillon +0.04160 (+0.46 σ) · 2453 variations chevauchantes, 41 blocs indépendants · 2016-12-20 → 2026-12-17

| kσ | borne basse | borne haute | n | n indép. | p empirique | p gaussienne | emp./gauss. | estimable |
|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| -2.0 | −∞ | -0.1348 | 108 | 2 | 0.0440 | 0.0668 | 0.66 | oui |
| -1.0 | -0.1348 | -0.0674 | 190 | 3 | 0.0775 | 0.1598 | 0.48 ⚠ | oui |
| -0.5 | -0.0674 | -0.0225 | 194 | 3 | 0.0791 | 0.1747 | 0.45 ⚠ | oui |
| +0.0 | -0.0225 | +0.0225 | 361 | 6 | 0.1472 | 0.1974 | 0.75 | oui |
| +0.5 | +0.0225 | +0.0674 | 603 | 10 | 0.2458 | 0.1747 | 1.41 | oui |
| +1.0 | +0.0674 | +0.1348 | 689 | 11 | 0.2809 | 0.1598 | 1.76 | oui |
| +2.0 | +0.1348 | +∞ | 308 | 5 | 0.1256 | 0.0668 | 1.88 | oui |

**SP500** (log) — σ à 60 pas = **0.06964** · estimateurs croisés : racine-h 0.08977, blocs disjoints 0.06102 (écart relatif 47.1 %) · dérive d'échantillon +0.02877 (+0.41 σ) · 2452 variations chevauchantes, 41 blocs indépendants · 2016-12-20 → 2026-12-17

| kσ | borne basse | borne haute | n | n indép. | p empirique | p gaussienne | emp./gauss. | estimable |
|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| -2.0 | −∞ | -0.1045 | 116 | 2 | 0.0473 | 0.0668 | 0.71 | oui |
| -1.0 | -0.1045 | -0.0522 | 172 | 3 | 0.0701 | 0.1598 | 0.44 ⚠ | oui |
| -0.5 | -0.0522 | -0.0174 | 190 | 3 | 0.0775 | 0.1747 | 0.44 ⚠ | oui |
| +0.0 | -0.0174 | +0.0174 | 302 | 5 | 0.1232 | 0.1974 | 0.62 | oui |
| +0.5 | +0.0174 | +0.0522 | 762 | 13 | 0.3108 | 0.1747 | 1.78 | oui |
| +1.0 | +0.0522 | +0.1045 | 706 | 12 | 0.2879 | 0.1598 | 1.80 | oui |
| +2.0 | +0.1045 | +∞ | 204 | 3 | 0.0832 | 0.0668 | 1.25 | oui |

**VIXCLS** (log) — σ à 60 pas = **0.34820** · estimateurs croisés : racine-h 0.62501, blocs disjoints 0.26951 (écart relatif 131.9 %) · dérive d'échantillon +0.01288 (+0.04 σ) · 2486 variations chevauchantes, 41 blocs indépendants · 2016-12-20 → 2026-12-17

| kσ | borne basse | borne haute | n | n indép. | p empirique | p gaussienne | emp./gauss. | estimable |
|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| -2.0 | −∞ | -0.5223 | 73 | 1 | 0.0294 | 0.0668 | 0.44 ⚠ | oui |
| -1.0 | -0.5223 | -0.2611 | 371 | 6 | 0.1492 | 0.1598 | 0.93 | oui |
| -0.5 | -0.2611 | -0.0870 | 596 | 10 | 0.2397 | 0.1747 | 1.37 | oui |
| +0.0 | -0.0870 | +0.0870 | 610 | 10 | 0.2454 | 0.1974 | 1.24 | oui |
| +0.5 | +0.0870 | +0.2611 | 389 | 6 | 0.1565 | 0.1747 | 0.90 | oui |
| +1.0 | +0.2611 | +0.5223 | 261 | 4 | 0.1050 | 0.1598 | 0.66 | oui |
| +2.0 | +0.5223 | +∞ | 186 | 3 | 0.0748 | 0.0668 | 1.12 | oui |

---

## 6. TEST D'ASYMÉTRIE — DÉFINITION UNIQUE (R-030), L'ESPÉRANCE DÉCIDE

> Test d'admission : **espérance calculée sur la grille symétrique complète, les deux queues incluses**. Le rapport gain maximal / perte maximale est publié **pour information** et ne peut fonder aucune admission seul (T-001, faute E-018). Le rapport gain maximal / perte du scénario central est **interdit**. Une seule formulation, appliquée à tous les candidats, position détenue comprise.

| candidat | verdict | espérance % NAV | sans dérive | 1re moitié | 2e moitié | gain max | perte max | ratio (info) | critères échoués |
|---|:---:|---:|---:|---:|---:|---:|---:|---:|---|
| M005-DCOILBRENTEU-HAUSSE-ALIGNE | REFUSEE | +0.259 | +0.129 | +0.246 | +0.149 | +5.10 | -3.22 | 1.58:1 | 16_arete_conditionnelle_mesuree |
| M005-DCOILBRENTEU-HAUSSE-CONTRARIEN | REFUSEE | +0.259 | +0.129 | +0.246 | +0.149 | +5.10 | -3.22 | 1.58:1 | 16_arete_conditionnelle_mesuree |
| M005-DCOILBRENTEU-BAISSE-ALIGNE | REFUSEE | -0.259 | -0.129 | -0.246 | -0.149 | +3.22 | -5.10 | 0.63:1 | 11_invalidation_non_deja_survenue, 12_esperance_positive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DCOILBRENTEU-BAISSE-CONTRARIEN | REFUSEE | -0.259 | -0.129 | -0.246 | -0.149 | +3.22 | -5.10 | 0.63:1 | 11_invalidation_non_deja_survenue, 12_esperance_positive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DCOILWTICO-HAUSSE-ALIGNE | REFUSEE | n/d | n/d | n/d | n/d | n/d | n/d | n/d | 5_bandes_estimables, 12_esperance_positive, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DCOILWTICO-HAUSSE-CONTRARIEN | REFUSEE | n/d | n/d | n/d | n/d | n/d | n/d | n/d | 5_bandes_estimables, 12_esperance_positive, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DCOILWTICO-BAISSE-ALIGNE | REFUSEE | n/d | n/d | n/d | n/d | n/d | n/d | n/d | 5_bandes_estimables, 11_invalidation_non_deja_survenue, 12_esperance_positive, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DCOILWTICO-BAISSE-CONTRARIEN | REFUSEE | n/d | n/d | n/d | n/d | n/d | n/d | n/d | 5_bandes_estimables, 11_invalidation_non_deja_survenue, 12_esperance_positive, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DEXJPUS-HAUSSE-ALIGNE | REFUSEE | -0.011 | -0.072 | -0.079 | +0.031 | +0.61 | -0.71 | 0.86:1 | 8_confirmations_independantes, 9_test_execute_et_vrai, 10_invalidation_fait_date, 11_invalidation_non_deja_survenue, 12_esperance_positive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DEXJPUS-HAUSSE-CONTRARIEN | REFUSEE | -0.011 | -0.072 | -0.079 | +0.031 | +0.61 | -0.71 | 0.86:1 | 10_invalidation_fait_date, 11_invalidation_non_deja_survenue, 12_esperance_positive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DEXJPUS-BAISSE-ALIGNE | REFUSEE | +0.011 | +0.072 | +0.079 | -0.031 | +0.71 | -0.61 | 1.17:1 | 10_invalidation_fait_date, 11_invalidation_non_deja_survenue, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DEXJPUS-BAISSE-CONTRARIEN | REFUSEE | +0.011 | +0.072 | +0.079 | -0.031 | +0.71 | -0.61 | 1.17:1 | 8_confirmations_independantes, 9_test_execute_et_vrai, 10_invalidation_fait_date, 11_invalidation_non_deja_survenue, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DEXUSEU-HAUSSE-ALIGNE | REFUSEE | -0.069 | -0.080 | -0.040 | -0.083 | +0.50 | -0.62 | 0.81:1 | 10_invalidation_fait_date, 11_invalidation_non_deja_survenue, 12_esperance_positive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DEXUSEU-HAUSSE-CONTRARIEN | REFUSEE | -0.069 | -0.080 | -0.040 | -0.083 | +0.50 | -0.62 | 0.81:1 | 8_confirmations_independantes, 9_test_execute_et_vrai, 10_invalidation_fait_date, 11_invalidation_non_deja_survenue, 12_esperance_positive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DEXUSEU-BAISSE-ALIGNE | REFUSEE | +0.069 | +0.080 | +0.040 | +0.083 | +0.62 | -0.50 | 1.24:1 | 8_confirmations_independantes, 9_test_execute_et_vrai, 10_invalidation_fait_date, 11_invalidation_non_deja_survenue, 16_arete_conditionnelle_mesuree |
| M005-DEXUSEU-BAISSE-CONTRARIEN | REFUSEE | +0.069 | +0.080 | +0.040 | +0.083 | +0.62 | -0.50 | 1.24:1 | 10_invalidation_fait_date, 11_invalidation_non_deja_survenue, 16_arete_conditionnelle_mesuree |
| M005-DGS10-HAUSSE-ALIGNE | REFUSEE | +0.016 | -0.018 | -0.045 | +0.065 | +0.49 | -0.56 | 0.87:1 | 11_invalidation_non_deja_survenue, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DGS10-HAUSSE-CONTRARIEN | REFUSEE | +0.016 | -0.018 | -0.045 | +0.065 | +0.49 | -0.56 | 0.87:1 | 11_invalidation_non_deja_survenue, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DGS10-BAISSE-ALIGNE | REFUSEE | -0.016 | +0.018 | +0.045 | -0.065 | +0.56 | -0.49 | 1.15:1 | 12_esperance_positive, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DGS10-BAISSE-CONTRARIEN | REFUSEE | -0.016 | +0.018 | +0.045 | -0.065 | +0.56 | -0.49 | 1.15:1 | 12_esperance_positive, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DGS2-HAUSSE-ALIGNE | REFUSEE | -0.001 | -0.012 | -0.018 | +0.008 | +0.14 | -0.16 | 0.82:1 | 11_invalidation_non_deja_survenue, 12_esperance_positive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DGS2-HAUSSE-CONTRARIEN | REFUSEE | -0.001 | -0.012 | -0.018 | +0.008 | +0.14 | -0.16 | 0.82:1 | 11_invalidation_non_deja_survenue, 12_esperance_positive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DGS2-BAISSE-ALIGNE | REFUSEE | +0.001 | +0.012 | +0.018 | -0.008 | +0.16 | -0.14 | 1.21:1 | 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DGS2-BAISSE-CONTRARIEN | REFUSEE | +0.001 | +0.012 | +0.018 | -0.008 | +0.16 | -0.14 | 1.21:1 | 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DGS30-HAUSSE-ALIGNE | REFUSEE | +0.021 | -0.035 | -0.100 | +0.129 | +0.77 | -0.96 | 0.80:1 | 11_invalidation_non_deja_survenue, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DGS30-HAUSSE-CONTRARIEN | REFUSEE | +0.021 | -0.035 | -0.100 | +0.129 | +0.77 | -0.96 | 0.80:1 | 11_invalidation_non_deja_survenue, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DGS30-BAISSE-ALIGNE | REFUSEE | -0.021 | +0.035 | +0.100 | -0.129 | +0.96 | -0.77 | 1.24:1 | 12_esperance_positive, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DGS30-BAISSE-CONTRARIEN | REFUSEE | -0.021 | +0.035 | +0.100 | -0.129 | +0.96 | -0.77 | 1.24:1 | 12_esperance_positive, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DTWEXBGS-HAUSSE-ALIGNE | REFUSEE | -0.068 | -0.077 | -0.087 | -0.052 | +0.35 | -0.48 | 0.72:1 | 8_confirmations_independantes, 9_test_execute_et_vrai, 10_invalidation_fait_date, 11_invalidation_non_deja_survenue, 12_esperance_positive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DTWEXBGS-HAUSSE-CONTRARIEN | REFUSEE | -0.068 | -0.077 | -0.087 | -0.052 | +0.35 | -0.48 | 0.72:1 | 10_invalidation_fait_date, 11_invalidation_non_deja_survenue, 12_esperance_positive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DTWEXBGS-BAISSE-ALIGNE | REFUSEE | +0.068 | +0.077 | +0.087 | +0.052 | +0.48 | -0.35 | 1.39:1 | 10_invalidation_fait_date, 11_invalidation_non_deja_survenue, 16_arete_conditionnelle_mesuree |
| M005-DTWEXBGS-BAISSE-CONTRARIEN | REFUSEE | +0.068 | +0.077 | +0.087 | +0.052 | +0.48 | -0.35 | 1.39:1 | 8_confirmations_independantes, 9_test_execute_et_vrai, 10_invalidation_fait_date, 11_invalidation_non_deja_survenue, 16_arete_conditionnelle_mesuree |
| M005-NASDAQ100-HAUSSE-ALIGNE | REFUSEE | +0.282 | -0.040 | +0.443 | +0.198 | +1.50 | -1.39 | 1.07:1 | 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree |
| M005-NASDAQ100-HAUSSE-CONTRARIEN | REFUSEE | +0.282 | -0.040 | +0.443 | +0.198 | +1.50 | -1.39 | 1.07:1 | 8_confirmations_independantes, 9_test_execute_et_vrai, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree |
| M005-NASDAQ100-BAISSE-ALIGNE | REFUSEE | -0.282 | +0.040 | -0.443 | -0.198 | +1.39 | -1.50 | 0.93:1 | 8_confirmations_independantes, 9_test_execute_et_vrai, 11_invalidation_non_deja_survenue, 12_esperance_positive, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-NASDAQ100-BAISSE-CONTRARIEN | REFUSEE | -0.282 | +0.040 | -0.443 | -0.198 | +1.39 | -1.50 | 0.93:1 | 11_invalidation_non_deja_survenue, 12_esperance_positive, 13_esperance_non_portee_par_derive, 14_esperance_stable_dans_le_temps |
| M005-SP500-HAUSSE-ALIGNE | REFUSEE | +0.167 | -0.048 | +0.203 | +0.154 | +1.12 | -1.12 | 1.00:1 | 8_confirmations_independantes, 9_test_execute_et_vrai, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree |
| M005-SP500-HAUSSE-CONTRARIEN | REFUSEE | +0.167 | -0.048 | +0.203 | +0.154 | +1.12 | -1.12 | 1.00:1 | 8_confirmations_independantes, 9_test_execute_et_vrai, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree |
| M005-SP500-BAISSE-ALIGNE | REFUSEE | -0.167 | +0.048 | -0.203 | -0.154 | +1.12 | -1.12 | 1.00:1 | 8_confirmations_independantes, 9_test_execute_et_vrai, 11_invalidation_non_deja_survenue, 12_esperance_positive, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-SP500-BAISSE-CONTRARIEN | REFUSEE | -0.167 | +0.048 | -0.203 | -0.154 | +1.12 | -1.12 | 1.00:1 | 8_confirmations_independantes, 9_test_execute_et_vrai, 11_invalidation_non_deja_survenue, 12_esperance_positive, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |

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
| 16_arete_conditionnelle_mesuree | 39 |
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

- `BAMLC0A0CM` : percentile REFUSÉ sur 5 ans — profondeur réelle 785 obs / 3.00 ans (début 2023-12-19). R-011 : un percentile calculé sur une série tronquée est sans valeur.
- `BAMLH0A0HYM2` : percentile REFUSÉ sur 5 ans — profondeur réelle 786 obs / 3.00 ans (début 2023-12-19). R-011 : un percentile calculé sur une série tronquée est sans valeur.
- `BAMLH0A0HYM2` : instrument NON ADMISSIBLE — P&L non calculable depuis le dépôt : l'OAS est un spread, et le dépôt ne contient pas le rendement de l'indice, donc pas la duration de spread. Aucune valeur ne peut être produite sans un chiffre extérieur aux données (E-002).
- `BAMLC0A0CM` : instrument NON ADMISSIBLE — P&L non calculable depuis le dépôt : l'OAS est un spread, et le dépôt ne contient pas le rendement de l'indice, donc pas la duration de spread. Aucune valeur ne peut être produite sans un chiffre extérieur aux données (E-002).
- Retards sur la date d'arrêté unique (E-014) : DCOILBRENTEU 2 séance(s), DCOILWTICO 2 séance(s), DEXJPUS 4 séance(s), DEXUSEU 4 séance(s), DTWEXBGS 4 séance(s)

**Vérification tierce (R-032) : NON SATISFAITE pour ce brief.** Le moteur ne dispose d'aucune source extérieure au dépôt. Trois estimateurs **internes** de σ sont publiés côte à côte au §5 ; ce sont des contrôles de cohérence interne, **pas** une vérification tierce, et ils ne sont pas présentés comme telle.

**Ce que ce moteur ne peut pas faire.** Il ne prouve aucune capacité prédictive : la règle de confirmation est une règle de percentile, déclarée et symétrique, pas un modèle validé hors échantillon. Il ne corrige pas la multiplicité : 40 candidats sont évalués et aucune pénalité de sélection n'est appliquée à l'espérance — c'est une limite déclarée, pas un oubli. Il ne voit ni les événements politiques, ni les décisions de banques centrales : le dépôt ne contient que des séries FRED, et toute affirmation de politique monétaire non adossée à `DFF` est refusée (critère 15, faute E-006).

---

*Fin du brief 005. Produit mécaniquement. Ne constitue pas un conseil en investissement.*