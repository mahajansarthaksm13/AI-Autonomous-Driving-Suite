<div align="center">

# 🚗 AI Autonomous Driving Suite

**Spot vehicles in road photos with AI, and explore real Tesla safety data, all in one friendly dashboard.**

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![YOLOv8](https://img.shields.io/badge/YOLOv8-Ultralytics-00FFFF)
![Streamlit](https://img.shields.io/badge/Streamlit-Dashboard-FF4B4B?logo=streamlit&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Analytics-150458?logo=pandas&logoColor=white)

</div>

---

## 📖 Table of Contents

1. [What is this project?](#-what-is-this-project)
2. [What can it do?](#-what-can-it-do)
3. [How it works (the big picture)](#-how-it-works-the-big-picture)
4. [Results at a glance](#-results-at-a-glance)
5. [Project structure](#%EF%B8%8F-project-structure)
6. [Getting started](#-getting-started)
7. [A tour of the dashboard](#-a-tour-of-the-dashboard)
8. [Want to train the model yourself?](#%EF%B8%8F-want-to-train-the-model-yourself)
9. [The datasets](#-the-datasets)
10. [Tech stack](#%EF%B8%8F-tech-stack)
11. [What's next](#-whats-next)
12. [FAQ](#-faq)

---

## 🤔 What is this project?

Self-driving cars need to do two big things well:

1. **See** what's on the road: cars, buses, bikes, people.
2. **Stay safe**, and to understand safety we need to learn from real accidents.

This project tackles both, in one place:

| Part | In plain words |
|------|----------------|
| 🔍 **Vehicle Detection** | You upload a traffic photo. A trained AI model (YOLOv8) draws boxes around every vehicle it finds and tells you what each one is. |
| 📊 **Tesla Safety Analytics** | We studied **294 Tesla-related fatal incidents from 23 countries** to find patterns: which years, which countries, which models, and whether Autopilot was involved. |
| 🖥️ **Dashboard** | Everything is wrapped in a clean, multi-page **Streamlit** web app so anyone can explore it. No coding needed. |

> 💡 **Think of it as:** a mini "eyes + safety report" toolkit for autonomous driving.

---

## ✨ What can it do?

- ✅ Detect **11 types of road users** in any image: cars, buses, trucks, bicycles, pedestrians and more
- ✅ Show **bounding boxes**, a **count per vehicle type**, and a **confidence score** for every detection
- ✅ Present **Tesla safety charts**: incidents by year, country, car model and Autopilot status
- ✅ Show **model performance**: Precision, Recall and mAP explained simply
- ✅ Run entirely in your browser through a **local Streamlit app**

<div align="center">
  <img src="Project_Artifacts/prediction_example.jpeg" alt="Example of the model detecting vehicles in a traffic image" width="700"/>
  <br/>
  <em>Example: the trained model detecting vehicles in a road image</em>
</div>

---

## 🧭 How it works (the big picture)

```
 📦 Dataset  ──▶  🧹 Clean & convert  ──▶  🏋️ Train YOLOv8  ──▶  🔍 Detect vehicles
                                                                      │
 📄 Tesla CSV ──▶  📊 Analyze & chart  ───────────────────────────────┤
                                                                      ▼
                                                            🖥️ Streamlit Dashboard
```

**Step by step:**

1. **Collect data:** a traffic image dataset (5,626 images, 351,549 labelled boxes) and a Tesla fatal-incident CSV.
2. **Clean & convert:** turn the raw labels into the format YOLO understands, then split images into train / validation / test sets (80% / 10% / 10%).
3. **Train:** teach a YOLOv8 model to recognise 11 vehicle classes (done on a free Google Colab Tesla T4 GPU).
4. **Analyze:** use Pandas + Matplotlib to turn the Tesla CSV into easy-to-read charts.
5. **Show it off:** bring everything together in a Streamlit dashboard.

---

## 📈 Results at a glance

### 🤖 Vehicle detection model (YOLOv8s, 50 epochs)

| Metric | Score | What it means (simply) |
|--------|:-----:|------------------------|
| **Precision** | **72.6%** | When the model says "that's a vehicle", it's right about 73% of the time. |
| **Recall** | **64.0%** | Out of all vehicles actually in the image, it finds about 64%. |
| **mAP50** | **69.2%** | Overall accuracy score when boxes only need to roughly overlap (50%). |
| **mAP50-95** | **51.4%** | A stricter accuracy score where boxes must line up more tightly. |

<div align="center">
  <img src="Project_Artifacts/results.png" alt="YOLOv8 training curves" width="750"/>
  <br/>
  <em>Training curves: loss going down and accuracy going up over the epochs</em>
</div>

### ⚠️ Tesla safety analysis

| | |
|---|---|
| Fatal cases analyzed | **294** |
| Recorded deaths | **353** |
| Countries covered | **23** |
| Country with most incidents | **USA** |

**Key findings:**

1. 📈 Incidents rose sharply **after 2018**, peaking around **2019–2022** as Tesla's fleet grew worldwide.
2. 🌎 The **USA** accounts for most incidents, which matches where most Teslas are sold.
3. 🚗 Among records with a known model, **Model S** shows up most often.
4. 🤖 **Autopilot data is incomplete** for many records, so we can't draw strong conclusions about it yet.

<table>
  <tr>
    <td align="center"><img src="reports/year_trend.png" width="400"/><br/><em>Incidents by year</em></td>
    <td align="center"><img src="reports/country_analysis.png" width="400"/><br/><em>Top 10 countries</em></td>
  </tr>
  <tr>
    <td align="center"><img src="reports/model_analysis.png" width="400"/><br/><em>Incidents by Tesla model</em></td>
    <td align="center"><img src="reports/autopilot_analysis.png" width="400"/><br/><em>Autopilot claimed?</em></td>
  </tr>
</table>

---

## 🗂️ Project structure

```
AI-Autonomous-Driving-Suite/
│
├── app/                          🖥️ The Streamlit dashboard
│   ├── dashboard.py              ← Home page (start here!)
│   ├── theme.py                  ← Shared styling: colours, cards, sidebar
│   └── pages/
│       ├── 1_Overview.py         ← Redirects back to the home page
│       ├── 2_Tesla_Analytics.py  ← Tesla safety charts + insights
│       ├── 3_Vehicle_Detection.py← Upload an image & detect vehicles
│       ├── 4_Model_Performance.py← Accuracy metrics & training setup
│       └── 5_About_Project.py    ← Problem, workflow, roadmap
│
├── notebooks/                    🧪 Helper scripts for data prep & analysis
│   ├── dataset_audit.py          ← Quick look at both datasets (shape, columns, missing values)
│   ├── analyze_vehicle_dataset.py← Counts annotations & vehicle classes
│   ├── class_mapping.py          ← Lists class names with their ID numbers
│   ├── convert_to_yolo.py        ← Converts CSV labels → YOLO .txt format
│   ├── split_dataset.py          ← Splits images into train / val / test
│   ├── tesla_eda.py              ← Builds the 4 Tesla charts in reports/
│   └── check_*.py, debug_*.py,   ← Small sanity-check scripts
│       image_audit.py
│
├── Project_Artifacts/            🎯 Trained model + result images
│   ├── best.pt                   ← The trained YOLOv8 model weights (~22 MB)
│   ├── results.png               ← Training curves
│   └── prediction_example.jpeg   ← Sample detection output
│
├── reports/                      📊 Tesla analysis charts (used by the dashboard)
├── .streamlit/config.toml        🎨 Dashboard theme (blue & white)
├── train_yolo.py                 🏋️ Quick local training script
└── requirements.txt              📦 Python packages needed
```

---

## 🚀 Getting started

You only need **Python 3.9+** and a few minutes. The trained model (`best.pt`) is already included, so you **don't** have to train anything to try the app.

### 1. Clone the project

```bash
git clone https://github.com/mahajansarthaksm13/AI-Autonomous-Driving-Suite.git
cd AI-Autonomous-Driving-Suite
```

### 2. Create a virtual environment (recommended)

```bash
# Windows
python -m venv venv
venv\Scripts\activate

# macOS / Linux
python3 -m venv venv
source venv/bin/activate
```

### 3. Install the requirements

```bash
pip install -r requirements.txt
```

This installs Streamlit, Pandas, NumPy, Matplotlib, Pillow, Ultralytics (YOLOv8) and OpenCV.

### 4. Launch the dashboard

> ⚠️ **Important:** run this from the **main project folder** (not from inside `app/`), because the app looks for `reports/` and `Project_Artifacts/` from there.

```bash
streamlit run app/dashboard.py
```

Your browser should open at **http://localhost:8501**. 🎉

---

## 🧭 A tour of the dashboard

| Page | What you'll find |
|------|------------------|
| 🏠 **Home** | Headline numbers, key insights, the system pipeline, tech stack and dataset summary. |
| 📊 **Tesla Analytics** | Four charts (year, country, model, Autopilot) each with short, plain-English takeaways. |
| 🔍 **Vehicle Detection** | Drag & drop a JPG/PNG → click **Detect Vehicles** → see boxes, total count, per-class counts and confidence bars. |
| 📈 **Model Performance** | Precision / Recall / mAP rings, training setup, all 11 classes and project milestones. |
| ℹ️ **About Project** | The problem we're solving, the 7-phase workflow, key results and future plans. |

**🚘 The 11 classes the model can detect:**

`Articulated Truck` · `Bicycle` · `Bus` · `Car` · `Motorcycle` · `Motorized Vehicle` · `Non-motorized Vehicle` · `Pedestrian` · `Pickup Truck` · `Single Unit Truck` · `Work Van`

---

## 🏋️ Want to train the model yourself?

Totally optional. Here's the path if you're curious.

**1. Get the data** and place it like this (these folders are git-ignored, so they're not in the repo):

```
datasets/
├── Images/              ← traffic images, e.g. 00000001.jpg
├── labels.csv           ← one row per box: image_id, class, xmin, ymin, xmax, ymax
└── Tesla - Deaths.csv   ← Tesla fatal-incident records
```

**2. Prepare the data** (run from the project root):

```bash
python notebooks/dataset_audit.py      # peek at the data
python notebooks/convert_to_yolo.py    # CSV boxes → YOLO label files
python notebooks/split_dataset.py      # make train / val / test folders (80 / 10 / 10)
```

**3. Add a `yolo_dataset/dataset.yaml`** that tells YOLO where the images are and lists the 11 class names in this order:

```yaml
path: yolo_dataset
train: images/train
val: images/val
test: images/test
names:
  0: articulated_truck
  1: bicycle
  2: bus
  3: car
  4: motorcycle
  5: motorized_vehicle
  6: non-motorized_vehicle
  7: pedestrian
  8: pickup_truck
  9: single_unit_truck
  10: work_van
```

**4. Train:**

```bash
python train_yolo.py
```

> 💡 `train_yolo.py` is a **quick CPU test run** (YOLOv8n, 5 epochs) to check everything works.
> The final model in `Project_Artifacts/best.pt` was trained with **YOLOv8s for 50 epochs on a Google Colab Tesla T4 GPU**. Use a GPU for the full run; on a CPU it would take a very long time.

**5. Regenerate the Tesla charts** (optional):

```bash
python notebooks/tesla_eda.py
```

---

## 📚 The datasets

| Dataset | Size | Used for |
|---------|------|----------|
| 🚘 **Vehicle detection images** | 5,626 images · 351,549 boxes · 11 classes | Training & testing the YOLOv8 model |
| ⚠️ **Tesla fatal incidents** (`Tesla - Deaths.csv`) | 294 cases · 353 deaths · 23 countries | Safety trend analysis & charts |

---

## 🛠️ Tech stack

| Area | Tools |
|------|-------|
| **AI / Computer Vision** | YOLOv8 (Ultralytics), OpenCV, Pillow |
| **Data analysis** | Pandas, NumPy, Matplotlib |
| **Web app** | Streamlit + custom HTML/CSS theme |
| **Training** | Google Colab (Tesla T4 GPU) |
| **Language** | Python 3 |

---

## 🔮 What's next

- 🎥 **Video & webcam detection**: not just single photos
- 📡 **Real-time API**: serve the model as a live service
- 📊 **Richer Tesla analysis**: maps, better Autopilot data
- 🎛️ **Interactive filters**: pick dates, countries or models on the fly
- ☁️ **Cloud deployment**: host it online with user logins
- 🚗 **Simulator integration**: test detection inside CARLA or SUMO

---

## ❓ FAQ

<details>
<summary><b>Do I need a GPU to run the dashboard?</b></summary>
<br/>
No. Detecting vehicles in a single image works fine on a normal laptop CPU. You only need a GPU if you want to <b>train</b> the model from scratch.
</details>

<details>
<summary><b>The app says it can't find <code>best.pt</code> or the chart images.</b></summary>
<br/>
Make sure you run <code>streamlit run app/dashboard.py</code> from the <b>main project folder</b>, not from inside <code>app/</code>.
</details>

<details>
<summary><b>What do "Precision", "Recall" and "mAP" mean?</b></summary>
<br/>
<b>Precision</b>: of the things the model flagged, how many were right.<br/>
<b>Recall</b>: of the things that were really there, how many it found.<br/>
<b>mAP</b>: one overall score combining both, across all 11 classes. Higher is better.
</details>

<details>
<summary><b>Why is the Autopilot analysis "inconclusive"?</b></summary>
<br/>
Many records in the Tesla dataset don't say whether Autopilot was on. With that much missing data, any strong claim would be guesswork, so we say so honestly.
</details>

---

<div align="center">

**Built as a portfolio project · IIT Guwahati**

If you found this useful, consider giving it a ⭐ on GitHub!

</div>
