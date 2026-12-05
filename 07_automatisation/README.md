# TuniShop · Étape 7 : automatisation de la chaîne complète

Les rapports et procès-verbaux de cette étape la numérotent 6 : elle a été réalisée avant les analyses et le ML. La correspondance des numéros est dans le README racine.

Auteure : Sarra Abdeljaouad. Kit version 1.0 du 02/11/2026, job final du 06/11/2026, phase validée sans réserve le 14/11/2026.

```
donnees_brutes ─► Staging (Python) ─► DWH (SSIS) ─► Cubes (SSAS) ─► Analyses et ML (notebooks)
```

Deux modes, à n'activer **jamais en même temps** :

| Mode | Qui décide quand ? | Qui exécute ? | Pour quoi |
|---|---|---|---|
| A. Windows | SQL Server Agent (planification quotidienne) | SQL Server Agent | L'exploitation réelle, simple et robuste |
| B. Airflow + Docker | Airflow (dans Docker) | SQL Server Agent, à la demande d'Airflow | La démonstration portfolio |

## Contenu

| Fichier | Où l'exécuter | Rôle |
|---|---|---|
| `mode_a_sql_agent/A01_Creer_job_TuniShop_Chaine_complete.sql` | SSMS, `localhost` | Crée le travail « TuniShop - Chaine complete » et ses 5 premières étapes (staging, DWH dimensions, DWH faits, cubes, journal du cube) |
| `../06_analyses_ml/00_Commun/sql/07_Etape_job_Agent.sql` | SSMS, `localhost` | Ajoute la 6e étape « Analyse et publication (notebooks) », qui lance `executer_analyse.py` |
| `mode_a_sql_agent/A02_Automatisation_22h.sql` | SSMS, `localhost` | Planifie le travail chaque nuit à 22 h |
| `mode_a_sql_agent/A03_Désactiver_22h.sql` | SSMS, `localhost` | Désactive la planification |
| `mode_a_sql_agent/A04_Réactiver_22h.sql` | SSMS, `localhost` | Réactive la planification |
| `python/executer_notebooks.py` | Ton environnement Python | Lanceur générique de notebooks (papermill) du kit 1.0, journalisé dans TuniShop_ADMIN. Le job final utilise à sa place `06_analyses_ml/00_Commun/executer_analyse.py` |
| `python/requirements_automatisation.txt` | `pip install -r` | papermill, ipykernel, pyodbc |
| `mode_b_airflow_docker/sql/01_Login_Airflow_et_Travaux_AF.sql` | SSMS, `localhost` (instance ABDELJAOUAD) | Compte SQL d'Airflow et 3 travaux « TuniShop AF », clonés des 6 étapes du job de nuit |
| `mode_b_airflow_docker/Dockerfile`, `requirements.txt`, `.env.example` (à copier en `.env`) | Docker Desktop | Image Airflow 3.3.2 + pilote SQL Server |
| `mode_b_airflow_docker/docker-compose.yaml` | Docker Desktop | Fichier officiel Airflow 3.3.2, image locale, exemples désactivés |
| `mode_b_airflow_docker/dags/tunishop_chaine_complete.py` | Dossier `dags` | Le DAG : contrôle, staging, DWH et cubes, analyses ML, bilan |

Le guide pas à pas (`docs/TuniShop - Guide d'automatisation (modes A et B).pdf`) détaille chaque étape.

## Le job de nuit (mode A)

| N° | Étape | Type | Créée par |
|---|---|---|---|
| 1 | 01 Staging (Python) : `tunishop_pipeline.py tout --forcer` | CmdExec | A01 |
| 2 | 02a DWH Dimensions | SSIS | A01 |
| 3 | 02b DWH Faits | SSIS | A01 |
| 4 | 03 Cubes SSAS (traitement complet) | Analysis Services | A01 |
| 5 | 03b Journaliser le cube | T-SQL | A01 |
| 6 | Analyse et publication (notebooks) : `executer_analyse.py` | CmdExec | `07_Etape_job_Agent.sql` |

Chaque étape passe à la suivante en cas de succès et arrête le job en cas d'échec : l'analyse ne tourne jamais sur un DWH mal chargé.

## Démarrage rapide

```powershell
# Mode A, dans SSMS (localhost), dans cet ordre :
#   1. mode_a_sql_agent\A01_Creer_job_TuniShop_Chaine_complete.sql   (adapter @python et @racine_projet)
#   2. ..\06_analyses_ml\00_Commun\sql\07_Etape_job_Agent.sql         (adapter @python, @racine, @profil)
#   3. test manuel du job, puis mode_a_sql_agent\A02_Automatisation_22h.sql

# Mode B
cd mode_b_airflow_docker
mkdir dags, logs, plugins, config -Force
docker compose build
docker compose up airflow-init
docker compose up -d
# http://localhost:8080  (airflow / airflow)
```

## Validation

Phase validée sans réserve le 14/11/2026 (PV version 1.1), sur le PC TuniShop réel :

- **Mode A** : 9 critères d'acceptation conformes sur 9. 6 nuits réussies sans intervention (06, 07, 08, 10, 11 et 14/11/2026), durée moyenne 1 h 15.
- **Mode B** : 12 critères conformes sur 12. 3 exécutions complètes réussies le 13/11/2026, durée moyenne 1 h 30. Le compte `airflow_tunishop` est limité à `msdb` (rôle SQLAgentOperatorRole).
- **Anomalies** : 7 relevées (AN1 à AN7), toutes corrigées, closes ou acceptées. La réserve R1 (planification à réactiver) a été levée le 14/11/2026 par la nuit de 22 h réussie.
- **Règle d'exploitation** : un seul mode à la fois. Le DAG refuse de démarrer si le job de nuit tourne, et `audit.usp_ouvrir_lot` refuse un second lot.

| Document | Contenu |
|---|---|
| `validation/Rapport_Validation_Phase_Automatisation.pdf` | Rapport de validation |
| `validation/Controles_Validation_Phase_Automatisation.xlsx` | Critères, anomalies et inventaire des 56 captures |
| `validation/Preuves_Phase_Automatisation.pdf` | Captures commentées |
| `validation/PV_Validation_Phase_Automatisation.pdf` | Procès-verbal de validation |
| `docs/TuniShop - Guide d'automatisation (modes A et B).pdf` | Guide pas à pas des deux modes |
