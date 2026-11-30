# Comparing Two Drone Delivery Dashboards: Nimbus Express vs. AeroDash

[Author 1 Name], [Author 2 Name], [Author 3 Name], [Author 4 Name]
*ENGR 321: Human Factors Engineering, [Department], [University]* · *Instructor: [Name]*

> **Generated file — do not edit `report/REPORT.md` by hand.** Edit `report/template.md`; the report rebuilds from the data on every push. Numbers in this version: 4 participants, 8 flights, built 2026-11-30 17:12 UTC from commit `e6732da`.

**_Abstract_—This study compared two drone delivery dashboards, Nimbus Express and AeroDash, to see how each one's design affects how quickly operators notice and act on alerts, how well they fly, and how stressed and loaded they feel. In a within-subject study, 4 participants flew a simulated delivery route once with each dashboard while three alerts appeared on the dashboard only: low battery, a wind warning, and a status check. No measure differed significantly between the dashboards at α = .05. [TO COMPLETE: one sentence on the main design recommendation.]**

**_Index Terms_—drone delivery, dashboard design, human factors, alert response, mental workload, heart rate, usability.**

## I. INTRODUCTION

Drone delivery operators watch a fleet dashboard while they fly or supervise, so an alert they miss or notice late can cost a delivery or a drone. We compared two dashboards that show the same information with different designs, Nimbus Express [1] and AeroDash [2]. [TO COMPLETE: one or two sentences on why this matters.]

### A. Research Questions

1. **RQ1 (behavioral):** How quickly and reliably do operators notice and act on alerts with each dashboard, and how well do they fly?
2. **RQ2 (physiological and subjective):** How much stress (heart-rate change from rest), workload (NASA-TLX), and usability (SUS) does each dashboard produce?
3. **RQ3 (groups):** [TO COMPLETE: confirm wording, e.g. Do ENGR 321 classmates, CS majors and esports club members, and other majors differ in performance?]

### B. Hypotheses

- **H1:** [TO COMPLETE, e.g. Alert reaction time will be shorter with (dashboard).]
- **H2:** [TO COMPLETE, e.g. Heart-rate change and NASA-TLX will be lower with (dashboard).]
- **H3:** [TO COMPLETE, e.g. SUS will be higher with (dashboard).]

## II. BACKGROUND AND RELATED WORK

[TO COMPLETE: 3 to 5 sources, about one paragraph each, cited by number in order of first use starting at [3].] Suggested topics: alert design and attention capture in supervisory displays; NASA-TLX [3] and SUS [4] as workload and usability measures; heart rate as a physiological stress indicator; the aesthetic-usability effect; what drone operators need to monitor.

## III. METHODOLOGY

### A. Study Design

Within-subject: every participant flew once with each dashboard. The independent variable is the dashboard (Nimbus Express or AeroDash). Dashboard order was counterbalanced (odd participant IDs used Nimbus first) and the alert order rotated every two participants (1-2-3, 2-3-1, 3-1-2), as assigned automatically by the simulator. Trial 2 used a mirrored copy of the Trial 1 route, so difficulty matched but participants could not reuse a memorized path.

### B. Participants

4 participants took part (2 ENGR 321 classmate, 2 Other major). [TO COMPLETE: recruitment, age range, controller experience.] Each was identified only by a coded ID (P001, P002, …) and signed a consent form (Appendix A).

### C. Apparatus

The simulator (`simulation/drone_sim.html`) is a browser-based 3D city flight built with three.js. The left 64% of the screen shows a chase-camera flight view whose heads-up display deliberately shows only the next gate, altitude, and elapsed time. Battery, wind, and alerts appear **only** on the dashboard panel to the right, styled as either Nimbus Express (light, customer-app style) or AeroDash (dark, analytics style). Participants flew with an Xbox controller (Mode 2), pressing **A** to acknowledge an alert. Heart rate was recorded with an Apple Watch running a Workout, and the screen and the participant's face were recorded during each run. [TO COMPLETE: computer, screen size.]

### D. Task and Alerts

Each trial was a delivery: fly from the depot through numbered gates to the drop point, land, then fly the return gates back to the depot (15 gates in all). Construction walls forced climbs above 30 m and sky bridges between 21 and 28 m had to be flown under. Trials ended on return to the depot or after 8 minutes. Three alerts appeared on the dashboard:

| Alert | When it appears | What the participant must do |
| --- | --- | --- |
| Low battery | Random time between 35 and 170 s | Press A, then land on the nearest green charging pad for 3 s |
| Wind warning | The first time the drone climbs above 31 m after its scheduled slot | Press A, then descend below 30 m |
| Status check | Scheduled slot (about 40, 105, or 170 s, ±8 s) | Press A, then tell the researcher the battery % and next stop |

An alert not acknowledged within 15 s counted as missed.

### E. Procedure

1. Consent, coded ID, Apple Watch Workout started, camera and screen recording connected.
2. Baseline: 3 minutes seated rest for resting heart rate.
3. Practice flight on a short route with no alerts (up to 3 minutes).
4. Trial 1 with the first dashboard, then the NASA-TLX and SUS surveys on screen.
5. Trial 2 with the second dashboard, then the surveys again.

A full-screen SYNC flash at the start and end of every run time-stamps the logs so heart rate and video line up with the simulator's events.

### F. Measures

| Measure | Definition |
| --- | --- |
| Mean alert reaction time (s) | Average time from alert onset to the A press, over the alerts that appeared |
| Low-battery time to charge (s) | Alert onset to finishing the 3 s charge |
| Wind time to descend (s) | Alert onset to dropping below 30 m |
| Missed alerts | Alerts not acknowledged within 15 s |
| Gates passed, collisions, path deviation (m), task time (s) | Flight performance from the simulator log |
| Heart-rate change (bpm) | Mean HR during the flight minus mean HR during baseline rest |
| NASA-TLX (raw, 0–100) | Mean of the six subscales |
| SUS (0–100) | Standard System Usability Scale score |

### G. Analysis

Each measure was compared between dashboards with a two-tailed paired t-test (α = 0.05), Nimbus minus AeroDash, using only participants with values for both dashboards; effect size is d_z (mean difference / SD of differences). A Trial 1 vs. Trial 2 comparison checked for a learning effect. Group means are descriptive only. The analysis is `analysis/analyze.py`, which reproduces the 5_Stats tab of the course analysis workbook.

## IV. RESULTS

4 participants completed 8 trials (sessions Nov 18 to Nov 29, 2026). Data completeness is in Appendix B.

### A. Dashboard Comparison

**TABLE I.** Paired Comparison, Nimbus Express vs. AeroDash, Mean (SD)

| Measure                                            | n   | Nimbus Express   | AeroDash        | Diff   | t(df)     | p    | d_z   |
|:---------------------------------------------------|:----|:-----------------|:----------------|:-------|:----------|:-----|:------|
| Low-battery time to charge (s, lower is better)    | 1   | 22.46 (—)        | 36.04 (—)       | -13.58 | —         | —    | —     |
| Wind time to descend (s, lower is better)          | 2   | 4.63 (0.76)      | 11.83 (6.65)    | -7.21  | -1.37 (1) | .401 | -0.97 |
| Missed alerts (count, lower is better)             | 4   | 2.75 (0.50)      | 2.50 (1.00)     | 0.25   | 0.40 (3)  | .718 | 0.20  |
| Gates passed (of 15) (count, higher is better)     | 4   | 11.50 (5.74)     | 6.50 (3.11)     | 5.00   | 1.43 (3)  | .247 | 0.72  |
| Collisions (count, lower is better)                | 4   | 0.00 (0.00)      | 0.00 (0.00)     | 0.00   | —         | —    | —     |
| Path deviation (m, lower is better)                | 4   | 40.25 (45.36)    | 24.08 (39.62)   | 16.17  | 0.65 (3)  | .562 | 0.33  |
| Task time (s, lower is better)                     | 4   | 271.55 (129.92)  | 217.27 (135.55) | 54.28  | 2.09 (3)  | .128 | 1.05  |
| Heart rate change from rest (bpm, lower is better) | 3   | 7.80 (8.84)      | 8.07 (11.65)    | -0.27  | -0.15 (2) | .895 | -0.09 |
| NASA-TLX (raw) (0-100, lower is better)            | 4   | 31.87 (23.84)    | 41.25 (15.30)   | -9.38  | -2.18 (3) | .117 | -1.09 |
| SUS score (0-100, higher is better)                | 4   | 63.12 (11.43)    | 67.50 (11.37)   | -4.38  | -2.05 (3) | .133 | -1.02 |

- **Low-battery time to charge:** not enough paired data for a test yet (n = 1).
- **Wind time to descend** did not differ significantly (Nimbus Express 4.63 s vs. AeroDash 11.83 s; t(1) = -1.37, p = .401, d_z = -0.97).
- **Missed alerts** did not differ significantly (Nimbus Express 2.75 vs. AeroDash 2.50; t(3) = 0.40, p = .718, d_z = 0.20).
- **Gates passed (of 15)** did not differ significantly (Nimbus Express 11.50 vs. AeroDash 6.50; t(3) = 1.43, p = .247, d_z = 0.72).
- **Collisions:** not enough paired data for a test yet (n = 4).
- **Path deviation** did not differ significantly (Nimbus Express 40.25 m vs. AeroDash 24.08 m; t(3) = 0.65, p = .562, d_z = 0.33).
- **Task time** did not differ significantly (Nimbus Express 271.55 s vs. AeroDash 217.27 s; t(3) = 2.09, p = .128, d_z = 1.05).
- **Heart rate change from rest** did not differ significantly (Nimbus Express 7.80 bpm vs. AeroDash 8.07 bpm; t(2) = -0.15, p = .895, d_z = -0.09).
- **NASA-TLX (raw)** did not differ significantly (Nimbus Express 31.87 vs. AeroDash 41.25; t(3) = -2.18, p = .117, d_z = -1.09).
- **SUS score** did not differ significantly (Nimbus Express 63.12 vs. AeroDash 67.50; t(3) = -2.05, p = .133, d_z = -1.02).

![Fig. 1](figures/fig1_paired.png)

*Fig. 1. Each gray line is one participant; colored points are means with 95% confidence intervals.*

![Fig. 2](figures/fig2_alert_rt.png)

*Fig. 2. Time from alert onset to pressing A, by alert type. Points are means with 95% confidence intervals.*

### B. Learning-Effect Check

**TABLE II.** Trial 1 vs. Trial 2, Mean (SD)

| Measure                        | n   | Trial 1         | Trial 2         | Diff   | t(df)     | p    | d_z   |
|:-------------------------------|:----|:----------------|:----------------|:-------|:----------|:-----|:------|
| Task time (s, lower is better) | 4   | 230.62 (127.21) | 258.20 (143.27) | -27.58 | -0.74 (3) | .515 | -0.37 |

### C. Participant Groups

**TABLE III.** Descriptive Means by Participant Group

| Group              | Dashboard      |   Flights |   Alert RT (s) |   Gates passed |   Collisions |   Path deviation (m) |   Task time (s) |
|:-------------------|:---------------|----------:|---------------:|---------------:|-------------:|---------------------:|----------------:|
| ENGR 321 classmate | AeroDash       |         2 |         nan    |            5.5 |            0 |                42.2  |          275.15 |
| ENGR 321 classmate | Nimbus Express |         2 |         nan    |           14   |            0 |                30.95 |          330.65 |
| Other major        | AeroDash       |         2 |         nan    |            7.5 |            0 |                 5.95 |          159.4  |
| Other major        | Nimbus Express |         2 |           2.28 |            9   |            0 |                49.55 |          212.45 |

## V. DISCUSSION

[TO COMPLETE after the data is in. Prompts: Which dashboard led to faster, more reliable alert responses (RQ1)? Did it also produce lower heart-rate change and workload, and higher SUS (RQ2)? Which design features explain the difference: alert placement, contrast, the red marker, the badge? Were H1 to H3 supported? What should a dashboard designer take from this?]

## VI. LIMITATIONS AND FUTURE WORK

- **Small sample:** 4 participants limits statistical power.
- **Practice effects:** counterbalancing, a practice flight, and a mirrored route reduce but may not remove them (Table II).
- **Simulator:** a desktop simulator with a game controller is not a real operations console.
- **Heart rate:** Apple Watch optical HR is sampled every few seconds and is affected by movement.
- [TO COMPLETE: problems that came up during sessions.]

## VII. CONCLUSION

[TO COMPLETE: three or four sentences. Restate the goal, give the main finding with its number, answer each research question in one line, and end with the top design recommendation.]

## APPENDIX A: CONSENT FORM SUMMARY

Participants were invited to take part in a class study for ENGR 321 (Human Factors Engineering) comparing two drone delivery dashboards. They flew a short simulated delivery with each dashboard, filled out a short survey after each, wore an Apple Watch to record heart rate, and were recorded on screen and by webcam. Sessions took about 30 minutes, with no known risks beyond normal computer use and no payment. Participation was voluntary, and participants could stop at any time without penalty. Participants were identified only by a coded ID; videos are stored off the public repository and data is used only for this class project.

## APPENDIX B: DATA COMPLETENESS

Each trial needs four files (summary, survey, events, telemetry).

| Participant   | Baseline   | Trial1        | Trial2        | Heart rate   | Complete   |
|:--------------|:-----------|:--------------|:--------------|:-------------|:-----------|
| P001          | yes        | Nimbus: 4/4   | AeroDash: 4/4 | yes          | yes        |
| P002          | yes        | AeroDash: 4/4 | Nimbus: 4/4   | yes          | yes        |
| P003          | yes        | Nimbus: 4/4   | AeroDash: 4/4 | yes          | yes        |
| P004          | yes        | AeroDash: 4/4 | Nimbus: 4/4   | no           | no         |

## ACKNOWLEDGMENT

[Optional: thank the participants, the instructor, and anyone who lent equipment.]

## REFERENCES

[1] [Author names], "Nimbus Express drone delivery dashboard," GitHub Pages, 2026. [Online]. Available: https://benedettocr-creator.github.io/ENGR321-Drone-Delivery-Dashboard/dashboard.html

[2] [Author names], "AeroDash drone delivery dashboard," GitHub Pages, 2026. [Online]. Available: https://jtmuir06-cpu.github.io/aerodash-app/dashboard.html

[3] S. G. Hart and L. E. Staveland, "Development of NASA-TLX (Task Load Index): Results of empirical and theoretical research," in *Advances in Psychology*, vol. 52, P. A. Hancock and N. Meshkati, Eds. Amsterdam: North-Holland, 1988, pp. 139–183.

[4] J. Brooke, "SUS: A 'quick and dirty' usability scale," in *Usability Evaluation in Industry*, P. W. Jordan *et al.*, Eds. London: Taylor & Francis, 1996, pp. 189–194.

[TO COMPLETE: add the background sources in order of first citation.]
