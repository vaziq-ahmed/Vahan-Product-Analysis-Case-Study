# Vahan.ai — Product Analytics Case Study

## Lead-to-First-Trip (FT) Conversion Analysis

A product analytics case study focused on understanding **lead-to-First-Trip conversion**, identifying high-performing lead cohorts, performing SQL-based aggregation, and building a machine learning model to identify factors associated with successful First Trip conversion.

> **Context:** Product Analytics Internship Case Study — Vahan.ai
> **Domain:** Mobility / Driver Acquisition / Product Analytics
> **Primary Skills:** Python, SQL, Pandas, Data Analysis, Cohort Analysis, Machine Learning, Data Visualization, Business Analytics

---

## 📌 Project Overview

The objective of this case study is to analyze a lead funnel and answer three core business questions:

1. **Which lead cohorts perform best in terms of First Trip conversion?**
2. **How can the funnel performance be aggregated using SQL?**
3. **Which observed factors are associated with a lead's probability of completing a First Trip?**

The analysis follows a product-analytics workflow:

```text
Raw Lead Data
      ↓
Data Understanding & Quality Checks
      ↓
Funnel Analysis
      ↓
Cohort Performance Analysis
      ↓
SQL Aggregation
      ↓
Feature Engineering / Selection
      ↓
Machine Learning Model
      ↓
Model Evaluation
      ↓
Feature Importance
      ↓
Business Recommendations
```

The analysis intentionally combines **descriptive analytics, SQL thinking, and predictive modeling** rather than treating the problem as a purely machine-learning exercise.

---

# 🎯 Business Problem

Vahan's lead funnel can be represented conceptually as:

```text
Lead Uploaded
      ↓
Attempted
      ↓
Connected
      ↓
Interested
      ↓
Onboarding (OB)
      ↓
First Trip (FT)
```

The ultimate business outcome is whether a lead successfully completes a **First Trip (FT)**.

The key business questions are:

* Which lead sources/cohorts generate the highest FT conversion?
* Where are the largest funnel drop-offs?
* Which operational or engagement signals are associated with FT?
* Can leads be prioritized based on their likelihood of conversion?
* What data-quality improvements would make the analysis more reliable?
* Which insights should be validated through experimentation before making business decisions?

---

# 📂 Repository Structure

```text
Vahan-Product-Analytics-Case-Study/
│
├── Vahan_Case_Study.xlsx
│
├── Vahan_Product_Analytics_Case_Study_Submission.ipynb
│
├── Vahan_Product_Analytics_Case_Study_Submission.pdf
│
└── README.md
```

### Files

| File                                                  | Description                                                                            |
| ----------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `Vahan_Case_Study.xlsx`                               | Original case-study dataset containing the raw data                                    |
| `Vahan_Product_Analytics_Case_Study_Submission.ipynb` | Complete Python/Jupyter Notebook containing analysis, SQL, modeling and visualizations |
| `Vahan_Product_Analytics_Case_Study_Submission.pdf`   | Presentation-ready PDF version of the analysis                                         |
| `README.md`                                           | Project documentation                                                                  |

---

# 📊 Dataset Overview

The analysis uses the **Raw Data** sheet from the provided Excel workbook.

### Dataset dimensions

* **Rows:** 18,198
* **Columns:** 19
* **Lead-source cohorts:** 16
* **Primary target:** `FT_after_upload`

Each row is treated as a supplied **lead-level observation**.

---

# 🧩 Important Dataset Columns

## Identity

### `candidate_phone`

An anonymized candidate identifier.

This field is useful for checking repeated candidate records and understanding whether multiple rows may belong to the same candidate.

---

## Source and Time

### `upload_date`

Date associated with the lead upload.

### `lead_source`

The cohort/source from which the lead originated.

This is the primary dimension used for cohort-level analysis.

---

## Lead Volume

### `Uploaded Leads`

Represents the lead-count measure used as the denominator for cohort conversion calculations.

---

## Outreach

### `Attempted`

Indicates whether an outreach attempt was made.

### `Attempt per Lead`

Represents the number of attempts associated with a lead.

---

## Engagement

### `Connected`

Indicates successful connection with the lead.

### `tag_filled`

Indicates whether the relevant tagging action was completed.

### `Interested`

Represents the lead's expressed interest.

---

## Onboarding

### `OB_after_upload`

Indicates onboarding completion under the upload-based definition.

### `OB_after_first_attempt`

Indicates onboarding completion under the first-attempt definition.

These are treated as separate outcome definitions rather than additive funnel stages.

---

## First Trip

### `FT_after_upload`

First Trip outcome measured relative to the upload definition.

This is the **primary target variable** used in the machine learning analysis.

### `FT_after_first_attempt`

First Trip outcome measured relative to the first-attempt definition.

This variable contains fewer positive observations and therefore was not selected as the primary ML target.

---

## Timing

### `upload_to_first_attempt_P50 (hrs)`

Represents the timing between lead upload and first attempt.

During data-quality analysis, negative values were observed. Since elapsed time cannot logically be negative, this variable was excluded from the primary ML model.

---

# 🔎 Data Quality Analysis

Before performing cohort analysis or modeling, several data-quality considerations were investigated.

## 1. Duplicate Candidate IDs

Some `candidate_phone` values appear multiple times.

Rather than automatically removing these records, the analysis retains them because the dataset does not provide enough context to determine whether:

* they are duplicate records,
* the same candidate generated multiple leads,
* or multiple legitimate lead events exist for the same candidate.

An unsupported deduplication rule could introduce bias.

---

## 2. Missing Values

Several fields contain missing values, particularly around outreach and attempt-related information.

Missingness is treated according to the business meaning of the variable rather than automatically replacing every missing value with zero.

For the ML model, numeric missing values are handled using **median imputation**.

---

## 3. Negative Timing Values

The field:

```text
upload_to_first_attempt_P50 (hrs)
```

contains negative values.

Since elapsed time cannot logically be negative, these values are considered a data-quality issue.

The field is therefore excluded from the primary predictive model.

---

## 4. Highly Imbalanced Target

The primary target is:

```text
FT_after_upload
```

Only **54 observations** have a positive FT outcome out of 18,198 records.

This creates a severe class imbalance:

```text
No FT  → overwhelming majority
FT     → rare minority
```

Therefore, accuracy alone would be misleading.

The model evaluation includes:

* ROC-AUC
* Average Precision
* Precision
* Recall
* F1 Score
* Confusion Matrix

---

# 📈 Funnel Analysis

The analysis examines the progression through the lead funnel:

```text
Uploaded Leads
      ↓
Attempted
      ↓
Connected
      ↓
Interested
      ↓
Onboarding
      ↓
First Trip
```

The analysis does not assume that every variable is a mutually exclusive funnel stage.

In particular:

```text
OB_after_upload
OB_after_first_attempt
FT_after_upload
FT_after_first_attempt
```

represent different event definitions and are therefore analyzed separately.

---

# 🏆 Cohort Analysis

## Metric Selection

The primary cohort-performance metric is:

```text
FT Conversion Rate
=
FT_after_upload / Uploaded Leads
× 100
```

### Why this metric?

Raw FT counts can favor large cohorts.

For example:

```text
Cohort A
10 FT / 10,000 leads
= 0.10%

Cohort B
5 FT / 500 leads
= 1.00%
```

Although Cohort A generates more absolute FT conversions, Cohort B has a much stronger conversion rate.

Therefore, conversion rate provides a normalized comparison.

---

## Important Caveat

Because First Trip conversion is rare, a small cohort can produce an apparently high conversion rate from only one or two positive observations.

Therefore, the analysis reports:

* Lead volume
* FT count
* FT conversion rate

together.

The cohort ranking should be considered **descriptive rather than causal**.

---

# 🥇 Top Performing Cohorts

The analysis identifies the following cohorts as the top performers by FT-after-upload conversion rate:

| Rank | Cohort                              |
| ---: | ----------------------------------- |
|    1 | Single Referral > 7 days – 24th Jul |
|    2 | Khanna – 2W 26th Jul                |
|    3 | PreOb-Ob Fees Paid 29th Jul – Set 1 |

These cohorts should be investigated further to understand what differentiates them from lower-performing cohorts.

Potential areas of investigation include:

* Lead quality
* Acquisition source
* Geography
* Campaign mechanics
* Candidate profile
* Vehicle category
* Operational treatment
* Follow-up strategy
* Time-to-contact

---

# 🧮 SQL Analysis

The case study also requires an aggregation query.

The query groups the data by `lead_source` and calculates:

* Total leads
* Attempts
* Connections
* Interested leads
* Onboarding outcomes
* First Trip outcomes
* Attempt rate
* Connection rate
* Interest rate
* FT conversion rate

## SQL Query

```sql
SELECT
    lead_source,
    COUNT(*) AS leads,
    SUM(Attempted) AS attempted,
    SUM(Connected) AS connected,
    SUM(Interested) AS interested,
    SUM(OB_after_upload) AS ob_after_upload,
    SUM(OB_after_first_attempt) AS ob_after_first_attempt,
    SUM(FT_after_upload) AS ft_after_upload,
    SUM(FT_after_first_attempt) AS ft_after_first_attempt,

    ROUND(
        100.0 * SUM(Attempted) / NULLIF(COUNT(*), 0),
        2
    ) AS attempt_rate_pct,

    ROUND(
        100.0 * SUM(Connected) / NULLIF(SUM(Attempted), 0),
        2
    ) AS connect_rate_pct,

    ROUND(
        100.0 * SUM(Interested) / NULLIF(SUM(Connected), 0),
        2
    ) AS interest_rate_pct,

    ROUND(
        100.0 * SUM(FT_after_upload) / NULLIF(COUNT(*), 0),
        2
    ) AS ft_conversion_rate_pct

FROM raw_data

GROUP BY lead_source

ORDER BY
    ft_conversion_rate_pct DESC,
    leads DESC;
```

---

# 🤖 Machine Learning Analysis

## Objective

The ML component aims to identify variables that are predictive of:

```text
FT_after_upload
```

The objective is **not** to claim causal relationships.

Instead, the model answers:

> "Which observed variables contain useful predictive information about whether a lead eventually completes an FT?"

---

# 🎯 Target Variable

The target is:

```python
FT_after_upload
```

It is a binary classification problem:

```text
0 → No First Trip
1 → First Trip
```

`FT_after_upload` was selected because it contains more positive observations than `FT_after_first_attempt`.

---

# 🧪 Model Features

The model uses the following features:

```python
[
    "lead_source",
    "Attempted",
    "Connected",
    "tag_filled",
    "Interested",
    "OB_after_upload",
    "OB_after_first_attempt",
    "Attempt per Lead"
]
```

---

# 🚨 Target Leakage Prevention

Target leakage is a major concern in this problem.

Variables that are directly derived from the target should not be used as predictors.

For example:

```text
Attempted → FT_after_upload %
```

already contains information about:

```text
FT_after_upload
```

Using such a feature would allow the model to indirectly see the answer.

Therefore, FT-derived percentage metrics and FT outcomes themselves are excluded from the feature set.

---

# 🌲 Random Forest Model

The primary model is:

```text
RandomForestClassifier
```

with:

```python
n_estimators = 500
max_depth = 5
min_samples_leaf = 10
class_weight = "balanced"
random_state = 42
```

### Why Random Forest?

Random Forest was selected because it:

* Handles nonlinear relationships
* Captures feature interactions
* Works well with mixed feature types after preprocessing
* Provides feature importance
* Does not require strong linearity assumptions
* Can be adjusted for class imbalance

---

# ⚖️ Handling Class Imbalance

The target contains very few positive FT outcomes.

To address this:

```python
class_weight="balanced"
```

is used.

This increases the importance of the minority class during model training.

A stratified train-test split is also used:

```text
80% → Training
20% → Testing
```

with the FT class distribution preserved between the sets.

---

# 📊 Model Evaluation

Because FT is rare, the following metrics are considered:

### ROC-AUC

Measures how well the model ranks positive examples above negative examples across thresholds.

### Average Precision

Particularly useful for evaluating rare positive classes.

### Precision

Among leads predicted as FT:

```text
How many actually converted?
```

### Recall

Among actual FT leads:

```text
How many did the model identify?
```

### F1 Score

Balances:

```text
Precision + Recall
```

### Confusion Matrix

Shows:

```text
True Negatives
False Positives
False Negatives
True Positives
```

---

# 🔍 Feature Importance

Random Forest feature importance is used to understand which variables contribute most to prediction.

The strongest observed signal is:

```text
OB_after_upload
```

This indicates a strong predictive association between onboarding progression and eventual FT.

However:

> **Predictive importance does not imply causality.**

For example, leads who reach onboarding may already be higher-quality or more engaged.

Therefore, it would be incorrect to conclude:

```text
"Onboarding causes FT."
```

The correct interpretation is:

```text
"Onboarding progression is strongly associated with FT in this dataset."
```

---

# 💡 Business Insights

## 1. High-performing cohorts deserve deeper investigation

The highest-converting cohorts can provide useful clues about:

* Acquisition quality
* Candidate intent
* Campaign design
* Operational workflows

Rather than simply increasing lead volume, Vahan can investigate whether the characteristics of these cohorts can be replicated.

---

## 2. Funnel optimization may be more valuable than raw acquisition

Increasing the number of leads does not automatically increase FT.

Improving:

```text
Attempt → Connection → Interest → OB → FT
```

can potentially produce more successful First Trips from the same acquisition volume.

---

## 3. Lead prioritization is a potential application

The predictive model could eventually be converted into a lead-prioritization system.

For example:

```text
High probability
       ↓
Priority calling

Medium probability
       ↓
Normal follow-up

Low probability
       ↓
Lower-cost / automated follow-up
```

However, this should only be deployed after model validation and operational testing.

---

## 4. Data quality is strategically important

Reliable product analytics depends on reliable event tracking.

Repeated candidate records and invalid timing values should be investigated at the source.

A cleaner event-level data model would allow analysis of:

```text
Lead Created
      ↓
First Attempt
      ↓
Connection
      ↓
Interest
      ↓
Onboarding
      ↓
First Trip
```

with accurate timestamps.

---

# 🧪 Recommended Next Experiments

The analysis suggests several experiments that could be valuable.

### Experiment 1 — Faster First Contact

Test whether reducing the time between:

```text
Lead Upload → First Attempt
```

improves:

```text
Connection → Interest → OB → FT
```

---

### Experiment 2 — High-performing Source Replication

Investigate the top-performing cohorts and identify their common characteristics.

Then test whether similar acquisition strategies can reproduce their conversion rate.

---

### Experiment 3 — Lead Prioritization

Compare:

```text
Current calling strategy
```

against:

```text
ML-based prioritized calling
```

and measure:

* FT per agent hour
* FT conversion rate
* Calls per FT
* Cost per FT

---

# ⚠️ Assumptions & Limitations

### 1. Row-level analysis

Each supplied row is treated as one lead-level observation.

### 2. Candidate duplicates

Repeated candidate IDs are retained because the dataset does not specify the correct deduplication rule.

### 3. Rare target

FT conversion is extremely rare, making model performance sensitive to the train/test split.

### 4. Predictive ≠ causal

Machine-learning feature importance cannot establish that changing a variable will cause FT conversion to change.

### 5. Cohort size

Small cohorts can have unstable conversion rates.

### 6. Data quality

Negative timing values and repeated candidate identifiers should be investigated before productionizing the analysis.

### 7. Limited feature set

The model only uses variables available in the supplied dataset. Additional features such as geography, candidate attributes, vehicle type, campaign details, agent information, and historical behavior could potentially improve predictive performance.

---

# 🛠️ Technologies Used

### Programming

* Python

### Data Analysis

* Pandas
* NumPy

### Machine Learning

* Scikit-learn
* Random Forest
* One-Hot Encoding
* Median Imputation
* Stratified Train/Test Split

### Visualization

* Matplotlib

### Database / Analytics

* SQL

### Documentation

* Jupyter Notebook
* Markdown
* PDF

---

# ▶️ How to Run the Project

## 1. Clone the repository

```bash
git clone <your-github-repository-url>
```

```bash
cd Vahan-Product-Analytics-Case-Study
```

---

## 2. Install dependencies

```bash
pip install pandas numpy matplotlib scikit-learn openpyxl jupyter
```

---

## 3. Start Jupyter Notebook

```bash
jupyter notebook
```

or:

```bash
jupyter lab
```

---

## 4. Open the notebook

Open:

```text
Vahan_Product_Analytics_Case_Study_Submission.ipynb
```

Make sure:

```text
Vahan_Case_Study.xlsx
```

is in the same directory.

---

## 5. Run all cells

In Jupyter:

```text
Kernel → Restart & Run All
```

This will reproduce the analysis.

---

# 📋 Reproducibility

The analysis uses:

```python
random_state = 42
```

for reproducible train/test splitting and Random Forest results.

The notebook also documents:

* Feature selection
* Data preprocessing
* Leakage prevention
* Model configuration
* Evaluation metrics
* Business interpretation

This allows another analyst to reproduce the workflow from the supplied dataset.

---

# 📁 Recommended GitHub Repository Structure

```text
Vahan-Product-Analytics-Case-Study/
│
├── data/
│   └── Vahan_Case_Study.xlsx
│
├── notebooks/
│   └── Vahan_Product_Analytics_Case_Study_Submission.ipynb
│
├── reports/
│   └── Vahan_Product_Analytics_Case_Study_Submission.pdf
│
├── README.md
│
└── requirements.txt
```

---

# 📦 Suggested `requirements.txt`

```text
pandas
numpy
matplotlib
scikit-learn
openpyxl
jupyter
```

---

# 📌 Key Takeaway

The core insight from this case study is that **successful First Trip conversion should be analyzed as a funnel rather than as a single metric**.

A strong product-analytics approach combines:

```text
Cohort Performance
       +
Funnel Analysis
       +
SQL Aggregation
       +
Predictive Modeling
       +
Data Quality
       +
Business Experimentation
```

The analysis identifies high-performing cohorts, quantifies funnel performance, builds a predictive model for FT conversion, and translates the results into actionable business recommendations.

The most important analytical caution is that **correlation and predictive importance should not be mistaken for causation**. The strongest model signals should therefore become hypotheses for experimentation rather than immediate business rules.

---

# 👤 Author

**Vaziq Ahmed**

Product Analytics / Data Analytics Enthusiast

Skills demonstrated in this project:

```text
Python
SQL
Pandas
NumPy
Data Analysis
Cohort Analysis
Funnel Analysis
Machine Learning
Random Forest
Feature Importance
Data Visualization
Business Analytics
Product Analytics
```

---

## ⭐ Project Highlights

* Analyzed **18K+ lead records**
* Compared **16 lead-source cohorts**
* Built cohort-level conversion metrics
* Developed a reusable SQL aggregation query
* Addressed severe class imbalance
* Built a Random Forest classification model
* Evaluated the model using multiple classification metrics
* Investigated predictive feature importance
* Identified data-quality and leakage risks
* Converted analytical findings into business recommendations
* Documented assumptions and limitations
