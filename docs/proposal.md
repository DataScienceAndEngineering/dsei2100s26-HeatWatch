# Heat Watch Proposal

## 1. Problem Statement

* **What problem are you solving?** New York City’s aging building stock is a major driver of both carbon emissions and public health crises during extreme heat. The Mayor’s Office of Climate and Environmental Justice (MOCEJ) and the Department of Health and Mental Hygiene (DOHMH) need a way to identify “Thermal Leaks” - buildings that are structurally incapable of maintaining safe indoor temperatures. Currently, the city relies on reactionary measures like 311 complaints or heat-related hospitalizations, but there is no current predictive model to proactively identify and mitigate these risks.
* **Who benefits from a solution?** New York City residents, particularly those in vulnerable communities, such as the elderly and low-income households who are disproportionately affected by extreme heat events. Additionally, city agencies like MOCEJ and DOHMH would benefit from having a proactive tool to identify and address thermal leaks, ultimately improving public health outcomes and reducing carbon emissions. Urban planners and policymakers could use the insights from this model to prioritize building retrofits, cooling assistance, and emergency wellness checks.
* **What makes this a good machine learning problem?** Machine learning is necessary because a building’s thermal performance relies on complex, non-linear interactions. Factors like “Year Built”, “Gross Floor Area,” “Property Type”, "Direct GHG Emissions", interact in ways that simple linear models or lookup tables cannot capture. A classification approach can successfully map these structural combinations to energy efficiency outliers, providing a scalable risk-assessment tool for urban planners.

---

## 2. Data Description

* **Dataset name and URL:** NYC Building Energy and Water Data Disclosure (Local Law 84). URL: https://data.cityofnewyork.us/Environment/NYC-Building-Energy-and-Water-Data-Disclosure-for-/5zyy-y8am
* **Size:** 103,259 rows and 265 columns (took 4min and 22s to load in the data) 208.1 MB
* **Format:** CSV, XLSX
* **License:** Public Domain
* **Preliminary Statistics:**
  * **Structural Integrity:** Identification features (BIN/BBL), building age (Year Built), and size (Gross Floor Area) are nearly 100% complete. These serve as the "anchor" features for our model.
  * **Gaps in Energy Scores:** Key performance Energy metrics, such as the ENERGY STAR Score and Energy Use Intensity (EUI), are missing in 20% to 50% of the rows.
* **Addressing Legal Eligibility & Reporting Gaps:**
  * **Legal Eligibility Issues:** Many buildings lack an ENERGY STAR Score because they are legally ineligible for one based on their property type (e.g., mixed-use or small residential), not because of a failure to report.
  * **Manual Reporting Errors:** Human error during the LL84 submission process results in "Not Available" string placeholders instead of numerical values, particularly in older or poorly managed properties.
* **Risks of Data Deletion (Selection Bias):**
  Simply deleting rows with missing performance data would result in Selection Bias. Older, "pre-war" buildings—which are most likely to be "Heat-Traps"—often have the poorest documentation. Removing them would bias the model toward modern, well-managed buildings, leaving the most vulnerable populations invisible.
* **Data Mitigation Strategies:**
  * **Standardization:** All string placeholders like "Not Available" or "Complied" will be converted to numerical NaN values.
  * **Distribution Analysis:** We will analyze the distribution of missing values to determine if they are "Missing at Random" or correlated with specific building ages or boroughs.
  * **KNN Imputation:** We can utilize K-Nearest Neighbors (KNN) to fill gaps. This algorithm identifies "neighbor" buildings with similar structural "DNA" (age, size, borough) to provide a statistically accurate estimate for missing metrics.
* **Train/val/test split strategy:** We will use a stratified 70/15/15 train/validation/test split. Stratification is crucial to ensure our minority class (buildings labeled as Heat-Traps) is proportionally represented across all splits.

---

## 3. Prior Work

* **Academic Paper 1:** Ergan & Quan (2026, NYU Tandon). Their "Predicting the Peak" study used physics-informed ML on NYC data to identify buildings that spike in energy use during heatwaves, validating our focus on energy outliers as a proxy for heat risk. (https://engineering.nyu.edu/news/predicting-peak-new-ai-model-prepares-nycs-power-grid-warmer-future)
* **Academic Paper 2:** Hoque et al. (2025, Drexel University). This study proved that ML models can reach 88% accuracy in predicting building energy needs using key structural features like size, floors, and age. (https://www.mdpi.com/2075-5309/14/12/3866)
* **GitHub Repository:** mdh266/NYCBuildingEnergyUse. This repository provides a proven Python pipeline for cleaning LL84 data, specifically utilizing K-Nearest Neighbors (KNN) imputation to handle missing municipal building characteristics. (GitHub - mdh266/NYCBuildingEnergyUse: Creating Regression Models Of...)

---

## 4. Proposed Approach

### The "Target" Features (Y): 
* **site_eui_k_btu_ft:** Site EUI in kBtu/ft²/year. This is your primary outcome. It measures energy consumed at the building. 
* **Weather_normalized_source_eui_k_btu_ft:** Weather-normalized Source EUI. Corrects for weather. 
* **Energy_star_score:** 1–100 percentile rank against nationally similar buildings; missing for many property types.
* **Total_ghg_emissions_metric_tons_co2e:** GHG (greenhouse gas) intensity derived from fuel mix.

### Target Engineering
It is up to us to define what is considered a “high-leak” building. We can take both a supervised and un-supervised approach to engineer this target. 

### Model Comparisons
* **Baseline Approach:** Logistic Regression with arbitrary feature threshold
  * A fixed percentile threshold is applied to `site_eui_k_btu_ft` within peer cohorts defined by `primary_property_type_self_selected` and construction era. Buildings exceeding the 75th percentile EUI within their cohort are labeled Heat Trap = 1.
  * **Cohort-stratification:** Thresholds reflect relative inefficiency among structurally similar peers, not absolute energy use. For example, a hospital will use a lot more energy than a multi-family home. However, if the threshold is applied globally, it will flag all high-energy sites as a “heat trap”, hence why cohort-stratification is essential. 
  * **Cons:** the cutoff is human-defined and arbitrary, and `site_eui_k_btu_ft` cannot appear in X without introducing label leakage.
* **ML Approach 1:** Unsupervised target engineering followed by Random Forest
  * Isolation Forest is trained on the full feature space (includes energy usage, structural features, and oil type) and assigns each building a continuous anomaly score based on how difficult it is to isolate from structural peers. Buildings in the top anomaly decile (or another threshold) are labeled Heat Trap = 1, with the boundary emerging from data rather than a human-defined rule.
  * Train a random forest classifier to predict which buildings based on their structural features and oil type and NOT energy consumption (EUI) to classify buildings as energy inefficient, which is analogous to “heat-traps”. 
  * **Two main risks to this approach:** 1. **Circular reasoning:** Isolation Forest must be fitted exclusively on training folds during cross-validation — never on the full dataset prior to splitting.
    2. **No clear form of validation:** The only form of validation is with an external dataset (ie 311 complaints, hospitalizations) since the labels are determined from the data itself, not an external classification. 
* **ML Approach 2:** Unsupervised target engineering followed by XGBoost Classifier
  * Isolation Forest is trained on the full feature space (includes energy usage, structural features, and oil type) and assigns each building a continuous anomaly score based on how difficult it is to isolate from structural peers. Buildings in the top anomaly decile (or another threshold) are labeled Heat Trap = 1, with the boundary emerging from data rather than a human-defined rule.
  * Train a XGBoost Classifier to predict which buildings based on their structural features and oil type and NOT energy consumption (EUI) to classify buildings as energy inefficient, which is analogous to “heat-traps”. 
  * **Difference:** Differs from the previous approach, not by feature engineering, but by algorithm family. Prior works have had success with both random forest and XGBoost Classifier.

---

## 5. Evaluation and Interpretability Plan

### Evaluation Metrics
* **Metrics:** We will use Accuracy, F1, ROC-AUC, and Recall across five folds. We chose these because we are dealing with a binary classification task with class imbalance — Heat Trap buildings are a minority — making Recall and F1 more informative than Accuracy alone.
* **Success Criteria:** The model is "working" if it achieves a ROC-AUC ≥ 0.80 and a Recall ≥ 0.75 on the held-out test set, meaning it correctly identifies at least three out of four true Heat Trap buildings. It is failing if ROC-AUC falls below 0.65, or if SHAP analysis reveals that the model is driven by features with no justification — indicating it has learned noise rather than thermal risk signals.
* **Ablation/Sensitivity Studies:** We will test (1) with and without fuel mix features to isolate their marginal contribution to anomaly prediction, (2) different construction era encodings (continuous year_built vs. binned Pre-War / Post-War / Modern), and (3) varying the Isolation Forest contamination parameter (0.05, 0.10, 0.15) to assess label sensitivity.

### Interpretability
* **Method:** We will apply SHAP (SHapley Additive Explanations) to the Phase 2 Random Forest / XGBoost classifier to produce both global feature importance rankings and per-building explanation plots.
* **Audience:** This will help MOCEJ planners and DOHMH policy staff understand why a specific building was flagged — for example, confirming that a pre-war, oil-burning multifamily building in the Bronx received a high Heat Trap probability due to its construction era and fuel dependency, not an artifact of model noise.

---

## 6. Team Roles

* **Angel (Data & Infrastructure):** Repo setup, `.gitignore`, `requirements.txt`, data pipeline.
* **Aida (Experimentation):** Model training, tuning, and logging.
* **Noushin (Documentation & Analysis):** Written report, visualizations, wiki, meeting notes.
* **Angel (Project Coordination):** Issue tracking, project board, timeline.

---

## 7. Timeline

* **Mar 17 — Proposal submitted**
  * LL84 dataset downloaded from NYC Open Data portal.
  * Data loading and initial inspection complete: column inventory, data types, and submission volume confirmed.
* **Mar 24 — M07 Ensemble Learning:** Baseline implemented and evaluated
  * Supervised threshold baseline constructed: 75th percentile EUI within property type cohorts assigns Heat Trap labels.
  * Logistic Regression and Decision Tree baselines trained on structural + fuel features (no raw EUI in X).
  * Baseline ROC-AUC and F1 recorded as performance floor for all subsequent models.
* **Mar 31 — M10 Regression:** EDA complete
  * EDA complete: distributions of `site_eui_k_btu_ft`, `year_built`, `primary_property_type_self_selected`, and fuel mix variables inspected; missing value audit and outlier flagging (EUI < 5 or > 1000) complete; class imbalance quantified.
  * Phase 1 Isolation Forest fitted per fold; Heat Trap labels generated inside k-fold loop.
  * Pipeline architecture finalized; label leakage audit complete.
* **Apr 7 — Spring Recess:** ML Approach 1 — Random Forest trained and tuned
  * Phase 2 Random Forest trained on structural + fuel features only.
  * Hyperparameter tuning via grid search: `n_estimators`, `max_depth`, `min_samples_split`.
  * 5-fold CV metrics recorded: ROC-AUC, F1, Recall.
  * Results compared against baseline performance floor.
* **Apr 14 — M09 Data Mining:** ML Approach 2 — Gradient Boosting trained and tuned
  * XGBoost trained on same feature matrix and Isolation Forest labels as Random Forest.
  * Hyperparameter tuning: `learning_rate`, `max_depth`, `n_estimators`, `subsample`.
  * Head-to-head comparison with Random Forest across all CV metrics.
  * Best model selected for interpretability and ablation phases.
* **Apr 21 — No class (Conversion Day):** Ablation studies and sensitivity analysis
  * Fuel mix features removed to quantify their marginal contribution to ROC-AUC.
  * Construction era tested as continuous `year_built` vs. binned Pre-War / Post-War / Modern.
  * Isolation Forest contamination parameter varied (0.05, 0.10, 0.15) to assess label sensitivity.
  * Results documented as a comparison table for the final report.
* **Apr 28 — M11 Clustering:** Error analysis, interpretability, and ethics audit
  * SHAP global feature importance rankings and per-building explanation plots generated for best model.
  * False negative audit: which Heat Trap buildings is the model missing, and why?
  * Ethics audit: are flagged buildings disproportionately concentrated in lower-income boroughs due to structural bias in the data rather than genuine thermal risk?
  * MOCEJ and DOHMH stakeholder framing drafted.
* **May 5 — M12 Neural Networks:** Draft report and visualizations complete
  * Full draft written: problem framing, data, pipeline, results, interpretability, ethics.
  * All figures finalized: pipeline diagram, SHAP plots, ROC curves, borough-level risk maps.
  * Optional: MLP trained as a neural network comparison point if time permits.
* **May 12 — M13 Deep Learning:** Final report polished; presentation prepared
  * Revisions complete based on draft feedback.
  * Slide deck finalized: problem → data → pipeline → results → SHAP → policy implications.
  * Presentation rehearsed; speaking roles assigned.
* **May 19 — Final presentations**
  * Live presentation delivered.
  * Final report submitted.

---

## 8. Risk Register

* **Risk 1:** Large dataset size causing memory bottleneck. The LL84 dataset is over 200MB with 265 columns, taking ~4.5 minutes to load into memory, which could crash standard local machines during cross-validation.
  * **Severity:** Low.
  * **Mitigation:** We will designate model training to a teammate’s high-performance machine (32GB DDR5 RAM). For initial code development and pipeline testing, we will use a stratified 10% sample of the data.
* **Risk 2:** Data sparsity leading to noisy imputation. Key metrics have 20–50% missing values, and poor imputation could distort the structural profiles of the buildings.
  * **Severity:** Medium.
  * **Mitigation:** Drop features with over 60% missingness. For the rest, utilize KNN imputation relying on complete "anchor" features (Year Built, Gross Floor Area, Borough).
* **Risk 3:** Label leakage during unsupervised target generation.
  * **Severity:** High.
  * **Mitigation:** Strictly fit the Isolation Forest only on the training folds inside the cross-validation loop to prevent the anomaly detection algorithm from seeing validation data.

---

## 9. Ethics Audit Plan

* **Concern 1: Representational Bias in Training Data**
  * **Risk:** Older, poorly managed "pre-war" buildings—often housing lower-income populations—have the most reporting gaps. Dropping these rows would bias the model toward modern, affluent buildings, under-predicting heat risks for the most vulnerable communities.
  * **Severity:** High.
  * **Mitigation:** We will use rigorous imputation to retain these properties and conduct a geographic error analysis to ensure our model's false-negative rate is not disproportionately higher in lower-income boroughs (e.g., the Bronx vs. Manhattan).
* **Concern 2: Potential for Misuse and Displacement**
  * **Risk:** If policymakers use the model's "Heat Trap" flags punitively, landlords may face heavy fines and subsequently pass the costs of structural retrofits onto tenants, accelerating displacement.
  * **Severity:** Medium.
  * **Mitigation:** We will explicitly frame the model in our stakeholder documentation as a tool for prioritizing assistance (e.g., emergency wellness checks, cooling subsidies) rather than a mechanism for municipal penalties.