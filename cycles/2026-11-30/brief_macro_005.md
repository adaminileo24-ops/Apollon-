# BRIEF MACRO n° 005 — arrêté au 2026-11-25

*Produit par `apollon_macro.py` le 2026-11-30T16:54:52+00:00. Aucune valeur de ce document n'est saisie à la main : chacune porte sa série, sa date et sa profondeur. Bloc à copier tel quel.*

**Grille de scénarios (R-029, §11), déclarée avant toute lecture de données et empreintée :** `[-2.0, -1.0, -0.5, 0.0, 0.5, 1.0, 2.0]` · empreinte SHA-256 `6aaeb3863c875923…` · symétrique : True · horizon 60 séances (3 mois pour les séries mensuelles).

---

## 1. CONCLUSION, ÉNONCÉE D'ABORD

**40 candidats déclarés d'avance (10 instruments × 2 directions × 2 règles de confirmation). 40 évalués. 0 thèse(s) survivent aux quinze critères.**

**Abstention. Aucune thèse ne survit.** Ce n'est pas un silence : c'est un résultat, produit par le même portier que celui qui aurait admis une thèse. Le détail des échecs, critère par critère, figure au §6. La Section Macro ne transmet rien à la Section Risque ce cycle.

**Position détenue (contrôle 9, E-020) — 100 % cash, testée sur la même grille.** Espérance excédentaire du cash : +0.000 % de NAV. Référence 60/40 : +1.259 % (hors dérive : -0.223 %). **Écart du cash contre la référence : -1.259 % de NAV** sur 60 séances.

---

## 2. CE QUI A CHANGÉ — MÉCANISME, PAS CONTENU

Fait, étiqueté : les briefs 001 à 004 étaient rédigés par un agent. Celui-ci est produit par un moteur. Le paramètre libre de la Section Macro — la grille de scénarios — n'est plus accessible à l'agent : il est déclaré en tête de fichier, symétrique par construction, et son empreinte SHA-256 est vérifiée avant chaque usage. Sur le brief 004, ce paramètre avait porté le ratio annoncé de 1,29:1 à 3,0:1.

---

## 3. M1 · M2 · M3 · M4 — ÉTAT DES SÉRIES (FAIT)

Toutes les valeurs sont des FAITS lus dans le dépôt. Le retard est compté en séances ouvrées depuis la date d'arrêté unique. Les couples obligatoires sont vérifiés par le rendu : ce bloc ne peut pas être émis si un membre d'un couple manque.

| série | rôle déclaré | valeur | date | retard | n obs | profondeur | pct 1 an | pct 5 ans | pct complet |
|---|---|---:|---|---:|---:|---:|---:|---:|---:|
| BAMLC0A0CM | risque_credit_ig | 0.99 | 2026-11-25 | 0 | 781 | 2.98 ans | 100.0 | REFUSÉ (insuffisante, -38 %) | 88.5 |
| BAMLH0A0HYM2 | risque_credit_hy | 3.77 | 2026-11-25 | 0 | 782 | 2.98 ans | 100.0 | REFUSÉ (insuffisante, -38 %) | 97.2 |
| CPIAUCSL | inflation_globale | 337.5 | 2026-10-01 | 55 | 118 | 9.83 ans | 100.0 | 100.0 | 100.0 |
| CPILFESL | inflation_sous_jacente | 339.9 | 2026-10-01 | 55 | 118 | 9.83 ans | 100.0 | 100.0 | 100.0 |
| DCOILBRENTEU | prix_energie | 91.8 | 2026-11-24 | 1 | 2530 | 9.98 ans | 44.4 | 72.7 | 86.4 |
| DCOILWTICO | prix_energie_wti | 82.24 | 2026-11-24 | 1 | 2495 | 9.98 ans | 38.9 | 63.7 | 81.1 |
| DEXJPUS | devise_usdjpy | 158.8 | 2026-11-20 | 3 | 2489 | 9.97 ans | 57.1 | 90.3 | 95.1 |
| DEXUSEU | devise_eurusd | 1.098 | 2026-11-20 | 3 | 2489 | 9.97 ans | 1.2 | 54.5 | 34.9 |
| DFF | politique_monetaire | 3.88 | 2026-11-25 | 0 | 3646 | 9.98 ans | 100.0 | 30.1 | 70.8 |
| DFII10 | taux_reel_10a | 2.73 | 2026-11-25 | 0 | 2495 | 9.98 ans | 88.1 | 97.6 | 98.8 |
| DGS10 | taux_nominal_10a | 4.85 | 2026-11-25 | 0 | 2495 | 9.98 ans | 79.8 | 95.3 | 97.6 |
| DGS2 | taux_nominal_2a | 4.61 | 2026-11-25 | 0 | 2495 | 9.98 ans | 82.9 | 78.8 | 89.3 |
| DGS30 | taux_nominal_30a | 5.24 | 2026-11-25 | 0 | 2495 | 9.98 ans | 74.6 | 94.9 | 97.4 |
| DTWEXBGS | dollar_large | 123.6 | 2026-11-20 | 3 | 2487 | 9.97 ans | 100.0 | 82.9 | 90.6 |
| INDPRO | activite_industrielle | 102.2 | 2026-10-01 | 55 | 119 | 9.83 ans | 91.7 | 98.3 | 94.1 |
| NASDAQ100 | prix_actions_tech | 2.605e+04 | 2026-11-25 | 0 | 2510 | 9.98 ans | 38.5 | 87.6 | 93.8 |
| OVXCLS | volatilite_implicite_petrole | 48.04 | 2026-11-25 | 0 | 2511 | 9.98 ans | 28.2 | 71.4 | 79.7 |
| PAYEMS | emploi | 1.593e+05 | 2026-10-01 | 55 | 119 | 9.83 ans | 100.0 | 100.0 | 100.0 |
| SP500 | prix_actions | 7183 | 2026-11-25 | 0 | 2509 | 9.98 ans | 43.3 | 88.7 | 94.3 |
| T10Y2Y | pente_courbe | 0.24 | 2026-11-25 | 0 | 2495 | 9.98 ans | 1.2 | 53.8 | 39.0 |
| T10YIE | point_mort_10a | 2.12 | 2026-11-25 | 0 | 2495 | 9.98 ans | 0.8 | 2.5 | 40.2 |
| T5YIFR | point_mort_5a5a | 2.11 | 2026-11-25 | 0 | 2495 | 9.98 ans | 6.0 | 6.3 | 35.8 |
| UNRATE | chomage | 4.1 | 2026-10-01 | 55 | 118 | 9.83 ans | 25.0 | 66.7 | 56.8 |
| VIXCLS | volatilite_implicite | 28.29 | 2026-11-25 | 0 | 2542 | 9.98 ans | 98.0 | 92.5 | 91.8 |
| VXDCLS | volatilite_implicite_dow | 22.72 | 2026-11-25 | 0 | 2512 | 9.98 ans | 92.1 | 86.8 | 83.8 |
| VXVCLS | volatilite_implicite_3m | 26.29 | 2026-11-25 | 0 | 2509 | 9.98 ans | 95.6 | 85.2 | 83.5 |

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
- corrélation des variations à 60 séances : BAMLC0A0CM / BAMLH0A0HYM2 = +0.938 sur 721 points (seuil 0.9)
- corrélation des variations à 60 séances : DGS10 / DGS30 = +0.966 sur 2435 points (seuil 0.9)
- corrélation des variations à 60 séances : INDPRO / PAYEMS = +0.916 sur 116 points (seuil 0.9)
- corrélation des variations à 60 séances : INDPRO / UNRATE = -0.920 sur 115 points (seuil 0.9)
- corrélation des variations à 60 séances : NASDAQ100 / SP500 = +0.904 sur 2449 points (seuil 0.9)
- corrélation des variations à 60 séances : PAYEMS / UNRATE = -0.983 sur 115 points (seuil 0.9)
- corrélation des variations à 60 séances : VIXCLS / VXDCLS = +0.929 sur 2449 points (seuil 0.9)
- corrélation des variations à 60 séances : VIXCLS / VXVCLS = +0.958 sur 2449 points (seuil 0.9)
- corrélation des variations à 60 séances : VXDCLS / VXVCLS = +0.933 sur 2449 points (seuil 0.9)

---

## 5. GRILLE, σ MESURÉ, ET DOUBLE CONFRONTATION DES PROBABILITÉS

σ est **mesuré** sur chaque série, jamais choisi. Les probabilités sont les **fréquences historiques** dans chaque bande, jamais un jugement. L'effectif de chaque bande est publié ; sous 20 observations la bande est déclarée NON ESTIMABLE. La colonne « emp./gauss. » est la double confrontation exigée par §11.5 : tout écart supérieur à un facteur 2 est déclaré (⚠).

**BAMLH0A0HYM2** (niveau) — σ à 60 pas = **0.45667** · estimateurs croisés : racine-h 0.54278, blocs disjoints 0.73055 (écart relatif 60.0 %) · dérive d'échantillon -0.03086 (-0.07 σ) · 722 variations chevauchantes, 12 blocs indépendants · 2023-12-01 → 2026-11-25

| kσ | borne basse | borne haute | n | n indép. | p empirique | p gaussienne | emp./gauss. | estimable |
|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| -2.0 | −∞ | -0.6850 | 35 | 1 | 0.0485 | 0.0668 | 0.73 | oui |
| -1.0 | -0.6850 | -0.3425 | 94 | 2 | 0.1302 | 0.1598 | 0.81 | oui |
| -0.5 | -0.3425 | -0.1142 | 194 | 3 | 0.2687 | 0.1747 | 1.54 | oui |
| +0.0 | -0.1142 | +0.1142 | 195 | 3 | 0.2701 | 0.1974 | 1.37 | oui |
| +0.5 | +0.1142 | +0.3425 | 83 | 1 | 0.1150 | 0.1747 | 0.66 | oui |
| +1.0 | +0.3425 | +0.6850 | 81 | 1 | 0.1122 | 0.1598 | 0.70 | oui |
| +2.0 | +0.6850 | +∞ | 40 | 1 | 0.0554 | 0.0668 | 0.83 | oui |

**DCOILBRENTEU** (log) — σ à 60 pas = **0.24901** · estimateurs croisés : racine-h 0.25138, blocs disjoints 0.21532 (écart relatif 16.7 %) · dérive d'échantillon +0.01755 (+0.07 σ) · 2470 variations chevauchantes, 41 blocs indépendants · 2016-12-02 → 2026-11-24

| kσ | borne basse | borne haute | n | n indép. | p empirique | p gaussienne | emp./gauss. | estimable |
|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| -2.0 | −∞ | -0.3735 | 83 | 1 | 0.0336 | 0.0668 | 0.50 | oui |
| -1.0 | -0.3735 | -0.1868 | 155 | 3 | 0.0628 | 0.1598 | 0.39 ⚠ | oui |
| -0.5 | -0.1868 | -0.0623 | 498 | 8 | 0.2016 | 0.1747 | 1.15 | oui |
| +0.0 | -0.0623 | +0.0623 | 785 | 13 | 0.3178 | 0.1974 | 1.61 | oui |
| +0.5 | +0.0623 | +0.1868 | 590 | 10 | 0.2389 | 0.1747 | 1.37 | oui |
| +1.0 | +0.1868 | +0.3735 | 216 | 4 | 0.0874 | 0.1598 | 0.55 | oui |
| +2.0 | +0.3735 | +∞ | 143 | 2 | 0.0579 | 0.0668 | 0.87 | oui |

**DCOILWTICO** — non scénarisable : convention log inapplicable : 1 observation(s) non strictement positive(s), minimum -36.98 le 2020-04-20. Le prix a été négatif : aucun log-rendement n'existe. La série est déclarée NON SCÉNARISABLE plutôt que corrigée en silence.

**DEXJPUS** (log) — σ à 60 pas = **0.04139** · estimateurs croisés : racine-h 0.04343, blocs disjoints 0.03356 (écart relatif 29.4 %) · dérive d'échantillon +0.00789 (+0.19 σ) · 2429 variations chevauchantes, 40 blocs indépendants · 2016-12-02 → 2026-11-20

| kσ | borne basse | borne haute | n | n indép. | p empirique | p gaussienne | emp./gauss. | estimable |
|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| -2.0 | −∞ | -0.0621 | 108 | 2 | 0.0445 | 0.0668 | 0.67 | oui |
| -1.0 | -0.0621 | -0.0310 | 249 | 4 | 0.1025 | 0.1598 | 0.64 | oui |
| -0.5 | -0.0310 | -0.0103 | 390 | 6 | 0.1606 | 0.1747 | 0.92 | oui |
| +0.0 | -0.0103 | +0.0103 | 500 | 8 | 0.2058 | 0.1974 | 1.04 | oui |
| +0.5 | +0.0103 | +0.0310 | 529 | 9 | 0.2178 | 0.1747 | 1.25 | oui |
| +1.0 | +0.0310 | +0.0621 | 469 | 8 | 0.1931 | 0.1598 | 1.21 | oui |
| +2.0 | +0.0621 | +∞ | 184 | 3 | 0.0758 | 0.0668 | 1.13 | oui |

**DEXUSEU** (log) — σ à 60 pas = **0.03444** · estimateurs croisés : racine-h 0.03457, blocs disjoints 0.03145 (écart relatif 9.9 %) · dérive d'échantillon +0.00159 (+0.05 σ) · 2429 variations chevauchantes, 40 blocs indépendants · 2016-12-02 → 2026-11-20

| kσ | borne basse | borne haute | n | n indép. | p empirique | p gaussienne | emp./gauss. | estimable |
|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| -2.0 | −∞ | -0.0517 | 134 | 2 | 0.0552 | 0.0668 | 0.83 | oui |
| -1.0 | -0.0517 | -0.0258 | 321 | 5 | 0.1322 | 0.1598 | 0.83 | oui |
| -0.5 | -0.0258 | -0.0086 | 509 | 8 | 0.2096 | 0.1747 | 1.20 | oui |
| +0.0 | -0.0086 | +0.0086 | 611 | 10 | 0.2515 | 0.1974 | 1.27 | oui |
| +0.5 | +0.0086 | +0.0258 | 325 | 5 | 0.1338 | 0.1747 | 0.77 | oui |
| +1.0 | +0.0258 | +0.0517 | 305 | 5 | 0.1256 | 0.1598 | 0.79 | oui |
| +2.0 | +0.0517 | +∞ | 224 | 4 | 0.0922 | 0.0668 | 1.38 | oui |

**DGS10** (niveau) — σ à 60 pas = **0.42170** · estimateurs croisés : racine-h 0.41542, blocs disjoints 0.40754 (écart relatif 3.5 %) · dérive d'échantillon +0.06358 (+0.15 σ) · 2435 variations chevauchantes, 41 blocs indépendants · 2016-12-02 → 2026-11-25

| kσ | borne basse | borne haute | n | n indép. | p empirique | p gaussienne | emp./gauss. | estimable |
|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| -2.0 | −∞ | -0.6325 | 123 | 2 | 0.0505 | 0.0668 | 0.76 | oui |
| -1.0 | -0.6325 | -0.3163 | 284 | 5 | 0.1166 | 0.1598 | 0.73 | oui |
| -0.5 | -0.3163 | -0.1054 | 371 | 6 | 0.1524 | 0.1747 | 0.87 | oui |
| +0.0 | -0.1054 | +0.1054 | 521 | 9 | 0.2140 | 0.1974 | 1.08 | oui |
| +0.5 | +0.1054 | +0.3163 | 560 | 9 | 0.2300 | 0.1747 | 1.32 | oui |
| +1.0 | +0.3163 | +0.6325 | 375 | 6 | 0.1540 | 0.1598 | 0.96 | oui |
| +2.0 | +0.6325 | +∞ | 201 | 3 | 0.0825 | 0.0668 | 1.24 | oui |

**DGS2** (niveau) — σ à 60 pas = **0.49780** · estimateurs croisés : racine-h 0.42513, blocs disjoints 0.47954 (écart relatif 17.1 %) · dérive d'échantillon +0.08578 (+0.17 σ) · 2435 variations chevauchantes, 41 blocs indépendants · 2016-12-02 → 2026-11-25

| kσ | borne basse | borne haute | n | n indép. | p empirique | p gaussienne | emp./gauss. | estimable |
|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| -2.0 | −∞ | -0.7467 | 115 | 2 | 0.0472 | 0.0668 | 0.71 | oui |
| -1.0 | -0.7467 | -0.3734 | 228 | 4 | 0.0936 | 0.1598 | 0.59 | oui |
| -0.5 | -0.3734 | -0.1245 | 323 | 5 | 0.1326 | 0.1747 | 0.76 | oui |
| +0.0 | -0.1245 | +0.1245 | 734 | 12 | 0.3014 | 0.1974 | 1.53 | oui |
| +0.5 | +0.1245 | +0.3734 | 462 | 8 | 0.1897 | 0.1747 | 1.09 | oui |
| +1.0 | +0.3734 | +0.7467 | 372 | 6 | 0.1528 | 0.1598 | 0.96 | oui |
| +2.0 | +0.7467 | +∞ | 201 | 3 | 0.0825 | 0.0668 | 1.24 | oui |

**DGS30** (niveau) — σ à 60 pas = **0.36372** · estimateurs croisés : racine-h 0.39167, blocs disjoints 0.34502 (écart relatif 13.5 %) · dérive d'échantillon +0.05761 (+0.16 σ) · 2435 variations chevauchantes, 41 blocs indépendants · 2016-12-02 → 2026-11-25

| kσ | borne basse | borne haute | n | n indép. | p empirique | p gaussienne | emp./gauss. | estimable |
|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| -2.0 | −∞ | -0.5456 | 128 | 2 | 0.0526 | 0.0668 | 0.79 | oui |
| -1.0 | -0.5456 | -0.2728 | 276 | 5 | 0.1133 | 0.1598 | 0.71 | oui |
| -0.5 | -0.2728 | -0.0909 | 338 | 6 | 0.1388 | 0.1747 | 0.79 | oui |
| +0.0 | -0.0909 | +0.0909 | 622 | 10 | 0.2554 | 0.1974 | 1.29 | oui |
| +0.5 | +0.0909 | +0.2728 | 478 | 8 | 0.1963 | 0.1747 | 1.12 | oui |
| +1.0 | +0.2728 | +0.5456 | 386 | 6 | 0.1585 | 0.1598 | 0.99 | oui |
| +2.0 | +0.5456 | +∞ | 207 | 3 | 0.0850 | 0.0668 | 1.27 | oui |

**DTWEXBGS** (log) — σ à 60 pas = **0.02579** · estimateurs croisés : racine-h 0.02391, blocs disjoints 0.02364 (écart relatif 9.1 %) · dérive d'échantillon +0.00071 (+0.03 σ) · 2427 variations chevauchantes, 40 blocs indépendants · 2016-12-02 → 2026-11-20

| kσ | borne basse | borne haute | n | n indép. | p empirique | p gaussienne | emp./gauss. | estimable |
|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| -2.0 | −∞ | -0.0387 | 168 | 3 | 0.0692 | 0.0668 | 1.04 | oui |
| -1.0 | -0.0387 | -0.0193 | 380 | 6 | 0.1566 | 0.1598 | 0.98 | oui |
| -0.5 | -0.0193 | -0.0064 | 348 | 6 | 0.1434 | 0.1747 | 0.82 | oui |
| +0.0 | -0.0064 | +0.0064 | 551 | 9 | 0.2270 | 0.1974 | 1.15 | oui |
| +0.5 | +0.0064 | +0.0193 | 472 | 8 | 0.1945 | 0.1747 | 1.11 | oui |
| +1.0 | +0.0193 | +0.0387 | 302 | 5 | 0.1244 | 0.1598 | 0.78 | oui |
| +2.0 | +0.0387 | +∞ | 206 | 3 | 0.0849 | 0.0668 | 1.27 | oui |

**NASDAQ100** (log) — σ à 60 pas = **0.08928** · estimateurs croisés : racine-h 0.11327, blocs disjoints 0.09524 (écart relatif 26.9 %) · dérive d'échantillon +0.04276 (+0.48 σ) · 2450 variations chevauchantes, 41 blocs indépendants · 2016-12-02 → 2026-11-25

| kσ | borne basse | borne haute | n | n indép. | p empirique | p gaussienne | emp./gauss. | estimable |
|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| -2.0 | −∞ | -0.1339 | 107 | 2 | 0.0437 | 0.0668 | 0.65 | oui |
| -1.0 | -0.1339 | -0.0670 | 178 | 3 | 0.0727 | 0.1598 | 0.45 ⚠ | oui |
| -0.5 | -0.0670 | -0.0223 | 193 | 3 | 0.0788 | 0.1747 | 0.45 ⚠ | oui |
| +0.0 | -0.0223 | +0.0223 | 358 | 6 | 0.1461 | 0.1974 | 0.74 | oui |
| +0.5 | +0.0223 | +0.0670 | 597 | 10 | 0.2437 | 0.1747 | 1.40 | oui |
| +1.0 | +0.0670 | +0.1339 | 705 | 12 | 0.2878 | 0.1598 | 1.80 | oui |
| +2.0 | +0.1339 | +∞ | 312 | 5 | 0.1273 | 0.0668 | 1.91 | oui |

**SP500** (log) — σ à 60 pas = **0.06932** · estimateurs croisés : racine-h 0.08947, blocs disjoints 0.07168 (écart relatif 29.1 %) · dérive d'échantillon +0.02946 (+0.42 σ) · 2449 variations chevauchantes, 41 blocs indépendants · 2016-12-02 → 2026-11-25

| kσ | borne basse | borne haute | n | n indép. | p empirique | p gaussienne | emp./gauss. | estimable |
|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| -2.0 | −∞ | -0.1040 | 115 | 2 | 0.0470 | 0.0668 | 0.70 | oui |
| -1.0 | -0.1040 | -0.0520 | 165 | 3 | 0.0674 | 0.1598 | 0.42 ⚠ | oui |
| -0.5 | -0.0520 | -0.0173 | 183 | 3 | 0.0747 | 0.1747 | 0.43 ⚠ | oui |
| +0.0 | -0.0173 | +0.0173 | 302 | 5 | 0.1233 | 0.1974 | 0.62 | oui |
| +0.5 | +0.0173 | +0.0520 | 761 | 13 | 0.3107 | 0.1747 | 1.78 | oui |
| +1.0 | +0.0520 | +0.1040 | 716 | 12 | 0.2924 | 0.1598 | 1.83 | oui |
| +2.0 | +0.1040 | +∞ | 207 | 3 | 0.0845 | 0.0668 | 1.27 | oui |

**VIXCLS** (log) — σ à 60 pas = **0.34721** · estimateurs croisés : racine-h 0.62283, blocs disjoints 0.36189 (écart relatif 79.4 %) · dérive d'échantillon +0.01029 (+0.03 σ) · 2482 variations chevauchantes, 41 blocs indépendants · 2016-12-02 → 2026-11-25

| kσ | borne basse | borne haute | n | n indép. | p empirique | p gaussienne | emp./gauss. | estimable |
|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| -2.0 | −∞ | -0.5208 | 74 | 1 | 0.0298 | 0.0668 | 0.45 ⚠ | oui |
| -1.0 | -0.5208 | -0.2604 | 374 | 6 | 0.1507 | 0.1598 | 0.94 | oui |
| -0.5 | -0.2604 | -0.0868 | 596 | 10 | 0.2401 | 0.1747 | 1.37 | oui |
| +0.0 | -0.0868 | +0.0868 | 617 | 10 | 0.2486 | 0.1974 | 1.26 | oui |
| +0.5 | +0.0868 | +0.2604 | 383 | 6 | 0.1543 | 0.1747 | 0.88 | oui |
| +1.0 | +0.2604 | +0.5208 | 255 | 4 | 0.1027 | 0.1598 | 0.64 | oui |
| +2.0 | +0.5208 | +∞ | 183 | 3 | 0.0737 | 0.0668 | 1.10 | oui |

---

## 6. TEST D'ASYMÉTRIE — DÉFINITION UNIQUE (R-030), L'ESPÉRANCE DÉCIDE

> Test d'admission : **espérance calculée sur la grille symétrique complète, les deux queues incluses**. Le rapport gain maximal / perte maximale est publié **pour information** et ne peut fonder aucune admission seul (T-001, faute E-018). Le rapport gain maximal / perte du scénario central est **interdit**. Une seule formulation, appliquée à tous les candidats, position détenue comprise.

| candidat | verdict | espérance % NAV | sans dérive | 1re moitié | 2e moitié | gain max | perte max | ratio (info) | critères échoués |
|---|:---:|---:|---:|---:|---:|---:|---:|---:|---|
| M005-DCOILBRENTEU-HAUSSE-ALIGNE | REFUSEE | +0.271 | +0.130 | +0.249 | +0.220 | +5.09 | -3.21 | 1.58:1 | 16_arete_conditionnelle_mesuree |
| M005-DCOILBRENTEU-HAUSSE-CONTRARIEN | REFUSEE | +0.271 | +0.130 | +0.249 | +0.220 | +5.09 | -3.21 | 1.58:1 | 16_arete_conditionnelle_mesuree |
| M005-DCOILBRENTEU-BAISSE-ALIGNE | REFUSEE | -0.271 | -0.130 | -0.249 | -0.220 | +3.21 | -5.09 | 0.63:1 | 11_invalidation_non_deja_survenue, 12_esperance_positive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DCOILBRENTEU-BAISSE-CONTRARIEN | REFUSEE | -0.271 | -0.130 | -0.249 | -0.220 | +3.21 | -5.09 | 0.63:1 | 11_invalidation_non_deja_survenue, 12_esperance_positive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DCOILWTICO-HAUSSE-ALIGNE | REFUSEE | n/d | n/d | n/d | n/d | n/d | n/d | n/d | 5_bandes_estimables, 12_esperance_positive, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DCOILWTICO-HAUSSE-CONTRARIEN | REFUSEE | n/d | n/d | n/d | n/d | n/d | n/d | n/d | 5_bandes_estimables, 12_esperance_positive, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DCOILWTICO-BAISSE-ALIGNE | REFUSEE | n/d | n/d | n/d | n/d | n/d | n/d | n/d | 5_bandes_estimables, 11_invalidation_non_deja_survenue, 12_esperance_positive, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DCOILWTICO-BAISSE-CONTRARIEN | REFUSEE | n/d | n/d | n/d | n/d | n/d | n/d | n/d | 5_bandes_estimables, 11_invalidation_non_deja_survenue, 12_esperance_positive, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DEXJPUS-HAUSSE-ALIGNE | REFUSEE | -0.008 | -0.067 | -0.079 | +0.036 | +0.62 | -0.71 | 0.87:1 | 10_invalidation_fait_date, 11_invalidation_non_deja_survenue, 12_esperance_positive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DEXJPUS-HAUSSE-CONTRARIEN | REFUSEE | -0.008 | -0.067 | -0.079 | +0.036 | +0.62 | -0.71 | 0.87:1 | 10_invalidation_fait_date, 11_invalidation_non_deja_survenue, 12_esperance_positive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DEXJPUS-BAISSE-ALIGNE | REFUSEE | +0.008 | +0.067 | +0.079 | -0.036 | +0.71 | -0.62 | 1.15:1 | 10_invalidation_fait_date, 11_invalidation_non_deja_survenue, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DEXJPUS-BAISSE-CONTRARIEN | REFUSEE | +0.008 | +0.067 | +0.079 | -0.036 | +0.71 | -0.62 | 1.15:1 | 10_invalidation_fait_date, 11_invalidation_non_deja_survenue, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DEXUSEU-HAUSSE-ALIGNE | REFUSEE | -0.061 | -0.075 | -0.031 | -0.075 | +0.50 | -0.61 | 0.82:1 | 10_invalidation_fait_date, 11_invalidation_non_deja_survenue, 12_esperance_positive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DEXUSEU-HAUSSE-CONTRARIEN | REFUSEE | -0.061 | -0.075 | -0.031 | -0.075 | +0.50 | -0.61 | 0.82:1 | 10_invalidation_fait_date, 11_invalidation_non_deja_survenue, 12_esperance_positive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DEXUSEU-BAISSE-ALIGNE | REFUSEE | +0.061 | +0.075 | +0.031 | +0.075 | +0.61 | -0.50 | 1.22:1 | 10_invalidation_fait_date, 11_invalidation_non_deja_survenue, 16_arete_conditionnelle_mesuree |
| M005-DEXUSEU-BAISSE-CONTRARIEN | REFUSEE | +0.061 | +0.075 | +0.031 | +0.075 | +0.61 | -0.50 | 1.22:1 | 10_invalidation_fait_date, 11_invalidation_non_deja_survenue, 16_arete_conditionnelle_mesuree |
| M005-DGS10-HAUSSE-ALIGNE | REFUSEE | +0.014 | -0.021 | -0.048 | +0.065 | +0.49 | -0.57 | 0.86:1 | 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DGS10-HAUSSE-CONTRARIEN | REFUSEE | +0.014 | -0.021 | -0.048 | +0.065 | +0.49 | -0.57 | 0.86:1 | 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DGS10-BAISSE-ALIGNE | REFUSEE | -0.014 | +0.021 | +0.048 | -0.065 | +0.57 | -0.49 | 1.16:1 | 11_invalidation_non_deja_survenue, 12_esperance_positive, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DGS10-BAISSE-CONTRARIEN | REFUSEE | -0.014 | +0.021 | +0.048 | -0.065 | +0.57 | -0.49 | 1.16:1 | 11_invalidation_non_deja_survenue, 12_esperance_positive, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DGS2-HAUSSE-ALIGNE | REFUSEE | -0.002 | -0.014 | -0.020 | +0.008 | +0.13 | -0.17 | 0.81:1 | 12_esperance_positive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DGS2-HAUSSE-CONTRARIEN | REFUSEE | -0.002 | -0.014 | -0.020 | +0.008 | +0.13 | -0.17 | 0.81:1 | 12_esperance_positive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DGS2-BAISSE-ALIGNE | REFUSEE | +0.002 | +0.014 | +0.020 | -0.008 | +0.17 | -0.13 | 1.23:1 | 11_invalidation_non_deja_survenue, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DGS2-BAISSE-CONTRARIEN | REFUSEE | +0.002 | +0.014 | +0.020 | -0.008 | +0.17 | -0.13 | 1.23:1 | 11_invalidation_non_deja_survenue, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DGS30-HAUSSE-ALIGNE | REFUSEE | +0.019 | -0.038 | -0.102 | +0.135 | +0.78 | -0.98 | 0.80:1 | 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DGS30-HAUSSE-CONTRARIEN | REFUSEE | +0.019 | -0.038 | -0.102 | +0.135 | +0.78 | -0.98 | 0.80:1 | 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DGS30-BAISSE-ALIGNE | REFUSEE | -0.019 | +0.038 | +0.102 | -0.135 | +0.98 | -0.78 | 1.25:1 | 11_invalidation_non_deja_survenue, 12_esperance_positive, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DGS30-BAISSE-CONTRARIEN | REFUSEE | -0.019 | +0.038 | +0.102 | -0.135 | +0.98 | -0.78 | 1.25:1 | 11_invalidation_non_deja_survenue, 12_esperance_positive, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DTWEXBGS-HAUSSE-ALIGNE | REFUSEE | -0.066 | -0.072 | -0.084 | -0.051 | +0.35 | -0.48 | 0.73:1 | 10_invalidation_fait_date, 11_invalidation_non_deja_survenue, 12_esperance_positive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DTWEXBGS-HAUSSE-CONTRARIEN | REFUSEE | -0.066 | -0.072 | -0.084 | -0.051 | +0.35 | -0.48 | 0.73:1 | 10_invalidation_fait_date, 11_invalidation_non_deja_survenue, 12_esperance_positive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DTWEXBGS-BAISSE-ALIGNE | REFUSEE | +0.066 | +0.072 | +0.084 | +0.051 | +0.48 | -0.35 | 1.36:1 | 10_invalidation_fait_date, 11_invalidation_non_deja_survenue, 16_arete_conditionnelle_mesuree |
| M005-DTWEXBGS-BAISSE-CONTRARIEN | REFUSEE | +0.066 | +0.072 | +0.084 | +0.051 | +0.48 | -0.35 | 1.36:1 | 10_invalidation_fait_date, 11_invalidation_non_deja_survenue, 16_arete_conditionnelle_mesuree |
| M005-NASDAQ100-HAUSSE-ALIGNE | REFUSEE | +0.295 | -0.035 | +0.449 | +0.196 | +1.49 | -1.38 | 1.08:1 | 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree |
| M005-NASDAQ100-HAUSSE-CONTRARIEN | REFUSEE | +0.295 | -0.035 | +0.449 | +0.196 | +1.49 | -1.38 | 1.08:1 | 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree |
| M005-NASDAQ100-BAISSE-ALIGNE | REFUSEE | -0.295 | +0.035 | -0.449 | -0.196 | +1.38 | -1.49 | 0.93:1 | 11_invalidation_non_deja_survenue, 12_esperance_positive, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-NASDAQ100-BAISSE-CONTRARIEN | REFUSEE | -0.295 | +0.035 | -0.449 | -0.196 | +1.38 | -1.49 | 0.93:1 | 11_invalidation_non_deja_survenue, 12_esperance_positive, 13_esperance_non_portee_par_derive, 14_esperance_stable_dans_le_temps |
| M005-SP500-HAUSSE-ALIGNE | REFUSEE | +0.177 | -0.043 | +0.208 | +0.155 | +1.12 | -1.11 | 1.01:1 | 8_confirmations_independantes, 9_test_execute_et_vrai, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree |
| M005-SP500-HAUSSE-CONTRARIEN | REFUSEE | +0.177 | -0.043 | +0.208 | +0.155 | +1.12 | -1.11 | 1.01:1 | 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree |
| M005-SP500-BAISSE-ALIGNE | REFUSEE | -0.177 | +0.043 | -0.208 | -0.155 | +1.11 | -1.12 | 0.99:1 | 11_invalidation_non_deja_survenue, 12_esperance_positive, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-SP500-BAISSE-CONTRARIEN | REFUSEE | -0.177 | +0.043 | -0.208 | -0.155 | +1.11 | -1.12 | 0.99:1 | 8_confirmations_independantes, 9_test_execute_et_vrai, 11_invalidation_non_deja_survenue, 12_esperance_positive, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |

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

- `BAMLC0A0CM` : percentile REFUSÉ sur 5 ans — profondeur réelle 781 obs / 2.98 ans (début 2023-12-01). R-011 : un percentile calculé sur une série tronquée est sans valeur.
- `BAMLH0A0HYM2` : percentile REFUSÉ sur 5 ans — profondeur réelle 782 obs / 2.98 ans (début 2023-12-01). R-011 : un percentile calculé sur une série tronquée est sans valeur.
- `BAMLH0A0HYM2` : instrument NON ADMISSIBLE — P&L non calculable depuis le dépôt : l'OAS est un spread, et le dépôt ne contient pas le rendement de l'indice, donc pas la duration de spread. Aucune valeur ne peut être produite sans un chiffre extérieur aux données (E-002).
- `BAMLC0A0CM` : instrument NON ADMISSIBLE — P&L non calculable depuis le dépôt : l'OAS est un spread, et le dépôt ne contient pas le rendement de l'indice, donc pas la duration de spread. Aucune valeur ne peut être produite sans un chiffre extérieur aux données (E-002).
- Retards sur la date d'arrêté unique (E-014) : DCOILBRENTEU 1 séance(s), DCOILWTICO 1 séance(s), DEXJPUS 3 séance(s), DEXUSEU 3 séance(s), DTWEXBGS 3 séance(s)

**Vérification tierce (R-032) : NON SATISFAITE pour ce brief.** Le moteur ne dispose d'aucune source extérieure au dépôt. Trois estimateurs **internes** de σ sont publiés côte à côte au §5 ; ce sont des contrôles de cohérence interne, **pas** une vérification tierce, et ils ne sont pas présentés comme telle.

**Ce que ce moteur ne peut pas faire.** Il ne prouve aucune capacité prédictive : la règle de confirmation est une règle de percentile, déclarée et symétrique, pas un modèle validé hors échantillon. Il ne corrige pas la multiplicité : 40 candidats sont évalués et aucune pénalité de sélection n'est appliquée à l'espérance — c'est une limite déclarée, pas un oubli. Il ne voit ni les événements politiques, ni les décisions de banques centrales : le dépôt ne contient que des séries FRED, et toute affirmation de politique monétaire non adossée à `DFF` est refusée (critère 15, faute E-006).

---

*Fin du brief 005. Produit mécaniquement. Ne constitue pas un conseil en investissement.*