🌱 Sowing Success: Predictive Crop Selection Using Machine Learning
A Multi‑Class Classification Project for Optimizing Agricultural Yield

📘 Project Overview
Selecting the right crop for a field is one of the most important decisions a farmer makes each planting season. Soil characteristics—such as nitrogen, phosphorous, potassium, and pH levels—play a vital role in determining how well a crop will grow. However, measuring these elements can be costly and time‑consuming, forcing farmers to prioritize their testing efforts.
This project, Sowing Success, explores how machine learning can help farmers choose the best crop for their fields using minimal but essential soil data. By building predictive models, we aim to classify which crop will yield the best results based on soil nutrient levels and pH.

🎯 Objectives

Build multi‑class classification models to predict the optimal crop based on soil chemistry.
Analyze and identify the single most important soil feature that influences crop prediction.
Provide farmers with a data‑driven decision tool that improves crop selection efficiency.


📂 Dataset Description
The project uses a CSV file: soil_measures.csv
Each row represents soil measurements from a particular field:

FeatureDescriptionNNitrogen content ratio in the soilPPhosphorous content ratio in the soilKPotassium content ratio in the soilpHAcidity/alkalinity of the soilcropTarget variable — the optimal crop for that soil

⚙️ Approach


Data Loading & Exploration

Inspect distribution of nutrients and soil acidity
Check class balance for different crops



Preprocessing

Handle missing values
Normalize/scale features as required
Encode categorical target variable



Model Development

Train multiple multi‑class classification models (e.g., Random Forest, XGBoost, Logistic Regression, SVM)
Compare performance using:

Accuracy
Precision
Recall
F1‑Score





Feature Importance Analysis

Compute global feature importance
Identify the single most influential soil metric for crop prediction



Recommendations for Farmers

Summaries on which soil measurements provide the strongest predictive value




📊 Expected Outcomes

A trained machine learning model capable of predicting the best crop for a given soil profile
Identification of the most critical soil feature affecting crop selection
Insight into how soil chemistry impacts agricultural planning
A scalable foundation for real‑world decision‑support tools in agriculture
