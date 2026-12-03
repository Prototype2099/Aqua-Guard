# AquaGuard — SDG 6 Water & Marine Pollution Analytics System

**Live Project:** https://prototype2099.github.io/Aqua-Guard/  
**Course:** Technology and Sustainability (`2026CSAE102`) — School of CSET, Bennett University  
**Primary Alignment:** UN Sustainable Development Goal 6 (Clean Water & Sanitation)  
**Secondary Alignment:** SDG 14 (Life Below Water) & SDG 11 (Sustainable Cities & Communities)  
**Faculty Mentor:** Saurabh Mittal  

## Overview
**AquaGuard** is a three-tier water-quality decision-support platform that unifies crowdsourced field logs and sensor/CSV telemetry into a standardized **Pollution Severity Index (PSI)**, flags critical contamination hotspots, and models baseline vs. intervention trajectories through **2040**.

## Key Features
- **Overview Dashboard:** Live KPI cards (Mean PSI, High/Critical Risk Share, 2040 Baseline Forecast, and 2040 SDG 6 Target PSI), regional basin filter pills, and an interactive *What-If SDG 6 Mitigation Intensity* simulator (`1.0%–5.0%/yr`).
- **Composite PSI Scoring Engine (0–100):** Normalizes debris density (`40%`), water turbidity (`35%`), and pH deviation from neutral `7.0` (`25%`) into **Low (`<25`)**, **Moderate (`25–49.9`)**, **High (`50–74.9`)**, and **Critical (`≥75`)** tiers.
- **2040 Pollution Accumulation Trajectory:** Fits an Ordinary Least Squares (OLS) linear regression curve across multi-year observations (`2020–2026`) and compares unmitigated drift against SDG 6 policy abatement curves.
- **Dual-Channel Data Ingestion & ETL Pipeline:** Supports single-record field submissions and batch `.csv` uploads with automated schema validation, duplicate removal, coordinate bounds checking, and column-median null imputation.
- **Comparative Multi-Dimensional Analytics:** Interactive filtering by monitoring basin (*Hindon River - Ghaziabad*, *Yamuna Basin - Noida*, *Ganga Canal - Bulandshahr*, *Surajpur Wetland*), telemetry source (`Crowdsourced` vs. `Govt/Sensor`), risk tier, and year range.

## Team Members
- **Prasukk Jain (`S26CSEU2937`)** — Group Leader & System Architect *(3-tier ETL pipeline, composite PSI formula, 2040 OLS regression model, system architecture & final report)*
- **Pratyush Singh (`S26CSEU2898`)** — Data Engineering, UI & QA Lead *(CSV schema validation, median null imputation, interactive visualizations, threshold alerts & 12-case QA test matrix)*
```[cite: 13, 14, 15, 18, 22, 25]

```
Introducing AquaGuard – Don't just track water quality. Understand your pollution risk.

Water contamination is something we hear about almost every day, especially across rapidly urbanizing basins in Delhi NCR like the Yamuna and Hindon rivers. But do raw debris, turbidity, and pH readings alone tell us how severe the risk is or where pollution is headed by 2040?

With this question in mind, our team worked on AquaGuard (SDG 6 Water & Marine Pollution Analytics System), a web-based decision-support platform that unifies water quality observations and turns raw environmental data into clear, actionable sustainability insights.

Some of the key features of our system are:
🔹 Overview Dashboard with live KPIs (Mean PSI, High/Critical Risk Share, 2040 Baseline Forecast, and 2040 SDG 6 Target PSI)
🔹 Composite Pollution Severity Index (PSI) scoring water bodies from 0–100 across Low, Moderate, High, and Critical tiers
🔹 2040 Pollution Accumulation Trajectory comparing unmitigated OLS regression drift against an interactive SDG 6 mitigation curve
🔹 Dual-Channel Data Portal supporting crowdsourced field observation logs and batch .csv uploads with automated ETL deduplication and median null imputation
🔹 Comparative Multi-Dimensional Analytics across four NCR basins (Hindon River - Ghaziabad, Yamuna Basin - Noida, Ganga Canal - Bulandshahr, and Surajpur Wetland)
🔹 Automated Critical Threshold Alerts with targeted remediation recommendations for high-risk hotspots

The project is built using HTML5, CSS3, JavaScript, and interactive SVG visualizations as part of our Technology and Sustainability (2026CSAE102) coursework.

Our project aligns with three Sustainable Development Goals:
- SDG 6 – Clean Water and Sanitation
- SDG 14 – Life Below Water
- SDG 11 – Sustainable Cities and Communities

Currently, the prototype runs on a curated multi-year dataset (2020–2026) alongside interactive crowdsourced and CSV intake. We hope to improve it further by integrating live sensor/buoy telemetry, expanding geospatial hotspot clustering, and rolling out automated threshold notifications.

Working on this project gave us an opportunity to explore how data analytics and web engineering can be applied to a critical environmental challenge, while learning about ETL pipeline design, regression modeling, testing, and teamwork.

Project Team:
- Prasukk Jain (S26CSEU2937) – Group Leader & System Architect
- Pratyush Singh (S26CSEU2898) – Data Engineering, UI & QA Lead

We would like to thank our faculty mentor, Saurabh Mittal, the School of CSET, Bennett University, and Bennett University for providing us with this learning opportunity.

🌐 Live Project: https://prototype2099.github.io/Aqua-Guard/
💻 GitHub: https://github.com/Prototype2099/Aqua-Guard

Looking forward to learning more and improving AquaGuard in the future!

#AquaGuard #SDG6 #CleanWaterAndSanitation #BennettUniversity #Sustainability #WebDevelopment #WaterPollution #DataAnalytics #Technology #Teamwork
```[cite: 13, 14, 15, 22, 25, 29]
