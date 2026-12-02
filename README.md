# Sleeping Long Enough but Still Feeling Tired?
### Phone Use Before Bed, Sleep Length, and Next-Day Tiredness

by Eason (Yixuan) Zhang

---

## Introduction

**How does phone use before bed relate to how long people sleep and whether they feel tired the next day?**

Most studies on screen time and sleep ask people how much they used their phones, and people are not good at estimating their own screen time. I often feel I only picked up my phone for a few minutes after finishing work, and then it's already 1 am. In this project, phone use is measured by the phone's own sensors instead, which gives a more objective picture. I am also interested in a case I see in real life: some people sleep enough hours but still feel tired the next day.

The data comes from the **[UCSD ExtraSensory dataset](http://extrasensory.ucsd.edu/)**. 60 people used their own phones (and some also a smartwatch) for about a week in 2015–2016. Every minute, the app recorded about 20 seconds of sensor data and turned it into summary features. People also labeled what they were doing, such as sleeping, and could optionally report their mood.

- The main data has **377,346 rows**, one row per person per minute, and 278 columns.
- A separate mood file has the same rows with 49 mood columns. Only 37 of the 60 people ever reported a mood.
- Whether a person used an iPhone or an Android phone comes from the file lists provided with the dataset.

Most of the 278 columns are sensor features, grouped by which sensor they come from:

<iframe src="assets/eda-column-name-distribution.html" width="100%" height="450" frameborder="0"></iframe>

The columns used in this project:

| Column | Description |
|---|---|
| `uuid` | Anonymized user ID |
| `timestamp` | Start time of the minute, in Unix time (seconds) |
| `label:SLEEPING` | 1 = sleeping, 0 = not sleeping, missing = not labeled |
| `raw_acc:magnitude_stats:std` | Standard deviation of the phone's acceleration in that minute. It is larger when the phone is held or moved, so it is used as the measure of phone use |
| `lf_measurements:screen_brightness` | Screen brightness (only recorded on iPhones) |
| `TIRED` (mood file) | 1 if the person reported feeling tired in that minute, 0 if they reported other moods, missing if no mood was reported |

---

## Data Cleaning and Exploratory Data Analysis

*Coming soon.*

## Assessment of Missingness

*Coming soon.*

## Hypothesis Testing

*Coming soon.*

## Framing a Prediction Problem

*Coming soon.*

## Baseline Model

*Coming soon.*

## Final Model

*Coming soon.*

## Fairness Analysis

*Coming soon.*




The project was last updated 26/12/02