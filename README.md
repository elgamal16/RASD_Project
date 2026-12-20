<div align="center">

# رَصْد | RASD — Churn Radar

**Predict which customers are about to leave, and act on it before they do.**

[العربية](./README.ar.md) · English

![React](https://img.shields.io/badge/Frontend-React%2018%20%2B%20Vite-61dafb?logo=react&logoColor=white)
![Laravel](https://img.shields.io/badge/Backend-Laravel%2012-ff2d20?logo=laravel&logoColor=white)
![FastAPI](https://img.shields.io/badge/AI%20Service-FastAPI-009688?logo=fastapi&logoColor=white)
![XGBoost](https://img.shields.io/badge/Model-XGBoost%20%2B%20SMOTE-orange)
![i18n](https://img.shields.io/badge/UI-Arabic%20RTL%20%2F%20English-7c3aed)

</div>

![RASD results dashboard](./docs/screenshots/02-results-dashboard.png)

RASD is a churn-prediction web platform for retention teams. Upload a customer file, let the system validate it, and an XGBoost model scores every customer's probability of leaving. RASD then suggests a retention offer and lets you launch an email campaign or open a pre-filled WhatsApp chat in one click.

Built as a project for the AI 2 course, Mansoura University.

## Table of contents

- [Features](#features)
- [Screenshots](#screenshots)
- [Architecture](#architecture)
- [Model and results](#model-and-results)
- [Quick start](#quick-start)
- [Configuration](#configuration)
- [Upload file format](#upload-file-format)
- [Testing](#testing)
- [Deployment](#deployment)
- [Limitations](#limitations)
- [Documentation](#documentation)
- [Team](#team)

## Features

- **End-to-end flow:** sign in → upload CSV/XLSX → column and value validation → analysis → results and customer list → threshold simulation or campaign.
- **Per-customer risk score:** Low (< 30%), Medium (30% to < 50%), High (≥ 50%).
- **Explanatory signals:** approximate drivers per customer, derived from feature importance and how far the customer's values deviate from the training mean. They guide action; they do not prove causation.
- **Suggested retention offers** matched to each customer's situation.
- **Threshold simulation and cost estimate** to see the effect of moving the risk cutoff.
- **Campaigns and history:** saved campaigns, analysis history, and CSV export of results.
- **Bilingual UI:** Arabic (RTL) and English (LTR).
- **Safe by default:** campaigns run in `dryrun` mode and send nothing. Real delivery needs `NOTIFY_MODE=live` plus SMTP (email) or Twilio (messaging). Automatic sending after analysis also requires `AUTO_NOTIFY_ENABLED=true`.
- **WhatsApp button:** opens a chat with a prepared message directly from the customer table. It bypasses any messaging provider and needs no setup.

## Screenshots

Captured from a run on `data/sample_upload.csv` (200 customers). They illustrate the UI and are not a general benchmark of the model.

<table>
  <tr>
    <td width="50%"><img src="./docs/screenshots/01-upload.png" alt="Upload"><br><b>Upload</b> — CSV/XLSX up to 15 MB, sample file download, four-step journey.</td>
    <td width="50%"><img src="./docs/screenshots/02-results-dashboard.png" alt="Results dashboard"><br><b>Results dashboard</b> — totals, risk distribution, churn by contract type, reachable at-risk customers.</td>
  </tr>
  <tr>
    <td width="50%"><img src="./docs/screenshots/03-customers-table.png" alt="Customers table"><br><b>Customers table</b> — search, filters (risk, prediction, channel), top driver per customer, per-row WhatsApp, one-click select all high-risk.</td>
    <td width="50%"><img src="./docs/screenshots/04-campaign-studio.png" alt="Campaign studio"><br><b>Campaign studio</b> — audience, offer and channel (WhatsApp, email, smart), message preview and excluded-customer count before sending.</td>
  </tr>
  <tr>
    <td width="50%"><img src="./docs/screenshots/05-model-performance.png" alt="Model performance"><br><b>Model performance</b> — accuracy metrics, confusion matrix, operating risk bands, train/test sizes.</td>
    <td width="50%"><img src="./docs/screenshots/06-feature-importance.png" alt="Feature importance"><br><b>Key churn factors</b> — XGBoost feature ranking. It shows contribution, not direction of effect or causality.</td>
  </tr>
  <tr>
    <td width="50%"><img src="./docs/screenshots/07-analyses-history.png" alt="Analysis history"><br><b>Analysis history</b> — reopen or delete past analyses.</td>
    <td width="50%"><img src="./docs/screenshots/08-settings.png" alt="Settings"><br><b>Settings</b> — outbound SMTP server. The password is stored encrypted and never shown again.</td>
  </tr>
</table>

## Architecture

```mermaid
flowchart LR
    B["Browser<br/>React + Vite"] -->|REST + bearer token| L["Laravel API<br/>auth · validation · storage · campaigns"]
    L -->|shared internal token| F["FastAPI service<br/>XGBoost inference"]
    L --> D[("MySQL / SQLite")]
    F --> M["ai/model/model.joblib"]
```

| Component | Folder | Role |
|---|---|---|
| Frontend | `frontend/` | React 18, TypeScript, Vite, Tailwind CSS, TanStack Query, Recharts, i18next |
| Backend | `laravel-backend/` | Authentication, file validation, storage, analyses, campaigns, SMTP settings |
| AI service | `ai_service/` | FastAPI app that loads `ai/model/model.joblib`, validates and scores files; protected by a shared internal token |
| Model and training | `ai/` | Preprocessing, training, column definitions |
| Data | `data/` | `telco_original.csv` (training) and `sample_upload.csv` (200 rows, for trying the app) |
| Documents | `docs/`, `evaluation_materials/` | Proposal, presentation, study guides, research paper, evaluation results |

## Model and results

- **Data:** 7,043 customers, 21 columns; 1,869 churned (about 26.5%).
- **Preprocessing:** `LabelEncoder` with `get_dummies`, then SMOTE inside the pipeline on training data only.
- **Model:** `XGBClassifier` (100 trees, `max_depth=5`, `learning_rate=0.1`).
- **Split:** 80/20 with `random_state=42` (5,634 train / 1,409 test).

| Metric (test set) | Value |
|---|---:|
| Accuracy | 80.55% |
| Precision | 63.8% |
| Recall | 61.4% |
| F1 | 62.6% |
| ROC-AUC | 0.854 |

These figures come from a single split and are not a guarantee of performance on new data. See [`evaluation_materials/ml_submission`](./evaluation_materials/ml_submission) for details.

## Quick start

**Prerequisites:** Docker (or Python 3.13) for the AI service, PHP 8.2+ with Composer, Node.js with npm, and SQLite or MySQL.

### 1. AI service

From the project root:

```bash
docker build -f ai_service/Dockerfile -t rasd-ai .
docker run --rm -p 8001:8000 -e AI_SERVICE_TOKEN=<secret> rasd-ai
```

### 2. Laravel API

```bash
cd laravel-backend
cp .env.example .env
composer install
php artisan key:generate
```

In `.env`, set `AI_SERVICE_URL=http://127.0.0.1:8001` and `AI_SERVICE_TOKEN` to the same value used above, then pick a database:

<details>
<summary><b>Option A — SQLite (fastest for local use)</b></summary>

Set `DB_CONNECTION=sqlite`, delete the `DB_HOST`, `DB_PORT`, `DB_DATABASE`, `DB_USERNAME` and `DB_PASSWORD` lines, then create the database file:

```bash
touch database/database.sqlite          # Linux / macOS
type nul > database\database.sqlite     # Windows (cmd)
```
</details>

<details>
<summary><b>Option B — MySQL</b></summary>

Keep `DB_CONNECTION=mysql` and fill in the `DB_*` values for a database you have already created.
</details>

Create the tables and demo account, then start the server:

```bash
php artisan migrate --seed
php artisan serve --port=8000
```

### 3. Frontend

```bash
cd frontend
cp .env.example .env
npm install
npm run dev
```

The default is `VITE_API_URL=http://127.0.0.1:8000`. Open <http://localhost:5173>. Use `npm run build` for production only.

### 4. Sign in

`migrate --seed` creates a demo account for local use:

| Field | Value |
|---|---|
| Username | `admin` |
| Password | `12345678` |

> [!WARNING]
> This account is for your own machine only. Change the password from the Settings page, or edit `laravel-backend/database/seeders/DatabaseSeeder.php`, before exposing the project on any public server. Running `php artisan db:seed` again resets the password to the value above.

Sessions are valid for 7 days.

## Configuration

| Variable | Where | Description |
|---|---|---|
| `AI_SERVICE_URL` | Laravel | URL of the AI service |
| `AI_SERVICE_TOKEN` | Laravel + AI service | Shared secret; must match on both sides |
| `NOTIFY_MODE` | Laravel | `dryrun` (default, nothing is sent) or `live` |
| `AUTO_NOTIFY_ENABLED` | Laravel | Send automatically after analysis; default `false` |
| `TWILIO_AUTH_TOKEN`, `TWILIO_WHATSAPP_FROM` | Laravel | Real message delivery through Twilio |
| `CORS_ALLOWED_ORIGINS` | Laravel | Frontend origin; must be set in production |
| `VITE_API_URL` | Frontend | Laravel API URL |

SMTP passwords are encrypted with `APP_KEY`. Back it up: changing it makes saved SMTP credentials unreadable. Never commit `.env` files or secret tokens.

## Upload file format

- **Formats:** CSV and XLSX, up to 15 MB.
- **Required columns:** `customerID` plus the 18 model columns: `gender`, `SeniorCitizen`, `Partner`, `Dependents`, `tenure`, `PhoneService`, `MultipleLines`, `InternetService`, `OnlineSecurity`, `OnlineBackup`, `DeviceProtection`, `TechSupport`, `StreamingTV`, `StreamingMovies`, `Contract`, `PaperlessBilling`, `PaymentMethod`, `MonthlyCharges`.
- **Optional:** `PhoneNumber` and `Email` (not used by the model). Missing required columns stop the analysis; rows with blocking errors are excluded; phone and email problems appear as warnings.
- Try it with [`data/sample_upload.csv`](./data/sample_upload.csv).

## Testing

```bash
# Laravel
cd laravel-backend && php artisan test

# AI service
python -m pytest ai_service/tests -q

# Frontend
cd frontend && npm test
```

## Deployment

Hosting details are in [laravel-backend/README.md](./laravel-backend/README.md). The Python service needs a host that can run a persistent process (for example Docker); it will not run on shared PHP hosting. Keep `NOTIFY_MODE=dryrun` until you have verified your messaging provider and customer-consent procedures.

## Limitations

- Evaluated on the Telco dataset only, not on a real company's data.
- Metrics come from one train/test split.
- Risk drivers are indicative, not causal.
- Training data `data/telco_original.csv` resembles the well-known IBM Telco Customer Churn dataset, but this repository does not document its original source or license. Add them before redistributing.

## Documentation

- [Project proposal](./docs/RASD_Project_Proposal.pdf)
- [Presentation](./docs/RASD_Project_Presentation.pdf)
- [Project guide (Arabic)](./RASD_Project_Guide_AR.pdf)
- [Research paper](./evaluation_materials/research_paper/RASD_Research_Paper.pdf)

## Team

| Name | Role |
|---|---|
| Abdurhman Elgamal | Team Leader |
| Abdurhman Ezzat | Member |
| Abdurhman Sabry | Member |
| Marwan Elsaka | Member |
| Ali Yasser | Member |

Supervised by Dr. Sara Elmetwally and teaching assistant Mohamed Salama, November 2026.
