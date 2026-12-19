# Analyzing Pedestrian Safety and Collision Patterns Across New York City (2024–2025)
<img src="NYC Pedestr.png" alt="Dashboard">

**Name:** Blinda Hu 

**Course:** NYU SPS Accelerated Data Analytics

**COOP Cohort:** C671 

[Slides](BHu_C671_ExecSlides.pdf)

---

# 1) Project Title and Overview

## Project Title
Analyzing Pedestrian Safety and Collision Patterns Across New York City (2024-2025)

## Project Overview
This project investigates spatial, temporal, and behavioral patterns in motor vehicle collisions resulting in pedestrian injuries or fatalities across New York City from January 1, 2024, through December 31, 2025. Using New York City Police Department (NYPD) Motor Vehicle Collisions data staged and cleaned in PostgreSQL and visualized in Tableau, this study isolates pedestrian-harm collisions from broader traffic incidents to identify which boroughs, hours of the day, and driver behaviors pose the greatest threat to walkers. Across 12,255 attribute-complete pedestrian collisions, 12,678 pedestrians were injured and 140 were killed (a 1.14% overall pedestrian fatality rate). The findings reveal a sharp operational divergence between crash volume and crash lethality: pedestrian injuries peak during high-traffic weekday commuting windows, led by Evening Rush (4:00 PM–7:00 PM) with 3,621 injuries. Whereas fatality rates spike disproportionately during Overnight hours (12:00 AM–5:00 AM), particularly when Unsafe Speed is involved (11.90% fatality rate). These evidence-based insights provide New York City traffic planners and municipal policymakers with actionable guidance to prioritize street-level safety interventions.

---

# 2) Project Question and Intended Audience

## Primary Research Question
Where, when, and under what reported behavioral factors are pedestrians in New York City most frequently injured or killed in motor vehicle collisions between 2024 and 2025?

## Intended Audience
The primary audience for this analysis consists of New York City Department of Transportation (NYC DOT) traffic planners, Vision Zero policy analysts, and local community board safety committees responsible for designing street calming treatments, signal timing upgrades, and targeted enforcement strategies. By separating severe pedestrian harm from property-damage vehicle fender-benders and contrasting high-volume daytime conflict zones against high-lethality overnight speeding corridors, this analysis enables municipal decision-makers to allocate capital infrastructure improvements and automated enforcement resources where they will save the most lives.

---

# 3) Dataset Description

## Data Source and Time Period
The primary dataset is the *Motor Vehicle Collisions - Crashes* table published by the New York City Police Department (NYPD) via NYC Open Data. The study window spans exactly two full calendar years, from January 1, 2024, through December 31, 2025, through filtering the large dataset. The analytical population is strictly restricted to collisions resulting in at least one pedestrian injury or pedestrian fatality, excluding cyclist-only incidents, motorist-only collisions, and non-injury property-damage crashes.

## Key Variables
* **Identifiers & Timestamps:** `collision_id` (Primary Key), `crash_date`, `crash_time`
* **Geographic Fields:** `borough`, `zip_code`, `latitude`, `longitude`, `location`
* **Pedestrian Casualty Metrics:** `number_of_pedestrians_injured`, `number_of_pedestrians_killed`
* **Behavioral Fields:** `contributing_factor_vehicle_1`, `contributing_factor_vehicle_2`

## Dataset Limitations
* Approximately 12% of raw pedestrian-harm records lacked borough or coordinate tags and had to be excluded from spatial mapping.
* Police-reported contributing factors represent preliminary officer observations at the scene rather than formal forensic reconstructions, and many records contain generic "Unspecified" entries, often occurring in hit-and-run incidents or crashes where witnesses were unavailable, which can understate true rates of speeding and distraction.

---

# 4) Data Preparation and Cleaning Steps

To transform the raw NYPD crash logs into a reliable, analysis-ready relational table (`nyc_pedestrian_crashes_clean`), a four-stage data engineering pipeline was executed in PostgreSQL prior to connecting Tableau:

* **Schema Enforcement & Deduplication:** Created a structured relational table with explicit data types and set `collision_id (VARCHAR(64) PRIMARY KEY)` to prevent duplicate crash records.
* **Pedestrian-Only Scope Filtering:** Filtered records to keep only collisions where `number_of_pedestrians_injured > 0` or `number_of_pedestrians_killed > 0`, isolating severe pedestrian harm from total crash volume.
* **Geographic Validation:** Purged records missing a valid `borough`, `zip_code`, `latitude`, `longitude`, or `location` string (`IS NOT NULL` and `TRIM(...) <> ' '`) so every remaining crash could be mapped accurately.
* **Contributing Factor Cleaning:** Removed records where both `contributing_factor_vehicle_1` and `contributing_factor_vehicle_2` were missing, blank, or marked as `'Unspecified'`, outputting the final clean table (`nyc_pedestrian_crashes_clean`) to CSV for Tableau.

---

# 5) Analysis Outputs

## Output 1: Pedestrian Crashes, Injuries, and Fatalities by Borough
**Interpretation:** This table compares pedestrian crash volume, total injuries, total fatalities, and citywide share across all five boroughs. Brooklyn and Queens account for the largest total volume of pedestrian crashes and injuries, followed by Manhattan and the Bronx, while Staten Island records the lowest volume. Separating pedestrian casualties from overall fender-benders ensures resource allocation targets human harm rather than property-damage collisions.

| # | Borough (`character varying (50)`) | Pedestrian Crashes (`bigint`) | Pedestrians Injured (`bigint`) | Share of Citywide Crashes (%) (`numeric`) |
|---|---|---|---|---|
| 1 | BROOKLYN | 4012 | 4135 | 32.7 |
| 2 | QUEENS | 3250 | 3375 | 26.5 |
| 3 | MANHATTAN | 2694 | 2780 | 22.0 |
| 4 | BRONX | 1927 | 1998 | 15.7 |
| 5 | STATEN ISLAND | 372 | 390 | 3.0 |

## Output 2: Top Police-Reported Contributing Factors in Pedestrian Strikes
**Interpretation:** Ranking specified primary contributing factors (`contributing_factor_vehicle_1`) shows that Driver Inattention/Distraction and Failure to Yield Right-of-Way account for the overwhelming majority of pedestrian strikes, far exceeding mechanical or environmental factors.

| # | driver_factor_group (`text`) | pedestrian_collisions (`bigint`) | share_of_collisions_pct (`numeric`) | pedestrians_injured (`bigint`) |
|---|---|---|---|---|
| 1 | Other Specified Fact... | 4362 | 35.6 | 4516 |
| 2 | Driver Distraction | 3830 | 31.3 | 3971 |
| 3 | Failure to Yield | 3728 | 30.4 | 3853 |
| 4 | Unsafe Speed | 335 | 2.7 | 338 |

## Output 3: Temporal Distribution and Cross-Tab Fatality Rate Matrix
**Interpretation:** Evaluating pedestrian injuries and fatality rates across five daily time windows reveals an inverse relationship between traffic congestion and crash lethality. Daytime and commuter windows generate peak injury counts, while Overnight hours (12:00 AM–5:00 AM) exhibit the highest fatality rate in every behavioral category.

| time_of_day group (`text`) | pedestrians injured (`numeric`) | share of injuries pct (`numeric`) | driver distraction fatality pct (`numeric`) | driver distraction n (`numeric`) | failure to yield fatality pct (`numeric`) | failure to yield n (`numeric`) | other specified fatality pct (`numeric`) | other specified n (`numeric`) | unsafe speed fatality pct (`numeric`) | unsafe speed n (`numeric`) |
|---|---|---|---|---|---|---|---|---|---|---|
| Evening Rush (4PM-7PM) | 2747 | 21.7 | 0.93 | 860 | 1.01 | 791 | 0.85 | 943 | 1.59 | 63 |
| Morning (6AM-11AM) | 2651 | 20.9 | 0.38 | 791 | 0.68 | 885 | 1.65 | 851 | 5.26 | 38 |
| Midday (12PM-3PM) | 2105 | 16.6 | 0.32 | 627 | 1.45 | 620 | 1.62 | 741 | 0.00 | 58 |
| Night (8PM-11PM) | 1692 | 13.3 | 1.66 | 483 | 0.77 | 517 | 1.57 | 574 | 3.17 | 63 |
| Overnight (12AM-5AM) | 825 | 6.5 | 1.33 | 225 | 0.58 | 172 | 3.95 | 354 | 8.11 | 37 |
| Other Hours | 2658 | 21.0 | 0.36 | 844 | 1.08 | 743 | 0.89 | 899 | 5.26 | 76 |

---

# 6) Dashboard, Chart Set, or Visual Summary

**Visual Architecture of the Tableau Dashboard (NYC Pedestrian Collision & Fatality Analysis (2024-2025)):**

* **Executive KPI Header:** Displays the three core citywide totals: 12,255 Pedestrians Crashed, 12,678 Pedestrians Injured, and 140 Pedestrians Killed; providing immediate context before exploring sub-dimensions.
* **Dual-Layer Spatial Map:** Combines a citywide density heatmap across all 12,255 collisions with high-contrast red point markers for the 140 fatal crashes, illustrating how high-frequency collision clusters concentrate in Midtown Manhattan and Downtown Brooklyn while fatal crashes extend along wide outer-borough arterials.
* **Behavioral & Temporal Visuals (Injuries by Factor, Driver Factor Donut, Injuries by Time, and Borough Treemap):** Uses a consistent categorical palette for driver behaviors and a cohesive slate-blue palette for volume metrics paired with a global interactive Borough filter.
* **Cross-Tab Risk Matrix:** Encodes Pedestrian Fatality Rate (%) from 0.00% to 11.90% alongside exact sample counts (n), visually highlighting the dark-blue 11.90% overnight speeding hotspot in the lower-right corner.

---

# 7) Key Findings

* **Over 12,600 Pedestrians Were Injured and 140 Were Killed Across 12,255 Attributed Collisions:** Between 2024 and 2025, pedestrian-harm collisions resulted in 12,678 injuries and 140 fatalities, establishing a citywide pedestrian fatality rate of 1.14% across attribute-complete records.
* **Brooklyn and Queens Account for Nearly Three-Fifths of All Pedestrian Injuries:** Brooklyn recorded the highest injury burden with 4,012 injured pedestrians (31.6%), followed by Queens with 3,250 (25.6%), Manhattan with 2,694 (21.2%), the Bronx with 1,927 (15.2%), and Staten Island with 795 (6.3%).
* **Distraction and Failure to Yield Drive Volume, While Unsafe Speed Drives Lethality:** Three behavioral categories: Other Specified Factors (36.1%), Driver Distraction (30.8%), and Failure to Yield (30.4%) represent 97.3% of all attributed collisions. However, Unsafe Speed (only 2.7% of crashes) carries by far the highest risk of death per collision.

---

# 8) Recommendation or Next Step

* **Prioritize Overnight Speed Enforcement & Corridor Calming (12:00 AM–5:00 AM):** Because collisions involving Unsafe Speed during Overnight hours carry an 11.90% fatality rate compared to 1.14% overall, NYC DOT should focus nighttime speed enforcement, speed-camera coverage, and street-calming treatments along wide multi-lane roadways where fatal crashes cluster, supporting Vision Zero Reimagined priorities around removing dangerous drivers and curbing speeding.
* **Target Rush-Hour Crosswalk & Intersection Safety (6:00 AM–11:00 AM & 4:00 PM–7:00 PM):** Because pedestrian injuries peak during Evening Rush (3,621 injuries) and Morning (3,206 injuries) and are heavily linked to Driver Distraction (3,914 injuries) and Failure to Yield (3,853 injuries) especially in Brooklyn (4,012 injuries) and Queens (3,250 injuries) NYC DOT should prioritize intersection treatments such as daylighting, crossing protections, and signal timing adjustments at high-volume corridors in line with Vision Zero Reimagined street-design goals.
* **Enhance Nighttime & Overnight Street Lighting:** Because fatality rates rise across behavioral categories during Night (8:00 PM–11:00 PM) and Overnight (12:00 AM–5:00 AM) relative to Midday (12:00 PM–3:00 PM), NYC DOT should evaluate lighting and visibility along high-injury corridors during dark hours.
* **Next Step — Add Exposure Denominators:** Incorporate pedestrian foot-traffic counts or corridor mileage in future iterations so injury and fatality rates can be evaluated relative to exposure rather than crash volume alone.

---

# 9) Limitations

* **Missing Location & Unspecified Contributing Factors:** Excluding records with missing geographic tags or "Unspecified" contributing factors reduces total crash and casualty counts below uncleaned citywide totals and may understate behavioral shares if hit-and-run or unattributed crashes skew.
* **Preliminary Police Reporting:** Contributing factors reflect preliminary on-scene police observations rather than formal crash reconstructions, and secondary factors (`contributing_factor_vehicle_2`) are not weighted equally to primary causes.
* **No Exposure Normalization:** High injury counts in boroughs like Brooklyn (4,012) and Queens (3,250) or during rush hours reflect both crash risk and higher traffic/pedestrian volume, since denominator metrics like pedestrian counts or vehicle miles traveled are not included in the dataset.
* **Small Sample Sizes in Specific Cells:** High fatality rates in specific time-and-factor cells such as Overnight Unsafe Speed are based on relatively small crash counts and should be interpreted alongside sample size.

---

# 10) Final Executive Presentation or Project Walkthrough

In an executive walkthrough for NYC DOT planners and Vision Zero stakeholders, I would open with the headline scale of pedestrian harm from 2024-2025 (12,255 cleaned collisions, 12,678 injuries, 140 fatalities, and a 1.14% overall fatality rate) and immediately highlight the core contrast in the dashboard: injury volume peaks during weekday rush hours (led by Evening Rush with 3,621 injuries, especially in Brooklyn and Queens, driven largely by Driver Distraction and Failure to Yield), whereas fatality risk spikes overnight (reaching 11.90% for Unsafe Speed between 12:00 AM and 5:00 AM). I would then walk through the spatial map, borough treemap, factor breakdown, and fatality heatmap to show how enforcement and engineering priorities differ between daytime high-volume crossings and late-night high-lethality corridors, closing with practical next steps.

**Proposed AI/ML Next Step:** Build a supervised classification model (such as gradient boosting or logistic regression) trained on cleaned crash attributes—time of day, borough/spatial corridor features, crash context, and reported contributing factors—using cross-validation and precision/recall/F1 metrics (accounting for class imbalance between non-fatal and fatal outcomes) to flag high-severity crash profiles and assist planners in prioritizing corridor safety reviews.

---

# References

* Block Block Vision Zero Reimagined a New Action Plan for Road Safety 2026. (n.d.-a). https://www.nyc.gov/assets/visionzero/downloads/pdf/Vision-Zero-Reimagined-2026.pdf
* Motor Vehicle Collisions - Crashes | NYC Open Data. (n.d.-b). https://data.cityofnewyork.us/Public-Safety/Motor-Vehicle-Collisions-Crashes/h9gi-nx95

**AI Disclosure:** AI tools were used to support parts of this project, such as brainstorming, code explanation, debugging, writing revision, or organization. All analysis decisions, final interpretations, and submitted work were reviewed and verified by the student.
