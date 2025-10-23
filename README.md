# 🚴 Seoul Bike Sharing Demand Analysis & Operational Efficiency

## 📌 1. Project Overview

| Category | Details |
| :--- | :--- |
| **Objective** | To analyze the demand patterns (hourly, weekly, seasonal, weather) of Seoul's public bike system ($\text{Ddareungi}$) and propose data-driven strategies for **efficient fleet redistribution** and operation. |
| **Dataset** | Seoul Bike Sharing Dataset (hourly rental data combined with weather variables) |
| **Data Source** | Seoul Open Data Plaza and Korea Meteorological Administration (KMA) ASOS Data (Adhering to KOGL Type 1 - Attribution Required) |
| **Technologies** | Python (Pandas, NumPy), Data Visualization (Matplotlib, Seaborn) |

## ⚙️ 2. Data Preprocessing & Cleaning

Data cleaning was essential, particularly for the weather variables, to ensure reliable analysis:

1.  **Feature Engineering:** Extracted temporal features (`year`, `month`, `day`, `hour`, `dayofweek`) from the `datetime` column for time-series analysis.
2.  **Missing Value Imputation:**
    * **Phenomenon Variables** (`precipitation`, `snowfall`, etc.): Missing values ($\text{NaN}$) were imputed with **0** as they typically represent the absence of the event.
    * **Continuous Variables** (`temperature`, `windspeed`, `humidity`, etc.): Missing values were filled using the **median** of each respective column to maintain distribution shape.

## 📊 3. Exploratory Data Analysis (EDA) Results

The analysis focused on identifying key drivers for changes in rental volume (`count`).

### A. Temporal Demand Patterns (Time & Day)

| Analysis Element | Key Insight | Operational Recommendation |
| :--- | :--- | :--- |
| **Hourly** | Clear **Double Peaks** at **8 AM** (Morning Commute) and **6 PM** (Evening Commute). | **Confirming Commuter Usage:** Resources must be intensely focused on redistribution during these two critical windows. |
| **Day of Week** | Demand is consistently higher on **weekdays (Mon-Fri)**, with **Friday being the peak day**. | **Prioritize Weekday Commute:** Operating models should heavily prioritize moving bikes from residential to business areas on weekday mornings. |
| **Heatmap (Day x Hour)** | The **Highest Demand Point** is confirmed on **Thursday/Friday at 6 PM** (over 6,600 average rentals). | **Precision Strategy:** This pinpoint time and day requires maximum resource allocation to prevent stockouts in high-demand residential zones. |

### B. Weather Variable Impact Analysis

| Analysis Element | Key Insight | Forecasting Implication |
| :--- | :--- | :--- |
| **Temperature** | Demand is highest in the **$10°C$ to $25°C$ range**. Demand significantly drops at extreme temperatures ($\text{below } 0°C$ or $\text{above } 30°C$). | **Primary Predictor:** Temperature is a vital variable in any demand forecasting model; it dictates the **maximum potential demand**. |
| **Precipitation** | **Rainfall severely suppresses demand.** The median rental count on rainy hours is **over 6 times lower** than on non-rainy hours. | **Hard Constraint:** Precipitation acts as a "hard constraint" or switch. Operations should immediately halt or scale down once rain is predicted or begins. |
| **Seasonality (Monthly)** | **Peak Season is June and September-October**, while the **Off-Peak Season is January-February**. | **Annual Planning:** The off-peak winter months are the optimal time for **large-scale maintenance and inventory overhaul** to prepare for the spring surge (March). |

## ✅ 4. Conclusion & Business Recommendations

Based on the quantitative analysis, the following actionable strategies are recommended to maximize $\text{Ddareungi}$ operational efficiency and customer satisfaction:

1.  **Maximize Commuter Peak Efficiency:** Implement a two-phase redistribution strategy: **AM (7-9)** to Business Districts, and **PM (17-19)** to Residential Areas, with a heightened focus on Thursdays and Fridays.
2.  **Seasonal Resource Allocation:** Concentrate marketing and maintenance budgets during the **$10°C - 25°C$ "Golden Zone" (Spring/Autumn)**. Utilize the low-demand winter months (Jan-Feb) for mandatory fleet repair and replacement.
3.  **Weather-Driven Dynamic Operations:** Develop an automated system to adjust operational status (e.g., stopping manual redistribution and moving to centralized maintenance) immediately upon detection of **high-level rain forecasts** or **extreme temperature alerts**. This minimizes wasted labor costs during periods of near-zero demand.