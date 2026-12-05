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

### Loading the data

Read every user's file, keep only the columns needed, and add `uuid` from the file name.

### Turning minutes into nights

Since the question I investigate is about nights, the minute-level data is turned into a table with **one row per night**. To do this, I performed the following steps:

1. Keep only minutes that have a sleep label (for unlabeled minutes I cannot tell whether the person was asleep, so I exclude them from analysis; this also means sleep is based on what users reported).
2. For each labeled minute, look at the next labeled minute of the same user. A **sleep start row** is the last awake minute before falling asleep (this minute is 0, the next is 1). A **sleep end row** is the last sleeping minute (this minute is 1, the next is 0). The interval between each start–end pair is one sleep session.
3. Sleep length = from the first sleeping minute to the first awake minute after it. For example, if a user's labeled minutes are 11:58 pm (awake), 11:59 pm (asleep), ..., 7:29 am (asleep), 7:30 am (awake), then 11:58 pm is the start row, 7:29 am is the end row, and the sleep length is from 11:59 pm to 7:30 am = 7.5 hours.

Looking at the data, I realized some sessions are not real nights. There are naps (short duration), nights split into multiple sessions by a few awake minutes, and sessions that span days (the user stopped labeling). So I decided to keep sessions as real nights only if **the session lasts 3 to 14 hours** and **it starts between 8 pm and 4 am**. This leaves 215 nights.

**An assumption is made that a night still counts even if the phone recorded little data during it:**

On 55 of the 215 nights, less than half of the minutes were recorded. On these nights the phone recorded only a few minutes after the user labeled "sleeping", leaving a long interval with no labels and then directly an "awake" label in the morning. The minutes in between mostly don't even appear in the original data (and a few minutes appear but have no sleep label). My guesses for why include:
- the phone was locked for hours and the operating system paused the app in the background,
- the phone ran out of battery or was turned off for the night,
- the user closed the app before sleeping.

I still keep these nights because the user labeled "sleeping" right before the gap and "awake" right after it, and their start and wake times look like normal nights (e.g., 11 pm to 7:30 am). Missing rows in the middle mean the phone was not recording, but it doesn't mean that the person was awake. Also, the 3–14 hour and 8 pm–4 am conditions remove the most extreme cases.

### Adding phone use before bed, tiredness, and other columns

Columns added:
- `phone_use`: mean of `raw_acc:magnitude_stats:std` over the hour before sleep (within the time range `start − 60 min` to `start`)
- `brightness`: mean screen brightness over the same hour (for iPhone users only, since only iPhones have this feature recorded)
- `tired`: 1 if `TIRED` == 1 was reported at least once within 4 hours after waking, 0 if moods were reported in that window but never tired, NaN if there was no mood report
- `bedtime`: hours after 6 pm when sleep starts (an 11 pm bedtime is 5, a 1 am bedtime is 7), so midnight is not a jump from 23 to 0
- `weekend_night`: whether the evening is a Friday or Saturday (this may affect whether the sleep is interrupted by morning commitments, e.g., morning class)
- `phone_type`: iPhone or Android

The first rows of the cleaned DataFrame (one row per night; `uuid` shortened, `start_ts` and `wake_ts` in Unix time):

| uuid      |   start_ts |    wake_ts |   sleep_hours |   phone_use |   brightness |   tired |   bedtime | weekend_night   | phone_type   |
|:----------|-----------:|-----------:|--------------:|------------:|-------------:|--------:|----------:|:----------------|:-------------|
| 00EABED2… | 1444111655 | 1444141957 |          8.42 |      0.0013 |        0.182 |     nan |      5.12 | weekday         | iPhone       |
| 00EABED2… | 1444282657 | 1444312892 |          8.4  |    nan      |      nan     |     nan |      4.62 | weekday         | iPhone       |
| 00EABED2… | 1444374001 | 1444401181 |          7.55 |      0.0013 |        0     |     nan |      6    | weekday         | iPhone       |
| 098A72A5… | 1438750089 | 1438785669 |          9.88 |      0.0546 |        0.419 |     nan |      3.8  | weekday         | iPhone       |
| 098A72A5… | 1438842626 | 1438875686 |          9.18 |      0.0112 |        0.429 |     nan |      5.5  | weekday         | iPhone       |

### Univariate analysis

<iframe src="assets/sleep-length-hist.html" width="100%" height="450" frameborder="0"></iframe>

From the histogram above, it can be observed that sleep length is roughly bell-shaped with center at around 8 hours (median = 8.13). Most nights are between 7.2 and 9.3 hours.

<iframe src="assets/phone-use-hist.html" width="100%" height="450" frameborder="0"></iframe>

I'm also interested in the distribution of phone acceleration magnitude. After plotting the histogram, it can be observed that phone use before bed has a long right tail. On most nights the phone barely moves in the hour before sleep, and on a few nights it moves a lot (up to about 0.35). Because almost all nights are squeezed into the first few bars, this plot doesn't show much information about the differences between most nights. Therefore, I decided to plot a histogram with all data logged (which spreads out the small values, so the differences between most nights become visible).

Note that mean std of acceleration magnitude only measures how much the phone moves, not screen time (so it's possible that a phone held still while watching a video would also have a low value).

<iframe src="assets/phone-use-hist-log10.html" width="100%" height="450" frameborder="0"></iframe>

It can be observed that after taking log10, the distribution is approximately symmetric and bell-shaped. On the x-axis, −3 means 0.001, −2 means 0.01 and −1 means 0.1. The middle half of nights falls between about 0.008 and 0.029, so even the "low" nights differ by several times from each other, which the raw plot cannot show. This is also why the final model uses `log(phone_use)`, to ensure a few extreme nights do not pull a linear model too much.

### Bivariate analysis

<iframe src="assets/sleep-by-hour.html" width="100%" height="450" frameborder="0"></iframe>

From the line graph above, it can be observed that sleep labels follow a clear daily rhythm. The proportion of labeled minutes marked sleeping reaches the peak at around 4 am (with proportion about 0.9) and drops to close to 0 during the daytime. The share is pooled over all labeled minutes, so users who labeled more minutes are weighted more; averaging per user first gives almost the same curve.

<iframe src="assets/bedtime-vs-sleep.html" width="100%" height="450" frameborder="0"></iframe>

From the scatter plot above and the correlation coefficient, it can be seen that later bedtimes go with somewhat shorter sleep; however, this relationship is weak (correlation about −0.22), which is illustrated by the fact that the scatter plot is mostly a cloud with a slight downward slope.

Now I want to explore the question I care about the most, which is whether phone use before bed is related to people's sleep lengths. To do this, I group nights into 4 equal-size groups from low phone use before bed to high phone use before bed, then draw the box plot.

<iframe src="assets/sleep-by-phone-quartile.html" width="100%" height="450" frameborder="0"></iframe>

| phone_use_quartile   |   mean |   median |   count |
|:---------------------|-------:|---------:|--------:|
| Q1 (lowest)          |   7.84 |     7.73 |      51 |
| Q2                   |   7.91 |     7.99 |      50 |
| Q3                   |   8.38 |     8.28 |      50 |
| Q4 (highest)         |   8.26 |     8.34 |      50 |

From the graph and the table above, it can be seen that nights with more phone use before bed do not have shorter sleep. In fact, the two highest quartiles sleep slightly longer (about 8.3 hours vs. about 7.8 hours in the lowest quartile). Again, the limitation here is that phone movement before bed doesn't necessarily mean screen time. For example, the phone may also move while someone gets ready for bed.

### Interesting aggregates

**Mean sleep length (hours) by bedtime group and weekday / weekend night:**

| bedtime_group   |   weekday |   weekend |
|:----------------|----------:|----------:|
| before 11 pm    |      8.4  |      8.29 |
| 11 pm to 1 am   |      8.04 |      8.68 |
| after 1 am      |      6.85 |      7.9  |

**Number of nights in each cell of the table above:**

| bedtime_group   |   weekday |   weekend |
|:----------------|----------:|----------:|
| before 11 pm    |        47 |         8 |
| 11 pm to 1 am   |        95 |        34 |
| after 1 am      |        21 |        10 |

From the first pivot table, it can be observed that on weekdays, sleep gets shorter the later people go to bed. In comparison, on weekend nights, going to bed between 11 pm and 1 am still gives long sleep, likely because people can sleep in. Since the weekend groups are small (seen in the second pivot table), these differences may arise by chance.

---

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