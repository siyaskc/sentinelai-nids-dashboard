# SentinelAI: Multi-Model Confidence-Aware Network Intrusion Detection Dashboard

A web-based research prototype that classifies NSL-KDD-compatible network connection records as **Normal** or **Attack** with five models, and shows how confident and how much in agreement they are. It was developed as an M.Sc. Cyber Security and Digital Forensics dissertation project.

> **Status:** repository scaffold and documentation. The source code (`backend/`, `frontend/`, `ml/`, `tests/`) is being added.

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

## Results (KDDTest+)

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

## How to run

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
