# Wales: Urban Infrastructure Optimization Engine

### 1. The "So What?" (Project Mandate)
Urban development often suffers from "Build it and they will come" fallacies. This project implements a **Demographic Feasibility Engine** that analyzes census microdata to rank infrastructure projects based on immediate ROI and long-term sustainability (SDG 11).

**Core Objective:** Resolve the "Commuter vs. Resident" resource conflict. The system evaluates whether to prioritize a **Train Station** (Economic connectivity) or **New Schools** (Social sustainability) based on quantified population vectors.

### 2. Methodological Rigor
* **Quantified Trade-off Analysis:** The pipeline does not just "suggest" options; it calculates the net impact.
    * *Example:* The recommendation for a Train Station is validated by a calculated **25-30% reduction in road congestion** (benchmarked against TfL data), serving 1,918 daily commuters.
* **Statistical Validation:** * **Chi-Square Tests:** Used to determine if religious building requests were driven by specific denominational needs or general population growth (p < 0.001).
    * **Dependency Ratio:** Calculated at **0.54**, explicitly deprioritizing immediate elderly care investment in favor of youth infrastructure.
* **Scale Note:** Current validation uses a pilot sample (N ≈ 8,000). For municipal deployment, the backend logic scales to support multi-ward integration.

### 2.1 Data Integrity Assurance (Test Suite)
To prevent "Garbage In, Garbage Out," we implemented a dedicated **Integrity Validation Pipeline** (`Data_Integrity_TestSuite.ipynb`) prior to analysis:
* **Hypothesis Testing:** Conducted Chi-Square tests to verify that missing values in the "Infirmity" column were structural (random) rather than correlated with "Occupation" (p=0.9145), justifying the decision to treat them as separate categories rather than dropping rows.
* **Cleaning Verification:** Automated "Before vs. After" visualizations ensure outlier removal did not distort the underlying population age variance.

### 3. Key Findings & Metrics
The engine output the following strategic ranking:
1.  **Primary Investment:** High-Speed Rail Terminal.
    * *Metric:* Captures **22.4%** of the population (Commuters) + **24.1%** (Students).
    * *Impact:* Maximizes economic throughput while reducing carbon footprint.
2.  **Secondary Investment:** School Expansion.
    * *Metric:* Projected shortage of **500 places** within 5 years based on the Age 0-5 growth index.
    * *Status:* Critical, but secondary to the economic enabler (Rail).

### 4. Tech Stack
* **Analysis:** Python 3.9+, Pandas, SciPy (Chi-Square).
* **Visualization:** Seaborn (Distribution Density), Matplotlib.
* **Output:** Automated `options_comparison_table.csv` generation for policy makers.

### 5. Quick Start
1.  **Install Dependencies:**
    ```bash
    pip install pandas numpy matplotlib seaborn scipy
    ```
2.  **Run Simulation:**
    Execute the notebook to generate the **Trade-off Matrix** and visualizations.
    ```bash
    jupyter notebook Wales_Urban_Planning_Engine.ipynb
    ```

### 6. Repository Structure