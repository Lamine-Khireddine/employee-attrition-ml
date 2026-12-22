# Who will leave, and why? Employee attrition with machine learning

> AI / Machine Learning school project · CESI Toulouse · December 2026 · team of four students
> Python · pandas · scikit-learn · grouped cross-validation · logistic regression · AI ethics (EU ALTAI)

**HumanForYou**, a fictional pharmaceutical company in India with about 4,000 employees, loses around **15% of its staff every year**. Management asked us two questions: **who** is likely to leave, and **why**, so that HR can act on the causes.

The project covers the full pipeline:
- turning five raw HR files into one clean dataset;
- training, tuning and comparing four models;
- choosing a model HR can read and explain;
- checking the model for fairness;
- writing an ethics assessment based on the EU's seven requirements for trustworthy AI.

| | |
|---|---|
| 📓 **Notebook** (full analysis, with outputs) | [`HumanForYou_Attrition.ipynb`](HumanForYou_Attrition.ipynb) |
| 🎤 **Presentation** (20-minute defence, animated slides) | [`presentation/HumanForYou_presentation.html`](presentation/) |
| ⚖️ **Ethics report** | [`docs/Ethics_Report.pdf`](docs/Ethics_Report.pdf) |
| 📚 **Annotated bibliography** (20 sources) | [`docs/Bibliography.pdf`](docs/Bibliography.pdf) |

---

## 🎯 Result in one picture

The final model is a **logistic regression**. On 882 employees it had never seen, it found **96 of the 144 people who left** (2 out of 3), with an **AUC of 0.78**.

![Test results: confusion matrix, ROC and precision-recall curves](docs/figures/test_results.png)

| Test set | Our model | Random guess |
|---|---|---|
| Recall (leavers found) | **0.67** | depends on how many are flagged |
| Precision (alerts that are right) | **0.34** | 0.16 |
| F1 | **0.45** | at most 0.28 |
| AUC | **0.78** | 0.50 |
| Average precision | **0.46** | 0.16 |

About 1 alert in 3 is a real departure. That is acceptable only because an alert opens a **voluntary conversation**, never a sanction (see [Ethics](#️-ethics)).

---

## 🧭 How we got there

### 1. Building the dataset
- **5 source files** (HR data, manager assessment, satisfaction survey, and two time-clock files with one column per day) merged on `EmployeeID`: **4,410 rows**.
- The **time-clock data** (249 working days) is reduced to **two yearly averages**: average time between arrival and departure, and days without a clock-in. The daily records are never used (data minimisation).
- 3 constant columns removed. **4 warning flags** added: first year at the company, and a score of 1 in each survey question.

### 2. Exploration
Before any model, the data shows clear patterns. 35% of first-year employees left, against 8% after 10 years. Frequent travellers left three times more often than people who never travel. **Salary barely matters**: attrition stays between 13% and 18% in every pay band.

![Share of leavers by range of each variable](docs/figures/eda_attrition_by_range.png)

### 3. The trap: every employee appears three times 🪤
The 4,410 rows are really **1,470 distinct people, each copied 3 times**. That is exactly the size of the public IBM dataset this case study comes from. With a random train/test split, copies of the same person land on both sides, and the model *recognises* people instead of predicting. That gives an **AUC of 0.997**, which looks perfect and is false.

We gave each person a `ProfileID` and used a **grouped split** (`StratifiedGroupKFold`): all copies of a person stay on the same side. The AUC drops to **0.78**, a score we can defend. This is a classic case of **data leakage**.

### 4. Preparation without leakage
80% of the data is used for training and 20% is locked away for the final test. Filling missing values (median), scaling and one-hot encoding are wrapped in a **scikit-learn `Pipeline`**. Every value is therefore learned on the training data only, and again in each cross-validation fold. The 111 missing values are filled, and outliers are **kept** because they are real people.

### 5. Modelling and tuning
- **Metric:** F1 on the "left" class, because always answering "stays" already gives **84% accuracy** while finding nobody.
- **Class imbalance:** `class_weight="balanced"`, so a leaver counts more than a stayer.
- **Tuning:** `GridSearchCV` with **5 grouped folds**. We compare training and validation F1 to detect overfitting.

| Model (validation) | F1 | AUC | AP | Readable by HR? |
|---|---|---|---|---|
| Ensemble (soft voting) | 0.420 | 0.737 | 0.399 | three models to explain |
| **Logistic regression** ✅ | **0.419** | **0.756** | **0.429** | one weight per factor |
| Random forest | 0.399 | 0.728 | 0.375 | 200 trees |
| Decision tree | 0.354 | 0.655 | 0.310 | readable rules |
| k-NN | 0.265 | 0.582 | 0.220 | hard to explain |

![Validation scores of the four tuned models](docs/figures/model_comparison.png)

**Choice rule:** among models within 0.01 F1 of the best, take the simplest. The ensemble wins by only 0.001, so **logistic regression** is chosen. It also ranks people best (highest AUC and AP) and overfits the least.

### 6. What drives attrition
Because the model is a logistic regression, HR can read it directly. Positive weights push people out, negative weights keep them.

![15 most influential variables](docs/figures/top_factors.png)

Main risk factors: **long days at work**, the **first year** at the company, **frequent travel**, **time without promotion**, and the **lowest satisfaction scores**. Protective factors: **total experience**, **job satisfaction** and **time with the same manager**. These are associations, not proven causes.

### 7. Recommendations to HR

| Finding | Action | Safeguard |
|---|---|---|
| Long days at work | Rebalance workload by team | Team figures only, never an individual measure |
| First year | Mentoring and check-ins | Offered to every newcomer |
| Frequent travel | Rotate trips, remote alternatives | Voluntary; colleagues don't absorb the burden |
| No recent promotion | Regular career reviews | Open to everyone, whatever the risk score |
| Lowest survey scores | Follow-up with the manager | Individual answers only with consent |

---

## ⚖️ Ethics

The ethics work was part of the design from the start:
- **Gender, marital status and age are excluded** from the model, even though marital status would raise the score (single employees leave twice as often). They are kept aside **only to audit the errors**.
- **Fairness check (equal opportunity):** the model finds **58% of the women** who left against **72% of the men**, even without seeing gender. The groups are small, so the gap is uncertain, but it shows that removing a column does not guarantee fairness, and it must be monitored.
- **Human in the loop:** an alert can only lead to voluntary support. It is never used to sanction, refuse a promotion, or rank employees.
- **Critique of current rules:** we assessed ALTAI (a self-assessment with no independent check), the EU AI Act (HR systems are high-risk, but the obligations were postponed to December 2027), India's DPDP Act 2023 (employers may process some data without consent), and the habit of reporting accuracy but not energy use.

Full assessment against the seven EU requirements: [`docs/Ethics_Report.pdf`](docs/Ethics_Report.pdf).

---

## 🚀 Run it yourself

The dataset is **not included** in this repository. It comes from a public Kaggle case study that has no stated licence, so we don't redistribute it. See [`data/README.md`](data/README.md) to download it.

```bash
git clone https://github.com/<your-username>/employee-attrition-ml.git
cd employee-attrition-ml
pip install -r requirements.txt
# put the 5 CSV files in data/ (see data/README.md)
jupyter notebook HumanForYou_Attrition.ipynb
```

The whole notebook runs in about 2 minutes on a laptop. `RANDOM_STATE = 42` makes the results reproducible.

**The presentation** is a single HTML file. GitHub only shows its code, so download it and open it in a browser. Keys: arrows to navigate, `N` speaker notes, `Q` jury questions, `F` full screen.

---

## 📁 Repository structure

```
employee-attrition-ml/
├── HumanForYou_Attrition.ipynb   # full analysis, with outputs
├── requirements.txt
├── data/
│   └── README.md                 # where to get the dataset
├── presentation/
│   └── HumanForYou_presentation.html
└── docs/
    ├── Ethics_Report.pdf
    ├── Bibliography.pdf
    └── figures/                  # charts used in this README
```

## 🧠 What I learned

- **Data leakage is easy to miss.** A near-perfect score is a warning sign, not a success. Grouped splits and pipelines prevent it.
- **Accuracy can lie** on imbalanced data. F1, recall, precision, AUC and average precision tell the real story.
- How to **tune and compare models** fairly with cross-validation, and how to read overfitting from the train/validation gap.
- **Simple, readable models** are often the right choice when decisions affect people.
- **Fairness doesn't come from deleting a column.** You have to measure errors by group.
- How to turn model results into **concrete, ethical recommendations** for a real stakeholder.

---

*School project: AI / Machine Learning block, CESI Toulouse, 2026. The data is generated (Kaggle case study "HR analytics" by vjchoudhary7) and HumanForYou is a fictional company.*
