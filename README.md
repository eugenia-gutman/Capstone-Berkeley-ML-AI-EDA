# Exploratory Data Analysis (EDA)

## Data Availability

This project utilizes data from the Golden Retriever Lifetime
Study (GRLS), provided by Morris Animal Foundation through
the Bette M. Morris Data Commons & Biorepository.

The underlying research datasets are not included in this
repository to respect the applicable data access and usage
requirements.

Researchers interested in reproducing this analysis may
request access directly from
[Morris Animal Foundation Data Commons](https://datacommons.morrisanimalfoundation.org/).

This Python notebook uses aggregated data that has been preprocessed and structured for machine learning analysis.

## Missing Values

The input dataset (`model_data_eligible.csv`) contains 3,007 records and 80 variables. After removing four variables, `model_data_eligible_v2.csv` contains 3,007 records and 76 variables.

![Missing Values](images/missing_values.png)

Because the variables ***early_overhydrated_percent, early_dehydrated_percent,  and early_new_daily_activity_fraction*** have a high percentage of missing values and an unknown impact on model performance, I am dropping them from the modeling dataset. The variable ***early_bcs*** (body condition score) will also be dropped, as it is largely an outcome of lifestyle and activity levels, making it more akin to a target variable than an independent predictor.

## Target Variables

### Survival Target Variable Comparison

The survival rate and percentage of missing values vary depending on the definition of survival.

- **`no_reported_death_before_9`** provides the largest modeling population by assuming that dogs without a reported death before age 9 survived to that age. However, the absence of a death record does not necessarily confirm survival, potentially introducing bias into the model.
- **`survived_to_age_9`** uses documented evidence of survival to age 9, providing a more conservative definition.
- **`survived_to_age_9_extended`** expands the confirmed survival definition by including dogs with documented study withdrawal or inactivation at or after age 9.

The confirmed and extended survival definitions yield very similar survival rates, while the extended definition provides an additional **79 records** for modeling.

The extended definition may therefore offer a reasonable balance between the reliability of the survival classification and the size of the modeling population.

| Target | Died | Survived | Unknown | Survival rate (known) |
| --- | --- | --- | --- | --- |
| no_reported_death_before_9 | 375 | 2632 | 0 | 87.5291% |
| survived_to_age_9 | 375 | 1741 | 891 | 82.2779% |
| survived_to_age_9_extended | 375 | 1820 | 812 | 82.9157% |

![Survival Targets](images/survival_targets.png)

### Target Variable Distributions

The histograms of the `Condition Category Count` and `Weighted Condition
Score` at age 9–10 show relatively bell-shaped distributions. Both
variables capture a wide range of health outcomes, with the Weighted
Condition Score also accounting for the severity of health conditions.

`Activity Level` is highly concentrated at level 2, representing
approximately 70% of dogs. This may limit its ability to distinguish
between dogs with different levels of quality of life. Time permitting, composite Activity Score may be created instead.

Based on these observations, the two condition-related variables
appear to be more promising targets for our predictive models.

![Condition Category Count Age 9 10](images/condition_category_count_age_9_10.png)

![Weighted Condition Score Age 9 10](images/weighted_condition_score_age_9_10.png)

![Activity Level Age 9 10](images/activity_level_age_9_10.png)

### Primary and Secondary Lifestyle Distributions

The primary lifestyle is overwhelmingly dominated by companion/pet,
which may limit its usefulness as a predictor of longevity.

Secondary lifestyles show greater diversity, with companion/pet,
obedience, show, and agility being the most common categories.

While survival rates vary across lifestyle categories,
the relatively small number of dogs in less common categories
makes it difficult to draw conclusions. Secondary lifestyle
may offer greater predictive value than primary lifestyle.

![Primary Lifestyle](images/primary_lifestyle.png)

![Secondary Lifestyle](images/secondary_lifestyle.png)

### Early Health Conditions

Survival rates across most early-life condition categories are
similar, ranging from 81% to 83%. Endocrine conditions are
associated with the lowest survival rate (76%), followed by
reproductive conditions (81%). These conditions may be useful
predictors of longevity.

#### survived_to_age_9_extended

| Variable | Died | Survived | Survival proportion |
| --- | --- | --- | --- |
| early_condition_other | 0.0 | 7.0 | 1.000000 |
| early_condition_skin | 191.0 | 958.0 | 0.833768 |
| early_condition_infectious | 153.0 | 742.0 | 0.829050 |
| early_condition_cardio | 42.0 | 202.0 | 0.827869 |
| early_condition_dental | 19.0 | 91.0 | 0.827273 |
| early_condition_eye | 89.0 | 425.0 | 0.826848 |
| early_condition_neoplasia | 61.0 | 289.0 | 0.825714 |
| early_condition_musculoskeletal | 91.0 | 431.0 | 0.825670 |
| early_condition_gastrointestinal | 158.0 | 739.0 | 0.823857 |
| early_condition_ear_nose_throat | 209.0 | 967.0 | 0.822279 |
| early_condition_nervous | 16.0 | 74.0 | 0.822222 |
| early_condition_hematologic | 13.0 | 57.0 | 0.814286 |
| early_condition_urinary | 78.0 | 340.0 | 0.813397 |
| early_condition_reproductive | 54.0 | 225.0 | 0.806452 |
| early_condition_endocrine | 13.0 | 41.0 | 0.759259 |

#### survived_to_age_9

| Variable | Died | Survived | Survival proportion |
| --- | --- | --- | --- |
| early_condition_other | 0.0 | 7.0 | 1.000000 |
| early_condition_skin | 191.0 | 940.0 | 0.831123 |
| early_condition_dental | 19.0 | 90.0 | 0.825688 |
| early_condition_eye | 89.0 | 418.0 | 0.824458 |
| early_condition_cardio | 42.0 | 197.0 | 0.824268 |
| early_condition_infectious | 153.0 | 717.0 | 0.824138 |
| early_condition_neoplasia | 61.0 | 284.0 | 0.823188 |
| early_condition_musculoskeletal | 91.0 | 423.0 | 0.822957 |
| early_condition_gastrointestinal | 158.0 | 721.0 | 0.820250 |
| early_condition_ear_nose_throat | 209.0 | 941.0 | 0.818261 |
| early_condition_nervous | 16.0 | 72.0 | 0.818182 |
| early_condition_urinary | 78.0 | 331.0 | 0.809291 |
| early_condition_hematologic | 13.0 | 54.0 | 0.805970 |
| early_condition_reproductive | 54.0 | 219.0 | 0.802198 |
| early_condition_endocrine | 13.0 | 41.0 | 0.759259 |

### Early-Life Physical Activity

- **Average Activity Level:** Most dogs have activity levels between 2 and 3, with very few exhibiting low activity levels.
- **Fetch Games Frequency:** The distribution is concentrated toward higher values, suggesting that playing fetch frequently is common among Golden Retrievers.
- **Swimming:** Approximately two-thirds of dogs have a swimming fraction close to 1, while relatively few never swim.

All three variables are concentrated toward higher values. However, they capture differences in early-life physical activity that may help predict longevity and health outcomes at older ages.

![Early Activity Mean](images/early_activity_mean.png)

![Early Fetch Games Frequency](images/early_fetch_games_frequency.png)

![Early Swim Fraction](images/early_swim_fraction.png)

### Correlation Analysis

None of the individual features show a strong correlation with survival to age 9. Age at spaying/neutering has the highest positive correlation (0.10), followed by fetch games and off-leash activities.

Sterilization before age 4 shows the strongest negative correlation (-0.10), followed by the number of activity and examination observations. Overall, the weak correlations suggest that longevity may depend on a combination of factors rather than individual lifestyle variables or the relationship might be non-linear,

| variable | correlation to survived_to_age_9_extended |
| --- | --- |
| survived_to_age_9_extended | 1.000000 |
| spay_neuter_age_months | 0.102816 |
| early_fetch_games_fraction | 0.057479 |
| early_old_off_leash_fraction | 0.054600 |
| early_off_leash_frequency | 0.046752 |
| early_fetch_games_frequency | 0.044339 |
| early_warm_swim_fraction | 0.039419 |
| early_primary_lifestyle_obedience | 0.037789 |
| early_cold_swim_fraction | 0.034313 |
| early_abnormal_feces_fraction | 0.034301 |
| early_swim_fraction | 0.030465 |
| early_abnormal_attitude_fraction | 0.028917 |
| early_height_in | 0.025791 |
| early_condition_other | 0.025675 |
| early_primary_lifestyle_dog athlete | 0.022830 |
| early_secondary_lifestyle_obedience | 0.019141 |
| early_abnormal_appetite_fraction | 0.019138 |
| early_secondary_lifestyle_service dog | 0.018201 |
| early_primary_lifestyle_breeder | 0.017652 |
| early_secondary_lifestyle_breeder | 0.012881 |
| early_condition_skin | 0.012841 |
| early_secondary_lifestyle_agility | 0.011764 |
| early_primary_lifestyle_companion/pet | 0.011121 |
| early_secondary_lifestyle_dog athlete | 0.010354 |
| female | 0.009680 |
| early_secondary_lifestyle_hunting | 0.009207 |
| early_secondary_lifestyle_field trials | 0.008301 |
| early_secondary_lifestyle_therapy dog | 0.007307 |
| early_primary_lifestyle_field trials | 0.005408 |
| early_primary_lifestyle_agility | 0.001780 |
| early_body_fat_index | 0.001425 |
| early_condition_infectious | -0.000236 |
| early_abnormal_hydration_fraction | -0.000707 |
| early_activity_mean | -0.001061 |
| early_condition_dental | -0.001150 |
| early_condition_cardio | -0.001211 |
| early_condition_eye | -0.003392 |
| early_condition_nervous | -0.003810 |
| early_condition_neoplasia | -0.003984 |
| early_condition_musculoskeletal | -0.005175 |
| early_condition_hematologic | -0.007171 |
| early_primary_lifestyle_show | -0.007966 |
| early_respiratory_rate | -0.009553 |
| early_pulse | -0.009580 |
| early_secondary_lifestyle_show | -0.010089 |
| early_walk_frequency | -0.010202 |
| early_condition_gastrointestinal | -0.011706 |
| early_temperature | -0.013000 |
| early_secondary_lifestyle_companion/pet | -0.015944 |
| early_weight_lb | -0.017169 |
| early_old_daily_walk_fraction | -0.018234 |
| early_condition_ear_nose_throat | -0.019633 |
| early_walk_intensity | -0.019802 |
| early_condition_urinary | -0.020309 |
| early_condition_reproductive | -0.023021 |
| early_primary_lifestyle_service dog | -0.023353 |
| early_abnormal_urination_fraction | -0.023472 |
| early_condition_endocrine | -0.029494 |
| early_primary_lifestyle_hunting | -0.030684 |
| early_primary_lifestyle_therapy dog | -0.030751 |
| early_secondary_lifestyle_other | -0.039303 |
| early_panting_fraction | -0.041666 |
| early_capillary_refill_ge3_fraction | -0.045219 |
| early_primary_lifestyle_other | -0.059162 |
| early_exam_observations | -0.094349 |
| early_activity_observations | -0.094641 |
| sterilized_before4 | -0.096455 |

## Data Dictionary

Source: [Model Data Dictionary](https://docs.google.com/spreadsheets/d/1BFl2RZSsdpSrEiRnj51aeGJk58h24O0UrquqzaPR6bM/edit), Variable dictionary tab. All original variables are listed, including the four excluded during EDA.

| Variable | Role | Source CSV | Description / calculation |
| --- | --- | --- | --- |
| subject_id | Identifier | dog_profile.csv | Unique dog identifier; not a predictor. |
| female | Predictor | dog_profile.csv | 1 = female; 0 = male. |
| sterilized_before4 | Predictor | dog_profile.csv | 1 = procedure date before fourth birthday; 0 = intact or procedure at/after fourth birthday; missing if unknown. |
| spay_neuter_age_months | Predictor | dog_profile.csv | Calendar months from birth to procedure, restricted to 0–47 months; otherwise missing. |
| early_activity_mean | Predictor | activity_details_through_SY2.csv; activity_details_SY3_beyond.csv | Mean annual activity score before age four: Little=1, Moderate=2, Very active=3. |
| early_activity_observations | Predictor | activity_details_through_SY2.csv; activity_details_SY3_beyond.csv | Count of annual activity records before age four. |
| early_old_daily_walk_fraction | Predictor | activity_details_through_SY2.csv | Fraction of recognized walking-frequency responses indicating once/day or more, before age four. |
| early_old_off_leash_fraction | Predictor | activity_details_through_SY2.csv | Mean off-leash walking indicator before age four. |
| early_new_daily_activity_fraction | Predictor | activity_details_SY3_beyond.csv | Mean of annual fractions of recognized activity frequencies that are daily or more; revised survey only. |
| early_fetch_games_frequency | Predictor | activity_details_through_SY2.csv; activity_details_SY3_beyond.csv | Mean annual fetch score before age four (0–2). Through SY2: Never=0, Occasionally=1, Frequently=2. SY3+: no fetch reported=0, Rarely/Monthly/Weekly=1, Daily/More than daily=2. Identify fetch in activity and activity_other; maximum per dog-year. Missing questionnaires are not zero. |
| early_fetch_games_fraction | Predictor | activity_details_through_SY2.csv; activity_details_SY3_beyond.csv | Proportion of observed dog-years before age four with positive fetch score (0–1); missing questionnaires excluded. |
| early_walk_frequency | Predictor | activity_details_through_SY2.csv; activity_details_SY3_beyond.csv | Mean annual walking frequency before age four (0–2): never/no walking reported=0, less than daily=1, daily or more=2. SY3+ uses on/off-leash activity categories; maximum per dog-year, then mean across observed years. |
| early_walk_intensity | Predictor | activity_details_through_SY2.csv; activity_details_SY3_beyond.csv | Mean annual maximum of walking frequency score × pace score before age four (0–10). Pace: slow=1, average=2, brisk=3, jog=4, run=5. Ordinal proxy; excludes duration. |
| early_off_leash_frequency | Predictor | activity_details_through_SY2.csv; activity_details_SY3_beyond.csv | Mean annual off-leash frequency before age four (0–2). Through SY2: overall walk frequency score when walk_without_leash=1, otherwise 0 for known negative responses. SY3+: off-leash activity frequency, no reported off-leash activity=0 in observed surveys; maximum per dog-year. Earlier proxy may overestimate frequency. |
| early_swim_fraction | Predictor | activity_swim.csv | Fraction of observed study years before age four with any swimming; annual maximum of indicator. |
| early_cold_swim_fraction | Predictor | activity_swim.csv | Fraction of observed study years before age four with cold-water swimming; annual maximum of indicator. |
| early_warm_swim_fraction | Predictor | activity_swim.csv | Fraction of observed study years before age four with warm-water swimming; annual maximum of indicator. |
| early_primary_lifestyle_companion/pet | Predictor | lifestyle.csv | Fraction of years with observed primary lifestyle records before age four indicating companion/pet. Annual maximum then mean; denominator is years with records for this role. |
| early_primary_lifestyle_obedience | Predictor | lifestyle.csv | Fraction of years with observed primary lifestyle records before age four indicating obedience. Annual maximum then mean; denominator is years with records for this role. |
| early_primary_lifestyle_therapy dog | Predictor | lifestyle.csv | Fraction of years with observed primary lifestyle records before age four indicating therapy dog. Annual maximum then mean; denominator is years with records for this role. |
| early_primary_lifestyle_agility | Predictor | lifestyle.csv | Fraction of years with observed primary lifestyle records before age four indicating agility. Annual maximum then mean; denominator is years with records for this role. |
| early_primary_lifestyle_hunting | Predictor | lifestyle.csv | Fraction of years with observed primary lifestyle records before age four indicating hunting. Annual maximum then mean; denominator is years with records for this role. |
| early_primary_lifestyle_field trials | Predictor | lifestyle.csv | Fraction of years with observed primary lifestyle records before age four indicating field trials. Annual maximum then mean; denominator is years with records for this role. |
| early_primary_lifestyle_show | Predictor | lifestyle.csv | Fraction of years with observed primary lifestyle records before age four indicating show. Annual maximum then mean; denominator is years with records for this role. |
| early_primary_lifestyle_service dog | Predictor | lifestyle.csv | Fraction of years with observed primary lifestyle records before age four indicating service dog. Annual maximum then mean; denominator is years with records for this role. |
| early_primary_lifestyle_dog athlete | Predictor | lifestyle.csv | Fraction of years with observed primary lifestyle records before age four indicating dog athlete. Annual maximum then mean; denominator is years with records for this role. |
| early_primary_lifestyle_breeder | Predictor | lifestyle.csv | Fraction of years with observed primary lifestyle records before age four indicating breeder. Annual maximum then mean; denominator is years with records for this role. |
| early_primary_lifestyle_other | Predictor | lifestyle.csv | Fraction of years with observed primary lifestyle records before age four indicating a category outside the ten named categories. Annual maximum then mean; denominator is years with records for this role. |
| early_secondary_lifestyle_companion/pet | Predictor | lifestyle.csv | Fraction of years with observed secondary lifestyle records before age four indicating companion/pet. Annual maximum then mean; denominator is years with records for this role. |
| early_secondary_lifestyle_obedience | Predictor | lifestyle.csv | Fraction of years with observed secondary lifestyle records before age four indicating obedience. Annual maximum then mean; denominator is years with records for this role. |
| early_secondary_lifestyle_therapy dog | Predictor | lifestyle.csv | Fraction of years with observed secondary lifestyle records before age four indicating therapy dog. Annual maximum then mean; denominator is years with records for this role. |
| early_secondary_lifestyle_agility | Predictor | lifestyle.csv | Fraction of years with observed secondary lifestyle records before age four indicating agility. Annual maximum then mean; denominator is years with records for this role. |
| early_secondary_lifestyle_hunting | Predictor | lifestyle.csv | Fraction of years with observed secondary lifestyle records before age four indicating hunting. Annual maximum then mean; denominator is years with records for this role. |
| early_secondary_lifestyle_field trials | Predictor | lifestyle.csv | Fraction of years with observed secondary lifestyle records before age four indicating field trials. Annual maximum then mean; denominator is years with records for this role. |
| early_secondary_lifestyle_show | Predictor | lifestyle.csv | Fraction of years with observed secondary lifestyle records before age four indicating show. Annual maximum then mean; denominator is years with records for this role. |
| early_secondary_lifestyle_service dog | Predictor | lifestyle.csv | Fraction of years with observed secondary lifestyle records before age four indicating service dog. Annual maximum then mean; denominator is years with records for this role. |
| early_secondary_lifestyle_dog athlete | Predictor | lifestyle.csv | Fraction of years with observed secondary lifestyle records before age four indicating dog athlete. Annual maximum then mean; denominator is years with records for this role. |
| early_secondary_lifestyle_breeder | Predictor | lifestyle.csv | Fraction of years with observed secondary lifestyle records before age four indicating breeder. Annual maximum then mean; denominator is years with records for this role. |
| early_secondary_lifestyle_other | Predictor | lifestyle.csv | Fraction of years with observed secondary lifestyle records before age four indicating a category outside the ten named categories. Annual maximum then mean; denominator is years with records for this role. |
| early_weight_lb | Predictor | exam_physical.csv | Mean weight in pounds; non-lb records excluded across available exams before age four. |
| early_height_in | Predictor | exam_physical.csv | Mean height in inches; non-inch records excluded across available exams before age four. |
| early_bcs | Predictor | exam_physical.csv | Mean Purina body condition score across available exams before age four. |
| early_body_fat_index | Predictor | exam_physical.csv | Mean body fat index across available exams before age four. |
| early_pulse | Predictor | exam_physical.csv | Mean pulse across available exams before age four. |
| early_temperature | Predictor | exam_physical.csv | Mean recorded temperature across available exams before age four. |
| early_respiratory_rate | Predictor | exam_physical.csv | Mean respiratory rate in breaths/minute; other categories excluded across available exams before age four. |
| early_dehydrated_percent | Predictor | exam_physical.csv | Mean recorded dehydration percentage across available exams before age four. |
| early_overhydrated_percent | Predictor | exam_physical.csv | Mean recorded overhydration percentage across available exams before age four. |
| early_abnormal_appetite_fraction | Predictor | exam_physical.csv | Fraction of exams before age four with reduced or increased appetite among recognized positive/negative responses. |
| early_abnormal_attitude_fraction | Predictor | exam_physical.csv | Fraction of exams before age four with agitated or lethargic attitude among recognized positive/negative responses. |
| early_abnormal_feces_fraction | Predictor | exam_physical.csv | Fraction of exams before age four with abnormal feces among recognized positive/negative responses. |
| early_abnormal_urination_fraction | Predictor | exam_physical.csv | Fraction of exams before age four with abnormal urination among recognized positive/negative responses. |
| early_abnormal_hydration_fraction | Predictor | exam_physical.csv | Fraction of exams before age four with dehydrated or overhydrated status among recognized positive/negative responses. |
| early_panting_fraction | Predictor | exam_physical.csv | Fraction of exams before age four with panting (>60 breaths/minute) among recognized positive/negative responses. |
| early_capillary_refill_ge3_fraction | Predictor | exam_physical.csv | Fraction of exams before age four with capillary refill coded as 3 seconds or longer among recognized positive/negative responses. |
| early_exam_observations | Predictor | exam_physical.csv | Number of physical exams before age four. |
| early_condition_dental | Predictor | conditions_summary.csv; lifestyle.csv | Maximum annual dental indicator (0/1) before age four; annual report date proxied by last lifestyle survey date before age 4; complete condition rows only. |
| early_condition_ear_nose_throat | Predictor | conditions_summary.csv; lifestyle.csv | Maximum annual ear_nose_throat indicator (0/1) before age four; annual report date proxied by last lifestyle survey date before age 4; complete condition rows only. |
| early_condition_skin | Predictor | conditions_summary.csv; lifestyle.csv | Maximum annual skin indicator (0/1) before age four; annual report date proxied by last lifestyle survey date before age 4; complete condition rows only. |
| early_condition_eye | Predictor | conditions_summary.csv; lifestyle.csv | Maximum annual eye indicator (0/1) before age four; annual report date proxied by last lifestyle survey date before age 4; complete condition rows only. |
| early_condition_gastrointestinal | Predictor | conditions_summary.csv; lifestyle.csv | Maximum annual gastrointestinal indicator (0/1) before age four; annual report date proxied by last lifestyle survey date before age 4; complete condition rows only. |
| early_condition_musculoskeletal | Predictor | conditions_summary.csv; lifestyle.csv | Maximum annual musculoskeletal indicator (0/1) before age four; annual report date proxied by last lifestyle survey date before age 4; complete condition rows only. |
| early_condition_infectious | Predictor | conditions_summary.csv; lifestyle.csv | Maximum annual infectious indicator (0/1) before age four; annual report date proxied by last lifestyle survey date before age 4; complete condition rows only. |
| early_condition_reproductive | Predictor | conditions_summary.csv; lifestyle.csv | Maximum annual reproductive indicator (0/1) before age four; annual report date proxied by last lifestyle survey date before age 4; complete condition rows only. |
| early_condition_other | Predictor | conditions_summary.csv; lifestyle.csv | Maximum annual other indicator (0/1) before age four; annual report date proxied by last lifestyle survey date before age 4; complete condition rows only. |
| early_condition_cardio | Predictor | conditions_summary.csv; lifestyle.csv | Maximum annual cardio indicator (0/1) before age four; annual report date proxied by last lifestyle survey date before age 4; complete condition rows only. |
| early_condition_endocrine | Predictor | conditions_summary.csv; lifestyle.csv | Maximum annual endocrine indicator (0/1) before age four; annual report date proxied by last lifestyle survey date before age 4; complete condition rows only. |
| early_condition_hematologic | Predictor | conditions_summary.csv; lifestyle.csv | Maximum annual hematologic indicator (0/1) before age four; annual report date proxied by last lifestyle survey date before age 4; complete condition rows only. |
| early_condition_nervous | Predictor | conditions_summary.csv; lifestyle.csv | Maximum annual nervous indicator (0/1) before age four; annual report date proxied by last lifestyle survey date before age 4; complete condition rows only. |
| early_condition_urinary | Predictor | conditions_summary.csv; lifestyle.csv | Maximum annual urinary indicator (0/1) before age four; annual report date proxied by last lifestyle survey date before age 4; complete condition rows only. |
| early_condition_neoplasia | Predictor | conditions_summary.csv; lifestyle.csv | Maximum annual neoplasia indicator (0/1) before age four; annual report date proxied by last lifestyle survey date before age 4; complete condition rows only. |
| condition_category_count_age_9_10 | Outcome (unweighted) | conditions_summary.csv; lifestyle.csv | Sum of 15 category indicators (annual maxima across age 9 to <10); range 0–15; missing if no qualifying report or died before nine. |
| weighted_condition_score_age_9_10 | Outcome | conditions_summary.csv; lifestyle.csv | Weighted sum of the same 15 indicators using approved weights 1–3; range 0–33; missing if no qualifying report or died before nine. |
| survived_to_age_9 | Outcome | dog_profile.csv; activity_details_through_SY2.csv; activity_details_SY3_beyond.csv; activity_swim.csv; lifestyle.csv; exam_physical.csv | 1 = recorded death or observation at/after ninth birthday; 0 = recorded death before ninth birthday; missing if unconfirmed. |
| survived_to_age_9_extended | Outcome | dog_profile.csv; activity_details_through_SY2.csv; activity_details_SY3_beyond.csv; activity_swim.csv; lifestyle.csv; exam_physical.csv | Confirmed survival supplemented by withdrawal or inactivity dates at/after ninth birthday for dogs with corresponding non-deceased status; assumes dates represent live participation. Confirmed early deaths take precedence. |
| no_reported_death_before_9 | Outcome (sensitivity) | dog_profile.csv | 1 = no recorded death before ninth birthday; 0 = recorded death before ninth birthday. Includes unknown survival as 1; not confirmed survival. |
| died_before9 | Cohort flag | dog_profile.csv | True if recorded death before ninth birthday; false otherwise (including unknown death date). Not a predictor. |
| enrolled_before4 | Cohort flag | dog_profile.csv | True if enrollment before fourth birthday. |
| died_before4 | Cohort flag | dog_profile.csv | True if recorded death before fourth birthday; false otherwise, not proof of survival. |
| activity_level_age_9_10 | Outcome | activity_details_through_SY2.csv; activity_details_SY3_beyond.csv | Mean annual activity score at age 9 to <10: Little=1, Moderate=2, Very active=3; missing if no qualifying score or died before nine. |
