# BRIEF MACRO n° 005 — arrêté au 2026-12-21

*Produit par `apollon_macro.py` le 2026-12-22T23:58:16+00:00. Aucune valeur de ce document n'est saisie à la main : chacune porte sa série, sa date et sa profondeur. Bloc à copier tel quel.*

**Grille de scénarios (R-029, §11), déclarée avant toute lecture de données et empreintée :** `[-2.0, -1.0, -0.5, 0.0, 0.5, 1.0, 2.0]` · empreinte SHA-256 `6aaeb3863c875923…` · symétrique : True · horizon 60 séances (3 mois pour les séries mensuelles).

---

## 1. CONCLUSION, ÉNONCÉE D'ABORD

**40 candidats déclarés d'avance (10 instruments × 2 directions × 2 règles de confirmation). 40 évalués. 0 thèse(s) survivent aux quinze critères.**

**Abstention. Aucune thèse ne survit.** Ce n'est pas un silence : c'est un résultat, produit par le même portier que celui qui aurait admis une thèse. Le détail des échecs, critère par critère, figure au §6. La Section Macro ne transmet rien à la Section Risque ce cycle.

**Position détenue (contrôle 9, E-020) — 100 % cash, testée sur la même grille.** Espérance excédentaire du cash : +0.000 % de NAV. Référence 60/40 : +1.169 % (hors dérive : -0.263 %). **Écart du cash contre la référence : -1.169 % de NAV** sur 60 séances.

---

## 2. CE QUI A CHANGÉ — MÉCANISME, PAS CONTENU

Fait, étiqueté : les briefs 001 à 004 étaient rédigés par un agent. Celui-ci est produit par un moteur. Le paramètre libre de la Section Macro — la grille de scénarios — n'est plus accessible à l'agent : il est déclaré en tête de fichier, symétrique par construction, et son empreinte SHA-256 est vérifiée avant chaque usage. Sur le brief 004, ce paramètre avait porté le ratio annoncé de 1,29:1 à 3,0:1.

---

## 3. M1 · M2 · M3 · M4 — ÉTAT DES SÉRIES (FAIT)

Toutes les valeurs sont des FAITS lus dans le dépôt. Le retard est compté en séances ouvrées depuis la date d'arrêté unique. Les couples obligatoires sont vérifiés par le rendu : ce bloc ne peut pas être émis si un membre d'un couple manque.

| série | rôle déclaré | valeur | date | retard | n obs | profondeur | pct 1 an | pct 5 ans | pct complet |
|---|---|---:|---|---:|---:|---:|---:|---:|---:|
| BAMLC0A0CM | risque_credit_ig | 0.96 | 2026-12-21 | 0 | 783 | 2.99 ans | 94.8 | REFUSÉ (insuffisante, -38 %) | 84.7 |
| BAMLH0A0HYM2 | risque_credit_hy | 3.57 | 2026-12-21 | 0 | 784 | 2.99 ans | 93.3 | REFUSÉ (insuffisante, -38 %) | 93.2 |
| CPIAUCSL | inflation_globale | 337.2 | 2026-11-01 | 50 | 119 | 9.92 ans | 91.7 | 98.3 | 99.2 |
| CPILFESL | inflation_sous_jacente | 340.7 | 2026-11-01 | 50 | 119 | 9.92 ans | 100.0 | 100.0 | 100.0 |
| DCOILBRENTEU | prix_energie | 83.33 | 2026-12-15 | 4 | 2529 | 9.96 ans | 30.2 | 52.0 | 75.0 |
| DCOILWTICO | prix_energie_wti | 77.73 | 2026-12-15 | 4 | 2493 | 9.97 ans | 27.8 | 48.0 | 72.4 |
| DEXJPUS | devise_usdjpy | 161.7 | 2026-12-18 | 1 | 2492 | 9.97 ans | 90.5 | 98.0 | 99.0 |
| DEXUSEU | devise_eurusd | 1.069 | 2026-12-18 | 1 | 2492 | 9.97 ans | 0.8 | 24.6 | 14.6 |
| DFF | politique_monetaire | 4.14 | 2026-12-21 | 0 | 3650 | 9.99 ans | 100.0 | 36.5 | 72.4 |
| DFII10 | taux_reel_10a | 2.87 | 2026-12-21 | 0 | 2496 | 9.98 ans | 91.7 | 98.3 | 99.2 |
| DGS10 | taux_nominal_10a | 5.02 | 2026-12-21 | 0 | 2496 | 9.98 ans | 88.1 | 97.6 | 98.8 |
| DGS2 | taux_nominal_2a | 4.86 | 2026-12-21 | 0 | 2496 | 9.98 ans | 98.0 | 90.7 | 95.3 |
| DGS30 | taux_nominal_30a | 5.41 | 2026-12-21 | 0 | 2496 | 9.98 ans | 90.1 | 98.0 | 99.0 |
| DTWEXBGS | dollar_large | 125.9 | 2026-12-18 | 1 | 2490 | 9.97 ans | 99.6 | 89.8 | 94.8 |
| INDPRO | activite_industrielle | 102.3 | 2026-11-01 | 50 | 120 | 9.92 ans | 83.3 | 96.7 | 93.3 |
| NASDAQ100 | prix_actions_tech | 2.79e+04 | 2026-12-21 | 0 | 2511 | 9.98 ans | 48.4 | 89.7 | 94.8 |
| OVXCLS | volatilite_implicite_petrole | 38.7 | 2026-12-21 | 0 | 2512 | 9.98 ans | 7.5 | 48.1 | 60.1 |
| PAYEMS | emploi | 1.592e+05 | 2026-11-01 | 50 | 120 | 9.92 ans | 91.7 | 98.3 | 99.2 |
| SP500 | prix_actions | 7349 | 2026-12-21 | 0 | 2510 | 9.98 ans | 46.4 | 89.3 | 94.6 |
| T10Y2Y | pente_courbe | 0.16 | 2026-12-21 | 0 | 2496 | 9.98 ans | 2.0 | 50.2 | 30.0 |
| T10YIE | point_mort_10a | 2.15 | 2026-12-21 | 0 | 2496 | 9.98 ans | 7.5 | 4.8 | 42.5 |
| T5YIFR | point_mort_5a5a | 2.17 | 2026-12-21 | 0 | 2496 | 9.98 ans | 31.7 | 17.0 | 46.8 |
| UNRATE | chomage | 4 | 2026-11-01 | 50 | 119 | 9.92 ans | 8.3 | 53.3 | 47.9 |
| VIXCLS | volatilite_implicite | 17 | 2026-12-21 | 0 | 2544 | 9.98 ans | 41.3 | 43.9 | 49.1 |
| VXDCLS | volatilite_implicite_dow | 14.44 | 2026-12-21 | 0 | 2513 | 9.98 ans | 23.0 | 30.1 | 33.8 |
| VXVCLS | volatilite_implicite_3m | 19.89 | 2026-12-21 | 0 | 2510 | 9.98 ans | 47.2 | 47.3 | 52.5 |

**Couples obligatoires contrôlés :** CPIAUCSL/CPILFESL, DGS10/DFII10, DGS10/T10YIE, BAMLH0A0HYM2/BAMLC0A0CM, UNRATE/PAYEMS, VIXCLS/SP500 — 0 manquement(s).

**Inflation en trois chiffres (contrôle 2, E-005).** Global +3.73 % sur un an (CPIAUCSL, 2026-11-01) · sous-jacent +2.93 % (CPILFESL) · **écart hors sous-jacent +81 pb**. Contribution énergie NON publiée : `CPIENGSL` est absente du dépôt. Lacune nommée avec le code FRED qui la comble (R-028) ; elle n'est pas présentée comme une limite de méthode. L'écart ci-dessus est l'écart global/sous-jacent, pas la contribution énergie.

---

## 4. IDENTITÉS COMPTABLES ET REDONDANCES (vérifiées numériquement)

| identité | vérifiable | n dates | résidu absolu max | tolérance | vérifiée |
|---|:---:|---:|---:|---:|:---:|
| T10YIE = DGS10 - DFII10 | oui | 2496 | 0.0000 | 0.02 | OUI |
| T10Y2Y = DGS10 - DGS2 | oui | 2496 | 0.0000 | 0.02 | OUI |

**Redondances détectées (11) — deux séries liées ne comptent jamais pour deux confirmations indépendantes :**

- identité comptable : T10YIE = DGS10 - DFII10 — T10YIE, DGS10, DFII10 (résidu max 0.0000)
- identité comptable : T10Y2Y = DGS10 - DGS2 — T10Y2Y, DGS10, DGS2 (résidu max 0.0000)
- corrélation des variations à 60 séances : BAMLC0A0CM / BAMLH0A0HYM2 = +0.940 sur 723 points (seuil 0.9)
- corrélation des variations à 60 séances : DGS10 / DGS30 = +0.966 sur 2436 points (seuil 0.9)
- corrélation des variations à 60 séances : INDPRO / PAYEMS = +0.916 sur 117 points (seuil 0.9)
- corrélation des variations à 60 séances : INDPRO / UNRATE = -0.920 sur 116 points (seuil 0.9)
- corrélation des variations à 60 séances : NASDAQ100 / SP500 = +0.905 sur 2450 points (seuil 0.9)
- corrélation des variations à 60 séances : PAYEMS / UNRATE = -0.983 sur 116 points (seuil 0.9)
- corrélation des variations à 60 séances : VIXCLS / VXDCLS = +0.929 sur 2450 points (seuil 0.9)
- corrélation des variations à 60 séances : VIXCLS / VXVCLS = +0.958 sur 2450 points (seuil 0.9)
- corrélation des variations à 60 séances : VXDCLS / VXVCLS = +0.933 sur 2450 points (seuil 0.9)

---

## 5. GRILLE, σ MESURÉ, ET DOUBLE CONFRONTATION DES PROBABILITÉS

σ est **mesuré** sur chaque série, jamais choisi. Les probabilités sont les **fréquences historiques** dans chaque bande, jamais un jugement. L'effectif de chaque bande est publié ; sous 20 observations la bande est déclarée NON ESTIMABLE. La colonne « emp./gauss. » est la double confrontation exigée par §11.5 : tout écart supérieur à un facteur 2 est déclaré (⚠).

**BAMLH0A0HYM2** (niveau) — σ à 60 pas = **0.47734** · estimateurs croisés : racine-h 0.54088, blocs disjoints 0.41897 (écart relatif 29.1 %) · dérive d'échantillon +0.00162 (+0.00 σ) · 724 variations chevauchantes, 12 blocs indépendants · 2023-12-26 → 2026-12-21

| kσ | borne basse | borne haute | n | n indép. | p empirique | p gaussienne | emp./gauss. | estimable |
|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| -2.0 | −∞ | -0.7160 | 33 | 1 | 0.0456 | 0.0668 | 0.68 | oui |
| -1.0 | -0.7160 | -0.3580 | 85 | 1 | 0.1174 | 0.1598 | 0.73 | oui |
| -0.5 | -0.3580 | -0.1193 | 189 | 3 | 0.2610 | 0.1747 | 1.49 | oui |
| +0.0 | -0.1193 | +0.1193 | 195 | 3 | 0.2693 | 0.1974 | 1.36 | oui |
| +0.5 | +0.1193 | +0.3580 | 89 | 1 | 0.1229 | 0.1747 | 0.70 | oui |
| +1.0 | +0.3580 | +0.7160 | 77 | 1 | 0.1064 | 0.1598 | 0.67 | oui |
| +2.0 | +0.7160 | +∞ | 56 | 1 | 0.0773 | 0.0668 | 1.16 | oui |

**DCOILBRENTEU** (log) — σ à 60 pas = **0.24966** · estimateurs croisés : racine-h 0.25210, blocs disjoints 0.28640 (écart relatif 14.7 %) · dérive d'échantillon +0.01661 (+0.07 σ) · 2469 variations chevauchantes, 41 blocs indépendants · 2016-12-28 → 2026-12-15

| kσ | borne basse | borne haute | n | n indép. | p empirique | p gaussienne | emp./gauss. | estimable |
|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| -2.0 | −∞ | -0.3745 | 83 | 1 | 0.0336 | 0.0668 | 0.50 | oui |
| -1.0 | -0.3745 | -0.1872 | 162 | 3 | 0.0656 | 0.1598 | 0.41 ⚠ | oui |
| -0.5 | -0.1872 | -0.0624 | 495 | 8 | 0.2005 | 0.1747 | 1.15 | oui |
| +0.0 | -0.0624 | +0.0624 | 782 | 13 | 0.3167 | 0.1974 | 1.60 | oui |
| +0.5 | +0.0624 | +0.1872 | 589 | 10 | 0.2386 | 0.1747 | 1.37 | oui |
| +1.0 | +0.1872 | +0.3745 | 216 | 4 | 0.0875 | 0.1598 | 0.55 | oui |
| +2.0 | +0.3745 | +∞ | 142 | 2 | 0.0575 | 0.0668 | 0.86 | oui |

**DCOILWTICO** — non scénarisable : convention log inapplicable : 1 observation(s) non strictement positive(s), minimum -36.98 le 2020-04-20. Le prix a été négatif : aucun log-rendement n'existe. La série est déclarée NON SCÉNARISABLE plutôt que corrigée en silence.

**DEXJPUS** (log) — σ à 60 pas = **0.04130** · estimateurs croisés : racine-h 0.04311, blocs disjoints 0.04186 (écart relatif 4.4 %) · dérive d'échantillon +0.00822 (+0.20 σ) · 2432 variations chevauchantes, 41 blocs indépendants · 2016-12-27 → 2026-12-18

| kσ | borne basse | borne haute | n | n indép. | p empirique | p gaussienne | emp./gauss. | estimable |
|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| -2.0 | −∞ | -0.0620 | 108 | 2 | 0.0444 | 0.0668 | 0.66 | oui |
| -1.0 | -0.0620 | -0.0310 | 242 | 4 | 0.0995 | 0.1598 | 0.62 | oui |
| -0.5 | -0.0310 | -0.0103 | 390 | 6 | 0.1604 | 0.1747 | 0.92 | oui |
| +0.0 | -0.0103 | +0.0103 | 495 | 8 | 0.2035 | 0.1974 | 1.03 | oui |
| +0.5 | +0.0103 | +0.0310 | 528 | 9 | 0.2171 | 0.1747 | 1.24 | oui |
| +1.0 | +0.0310 | +0.0620 | 481 | 8 | 0.1978 | 0.1598 | 1.24 | oui |
| +2.0 | +0.0620 | +∞ | 188 | 3 | 0.0773 | 0.0668 | 1.16 | oui |

**DEXUSEU** (log) — σ à 60 pas = **0.03489** · estimateurs croisés : racine-h 0.03427, blocs disjoints 0.03454 (écart relatif 1.8 %) · dérive d'échantillon +0.00099 (+0.03 σ) · 2432 variations chevauchantes, 41 blocs indépendants · 2016-12-27 → 2026-12-18

| kσ | borne basse | borne haute | n | n indép. | p empirique | p gaussienne | emp./gauss. | estimable |
|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| -2.0 | −∞ | -0.0523 | 145 | 2 | 0.0596 | 0.0668 | 0.89 | oui |
| -1.0 | -0.0523 | -0.0262 | 319 | 5 | 0.1312 | 0.1598 | 0.82 | oui |
| -0.5 | -0.0262 | -0.0087 | 511 | 9 | 0.2101 | 0.1747 | 1.20 | oui |
| +0.0 | -0.0087 | +0.0087 | 611 | 10 | 0.2512 | 0.1974 | 1.27 | oui |
| +0.5 | +0.0087 | +0.0262 | 332 | 6 | 0.1365 | 0.1747 | 0.78 | oui |
| +1.0 | +0.0262 | +0.0523 | 295 | 5 | 0.1213 | 0.1598 | 0.76 | oui |
| +2.0 | +0.0523 | +∞ | 219 | 4 | 0.0900 | 0.0668 | 1.35 | oui |

**DGS10** (niveau) — σ à 60 pas = **0.42169** · estimateurs croisés : racine-h 0.41624, blocs disjoints 0.39239 (écart relatif 7.5 %) · dérive d'échantillon +0.06384 (+0.15 σ) · 2436 variations chevauchantes, 41 blocs indépendants · 2016-12-27 → 2026-12-21

| kσ | borne basse | borne haute | n | n indép. | p empirique | p gaussienne | emp./gauss. | estimable |
|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| -2.0 | −∞ | -0.6325 | 123 | 2 | 0.0505 | 0.0668 | 0.76 | oui |
| -1.0 | -0.6325 | -0.3163 | 284 | 5 | 0.1166 | 0.1598 | 0.73 | oui |
| -0.5 | -0.3163 | -0.1054 | 371 | 6 | 0.1523 | 0.1747 | 0.87 | oui |
| +0.0 | -0.1054 | +0.1054 | 519 | 9 | 0.2131 | 0.1974 | 1.08 | oui |
| +0.5 | +0.1054 | +0.3163 | 563 | 9 | 0.2311 | 0.1747 | 1.32 | oui |
| +1.0 | +0.3163 | +0.6325 | 375 | 6 | 0.1539 | 0.1598 | 0.96 | oui |
| +2.0 | +0.6325 | +∞ | 201 | 3 | 0.0825 | 0.0668 | 1.24 | oui |

**DGS2** (niveau) — σ à 60 pas = **0.49801** · estimateurs croisés : racine-h 0.42579, blocs disjoints 0.50501 (écart relatif 18.6 %) · dérive d'échantillon +0.08631 (+0.17 σ) · 2436 variations chevauchantes, 41 blocs indépendants · 2016-12-27 → 2026-12-21

| kσ | borne basse | borne haute | n | n indép. | p empirique | p gaussienne | emp./gauss. | estimable |
|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| -2.0 | −∞ | -0.7470 | 115 | 2 | 0.0472 | 0.0668 | 0.71 | oui |
| -1.0 | -0.7470 | -0.3735 | 228 | 4 | 0.0936 | 0.1598 | 0.59 | oui |
| -0.5 | -0.3735 | -0.1245 | 323 | 5 | 0.1326 | 0.1747 | 0.76 | oui |
| +0.0 | -0.1245 | +0.1245 | 734 | 12 | 0.3013 | 0.1974 | 1.53 | oui |
| +0.5 | +0.1245 | +0.3735 | 459 | 8 | 0.1884 | 0.1747 | 1.08 | oui |
| +1.0 | +0.3735 | +0.7470 | 376 | 6 | 0.1544 | 0.1598 | 0.97 | oui |
| +2.0 | +0.7470 | +∞ | 201 | 3 | 0.0825 | 0.0668 | 1.24 | oui |

**DGS30** (niveau) — σ à 60 pas = **0.36365** · estimateurs croisés : racine-h 0.39207, blocs disjoints 0.33506 (écart relatif 17.0 %) · dérive d'échantillon +0.05790 (+0.16 σ) · 2436 variations chevauchantes, 41 blocs indépendants · 2016-12-27 → 2026-12-21

| kσ | borne basse | borne haute | n | n indép. | p empirique | p gaussienne | emp./gauss. | estimable |
|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| -2.0 | −∞ | -0.5455 | 128 | 2 | 0.0525 | 0.0668 | 0.79 | oui |
| -1.0 | -0.5455 | -0.2727 | 276 | 5 | 0.1133 | 0.1598 | 0.71 | oui |
| -0.5 | -0.2727 | -0.0909 | 338 | 6 | 0.1388 | 0.1747 | 0.79 | oui |
| +0.0 | -0.0909 | +0.0909 | 619 | 10 | 0.2541 | 0.1974 | 1.29 | oui |
| +0.5 | +0.0909 | +0.2727 | 482 | 8 | 0.1979 | 0.1747 | 1.13 | oui |
| +1.0 | +0.2727 | +0.5455 | 386 | 6 | 0.1585 | 0.1598 | 0.99 | oui |
| +2.0 | +0.5455 | +∞ | 207 | 3 | 0.0850 | 0.0668 | 1.27 | oui |

**DTWEXBGS** (log) — σ à 60 pas = **0.02610** · estimateurs croisés : racine-h 0.02375, blocs disjoints 0.02576 (écart relatif 9.9 %) · dérive d'échantillon +0.00121 (+0.05 σ) · 2430 variations chevauchantes, 40 blocs indépendants · 2016-12-27 → 2026-12-18

| kσ | borne basse | borne haute | n | n indép. | p empirique | p gaussienne | emp./gauss. | estimable |
|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| -2.0 | −∞ | -0.0391 | 159 | 3 | 0.0654 | 0.0668 | 0.98 | oui |
| -1.0 | -0.0391 | -0.0196 | 378 | 6 | 0.1556 | 0.1598 | 0.97 | oui |
| -0.5 | -0.0196 | -0.0065 | 352 | 6 | 0.1449 | 0.1747 | 0.83 | oui |
| +0.0 | -0.0065 | +0.0065 | 544 | 9 | 0.2239 | 0.1974 | 1.13 | oui |
| +0.5 | +0.0065 | +0.0196 | 475 | 8 | 0.1955 | 0.1747 | 1.12 | oui |
| +1.0 | +0.0196 | +0.0391 | 304 | 5 | 0.1251 | 0.1598 | 0.78 | oui |
| +2.0 | +0.0391 | +∞ | 218 | 4 | 0.0897 | 0.0668 | 1.34 | oui |

**NASDAQ100** (log) — σ à 60 pas = **0.08997** · estimateurs croisés : racine-h 0.11385, blocs disjoints 0.08037 (écart relatif 41.7 %) · dérive d'échantillon +0.04143 (+0.46 σ) · 2451 variations chevauchantes, 41 blocs indépendants · 2016-12-27 → 2026-12-21

| kσ | borne basse | borne haute | n | n indép. | p empirique | p gaussienne | emp./gauss. | estimable |
|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| -2.0 | −∞ | -0.1350 | 107 | 2 | 0.0437 | 0.0668 | 0.65 | oui |
| -1.0 | -0.1350 | -0.0675 | 193 | 3 | 0.0787 | 0.1598 | 0.49 ⚠ | oui |
| -0.5 | -0.0675 | -0.0225 | 194 | 3 | 0.0792 | 0.1747 | 0.45 ⚠ | oui |
| +0.0 | -0.0225 | +0.0225 | 362 | 6 | 0.1477 | 0.1974 | 0.75 | oui |
| +0.5 | +0.0225 | +0.0675 | 604 | 10 | 0.2464 | 0.1747 | 1.41 | oui |
| +1.0 | +0.0675 | +0.1350 | 683 | 11 | 0.2787 | 0.1598 | 1.74 | oui |
| +2.0 | +0.1350 | +∞ | 308 | 5 | 0.1257 | 0.0668 | 1.88 | oui |

**SP500** (log) — σ à 60 pas = **0.06971** · estimateurs croisés : racine-h 0.08983, blocs disjoints 0.06390 (écart relatif 40.6 %) · dérive d'échantillon +0.02868 (+0.41 σ) · 2450 variations chevauchantes, 41 blocs indépendants · 2016-12-27 → 2026-12-21

| kσ | borne basse | borne haute | n | n indép. | p empirique | p gaussienne | emp./gauss. | estimable |
|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| -2.0 | −∞ | -0.1046 | 116 | 2 | 0.0473 | 0.0668 | 0.71 | oui |
| -1.0 | -0.1046 | -0.0523 | 173 | 3 | 0.0706 | 0.1598 | 0.44 ⚠ | oui |
| -0.5 | -0.0523 | -0.0174 | 191 | 3 | 0.0780 | 0.1747 | 0.45 ⚠ | oui |
| +0.0 | -0.0174 | +0.0174 | 303 | 5 | 0.1237 | 0.1974 | 0.63 | oui |
| +0.5 | +0.0174 | +0.0523 | 757 | 13 | 0.3090 | 0.1747 | 1.77 | oui |
| +1.0 | +0.0523 | +0.1046 | 706 | 12 | 0.2882 | 0.1598 | 1.80 | oui |
| +2.0 | +0.1046 | +∞ | 204 | 3 | 0.0833 | 0.0668 | 1.25 | oui |

**VIXCLS** (log) — σ à 60 pas = **0.34833** · estimateurs croisés : racine-h 0.62570, blocs disjoints 0.30531 (écart relatif 104.9 %) · dérive d'échantillon +0.01284 (+0.04 σ) · 2484 variations chevauchantes, 41 blocs indépendants · 2016-12-27 → 2026-12-21

| kσ | borne basse | borne haute | n | n indép. | p empirique | p gaussienne | emp./gauss. | estimable |
|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| -2.0 | −∞ | -0.5225 | 73 | 1 | 0.0294 | 0.0668 | 0.44 ⚠ | oui |
| -1.0 | -0.5225 | -0.2612 | 371 | 6 | 0.1494 | 0.1598 | 0.93 | oui |
| -0.5 | -0.2612 | -0.0871 | 596 | 10 | 0.2399 | 0.1747 | 1.37 | oui |
| +0.0 | -0.0871 | +0.0871 | 610 | 10 | 0.2456 | 0.1974 | 1.24 | oui |
| +0.5 | +0.0871 | +0.2612 | 387 | 6 | 0.1558 | 0.1747 | 0.89 | oui |
| +1.0 | +0.2612 | +0.5225 | 261 | 4 | 0.1051 | 0.1598 | 0.66 | oui |
| +2.0 | +0.5225 | +∞ | 186 | 3 | 0.0749 | 0.0668 | 1.12 | oui |

---

## 6. TEST D'ASYMÉTRIE — DÉFINITION UNIQUE (R-030), L'ESPÉRANCE DÉCIDE

> Test d'admission : **espérance calculée sur la grille symétrique complète, les deux queues incluses**. Le rapport gain maximal / perte maximale est publié **pour information** et ne peut fonder aucune admission seul (T-001, faute E-018). Le rapport gain maximal / perte du scénario central est **interdit**. Une seule formulation, appliquée à tous les candidats, position détenue comprise.

| candidat | verdict | espérance % NAV | sans dérive | 1re moitié | 2e moitié | gain max | perte max | ratio (info) | critères échoués |
|---|:---:|---:|---:|---:|---:|---:|---:|---:|---|
| M005-DCOILBRENTEU-HAUSSE-ALIGNE | REFUSEE | +0.261 | +0.129 | +0.250 | +0.139 | +5.10 | -3.22 | 1.58:1 | 16_arete_conditionnelle_mesuree |
| M005-DCOILBRENTEU-HAUSSE-CONTRARIEN | REFUSEE | +0.261 | +0.129 | +0.250 | +0.139 | +5.10 | -3.22 | 1.58:1 | 16_arete_conditionnelle_mesuree |
| M005-DCOILBRENTEU-BAISSE-ALIGNE | REFUSEE | -0.261 | -0.129 | -0.250 | -0.139 | +3.22 | -5.10 | 0.63:1 | 11_invalidation_non_deja_survenue, 12_esperance_positive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DCOILBRENTEU-BAISSE-CONTRARIEN | REFUSEE | -0.261 | -0.129 | -0.250 | -0.139 | +3.22 | -5.10 | 0.63:1 | 11_invalidation_non_deja_survenue, 12_esperance_positive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DCOILWTICO-HAUSSE-ALIGNE | REFUSEE | n/d | n/d | n/d | n/d | n/d | n/d | n/d | 5_bandes_estimables, 12_esperance_positive, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DCOILWTICO-HAUSSE-CONTRARIEN | REFUSEE | n/d | n/d | n/d | n/d | n/d | n/d | n/d | 5_bandes_estimables, 12_esperance_positive, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DCOILWTICO-BAISSE-ALIGNE | REFUSEE | n/d | n/d | n/d | n/d | n/d | n/d | n/d | 5_bandes_estimables, 11_invalidation_non_deja_survenue, 12_esperance_positive, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DCOILWTICO-BAISSE-CONTRARIEN | REFUSEE | n/d | n/d | n/d | n/d | n/d | n/d | n/d | 5_bandes_estimables, 11_invalidation_non_deja_survenue, 12_esperance_positive, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DEXJPUS-HAUSSE-ALIGNE | REFUSEE | -0.009 | -0.072 | -0.076 | +0.030 | +0.61 | -0.71 | 0.86:1 | 8_confirmations_independantes, 9_test_execute_et_vrai, 10_invalidation_fait_date, 11_invalidation_non_deja_survenue, 12_esperance_positive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DEXJPUS-HAUSSE-CONTRARIEN | REFUSEE | -0.009 | -0.072 | -0.076 | +0.030 | +0.61 | -0.71 | 0.86:1 | 10_invalidation_fait_date, 11_invalidation_non_deja_survenue, 12_esperance_positive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DEXJPUS-BAISSE-ALIGNE | REFUSEE | +0.009 | +0.072 | +0.076 | -0.030 | +0.71 | -0.61 | 1.17:1 | 10_invalidation_fait_date, 11_invalidation_non_deja_survenue, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DEXJPUS-BAISSE-CONTRARIEN | REFUSEE | +0.009 | +0.072 | +0.076 | -0.030 | +0.71 | -0.61 | 1.17:1 | 8_confirmations_independantes, 9_test_execute_et_vrai, 10_invalidation_fait_date, 11_invalidation_non_deja_survenue, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DEXUSEU-HAUSSE-ALIGNE | REFUSEE | -0.070 | -0.079 | -0.042 | -0.084 | +0.50 | -0.62 | 0.81:1 | 10_invalidation_fait_date, 11_invalidation_non_deja_survenue, 12_esperance_positive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DEXUSEU-HAUSSE-CONTRARIEN | REFUSEE | -0.070 | -0.079 | -0.042 | -0.084 | +0.50 | -0.62 | 0.81:1 | 8_confirmations_independantes, 9_test_execute_et_vrai, 10_invalidation_fait_date, 11_invalidation_non_deja_survenue, 12_esperance_positive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DEXUSEU-BAISSE-ALIGNE | REFUSEE | +0.070 | +0.079 | +0.042 | +0.084 | +0.62 | -0.50 | 1.24:1 | 8_confirmations_independantes, 9_test_execute_et_vrai, 10_invalidation_fait_date, 11_invalidation_non_deja_survenue, 16_arete_conditionnelle_mesuree |
| M005-DEXUSEU-BAISSE-CONTRARIEN | REFUSEE | +0.070 | +0.079 | +0.042 | +0.084 | +0.62 | -0.50 | 1.24:1 | 10_invalidation_fait_date, 11_invalidation_non_deja_survenue, 16_arete_conditionnelle_mesuree |
| M005-DGS10-HAUSSE-ALIGNE | REFUSEE | +0.016 | -0.019 | -0.045 | +0.063 | +0.49 | -0.56 | 0.87:1 | 11_invalidation_non_deja_survenue, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DGS10-HAUSSE-CONTRARIEN | REFUSEE | +0.016 | -0.019 | -0.045 | +0.063 | +0.49 | -0.56 | 0.87:1 | 11_invalidation_non_deja_survenue, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DGS10-BAISSE-ALIGNE | REFUSEE | -0.016 | +0.019 | +0.045 | -0.063 | +0.56 | -0.49 | 1.15:1 | 12_esperance_positive, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DGS10-BAISSE-CONTRARIEN | REFUSEE | -0.016 | +0.019 | +0.045 | -0.063 | +0.56 | -0.49 | 1.15:1 | 12_esperance_positive, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DGS2-HAUSSE-ALIGNE | REFUSEE | -0.002 | -0.013 | -0.018 | +0.007 | +0.13 | -0.17 | 0.81:1 | 11_invalidation_non_deja_survenue, 12_esperance_positive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DGS2-HAUSSE-CONTRARIEN | REFUSEE | -0.002 | -0.013 | -0.018 | +0.007 | +0.13 | -0.17 | 0.81:1 | 11_invalidation_non_deja_survenue, 12_esperance_positive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DGS2-BAISSE-ALIGNE | REFUSEE | +0.002 | +0.013 | +0.018 | -0.007 | +0.17 | -0.13 | 1.23:1 | 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DGS2-BAISSE-CONTRARIEN | REFUSEE | +0.002 | +0.013 | +0.018 | -0.007 | +0.17 | -0.13 | 1.23:1 | 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DGS30-HAUSSE-ALIGNE | REFUSEE | +0.020 | -0.036 | -0.100 | +0.126 | +0.77 | -0.96 | 0.80:1 | 11_invalidation_non_deja_survenue, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DGS30-HAUSSE-CONTRARIEN | REFUSEE | +0.020 | -0.036 | -0.100 | +0.126 | +0.77 | -0.96 | 0.80:1 | 11_invalidation_non_deja_survenue, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DGS30-BAISSE-ALIGNE | REFUSEE | -0.020 | +0.036 | +0.100 | -0.126 | +0.96 | -0.77 | 1.24:1 | 12_esperance_positive, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DGS30-BAISSE-CONTRARIEN | REFUSEE | -0.020 | +0.036 | +0.100 | -0.126 | +0.96 | -0.77 | 1.24:1 | 12_esperance_positive, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DTWEXBGS-HAUSSE-ALIGNE | REFUSEE | -0.067 | -0.077 | -0.086 | -0.050 | +0.35 | -0.49 | 0.72:1 | 8_confirmations_independantes, 9_test_execute_et_vrai, 10_invalidation_fait_date, 11_invalidation_non_deja_survenue, 12_esperance_positive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DTWEXBGS-HAUSSE-CONTRARIEN | REFUSEE | -0.067 | -0.077 | -0.086 | -0.050 | +0.35 | -0.49 | 0.72:1 | 10_invalidation_fait_date, 11_invalidation_non_deja_survenue, 12_esperance_positive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DTWEXBGS-BAISSE-ALIGNE | REFUSEE | +0.067 | +0.077 | +0.086 | +0.050 | +0.49 | -0.35 | 1.39:1 | 10_invalidation_fait_date, 11_invalidation_non_deja_survenue, 16_arete_conditionnelle_mesuree |
| M005-DTWEXBGS-BAISSE-CONTRARIEN | REFUSEE | +0.067 | +0.077 | +0.086 | +0.050 | +0.49 | -0.35 | 1.39:1 | 8_confirmations_independantes, 9_test_execute_et_vrai, 10_invalidation_fait_date, 11_invalidation_non_deja_survenue, 16_arete_conditionnelle_mesuree |
| M005-NASDAQ100-HAUSSE-ALIGNE | REFUSEE | +0.280 | -0.040 | +0.442 | +0.202 | +1.50 | -1.40 | 1.07:1 | 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree |
| M005-NASDAQ100-HAUSSE-CONTRARIEN | REFUSEE | +0.280 | -0.040 | +0.442 | +0.202 | +1.50 | -1.40 | 1.07:1 | 8_confirmations_independantes, 9_test_execute_et_vrai, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree |
| M005-NASDAQ100-BAISSE-ALIGNE | REFUSEE | -0.280 | +0.040 | -0.442 | -0.202 | +1.40 | -1.50 | 0.93:1 | 8_confirmations_independantes, 9_test_execute_et_vrai, 11_invalidation_non_deja_survenue, 12_esperance_positive, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-NASDAQ100-BAISSE-CONTRARIEN | REFUSEE | -0.280 | +0.040 | -0.442 | -0.202 | +1.40 | -1.50 | 0.93:1 | 11_invalidation_non_deja_survenue, 12_esperance_positive, 13_esperance_non_portee_par_derive, 14_esperance_stable_dans_le_temps |
| M005-SP500-HAUSSE-ALIGNE | REFUSEE | +0.166 | -0.048 | +0.204 | +0.154 | +1.12 | -1.12 | 1.00:1 | 8_confirmations_independantes, 9_test_execute_et_vrai, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree |
| M005-SP500-HAUSSE-CONTRARIEN | REFUSEE | +0.166 | -0.048 | +0.204 | +0.154 | +1.12 | -1.12 | 1.00:1 | 8_confirmations_independantes, 9_test_execute_et_vrai, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree |
| M005-SP500-BAISSE-ALIGNE | REFUSEE | -0.166 | +0.048 | -0.204 | -0.154 | +1.12 | -1.12 | 1.00:1 | 8_confirmations_independantes, 9_test_execute_et_vrai, 11_invalidation_non_deja_survenue, 12_esperance_positive, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-SP500-BAISSE-CONTRARIEN | REFUSEE | -0.166 | +0.048 | -0.204 | -0.154 | +1.12 | -1.12 | 1.00:1 | 8_confirmations_independantes, 9_test_execute_et_vrai, 11_invalidation_non_deja_survenue, 12_esperance_positive, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |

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

- `BAMLC0A0CM` : percentile REFUSÉ sur 5 ans — profondeur réelle 783 obs / 2.99 ans (début 2023-12-26). R-011 : un percentile calculé sur une série tronquée est sans valeur.
- `BAMLH0A0HYM2` : percentile REFUSÉ sur 5 ans — profondeur réelle 784 obs / 2.99 ans (début 2023-12-26). R-011 : un percentile calculé sur une série tronquée est sans valeur.
- `BAMLH0A0HYM2` : instrument NON ADMISSIBLE — P&L non calculable depuis le dépôt : l'OAS est un spread, et le dépôt ne contient pas le rendement de l'indice, donc pas la duration de spread. Aucune valeur ne peut être produite sans un chiffre extérieur aux données (E-002).
- `BAMLC0A0CM` : instrument NON ADMISSIBLE — P&L non calculable depuis le dépôt : l'OAS est un spread, et le dépôt ne contient pas le rendement de l'indice, donc pas la duration de spread. Aucune valeur ne peut être produite sans un chiffre extérieur aux données (E-002).
- Retards sur la date d'arrêté unique (E-014) : DCOILBRENTEU 4 séance(s), DCOILWTICO 4 séance(s), DEXJPUS 1 séance(s), DEXUSEU 1 séance(s), DTWEXBGS 1 séance(s)

**Vérification tierce (R-032) : NON SATISFAITE pour ce brief.** Le moteur ne dispose d'aucune source extérieure au dépôt. Trois estimateurs **internes** de σ sont publiés côte à côte au §5 ; ce sont des contrôles de cohérence interne, **pas** une vérification tierce, et ils ne sont pas présentés comme telle.

**Ce que ce moteur ne peut pas faire.** Il ne prouve aucune capacité prédictive : la règle de confirmation est une règle de percentile, déclarée et symétrique, pas un modèle validé hors échantillon. Il ne corrige pas la multiplicité : 40 candidats sont évalués et aucune pénalité de sélection n'est appliquée à l'espérance — c'est une limite déclarée, pas un oubli. Il ne voit ni les événements politiques, ni les décisions de banques centrales : le dépôt ne contient que des séries FRED, et toute affirmation de politique monétaire non adossée à `DFF` est refusée (critère 15, faute E-006).

---

*Fin du brief 005. Produit mécaniquement. Ne constitue pas un conseil en investissement.*