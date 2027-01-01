# BRIEF MACRO n° 005 — arrêté au 2026-12-30

*Produit par `apollon_macro.py` le 2027-01-01T00:56:12+00:00. Aucune valeur de ce document n'est saisie à la main : chacune porte sa série, sa date et sa profondeur. Bloc à copier tel quel.*

**Grille de scénarios (R-029, §11), déclarée avant toute lecture de données et empreintée :** `[-2.0, -1.0, -0.5, 0.0, 0.5, 1.0, 2.0]` · empreinte SHA-256 `6aaeb3863c875923…` · symétrique : True · horizon 60 séances (3 mois pour les séries mensuelles).

---

## 1. CONCLUSION, ÉNONCÉE D'ABORD

**40 candidats déclarés d'avance (10 instruments × 2 directions × 2 règles de confirmation). 40 évalués. 0 thèse(s) survivent aux quinze critères.**

**Abstention. Aucune thèse ne survit.** Ce n'est pas un silence : c'est un résultat, produit par le même portier que celui qui aurait admis une thèse. Le détail des échecs, critère par critère, figure au §6. La Section Macro ne transmet rien à la Section Risque ce cycle.

**Position détenue (contrôle 9, E-020) — 100 % cash, testée sur la même grille.** Espérance excédentaire du cash : +0.000 % de NAV. Référence 60/40 : +1.160 % (hors dérive : -0.259 %). **Écart du cash contre la référence : -1.160 % de NAV** sur 60 séances.

---

## 2. CE QUI A CHANGÉ — MÉCANISME, PAS CONTENU

Fait, étiqueté : les briefs 001 à 004 étaient rédigés par un agent. Celui-ci est produit par un moteur. Le paramètre libre de la Section Macro — la grille de scénarios — n'est plus accessible à l'agent : il est déclaré en tête de fichier, symétrique par construction, et son empreinte SHA-256 est vérifiée avant chaque usage. Sur le brief 004, ce paramètre avait porté le ratio annoncé de 1,29:1 à 3,0:1.

---

## 3. M1 · M2 · M3 · M4 — ÉTAT DES SÉRIES (FAIT)

Toutes les valeurs sont des FAITS lus dans le dépôt. Le retard est compté en séances ouvrées depuis la date d'arrêté unique. Les couples obligatoires sont vérifiés par le rendu : ce bloc ne peut pas être émis si un membre d'un couple manque.

| série | rôle déclaré | valeur | date | retard | n obs | profondeur | pct 1 an | pct 5 ans | pct complet |
|---|---|---:|---|---:|---:|---:|---:|---:|---:|
| BAMLC0A0CM | risque_credit_ig | 0.96 | 2026-12-30 | 0 | 784 | 2.99 ans | 94.4 | REFUSÉ (insuffisante, -38 %) | 85.2 |
| BAMLH0A0HYM2 | risque_credit_hy | 3.56 | 2026-12-30 | 0 | 785 | 2.99 ans | 92.5 | REFUSÉ (insuffisante, -38 %) | 92.9 |
| CPIAUCSL | inflation_globale | 337.2 | 2026-11-01 | 59 | 118 | 9.83 ans | 91.7 | 98.3 | 99.2 |
| CPILFESL | inflation_sous_jacente | 340.7 | 2026-11-01 | 59 | 118 | 9.83 ans | 100.0 | 100.0 | 100.0 |
| DCOILBRENTEU | prix_energie | 88.09 | 2026-12-29 | 1 | 2534 | 9.98 ans | 32.1 | 64.8 | 82.5 |
| DCOILWTICO | prix_energie_wti | 80.9 | 2026-12-29 | 1 | 2498 | 9.98 ans | 30.2 | 59.0 | 78.6 |
| DEXJPUS | devise_usdjpy | 161.8 | 2026-12-24 | 4 | 2492 | 9.97 ans | 90.9 | 98.2 | 99.1 |
| DEXUSEU | devise_eurusd | 1.071 | 2026-12-24 | 4 | 2492 | 9.97 ans | 2.4 | 26.7 | 15.9 |
| DFF | politique_monetaire | 4.14 | 2026-12-30 | 0 | 3649 | 9.99 ans | 100.0 | 37.2 | 72.4 |
| DFII10 | taux_reel_10a | 2.9 | 2026-12-30 | 0 | 2498 | 9.99 ans | 95.6 | 99.1 | 99.6 |
| DGS10 | taux_nominal_10a | 5.06 | 2026-12-30 | 0 | 2498 | 9.99 ans | 88.9 | 97.8 | 98.9 |
| DGS2 | taux_nominal_2a | 4.83 | 2026-12-30 | 0 | 2498 | 9.99 ans | 93.3 | 89.0 | 94.4 |
| DGS30 | taux_nominal_30a | 5.47 | 2026-12-30 | 0 | 2498 | 9.99 ans | 94.4 | 98.9 | 99.4 |
| DTWEXBGS | dollar_large | 125.4 | 2026-12-24 | 4 | 2490 | 9.97 ans | 96.8 | 88.5 | 94.1 |
| INDPRO | activite_industrielle | 102.3 | 2026-11-01 | 59 | 119 | 9.83 ans | 83.3 | 96.7 | 93.3 |
| NASDAQ100 | prix_actions_tech | 2.756e+04 | 2026-12-30 | 0 | 2513 | 9.99 ans | 44.0 | 88.8 | 94.4 |
| OVXCLS | volatilite_implicite_petrole | 39.85 | 2026-12-30 | 0 | 2514 | 9.99 ans | 8.3 | 51.7 | 63.8 |
| PAYEMS | emploi | 1.592e+05 | 2026-11-01 | 59 | 119 | 9.83 ans | 91.7 | 98.3 | 99.2 |
| SP500 | prix_actions | 7331 | 2026-12-30 | 0 | 2512 | 9.99 ans | 43.3 | 88.7 | 94.3 |
| T10Y2Y | pente_courbe | 0.23 | 2026-12-30 | 0 | 2498 | 9.99 ans | 9.1 | 55.1 | 38.7 |
| T10YIE | point_mort_10a | 2.16 | 2026-12-30 | 0 | 2498 | 9.99 ans | 9.1 | 5.9 | 43.5 |
| T5YIFR | point_mort_5a5a | 2.17 | 2026-12-30 | 0 | 2498 | 9.99 ans | 33.3 | 16.8 | 46.8 |
| UNRATE | chomage | 4 | 2026-11-01 | 59 | 118 | 9.83 ans | 8.3 | 53.3 | 48.3 |
| VIXCLS | volatilite_implicite | 16.82 | 2026-12-30 | 0 | 2546 | 9.99 ans | 37.7 | 42.1 | 47.5 |
| VXDCLS | volatilite_implicite_dow | 14.48 | 2026-12-30 | 0 | 2515 | 9.99 ans | 24.2 | 31.5 | 34.4 |
| VXVCLS | volatilite_implicite_3m | 19.12 | 2026-12-30 | 0 | 2512 | 9.99 ans | 31.0 | 38.3 | 46.1 |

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
- corrélation des variations à 60 séances : BAMLC0A0CM / BAMLH0A0HYM2 = +0.941 sur 724 points (seuil 0.9)
- corrélation des variations à 60 séances : DGS10 / DGS30 = +0.966 sur 2438 points (seuil 0.9)
- corrélation des variations à 60 séances : INDPRO / PAYEMS = +0.916 sur 116 points (seuil 0.9)
- corrélation des variations à 60 séances : INDPRO / UNRATE = -0.920 sur 115 points (seuil 0.9)
- corrélation des variations à 60 séances : NASDAQ100 / SP500 = +0.905 sur 2452 points (seuil 0.9)
- corrélation des variations à 60 séances : PAYEMS / UNRATE = -0.983 sur 115 points (seuil 0.9)
- corrélation des variations à 60 séances : VIXCLS / VXDCLS = +0.929 sur 2452 points (seuil 0.9)
- corrélation des variations à 60 séances : VIXCLS / VXVCLS = +0.958 sur 2452 points (seuil 0.9)
- corrélation des variations à 60 séances : VXDCLS / VXVCLS = +0.933 sur 2452 points (seuil 0.9)

---

## 5. GRILLE, σ MESURÉ, ET DOUBLE CONFRONTATION DES PROBABILITÉS

σ est **mesuré** sur chaque série, jamais choisi. Les probabilités sont les **fréquences historiques** dans chaque bande, jamais un jugement. L'effectif de chaque bande est publié ; sous 20 observations la bande est déclarée NON ESTIMABLE. La colonne « emp./gauss. » est la double confrontation exigée par §11.5 : tout écart supérieur à un facteur 2 est déclaré (⚠).

**BAMLH0A0HYM2** (niveau) — σ à 60 pas = **0.47812** · estimateurs croisés : racine-h 0.53894, blocs disjoints 0.33634 (écart relatif 60.2 %) · dérive d'échantillon +0.00691 (+0.01 σ) · 725 variations chevauchantes, 12 blocs indépendants · 2024-01-02 → 2026-12-30

| kσ | borne basse | borne haute | n | n indép. | p empirique | p gaussienne | emp./gauss. | estimable |
|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| -2.0 | −∞ | -0.7172 | 33 | 1 | 0.0455 | 0.0668 | 0.68 | oui |
| -1.0 | -0.7172 | -0.3586 | 85 | 1 | 0.1172 | 0.1598 | 0.73 | oui |
| -0.5 | -0.3586 | -0.1195 | 184 | 3 | 0.2538 | 0.1747 | 1.45 | oui |
| +0.0 | -0.1195 | +0.1195 | 195 | 3 | 0.2690 | 0.1974 | 1.36 | oui |
| +0.5 | +0.1195 | +0.3586 | 90 | 2 | 0.1241 | 0.1747 | 0.71 | oui |
| +1.0 | +0.3586 | +0.7172 | 82 | 1 | 0.1131 | 0.1598 | 0.71 | oui |
| +2.0 | +0.7172 | +∞ | 56 | 1 | 0.0772 | 0.0668 | 1.16 | oui |

**DCOILBRENTEU** (log) — σ à 60 pas = **0.24997** · estimateurs croisés : racine-h 0.25230, blocs disjoints 0.31018 (écart relatif 24.1 %) · dérive d'échantillon +0.01579 (+0.06 σ) · 2474 variations chevauchantes, 41 blocs indépendants · 2017-01-03 → 2026-12-29

| kσ | borne basse | borne haute | n | n indép. | p empirique | p gaussienne | emp./gauss. | estimable |
|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| -2.0 | −∞ | -0.3750 | 84 | 1 | 0.0340 | 0.0668 | 0.51 | oui |
| -1.0 | -0.3750 | -0.1875 | 167 | 3 | 0.0675 | 0.1598 | 0.42 ⚠ | oui |
| -0.5 | -0.1875 | -0.0625 | 494 | 8 | 0.1997 | 0.1747 | 1.14 | oui |
| +0.0 | -0.0625 | +0.0625 | 782 | 13 | 0.3161 | 0.1974 | 1.60 | oui |
| +0.5 | +0.0625 | +0.1875 | 591 | 10 | 0.2389 | 0.1747 | 1.37 | oui |
| +1.0 | +0.1875 | +0.3750 | 214 | 4 | 0.0865 | 0.1598 | 0.54 | oui |
| +2.0 | +0.3750 | +∞ | 142 | 2 | 0.0574 | 0.0668 | 0.86 | oui |

**DCOILWTICO** — non scénarisable : convention log inapplicable : 1 observation(s) non strictement positive(s), minimum -36.98 le 2020-04-20. Le prix a été négatif : aucun log-rendement n'existe. La série est déclarée NON SCÉNARISABLE plutôt que corrigée en silence.

**DEXJPUS** (log) — σ à 60 pas = **0.04123** · estimateurs croisés : racine-h 0.04305, blocs disjoints 0.04676 (écart relatif 13.4 %) · dérive d'échantillon +0.00835 (+0.20 σ) · 2432 variations chevauchantes, 41 blocs indépendants · 2017-01-03 → 2026-12-24

| kσ | borne basse | borne haute | n | n indép. | p empirique | p gaussienne | emp./gauss. | estimable |
|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| -2.0 | −∞ | -0.0618 | 108 | 2 | 0.0444 | 0.0668 | 0.66 | oui |
| -1.0 | -0.0618 | -0.0309 | 238 | 4 | 0.0979 | 0.1598 | 0.61 | oui |
| -0.5 | -0.0309 | -0.0103 | 391 | 7 | 0.1608 | 0.1747 | 0.92 | oui |
| +0.0 | -0.0103 | +0.0103 | 494 | 8 | 0.2031 | 0.1974 | 1.03 | oui |
| +0.5 | +0.0103 | +0.0309 | 531 | 9 | 0.2183 | 0.1747 | 1.25 | oui |
| +1.0 | +0.0309 | +0.0618 | 481 | 8 | 0.1978 | 0.1598 | 1.24 | oui |
| +2.0 | +0.0618 | +∞ | 189 | 3 | 0.0777 | 0.0668 | 1.16 | oui |

**DEXUSEU** (log) — σ à 60 pas = **0.03496** · estimateurs croisés : racine-h 0.03416, blocs disjoints 0.03546 (écart relatif 3.8 %) · dérive d'échantillon +0.00084 (+0.02 σ) · 2432 variations chevauchantes, 41 blocs indépendants · 2017-01-03 → 2026-12-24

| kσ | borne basse | borne haute | n | n indép. | p empirique | p gaussienne | emp./gauss. | estimable |
|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| -2.0 | −∞ | -0.0524 | 149 | 2 | 0.0613 | 0.0668 | 0.92 | oui |
| -1.0 | -0.0524 | -0.0262 | 318 | 5 | 0.1308 | 0.1598 | 0.82 | oui |
| -0.5 | -0.0262 | -0.0087 | 511 | 9 | 0.2101 | 0.1747 | 1.20 | oui |
| +0.0 | -0.0087 | +0.0087 | 612 | 10 | 0.2516 | 0.1974 | 1.27 | oui |
| +0.5 | +0.0087 | +0.0262 | 331 | 6 | 0.1361 | 0.1747 | 0.78 | oui |
| +1.0 | +0.0262 | +0.0524 | 292 | 5 | 0.1201 | 0.1598 | 0.75 | oui |
| +2.0 | +0.0524 | +∞ | 219 | 4 | 0.0900 | 0.0668 | 1.35 | oui |

**DGS10** (niveau) — σ à 60 pas = **0.42164** · estimateurs croisés : racine-h 0.41593, blocs disjoints 0.38447 (écart relatif 9.7 %) · dérive d'échantillon +0.06351 (+0.15 σ) · 2438 variations chevauchantes, 41 blocs indépendants · 2017-01-03 → 2026-12-30

| kσ | borne basse | borne haute | n | n indép. | p empirique | p gaussienne | emp./gauss. | estimable |
|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| -2.0 | −∞ | -0.6325 | 123 | 2 | 0.0505 | 0.0668 | 0.76 | oui |
| -1.0 | -0.6325 | -0.3162 | 284 | 5 | 0.1165 | 0.1598 | 0.73 | oui |
| -0.5 | -0.3162 | -0.1054 | 375 | 6 | 0.1538 | 0.1747 | 0.88 | oui |
| +0.0 | -0.1054 | +0.1054 | 517 | 9 | 0.2121 | 0.1974 | 1.07 | oui |
| +0.5 | +0.1054 | +0.3162 | 563 | 9 | 0.2309 | 0.1747 | 1.32 | oui |
| +1.0 | +0.3162 | +0.6325 | 375 | 6 | 0.1538 | 0.1598 | 0.96 | oui |
| +2.0 | +0.6325 | +∞ | 201 | 3 | 0.0824 | 0.0668 | 1.23 | oui |

**DGS2** (niveau) — σ à 60 pas = **0.49782** · estimateurs croisés : racine-h 0.42556, blocs disjoints 0.48638 (écart relatif 17.0 %) · dérive d'échantillon +0.08616 (+0.17 σ) · 2438 variations chevauchantes, 41 blocs indépendants · 2017-01-03 → 2026-12-30

| kσ | borne basse | borne haute | n | n indép. | p empirique | p gaussienne | emp./gauss. | estimable |
|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| -2.0 | −∞ | -0.7467 | 115 | 2 | 0.0472 | 0.0668 | 0.71 | oui |
| -1.0 | -0.7467 | -0.3734 | 228 | 4 | 0.0935 | 0.1598 | 0.59 | oui |
| -0.5 | -0.3734 | -0.1245 | 323 | 5 | 0.1325 | 0.1747 | 0.76 | oui |
| +0.0 | -0.1245 | +0.1245 | 736 | 12 | 0.3019 | 0.1974 | 1.53 | oui |
| +0.5 | +0.1245 | +0.3734 | 459 | 8 | 0.1883 | 0.1747 | 1.08 | oui |
| +1.0 | +0.3734 | +0.7467 | 376 | 6 | 0.1542 | 0.1598 | 0.96 | oui |
| +2.0 | +0.7467 | +∞ | 201 | 3 | 0.0824 | 0.0668 | 1.23 | oui |

**DGS30** (niveau) — σ à 60 pas = **0.36356** · estimateurs croisés : racine-h 0.39183, blocs disjoints 0.33151 (écart relatif 18.2 %) · dérive d'échantillon +0.05771 (+0.16 σ) · 2438 variations chevauchantes, 41 blocs indépendants · 2017-01-03 → 2026-12-30

| kσ | borne basse | borne haute | n | n indép. | p empirique | p gaussienne | emp./gauss. | estimable |
|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| -2.0 | −∞ | -0.5453 | 128 | 2 | 0.0525 | 0.0668 | 0.79 | oui |
| -1.0 | -0.5453 | -0.2727 | 276 | 5 | 0.1132 | 0.1598 | 0.71 | oui |
| -0.5 | -0.2727 | -0.0909 | 340 | 6 | 0.1395 | 0.1747 | 0.80 | oui |
| +0.0 | -0.0909 | +0.0909 | 619 | 10 | 0.2539 | 0.1974 | 1.29 | oui |
| +0.5 | +0.0909 | +0.2727 | 482 | 8 | 0.1977 | 0.1747 | 1.13 | oui |
| +1.0 | +0.2727 | +0.5453 | 386 | 6 | 0.1583 | 0.1598 | 0.99 | oui |
| +2.0 | +0.5453 | +∞ | 207 | 3 | 0.0849 | 0.0668 | 1.27 | oui |

**DTWEXBGS** (log) — σ à 60 pas = **0.02610** · estimateurs croisés : racine-h 0.02372, blocs disjoints 0.02683 (écart relatif 13.1 %) · dérive d'échantillon +0.00134 (+0.05 σ) · 2430 variations chevauchantes, 40 blocs indépendants · 2017-01-03 → 2026-12-24

| kσ | borne basse | borne haute | n | n indép. | p empirique | p gaussienne | emp./gauss. | estimable |
|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| -2.0 | −∞ | -0.0392 | 157 | 3 | 0.0646 | 0.0668 | 0.97 | oui |
| -1.0 | -0.0392 | -0.0196 | 376 | 6 | 0.1547 | 0.1598 | 0.97 | oui |
| -0.5 | -0.0196 | -0.0065 | 352 | 6 | 0.1449 | 0.1747 | 0.83 | oui |
| +0.0 | -0.0065 | +0.0065 | 546 | 9 | 0.2247 | 0.1974 | 1.14 | oui |
| +0.5 | +0.0065 | +0.0196 | 473 | 8 | 0.1947 | 0.1747 | 1.11 | oui |
| +1.0 | +0.0196 | +0.0392 | 305 | 5 | 0.1255 | 0.1598 | 0.79 | oui |
| +2.0 | +0.0392 | +∞ | 221 | 4 | 0.0909 | 0.0668 | 1.36 | oui |

**NASDAQ100** (log) — σ à 60 pas = **0.09016** · estimateurs croisés : racine-h 0.11382, blocs disjoints 0.07727 (écart relatif 47.3 %) · dérive d'échantillon +0.04101 (+0.45 σ) · 2453 variations chevauchantes, 41 blocs indépendants · 2017-01-03 → 2026-12-30

| kσ | borne basse | borne haute | n | n indép. | p empirique | p gaussienne | emp./gauss. | estimable |
|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| -2.0 | −∞ | -0.1352 | 107 | 2 | 0.0436 | 0.0668 | 0.65 | oui |
| -1.0 | -0.1352 | -0.0676 | 198 | 3 | 0.0807 | 0.1598 | 0.51 | oui |
| -0.5 | -0.0676 | -0.0225 | 195 | 3 | 0.0795 | 0.1747 | 0.46 ⚠ | oui |
| +0.0 | -0.0225 | +0.0225 | 362 | 6 | 0.1476 | 0.1974 | 0.75 | oui |
| +0.5 | +0.0225 | +0.0676 | 608 | 10 | 0.2479 | 0.1747 | 1.42 | oui |
| +1.0 | +0.0676 | +0.1352 | 676 | 11 | 0.2756 | 0.1598 | 1.72 | oui |
| +2.0 | +0.1352 | +∞ | 307 | 5 | 0.1252 | 0.0668 | 1.87 | oui |

**SP500** (log) — σ à 60 pas = **0.06977** · estimateurs croisés : racine-h 0.08980, blocs disjoints 0.06068 (écart relatif 48.0 %) · dérive d'échantillon +0.02849 (+0.41 σ) · 2452 variations chevauchantes, 41 blocs indépendants · 2017-01-03 → 2026-12-30

| kσ | borne basse | borne haute | n | n indép. | p empirique | p gaussienne | emp./gauss. | estimable |
|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| -2.0 | −∞ | -0.1047 | 116 | 2 | 0.0473 | 0.0668 | 0.71 | oui |
| -1.0 | -0.1047 | -0.0523 | 173 | 3 | 0.0706 | 0.1598 | 0.44 ⚠ | oui |
| -0.5 | -0.0523 | -0.0174 | 197 | 3 | 0.0803 | 0.1747 | 0.46 ⚠ | oui |
| +0.0 | -0.0174 | +0.0174 | 303 | 5 | 0.1236 | 0.1974 | 0.63 | oui |
| +0.5 | +0.0174 | +0.0523 | 755 | 13 | 0.3079 | 0.1747 | 1.76 | oui |
| +1.0 | +0.0523 | +0.1047 | 706 | 12 | 0.2879 | 0.1598 | 1.80 | oui |
| +2.0 | +0.1047 | +∞ | 202 | 3 | 0.0824 | 0.0668 | 1.23 | oui |

**VIXCLS** (log) — σ à 60 pas = **0.34816** · estimateurs croisés : racine-h 0.62554, blocs disjoints 0.29267 (écart relatif 113.7 %) · dérive d'échantillon +0.01298 (+0.04 σ) · 2486 variations chevauchantes, 41 blocs indépendants · 2017-01-03 → 2026-12-30

| kσ | borne basse | borne haute | n | n indép. | p empirique | p gaussienne | emp./gauss. | estimable |
|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| -2.0 | −∞ | -0.5222 | 73 | 1 | 0.0294 | 0.0668 | 0.44 ⚠ | oui |
| -1.0 | -0.5222 | -0.2611 | 371 | 6 | 0.1492 | 0.1598 | 0.93 | oui |
| -0.5 | -0.2611 | -0.0870 | 595 | 10 | 0.2393 | 0.1747 | 1.37 | oui |
| +0.0 | -0.0870 | +0.0870 | 612 | 10 | 0.2462 | 0.1974 | 1.25 | oui |
| +0.5 | +0.0870 | +0.2611 | 388 | 6 | 0.1561 | 0.1747 | 0.89 | oui |
| +1.0 | +0.2611 | +0.5222 | 261 | 4 | 0.1050 | 0.1598 | 0.66 | oui |
| +2.0 | +0.5222 | +∞ | 186 | 3 | 0.0748 | 0.0668 | 1.12 | oui |

---

## 6. TEST D'ASYMÉTRIE — DÉFINITION UNIQUE (R-030), L'ESPÉRANCE DÉCIDE

> Test d'admission : **espérance calculée sur la grille symétrique complète, les deux queues incluses**. Le rapport gain maximal / perte maximale est publié **pour information** et ne peut fonder aucune admission seul (T-001, faute E-018). Le rapport gain maximal / perte du scénario central est **interdit**. Une seule formulation, appliquée à tous les candidats, position détenue comprise.

| candidat | verdict | espérance % NAV | sans dérive | 1re moitié | 2e moitié | gain max | perte max | ratio (info) | critères échoués |
|---|:---:|---:|---:|---:|---:|---:|---:|---:|---|
| M005-DCOILBRENTEU-HAUSSE-ALIGNE | REFUSEE | +0.256 | +0.131 | +0.251 | +0.096 | +5.11 | -3.23 | 1.58:1 | 16_arete_conditionnelle_mesuree |
| M005-DCOILBRENTEU-HAUSSE-CONTRARIEN | REFUSEE | +0.256 | +0.131 | +0.251 | +0.096 | +5.11 | -3.23 | 1.58:1 | 16_arete_conditionnelle_mesuree |
| M005-DCOILBRENTEU-BAISSE-ALIGNE | REFUSEE | -0.256 | -0.131 | -0.251 | -0.096 | +3.23 | -5.11 | 0.63:1 | 11_invalidation_non_deja_survenue, 12_esperance_positive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DCOILBRENTEU-BAISSE-CONTRARIEN | REFUSEE | -0.256 | -0.131 | -0.251 | -0.096 | +3.23 | -5.11 | 0.63:1 | 11_invalidation_non_deja_survenue, 12_esperance_positive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DCOILWTICO-HAUSSE-ALIGNE | REFUSEE | n/d | n/d | n/d | n/d | n/d | n/d | n/d | 5_bandes_estimables, 12_esperance_positive, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DCOILWTICO-HAUSSE-CONTRARIEN | REFUSEE | n/d | n/d | n/d | n/d | n/d | n/d | n/d | 5_bandes_estimables, 12_esperance_positive, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DCOILWTICO-BAISSE-ALIGNE | REFUSEE | n/d | n/d | n/d | n/d | n/d | n/d | n/d | 5_bandes_estimables, 11_invalidation_non_deja_survenue, 12_esperance_positive, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DCOILWTICO-BAISSE-CONTRARIEN | REFUSEE | n/d | n/d | n/d | n/d | n/d | n/d | n/d | 5_bandes_estimables, 11_invalidation_non_deja_survenue, 12_esperance_positive, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DEXJPUS-HAUSSE-ALIGNE | REFUSEE | -0.008 | -0.072 | -0.073 | +0.030 | +0.61 | -0.71 | 0.85:1 | 8_confirmations_independantes, 9_test_execute_et_vrai, 10_invalidation_fait_date, 11_invalidation_non_deja_survenue, 12_esperance_positive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DEXJPUS-HAUSSE-CONTRARIEN | REFUSEE | -0.008 | -0.072 | -0.073 | +0.030 | +0.61 | -0.71 | 0.85:1 | 10_invalidation_fait_date, 11_invalidation_non_deja_survenue, 12_esperance_positive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DEXJPUS-BAISSE-ALIGNE | REFUSEE | +0.008 | +0.072 | +0.073 | -0.030 | +0.71 | -0.61 | 1.17:1 | 10_invalidation_fait_date, 11_invalidation_non_deja_survenue, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DEXJPUS-BAISSE-CONTRARIEN | REFUSEE | +0.008 | +0.072 | +0.073 | -0.030 | +0.71 | -0.61 | 1.17:1 | 8_confirmations_independantes, 9_test_execute_et_vrai, 10_invalidation_fait_date, 11_invalidation_non_deja_survenue, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DEXUSEU-HAUSSE-ALIGNE | REFUSEE | -0.071 | -0.079 | -0.044 | -0.085 | +0.50 | -0.62 | 0.81:1 | 10_invalidation_fait_date, 11_invalidation_non_deja_survenue, 12_esperance_positive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DEXUSEU-HAUSSE-CONTRARIEN | REFUSEE | -0.071 | -0.079 | -0.044 | -0.085 | +0.50 | -0.62 | 0.81:1 | 8_confirmations_independantes, 9_test_execute_et_vrai, 10_invalidation_fait_date, 11_invalidation_non_deja_survenue, 12_esperance_positive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DEXUSEU-BAISSE-ALIGNE | REFUSEE | +0.071 | +0.079 | +0.044 | +0.085 | +0.62 | -0.50 | 1.24:1 | 8_confirmations_independantes, 9_test_execute_et_vrai, 10_invalidation_fait_date, 11_invalidation_non_deja_survenue, 16_arete_conditionnelle_mesuree |
| M005-DEXUSEU-BAISSE-CONTRARIEN | REFUSEE | +0.071 | +0.079 | +0.044 | +0.085 | +0.62 | -0.50 | 1.24:1 | 10_invalidation_fait_date, 11_invalidation_non_deja_survenue, 16_arete_conditionnelle_mesuree |
| M005-DGS10-HAUSSE-ALIGNE | REFUSEE | +0.014 | -0.019 | -0.045 | +0.060 | +0.49 | -0.56 | 0.86:1 | 11_invalidation_non_deja_survenue, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DGS10-HAUSSE-CONTRARIEN | REFUSEE | +0.014 | -0.019 | -0.045 | +0.060 | +0.49 | -0.56 | 0.86:1 | 11_invalidation_non_deja_survenue, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DGS10-BAISSE-ALIGNE | REFUSEE | -0.014 | +0.019 | +0.045 | -0.060 | +0.56 | -0.49 | 1.16:1 | 12_esperance_positive, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DGS10-BAISSE-CONTRARIEN | REFUSEE | -0.014 | +0.019 | +0.045 | -0.060 | +0.56 | -0.49 | 1.16:1 | 12_esperance_positive, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DGS2-HAUSSE-ALIGNE | REFUSEE | -0.002 | -0.013 | -0.017 | +0.007 | +0.14 | -0.17 | 0.82:1 | 11_invalidation_non_deja_survenue, 12_esperance_positive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DGS2-HAUSSE-CONTRARIEN | REFUSEE | -0.002 | -0.013 | -0.017 | +0.007 | +0.14 | -0.17 | 0.82:1 | 11_invalidation_non_deja_survenue, 12_esperance_positive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DGS2-BAISSE-ALIGNE | REFUSEE | +0.002 | +0.013 | +0.017 | -0.007 | +0.17 | -0.14 | 1.22:1 | 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DGS2-BAISSE-CONTRARIEN | REFUSEE | +0.002 | +0.013 | +0.017 | -0.007 | +0.17 | -0.14 | 1.22:1 | 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DGS30-HAUSSE-ALIGNE | REFUSEE | +0.019 | -0.037 | -0.101 | +0.120 | +0.76 | -0.95 | 0.80:1 | 11_invalidation_non_deja_survenue, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DGS30-HAUSSE-CONTRARIEN | REFUSEE | +0.019 | -0.037 | -0.101 | +0.120 | +0.76 | -0.95 | 0.80:1 | 11_invalidation_non_deja_survenue, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DGS30-BAISSE-ALIGNE | REFUSEE | -0.019 | +0.037 | +0.101 | -0.120 | +0.95 | -0.76 | 1.25:1 | 12_esperance_positive, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DGS30-BAISSE-CONTRARIEN | REFUSEE | -0.019 | +0.037 | +0.101 | -0.120 | +0.95 | -0.76 | 1.25:1 | 12_esperance_positive, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DTWEXBGS-HAUSSE-ALIGNE | REFUSEE | -0.066 | -0.077 | -0.084 | -0.049 | +0.35 | -0.49 | 0.72:1 | 8_confirmations_independantes, 9_test_execute_et_vrai, 10_invalidation_fait_date, 11_invalidation_non_deja_survenue, 12_esperance_positive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DTWEXBGS-HAUSSE-CONTRARIEN | REFUSEE | -0.066 | -0.077 | -0.084 | -0.049 | +0.35 | -0.49 | 0.72:1 | 10_invalidation_fait_date, 11_invalidation_non_deja_survenue, 12_esperance_positive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-DTWEXBGS-BAISSE-ALIGNE | REFUSEE | +0.066 | +0.077 | +0.084 | +0.049 | +0.49 | -0.35 | 1.39:1 | 10_invalidation_fait_date, 11_invalidation_non_deja_survenue, 16_arete_conditionnelle_mesuree |
| M005-DTWEXBGS-BAISSE-CONTRARIEN | REFUSEE | +0.066 | +0.077 | +0.084 | +0.049 | +0.49 | -0.35 | 1.39:1 | 8_confirmations_independantes, 9_test_execute_et_vrai, 10_invalidation_fait_date, 11_invalidation_non_deja_survenue, 16_arete_conditionnelle_mesuree |
| M005-NASDAQ100-HAUSSE-ALIGNE | REFUSEE | +0.277 | -0.040 | +0.443 | +0.203 | +1.50 | -1.40 | 1.07:1 | 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree |
| M005-NASDAQ100-HAUSSE-CONTRARIEN | REFUSEE | +0.277 | -0.040 | +0.443 | +0.203 | +1.50 | -1.40 | 1.07:1 | 8_confirmations_independantes, 9_test_execute_et_vrai, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree |
| M005-NASDAQ100-BAISSE-ALIGNE | REFUSEE | -0.277 | +0.040 | -0.443 | -0.203 | +1.40 | -1.50 | 0.93:1 | 8_confirmations_independantes, 9_test_execute_et_vrai, 11_invalidation_non_deja_survenue, 12_esperance_positive, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-NASDAQ100-BAISSE-CONTRARIEN | REFUSEE | -0.277 | +0.040 | -0.443 | -0.203 | +1.40 | -1.50 | 0.93:1 | 11_invalidation_non_deja_survenue, 12_esperance_positive, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-SP500-HAUSSE-ALIGNE | REFUSEE | +0.164 | -0.047 | +0.205 | +0.155 | +1.12 | -1.12 | 1.00:1 | 8_confirmations_independantes, 9_test_execute_et_vrai, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree |
| M005-SP500-HAUSSE-CONTRARIEN | REFUSEE | +0.164 | -0.047 | +0.205 | +0.155 | +1.12 | -1.12 | 1.00:1 | 8_confirmations_independantes, 9_test_execute_et_vrai, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree |
| M005-SP500-BAISSE-ALIGNE | REFUSEE | -0.164 | +0.047 | -0.205 | -0.155 | +1.12 | -1.12 | 1.00:1 | 8_confirmations_independantes, 9_test_execute_et_vrai, 11_invalidation_non_deja_survenue, 12_esperance_positive, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |
| M005-SP500-BAISSE-CONTRARIEN | REFUSEE | -0.164 | +0.047 | -0.205 | -0.155 | +1.12 | -1.12 | 1.00:1 | 8_confirmations_independantes, 9_test_execute_et_vrai, 11_invalidation_non_deja_survenue, 12_esperance_positive, 13_esperance_non_portee_par_derive, 16_arete_conditionnelle_mesuree, 14_esperance_stable_dans_le_temps |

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

- `BAMLC0A0CM` : percentile REFUSÉ sur 5 ans — profondeur réelle 784 obs / 2.99 ans (début 2024-01-02). R-011 : un percentile calculé sur une série tronquée est sans valeur.
- `BAMLH0A0HYM2` : percentile REFUSÉ sur 5 ans — profondeur réelle 785 obs / 2.99 ans (début 2024-01-02). R-011 : un percentile calculé sur une série tronquée est sans valeur.
- `BAMLH0A0HYM2` : instrument NON ADMISSIBLE — P&L non calculable depuis le dépôt : l'OAS est un spread, et le dépôt ne contient pas le rendement de l'indice, donc pas la duration de spread. Aucune valeur ne peut être produite sans un chiffre extérieur aux données (E-002).
- `BAMLC0A0CM` : instrument NON ADMISSIBLE — P&L non calculable depuis le dépôt : l'OAS est un spread, et le dépôt ne contient pas le rendement de l'indice, donc pas la duration de spread. Aucune valeur ne peut être produite sans un chiffre extérieur aux données (E-002).
- Retards sur la date d'arrêté unique (E-014) : DCOILBRENTEU 1 séance(s), DCOILWTICO 1 séance(s), DEXJPUS 4 séance(s), DEXUSEU 4 séance(s), DTWEXBGS 4 séance(s)

**Vérification tierce (R-032) : NON SATISFAITE pour ce brief.** Le moteur ne dispose d'aucune source extérieure au dépôt. Trois estimateurs **internes** de σ sont publiés côte à côte au §5 ; ce sont des contrôles de cohérence interne, **pas** une vérification tierce, et ils ne sont pas présentés comme telle.

**Ce que ce moteur ne peut pas faire.** Il ne prouve aucune capacité prédictive : la règle de confirmation est une règle de percentile, déclarée et symétrique, pas un modèle validé hors échantillon. Il ne corrige pas la multiplicité : 40 candidats sont évalués et aucune pénalité de sélection n'est appliquée à l'espérance — c'est une limite déclarée, pas un oubli. Il ne voit ni les événements politiques, ni les décisions de banques centrales : le dépôt ne contient que des séries FRED, et toute affirmation de politique monétaire non adossée à `DFF` est refusée (critère 15, faute E-006).

---

*Fin du brief 005. Produit mécaniquement. Ne constitue pas un conseil en investissement.*