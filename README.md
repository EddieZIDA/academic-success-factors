# Analyse des facteurs de réussite académique

Projet de fouille de données portant sur l'identification des facteurs associés à la réussite des étudiants et sur la détection des profils nécessitant un accompagnement.

**Sujet :** Classification, clustering, sélection de variables. Construire un modèle, interpréter les résultats, éviter les fuites de données et discuter les biais possibles.

## Données

| | |
|---|---|
| Source | UCI Machine Learning Repository, jeu n°697, *Predict Students' Dropout and Academic Success* |
| Origine | Instituto Politécnico de Portalegre (Portugal), inscriptions de 2008/2009 à 2018/2019 |
| Volume | 4 424 étudiants, 36 variables explicatives, 1 variable cible |
| Licence | CC BY 4.0 |
| Lien | https://archive.ics.uci.edu/dataset/697/predict+students+dropout+and+academic+success |

Référence à citer :

> Realinho, V., Machado, J., Baptista, L., & Martins, M. V. (2022). *Predicting Student Dropout and Academic Success*. Data, 7(11), 146. https://doi.org/10.3390/data7110146

## Structure du projet

```
data_mining_project/
├── data/
│   ├── raw/          données brutes et dictionnaire des variables, jamais modifiés
│   └── processed/    données préparées, produites par 02_processing
├── notebooks/
│   ├── 01_eda.ipynb            exploration, sans aucune transformation
│   ├── 02_processing.ipynb     préparation des données
│   └── 03_modelisation.ipynb   modélisation, évaluation, interprétation
├── reports/figures/  graphiques exportés
├── requirements.txt
└── README.md
```

## Reproductibilité

```bash
python -m venv .venv
.venv\Scripts\activate          # Windows
pip install -r requirements.txt
jupyter notebook
```

Exécuter les notebooks dans l'ordre 01, 02, 03. Le dictionnaire des variables est téléchargé une seule fois depuis UCI puis relu dans `data/raw/variables_dictionary.csv`, ce qui rend les notebooks exécutables hors connexion.

---

# Cadrage de l'étude

## Question métier

Une cellule d'accompagnement dispose d'un budget limité (tutorat, suivi, aide financière). Elle cherche à identifier le plus tôt possible les étudiants qui risquent de ne pas obtenir leur diplôme dans les délais, afin de leur proposer un accompagnement.

## Variable cible

La colonne `Target` comporte trois modalités : `Graduate` (49,9 %), `Dropout` (32,1 %) et `Enrolled` (17,9 %, étudiants encore inscrits au-delà de la durée normale du cursus, donc en retard).

L'étude retient une cible binaire :

> **diplômé dans les délais** (`Graduate`) contre **non diplômé dans les délais** (`Dropout` et `Enrolled`)

Ce regroupement correspond à l'objectif du sujet, conserve l'intégralité des 4 424 observations et donne des classes presque équilibrées (49,9 % contre 50,1 %). Les étudiants en retard sont rattachés à la classe à accompagner, car ils relèvent eux aussi d'un besoin de suivi.


## Moment de la prédiction

Une variable n'est utilisable que si elle est connue au moment où la décision est prise. Trois scénarios sont construits et comparés.

| Scénario | Moment | Variables autorisées | Statut dans l'étude |
|---|---|---|---|
| **T0** | À l'inscription | Profil, situation familiale, parcours d'admission, filière, contexte économique | **Modèle principal**, marge d'action maximale |
| **T1** | Fin du 1er semestre | T0 plus les 6 variables du S1 | **Comparaison**, signal plus fort mais fenêtre d'action réduite |
| **T2** | Fin de 1re année | Toutes les variables | **Contre-exemple**, mesure la fuite, sans valeur décisionnelle |

Les variables `Debtor` et `Tuition fees up to date` sont écartées de T0 : leur date de mesure n'est pas documentée et leur comportement est celui d'un symptôme plutôt que d'une cause.

## Critères d'évaluation

Les deux erreurs n'ont pas le même coût. Ne pas repérer un étudiant en difficulté le prive d'un accompagnement, tandis que proposer un tutorat à un étudiant qui aurait réussi seul coûte peu. L'évaluation privilégie donc le **rappel de la classe à risque**, accompagné du F1 et de la PR-AUC, plutôt que l'exactitude globale.

## Validation

Les trois variables macroéconomiques identifient 10 cohortes d'inscription, ce qui permet une validation par cohorte en complément de la validation croisée stratifiée. Une validation par filière (`Course`) est également prévue, afin de vérifier que le modèle ne se contente pas d'apprendre la filière.

## Clustering

Les profils d'étudiants sont construits à partir des **variables T0 uniquement**, pour qu'ils restent identifiables dès la rentrée, au moment où l'accompagnement peut être décidé.

## Règle d'usage

Le modèle a pour finalité de **proposer une aide**. Il ne doit servir ni à sanctionner, ni à filtrer une admission, ni à orienter un étudiant contre son gré. Cette limite conditionne la discussion des biais, notamment sur les variables sensibles (genre, âge, nationalité, statut boursier, besoins éducatifs particuliers).

---

# Bilan de l'exploration (notebook 01)

## 1. Qualité du fichier

Le jeu de données est d'une qualité inhabituelle pour un projet de fouille de données : 4 424 observations, 36 variables explicatives et une cible, **aucune valeur manquante, aucun doublon, aucune colonne constante**. Aucune imputation n'est nécessaire.

Cette propreté apparente masque deux difficultés. D'une part, les types ne reflètent pas la nature des variables : toutes les colonnes sauf `Target` sont stockées en entiers, alors que neuf d'entre elles sont des **codes catégoriels** (filière, nationalité, qualifications et professions des parents). D'autre part, l'absence de valeurs manquantes ne signifie pas que toutes les valeurs sont informatives : les notes nulles du premier semestre se sont révélées être des **manquants déguisés**.

## 2. Ce que les données disent de la réussite

**La cible.** La moitié des étudiants obtient son diplôme dans les délais, un tiers abandonne, 18 % sont en retard. Regroupée en cible binaire, la répartition devient presque parfaitement équilibrée, ce qui dispense a priori de techniques de rééquilibrage.

**Les facteurs connus dès l'inscription.** Quatre variables portent un signal exploitable au moment où l'accompagnement peut être décidé.

| Facteur | Écart observé en taux de diplomation |
|---|---|
| Filière (`Course`) | de **8,2 %** à **71,5 %** selon la filière |
| Statut de boursier | 41,3 % contre **76,0 %** |
| Âge à l'inscription | **60,3 %** chez les 17 à 20 ans contre 28,6 % chez les 24 à 27 ans |
| Genre | 57,9 % contre 35,2 % |

La filière est de loin le facteur le plus discriminant, et elle est disponible dès le premier jour. L'effet de l'âge n'est pas linéaire, il décroît puis remonte après 35 ans, ce qui favorisera les modèles à base d'arbres sur les modèles linéaires.

![Taux de diplomation par filière](reports/figures/08_filieres.png)

**Ce qui ne prédit presque rien à l'inscription.** La note d'admission, que l'on attendrait déterminante, sépare très faiblement les classes : médiane de 123,6 chez les étudiants qui abandonnent contre 127,4 chez les diplômés, avec des distributions largement superposées. La réussite dans cet établissement dépend donc davantage de la situation de l'étudiant que de son niveau scolaire initial.

**La fuite de données, mesurée et non supposée.** Les variables de semestre séparent massivement les classes : la médiane de la note du 2e semestre est de **0 chez les abandons** contre 13 chez les diplômés, et le nombre d'unités validées au S1 passe d'une médiane de 2 à 6. Un modèle entraîné sur ces variables obtiendra d'excellents scores tout en se contentant de constater un décrochage déjà consommé.

**Le vrai signal n'est pas le niveau, c'est la validation.** La décomposition des 718 notes nulles du premier semestre est le résultat le plus exploitable de l'exploration.

| Statut au S1 | Effectif | Dropout | Graduate |
|---|---|---|---|
| Jamais évalué | 349 | 70,5 % | **21,5 %** |
| Évalué, note nulle | 369 | **87,8 %** | **0,5 %** |
| Évalué, note non nulle | 3 706 | 23,0 % | 57,5 % |

Les deux premières situations ne sont pas équivalentes : l'étudiant jamais évalué garde une chance réelle de diplomation (souvent un cas administratif), alors que celui qui compose sans rien valider ne s'en sort quasiment jamais. Et une fois les notes nulles écartées, la note ne sépare presque plus rien (médianes de 12,00 contre 13,02). L'explication juste d'une prédiction défavorable est donc « cet étudiant n'a rien validé », et non « sa note est basse ».

![Décomposition des notes nulles du premier semestre](reports/figures/03b_decomposition_notes.png)

## 3. Points de vigilance

**Variables suspectes.** `Tuition fees up to date` (5,5 % de diplomation contre 56,0 %) et `Debtor` (20,1 % contre 53,8 %) produisent des écarts si extrêmes qu'ils trahissent une information tardive : un étudiant cesse de payer parce qu'il décroche, pas l'inverse. Leur date de mesure n'est pas documentée.

**Redondances.** Cinq paires de variables dépassent 0,8 de corrélation, dont quatre opposent le S1 au S2 (jusqu'à 0,945). La cinquième, entre professions de la mère et du père (0,910), est un **artefact** : ces variables sont des codes, et le coefficient de Pearson y mesure la proximité de numéros arbitraires. Un V de Cramér serait l'outil adapté.

**Variables quasi constantes.** `Educational special needs` (98,9 % d'une seule modalité), `Nacionality` et `International` (97,5 %) apportent peu d'information, et toute conclusion tirée sur ces petits effectifs (51 et 110 étudiants) sera statistiquement fragile, y compris dans l'analyse d'équité.

**Valeurs atypiques, non aberrantes.** 441 étudiants ont plus de 34 ans et abandonnent à 53,7 % contre 32 % en moyenne. Ce sont précisément les profils que le projet doit repérer : les supprimer reviendrait à exclure le public à accompagner. Par ailleurs, 180 étudiants sont inscrits à zéro unité au S1, avec un devenir partagé (42,8 % d'abandon, 41,7 % de diplomation) qui suggère un cas administratif.

**Une ressource cachée.** Les trois variables macroéconomiques ne prennent que 10 combinaisons distinctes, de 362 à 571 étudiants chacune : elles identifient les **cohortes d'inscription**. Le fichier ne contient pas l'année, mais elle est reconstituable, ce qui autorise une validation par cohorte bien plus réaliste qu'un découpage aléatoire.

## 4. Conclusion

Dans cet établissement, la réussite dépend davantage de la **situation** de l'étudiant (filière, bourse, âge) que de son **niveau scolaire d'entrée**. Cette conclusion oriente l'accompagnement vers le soutien matériel et le suivi de l'assiduité plutôt que vers le seul renforcement académique.

---

# Tâches à réaliser

## Préparation des données (notebook 02)

| # | Tâche | Motif |
|---|---|---|
| 1 | Typer les 9 variables codées en catégories | Stockées en entiers, elles seraient traitées comme des quantités |
| 2 | Créer un statut d'évaluation à **trois modalités** (jamais évalué, évalué sans validation, évalué) | Les notes nulles recouvrent deux réalités aux devenirs très différents |
| 3 | Construire la cible binaire « diplômé dans les délais » | Décidée au cadrage |
| 4 | Construire une variable **cohorte** à partir du triplet macroéconomique | Rendre possible la validation temporelle |
| 5 | Regrouper les modalités rares des professions et qualifications des parents | Plus de 30 modalités, dont 20 sous 20 individus |
| 6 | Décider du sort de `Nacionality` (regrouper en binaire ou retirer) | 97,5 % d'une seule modalité |
| 7 | Figer les trois listes de variables T0, T1, T2 | Rendre la protection contre les fuites vérifiable dans le code |
| 8 | Conserver les valeurs atypiques et documenter ce choix | Ce sont des profils réels, cibles de l'accompagnement |

## Modélisation (notebook 03)

| # | Tâche | Motif |
|---|---|---|
| 9 | Découper train et test **avant** tout encodage ou normalisation, et tout enchaîner dans un `Pipeline` | Éviter la fuite technique |
| 10 | Entraîner le même pipeline sur T0, T1 et T2 | Mesurer l'apport réel de chaque bloc temporel |
| 11 | Comparer un modèle linéaire et un modèle à base d'arbres | L'effet de l'âge n'est pas linéaire |

## Évaluation (notebook 03)

| # | Tâche | Motif |
|---|---|---|
| 12 | Privilégier le rappel de la classe à risque, le F1 et la PR-AUC | Les deux erreurs n'ont pas le même coût |
| 13 | Valider par cohorte et par filière (`GroupKFold`) | Vérifier que le modèle ne se limite pas à apprendre la filière ou l'année |

## Interprétation et biais (notebook 03)

| # | Tâche | Motif |
|---|---|---|
| 14 | Traiter la multicolinéarité S1 et S2 en sélection de variables | L'importance se dilue entre variables jumelles |
| 15 | Mesurer les associations entre variables catégorielles avec un V de Cramér | Pearson est inadapté aux codes |
| 16 | Comparer rappel et taux de faux positifs par genre, âge, statut boursier | Variables sensibles, usage orienté vers l'aide et non la sanction |
| 17 | Formuler les interprétations en association et non en causalité | La bourse est aussi un filtre conditionné aux résultats |
