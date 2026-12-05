# Sleeping Long Enough but Still Feeling Tired?
### Phone Use Before Bed, Sleep Length, and Next-Day Tiredness

by Eason (Yixuan) Zhang

---

## Introduction

**How does phone use before bed relate to how long people sleep and whether they feel tired the next day?**

Most studies on screen time and sleep ask people how much they used their phones, and from my experience, people are not good at estimating their own screen time. I often feel I only picked up my phone for a few minutes after finishing work, and then it's already 1 am.. In this project, phone use is measured by the phone's own sensors instead, which gives a more objective picture. I am also interested in a case I see in real life: some people sleep enough hours but still feel tired the next day.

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

<iframe src="assets/phone-use-hist-log10.html" width="100%" height="450" frameborder="0"></iframe>

Phone use before bed has a long right tail, so it is plotted on a log10 scale (−2 means 0.01). On this scale the distribution is roughly bell-shaped, and the middle half of nights falls between about 0.008 and 0.029. This is also why the final model uses `log(phone_use)`.

### Bivariate analysis

<iframe src="assets/sleep-by-phone-quartile.html" width="100%" height="450" frameborder="0"></iframe>

I split nights into 4 equal-size groups by phone use. Nights with more phone use before bed do not have shorter sleep; the two highest quartiles even sleep slightly longer (about 8.3 hours vs. about 7.8 hours in the lowest quartile).

### Interesting aggregates

Mean sleep length (hours) by bedtime and weekday / weekend night, with the number of nights in parentheses:

| bedtime_group | weekday | weekend |
|:--|--:|--:|
| before 11 pm | 8.40 (47) | 8.29 (8) |
| 11 pm to 1 am | 8.04 (95) | 8.68 (34) |
| after 1 am | 6.85 (21) | 7.90 (10) |

From the pivot table, it can be observed that on weekdays, sleep gets shorter the later people go to bed. In comparison, on weekend nights, going to bed between 11 pm and 1 am still gives long sleep, likely because people can sleep in. Since the weekend groups are small, these differences may arise by chance.

---

## Assessment of Missingness

### NMAR analysis

NMAR means the missingness depends on the missing value itself. In the cleaned dataset, `tired` is missing on 149 of 215 nights. I think the missingness of `tired` could be **NMAR** because reporting a mood was optional, and whether someone reports a mood may depend on the mood itself. It's possible that a person who wakes up exhausted or in a bad mood may not bother to open the app and report it, while someone who feels ok might do so. In this case, whether the mood is missing depends on the missing value itself (how tired the person feels). However, since `tired` only counts reports within 4 hours after waking, the missingness could also merely represent that the user reported nothing in that window.

To make it closer to MAR, I would need data that explains why people skip reports, e.g., how often each user was reminded by the app or a survey of individual users' mood-reporting habits (whether they would tend to report or not report in a certain mood).

### Missingness dependency

I ran permutation tests on the missingness of `tired`, with test statistic = absolute difference between the mean of the tested column (`brightness` / `sleep_hours`) on nights where `tired` is missing and on nights where it is not, using 10,000 shuffles for each test and a significance level of 0.05.

**`tired` missingness vs. screen brightness before bed** (iPhone nights only, since brightness is only recorded on iPhones)

- Null Hypothesis: the distribution of `brightness` is the same whether or not `tired` is missing.
- Alternative Hypothesis: the distribution of `brightness` is different.

<iframe src="assets/missingness-brightness.html" width="100%" height="450" frameborder="0"></iframe>

The histogram shows the differences from 10,000 random shuffles; the observed difference (red line, about 0.14) is far in the right tail, with a p-value of about 0.002.

Since the p-value is below 0.05, I reject the null hypothesis. This suggests that the missingness of `tired` depends on screen brightness before bed. Specifically, nights with no mood report the next morning had brighter screens in the hour before sleep (0.34 vs. 0.20). Note that some users contribute several nights while some never reported a mood, so this difference may partly reflect differences between users rather than between nights. This matters for my question because the tiredness analysis can only use nights with a mood report, and those nights may have systematically different phone use before bed than the nights without one.

**`tired` missingness vs. sleep length**

- Null Hypothesis: the distribution of `sleep_hours` is the same whether or not `tired` is missing.
- Alternative Hypothesis: the distribution of `sleep_hours` is different.

This time, since the p-value (about 0.47) is much above 0.05, I fail to reject the null hypothesis. This suggests that the missingness of `tired` does not depend on sleep length. Nights with and without a mood report have similar average sleep length (8.24 vs. 8.05 hours).

---

## Hypothesis Testing

I test whether cell phone usage 1 hour before bed is associated with whether the person reports feeling tired the next day (within a 4 hour window after waking up). Cell phone usage is measured by `phone_use` (the mean of `raw_acc:magnitude_stats:std` over the hour before sleep). Nights above the median of all nights count as "high phone use", and the rest count as "low phone use".

**Null Hypothesis:** nights with high phone use within one hour before bed are followed by a "tired" report at the same proportion as nights with low phone use.

**Alternative Hypothesis:** nights with high phone use within one hour before bed are followed by a "tired" report at a greater proportion than nights with low phone use.

The test statistic I use is the proportion of high phone use nights followed by a "tired" report minus the proportion of low phone use nights followed by a "tired" report. Since the alternative has a direction (greater), this is a one-sided test. I run a permutation test with 10,000 shuffles of the high / low labels and use a significance level of 0.05.

These choices fit the question: `tired` is 0/1, so the proportion of "tired" reports in each group is a direct summary of how often people felt tired, and the difference in proportions compares the two groups. The statistic keeps its sign (not an absolute value) because I only expect high phone use to come with more tiredness. A permutation test is used because both groups come from the same set of nights, and under the null the high / low label should not matter, so shuffling it shows what differences happen by chance. Only the 62 nights (from 24 users) that have both a mood report and phone use data can be used.

<iframe src="assets/hypothesis-test.html" width="100%" height="450" frameborder="0"></iframe>

The histogram shows the differences from 10,000 shuffles; the observed difference (red line, about −0.21) is on the left, so almost all shuffled differences are at least as large as it.

Given the results and the plot above, I fail to reject the null hypothesis at the 0.05 level with a p-value of about 0.97. There is no evidence that high phone use before bed is linked with a greater proportion of "tired" reports the next day. In fact, in this particular sample, high-use nights were actually followed by a "tired" report less often (0.32 vs. 0.53). That said, since the test only has 62 nights from 24 users, which is of a relatively small size, this observation should be interpreted with caution.

---

## Framing a Prediction Problem

I plan to predict how long a person sleeps each night (`sleep_hours`). This is a regression problem because sleep length is a continuous value. I chose it because it is the objective half of my question: whether what happens before bed correlates with how long people sleep. Sleep length is not a column in the original data, so it is calculated from `label:SLEEPING` as described in the data cleaning step: for each night, it is the time from the first minute labeled as sleeping until the first minute labeled as not sleeping after that.

To evaluate the model, I use RMSE (in hours). It is in the same units as the target, so it is easy to read ("the prediction is off by about X hours"). Compared with MAE, RMSE penalizes large misses more, which fits this problem (being off by 3 hours is much worse than being off by 1 hour three times). R² has no units and is harder to interpret on its own, so I report RMSE.

The features only use information known at the time of prediction, which is when the person goes to bed, and nothing from after falling asleep. The baseline model uses: `phone_use` (phone use in the hour before sleep, quantitative), `bedtime` (hours after 6 pm when sleep starts, quantitative) and `weekend_night` (weekday or weekend, nominal).

In addition, the final model uses each person's usual wake time, computed from their other nights in the training data. This represents a person's habit (e.g., their usual class or work schedule), which could reasonably be known before a given night, although some of those other nights happen after the night being predicted.

---

## Baseline Model

For the baseline, I put the three features from the previous step into one `sklearn` Pipeline with a `LinearRegression` model. Two of them are quantitative (`phone_use` and `bedtime`), so they go into the model unchanged. The other one is nominal (`weekend_night`), so I one-hot encode it with `OneHotEncoder(drop='first')`, dropping one column to avoid multicollinearity with the intercept. There are no ordinal features.

I split the nights into a 75% training set and a 25% test set, fit the model on the training set, and report its RMSE on both sets. To see whether the model learns anything at all, I also compare it with a constant model that always predicts the average sleep length of the training set.

| | RMSE (hours) |
|:--|--:|
| Baseline, training set | 1.78 |
| Baseline, test set | 1.49 |
| Constant model (training mean), test set | 1.56 |

The baseline is not a good model. Its test RMSE (1.49 hours) is only slightly lower than always predicting the average sleep length (1.56 hours), which means these three features explain very little of how long people sleep. Its train RMSE (1.78) is not lower than its test RMSE, so the model is not overfitting; it is more likely too simple. This matches the EDA: bedtime is only weakly related to sleep length (correlation about −0.22), and phone use barely relates to it at all. So in the final model, I add a feature that describes each person's usual sleep schedule.

---

## Final Model

*Coming soon.*

## Fairness Analysis

*Coming soon.*




The project was last updated 26/12/02