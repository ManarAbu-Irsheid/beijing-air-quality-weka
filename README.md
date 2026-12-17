# Beijing Air Quality: Predicting Hidden Air Pollution Using Classification Models

A Data Mining course project that classifies hourly PM2.5 pollution in Beijing as **Low** or **High** using only weather, time, and station information. The goal is to detect "hidden pollution", meaning high-pollution hours that occur even when the weather looks ordinary. All modeling is done in **WEKA**.

## Team

| # | Member | Role |
|---|--------|------|
| 1 | Noha AlSdifat | Data merging and cleaning |
| 2 | Manar Abu Irsheid | Feature engineering (class labeling) |
| 3 | Taj Yacoub | Exploratory data analysis |
| 4 | Njoud Masalha | Modeling and evaluation |
| 5 | Dana Alhajeid | Report and presentation |

## Dataset

- **Source:** Beijing Multi-Site Air Quality Data (Kaggle)
- **Stations used:** Aotizhongxin, Changping, Dingling, Wanshouxigong (4 of 12)
- **Period:** March 2013 to February 2017, hourly readings
- **Size after cleaning:** 140,256 rows, no missing values

## Methodology

1. **Cleaning:** merged the station files, removed rows with missing PM2.5, and dropped unused columns (No, PM10, SO2, NO2, CO, O3).
2. **Feature engineering:**
   - Removed the `datetime` column (redundant with year, month, day, hour).
   - Converted PM2.5 into a two-class target `PM25_Level` with a threshold of **75 µg/m³** (China Grade II air quality standard):
     - `Low`: PM2.5 <= 75
     - `High`: PM2.5 > 75
   - Removed the original PM2.5 column to prevent **data leakage**.
3. **Class balance:** Low = 89,468 (63.8%), High = 50,788 (36.2%). This is acceptable, so no resampling was applied.
4. **Exploration:** WEKA Visualize and Select Attributes to find the weather and time conditions that drive high pollution.
5. **Modeling:** J48 (Decision Tree) and Random Forest, evaluated with 10-fold cross-validation (Naive Bayes optional for comparison).

## Final Features

| Type | Attributes |
|------|-----------|
| Time | year, month, day, hour |
| Weather | TEMP, PRES, DEWP, RAIN, wd, WSPM |
| Location | station |
| **Target** | **PM25_Level** (Low / High) |

## Results

> To be completed by Members 3 and 4.

| Model | Accuracy | Precision | Recall | F1-Score |
|-------|----------|-----------|--------|----------|
| J48 | | | | |
| Random Forest | | | | |
| Naive Bayes (optional) | | | | |

Because the classes are not perfectly balanced, Recall and F1 for the **High** class are reported alongside overall accuracy.

## Key Findings

> To be completed by Member 3 (hidden pollution conditions) and Member 4 (decision tree rules).

## Repository Structure

```
.
├── data/
│   └── air_quality_final.arff
├── screenshots/
├── report/
├── presentation/
└── README.md
```

## How to Reproduce

1. Install [WEKA](https://waikato.github.io/weka-wiki/downloading_weka/) (version 3.8.x).
2. Open WEKA, choose **Explorer**, then **Open file...** and load `data/air_quality_final.arff` (set Files of Type to ARFF).
3. Go to the **Classify** tab, select `PM25_Level` as the class, pick J48 or RandomForest, and choose **Cross-validation, 10 folds**.
4. Click **Start**.

## Tools

WEKA 3.8, Kaggle dataset
