# From Discovery to Obsession: The Life Cycle of My Favorite Songs

## DSA210 – Introduction to Data Science Project

### 1. Motivation

Music is an important part of my daily life. When I discover a song that I particularly enjoy, I often listen to it repeatedly until my interest gradually decreases. However, some songs remain among my favorites for a long time, while others lose their appeal relatively quickly.

This observation motivated me to investigate my personal music listening habits and understand how my interest in individual songs changes over time.

### 2. Project Objective

The objective of this project is to analyze the life cycle of songs using my personal Spotify listening history.

The project aims to identify patterns in music consumption, from initial discovery and intensive listening to declining interest and potential rediscovery. It also investigates whether listening frequency, listening duration, and early listening behavior are associated with the longevity of my music preferences.

### 3. Research Questions

- How long does a song remain among my frequently listened-to songs?
- How many days does it take for a newly discovered song to reach its peak listening frequency?
- Is intensive listening associated with a shorter listening lifespan?
- Can early listening behavior indicate whether a song will remain a long-term favorite?
- How frequently do I rediscover songs after long periods of inactivity?
- Do my repetitive listening habits differ between weekdays and weekends?

### 4. Dataset

The primary dataset will consist of my personal Spotify streaming history, requested directly from Spotify.

The expected variables include:

- Listening date and time
- Track name
- Artist name
- Listening duration in milliseconds

Additional variables will be included if available in the extended streaming history.

Derived variables will include:

- Total play count
- First recorded listening date
- Last recorded listening date
- Observed listening lifespan
- Peak listening day
- Early listening frequency
- Average listening duration
- Rediscovery frequency

### 5. Hypotheses

**Hypothesis 1: Listening Intensity and Song Longevity**

- H0: Early listening intensity is not associated with a song's observed listening lifespan.
- H1: Higher early listening intensity is associated with a shorter observed listening lifespan.

**Hypothesis 2: Early Listening Behavior**

- H0: Early listening frequency is not associated with future listening frequency.
- H1: Higher early listening frequency is associated with higher future listening frequency.

**Hypothesis 3: Weekday and Weekend Listening Behavior**

- H0: There is no significant difference in repetitive listening behavior between weekdays and weekends.
- H1: There is a significant difference in repetitive listening behavior between weekdays and weekends.

### 6. Methodology

The project will consist of the following stages:

1. Data Collection
2. Data Cleaning and Preprocessing
3. Feature Engineering
4. Exploratory Data Analysis
5. Hypothesis Testing
6. Data Visualization
7. Interpretation of Results

Python libraries such as Pandas, NumPy, Matplotlib, Seaborn, and SciPy will be used throughout the analysis.

### 7. Expected Outcomes

This project is expected to provide insights into my music listening behavior, particularly the relationship between repeated exposure and sustained interest in individual songs.

The analysis may reveal different listening patterns, including short-term obsessions, long-term favorites, and rediscovered songs.

### 8. Project Status

- [x] Project topic selection
- [x] Research question development
- [x] Spotify data request
- [ ] Data collection completed
- [ ] Data cleaning
- [ ] Exploratory data analysis
- [ ] Hypothesis testing
- [ ] Final results and presentation

The project is currently in the initial development stage, awaiting the requested Spotify listening history.
