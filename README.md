# Multicenter Hospital Morbidity and Mortality Analysis (Part 2)

A reproducible Python epidemiological pipeline analyzing **in-hospital mortality, WHO ICD-10 (2019) morbidity burden, case-fatality rates (CFR), clinical severity strata, length of stay (LOS), 30-day readmissions, healthcare expenditure, and multivariable mortality predictors** across **six tertiary hospitals** ($N = 41,000$ inpatient admissions, 2026).

---

## Study Highlights

- **Cohort:** 41,000 inpatient admissions across 6 tertiary hospitals (100% mapped to WHO ICD-10 Version 2019; 0 missing values)
- **Overall In-Hospital Mortality:** 2,260 deaths (**5.51%**)
- **ICU Utilization:** 8,615 admissions (**21.0%**) — mortality triples in ICU admissions (**12.03%** vs. **3.78%**; adjusted OR **2.63**, 95% CI: 2.33–2.96, *p* < 0.001)
- **Leading Morbidity Chapter:** Chapter IX — Diseases of the circulatory system (**21.9%**, *n* = 8,981)
- **Highest Case-Fatality Rate (CFR):** `I61.9` Intracerebral haemorrhage (**13.45%**), `C34.9` Bronchus/lung neoplasm (**11.93%**), and `A41.9` Sepsis (**11.58%**)
- **Economic Burden:** Median cost **$11,766** (IQR: $6,634–$20,590); total expenditure **$678.3M** across all six hospitals, with deceased cases costing 45% more at the median (**$16,827** vs. **$11,565**, *p* < 0.001)

---

## Table 1. Hospital-Level Mortality Outcomes, ICU Utilization, Readmission, LOS & Cost

| Hospital | Tier | Admissions | Deaths, n (%) | Mortality % (95% CI) | ICU Rate (%) | 30d Readmission (%) | Median LOS (days) | Median Cost (USD) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Apex Tertiary Medical Center** | Tertiary-1000 | 10,000 | 555 (5.5%) | 5.55 (5.11–6.02) | 20.8% | 11.1% | 22.0 | $11,377 |
| **National Specialist & Trauma Hospital** | Tertiary-1000 | 10,000 | 517 (5.2%) | 5.17 (4.74–5.62) | 21.0% | 10.9% | 22.0 | $11,290 |
| **Beacon Regional Referral Hospital** | Tertiary-700 | 6,500 | 357 (5.5%) | 5.49 (4.95–6.07) | 21.0% | 11.4% | 23.0 | $12,043 |
| **Harborview Teaching Hospital** | Tertiary-700 | 6,500 | 381 (5.9%) | 5.86 (5.30–6.46) | 21.9% | 11.0% | 23.0 | $12,087 |
| **Crestwood Medical & Surgical Center** | Tertiary-500 | 4,000 | 217 (5.4%) | 5.42 (4.74–6.17) | 20.6% | 11.7% | 24.5 | $12,626 |
| **Valley General & Specialty Hospital** | Tertiary-500 | 4,000 | 233 (5.8%) | 5.83 (5.12–6.60) | 20.5% | 11.2% | 23.0 | $11,925 |

---

## Table 2. Morbidity Distribution by WHO ICD-10 Chapter

| WHO ICD-10 Chapter | Overall | Apex Tertiary | National Specialist | Beacon Regional | Harborview Teaching | Crestwood Medical | Valley General |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **IX. Diseases of the circulatory system** | 8,981 (21.9%) | 2,139 (21.4%) | 2,146 (21.5%) | 1,459 (22.4%) | 1,452 (22.3%) | 888 (22.2%) | 897 (22.4%) |
| **X. Diseases of the respiratory system** | 6,945 (16.9%) | 1,647 (16.5%) | 1,747 (17.5%) | 1,089 (16.8%) | 1,122 (17.3%) | 691 (17.3%) | 649 (16.2%) |
| **XI. Diseases of the digestive system** | 6,297 (15.4%) | 1,540 (15.4%) | 1,546 (15.5%) | 991 (15.2%) | 994 (15.3%) | 605 (15.1%) | 621 (15.5%) |
| **IV. Endocrine, nutritional and metabolic diseases** | 5,055 (12.3%) | 1,274 (12.7%) | 1,193 (11.9%) | 802 (12.3%) | 801 (12.3%) | 489 (12.2%) | 496 (12.4%) |
| **I. Certain infectious and parasitic diseases** | 4,991 (12.2%) | 1,202 (12.0%) | 1,259 (12.6%) | 803 (12.4%) | 744 (11.4%) | 501 (12.5%) | 482 (12.1%) |
| **XIX. Injury, poisoning and external causes** | 4,156 (10.1%) | 1,107 (11.1%) | 958 (9.6%) | 646 (9.9%) | 664 (10.2%) | 371 (9.3%) | 410 (10.2%) |
| **II. Neoplasms** | 2,717 (6.6%) | 674 (6.7%) | 662 (6.6%) | 440 (6.8%) | 411 (6.3%) | 268 (6.7%) | 262 (6.5%) |
| **XIV. Diseases of the genitourinary system** | 1,858 (4.5%) | 417 (4.2%) | 489 (4.9%) | 270 (4.2%) | 312 (4.8%) | 187 (4.7%) | 183 (4.6%) |

---

## Table 3. Top 10 Case-Fatality Rate (CFR) Diagnoses & Clinical Burden

| WHO ICD-10 Diagnosis | Admissions | Deaths | Case-Fatality Rate (%) | ICU (%) | 30d Readm (%) | Median LOS (d) | Median Cost (USD) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **I61.9** Intracerebral haemorrhage, unspecified | 989 | 133 | **13.45%** | 21.8% | 8.9% | 30.0 | $15,783 |
| **C34.9** Bronchus or lung, unspecified | 1,274 | 152 | **11.93%** | 21.3% | 10.4% | 31.0 | $16,213 |
| **A41.9** Sepsis, unspecified | 1,459 | 169 | **11.58%** | 20.6% | 8.2% | 27.0 | $13,854 |
| **S06.5** Traumatic subdural haemorrhage | 1,242 | 130 | **10.47%** | 21.2% | 12.2% | 28.0 | $14,818 |
| **I21.3** Acute transmural myocardial infarction | 1,490 | 121 | **8.12%** | 21.7% | 10.3% | 23.0 | $11,976 |
| **S22.4** Multiple fractures of ribs | 1,471 | 104 | **7.07%** | 19.0% | 10.0% | 29.0 | $14,676 |
| **J18.9** Pneumonia, unspecified | 3,612 | 253 | **7.00%** | 21.8% | 11.4% | 25.0 | $12,969 |
| **C18.9** Colon, unspecified | 1,443 | 95 | **6.58%** | 21.3% | 10.9% | 26.0 | $13,714 |
| **A15.0** Pulmonary tuberculosis (confirmed) | 1,284 | 83 | **6.46%** | 22.0% | 10.4% | 41.0 | $21,326 |
| **I63.3** Cerebral infarction (thrombosis) | 2,487 | 159 | **6.39%** | 22.1% | 11.4% | 26.0 | $13,547 |

---

## Table 4. Clinical Vitals, Laboratories, LOS & Cost: Survivors vs. Deceased

| Clinical Variable | Survivors (*n* = 38,740) Median (IQR) | Deceased (*n* = 2,260) Median (IQR) | Mann–Whitney *p* |
| :--- | :---: | :---: | :---: |
| **Age (years)** | 57.00 (45.00–69.00) | 66.00 (55.00–78.00) | **<0.001** |
| **Length of stay (days)** | 23.00 (14.00–36.00) | 25.00 (15.00–39.00) | **<0.001** |
| **Comorbidity count** | 3.00 (2.00–4.00) | 3.00 (2.00–4.00) | **<0.001** |
| **Charlson index** | 2.00 (1.00–4.00) | 3.00 (2.00–4.00) | **<0.001** |
| **GCS score** | 14.00 (13.00–15.00) | 13.00 (12.00–14.00) | **<0.001** |
| **Total cost (USD)** | $11,565 ($6,565–$20,059) | $16,827 ($8,727–$30,622) | **<0.001** |
| **Systolic BP (mmHg)** | 123.00 (108.00–138.00) | 123.00 (108.00–138.00) | 0.745 |
| **Heart rate (bpm)** | 90.00 (78.00–102.00) | 90.00 (77.00–102.00) | 0.661 |
| **Serum creatinine (mg/dL)** | 1.16 (0.80–1.68) | 1.14 (0.80–1.67) | 0.607 |
| **Hemoglobin (g/dL)** | 11.60 (10.10–13.10) | 11.70 (10.20–13.10) | 0.900 |
| **WBC (10^9/L)** | 9.20 (6.80–12.50) | 9.30 (6.80–12.53) | 0.530 |

---

## Table 5. Mortality Across Key Clinical Risk Strata

| Risk Factor | Stratum | Admissions | Deaths | Mortality (%) | ICU (%) | 30d Readm (%) | Median Cost (USD) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **ICU admission** | Yes | 8,615 | 1,036 | **12.03%** | 100.0% | 12.4% | $28,065 |
| **ICU admission** | No | 32,385 | 1,224 | 3.78% | 0.0% | 10.8% | $9,841 |
| **GCS severity** | Severe (≤8) | 425 | 77 | **18.12%** | 99.8% | 13.9% | $27,249 |
| **GCS severity** | Moderate (9–12) | 6,564 | 731 | 11.14% | 77.3% | 11.7% | $22,752 |
| **GCS severity** | Mild/Normal (13–15) | 34,011 | 1,452 | 4.27% | 9.2% | 11.0% | $10,524 |
| **Charlson index** | 0 (None) | 4,350 | 177 | 4.07% | 21.5% | 10.9% | $11,724 |
| **Charlson index** | 1–2 (Mild) | 17,547 | 803 | 4.58% | 20.7% | 11.1% | $11,846 |
| **Charlson index** | 3–4 (Moderate) | 12,524 | 773 | 6.17% | 21.3% | 11.4% | $11,640 |
| **Charlson index** | ≥5 (Severe) | 6,579 | 507 | **7.71%** | 20.9% | 11.0% | $11,771 |
| **Department** | Nephrology & Critical Care | 4,871 | 409 | **8.40%** | 54.8% | 10.9% | $17,574 |
| **Department** | Surgery & Trauma | 7,342 | 424 | 5.77% | 24.8% | 11.4% | $12,259 |
| **Department** | Pulmonology | 7,399 | 392 | 5.30% | 14.4% | 11.5% | $11,209 |
| **Department** | Internal Medicine | 13,202 | 640 | 4.85% | 14.4% | 10.9% | $10,922 |
| **Department** | Cardiology | 8,186 | 395 | 4.83% | 14.2% | 11.1% | $10,953 |

---

## Table 6. Adjusted Multivariable Logistic Regression for In-Hospital Mortality

| Predictor (Adjusted for Hospital) | Adjusted OR (95% CI) | *p*-value |
| :--- | :---: | :---: |
| **ICU admission** | **2.63 (2.33–2.96)** | **<0.001** |
| **Age (per +10 years)** | **1.33 (1.29–1.37)** | **<0.001** |
| **Comorbidity count (per +1)** | **1.14 (1.10–1.17)** | **<0.001** |
| **GCS score (per +1)** | **0.89 (0.86–0.91)** | **<0.001** |
| Male sex | 1.00 (0.92–1.09) | 0.933 |
| Charlson index (per +1) | 1.00 (0.98–1.03) | 0.927 |
| Systolic BP (per +10 mmHg) | 1.00 (0.98–1.02) | 0.762 |
| Heart rate (per +10 bpm) | 0.99 (0.97–1.01) | 0.433 |
| Serum creatinine (per +1 mg/dL) | 1.00 (0.95–1.05) | 0.958 |
| Hemoglobin (per +1 g/dL) | 1.00 (0.98–1.02) | 0.731 |
| WBC (per +1 x10^9/L) | 1.00 (1.00–1.01) | 0.323 |

*Full 22-sheet Excel workbook available in [`tables/Six_Hospital_Morbidity_Mortality_Tables.xlsx`](tables/Six_Hospital_Morbidity_Mortality_Tables.xlsx).*

---

## Publication Figures

### Hospital Mortality Rates & Multivariable Predictors
![Hospital Mortality Rates] <img width="3900" height="2040" alt="Figure_4_Hospital_Mortality_Rates" src="https://github.com/user-attachments/assets/8425c1bf-f86b-4a15-929e-91e6e9208674" />



### Clinical Lethality (CFR) & Economic Burden
![Case-Fatality Rate and Cost Burden] <img width="5400" height="2340" alt="Figure_7_Case_Fatality_and_Cost_Burden" src="https://github.com/user-attachments/assets/c867f1c4-acf2-44b3-a260-f916b144063f" />


### WHO ICD-10 Morbidity, Monthly Trends & Leading Causes of Death
![WHO ICD-10 Chapters]
<img width="4800" height="4500" alt="Figure_1_WHO_ICD10_Chapters" src="https://github.com/user-attachments/assets/7a1837d5-ee81-4e62-b58f-2a2cac37ab78" />

![Monthly Admissions and Deaths]<img width="4800" height="4500" alt="Figure_2_WHO_ICD10_Groups" src="https://github.com/user-attachments/assets/fd5f51bd-3173-4095-90d0-5e00b89e0a51" />

![Leading Causes of Death]<img width="4800" height="4500" alt="Figure_6_Leading_Causes_of_Death" src="https://github.com/user-attachments/assets/0a945b4f-ed47-4932-96ed-549880f3366c" />


---

## Repository Structure

```text
six-hospital-morbidity-mortality-analysis/
├── data/
│   └── Master_Six_Hospital_WHO_ICD10_Dataset.csv
├── figures/
│   ├── Figure_1_WHO_ICD10_Chapters.png
│   ├── Figure_2_WHO_ICD10_Groups.png
│   ├── Figure_3_Leading_Primary_Diagnoses.png
│   ├── Figure_4_Hospital_Mortality_Rates.png
│   ├── Figure_5_Monthly_Admissions_and_Deaths.png
│   ├── Figure_6_Leading_Causes_of_Death.png
│   ├── Figure_7_Case_Fatality_and_Cost_Burden.png
│   └── Figure_8_Adjusted_Mortality_Predictors.png
├── src/
│   └── morbidity_mortality_analysis.py
├── tables/
│   └── Six_Hospital_Morbidity_Mortality_Tables.xlsx
├── requirements.txt
├── .gitignore
├── LICENSE
└── README.md
```

## Installation & Usage

```bash
git clone https://github.com/<your-username>/six-hospital-morbidity-mortality-analysis.git
cd six-hospital-morbidity-mortality-analysis
pip install -r requirements.txt
python src/morbidity_mortality_analysis.py
```

Custom input/output paths:

```bash
python src/morbidity_mortality_analysis.py   --input data/Master_Six_Hospital_WHO_ICD10_Dataset.csv   --output outputs
```

## License

MIT License. See `LICENSE` for details.
