
# From Obsession to Rediscovery: The Life Cycle of My Music Preferences

## DSA210 – Introduction to Data Science Project
**Şira Nur Eroğlu**

## 1. Motivation

When I discover a song that I particularly enjoy, I often listen to it repeatedly until my interest gradually decreases. However, after a certain period, I sometimes return to songs that I previously stopped listening to.

This observation motivated me to investigate whether intensive listening is associated with a faster decline in interest and whether early listening behavior can predict future music preferences.

## 2. Project Objective

The objective of this project is to analyze the life cycle of my music preferences using my personal Spotify streaming history from 2025 to 2026.

The project focuses on initial listening intensity, listening persistence, and song return behavior.

## 3. Research Questions

- Does intensive listening during the first week lead to shorter listening persistence?
- How does listening persistence differ across initial listening intensity groups?
- Can early listening behavior predict whether I will return to a song?

## 4. Dataset

The dataset was obtained directly from Spotify through its Extended Streaming History feature.

**Observation period:** January 1, 2025 – December 6, 2026.

| Dataset characteristic | Value |
|---|---:|
| Original records | 27,785 |
| Records within the selected period | 27,784 |
| Cleaned music records | 27,737 |
| Valid listening events | 12,997 |
| Unique tracks | 1,532 |
| Eligible tracks for main analysis | 1,452 |

Listening events shorter than 30 seconds were excluded. Duplicate records and invalid entries were removed during preprocessing.

## 5. Methodology

### Data Preprocessing

- Combining Spotify JSON files
- Filtering records by year
- Removing duplicate and invalid records
- Converting timestamps and listening durations
- Selecting relevant variables

### Exploratory Data Analysis

- Most frequently played songs
- Initial listening intensity
- Listening persistence
- Song return distribution
- Comparison of listening intensity groups

### Feature Engineering

The analysis includes the following features:

- First-week play count
- First-week listening duration
- Number of active listening days
- Listening persistence
- Song return status

Only songs with at least 60 days of available observation time were included in the main analysis.

## 6. Hypothesis Testing

![Listening Intensity and Persistence](download.png)

### Listening Intensity and Persistence

![Listening Persistence](persistence.png)

### Listening Frequency Decline

![Listening Decline](decline.png)

### Comparison Across Listening Intensity Groups

| Intensity Group | Number of Songs | Average Persistence (Days) | Median Persistence (Days) | Average Decline (%) | Average Later Plays |
|---|---:|---:|---:|---:|---:|
| Low | 1282 | 9.80 | 0.00 | 87.87 | 1.24 |
| Medium | 127 | 29.29 | 33.00 | 84.67 | 6.71 |
| High | 43 | 40.71 | 44.71 | 88.36 | 15.16 |

![Listening Persistence by Intensity Group](boxplot.png)

Songs with higher initial listening intensity showed longer average listening persistence. The high-intensity group had an average persistence of 40.71 days, compared to 9.80 days in the low-intensity group. This finding contradicts the original hypothesis and suggests a positive association between initial listening intensity and subsequent listening persistence.
**Null Hypothesis (H0):** Initial listening intensity has no negative association with listening persistence.

**Alternative Hypothesis (H1):** Higher initial listening intensity is associated with shorter listening persistence.

Spearman correlation and the Kruskal-Wallis test were used to investigate the relationship.

| Statistical result | Value |
|---|---:|
| Spearman correlation | 0.4418 |
| One-sided p-value for the original hypothesis | 1.0 |
| Exploratory two-sided p-value | 2.02 × 10⁻⁷⁰ |
| Kruskal-Wallis statistic | 224.7143 |
| Kruskal-Wallis p-value | 1.60 × 10⁻⁴⁹ |

The original hypothesis was not supported. Instead, the exploratory analysis revealed a positive association between initial listening intensity and listening persistence.

### Listening Persistence by Intensity Group

| Group | Number of songs | Average persistence |
|---|---:|---:|
| Low (1–3 plays) | 1,282 | 9.80 days |
| Medium (4–10 plays) | 127 | 29.29 days |
| High (11+ plays) | 43 | 40.71 days |

## 7. Machine Learning


### Song Return Distribution

![Song Return Distribution](return_distribution.png)

| Listening Behavior | Number of Songs | Percentage |
|---|---:|---:|
| No Return | 874 | 60.19% |
| Return | 578 | 39.81% |
| Total | 1452 | 100% |

### Training and Testing Dataset

| Dataset | Number of Songs |
|---|---:|
| Training Set | 1161 |
| Testing Set | 291 |

### Classification Report

| Class | Precision | Recall | F1-Score | Support |
|---|---:|---:|---:|---:|
| No Return | 0.68 | 0.90 | 0.78 | 175 |
| Return | 0.71 | 0.36 | 0.48 | 116 |
| Macro Average | 0.70 | 0.63 | 0.63 | 291 |
| Weighted Average | 0.69 | 0.69 | 0.66 | 291 |

### Confusion Matrix

![Confusion Matrix](confusion_matrix.png)

The model correctly classified 200 out of 291 songs in the test dataset. Although the model achieved higher accuracy than the majority-class baseline, its relatively low recall for returning songs indicates that predicting song returns remains challenging.
### Confusion Matrix

![Confusion Matrix](download%20%281%29.png)

A Logistic Regression model was developed to predict song return behavior using early listening features.

The dataset was divided into an 80% training set and a 20% testing set. StandardScaler was applied through a machine learning pipeline.

### Model Performance

| Metric | Result |
|---|---:|
| Accuracy | 68.73% |
| Precision | 71.19% |
| Recall | 36.21% |
| F1-score | 0.48 |
| ROC-AUC | 0.709 |
| Baseline accuracy | 60.14% |

The model outperformed the majority-class baseline by 8.59 percentage points. However, its relatively low recall indicates difficulty in identifying all songs that will be revisited.

## 8. Key Findings

- Higher initial listening intensity was associated with longer listening persistence.
- The original expectation that intensive listening leads to faster loss of interest was not supported.
- Among the 1,452 eligible songs, 578 were classified as returned songs and 874 as non-returned songs.
- Early listening behavior provided useful but limited information for predicting song return behavior.

## 9. Limitations

- The dataset represents a single individual's listening behavior.
- The first recorded listening event may not represent the actual discovery date.
- Listening persistence is an indirect measure of interest.
- External factors such as mood and Spotify recommendations were not included.
- Listening intensity groups have unequal sample sizes.
- The predictive model has relatively low recall.
- Statistical associations do not establish causality.

## 10. Conclusion

Contrary to my initial expectation, frequently played songs tended to remain part of my listening behavior for longer periods.

The machine learning results also suggest that early listening patterns can provide useful information about future listening behavior, although they cannot fully explain individual music preferences.

## 11. Repository Contents

- [Spotify_Analysis.ipynb](Spotify_Analysis.ipynb): Data preprocessing, exploratory analysis, statistical tests, visualizations, and machine learning.
- [spotify_cleaned.csv](spotify_cleaned.csv): Cleaned Spotify listening data.
- [spotify_dataset.csv](spotify_dataset.csv): Processed Spotify dataset.
- README.md: Project overview, methodology, findings, and conclusion.

## 12. Tools and Libraries

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Scikit-learn
- GitHub
