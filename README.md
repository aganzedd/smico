# Portfolio Data & Automatisation — Aganze Yusufu Joseph
## Candidature : Responsable Données et Automatisations | SMICO

Ce dépôt présente les projets techniques réalisés en préparation de ma 
candidature chez SMICO. Ils illustrent ma capacité à manipuler votre 
stack (BigQuery, n8n, Looker Studio) et à répondre aux trois axes du 
poste : Data, Tableaux de bord, et Automatisations.

---

## 🏗️ 01 — Pipeline ETL (n8n)

**Objectif** : Simuler un flux quotidien d'extraction, transformation 
et chargement avec alerte en cas d'anomalie.

**Workflow** :
- Déclencheur : tous les jours à 8h00
- Extraction : appel API publique (taux de change)
- Transformation : filtrage, formatage des dates, renommage des champs
- Chargement : envoi vers Google Sheets
- Alertes : notification email en cas d'échec ou de succès
- Logging : traçabilité des exécutions (date, statut, lignes traitées)

**Compétences SMICO** : ETL/ELT, n8n, API REST, webhooks, gestion 
des erreurs, traçabilité.

📁 `01-pipeline-etl-n8n/`
- `workflow.json` — export du workflow n8n
- `screenshot.png` — capture du workflow
- `README.md` — description détaillée

---

## 📊 02 — Dashboard Microfinance (Looker Studio)

**Objectif** : Construire les indicateurs clés du suivi de portefeuille 
crédit.

**Données** : Fichier Google Sheets simulant un portefeuille de crédits 
(PAR, encours, agences, produits).

**KPIs** :
- PAR 30 / PAR 90 (avec formules métier)
- Taux de transformation
- Encours total par agence
- Répartition par produit
- Évolution mensuelle

**Filtres interactifs** : période, agence, produit.

**Compétences SMICO** : Looker Studio, indicateurs microfinance, 
dashboards métiers, vulgarisation.

📁 `02-dashboard-microfinance/`
- `lien-looker-studio.txt` — lien de partage public
- `screenshot.png` — capture du dashboard
- `donnees-demo.csv` — jeu de données simulé

---

## 🗃️ 03 — Requêtes SQL Analytiques (BigQuery)

**Objectif** : Démontrer la maîtrise du SQL avancé sur un Data Warehouse 
Cloud.

**Requêtes** :
- **CTE + agrégation** : rapport de portefeuille par agence (encours, 
  PAR, ticket moyen)
- **Window functions** : classement des agences, évolution mensuelle, 
  comparaison période précédente

**Compétences SMICO** : SQL avancé, modélisation dimensionnelle, 
BigQuery, calcul d'indicateurs de risque.

📁 `03-sql-bigquery/`
- `requete-portefeuille.sql` — CTE et agrégations
- `requete-window-functions.sql` — RANK, LAG, évolution
- `schema-donnees.md` — description des tables et relations

---

## 🤖 04 — Agent IA (Python + Cursor)

**Objectif** : Automatiser la génération d'un rapport de risque crédit 
avec alertes intelligentes.

**Fonctionnalités** :
- Analyse d'un fichier CSV de crédits
- Détection des dossiers à risque (jours de retard &gt; 30)
- Calcul du PAR 30 et de l'encours total
- Génération d'un résumé textuel avec recommandation
- Alerte si taux PAR 30 &gt; 5%

**Développement** : Assisté par Cursor (vibe-coding), itérations 
rapides, tests fonctionnels.

**Compétences SMICO** : IA appliquée, Python, automatisation de 
reporting, détection d'anomalies.

📁 `04-agent-ia-cursor/`
- `agent_rapport_credit.py` — script principal
- `donnees_credits.csv` — données de démonstration
- `README.md` — méthode de développement avec Cursor

---

## 🎯 Pourquoi ce portfolio ?

Je crois que la meilleure façon de prouver son appétence pour la data 
est de construire. Ces projets ont été réalisés en auto-formation 
intensive sur votre stack exacte, car je veux être opérationnel dès mon 
arrivée à Lubumbashi.

**Contact** : aganzedd@gmail.com | +243 970 762 004 | 
linkedin.com/in/aganzedd
