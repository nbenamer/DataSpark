Flight Delay Analytics — PySpark Big Data Project

Analyse complète des retards, annulations, compagnies aériennes, aéroports, saisonnalité, créneaux horaires, et prévisions de risque à partir des données BTS / On-Time Performance (USA).

Projet réalisé avec Hadoop / Spark / Python sur plusieurs dizaines de millions de vols (2004–2024).

📌 Objectifs du projet

Nettoyer et analyser un dataset massif de vols US.

Calculer :

Retards moyens (départ & arrivée)

% vols en retard (≥ 15 min, ≥ 30 min)

Taux d’annulation

Classement compagnies / aéroports

Impact saisonnalité / horaires / routes

Fournir un score global de performance pour compagnies & aéroports.

Générer des visualisations (barplots, camemberts, courbes temporelles).

Permettre à l’utilisateur d’entrer un vol (mois / horaire / aéroport / compagnie) et obtenir son profil de risque.

🗂️ Structure technique

PySpark DataFrame pour les transformations

Scripts d’analyse :

retards_compagnies.py

retards_aeroports.py

saisonnalite.py

creaneaux_horaires.py

routes.py

annulations.py

score_global.py

risk_estimator.py (input utilisateur)

Les données sont issues de :
U.S. Department of Transportation – Bureau of Transportation Statistics

📊 Analyses réalisées
✔️ 1. Classement des compagnies (Reporting_Airline)

Retard moyen à l’arrivée

% vols ≥ 15 min & ≥ 30 min

Taux d’annulation

Score global : score = retard_moyen + 30 × taux_annulation

Donne les meilleures / pires compagnies.

✔️ 2. Classement des aéroports (Origin)

Même logique que les compagnies :

Retard moyen

% retards ≥ 15 min

Taux d'annulation

Score global

➡️ Identifier les aéroports les plus fiables / sensibles.

✔️ 3. Routes & saisonnalité

Retards par mois

Impact de l'été / hiver

Camemberts mois par mois

Variations année par année

✔️ 4. Créneaux horaires

Analyse par DepHour :

Retards moyens

% retard ≥ 15 min

% annulations

Meilleurs & pires créneaux

✔️ 5. Évolution annuelle (2004 → 2024)

Tendances des retards

Hausse / baisse des annulations

Impact long terme (pollution, météo, saturation, régulations FAA…)

🧮 🔥 Calcul du risque utilisateur (script interactif)

Une interface console permet à l’utilisateur de saisir :

Mois

Heure de départ

Aéroport de départ

Aéroport d’arrivée

Compagnie

Tous les champs sont optionnels.

Le script filtre automatiquement les vols correspondants et calcule :

Retard moyen

% retards ≥ 15 min

% retards ≥ 30 min

Taux d’annulation

Score global

Nombre d’échantillons utilisés

Parfait pour estimer le risque d’un vol donné.

📈 Visualisations produites

Barplots (compagnies, aéroports, routes, ranking)

Courbes temporelles (années & heures)

Pie charts (saisonnalité, compagnies)

Comparaisons multiples

Heatmaps horaire × mois (optionnel)

Toutes les visualisations sont faites via matplotlib.

⚙️ Technologies utilisées

PySpark

Hadoop HDFS

Python 3.11

Matplotlib

Pandas

Jupyter / VSCode
