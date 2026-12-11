<div align="center">
  <img src="./assets/banner.svg" width="100%" alt="SentinelAI banner"/>
</div>

<div align="center">
  <img src="https://img.shields.io/badge/Stack-Python_·_FastAPI_·_React-0F172A?style=for-the-badge&labelColor=0F172A&logo=python&logoColor=22D3EE" alt="Tech stack"/>
  <img src="https://img.shields.io/badge/Dataset-NSL--KDD-0F172A?style=for-the-badge&labelColor=0F172A" alt="Dataset"/>
  <img src="https://img.shields.io/badge/Status-Scaffold_+_docs-0F172A?style=for-the-badge&labelColor=0F172A" alt="Status"/>
  <img src="https://img.shields.io/badge/M.Sc.-Dissertation-0F172A?style=for-the-badge&labelColor=0F172A" alt="Project type"/>
</div>

<img align="right" src="./assets/readme-hero.svg" width="300" alt="Minimal chart of five model confidence bars feeding an ensemble bar and an attack alert"/>

A web-based research prototype that classifies NSL-KDD-compatible network connection records as **Normal** or **Attack** with five models, and shows how confident and how much in agreement they are. It was developed as an M.Sc. Cyber Security and Digital Forensics dissertation project.

> **Status:** repository scaffold and documentation. The source code (`backend/`, `frontend/`, `ml/`, `tests/`) is being added.

<br clear="all"/>

---

<h2 align="center">Features</h2>

- **Five classifiers:** Logistic Regression, Random Forest, XGBoost, an MLP and a feature-token Transformer
- **Official NSL-KDD split:** 125,973 training and 22,544 test records, no random re-splitting
- **Not just a label:** confidence, model agreement and record-level votes for every scan

<h2 align="center">Architecture</h2>

Uploaded records go through one shared preparation path, every selected model scores them, and the ensemble averages the probabilities before the dashboard shows confidence and agreement.

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#0f172a','primaryTextColor':'#e5e7eb','primaryBorderColor':'#22d3ee','secondaryColor':'#0f172a','tertiaryColor':'#0b1220','lineColor':'#64748b','edgeLabelBackground':'#0b1220','clusterBkg':'#0b1220','clusterBorder':'#1f2937','fontFamily':'monospace'}}}%%
flowchart TB
    T["NSL-KDD traffic<br/>uploaded records"] --> P["Shared preprocessing<br/>train-fitted pipelines"]
    P --> M1["Logistic Regression"]
    P --> M2["Random Forest"]
    P --> M3["XGBoost"]
    P --> M4["MLP"]
    P --> M5["Feature Transformer"]
    M1 --> EN
    M2 --> EN
    M3 --> EN
    M4 --> EN
    M5 --> EN
    EN["Ensemble engine<br/>mean probability · agreement"] --> API["FastAPI service"]
    API --> UI["React dashboard<br/>CSV and PDF reports"]
    classDef core fill:#0f172a,stroke:#22d3ee,stroke-width:2px,color:#e5e7eb;
    classDef edge fill:#0b1220,stroke:#334155,stroke-width:1.5px,color:#cbd5e1;
    class EN core;
    class T,P,M1,M2,M3,M4,M5,API,UI edge;
```

---

## Abstract

Network intrusion detection is an important part of cyber defence because large volumes of connection data cannot be examined manually. SentinelAI addresses a common gap in student projects, where model training stays in a notebook and the demonstration says little about confidence, disagreement or recorded performance.

The project uses the official NSL-KDD training and test files (125,973 and 22,544 records). Thirty-eight numerical and three categorical features are processed with train-fitted pipelines. Five classifiers were implemented: Logistic Regression, Random Forest, XGBoost, a Multilayer Perceptron and a feature-token Transformer. All were trained on `KDDTrain+.txt` and evaluated on the untouched `KDDTest+.txt` using accuracy, precision, recall, F1-score, ROC-AUC and confusion matrices.

A user can upload a compatible file, select models, run a scan, compare probability-based confidence, inspect agreement and record-level votes, and download CSV or PDF reports. With several models selected, the ensemble probability is their arithmetic mean.

## Methodology

1. **Leakage-safe preprocessing.** Encoders and scalers are fitted on the training partition only and reused for evaluation and live scans, through one shared preparation path.
2. **Official split.** Training on `KDDTrain+`, testing on `KDDTest+`; no random re-split. The test set contains 3,750 records from 17 attack names unseen in training.
3. **Five models.** Logistic Regression, Random Forest and XGBoost as benchmarks, an MLP, and a feature-token Transformer (each feature becomes a token; d_model 24, 4 heads, 2 encoder layers, 5 epochs).
4. **Binary labels.** Normal = 0, Attack = 1, decision threshold 0.5, random seed 42.
5. **Online scanning.** A FastAPI service loads the saved artifacts, returns per-model attack probabilities, ensemble confidence, agreement and record-level votes, and generates reports.

<br/>

<h2 align="center">Results / Specs</h2>

## Results (KDDTest+)

Reported in the dissertation. The code that reproduces these figures is not yet published here.

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC | Train time |
|---|---|---|---|---|---|---|
| Logistic Regression | 75.47 | 91.68 | 62.59 | 74.39 | 78.93 | 5.27 s |
| Random Forest | 77.04 | 96.75 | 61.75 | 75.38 | 96.55 | 3.39 s |
| XGBoost | 79.11 | **96.82** | 65.46 | 78.11 | **97.05** | **1.68 s** |
| Neural Network (MLP) | 79.66 | 95.58 | 67.39 | 79.05 | 89.75 | 10.17 s |
| Feature Transformer | **79.72** | 92.65 | **69.91** | **79.69** | 89.91 | 79.94 s |

No model wins on every criterion: the Transformer finds the most attacks, while XGBoost and Random Forest raise the fewest false alarms.

## Limitations

- Educational comparative dashboard, not a live packet-capture or production prevention system.
- Model probabilities are not calibrated.
- The official test split contains previously unseen attacks, which makes it difficult.
- Binary detection only; no multiclass attack typing.

Future work: newer datasets, probability calibration, multiclass detection and controlled live-flow extraction.

## Tech stack

| Layer | Technology |
|---|---|
| Data | Python, pandas, NumPy |
| Machine learning | scikit-learn, XGBoost |
| Deep learning | PyTorch |
| Backend | FastAPI, Uvicorn, Pydantic |
| Frontend | React, Vite, Recharts, Lucide React |
| Reporting | ReportLab, csv |
| Persistence | joblib, PyTorch checkpoint, JSON |
| Testing | pytest, FastAPI TestClient |

## Project structure

```
.
├── backend/app/     FastAPI, inference registry, reporting
├── frontend/src/    React interface and styles
├── ml/              schema, data loading, training, Transformer
├── models/          fitted preprocessors, models, metrics (not committed)
├── data/raw/        NSL-KDD files (download separately, see data/README.md)
├── tests/           automated backend tests
└── docs/            figures and notes
```

<br/>

<h2 align="center">Setup & Usage</h2>

## How to run

> **Not runnable yet.** The source code and the `setup` / `start` scripts are not in this repository. These are the intended steps.

Requirements: Python 3.11 or 3.12, Node.js 20 or newer, and a modern browser. Developed on Windows 10/11.

1. Download the NSL-KDD files into `data/raw/` (see [`data/README.md`](data/README.md)).
2. Run `setup.bat` (Windows) or `setup.sh` to create the virtual environment and install backend and frontend dependencies.
3. Train and save the models with the training script in `ml/`.
4. Start the backend with `start_backend.bat` and check `http://localhost:8000/docs`.
5. Start the frontend with `start_frontend.bat` and open `http://localhost:5173`; the page should show "API connected".
6. Open **Traffic Scanner**, choose a controlled sample or upload a CSV/TXT file, select models, press **Run intelligent scan**, then download the CSV or PDF report.

Run the backend tests with `pytest tests/`.

## Author

Muhammed Siyas K C, M.Sc. Cyber Security and Digital Forensics.
