# SQL Project: UK Gender Pay Gap Analysis
This project explores the **UK Gender Pay Gap** using SQL to uncover patterns across companies, industries, cities, and employer sizes. The analysis was conducted for a UK government department concerned with monitoring pay discrepancies between men and women across sectors.

Using SQL, I evaluated data limitations, benchmarked national pay gaps, identified extreme outliers, and explored structural factors influencing pay differences.

This repository contains all documents of the project, including:
- [Presentation Deck](SQL_presentation_deck_final.pdf): Visual storytelling of insights
- [Technical Report](SQL_technical_report.pdf): SQL codes, query logic and findings
- [Dataset](gender_pay_gap_data.csv): Source of data comes from https://gender-pay-gap.service.gov.uk/viewing/download, which was pre-uploaded on pgadmin for SQL analysis

## 🎯 Project Objectives

- Assess **data limitations** & propose improvements  
- Identify the **best metric** for measuring pay gaps  
- Calculate the **UK-wide average** median and mean pay gaps  
- Identify companies with **extreme gender pay gaps**  
- Analyse whether **company size**, **industry**, or **location** influences pay gaps  

## 🛠️ Methodology

### **Primary Metric: Median Pay Gap**
- Most robust indicator of typical employee pay  
- Less influenced by extreme executive compensation  

### **Secondary Metric: Mean Pay Gap**
- Highlights industries where high salaries skew averages  

### **Benchmarking Approach**
- To assess companies and sectors consistently, I calculated **UK average median pay gap** and **UK average mean pay gap**. 
- These benchmarks were used as reference points across all analysis: company level, city/state level, industry level and employer size level. 

## 📊 Key Analysis

### **1️⃣ Companies**
**Objective:** Identify top 10 companies with the **highest** and **lowest** median & mean pay gaps compared to national benchmarks.

**Findings:**  
- Companies with highest median pay gap in favour of men are largely concentrated in Education sector, while companies with highest mean pay gap in favour of men are largely in Arts sector.
- Companies with lowest median and mean pay gap in favour of women are largely in Admin and Support sector.

---

### **2️⃣ City / State Analysis**

**Objective:** Find out if gender pay gap increase or decrease as population size changes.

**Findings:**  
- **Pay gap decreases as population size decreases**  
- Larger cities (especially London) have significantly **higher pay gaps** due to:  
  - Higher concentration of STEM/Finance companies  
  - More senior roles filled predominantly by men  

---

### **3️⃣ Industry Analysis**

**Objective:** Find out the top industries with highest pay gap in favour of men and in favour of women.

**Industries with Highest Median Pay Gap (Men > Women):**
1. Education  
2. Finance  
3. Construction  

**Industries with Highest Mean Pay Gap (Men > Women):**
1. Finance  
2. Arts  
3. Construction  

**Industries skewed towards women:**
- **Activities of Households** (only industry with negative pay gap skewed towards women)
- Other industries with positive but high pay gap skewed towards women are: **Healthcare, F&B and Accommodation or Public sector**. 

---

### **4️⃣ Employer Size Analysis**

**Objective:** Find out in general and in every industry, which employer size shows the highest pay gap.

- **250–999 employees**  
  - Median & mean pay gaps exceed national benchmarks  

- **20,000+ employees**  
  - Lowest gender pay gaps due to larger role diversity and structured pay systems.
  - The greater the employer size, the lesser the median pay gap. But mean pay gap decrease less than proportionately.

- **Industry x Employer Size**

  - In **Finance & Insurance**, high pay gaps persist across nearly all employer size categories, especially large banks.
  - In **Construction & Electricity, Gas and Air Conditioning**, high pay gap skewed towards men for less than 250 employer size; male dominated industries. 
  - In **Information & Communication**, women are well-represented only in large media and creative companies with negative median and mean pay gap.
  - In **F&B and Health Care**, small F&B firms & healthcare clinics are skewed towards many women in front-line roles; as size increases, more men get hired for management roles.

## 📌 Overall Conclusion and Insights

- **London and large cities** exhibit the highest gender pay gaps. 
- **Finance sector** shows consistently high male-favoured pay gaps across all employer sizes  
- **Health Care, Household and F&B sectors** skew towards women, largely due to low-skilled roles  
- **Pay gap decreases as employer size increases**. Larger companies have more lowly-paid roles for men; smaller companies tend to have men concentrated in senior roles.

## 💡 Recommendations

### **1. Policy & Data Improvements**
- Standardise reporting formats  
- Enforce more accurate, complete reporting  
- Require additional metrics (e.g., distribution by job role, tenure, or seniority)

### **2. Government Interventions**
- Prioritise **large urban centres** (e.g., London)  
- Focus on **Finance sector**, where imbalance is structurally persistent  

### **3. Employer-Level Recommendations**
- Conduct regular pay audits  
- Increase women in senior leadership roles  
- Ensure transparent salary and promotion frameworks  
- Support development programs for women in STEM & Finance  