# What Can Your Phone Infer Without Motion or Audio?

**Author:** Yanxi  
**Dataset:** [ExtraSensory](https://extrasensory.ucsd.edu/)  
**Main question:** Beyond time of day, what do phone state and low frequency readings reveal about computer work, watching TV, and eating?

**Short answer:** Time of day alone recognizes the three activities with about 52% balanced accuracy. Adding phone metadata barely changes the overall score (52.3%), but it changes *which* activity gets recognized: eating gets easier to spot and TV gets harder.

## Introduction

Apps can see things like the time, whether the phone is charging, and whether it is on WiFi without ever using the microphone. This kind of background information is often treated as less sensitive. I wanted to find out how much it really reveals: does it tell an app anything about what a person is doing, and does that depend on the activity? If background phone state can separate everyday activities, then "privacy-safe" signals may be more revealing than they seem.

ExtraSensory has **377,346 recorded minutes** from **60 participants** in its feature files. Each row summarizes the sensors for one recorded minute, and participants self-reported labels for what they were doing. I used the work, TV, and eating labels as the targets. The model inputs were overlapping flags for time of day, battery and ringer state, Wi-Fi reachability, app state flags, and screen brightness, ambient light, and proximity readings. Each `uuid` identifies a participant, and the dataset's official lookup files supply each participant's phone platform and evaluation fold.

The relevant columns are:

- `uuid`: participant ID, taken from the file name
- `timestamp`: time of the recorded minute
- `label:COMPUTER_WORK`, `label:WATCHING_TV`, `label:EATING`: self-reported activity labels (1, 0, or missing)
- `discrete:time_of_day:between18and24` and seven related indicators: overlapping windows of the day
- `discrete:battery_state:is_charging`: whether the phone was recorded as charging
- `discrete:wifi_status:is_reachable_via_wifi`: Wi-Fi reachability
- `discrete:app_state:is_active`: recorded app state flag (it does not say which app)
- `lf_measurements:screen_brightness`, `lf_measurements:light`: screen brightness and ambient light
- `watch_acceleration:magnitude_stats:std`: watch acceleration variability, used for the missingness analysis
- `platform`, `fold`: iPhone or Android, and the official evaluation fold for each participant, from the dataset's lookup files

## Data Cleaning and Exploratory Data Analysis

**Cleaning:** The cleaned labels distinguish unknown values from explicit negatives. I kept only minutes where all three labels were known and exactly one activity was present. That left **35,405 minutes**. I excluded 225,349 minutes with an unknown label, 113,658 where none of the three activities was present, and 2,934 where more than one was present (1,899 included both eating and watching TV). This makes the classes clean and exclusive, but it also means my results describe eating minutes that were labeled as neither computer work nor watching TV.

I also made these changes:

- Converted each timestamp to Pacific time.
- Marked phone state values as missing when the app flagged the sensor group as unavailable, and marked charging as unknown when the battery state was missing, instead of treating those readings as real zeros.
- Computed trailing 15-minute summaries of charging, Wi-Fi, app activity, and brightness from earlier readings only, before filtering by activity, so they do not depend on which minutes happened to be labeled.
- Joined each participant's platform and fold. Missing values stayed missing in the exploratory analysis, and the model's imputers were fitted only on training participants.

| Time (Pacific)   | Activity      |   Charging |   Brightness | Platform   |
|:-----------------|:--------------|-----------:|-------------:|:-----------|
| 2015-10-05 14:31 | Computer work |          0 |      0.37871 | iPhone     |
| 2015-10-05 14:32 | Computer work |          0 |      0.37871 | iPhone     |
| 2015-10-05 14:33 | Computer work |          0 |      0.37871 | iPhone     |
| 2015-10-05 14:34 | Computer work |          0 |      0.37871 | iPhone     |
| 2015-10-05 14:35 | Computer work |          0 |      0.37871 | iPhone     |

**Distributions:**

<iframe src="assets/phone-metadata/activity-counts.html" width="100%" height="450" frameborder="0" title="Activity counts"></iframe>

Computer work makes up 21,092 minutes, compared with 7,974 minutes of TV and 6,339 minutes of eating. Because computer work dominates, I use balanced accuracy later so each activity counts equally.

<iframe src="assets/phone-metadata/screen-brightness.html" width="100%" height="450" frameborder="0" title="Screen brightness"></iframe>

Screen brightness was recorded only for iPhone participants. Every Android minute (17,541) lacks it, so this distribution describes iPhone users only. The middle half of observed readings fell between 0.23 and 0.46 on the 0–1 scale, with a median of 0.36.

**Relationships:**

<iframe src="assets/phone-metadata/activity-by-hour.html" width="100%" height="450" frameborder="0" title="Activity by hour"></iframe>

Each line shows the share of one activity's minutes recorded in each hour in Pacific time. I used a separate denominator for each activity so the daily patterns can be compared even though the sample sizes differ. Eating peaked in the noon hour, computer work at 3 p.m., and TV at 9 p.m. Pacific time.

I also checked the setting in which each activity was recorded. Among minutes with a known location, TV was recorded at home 66.6% of the time, compared with 21.6% for computer work and 30.6% for eating. So phone signals may reflect *where* someone is as well as *what* they are doing.

**Interesting aggregate:** This table shows the percentage of minutes, within each activity and time block, in which the phone was charging:

| Activity      |   00:00–05:59 |   06:00–11:59 |   12:00–17:59 |   18:00–23:59 |
|:--------------|--------------:|--------------:|--------------:|--------------:|
| Computer work |          38.7 |          28.1 |          42.4 |          23.3 |
| Watching TV   |          21.4 |           8.4 |          24.1 |          30.2 |
| Eating        |          15.8 |          14.3 |          17.4 |          18.4 |

Charging separates the activities differently depending on the time of day. In the afternoon, 42.4% of minutes of computer work are charging versus 24.1% of TV minutes, but in the evening the order flips (23.3% versus 30.2%). Eating ranges from 14.3% to 18.4% across the four time blocks. This pattern is why I later test charging between work and TV within the same evening. These pooled rates can be influenced by people who contribute many minutes.

## Assessment of Missingness

Screen brightness was unavailable for every Android minute and available for every iPhone minute, so its missingness is a platform coverage limitation rather than something that varies within people. I treated that as a descriptive result and chose **watch motion** for the permutation tests, because its availability varies within people. It was missing in 30.1% of the retained minutes.

**Missingness that depends on activity:** In the paired comparison of computer work and TV, the null hypothesis was that each participant's two missingness rates are exchangeable. The mean difference for computer work minus TV was **−16.3 percentage points** (*p* = **0.0406**), which is evidence of an association with activity at the 5% level: watch motion was more often missing during TV.

<iframe src="assets/phone-metadata/watch-missingness.html" width="100%" height="450" frameborder="0" title="Watch missingness permutation test"></iframe>

The histogram shows the absolute mean missingness gap when each participant's two activity rates are randomly swapped. The pink line marks the observed gap, which falls in the tail of that distribution. Pooled over all minutes, the pattern points the other way (32.6% missing during work versus 20.1% during TV), which suggests the rates pooled across minutes are driven by participants who contribute many minutes. The paired test counts each person equally.

**Missingness that does not appear to depend on platform.** I shuffled platform labels across participants. Android participants averaged 23.0% missing watch motion and iPhone participants 38.1%, a gap of +15.0 points, but this was not statistically distinguishable from chance (*p* = **0.2060**). With only 30 participants, the test has limited power, so this is insufficient evidence of a platform association, not proof of none.

**What this means for the type of missingness:** Because missingness of watch motion differs by activity, which I observe, it is not MCAR. It is consistent with MAR given activity, although I cannot rule out other mechanisms.

I believe the self-reported activity labels are **NMAR**: the activity itself may influence whether a participant stops to report it. For example, someone eating with others may be less inclined to respond than someone watching TV alone. Notification and response logs showing when participants were prompted would help account for their opportunities to report. Independent observations of what participants were doing on a validation sample would show whether unreported activities still differ once opportunities are comparable. If those explained the pattern, the missingness would then become MAR.

## Hypothesis Testing

**Question:** Does the same person's phone charge at different rates during computer work and TV in the evening? I used a separate two-activity sample for this: minutes labeled as exactly one of computer work or TV, between 6 p.m. and midnight, with a known battery state. I included the 16 participants who had at least 20 such minutes in each activity.

- **Null hypothesis:** For each participant, the evening charging rates for computer work and TV are exchangeable. In plain terms, within a person the charging rate is expected to be the same for the two activities.
- **Alternative hypothesis:** On average, people charge at different rates during computer work and TV in the evening.
- **Test statistic:** The average of the within-person differences in charging rates, with TV subtracted from computer work.
- **Significance level:** 5%

**Why this test:** Comparing each person with themselves controls for habits that differ between people, such as who tends to keep their phone plugged in. Giving each person equal weight stops a few heavy contributors from dominating. With only 16 people, I used an exact sign-flip test: under the null each person's difference is equally likely to be positive or negative, so I compared the absolute observed mean difference with the absolute mean differences from all 65,536 sign patterns. This comparison came from my earlier exploration, so I treat it as exploratory.

Across all evening minutes, charging was 3.86 percentage points *less* common during work. Among the matched participants, the pooled gap flipped to 11.46 points *more* common during work, and giving each person equal weight raised it to **14.33 points**. The exact two-sided test gave ***p* = 0.2396**, so I did not find sufficient evidence of a general evening difference. The flip from the pooled number to the matched one shows how sensitive the comparison is to who contributes the data.

## Framing a Prediction Problem

This is **multiclass classification** with three classes. The response variable is the exclusive activity label: computer work, watching TV, or eating. I chose these because they are common and, as the exploratory sitting rates showed (88% of computer-work, 83% of eating, and 75% of TV minutes with a known posture were sitting), they often involve similar body posture. That makes phone metadata, not motion, the interesting signal.

The model predicts from the signals recorded by the end of each one-minute window. Its inputs are the clock indicators, phone state, low-frequency readings, and 15-minute histories built only from earlier readings, so everything would be available at prediction time. I never used the labels, participant ID, platform, or reported location as inputs. I used them only to define the target, split the data, and evaluate.

My primary metric is **balanced accuracy**, the average of the recall for each of the three activities. I chose it over plain accuracy because plain accuracy would reward the model for favoring computer work, the largest class. I also report macro-F1 and each activity's recall. I report balanced accuracy two ways: **pooled**, where every minute counts equally, and **per person**, where every participant counts equally (among the 23 people with at least 30 minutes of each activity). They can tell different stories when a few people contribute many minutes.

## Baseline Model

The baseline is a regularized logistic regression in a single scikit-learn `Pipeline`, using the **eight indicators for time of day**. All eight are nominal binary features, already encoded as 0 or 1, with zero ordinal and zero quantitative features. The pipeline applies median imputation and scaling, and the model weights the classes to offset the imbalance.

To measure performance on people the model has not seen, I used the dataset's five official folds grouped by participant. Each fold's participants are held out entirely, and the regularization strength (C) was tuned only on the remaining four folds. C = 0.01 was chosen in three folds and 0.1 in two.

The baseline reached **52.0% pooled balanced accuracy and 48.5% macro-F1**, with recalls of 49.5% for computer work, 68.0% for TV, and 38.6% for eating. I think this is a reasonable but modest baseline. It is well above the 33.3% you would get by always guessing one class, so time of day carries real information, but it recognizes eating poorly.

## Final Model

The final model is the same type of logistic regression, with the clock indicators plus phone state and low-frequency readings. I engineered these features:

- **Silent mode:** The two ringer flags (silent with and without vibration) describe the same underlying setting, so I combined them into one indicator of whether the phone is silenced, a choice people may make in particular settings.
- **Log ambient light:** Light readings span from dim rooms to bright daylight. The log transform compresses the bright end so a linear model can distinguish dim and moderate lighting without bright outliers dominating. I expected dim rooms to be more informative for something like TV.
- **Trailing 15-minute history:** Activities last several minutes, so recent charging, Wi-Fi, app activity, and brightness may be more stable than a single reading. These use earlier readings only.

I tuned two settings: C (0.01, 0.1, or 1.0), to control overfitting given many correlated features and few participants, and whether to include the history features. For each outer fold, a search inside the training participants chose both. The selected C values in folds 0–4 were 0.01, 0.01, 0.01, 0.1, and 1.0. The search selected history in folds 0 and 4.

| Inputs | Balanced accuracy (pooled) | Balanced accuracy (per person) | Macro-F1 | Work recall | TV recall | Eating recall |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Clock only (baseline) | 52.0% | 50.4% | 48.5% | 49.5% | 68.0% | 38.6% |
| **Clock plus metadata (final model)** | 52.3% | 50.0% | 48.6% | 50.7% | 52.3% | 53.9% |
| Metadata without the clock | 43.2% | 39.7% | 40.2% | 51.3% | 24.4% | 53.9% |
| Final inputs plus audio | 55.4% | 53.0% | 52.2% | 57.4% | 51.9% | 56.9% |

**Improvement:** On the primary metric, the final model improves on the baseline from 52.0% to 52.3%, a gain of 0.3 percentage points, with macro-F1 moving from 48.5% to 48.6%. That is a small gain. The average across participants moved the other way (−0.45 points, with a descriptive 95% interval of −5.98 to +4.99), and 12 of the 23 participants improved while 11 declined. So I would not claim a reliable improvement for a typical person. The interval reflects variation across participants given the fitted models, not uncertainty from refitting them.

<iframe src="assets/phone-metadata/activity-confusion-comparison.html" width="100%" height="500" frameborder="0" title="How metadata shifts predictions"></iframe>

The clearest change is in *which* mistakes the model makes. Eating recall rose from 38.6% to 53.9%, while TV recall fell from 68.0% to 52.3%, and the share of actual TV minutes predicted as eating rose from 12.1% to 30.3%. Some of this may reflect the setting rather than the activity, since TV was more often recorded at home. The audio comparison (55.4%) shows what the microphone-derived features would add on top.

<iframe src="assets/phone-metadata/recall-by-signal-group.html" width="100%" height="450" frameborder="0" title="Recall by signal group"></iframe>


Compared with clock and metadata alone, adding audio raised work recall from 50.7% to 57.4% and eating recall from 53.9% to 56.9%, while TV recall changed little (52.3% to 51.9%).

## Fairness Analysis

I asked whether the final model performs differently for **iPhone** participants and **Android** participants. I compared participant-average balanced accuracy among the people with at least 30 minutes of each activity, using the model's predictions for participants it had not seen. I measured performance per person because platform is the same for every minute a person recorded. Each of the five fitted models contributed predictions only for its own held-out participants.

- **Null hypothesis:** Participant scores are exchangeable across platform labels within each outer fold. In plain terms, platform labels give no information about which participants score higher within a test fold.
- **Alternative hypothesis:** The model performs better on average for one platform than for the other.
- **Test statistic:** The absolute difference in mean participant balanced accuracy between platforms.
- **Significance level:** 5%

I shuffled platform labels among participants **within each outer fold**, so every fitted model keeps its own mix of platforms.

Mean balanced accuracy was **53.6% for 10 iPhone participants** and **47.2% for 13 Android participants**. The 6.4 point gap gave ***p* = 0.4663**, so I did not find sufficient evidence that the model performs differently across platforms. With only 23 participants this test has limited power, so a real difference could be missed. Also, the Android participants received a constant, imputed value for screen brightness because those readings do not exist for them, so the two groups are not seeing exactly the same information.

## Conclusion

Time of day alone achieved 52.0% balanced accuracy when classifying computer work, watching TV, and eating for held-out participants. Adding phone state and low-frequency readings raised that score slightly to 52.3%, while the participant-average score fell. The clearest change was by activity: the final model recognized more eating minutes and fewer TV minutes.

The charging analysis showed why it matters whose recordings count. Charging appeared more common during TV when all evening minutes were pooled, but the pattern reversed when the comparison included only participants with enough recordings of both activities. The paired test provided insufficient evidence of a general evening difference. The platform test was also inconclusive.

Overall, the results show that a model can pick up some information about everyday activities without motion or audio. In this sample, adding phone metadata mattered more for which activities the model recognized than for how well it performed overall.
