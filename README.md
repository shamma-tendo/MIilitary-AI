# Sentinel Military Candidate Screening

[![Python](https://img.shields.io/badge/Python-3.11-blue)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-2.3.3-black)](https://flask.palletsprojects.com/)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-CPU-orange)](https://www.tensorflow.org/)
[![Status](https://img.shields.io/badge/Status-Work%20In%20Progress-yellow)](#project-status)

> **Work in progress:** Sentinel is an experimental web application for exploring AI-assisted military candidate screening. It is not a validated recruitment or medical decision system.

![Screening workflow illustration](docs/screening-overview.svg)

## What the application does

Sentinel turns wearable sensor data into an activity prediction and a supporting readiness assessment.

```text
Candidate or demo profile
          |
          v
561 wearable sensor features
          |
          v
Scaler + 1D-CNN activity model
          |
          v
Activity, confidence, biomarkers,
risk level, and role recommendations
```

### Current capabilities

- Screen an individual candidate using a demo profile.
- Register candidate details and cardio measurements.
- Enter 561 wearable feature values manually.
- Upload a one-row candidate CSV.
- Upload a batch CSV for multiple candidates.
- Download the recommended CSV template.
- Download batch screening results.
- Switch between daylight and night interfaces.
- Display role-based administration and session controls.

### Project status

| Area | Status |
|---|---|
| Flask web application | Working |
| Single-candidate demo screening | Working |
| Candidate and cardio intake form | Working prototype |
| Single-candidate CSV import | Working prototype |
| Batch CSV processing | Working |
| CSV result export | Working |
| Night/day themes | Working |
| Officer settings and account controls | Interface prototype |
| Authentication and password storage | Not implemented |
| Persistent candidate database | Not implemented |
| Medical validation | Not completed |
| Production security and audit controls | Not completed |

## Repository map

```text
MIilitary-AI/
├── app.py                         Flask routes and prediction pipeline
├── kg.py                          Military knowledge graph support
├── templates/
│   └── index.html                 Sentinel web interface
├── docs/
│   └── screening-overview.svg     Repository workflow illustration
├── requirements.txt               Python dependencies
├── runtime.txt                    Deployment Python version
├── Procfile                       Production process command
├── gunicorn_conf.py               Gunicorn configuration
├── render.yaml                    Render deployment configuration
├── scaler.pkl                     Fitted feature scaler
├── label_encoder.pkl              Activity label encoder
├── military_knowledge_graph.pkl   Role and risk knowledge graph
├── military_screening_cnn.7z      Compressed trained model
└── sample_candidates.csv          Example batch candidates
```

## User workflow

1. Start or deploy the application.
2. Open the **Single Screen** page and select a demo candidate.
3. Open **Add Candidate** to enter candidate and cardio details.
4. Upload a wearable CSV or paste 561 sensor features.
5. Run the assessment and review confidence, biomarkers, and role recommendations.
6. Use **Batch Analysis** for CSV files containing multiple candidates.
7. Export batch results for further review.
8. Use **Settings** for the daylight theme and administrative interface controls.

## CSV format

The model requires 561 numeric feature columns.

### Batch upload

```csv
candidate_id,name,age,feature_1,feature_2,...,feature_561
CAND001,John Smith,25,0.289,-0.0203,...,-0.991
CAND002,Jane Doe,28,0.278,-0.0167,...,-0.988
```

- `candidate_id`, `name`, and `age` are supported as metadata.
- Feature names should start at `feature_1` and continue through `feature_561`.
- Use `/download-template` or the template button in the interface for a generated CSV.
- `sample_candidates.csv` contains example candidate records.

## Activity classifications

The model can classify six activity types:

- `WALKING`
- `WALKING_UPSTAIRS`
- `WALKING_DOWNSTAIRS`
- `SITTING`
- `STANDING`
- `LAYING`

## Assessment interpretation

The current interface uses the following confidence thresholds:

| Decision | Confidence |
|---|---:|
| PASS | Above 80% |
| CONDITIONAL PASS | 60% to 80% |
| FAIL | Below 60% |

These thresholds are demonstration heuristics. They should not be treated as medically or operationally approved standards.

## Run locally

### Requirements

- Python 3.11
- `pip`
- The model files included in the repository

### Setup

```bash
cd MIilitary-AI
python3.11 -m venv venv
source venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
python app.py
```

Open <http://localhost:5000>.

The application listens on `PORT` when provided, and otherwise defaults to port `5000`.

## Production-style local start

```bash
gunicorn --config gunicorn_conf.py app:app
```

## Health check

```text
GET /health
```

The response reports whether the model, scaler, label encoder, knowledge graph, and complete system are ready.

## API overview

| Route | Method | Purpose |
|---|---|---|
| `/` | GET | Web interface |
| `/health` | GET | Component readiness |
| `/predict` | POST | Screen one 561-feature sensor record |
| `/batch-predict` | POST | Screen multiple candidates from CSV |
| `/download-template` | GET | Download a sample CSV template |
| `/download-results` | POST | Export assessment results |

## Important limitations

- Authentication buttons are currently interface prototypes and do not create real accounts or change credentials.
- Candidate form values are not yet persisted to a database.
- Cardio fields are not yet integrated into model calculations.
- The current model is trained on generic human activity data, not validated military preparedness data.
- Screening decisions require qualified clinical and military review.
- Demonstration predictions must never determine employment, medical, or fitness eligibility.
- Candidate data must be handled according to applicable privacy and security requirements.

## Technology

- **Backend:** Flask
- **Model:** TensorFlow 1D-CNN
- **Data processing:** NumPy, Pandas, scikit-learn
- **Serialization:** joblib and pickle
- **Frontend:** HTML, CSS, and vanilla JavaScript
- **Production server:** Gunicorn

## Contributing

This repository is under active development. Before submitting changes:

1. Create a focused feature branch.
2. Keep candidate and medical data handling explicit.
3. Add or update validation for changed CSV or API behavior.
4. Verify the app locally with the sample CSV.
5. Do not commit secrets or real candidate records.

## License

Add a project license before using this application outside of demonstration or development.
