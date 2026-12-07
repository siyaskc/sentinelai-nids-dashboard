<img src="https://capsule-render.vercel.app/api?type=waving&height=200&color=0:020A04,45:00A82D,100:00FF41&text=SentinelAI&fontColor=FFFFFF&fontSize=62&fontAlignY=38&animation=fadeIn&desc=Five%20models.%20One%20verdict.%20Zero%20blind%20trust&descColor=FFFFFF&descSize=19&descAlignY=60" width="100%" alt="Gradient wave header for SentinelAI: Multi-Model Confidence-Aware Network Intrusion Detection Dashboard"/>

<img align="right" src="./assets/readme-hero.svg" width="340" alt="Matrix green code rain behind five model confidence bars and a crimson attack alert"/>

# SentinelAI: Multi-Model Confidence-Aware Network Intrusion Detection Dashboard

### Five models walk into a dashboard. It shows who's confident and who's guessing.

A web-based research prototype that classifies NSL-KDD-compatible network connection records as **Normal** or **Attack** with five models, and shows how confident and how much in agreement they are. It was developed as an M.Sc. Cyber Security and Digital Forensics dissertation project.

> **Status:** repository scaffold and documentation. The source code (`backend/`, `frontend/`, `ml/`, `tests/`) is being added.

- 🧪 **Five classifiers:** Logistic Regression, Random Forest, XGBoost, an MLP and a feature-token Transformer
- 📊 **Official NSL-KDD split:** 125,973 training and 22,544 test records, no random re-splitting
- 🚨 **Not just a label:** confidence, model agreement and record-level votes for every scan
- 🎓 **M.Sc. dissertation project:** honest limitations section included

![Python](https://img.shields.io/badge/Python_3.11%2F3.12-00A82D?style=for-the-badge&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-00FF41?style=for-the-badge&logoColor=black)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Dissertation](https://img.shields.io/badge/M.Sc._DISSERTATION-DC143C?style=for-the-badge)
![Status](https://img.shields.io/badge/STATUS-SCAFFOLD_%2B_DOCS-FF1744?style=for-the-badge)

<br clear="all"/>

<div align="center">
<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=21&duration=3000&pause=900&color=00FF41&background=020A04&center=true&vCenter=true&width=760&height=56&lines=Five+models.+One+dashboard.;Confidence%2C+agreement%2C+and+record-level+votes;Leakage-safe+preprocessing%2C+official+NSL-KDD+split;Intrusion+detection+that+shows+its+work" alt="Animated typing text for sentinelai-nids-dashboard"/>
</div>

---

## 🧭 Packet-to-Prediction Pipeline

The documented design: records are prepared with train-fitted pipelines, scored by five models behind a FastAPI service, combined into an ensemble confidence, and shown in the React dashboard. The source code is still being added, so this is the planned flow described below.

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#04140a','primaryTextColor':'#C8FFD6','primaryBorderColor':'#00FF41','lineColor':'#00FF41','tertiaryColor':'#020A04','edgeLabelBackground':'#020A04','fontFamily':'monospace'}}}%%
flowchart TB
    DATA["📥 NSL-KDD traffic<br/>KDDTrain+ · KDDTest+<br/>or an uploaded CSV/TXT"] --> PREP["🧼 Leakage-safe preprocessing<br/>38 numeric + 3 categorical<br/>train-fitted encoders and scalers"]

    subgraph API["⚡ FastAPI service · multi-model inference · loads saved artifacts"]
        direction TB
        M1["Logistic Regression"]
        M2["Random Forest"]
        M3["XGBoost"]
        M4["MLP"]
        M5["Feature Transformer"]
        ENS["🎯 Ensemble and confidence engine<br/>mean probability · agreement · record votes"]
    end

    PREP --> M1
    PREP --> M2
    PREP --> M3
    PREP --> M4
    PREP --> M5
    M1 --> ENS
    M2 --> ENS
    M3 --> ENS
    M4 --> ENS
    M5 --> ENS

    ENS --> UI["📊 React + Vite dashboard<br/>Traffic Scanner · Recharts"]
    UI --> RPT["📄 CSV and PDF reports"]
    TRAIN["🏋️ ml/ training<br/>KDDTrain+ only · seed 42"] -.->|"joblib + checkpoint"| API

    classDef green fill:#00FF41,stroke:#020A04,color:#020A04,stroke-width:2px;
    classDef dark fill:#04140a,stroke:#00FF41,color:#C8FFD6,stroke-width:2px;
    classDef red fill:#DC143C,stroke:#ffffff,color:#ffffff,stroke-width:2px;
    classDef alert fill:#FF1744,stroke:#ffffff,color:#ffffff,stroke-width:2px;
    class DATA,PREP,TRAIN dark;
    class M1,M2,M3,M4,M5 green;
    class ENS red;
    class UI,RPT alert;
```

Binary labels only (Normal = 0, Attack = 1) at a 0.5 threshold. With several models selected, the ensemble probability is their arithmetic mean.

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

---

## 📊 Repo Vibes

<div align="center">

<img src="https://github-readme-stats.vercel.app/api/pin/?username=siyaskc&repo=sentinelai-nids-dashboard&title_color=00FF41&text_color=C8FFD6&icon_color=DC143C&bg_color=020A04&border_color=00FF41" alt="Repository card for sentinelai-nids-dashboard"/>
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=siyaskc&layout=compact&langs_count=6&title_color=00FF41&text_color=C8FFD6&bg_color=020A04&border_color=00FF41" alt="Top languages card"/>

![Last commit](https://img.shields.io/github/last-commit/siyaskc/sentinelai-nids-dashboard?style=for-the-badge&color=00FF41&labelColor=020A04)
![Repo size](https://img.shields.io/github/repo-size/siyaskc/sentinelai-nids-dashboard?style=for-the-badge&color=DC143C&labelColor=020A04)
![Top language](https://img.shields.io/github/languages/top/siyaskc/sentinelai-nids-dashboard?style=for-the-badge&color=00FF41&labelColor=020A04)

</div>

Made by [Muhammed Siyas K C](https://github.com/siyaskc) · [Portfolio](https://siyas.vercel.app/)

<img src="https://capsule-render.vercel.app/api?type=waving&section=footer&height=120&color=0:DC143C,50:00A82D,100:00FF41" width="100%" alt="Gradient wave footer"/>
