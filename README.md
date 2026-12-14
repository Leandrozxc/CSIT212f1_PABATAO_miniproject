# CSIT212 Regression Analysis Mini-Project

**Generative AI Use, Learning Confidence, & Academic Performance**

- **Author:** Leandro Miguel Pabatao (`18-1706-458`)
- **Course & Section:** CSIT212 — Quantitative Methods / Data Analytics (`BSCS-3 F1`)
- **Sampling Seed:** `458` (`n = 30` students sampled without replacement from `305` respondents)

---

## Research Question

> *Are students' generative-AI study habits and confidence levels linearly associated with their midterm exam performance?*

- **Response Variable (`Y`):** `midterm` (Midterm exam score, 0–100)
- **Candidate Predictors (`X`):** Generative AI use frequency (`ai_freq_n`), asking AI for explanations (`ai_explain_n`), verifying AI outputs (`ai_verify_n`), attempting problems first (`try_first_n`), primary AI purpose (`ai_purpose` dummy indicators), composite learning confidence (`confidence`, mean of `conf_concepts`, `conf_solve`, and `conf_assess`), and prior exam score (`prelim`)

---

## Repository Contents

| File | Description |
|---|---|
| `Pabatao_LinearRegression.ipynb` | Completed and executed Jupyter Notebook covering Parts A–H |
| `Pabatao_Dataset.csv` | Cleaned and encoded personal dataset (`30` rows × `24` columns) |
| `my_sample.csv` | Personal 30-student sample generated in Part A (`random_state=458`) |
| `record_data.xlsx` | Original 305-student course dataset (unmodified) |
| `README.txt` | Original data dictionary for `record_data.xlsx` |

---

## Analysis Overview (Parts A–H)

| Part | Section | Key Summary |
|---|---|---|
| **A** | Setup & Sampling | Drew reproducible 30-student sample using seed `458` and imported scientific Python stack |
| **B** | Encoding & Cleaning | Verified 1–5 Likert encodings (0 mismatches), dummy-coded `ai_purpose` (`understand` reference), built `confidence` ($\alpha = 0.9163$), confirmed 0 missing/duplicate/invalid rows |
| **C** | Exploratory Data Analysis | `midterm` mean $64.76$ ($SD = 22.54$); strongest linear correlates were `prelim` ($r = 0.7308$) and `ai_verify_n` ($r = 0.7142$); `attendance` & `class_standing` correlated at $r = 0.8649$ |
| **D** | Simple Linear Regression | `ai_freq_n` alone was non-significant ($R^2 = 0.0083$, $p = 0.6318$); `prelim` was significant ($R^2 = 0.5340$, $p < 0.001$) |
| **E** | Multiple Linear Regression | Compared Models 1–5; selected **Model 4** (`ai_freq_n + ai_verify_n + try_first_n + confidence + prelim`) with all VIFs $\le 2.89$ |
| **F** | Regression Diagnostics | Shapiro–Wilk ($p = 0.3183$), Breusch–Pagan ($p = 0.2761$), Durbin–Watson ($2.8211$); 3 valid influential points (`id` 146, 177, 245) retained |
| **G** | Validation & Prediction | 5-fold CV (`random_state=458`) showed overfitting risk at $n = 30$; predicted hypothetical student midterm $= 64.14$ (95% PI $[35.34, 92.94]$) |
| **H** | Conclusion & Export | Summarized findings, limitations, and exported `Pabatao_Dataset.csv` |

---

## Model Comparison (`n = 30`)

| Model | Predictors ($k$) | $R^2$ | Adjusted $R^2$ | RMSE | AIC |
|---|---:|---:|---:|---:|---:|
| **Model 4 (Preferred)** | 5 | **0.7015** | **0.6394** | **12.1078** | **246.7673** |
| Model 5 (Model 4 + `ai_purpose` dummies) | 9 | 0.7502 | 0.6378 | 11.0769 | 249.4278 |
| Model 2 (`prelim`) | 1 | 0.5340 | 0.5174 | 15.1289 | 252.1325 |
| Model 3 (AI behaviors) | 4 | 0.5430 | 0.4699 | 14.9818 | 257.5466 |
| Model 1 (`ai_freq_n`) | 1 | 0.0083 | -0.0271 | 22.0705 | 274.7908 |

### Key Takeaways
- **Preferred Model (Model 4):** Achieved the highest Adjusted $R^2$ ($0.6394$) and lowest AIC ($246.7673$) while keeping $k \le 5$ predictors for $n = 30$, with no multicollinearity issues ($\text{VIF} \in [1.2201, 2.8861]$).
- **Predictors:** Controlling for all five predictors in Model 4, `prelim` ($\beta = 0.4435$, $p = 0.0051$) was statistically significant, while `ai_verify_n` ($\beta = 0.3007$, $p = 0.1256$) and `confidence` ($\beta = 0.2518$, $p = 0.0764$) showed positive associations (`ai_verify_n` was significant in Model 3 at $p = 0.0012$ before controlling for `prelim`).
- **Generalization & Non-Causality:** 5-fold cross-validation reduced Model 4's mean $R^2$ from $0.7015$ (in-sample) to $0.2103$ ($\text{CV RMSE} = 15.79$), highlighting overfitting at $n = 30$. Because this is an observational survey sample, results reflect linear associations only and **do not** establish causation.

---

## How to Reproduce

1. Install dependencies:
   ```bash
   pip install pandas openpyxl matplotlib seaborn scipy statsmodels scikit-learn jupyter nbconvert
   ```
2. Run the notebook cleanly from top to bottom (**Kernel → Restart & Run All** or via CLI):
   ```bash
   jupyter nbconvert --to notebook --execute --inplace Pabatao_LinearRegression.ipynb
   ```
