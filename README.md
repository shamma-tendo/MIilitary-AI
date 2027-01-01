# Vanguard Military AI Screening

> **Work in progress**
>
> Vanguard is an experimental Flask application for AI-assisted military candidate
> pre-screening. It is not a validated or production-ready medical or recruitment
> decision system. Candidate recommendations must be reviewed by qualified personnel.

![Vanguard screening concept](docs/vanguard-screening.svg)

## What this application does

Vanguard turns 561 wearable-sensor features into an activity prediction, a physical
performance score, and a preliminary military-role recommendation.

```mermaid
flowchart LR
    A[Candidate wears<br/>activity sensors] --> B[561 sensor features]
    B --> C[Flask screening API]
    C --> D[Scaler]
    D --> E[1D CNN model]
    E --> F[Activity & confidence]
    F --> G[Decision & role guidance]
    G --> H[Dashboard / CSV export]

    I[Administrator] --> J[One candidate form]
    I --> K[Bulk CSV import]
    J --> C
    K --> C
```

### Current interface

- Professional responsive dashboard
- Light and dark themes
- Administrator sign-in and logout presentation
- Single-candidate screening form
- Drag-and-drop or file-picker CSV import
- Candidate registry and recent screening views
- Screening report table and CSV export
- Settings for appearance and model status
- Fitness-themed military cartoon watermark

### Current AI output

The loaded 1D-CNN predicts an activity and confidence score. The application then:

- Produces a PASS, CONDITIONAL PASS, or FAIL decision
- Reports a performance score and movement biomarkers
- Suggests example military roles
- Estimates a low, moderate, or high risk level

## Repository map

```text
MIilitary-AI/
├── app.py                          Flask routes, model loading, scoring, CSV processing
├── kg.py                           Knowledge graph implementation
├── templates/
│   └── index.html                  Complete admin dashboard UI
├── docs/
│   └── vanguard-screening.svg      README concept illustration
├── military_screening_cnn.h5       Trained 1D-CNN model
├── military_screening_cnn.7z       Archived model
├── scaler.pkl                      Fitted feature scaler
├── label_encoder.pkl               Activity label encoder
├── military_knowledge_graph.pkl    Role and risk knowledge graph
├── sample_candidates.csv           Example candidate data
├── requirements.txt                Python dependencies
├── render.yaml                    Render deployment configuration
├── gunicorn_conf.py               Production server settings
├── Procfile                       Process startup command
└── runtime.txt                    Python runtime version
```

## Screening workflow

```mermaid
sequenceDiagram
    actor Admin
    participant UI as Web Dashboard
    participant API as Flask API
    participant ML as CNN + Scaler
    participant KG as Role Guidance

    Admin->>UI: Enter candidate or upload CSV
    UI->>API: POST candidate sensor data
    API->>ML: Scale 561 features
    ML-->>API: Activity, confidence
    API->>KG: Map biomarkers to roles
    KG-->>API: Recommended roles and risks
    API-->>UI: Decision and report
    Admin->>UI: Review or export results
```

## CSV format

The bulk-import endpoint expects 561 numeric feature columns per candidate.

The application also recognizes these optional metadata columns:

| Column | Purpose |
|---|---|
| `candidate_id` or `id` | Candidate identifier |
| `name` | Candidate display name |
| `age` | Candidate age |
| `gender` | Candidate gender |

Download the generated template from the **CSV Import** page or from:

```text
GET /download-template
```

The template includes `candidate_id`, `name`, `age`, `gender`, and 561 feature columns.

## Run locally

### Requirements

- Python 3.11 or newer
- pip
- Approximately 500 MB of available memory

### Start

```bash
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python app.py
```

Open:

```text
http://localhost:5000
```

On this repository's Codespaces environment, the app can also be started with:

```bash
PORT=5001 venv/bin/python app.py
```

## Main routes

| Route | Method | Purpose |
|---|---|---|
| `/` | GET | Web dashboard |
| `/health` | GET | Model and component status |
| `/predict` | POST | Screen one candidate |
| `/batch-predict` | POST | Screen candidates from CSV |
| `/download-template` | GET | Download the CSV template |
| `/download-results` | POST | Export screening results |

Example single-candidate payload:

```json
{
  "candidate_id": "VG-2027-001",
  "sensor_data": [0.12, -0.5, 0.81]
}
```

The `sensor_data` array must contain exactly 561 numeric values for screening.

## Development status

### Working now

- Flask server and AI model loading
- Single-candidate inference
- CSV batch processing
- CSV template and results download
- Responsive dashboard, light/dark themes, and settings
- Candidate registry in the browser session
- Logout/sign-in interface

### Still incomplete

- Secure server-side authentication and authorization
- Persistent candidate database
- Audit logs and role-based access control
- Real wearable-device ingestion
- Formal model validation and calibration
- Production-grade privacy, retention, and consent controls
- Real military eligibility or medical policy integration
- Automated tests and CI
- Deployment secrets and database configuration

## Responsible-use boundary

This repository demonstrates a data-screening workflow. It must not be used alone to:

- Determine medical fitness
- Disqualify a person
- Replace a licensed clinician or trained recruiting officer
- Make decisions from an unvalidated model
- Process real candidate data without legal, privacy, and informed-consent controls

## Deployment

The repository includes `render.yaml`, `Procfile`, and `gunicorn_conf.py` for Render or
Gunicorn deployment.

Typical Gunicorn start:

```bash
gunicorn --config gunicorn_conf.py app:app
```

Before deployment, configure a real authentication service and persistent storage.
