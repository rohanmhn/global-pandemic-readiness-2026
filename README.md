Global Pandemic Readiness 2026 Forecast
![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-1.x-F7931E?logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-Native%20NaN-189AB4)
![Power BI](https://img.shields.io/badge/Power%20BI-3--Page%20Dashboard-F2C811?logo=powerbi&logoColor=black)
![Tableau](https://img.shields.io/badge/Tableau%20Public-Interactive-E97627?logo=tableau&logoColor=white)
> \*\*MSDA 3999 Capstone Practicum — Clark University (Fall 2026)\*\*  
> \*\*Authors:\*\* Ayush C, Rohan M, and Tejaswini S | \*\*Advisor:\*\* Prof. Khald Aboalayon  
> \*\*Interactive Dashboard:\*\* \[View on Tableau Public](#) \*(https://public.tableau.com/app/profile/rohan.mohan/viz/GlobalPandemicReadiness2026Forecast/GlobalOverview)\*
---
Executive Summary
Five years after COVID-19, global health security tracking still relies heavily on backward-looking checklists. The widely cited Global Health Security (GHS) Index stopped updating in 2021, leaving a critical blind spot in post-pandemic capacity monitoring.
This project builds a leak-free, one-year-ahead machine learning forecasting pipeline (`X\_t → y\_{t+1}`) across 197 WHO States Parties (2021–2026) by unifying annual WHO e-SPAR self-assessments with World Bank WDI economic/demographic indicators and WHO Global Health Observatory (GHO) clinical supply metrics. The pipeline predicts both:
Continuous Readiness Score (0–100): Regression across 26 core IHR sub-indicators (`C.3.2`–`C.12.1`).
WHO Level 5 Ready Status (`> 80`): Binary classification with calibrated probabilities to triage the 40 Borderline Watchlist (70–80) nations for 2026.
---
Architecture Pipeline
```mermaid
flowchart LR
    subgraph S1["1. Multi-Source Data (2021-2025)"]
        direction TB
        A["WHO e-SPAR<br/>26 IHR Sub-Indicators"]
        B["World Bank WDI<br/>GDP, Health Exp, Pop 65+, Density"]
        C["WHO GHO<br/>Doctors, Nurses, Hospital Beds"]
    end

    subgraph S2["2. SQLin Python Relational Staging"]
        direction TB
        D["DDL and Composite Key<br/>ISO-3 + Year"]
        E["Deduplication and LEFT JOINs<br/>985 Rows x 41 Cols"]
        F["KPI and Watchlist Views<br/>LAG Momentum and Tiers"]
        D --> E --> F
    end

    subgraph S3["3. Python Causal ML Pipeline"]
        direction TB
        G["MNAR Audit and YoY Check<br/>r > 0.994 Stability"]
        H["2016-2020 Seed + ffill<br/>8 Pillars and VIF 16.22 to 7.21"]
        I["Chronological Split<br/>2021-23 Train to 2024-25 Test"]
        J["Models: Persistence, Ridge,<br/>RF, XGBoost Native NaN"]
        G --> H --> I --> J
    end

    subgraph S4["4. Interactive BI and Forecast"]
        direction TB
        K["2026 Refit<br/>196 Countries"]
        L["Power BI and Tableau<br/>3-Page Executive Dashboard"]
        K --> L
    end

    S1 --> S2 --> S3 --> S4
    end

    S1 --> S2 --> S3 --> S4
    G --> H
    H --> I
    I --> J
    J --> K
    K --> L
