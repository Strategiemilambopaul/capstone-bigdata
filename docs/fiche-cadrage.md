\# Fiche de cadrage - Capstone Big Data Analytics (UPC 2026)



Groupe : oweteshe Ivette strat   |   Secteur : Climat / Agriculture



\## Problématique métier

Quelles provinces de la RDC sont les plus exposées aux extrêmes climatiques

(sécheresse prolongée, pluies intenses) qui menacent les calendriers agricoles,

et comment ces risques évoluent-ils entre 2015 et 2025 ?



\## Jeu de données

\- Source : Open-Meteo Historical Weather API (archive), licence CC BY 4.0

\- Granularité : horaire, chef-lieu des 26 provinces

\- Période : 2015-01-01 à 2025-12-31

\- Volume estimé : \~2,3 millions de lignes (26 x \~96 400 heures)

\- Variables : température, précipitations, humidité relative, vent,

&#x20; évapotranspiration de référence (ET0), humidité du sol

\- Exclusion : aucune donnée NYC TLC



\## KPIs cibles

1\. Cumul mensuel de précipitations par province

2\. Nombre de jours de pluie intense (seuil à justifier dans le README)

3\. Plus longue séquence de jours secs par saison

4\. Anomalie de température mensuelle vs moyenne de la période

5\. Bilan hydrique (précipitations - ET0) par province



\## Modèle en étoile envisagé

\- fact\_weather\_hourly : 1 ligne par province et par heure (mesures)

\- dim\_province : code, nom, chef-lieu, latitude, longitude, zone climatique

\- dim\_date : date, mois, saison (sèche / des pluies), année

\- dim\_time (optionnel) : heure, période de la journée



\## Choix techniques

GCP (GCS + BigQuery), Terraform, Kestra (Docker), Parquet, dbt-bigquery,

Looker Studio. Mode batch. Partition par date, clustering par province.

