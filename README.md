# Anomaly Alerts: Finding Unusual Machine Behaviour

A project that watches a machine's temperature sensor and raises an **alert** when something looks unusual, without ever being told what "unusual" means. It uses two unsupervised models, **Isolation Forest** and **DBSCAN**, and judges them the way a real team would: by how many alerts are real, how many incidents are caught, and how many alerts per day people must read.

Based on the slide "Where unsupervised learning is used" (C05, slide 37), card *Anomaly alerts*.

## Contents
1. [Problem](#1-problem)
2. [Words you need to know](#2-words-you-need-to-know)
3. [Dataset](#3-dataset)
4. [Project workflow](#4-project-workflow)
5. [Feature engineering](#5-feature-engineering)
6. [Models used and how they work](#6-models-used-and-how-they-work)
7. [How the alerts are evaluated](#7-how-the-alerts-are-evaluated)
8. [Results](#8-results)
9. [Set up and run from scratch](#9-set-up-and-run-from-scratch)
10. [Common errors and fixes](#10-common-errors-and-fixes)
11. [Project structure](#11-project-structure)
12. [Limitations](#12-limitations)
13. [Future work](#13-future-work)

---

## 1. Problem
Raise an alert when a machine's behaviour becomes unusual, so engineers can act before a failure.

There are no labels saying "this reading is bad" when the model is built. This is **unsupervised learning**: the model learns what normal looks like and flags what does not fit.

**Two costs matter:**
- **Missed incident:** a real problem raises no alert, and the machine fails.
- **Alert fatigue:** too many false alerts, so people stop reading them and miss the real one.

## 2. Words you need to know

| Word | Simple meaning |
|---|---|
| **Anomaly** | A reading that is unusual compared with normal behaviour |
| **Unsupervised learning** | Learning from data with no answer column (no `y`) |
| **Alert** | A reading the model flags as unusual |
| **Precision of alerts** | Of all alerts raised, how many were real problems |
| **Incident** | A real problem period, for example a machine failure |
| **Alert fatigue** | Too many alerts, so humans start ignoring them |
| **Z-score** | How many standard deviations a value is from its normal level |
| **Noise point** | In DBSCAN, a point that belongs to no dense group |

## 3. Dataset
From the Numenta Anomaly Benchmark: **machine temperature readings from an industrial machine**, one reading every 5 minutes.

| File | Content |
|---|---|
| `machine_temperature.csv` | 22,695 readings over 78 days (timestamp and temperature value) |
| `anomaly_windows.csv` | 4 known problem periods, about 2 days each, including a system failure |

About **10%** of readings fall inside a problem period. The known periods are **never used for training**. They are used only afterwards, like a person reviewing the alerts.

The data also contains sudden drops (for example down to about 2 degrees), which look like sensor glitches or shutdowns.

## 4. Project workflow
```
Load readings and the known problem periods
   |
Plot the timeline
   |
Feature engineering (5 features describe recent behaviour)
   |
Scale the features
   |
Baselines: random alerts, simple 3-sigma rule
   |
Model 1: Isolation Forest (alert budget 1%)
Model 2: DBSCAN (eps from the k-distance plot)
   |
Evaluate: precision, incidents caught, alerts per day
   |
Alert-budget sweep (alert fatigue trade-off)
   |
Look at the alerts on the timeline
```

## 5. Feature engineering
One temperature number cannot show a **change in behaviour**, so each reading is described together with its recent context.

| Feature | Meaning |
|---|---|
| `value` | The temperature itself |
| `roll_mean` | Average over the last hour (12 readings) |
| `roll_std` | How much it varied in the last hour |
| `diff` | Change since the previous reading (sudden jumps) |
| `dev` | Distance from the last 24 hours' typical level, in standard deviations |

All features are scaled so that none dominates the distance calculations.

## 6. Models used and how they work

### Baseline 1: random alerts
Flag 1% of readings at random. It shows what "no skill" looks like (precision about the same as the 10% share of problem time).

### Baseline 2: simple rule
Alert when the reading is more than 3 standard deviations from its 24-hour level. Easy to explain, but it raises many alerts.

### Model 1: Isolation Forest
Builds many random trees that try to **isolate** each reading with random splits.
- A normal reading sits among many similar ones, so it needs **many** splits to isolate.
- An unusual reading is alone, so it is isolated in **very few** splits and gets a high anomaly score.

`contamination = 0.01` is the **alert budget**: flag the 1% most unusual readings, about 3 alerts a day. This is a business choice, not learnt from the labels.

### Model 2: DBSCAN (noise points as alerts)
Groups readings that are packed closely together. A reading that belongs to no dense group is **noise**, and noise points are the alerts.
- `min_samples = 10`: how many neighbours make an area dense.
- `eps = 1.2`: how close counts as close. It was chosen from the **k-distance plot**, which sorts every point's distance to its 10th nearest neighbour. Where the curve bends sharply upward, the far-out points begin.

## 7. How the alerts are evaluated
A person would review every alert, so the evaluation copies that.

| Metric | Meaning | Cost it covers |
|---|---|---|
| **Precision** | Share of alerts inside a known problem period | Wasted effort |
| **Incidents caught** | Problem periods that got at least one alert, out of 4 | Missed incidents |
| **Alerts per day** | Average alerts a team must read daily | Alert fatigue |
| **Alert events per day** | Alerts within one hour merged into one event | Realistic workload |

## 8. Results

| Method | Alerts | Precision | Incidents caught | Alerts per day | Alert events per day |
|---|---|---|---|---|---|
| Random 1% | 238 | 0.084 | 4/4 | 3.05 | 2.68 |
| Rule: abs(z) > 3 | 1,230 | 0.136 | 4/4 | 15.77 | 0.76 |
| **Isolation Forest** | 227 | **0.753** | 4/4 | 2.91 | 0.33 |
| DBSCAN noise | 130 | 0.646 | 4/4 | 1.67 | 0.28 |

**The alert-budget trade-off (Isolation Forest)**

| Share of readings flagged | Alerts per day | Precision | Incidents caught |
|---|---|---|---|
| 0.2% | 0.59 | 0.935 | 3/4 |
| 0.5% | 1.46 | 0.719 | 4/4 |
| 1% | 2.91 | 0.753 | 4/4 |
| 2% | 5.82 | 0.756 | 4/4 |
| 5% | 14.55 | 0.541 | 4/4 |
| 10% | 29.10 | 0.467 | 4/4 |

**Reading the results**
- Both models are far better than random alerts and the simple rule, **without any labels used for training**.
- Isolation Forest gave about 75% precision at about 3 alerts a day. DBSCAN was more selective with fewer alerts.
- A tiny budget gives very high precision but misses an incident. A large budget catches everything but buries the team: beyond about 2% flagged, precision falls from 76% to 47%.
- Merging alerts within an hour turns about 3 alerts a day into one alert event every 3 days, which is far easier to review.

Numbers can shift slightly with different library versions.

## 9. Set up and run from scratch

**Step 1:** Install Python 3.12 and check with `python --version`.

**Step 2:** Create the folder and open it in VS Code:
```
cd D:\ML-COURSE
mkdir anomaly-alerts
cd anomaly-alerts
code .
```

**Step 3:** Create and activate the environment (note the `.\`):
```
python -m venv .venv
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\.venv\Scripts\Activate.ps1
```
The prompt must start with `(.venv)`.

**Step 4:** Install the libraries:
```
pip install numpy pandas scikit-learn matplotlib jupyter ipykernel
pip freeze > requirements.txt
```

**Step 5:** Put `machine_temperature.csv` and `anomaly_windows.csv` in the same folder as the notebook.

**Step 6:** Open `anomaly-alerts.ipynb`, click **Select Kernel**, choose **Enter Interpreter Path**, and pick `.venv\Scripts\python.exe` from this folder. Do not use Quick Create.

**Step 7:** Click **Run All**. It takes under a minute and creates a `plots` folder.

## 10. Common errors and fixes

| Error | Cause | Fix |
|---|---|---|
| `No module named 'numpy'` | Wrong kernel | Select the `.venv` of this folder |
| `FileNotFoundError: machine_temperature.csv` | CSV not next to the notebook | Put both CSV files in the notebook's folder |
| `.venv\Scripts\Activate.ps1` fails | Missing `.\` | Type `.\.venv\Scripts\Activate.ps1` |
| `%pip` not recognised | `%pip` works only in a notebook cell | In the terminal use plain `pip` |

## 11. Project structure
```
anomaly-alerts/
├── anomaly-alerts.ipynb      # full project: code, plots, outputs
├── machine_temperature.csv   # sensor readings
├── anomaly_windows.csv       # known problem periods (used only for checking)
├── requirements.txt
├── plots/                    # saved figures
├── .gitignore
└── README.md
```

## 12. Limitations
- One machine and one sensor, so results may not carry over to other equipment.
- The problem periods are very wide (about 2 days each), so any alert inside one counts as a hit. Precision is therefore generous.
- Features and settings were explored while looking at the labels, so the scores are somewhat optimistic.
- The 1% alert budget is a choice. The right budget depends on how much review time a team has.
- A real system needs people to review alerts and feed the answers back.
- Educational project only.

## 13. Future work
- Use several sensors together (multivariate anomaly detection).
- Compare One-Class SVM, Local Outlier Factor and autoencoders.
- Score alerts at the incident level (how early was the first alert) instead of per reading.
- Add alert grouping and a priority score for the review queue.
- Build a small Streamlit dashboard that shows live alerts.
