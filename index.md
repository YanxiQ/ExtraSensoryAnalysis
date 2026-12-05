# What Can Your Phone Infer Without Motion or Audio?

**Yanxi**

## Introduction

**Beyond time of day, what do phone-state and low-frequency readings reveal about computer work, watching TV, and eating?** An app can record clock and device-state information without sampling an accelerometer or microphone. I investigated how much those signals tell us about three everyday activities and whether their usefulness varies by activity. I believe this is something that is useful to explore, as this info is considered as privacy-safe, but to what extent is it really? Does it manage to provide more info about the user's actions?

ExtraSensory contains 377,346 recorded minutes from 60 participants in the feature files. One row represents a short measurement window attached to a recorded minute. I decided to use the self-reported work, TV, and eating labels as activity targets. The model inputs included overlapping time-of-day flags, battery and ringer state, Wi-Fi reachability, app-state flags, and screen brightness, ambient light, and proximity readings. A UUID identifies a participant, and the official lookup supplies the participant's platform and evaluation fold.

| Source column | Meaning |
| --- | --- |
| timestamp | Time of the recorded minute |
| label:COMPUTER_WORK, label:WATCHING_TV, label:EATING | Cleaned activity labels |
| discrete:time_of_day:between18and24 and related indicators | Time-window indicators |
| discrete:battery_state:is_charging | Whether the phone was recorded as charging |
| discrete:wifi_status:is_reachable_via_wifi | Wi-Fi reachability |
| discrete:app_state:is_active | Recorded app-state flag |
| lf_measurements:screen_brightness, lf_measurements:light | Screen brightness and ambient light |
| watch_acceleration:magnitude_stats:std | Watch acceleration variability used for missingness analysis |

Data source: Vaizman, Ellis, and Lanckriet, *Recognizing Detailed Human Context In-the-Wild from Smartphones and Smartwatches* (2017). [ExtraSensory dataset](https://extrasensory.ucsd.edu/)

## Data Cleaning and Exploratory Data Analysis

In total, I retained **35,405 minutes** with all three activity labels known and exactly one activity present. With this in mind, I also excluded 225,349 minutes with an unknown label, 113,658 with none of the target activities, and 2,934 with overlapping activities. The overlap rule means the eating class excludes minutes also labeled TV or computer work. Missing and unknown phone states were kept as missing, and model imputers were fitted only on training participants.

| Time (Pacific)   | Activity      |   Charging |   Brightness | Platform   |
|:-----------------|:--------------|-----------:|-------------:|:-----------|
| 2015-10-05 14:31 | Computer work |          0 |      0.37871 | iPhone     |
| 2015-10-05 14:32 | Computer work |          0 |      0.37871 | iPhone     |
| 2015-10-05 14:33 | Computer work |          0 |      0.37871 | iPhone     |
| 2015-10-05 14:34 | Computer work |          0 |      0.37871 | iPhone     |
| 2015-10-05 14:35 | Computer work |          0 |      0.37871 | iPhone     |

<iframe src="assets/phone-metadata/activity-counts.html" width="100%" height="450" frameborder="0" title="Activity counts"></iframe>

Computer work makes up 21,092 minutes, compared with 7,974 minutes of TV and 6,339 minutes of eating. I use balanced accuracy so each of the three activities has equal weight despite this imbalance.

<iframe src="assets/phone-metadata/activity-by-hour.html" width="100%" height="450" frameborder="0" title="Activity by hour"></iframe>

The lines show the share of each activity's minutes recorded in each Pacific-time hour. A separate denominator for each activity makes it possible to compare daily patterns even when the sample sizes differ.

| Activity      |   00:00–05:59 |   06:00–11:59 |   12:00–17:59 |   18:00–23:59 |
|:--------------|--------------:|--------------:|--------------:|--------------:|
| Computer work |          38.7 |          28.1 |          42.4 |          23.3 |
| Watching TV   |          21.4 |           8.4 |          24.1 |          30.2 |
| Eating        |          15.8 |          14.3 |          17.4 |          18.4 |

The table gives the percentage of minutes with known battery state that were recorded as charging. For example, charging accompanied 42.4% of midday Computer-Work minutes and 24.1% of midday TV minutes. The contrast varies by time block. These pooled rates can be influenced by people who contribute more minutes.

## Assessment of Missingness

Screen brightness was unavailable for every Android minute and available for every iPhone minute in the three-class sample. I treated that as a platform-specific coverage limitation and used **watch motion** for the permutation tests because its availability varies within people.

Watch motion was absent from 30.1% of retained minutes. In the paired work-versus-TV test, the null was that each participant's two missingness rates were exchangeable. The mean work-minus-TV difference was **−16.3 percentage points** (*p* = **0.0406**), giving evidence of an activity association at the 5% level. The corresponding platform test shuffled platform labels across participants and gave *p* = **0.2060**, so it found insufficient evidence of a platform association.

<iframe src="assets/phone-metadata/watch-missingness.html" width="100%" height="450" frameborder="0" title="Watch missingness permutation test"></iframe>

The histogram shows absolute mean missingness differences under paired activity swaps. The red line marks the magnitude of the observed gap, which had a direction of more missing watch motion during TV.

**NMAR.** I believe self-reported activity labels could be NMAR because the activity itself may influence whether a participant stops to report it. Prompt and response logs could help account for opportunities to report, and independent observations on a validation sample could show whether still-unreported activities differ after comparable opportunities.

## Hypothesis Testing

I asked whether the same people charged at different rates during computer work and TV between 6 p.m. and midnight. I used the two-activity sample and included 16 people with at least 20 known battery readings in each activity.

- **Null hypothesis.** Within each participant, the two charging rates are exchangeable across computer work and TV.
- **Alternative hypothesis.** The mean paired charging-rate gap differs from zero.
- **Test statistic and significance level.** I used the mean work-minus-TV rate and compared its absolute value with every possible sign flip, at a 5% significance level.

Across all evening minutes, charging was 3.86 percentage points less common during work. Restricting to the matched participants shifted the pooled gap to 11.46 points above TV. Giving these same people equal weight increased the gap to **14.33 points**. The exact two-sided test gave **p = 0.2396**. The descriptive reversal shows how sensitive the pooled comparison is to who contributes, while the test provides insufficient evidence of a general evening difference.

## Framing a Prediction Problem

I used multiclass classification to predict whether a recorded window was labeled computer work, watching TV, or eating. The inputs are clock and phone sensor summaries available by the end of that window. The model is evaluated on minutes known to belong to one of the three classes. I used **balanced accuracy** because plain accuracy would favor correctly recognizing the most common activity. I also examined macro-F1 and per-class recall.

## Baseline Model

I used regularized logistic regression with eight already-encoded **nominal binary** time-of-day indicators and **zero ordinal or quantitative input columns**. Median imputation and scaling were fitted inside the training pipeline. In each official outer fold, I tuned regularization using the training participants and then refit on the full outer training set. The baseline reached **52.0% balanced accuracy and 48.5% macro-F1**. It exceeded the 33.3% balanced-accuracy reference for an always-one-class rule, with eating recall substantially weaker than TV recall.

## Final Model

The final logistic pipeline added phone state and low-frequency readings. I combined two silent-ringer settings into one indicator and log-transformed ambient light to compress bright values. I also evaluated trailing 15-minute summaries using earlier readings only. In each outer fold, the inner search selected regularization from 0.01, 0.1, and 1.0 and decided whether to include history. History was selected in two folds. I compared the final pipeline with the baseline on exactly the same held-out participants and minutes.

| Inputs | Balanced accuracy | Macro-F1 | Work recall | TV recall | Eating recall |
| --- | ---: | ---: | ---: | ---: | ---: |
| Clock only | 52.0% | 48.5% | 49.5% | 68.0% | 38.6% |
| Clock plus metadata | **52.3%** | **48.6%** | **50.7%** | 52.3% | **53.9%** |
| Metadata without the clock | 43.2% | 40.2% | 51.3% | 24.4% | 53.9% |
| Final inputs plus audio | 55.4% | 52.2% | 57.4% | 51.9% | 56.9% |

The final pipeline improved the primary pooled score by **0.3 percentage points**. The participant-average change was **−0.45 points**, with a descriptive 95% interval from −5.98 to +4.99 points. That interval reflects variation across participants conditional on the fitted fold models.

<iframe src="assets/phone-metadata/activity-confusion-comparison.html" width="100%" height="500" frameborder="0" title="How metadata shifts predictions"></iframe>

The clearest change was in which mistakes the model made. Eating recall rose from 38.6% to 53.9%, while the share of actual TV minutes classified as eating increased from 12.1% to 30.3%. Some of the signals may capture the setting rather than the activity itself. For example, TV was more often recorded at home than computer work among minutes with known location labels.

## Fairness Analysis

I compared participant-average balanced accuracy for iPhone and Android users with at least 30 minutes per class, using the final pipeline's predictions for participants it had not seen. Each of the five fitted instances contributed its own test participants. I shuffled platform labels **within outer folds** to keep each fitted model's platform composition fixed.

- **Null hypothesis.** Participant scores are exchangeable across platforms within each outer fold.
- **Alternative hypothesis.** Mean participant balanced accuracy differs between the two platforms.
- **Test statistic and significance level.** I used the absolute gap in platform means at a 5% significance level.

The means were **53.6% for 10 iPhone participants** and **47.2% for 13 Android participants**. The 6.4-point gap gave **p = 0.4663**. This test provides insufficient evidence of a platform difference. The small sample limits precision, and the Android rows received constant imputed screen-brightness inputs because those readings were unavailable.
