# garmin-physical-activity-analysis
Multi-year Garmin Fenix 6X Pro fitness analysis (2021–2024) using Excel and Power BI.
# Portfolio Project One: Physical Activity in View (2021–2024)
**Date:** December 26, 2026  
**Tools Used:** Microsoft Excel (Data Cleaning, `COUNTIFS`/`SUMIFS`/`AVERAGEIFS`/`MAXIFS`, Data Visualization), Power BI  
**Dataset:** Personal Garmin Fenix 6X Pro Telemetry (`n = 457` cleaned activities)

---

## 1. Introduction & Business Questions
I exported my personal activity history from Garmin Connect into an Excel CSV file covering January 2021 (when I purchased my Garmin Fenix 6X Pro) through May 2026. To evaluate multi-year fitness trends across full calendar years, I formulated six core research questions:

1. **Road Cycling Volume & Output:** Which year for road cycling had the most rides, calories burned, and miles?
2. **Road Cycling Baseline:** What was my average road cycling miles per year?
3. **Mountain Biking Volume & Technical Skill:** Which year had the most mountain biking events, and which year had the most miles? Which year had better performance in Grit and Flow?
4. **Trail Running Mechanics:** What was my average cadence and max cadence for trail running each year?
5. **Cross-Training & General Fitness:** What was my average number of activity sessions per year, combining Strength Training, HIIT, Cardio, Gym & Fitness Equipment, Other, Yoga, Walking, Hiking, Treadmill Running, and Swimming?
6. **The Overall Verdict:** Overall, which year was my best in being physically active?

---

## 2. Data Cleaning & Methodology
Before conducting any analysis, I created a backup copy of the raw export and performed a thorough, year-by-year data audit to ensure accuracy and consistency:

* **Timeframe Scoping:** Excluded 2025 and 2026 records because activity during that period was not representative of typical multi-year patterns, focusing the analysis on four complete calendar years (`2021–2024`).
* **Feature Selection & Privacy:** Removed 15+ irrelevant telemetry columns (`Favorites`, `Decompression`, `Stress` metrics, `Lap` metrics, `Respiration`, `Temperature`, `Sets/Reps`, `Steps`, `Total Strokes`, `Aerobic TE`, `Average/Best Pace`, `Average Stride Length`, and `Heart Rate` metrics) that were outside the scope of the research questions or contained personal health data.
* **Null & Character Standardization:** Replaced Garmin's `--` and `::` text placeholders with true blank cells so Excel formulas (`AVERAGEIFS`, `MAXIFS`) would process numeric fields accurately.
* **Sensor & Hardware Validation:** Corrected a mislabeled duplicate cadence header to `Avg/Max Cycling Cadence`, then excluded the column entirely because no dedicated cycling cadence sensor was used during 2021–2024, making wrist-based cycling cadence unreliable.
* **Multi-Device Deduplication:** Audited `Activity Type` and `Date` year-by-year to remove duplicate rides recorded simultaneously on my Garmin Fenix 6X Pro and Garmin Edge 130 (**6 duplicates in 2022, 35 in 2023, and 7 in 2024**). Retained the Fenix 6X Pro entries for superior heart-rate-based calorie accuracy.
* **Partial & Split Recordings:** Removed 1 accidental partial recording (`0.45 miles` out of an `8.87-mile` ride) and merged 2 consecutive Trail Running rows (`rows 370–371`) recorded on the same day and trail into a single session.
* **Activity Type Standardization & Filtering:**
  * Filtered out 3 non-exercise household chores logged under `Walking` (2 for raking leaves, 1 for cleaning house), while retaining intentional recreational sports like ice skating under `Other`.
  * Standardized 2 standalone 2022 entries labeled `"Road Cycling"` (recorded prior to owning the Edge 130) to `"Cycling"` to match the rest of the dataset.
  * Audited `"Other"` to verify no mislabeled road or mountain bike rides were hidden inside general workouts.
* **Feature Engineering:** Extracted a dedicated `Year` column (`Column C`) from the timestamped `Date` field to enable multi-year aggregation.

---

## 3. Key Insights & Verdict

### Road Cycling Summary
* **Key Findings:** **2022** had the highest ride frequency with **84 rides** (just ahead of 2024's **81 rides**), while **2024** led in both total distance (**1,130 miles**) and total calories burned (**40,676 calories**). Over all four years, my baseline averaged **938 road-cycling miles per year**.
* **Context:** In 2022, landing a new job with better work-life balance allowed me to get home before sunset and ride frequently. By 2024, joining a local cycling group shifted my riding toward longer group routes—pushing total mileage and calorie burn past 2022 even with three fewer rides.

| Road Cycling | 2021 | 2022 | 2023 | 2024 | Total |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Total Rides** | 68 | 84 | 62 | 81 | **295** |
| **Total Miles** | 827 | 1,046 | 749 | 1,130 | **3,752** |
| **Total Calories** | 35,688 | 38,293 | 28,915 | 40,676 | **143,572** |
| **Average Miles per Year** | — | — | — | — | **938** |

---

### Mountain Biking Summary
* **Key Findings:** **2021** led in ride volume with **11 events** (`35 miles`), whereas **2023** led in total distance (**39 miles** across just **4 rides**) and peak trail difficulty (**38.45 Avg Grit**). Riding smoothness remained strong in **2022 (2.83 Avg Flow)** and **2023 (3.10 Avg Flow)** before rising to **4.05 Avg Flow** in 2024 *(Note: lower Flow scores indicate smoother riding)*.
* **Context:** Purchasing my mountain bike during a 6-week pandemic furlough in 2021—combined with living minutes from a short local trail—drove high frequency early on. By 2023 and 2024, increased bike confidence led me to longer, more technical sections of the Tahoe Rim Trail, tripling my average distance per ride while maintaining smooth flow. In 2024, a crash on Jack's Valley Trail contributed to the higher Flow score.

| Mountain Biking | 2021 | 2022 | 2023 | 2024 | Total |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Total Rides** | 11 | 4 | 4 | 4 | **23** |
| **Total Miles** | 35 | 20 | 39 | 37 | **130** |
| **Total Calories** | 3,705 | 1,530 | 3,027 | 2,290 | **10,552** |
| **Avg Grit** | 13.29 | 15.75 | 38.45 | 25.70 | — |
| **Avg Flow** | 3.15 | 2.83 | 3.10 | 4.05 | — |

---

### Trail Running Summary
* **Key Findings:** Trail running volume jumped from single exploratory runs (`n = 1`) in 2021 and 2022 to **13 runs** in 2023 and **4 runs** in 2024, establishing a consistent **115 spm average cadence** and a multi-year peak cadence of **247 spm**.
* **Context:** Although running is not my primary sport, meeting an experienced trail runner in 2023 introduced me to dedicated local trails, driving both higher session volume and steady cadence mechanics across 2023 and 2024.

| Trail Running | 2021 | 2022 | 2023 | 2024 | Total |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Total Runs** | 1 | 1 | 13 | 4 | **19** |
| **Total Miles** | 0.23 | 2.28 | 26.32 | 9.03 | **37.86** |
| **Total Calories** | 21 | 429 | 2,867 | 920 | **4,237** |
| **Avg Run Cadence (spm)** | 136 | 55 | 115 | 115 | **105 (4-Yr Mean)** |
| **Max Run Cadence (spm)** | 160 | 238 | 247 | 171 | **247 (Peak)** |

---

### Cross-Training & General Fitness Summary
* **Key Findings:** Combining all non-cycling and non-trail-running workouts yielded **120 total sessions** across four years, averaging **30 sessions per year** (peaking at **43 sessions** in 2022 and dipping to **18 sessions** in 2023).
* **Context & Recommendation:** As road cycling and trail running volume ramped up, general cross-training declined. At 30 sessions per year (less than 1 session per week), this represents a clear opportunity for improvement—targeting 2–3 cross-training sessions per week (~156/year) would build better year-round injury resilience.

| Cross-Training | 2021 | 2022 | 2023 | 2024 | Total |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Strength Training** | 12 | 4 | 0 | 8 | **24** |
| **HIIT** | 0 | 0 | 0 | 1 | **1** |
| **Cardio** | 4 | 4 | 0 | 2 | **10** |
| **Gym & Fitness Equipment** | 1 | 0 | 0 | 2 | **3** |
| **Other** | 3 | 22 | 6 | 5 | **36** |
| **Yoga** | 0 | 3 | 0 | 1 | **4** |
| **Walking** | 5 | 9 | 5 | 6 | **25** |
| **Hiking** | 4 | 1 | 7 | 0 | **12** |
| **Treadmill Running** | 2 | 0 | 0 | 0 | **2** |
| **Swimming** | 3 | 0 | 0 | 0 | **3** |
| **Number of Activities per Year** | **34** | **43** | **18** | **25** | **120** |
| **Avg Sessions per Year** | — | — | — | — | **30** |

---

### Overall Verdict: 2022 Was My Best Year for Physical Activity
* **The Verdict:** While I initially hypothesized that **2024** would take the top spot due to my group cycling mileage, the combined multi-sport data showed **2022 as my most active year overall**—leading in **Total Workouts (132)**, **Total Active Hours (122:58)**, and **Total Calories Burned (48,663)**, with **2024** finishing as a close runner-up (`114 workouts`, `121:30 active hours`, `48,278 calories`, and `1,197 total miles`).
* **Takeaway:** Location convenience and a healthy work-life balance in 2022 proved to be the single biggest driver of consistent, well-rounded physical activity across every fitness category.

| Overall Activity | 2021 | 2022 | 2023 | 2024 | Total |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Total Workouts/Sessions** | 114 | **132** | 97 | 114 | **457** |
| **Total Distance (Miles)** | 889.25 | 1,087.67 | 838.72 | **1,197.22** | **4,012.86** |
| **Total Calories Burned** | 45,881 | **48,663** | 38,366 | 48,278 | **181,188** |
| **Total Active Hours [h:mm:ss]** | 102:52:49 | **122:57:34** | 95:41:44 | 121:30:25 | **443:02:33** |





![Power BI Dashboard](powerbi_dashboard.png)
