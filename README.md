# Cinema Audience Forecasting Project

## 📌 Project Overview
This project focuses on predicting the **daily audience count** for cinema theaters using historical booking data, theater characteristics, and temporal patterns. By accurately forecasting how many people will visit each theater on future dates, cinema management can optimize **resource planning**, including staff scheduling, food inventory management, and show timing allocation.

## 🎯 Problem Statement
Cinema theaters face challenges in predicting daily footfall, which leads to inefficient resource allocation. This project treats the challenge as a **time-series forecasting** and **regression problem**, where the target variable is `audience_count`.

## 📊 Data Sources
The project utilizes eight different datasets to build a comprehensive prediction model:
*   **Target Data:** `booknow_visits.csv` containing historical audience counts.
*   **Theater Characteristics:** `booknow_theaters.csv` and `cinepos_theaters.csv` (location, type, area).
*   **Booking Indicators:** `booknow_booking.csv` and `cinepos_booking.csv` (online and offline transaction data).
*   **Temporal Data:** `date_info.csv` for day-of-week mapping.
*   **Mapping:** `movie_theater_id_relation.csv` to merge disparate booking systems.

## 🔍 Key Insights from Exploratory Data Analysis (EDA)
EDA was used to justify all subsequent feature engineering decisions:
*   **The Weekend Effect:** Attendance on Saturdays and Sundays is approximately **25% higher** than on weekdays.
*   **Distribution:** Audience counts are **right-skewed**, with most theaters seeing 20–80 daily visitors.
*   **Temporal Dominance:** Day-of-week patterns are significantly stronger predictors than monthly or seasonal patterns.
*   **Recency:** Correlation analysis revealed that a **7-day lag** (`audience_lag_7d`) is the strongest predictor (0.73 correlation).
*   **Outlier Strategy:** High audience counts (up to 200+) were identified as **legitimate peak days** (holidays/special shows); keeping these improved model performance compared to removing them.

## ⚙️ Technical Workflow

### 1. Data Preprocessing
*   **Missing Values:** Filled coordinates with **median values** and missing bookings with **0**.
*   **Encoding:** Used **Label Encoding** for categorical features like theater type and area, as tree-based models handle these well.
*   **Data Merging:** Performed left joins to ensure all target data from the primary visits dataset was preserved.

### 2. Feature Engineering
We created 27 features to capture complex audience behaviors:
*   **Temporal Features:** `is_weekend`, `day_of_week_num`, and **cyclical encodings** (sine/cosine) for months and days.
*   **Lag & Rolling Windows:** `audience_lag_7d` and 7-day/30-day rolling means/standard deviations to capture recent trends.
*   **Theater Aggregates:** Baseline popularity measures like `theater_avg` and interactions like `theater_dow_avg`.

### 3. Model Selection & Training
Six models were tested using an **80-20 time-series split** (ensuring no data leakage by using past data to predict the future):
*   **Tested Models:** Decision Tree, Random Forest, Gradient Boosting, **XGBoost**, LightGBM, and KNN.
*   **Winner:** **XGBoost** provided the best balance between performance and generalization.
*   **Hyperparameter Tuning:** Optimized using `RandomizedSearchCV` with 4-fold cross-validation.

## 📈 Final Results
The final XGBoost model achieved significant predictive accuracy:

| Metric | Value |
| :--- | :--- |
| **R² Score** | **0.87** (Explains 87% of variance) |
| **RMSE** | **8.5** (Average error of ~8-9 people) |
| **MAE** | **6.2** (Average absolute difference) |

### Advanced Prediction Strategy
To further enhance the model, we implemented a **weighted ensemble blending** strategy:
1.  **Day-of-Week Patterns:** 25%–45% weight (depending on data confidence).
2.  **Recent 7-Day Trend:** 30% weight.
3.  **Recent 30-Day Trend:** 15% weight.
4.  **Theater Baseline:** 10% weight.
5.  **Correction Factor:** Applied a **1.02 multiplier** to final predictions to correct a systematic 2% under-prediction bias identified during residual analysis.

## 💡 Business Impact
*   **Cost Reduction:** Potential to reduce staff costs by **15%** through optimized scheduling.
*   **Waste Management:** Better inventory ordering for food and beverages.
*   **Strategic Planning:** Identification of top-performing theaters for priority upgrades and expansion.
