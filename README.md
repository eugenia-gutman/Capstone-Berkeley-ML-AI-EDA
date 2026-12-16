# Exploratory Data Analysis (EDA)

## Data Availability

This project utilizes data from the Golden Retriever Lifetime Study (GRLS), provided by Morris Animal Foundation through the Bette M. Morris Data Commons & Biorepository.

The underlying research datasets are not included in this repository to respect the applicable data access and usage requirements. Researchers interested in reproducing this analysis may request access directly from
[Morris Animal Foundation Data Commons](https://datacommons.morrisanimalfoundation.org/).

These Python notebooks use aggregated data that has been preprocessed and structured for machine learning analysis. 
Please see Data Dictionary at the end of README document

## Missing Values

The input dataset (`model_data_eligible.csv`) contains 3,007 records and 80 variables. 

![Missing Values](images/missing_values.png)

Because the variables ***early_overhydrated_percent, early_dehydrated_percent,  and early_new_daily_activity_fraction*** have a high percentage of missing values and an unknown impact on model performance, they are dropped from the modeling dataset. The variable ***early_bcs*** (body condition score) will also be dropped, as it is largely an outcome of lifestyle and activity levels, making it more akin to a target variable than an independent predictor. After removing four variables, `model_data_eligible_v2.csv` contains 3,007 records and 76 variables.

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

![Survival Targets](images/targets_dist.png)

### Target Variable Distributions

<p align="center">
  <img src="images/condition_category_count_age_9_10_hist.png" alt="Condition Category Count Age 9 10" width="32%">
  <img src="images/weighted_condition_score_age_9_10_hist.png" alt="Weighted Condition Score Age 9 10" width="32%">
  <img src="images/activity_level_age_9_10_hist.png" alt="Activity Level Age 9 10" width="32%">
</p>

The histograms of the `Condition Category Count` and `Weighted Condition Score` at age 9–10 show relatively bell-shaped distributions. Both variables capture a wide range of health outcomes, with the Weighted Condition Score also accounting for the severity of health conditions.

`Activity Level` is highly concentrated at level 2, representing approximately 70% of dogs. This may limit its ability to distinguish between dogs with different levels of quality of life. Time permitting, composite Activity Score may be created instead.

Based on these observations, the two condition-related variables appear to be more promising targets for our predictive models.

### Primary and Secondary Lifestyle Distributions

![Primary Lifestyle](images/primary_lifestyle_hist.png)

![Secondary Lifestyle](images/secondary_lifestyle_hist.png)

The primary lifestyle is overwhelmingly dominated by companion/pet, which may limit its usefulness as a predictor of longevity.

Secondary lifestyles show greater diversity, with companion/pet, obedience, show, and agility being the most common categories.

While survival rates vary across lifestyle categories, the relatively small number of dogs in less common categories makes it difficult to draw conclusions. Secondary lifestyle may offer greater predictive value than primary lifestyle.


### Early Health Conditions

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

Survival rates across most early-life condition categories are similar, ranging from 81% to 83%. Endocrine conditions are associated with the lowest survival rate (76%), followed by reproductive conditions (81%). These conditions may be useful predictors of longevity.

### Early-Life Physical Activity

- **Average Activity Level:** Most dogs have activity levels between 2 and 3, with very few exhibiting low activity levels.
- **Fetch Games Frequency:** The distribution is concentrated toward higher values, suggesting that playing fetch frequently is common among Golden Retrievers.
- **Swimming:** Approximately two-thirds of dogs have a swimming fraction close to 1, while relatively few never swim.

All three variables are concentrated toward higher values. However, they capture differences in early-life physical activity that may help predict longevity and health outcomes at older ages.

<p align="center">
  <img src="images/early_activity_mean.png" alt="Early Activity Mean" width="32%">
  <img src="images/early_fetch_games_frequency.png" alt="Early Fetch Games Frequency" width="32%">
  <img src="images/early_swim_fraction.png" alt="Early Swim Fraction" width="32%">
</p>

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

<table>
  <thead>
    <tr><th>Variable</th><th>Role</th><th>Source CSV</th><th>Description / calculation</th></tr>
  </thead>
  <tbody>
    <tr><td>subject_id</td><td>Identifier</td><td>dog_profile.csv</td><td>Unique dog identifier; not a predictor.</td></tr>
    <tr><td>female</td><td>Predictor</td><td>dog_profile.csv</td><td>1 = female; 0 = male.</td></tr>
    <tr><td>sterilized_before4</td><td>Predictor</td><td>dog_profile.csv</td><td>1 = procedure date before fourth birthday; 0 = intact or procedure at/after<br>fourth birthday; missing if unknown.</td></tr>
    <tr><td>spay_neuter_age_months</td><td>Predictor</td><td>dog_profile.csv</td><td>Calendar months from birth to procedure, restricted to 0–47 months;<br>otherwise missing.</td></tr>
    <tr><td>early_activity_mean</td><td>Predictor</td><td>activity_details_<br>through_SY2.csv;<br>activity_details_SY3_<br>beyond.csv</td><td>Mean annual activity score before age four: Little=1, Moderate=2, Very<br>active=3.</td></tr>
    <tr><td>early_activity_<br>observations</td><td>Predictor</td><td>activity_details_<br>through_SY2.csv;<br>activity_details_SY3_<br>beyond.csv</td><td>Count of annual activity records before age four.</td></tr>
    <tr><td>early_old_daily_walk_<br>fraction</td><td>Predictor</td><td>activity_details_<br>through_SY2.csv</td><td>Fraction of recognized walking-frequency responses indicating once/day or<br>more, before age four.</td></tr>
    <tr><td>early_old_off_leash_<br>fraction</td><td>Predictor</td><td>activity_details_<br>through_SY2.csv</td><td>Mean off-leash walking indicator before age four.</td></tr>
    <tr><td>early_new_daily_<br>activity_fraction</td><td>Predictor</td><td>activity_details_SY3_<br>beyond.csv</td><td>Mean of annual fractions of recognized activity frequencies that are daily<br>or more; revised survey only.</td></tr>
    <tr><td>early_fetch_games_<br>frequency</td><td>Predictor</td><td>activity_details_<br>through_SY2.csv;<br>activity_details_SY3_<br>beyond.csv</td><td>Mean annual fetch score before age four (0–2). Through SY2: Never=0,<br>Occasionally=1, Frequently=2. SY3+: no fetch reported=0,<br>Rarely/Monthly/Weekly=1, Daily/More than daily=2. Identify fetch in<br>activity and activity_other; maximum per dog-year. Missing questionnaires<br>are not zero.</td></tr>
    <tr><td>early_fetch_games_<br>fraction</td><td>Predictor</td><td>activity_details_<br>through_SY2.csv;<br>activity_details_SY3_<br>beyond.csv</td><td>Proportion of observed dog-years before age four with positive fetch score<br>(0–1); missing questionnaires excluded.</td></tr>
    <tr><td>early_walk_frequency</td><td>Predictor</td><td>activity_details_<br>through_SY2.csv;<br>activity_details_SY3_<br>beyond.csv</td><td>Mean annual walking frequency before age four (0–2): never/no walking<br>reported=0, less than daily=1, daily or more=2. SY3+ uses on/off-leash<br>activity categories; maximum per dog-year, then mean across observed years.</td></tr>
    <tr><td>early_walk_intensity</td><td>Predictor</td><td>activity_details_<br>through_SY2.csv;<br>activity_details_SY3_<br>beyond.csv</td><td>Mean annual maximum of walking frequency score × pace score before age four<br>(0–10). Pace: slow=1, average=2, brisk=3, jog=4, run=5. Ordinal proxy;<br>excludes duration.</td></tr>
    <tr><td>early_off_leash_<br>frequency</td><td>Predictor</td><td>activity_details_<br>through_SY2.csv;<br>activity_details_SY3_<br>beyond.csv</td><td>Mean annual off-leash frequency before age four (0–2). Through SY2: overall<br>walk frequency score when walk_without_leash=1, otherwise 0 for known<br>negative responses. SY3+: off-leash activity frequency, no reported<br>off-leash activity=0 in observed surveys; maximum per dog-year. Earlier<br>proxy may overestimate frequency.</td></tr>
    <tr><td>early_swim_fraction</td><td>Predictor</td><td>activity_swim.csv</td><td>Fraction of observed study years before age four with any swimming; annual<br>maximum of indicator.</td></tr>
    <tr><td>early_cold_swim_<br>fraction</td><td>Predictor</td><td>activity_swim.csv</td><td>Fraction of observed study years before age four with cold-water swimming;<br>annual maximum of indicator.</td></tr>
    <tr><td>early_warm_swim_<br>fraction</td><td>Predictor</td><td>activity_swim.csv</td><td>Fraction of observed study years before age four with warm-water swimming;<br>annual maximum of indicator.</td></tr>
    <tr><td>early_primary_<br>lifestyle_companion/pet</td><td>Predictor</td><td>lifestyle.csv</td><td>Fraction of years with observed primary lifestyle records before age four<br>indicating companion/pet. Annual maximum then mean; denominator is years<br>with records for this role.</td></tr>
    <tr><td>early_primary_<br>lifestyle_obedience</td><td>Predictor</td><td>lifestyle.csv</td><td>Fraction of years with observed primary lifestyle records before age four<br>indicating obedience. Annual maximum then mean; denominator is years with<br>records for this role.</td></tr>
    <tr><td>early_primary_<br>lifestyle_therapy dog</td><td>Predictor</td><td>lifestyle.csv</td><td>Fraction of years with observed primary lifestyle records before age four<br>indicating therapy dog. Annual maximum then mean; denominator is years with<br>records for this role.</td></tr>
    <tr><td>early_primary_<br>lifestyle_agility</td><td>Predictor</td><td>lifestyle.csv</td><td>Fraction of years with observed primary lifestyle records before age four<br>indicating agility. Annual maximum then mean; denominator is years with<br>records for this role.</td></tr>
    <tr><td>early_primary_<br>lifestyle_hunting</td><td>Predictor</td><td>lifestyle.csv</td><td>Fraction of years with observed primary lifestyle records before age four<br>indicating hunting. Annual maximum then mean; denominator is years with<br>records for this role.</td></tr>
    <tr><td>early_primary_<br>lifestyle_field trials</td><td>Predictor</td><td>lifestyle.csv</td><td>Fraction of years with observed primary lifestyle records before age four<br>indicating field trials. Annual maximum then mean; denominator is years<br>with records for this role.</td></tr>
    <tr><td>early_primary_<br>lifestyle_show</td><td>Predictor</td><td>lifestyle.csv</td><td>Fraction of years with observed primary lifestyle records before age four<br>indicating show. Annual maximum then mean; denominator is years with<br>records for this role.</td></tr>
    <tr><td>early_primary_<br>lifestyle_service dog</td><td>Predictor</td><td>lifestyle.csv</td><td>Fraction of years with observed primary lifestyle records before age four<br>indicating service dog. Annual maximum then mean; denominator is years with<br>records for this role.</td></tr>
    <tr><td>early_primary_<br>lifestyle_dog athlete</td><td>Predictor</td><td>lifestyle.csv</td><td>Fraction of years with observed primary lifestyle records before age four<br>indicating dog athlete. Annual maximum then mean; denominator is years with<br>records for this role.</td></tr>
    <tr><td>early_primary_<br>lifestyle_breeder</td><td>Predictor</td><td>lifestyle.csv</td><td>Fraction of years with observed primary lifestyle records before age four<br>indicating breeder. Annual maximum then mean; denominator is years with<br>records for this role.</td></tr>
    <tr><td>early_primary_<br>lifestyle_other</td><td>Predictor</td><td>lifestyle.csv</td><td>Fraction of years with observed primary lifestyle records before age four<br>indicating a category outside the ten named categories. Annual maximum then<br>mean; denominator is years with records for this role.</td></tr>
    <tr><td>early_secondary_<br>lifestyle_companion/pet</td><td>Predictor</td><td>lifestyle.csv</td><td>Fraction of years with observed secondary lifestyle records before age four<br>indicating companion/pet. Annual maximum then mean; denominator is years<br>with records for this role.</td></tr>
    <tr><td>early_secondary_<br>lifestyle_obedience</td><td>Predictor</td><td>lifestyle.csv</td><td>Fraction of years with observed secondary lifestyle records before age four<br>indicating obedience. Annual maximum then mean; denominator is years with<br>records for this role.</td></tr>
    <tr><td>early_secondary_<br>lifestyle_therapy dog</td><td>Predictor</td><td>lifestyle.csv</td><td>Fraction of years with observed secondary lifestyle records before age four<br>indicating therapy dog. Annual maximum then mean; denominator is years with<br>records for this role.</td></tr>
    <tr><td>early_secondary_<br>lifestyle_agility</td><td>Predictor</td><td>lifestyle.csv</td><td>Fraction of years with observed secondary lifestyle records before age four<br>indicating agility. Annual maximum then mean; denominator is years with<br>records for this role.</td></tr>
    <tr><td>early_secondary_<br>lifestyle_hunting</td><td>Predictor</td><td>lifestyle.csv</td><td>Fraction of years with observed secondary lifestyle records before age four<br>indicating hunting. Annual maximum then mean; denominator is years with<br>records for this role.</td></tr>
    <tr><td>early_secondary_<br>lifestyle_field trials</td><td>Predictor</td><td>lifestyle.csv</td><td>Fraction of years with observed secondary lifestyle records before age four<br>indicating field trials. Annual maximum then mean; denominator is years<br>with records for this role.</td></tr>
    <tr><td>early_secondary_<br>lifestyle_show</td><td>Predictor</td><td>lifestyle.csv</td><td>Fraction of years with observed secondary lifestyle records before age four<br>indicating show. Annual maximum then mean; denominator is years with<br>records for this role.</td></tr>
    <tr><td>early_secondary_<br>lifestyle_service dog</td><td>Predictor</td><td>lifestyle.csv</td><td>Fraction of years with observed secondary lifestyle records before age four<br>indicating service dog. Annual maximum then mean; denominator is years with<br>records for this role.</td></tr>
    <tr><td>early_secondary_<br>lifestyle_dog athlete</td><td>Predictor</td><td>lifestyle.csv</td><td>Fraction of years with observed secondary lifestyle records before age four<br>indicating dog athlete. Annual maximum then mean; denominator is years with<br>records for this role.</td></tr>
    <tr><td>early_secondary_<br>lifestyle_breeder</td><td>Predictor</td><td>lifestyle.csv</td><td>Fraction of years with observed secondary lifestyle records before age four<br>indicating breeder. Annual maximum then mean; denominator is years with<br>records for this role.</td></tr>
    <tr><td>early_secondary_<br>lifestyle_other</td><td>Predictor</td><td>lifestyle.csv</td><td>Fraction of years with observed secondary lifestyle records before age four<br>indicating a category outside the ten named categories. Annual maximum then<br>mean; denominator is years with records for this role.</td></tr>
    <tr><td>early_weight_lb</td><td>Predictor</td><td>exam_physical.csv</td><td>Mean weight in pounds; non-lb records excluded across available exams<br>before age four.</td></tr>
    <tr><td>early_height_in</td><td>Predictor</td><td>exam_physical.csv</td><td>Mean height in inches; non-inch records excluded across available exams<br>before age four.</td></tr>
    <tr><td>early_bcs</td><td>Predictor</td><td>exam_physical.csv</td><td>Mean Purina body condition score across available exams before age four.</td></tr>
    <tr><td>early_body_fat_index</td><td>Predictor</td><td>exam_physical.csv</td><td>Mean body fat index across available exams before age four.</td></tr>
    <tr><td>early_pulse</td><td>Predictor</td><td>exam_physical.csv</td><td>Mean pulse across available exams before age four.</td></tr>
    <tr><td>early_temperature</td><td>Predictor</td><td>exam_physical.csv</td><td>Mean recorded temperature across available exams before age four.</td></tr>
    <tr><td>early_respiratory_rate</td><td>Predictor</td><td>exam_physical.csv</td><td>Mean respiratory rate in breaths/minute; other categories excluded across<br>available exams before age four.</td></tr>
    <tr><td>early_dehydrated_<br>percent</td><td>Predictor</td><td>exam_physical.csv</td><td>Mean recorded dehydration percentage across available exams before age<br>four.</td></tr>
    <tr><td>early_overhydrated_<br>percent</td><td>Predictor</td><td>exam_physical.csv</td><td>Mean recorded overhydration percentage across available exams before age<br>four.</td></tr>
    <tr><td>early_abnormal_<br>appetite_fraction</td><td>Predictor</td><td>exam_physical.csv</td><td>Fraction of exams before age four with reduced or increased appetite among<br>recognized positive/negative responses.</td></tr>
    <tr><td>early_abnormal_<br>attitude_fraction</td><td>Predictor</td><td>exam_physical.csv</td><td>Fraction of exams before age four with agitated or lethargic attitude among<br>recognized positive/negative responses.</td></tr>
    <tr><td>early_abnormal_feces_<br>fraction</td><td>Predictor</td><td>exam_physical.csv</td><td>Fraction of exams before age four with abnormal feces among recognized<br>positive/negative responses.</td></tr>
    <tr><td>early_abnormal_<br>urination_fraction</td><td>Predictor</td><td>exam_physical.csv</td><td>Fraction of exams before age four with abnormal urination among recognized<br>positive/negative responses.</td></tr>
    <tr><td>early_abnormal_<br>hydration_fraction</td><td>Predictor</td><td>exam_physical.csv</td><td>Fraction of exams before age four with dehydrated or overhydrated status<br>among recognized positive/negative responses.</td></tr>
    <tr><td>early_panting_fraction</td><td>Predictor</td><td>exam_physical.csv</td><td>Fraction of exams before age four with panting (&gt;60 breaths/minute) among<br>recognized positive/negative responses.</td></tr>
    <tr><td>early_capillary_refill_<br>ge3_fraction</td><td>Predictor</td><td>exam_physical.csv</td><td>Fraction of exams before age four with capillary refill coded as 3 seconds<br>or longer among recognized positive/negative responses.</td></tr>
    <tr><td>early_exam_observations</td><td>Predictor</td><td>exam_physical.csv</td><td>Number of physical exams before age four.</td></tr>
    <tr><td>early_condition_dental</td><td>Predictor</td><td>conditions_summary.csv;<br>lifestyle.csv</td><td>Maximum annual dental indicator (0/1) before age four; annual report date<br>proxied by last lifestyle survey date before age 4; complete condition rows<br>only.</td></tr>
    <tr><td>early_condition_ear_<br>nose_throat</td><td>Predictor</td><td>conditions_summary.csv;<br>lifestyle.csv</td><td>Maximum annual ear_nose_throat indicator (0/1) before age four; annual<br>report date proxied by last lifestyle survey date before age 4; complete<br>condition rows only.</td></tr>
    <tr><td>early_condition_skin</td><td>Predictor</td><td>conditions_summary.csv;<br>lifestyle.csv</td><td>Maximum annual skin indicator (0/1) before age four; annual report date<br>proxied by last lifestyle survey date before age 4; complete condition rows<br>only.</td></tr>
    <tr><td>early_condition_eye</td><td>Predictor</td><td>conditions_summary.csv;<br>lifestyle.csv</td><td>Maximum annual eye indicator (0/1) before age four; annual report date<br>proxied by last lifestyle survey date before age 4; complete condition rows<br>only.</td></tr>
    <tr><td>early_condition_<br>gastrointestinal</td><td>Predictor</td><td>conditions_summary.csv;<br>lifestyle.csv</td><td>Maximum annual gastrointestinal indicator (0/1) before age four; annual<br>report date proxied by last lifestyle survey date before age 4; complete<br>condition rows only.</td></tr>
    <tr><td>early_condition_<br>musculoskeletal</td><td>Predictor</td><td>conditions_summary.csv;<br>lifestyle.csv</td><td>Maximum annual musculoskeletal indicator (0/1) before age four; annual<br>report date proxied by last lifestyle survey date before age 4; complete<br>condition rows only.</td></tr>
    <tr><td>early_condition_<br>infectious</td><td>Predictor</td><td>conditions_summary.csv;<br>lifestyle.csv</td><td>Maximum annual infectious indicator (0/1) before age four; annual report<br>date proxied by last lifestyle survey date before age 4; complete condition<br>rows only.</td></tr>
    <tr><td>early_condition_<br>reproductive</td><td>Predictor</td><td>conditions_summary.csv;<br>lifestyle.csv</td><td>Maximum annual reproductive indicator (0/1) before age four; annual report<br>date proxied by last lifestyle survey date before age 4; complete condition<br>rows only.</td></tr>
    <tr><td>early_condition_other</td><td>Predictor</td><td>conditions_summary.csv;<br>lifestyle.csv</td><td>Maximum annual other indicator (0/1) before age four; annual report date<br>proxied by last lifestyle survey date before age 4; complete condition rows<br>only.</td></tr>
    <tr><td>early_condition_cardio</td><td>Predictor</td><td>conditions_summary.csv;<br>lifestyle.csv</td><td>Maximum annual cardio indicator (0/1) before age four; annual report date<br>proxied by last lifestyle survey date before age 4; complete condition rows<br>only.</td></tr>
    <tr><td>early_condition_<br>endocrine</td><td>Predictor</td><td>conditions_summary.csv;<br>lifestyle.csv</td><td>Maximum annual endocrine indicator (0/1) before age four; annual report<br>date proxied by last lifestyle survey date before age 4; complete condition<br>rows only.</td></tr>
    <tr><td>early_condition_<br>hematologic</td><td>Predictor</td><td>conditions_summary.csv;<br>lifestyle.csv</td><td>Maximum annual hematologic indicator (0/1) before age four; annual report<br>date proxied by last lifestyle survey date before age 4; complete condition<br>rows only.</td></tr>
    <tr><td>early_condition_nervous</td><td>Predictor</td><td>conditions_summary.csv;<br>lifestyle.csv</td><td>Maximum annual nervous indicator (0/1) before age four; annual report date<br>proxied by last lifestyle survey date before age 4; complete condition rows<br>only.</td></tr>
    <tr><td>early_condition_urinary</td><td>Predictor</td><td>conditions_summary.csv;<br>lifestyle.csv</td><td>Maximum annual urinary indicator (0/1) before age four; annual report date<br>proxied by last lifestyle survey date before age 4; complete condition rows<br>only.</td></tr>
    <tr><td>early_condition_<br>neoplasia</td><td>Predictor</td><td>conditions_summary.csv;<br>lifestyle.csv</td><td>Maximum annual neoplasia indicator (0/1) before age four; annual report<br>date proxied by last lifestyle survey date before age 4; complete condition<br>rows only.</td></tr>
    <tr><td>condition_category_<br>count_age_9_10</td><td>Outcome (unweighted)</td><td>conditions_summary.csv;<br>lifestyle.csv</td><td>Sum of 15 category indicators (annual maxima across age 9 to &lt;10); range<br>0–15; missing if no qualifying report or died before nine.</td></tr>
    <tr><td>weighted_condition_<br>score_age_9_10</td><td>Outcome</td><td>conditions_summary.csv;<br>lifestyle.csv</td><td>Weighted sum of the same 15 indicators using approved weights 1–3; range<br>0–33; missing if no qualifying report or died before nine.</td></tr>
    <tr><td>survived_to_age_9</td><td>Outcome</td><td>dog_profile.csv;<br>activity_details_<br>through_SY2.csv;<br>activity_details_SY3_<br>beyond.csv;<br>activity_swim.csv;<br>lifestyle.csv;<br>exam_physical.csv</td><td>1 = recorded death or observation at/after ninth birthday; 0 = recorded<br>death before ninth birthday; missing if unconfirmed.</td></tr>
    <tr><td>survived_to_age_9_<br>extended</td><td>Outcome</td><td>dog_profile.csv;<br>activity_details_<br>through_SY2.csv;<br>activity_details_SY3_<br>beyond.csv;<br>activity_swim.csv;<br>lifestyle.csv;<br>exam_physical.csv</td><td>Confirmed survival supplemented by withdrawal or inactivity dates at/after<br>ninth birthday for dogs with corresponding non-deceased status; assumes<br>dates represent live participation. Confirmed early deaths take precedence.</td></tr>
    <tr><td>no_reported_death_<br>before_9</td><td>Outcome (sensitivity)</td><td>dog_profile.csv</td><td>1 = no recorded death before ninth birthday; 0 = recorded death before<br>ninth birthday. Includes unknown survival as 1; not confirmed survival.</td></tr>
    <tr><td>died_before9</td><td>Cohort flag</td><td>dog_profile.csv</td><td>True if recorded death before ninth birthday; false otherwise (including<br>unknown death date). Not a predictor.</td></tr>
    <tr><td>enrolled_before4</td><td>Cohort flag</td><td>dog_profile.csv</td><td>True if enrollment before fourth birthday.</td></tr>
    <tr><td>died_before4</td><td>Cohort flag</td><td>dog_profile.csv</td><td>True if recorded death before fourth birthday; false otherwise, not proof<br>of survival.</td></tr>
    <tr><td>activity_level_age_9_10</td><td>Outcome</td><td>activity_details_<br>through_SY2.csv;<br>activity_details_SY3_<br>beyond.csv</td><td>Mean annual activity score at age 9 to &lt;10: Little=1, Moderate=2, Very<br>active=3; missing if no qualifying score or died before nine.</td></tr>
  </tbody>
</table>
