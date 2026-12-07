# Medical Appointment Data Analytics Project

Here is a comprehensive data analytics project focused on predicting and analyzing medical appointment no-shows. 
這是一個完整的醫療預約數據分析作品集，旨在透過數據找出患者不赴約（No-show）的核心原因與趨勢。

---

##  Project Structure & Tech Stack 

This repository demonstrates an end-to-end data analytics pipeline using Python, SQL, and Tableau:
本專案展示了從數據清洗、資料庫分析到前端視覺化的完整商業分析流程：

*   **Python (`main.py`)**: 負責前期的環境調教（Robust Environment Configuration）與自動化數據鏈結。使用 **Pandas** 進行數據讀取與初步特徵檢查（Data Inspection），並建立自動化防錯機制（Try-Catch block）。
*   **SQL (`medical.sql`)**: 負責核心數據指標的撈取與高級分析（Advanced Querying）。分析患者年齡、預約週期、簡訊通知（SMS）與赴約率之間的關聯性。
*   **Tableau (`medical_tableau_analysis.twb`)**: 將分析結果轉化為動態商業儀表板（Interactive Dashboard），提供決策者一目了然的視覺化洞察。


---

## Key Insights Preview

*   **Lead Time Effect (預約週期的影響)**: Patients who book appointments far in advance have a significantly higher no-show rate. (提前預約天數越長的患者，不赴約率明顯較高。)
*   **SMS Reminders (簡訊提醒的威力)**: Sending text reminders effectively boosts attendance rates across all age groups. (發送簡訊提醒能顯著提升各年齡層的實際赴約率。)


## The Process of Anaylzing ## 
Before diving into the analysis, the raw dataset (110,522 records) underwent a thorough data cleaning and preprocessing phase to ensure accuracy and consistency:

## 1. Initial Data Exploration & Inspection

<img width="278" height="258" alt="image" src="https://github.com/user-attachments/assets/a1e4b9b8-dedd-4f14-9355-c4aa706e02db" />

Before modifying the dataset, an initial inspection was conducted to understand the data structure and volume:
1. **Handling Missing & Null Values:** Checked for incomplete records and standardized blank fields to prevent calculation errors.
2. **Removing Duplicates:** Identified and removed duplicate entries so each record represents a unique case.
3. **Standardizing Data Types & Formats:** Converted date/time columns into standard formats and ensured numerical fields were properly typed for SQL aggregation.
4. **Filtering Outliers & Anomalies:** Screened for invalid values (such as negative numbers or illogical dates) to maintain data integrity.

## 2. Data Cleaning & Feature Engineering

<img width="607" height="499" alt="image" src="https://github.com/user-attachments/assets/915788c6-b355-4d4f-8906-8d5f79096179" />

To ensure data accuracy for downstream analysis, the following transformations were executed in SQL:
1. **Standardizing Date & Time Formats:** Cleaned raw ISO timestamps (removing `'T'` and `'Z'` characters) and converted `ScheduledDay` to `DATETIME` and `AppointmentDay` to `DATE` for accurate time-based calculations.
2. **Removing Invalid Age Records:** Checked the age distribution and removed anomalous records with impossible values (`AGE = -1`).
3. **Feature Engineering (`lead_time_days`):** Created a new column calculating the waiting days (`DATEDIFF`) between the scheduling date and the actual appointment date.
4. **Filtering Illogical Dates:** Identified and removed inconsistent records where the appointment date occurred earlier than the scheduling date (`lead_time_days < 0`).

### Post-Cleaning Verification
To verify that all data transformations were applied correctly, a quick preview (`SELECT * FROM medical LIMIT 10`) was executed. As shown below, the date formats are now standardized and the new `lead_time_days` column is accurately populated:

<img width="941" height="258" alt="image" src="https://github.com/user-attachments/assets/7df48382-8680-4df3-8476-2c4d9f7bde91" />

### 3.1 Overall No-Show Baseline
* **Objective:** Establish a macro-level benchmark by calculating the exact volume and percentage breakdown of attended (`No`) versus missed (`Yes`) appointments across the cleaned dataset (110,521 valid records).
* **SQL Approach:** Used a scalar subquery inside `GROUP BY` to dynamically compute each category's percentage share of total appointments, setting the baseline rate against which all subsequent segments are compared.
* **Key Finding:** Out of **110,521** total appointments, **88,207 (79.81%)** patients attended, while **22,314 (20.19%)** failed to show up. Roughly **1 in 5 appointments** results in a no-show, representing a significant operational inefficiency and establishing **20.19%** as the core benchmark for deeper segmentation.

<img width="204" height="66" alt="image" src="https://github.com/user-attachments/assets/63d4962a-a03d-4a3d-9b41-7f151686548e" />

### 3.2 Day of the Week Analysis
* **Objective:** Investigate whether operational schedules or weekly patient routines influence attendance rates across different days of the week.
* **SQL Approach:** Extracted weekday names using `DAYNAME(AppointmentDay)` and combined conditional aggregation (`SUM(CASE WHEN...)`) to evaluate both total appointment volume and exact no-show rates from Monday to Saturday.
* **Key Finding:** While **Saturday** shows the highest nominal no-show rate at **23.08%**, it represents a negligible sample size of only **39 appointments** (likely special/limited clinic hours). Among regular weekdays, **Friday (21.23%)** and **Monday (20.64%)** experience the highest no-show rates—both exceeding the 20.19% baseline—whereas mid-week days like **Thursday (19.35%)** and **Wednesday (19.69%)** see the strongest attendance despite having the highest appointment volume (peaking on Wednesday at **25,866** bookings).

<img width="299" height="99" alt="image" src="https://github.com/user-attachments/assets/758c6307-48d7-47ba-9d3e-eedd9996d787" />

### 3.3 Impact of Lead Time (Waiting Days)
* **Objective:** Test the hypothesis that longer waiting periods between booking and the actual appointment increase the likelihood of patients forgetting or canceling without notice.
* **SQL Approach:** Grouped continuous `lead_time_days` values into four strategic tiers—`Same Day` (0 days), `Short` (1–3 days), `Within a week` (4–7 days), and `Long lead` (8+ days)—using `CASE WHEN` statements to reveal the correlation between waiting duration and absenteeism.
* **Key Finding:** Lead time emerged as the **strongest predictor of patient no-shows**. While **Same Day** appointments have an exceptionally low no-show rate of just **4.65%** (out of 38,562 bookings), the rate surges nearly fivefold to **22.89%** even for **Short (1–3 days)** waits, rises to **25.20%** for appointments **Within a week**, and peaks at **32.06%** for **Long lead (8+ days)** bookings. Because the `8+ days` tier also represents the largest volume (**39,774** appointments), it accounts for the vast majority of total clinic no-shows—and explains why automated SMS reminders (which target these long-lead bookings) appear correlated with higher absenteeism.

<img width="251" height="77" alt="image" src="https://github.com/user-attachments/assets/4cf569a5-52e6-44f4-a28b-46fb3d07c932" />

### 3.4 Demographic Analysis (Age Groups)
* **Objective:** Identify high-risk age demographics to help clinics tailor their patient outreach and reminder strategies.
* **SQL Approach:** Segmented patients into five distinct life-stage brackets—`Child` (0–12), `Teen` (13–19), `Young Adult` (20–39), `Adult` (40–59), and `Senior` (60+)—to compare attendance behavior across generations.
* **Key Finding:** Age exhibits a strong inverse relationship with no-show behavior once patients reach adolescence. **Teens (13–19)** record the highest no-show rate at **25.95%**, followed closely by **Young Adults (20–39)** at **23.13%**—who also account for a massive volume of **28,868** appointments, making them the largest contributor to total missed visits. Conversely, **Seniors (60+)** are the most reliable demographic with a **15.31%** no-show rate, well below the 20.19% baseline.

<img width="223" height="86" alt="image" src="https://github.com/user-attachments/assets/9c5db989-60c6-40b0-af6c-edfdca59bfce" />

### 3.5 Effectiveness of SMS Reminders
* **Objective:** Evaluate the return on investment (ROI) and behavioral impact of automated SMS notifications on appointment attendance.
* **SQL Approach:** Contrasted the no-show rates between patients who received an SMS reminder (`SMS_received = 1`) and those who did not (`SMS_received = 0`), uncovering counter-intuitive patterns in reminder effectiveness.
* **Key Finding:** Counter-intuitively, patients who **received an SMS** recorded a significantly higher no-show rate of **27.57%** (out of 35,482 appointments) compared to **16.70%** for those who received **No SMS** (75,039 appointments). Rather than indicating that SMS reminders cause absenteeism, this points to **selection bias in clinic operations**: automated reminders are primarily triggered for appointments booked far in advance (high lead-time visits), which inherently carry a much higher risk of no-shows, whereas same-day walk-ins rarely receive SMS alerts. This suggests that a single passive SMS is insufficient for long-lead appointments.

<img width="236" height="51" alt="image" src="https://github.com/user-attachments/assets/3d08a73d-21a1-404c-89bd-17b28ae9b27c" />

### 3.6 Geographic Risk Ranking (Neighbourhoods)
* **Objective:** Pinpoint specific geographic locations experiencing disproportionately high no-show rates for targeted community intervention.
* **SQL Approach:** Applied `HAVING COUNT(*) >= 100` to filter out low-volume clinics and prevent small-sample bias, then used the `RANK()` window function to isolate the top 15 highest-risk neighbourhoods.
* **Key Finding:** Significant geographic disparities exist across neighbourhoods, with all top 15 locations exceeding the 20.19% overall baseline. **SANTOS DUMONT** ranks #1 with the highest no-show rate at **28.92%** (1,276 appointments), followed by **SANTA CECÍLIA (27.46%)** and **SANTA CLARA (26.48%)**. Notably, **ITARARÉ** (Rank #4 at **26.27%**) and **JESUS DE NAZARETH** (Rank #5 at **24.40%**) combine high absenteeism with massive appointment volumes (**3,514** and **2,853** bookings, respectively), making them the highest-impact targets for localized outreach or transportation assistance.

<img width="301" height="216" alt="image" src="https://github.com/user-attachments/assets/be161eb5-2083-4031-b06b-4852684e26bb" />

## 4. Advanced Analytics: Patient Risk Scoring Model

To translate these exploratory insights into an operational tool for clinic staff, I engineered a dynamic risk-scoring model (`v_appointment_risk`) using **Common Table Expressions (CTEs)**, **Window Functions**, and **SQL Views**:

### 4.1 Leakage-Free Historical Tracking (Window Function Validation)
* **SQL Approach:** Used `COUNT(*) OVER` and `SUM(...) OVER` partitioned by `PatientId` and ordered by `AppointmentDay` with the frame `ROWS BETWEEN UNBOUNDED PRECEDING AND 1 PRECEDING`. This strictly calculates each patient's prior appointments (`prior_appointments`) and prior no-shows (`prior_no_show`) *before* the current visit, preventing data leakage.
* **Validation & Output Insight:** As shown in the query preview below, first-time visits (`prior_appointments = 0`) naturally return `NULL` for `prior_no_show` since no prior history exists. Once a patient returns for a subsequent visit (e.g., `PatientId = 64851211`, who missed their first appointment `5683383`), the window function dynamically updates their prior history (`prior_appointments = 1`, `prior_no_show = 1`) for their next booking (`5697532`).

<img width="322" height="260" alt="image" src="https://github.com/user-attachments/assets/a3aa230c-e5f3-4d1c-9618-fab4119a64f1" />

### 4.2 Multi-Factor Risk Classification & Actionable Call List (`v_appointment_risk`)
* **SQL Approach:** Encapsulated the historical tracking CTE inside a reusable database `VIEW` (`v_appointment_risk`) and combined `prior_no_show_rate` with `lead_time_days` to classify appointments into four tiers (`High Risk`, `Medium Risk`, `Low Risk`, and `New Patient - Monitor`). Finally, queried the top 50 upcoming `High Risk` appointments to generate a prioritized outreach list for clinic staff.
* **Key Finding & Model Validation:** As demonstrated in the output below for `2016-04-29`, the model effectively captures three distinct high-risk behavioral profiles:
  1. **Compounded Risk (High Lead Time + Poor History):** `PatientId = 4916355941566` (CENTRO) has a **31-day** lead time combined with a **100% historical no-show rate** (3 missed out of 3 prior visits).
  2. **Chronic No-Show Risk (Short Lead Time + Poor History):** `PatientId = 7695325541614` (DA PENHA) booked a **same-day** visit (`lead_time_days = 0`), yet was accurately flagged due to a **50% prior no-show rate**.
  3. **Long-Wait Forgetfulness Risk (Reliable History + Extreme Lead Time):** `PatientId = 3376224477447` (ILHA DE SANTA MARIA) attended their previous visit (`0.00` prior no-show rate), but faces a **43-day** wait time, warranting a proactive confirmation call.

<img width="680" height="251" alt="image" src="https://github.com/user-attachments/assets/76100080-2efa-4de0-83e3-45e21e2e10b6" />

## 5. Interactive Dashboard & Strategic Recommendations (Tableau)
To bridge the gap between SQL data engineering and day-to-day clinic operations, I connected the cleaned dataset and the `v_appointment_risk` SQL view to **Tableau** to build an interactive **Appointment No-Show Dashboard**.

ALL:

<img width="746" height="547" alt="image" src="https://github.com/user-attachments/assets/2343b532-b548-4436-8279-8f8530259547" />

### Interactive Filtering & Model Validation (`High Risk` View)
By selecting **`High Risk`** in the interactive **Risk Tier** filter, clinic staff can dynamically isolate high-risk appointments and generate an actionable daily call list:

high risk: 

<img width="750" height="548" alt="image" src="https://github.com/user-attachments/assets/b2450a99-460e-4e5b-b80f-ce4d8e6c603b" />

* **Executive KPI Overview:** Across the entire dataset of **110,521** appointments, the baseline no-show rate is **20.19%** with an average lead time of **10.18 days**. When filtered specifically to the **`High Risk`** tier (**46,545** appointments), the actual no-show rate jumps to **29.20%** (with an average lead time of **12.38 days**)—confirming the predictive accuracy of the SQL risk-scoring model.
* **Temporal & Geographic Breakdowns:** Visualizes no-show spikes across weekdays (highlighting **Friday** and **Monday**), the sharp upward trajectory across lead-time buckets (peaking at **32.06%** for `8+ days`), and high-risk
* geographic hotspots among the **Top 15 Neighbourhoods**.
* **Actionable Patient Filter:** Integrates the `v_appointment_risk` view directly into the bottom-right panel, displaying `AppointmentID`, `Neighbourhood`, `Prior No-Shows`, and `Risk Tier` so front-desk staff can export prioritized confirmation call lists with a single click.


## 6. Executive Business Report: Capacity Leakage, Root-Cause Diagnosis & Operational Strategy

### (1) Executive Summary & Business Impact
Across **110,521** scheduled appointments, **22,314** resulted in unnotified no-shows—representing a **20.19% capacity leakage rate** (roughly 1 in 5 clinical slots wasted). For healthcare providers operating on fixed clinician overhead, this translates directly into **underutilized physician hours, delayed patient access, and preventable revenue loss**.

To move from reactive scheduling to proactive capacity management, this analysis isolated the structural drivers of absenteeism and deployed a **rule-based risk-scoring engine (`v_appointment_risk`)** integrated with **Tableau**. The model successfully isolates a `High Risk` cohort (**46,545 appointments**) exhibiting a **29.20% no-show rate**—outperforming the clinic baseline by **+9.01 percentage points** and enabling targeted, high-ROI front-desk interventions.


### (2) Root-Cause Diagnosis: Where Is Clinical Capacity Being Lost?

#### A. The Booking Lead-Time Bottleneck (Primary Revenue & Capacity Driver)
* **Empirical Evidence:** Same-day appointments achieve a **95.35% utilization rate** (`4.65%` no-show). However, introducing just a **1–3 day** wait triggers a nearly fivefold spike in absenteeism (**22.89%**), escalating to **25.20%** within a week and peaking at **32.06%** for lead times of **8+ days**.
* **Commercial Implication:** The `8+ days` segment represents the clinic's largest booking volume (**39,774 visits**) alongside its lowest conversion rate. Long lead times create a dual operational penalty: patients either forget their appointments or resolve their acute symptoms elsewhere without canceling, leaving clinics unable to backfill vacated slots.

#### B. Diminishing ROI of Legacy One-Way SMS Workflows
* **Empirical Evidence:** Appointments triggered with an automated SMS recorded a **27.57%** no-show rate versus **16.70%** for non-SMS bookings.
* **Commercial Implication:** Rather than indicating a negative treatment effect, this reflects **workflow selection bias**—automated SMS alerts are exclusively deployed for advance bookings (which carry high baseline lead-time risk). More critically, it reveals a **communication ROI gap**: passive, one-way SMS notifications fail to prompt behavioral commitment or capture early cancellations among long-lead patients.

#### C. Demographic & Spatiotemporal Friction
* **Demographic Concentration:** Absenteeism is heavily skewed toward working-age and younger cohorts—specifically **Teens (25.95%)** and **Young Adults (23.13%)**, the latter representing **28,868** appointments and the largest absolute volume of missed visits. Conversely, **Seniors (60+)** demonstrate superior schedule adherence (**15.31%** no-show rate).
* **Temporal & Geographic Hotspots:** Capacity leakage spikes at the boundaries of the workweek—**Fridays (21.23%)** and **Mondays (20.64%)**—and concentrates in specific urban clusters. High-volume neighbourhoods such as **ITARARÉ** (**26.27%** across 3,514 visits) and **JESUS DE NAZARETH** (**24.40%** across 2,853 visits), alongside peak-rate **SANTOS DUMONT (28.92%)**, represent disproportionate drags on regional clinic efficiency.


### (3) Strategic Roadmap & Resource Allocation Plan

To recapture lost clinical capacity without inflating administrative overhead, clinic leadership should transition from uniform scheduling to a **tiered, risk-adjusted operational model**:

| Strategic Pillar | Target Cohort & Scope | Operational Execution | Quantified Commercial Impact |
| :--- | :--- | :--- | :--- |
| **1. Tiered Outbound Triage** | **`High Risk` Tier**<br>*(46,545 visits; 29.20% no-show rate)* | Integrate the Tableau `High-Risk Patient Filter` into daily front-desk workflows to execute **48-hour pre-visit confirmation calls** for patients with $\ge 50\%$ historical no-show rates or $\ge 8$-day lead times. | Concentrates human labor strictly on the top-risk segment; converting just **15%–20%** of projected `High Risk` no-shows recaptures **~2,000–2,700 clinical hours**. |
| **2. Two-Way Digital Engagement** | **Long-Lead (`8+ days`) & Youth Cohorts**<br>*(Teens 25.95%; Young Adults 23.13%)* | Replace passive one-way SMS with **automated two-way interactive prompts** (7 days and 48 hours prior) allowing one-tap confirmation or instant rescheduling. | Converts silent no-shows into **early cancellations**, enabling dynamic waitlist backfilling with high-converting same-day patients (**95.35%** show rate). |
| **3. Dynamic Overbooking & Localized Access** | **Fridays (21.23%), Mondays (20.64%) & Top Risk Hubs**<br>*(ITARARÉ, JESUS DE NAZARETH)* | Apply **algorithmic overbooking buffers** (e.g., 10%–12% buffer) on high-attrition Mondays/Fridays and high-risk urban clinics, paired with local transit reminders. | Maximizes physician utilization and fixed-asset ROI during peak attrition windows without causing bottlenecks on stable mid-week days. |


### (4) Analytical Limitations & Roadmap to Predictive ML
* **Current Scope Constraints:** The underlying dataset lacks granular clinical metadata—such as appointment specialty (primary care vs. specialist), time-of-day blocks (AM vs. PM), and local weather patterns—which are known drivers of outpatient attendance.
* **Phase 2 Roadmap (Machine Learning Deployment):** Transition the heuristic SQL rules in `v_appointment_risk` into a supervised **Classification Pipeline (XGBoost / Logistic Regression)** in Python. Assigning calibrated **no-show probability scores (0%–100%)** to each appointment will enable automated, dynamic overbooking thresholds tailored to each clinic's real-time capacity.

