# Lifecare Hospitals — Healthcare Analytics Dashboard

An interactive **Microsoft Power BI** dashboard providing operational, demographic, and financial insights for **Lifecare Hospitals** across **56K** patient admissions (exact monthly sum: `55,500`) spanning **08-05-2019 to 07-05-2024**.

![Lifecare Hospitals Healthcare Analytics Dashboard](./Screenshot%202026-12-31%20011951.png)

---

## Project Overview

This repository contains the Power BI report file (`Hospital Dashboard.pbix`) and visual snapshots of the **Lifecare Hospitals Healthcare Analytics Dashboard**. The dashboard enables interactive slicing and cross-filtering across admission dates, hospitals, doctors, admission types, test results, medical conditions, and insurance providers to track patient volume, billing performance, length of stay, and seasonal admission trends.

### Key KPIs

| Metric | Value | Description |
| :--- | :---: | :--- |
| **Total Patients** | `56K` (`55,500`) | Total patient admissions in the selected date range |
| **Total Billing** | `1.42bn` | Cumulative billing amount across all admissions |
| **Average Billing** | `25.54K` | Average billing amount per patient admission |
| **Average Age** | `51.54` | Mean age of admitted patients |
| **Average Length of Stay** | `15.51` | Average stay duration (days) |

---

## Report Pages

The PBIX report (`1920 × 1080`, `FitToPage`, `Fluent2-CY26SU08` base theme) contains two pages:

1. **`Hospital Dashboard`** *(Active landing page)*
   - Custom branded background theme (`Lifecare Hospitals — Care Today | Healthier Tomorrow`)
   - 5 KPI cards, 7 interactive slicers on the left sidebar, and 8 chart containers
2. **`Healthcare overview`**
   - Clean white overview layout containing the same core KPIs and charts
   - Includes an additional **Total Patients by Test Results** donut chart

---

## Interactive Slicers

The left-hand filter panel on **`Hospital Dashboard`** provides 7 slicers that cross-filter every visual on the page:

- **Date of Admission** (date range slider: `08-05-2019` – `07-05-2024`)
- **Hospital** (dropdown)
- **Doctor** (dropdown)
- **Admission Type** (dropdown)
- **Test Results** (dropdown)
- **Medical Condition** (dropdown)
- **Insurance Provider** (dropdown)

---

## Dashboard Visuals & Key Insights

### 1. Total Patients by Medical Condition
*Clustered Column Chart* — Patient admissions are fairly evenly distributed across six primary conditions:
- **Arthritis:** `9.3K`
- **Diabetes:** `9.3K`
- **Hypertension:** `9.2K`
- **Obesity:** `9.2K`
- **Cancer:** `9.2K`
- **Asthma:** `9.2K`

![Total patients by medical condition](./Screenshot%202026-12-31%20012500.png)

### 2. Top 6 Hospitals
*Clustered Bar Chart (Top N = 6 filter by Total Patients)*:
- **LLC Smith:** `44`
- **Ltd Smith:** `39`
- **Johnson PLC:** `38`
- **Smith Ltd:** `37`
- **Smith Group:** `36`
- **Smith PLC:** `36`

![Top 6 hospital](./Screenshot%202026-12-31%20012356.png)

### 3. Total Patients by Admission Type
*Donut Chart (`56K` total)* — Admissions are nearly evenly split across urgency categories:
- **Elective:** `19K` (`33.61%`)
- **Urgent:** `19K` (`33.47%`)
- **Emergency:** `18K` (`32.92%`)

![Total Patients by Admission Type](./Screenshot%202026-12-31%20012438.png)

### 4. Total Patients by Gender
*Donut Chart (`56K` total)*:
- **Male:** `28K` (`50.04%`)
- **Female:** `28K` (`49.96%`)

### 5. Total Patients by Age (bins)
*Clustered Column Chart* — Admissions are heavily concentrated between ages **20 and 70**:
- ~10s bin: `1.7K` | 20: `8.0K` | 30: `8.2K` | 40: `8.1K` | 50: `8.4K` *(highest)* | 60: `8.2K` | 70: `8.1K` | 80: `4.9K`

### 6. Sum of Billing Amount by Insurance Provider
*Clustered Bar Chart* — Billing totals are closely balanced across the five providers:
- **Cigna:** `0.29bn`
- **Medicare:** `0.29bn`
- **Blue Cross:** `0.28bn`
- **UnitedHealthcare:** `0.28bn`
- **Aetna:** `0.28bn`

### 7. Monthly Admission Trend
*Line Chart* — Shows seasonal variation across the 12 months, peaking in **August (`4,832`)** and dipping lowest in **February (`4,255`)**:

| Month | Jan | Feb | Mar | Apr | May | Jun | Jul | Aug | Sep | Oct | Nov | Dec |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Patients** | `4,692` | `4,255` | `4,672` | `4,518` | `4,599` | `4,699` | `4,812` | `4,832` | `4,546` | `4,678` | `4,548` | `4,649` |

![Monthly Admission Trend](./Screenshot%202026-12-31%20012407.png)

![Total Patients by Month](./Screenshot%202026-12-31%20012417.png)

---

## Data Model

The report uses a single table (`healthcare_dataset`) inside the embedded Power BI semantic model.

**Referenced Columns:**
- `Date of Admission` *(with built-in Date Hierarchy)*
- `Hospital`
- `Doctor`
- `Admission Type`
- `Test Results`
- `Medical Condition`
- `Insurance Provider`
- `Gender`
- `Age (bins)`
- `Billing Amount`

**Referenced Measures:**
- `Total Patients`
- `Total Billing`
- `Average Billing`
- `Average Age`
- `Average Length of Stay`

*(Exact DAX definitions are stored in the binary `DataModel` inside `Hospital Dashboard.pbix` and can be inspected in Power BI Desktop.)*

---

## Project Structure

```text
healthcare/
├── Hospital Dashboard.pbix             # Power BI report & embedded semantic model
├── README.md                           # Project documentation
├── Screenshot 2026-12-31 011951.png    # Full dashboard overview
├── Screenshot 2026-12-31 012356.png    # Top 6 hospitals chart
├── Screenshot 2026-12-31 012407.png    # Monthly Admission Trend (wide)
├── Screenshot 2026-12-31 012417.png    # Total Patients by Month (compact)
├── Screenshot 2026-12-31 012438.png    # Total Patients by Admission Type donut
└── Screenshot 2026-12-31 012500.png    # Total patients by medical condition chart
```

---

## How to Use

1. Install **Microsoft Power BI Desktop** (Windows). The PBIX metadata targets release `2026.12` using the PBIR report definition format (`version 2.0.0`), so an up-to-date version of Power BI Desktop is recommended.
2. Open [Hospital Dashboard.pbix](./Hospital%20Dashboard.pbix) in Power BI Desktop.
3. Use the left-hand slicers on the **`Hospital Dashboard`** tab to filter by date range, hospital, doctor, admission type, test results, medical condition, or insurance provider.
4. Click any bar, column, slice, or data point to cross-filter the remaining visuals.
5. Switch to the **`Healthcare overview`** tab to view the minimal layout including the **Test Results** breakdown.

---

## Notes & Polish Opportunities

- The **`Hospital Dashboard`** page currently displays the monthly patient trend twice (bottom-left *Total Patients by Month* and bottom-right *Monthly Admission Trend*). Replacing one with a distinct visual (such as **Total Patients by Test Results** or **Billing by Medical Condition**) would avoid duplication.
- The **Average Length of Stay** KPI card title slightly truncates as `Average Length of ...` and can be shortened to `Avg. Length of Stay` or widened slightly.
- Standardizing capitalization across chart titles (e.g., `Top 6 Hospitals`, `Total Patients by Medical Condition`) will improve visual polish.
