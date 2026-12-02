# Draft of the joint sections (4, 5 and 8)

> First draft by Savannah, for Ava to edit. Numbers checked against `scripts/C_join_and_model.R`.

## 4. Main Result: Bend Predicts Pressure

To see whether bend tells teams something they don't already know, we modeled each lineman's pressure rate using his Combine bend (graded within his draft class) along with draft year, draft pick (log scale; undrafted players set to pick 260), Combine weight and edge share. Bend only gets credit for what it adds beyond those.

**Table 1. What predicts NFL pressure rate** (63 defensive linemen, 100+ regular-season pass rushes)

| Factor | Effect on pressure rate | p-value |
|---|---|---|
| **Bend (1 SD above draft class)** | **+0.76 points** | **0.011** |
| Draft pick (per log unit) | −0.91 points | 0.010 |
| 2024 class (vs. 2023) | +0.30 points | 0.65 |
| 2025 class (vs. 2023) | −1.08 points | 0.12 |
| Body weight (per pound) | −0.02 points | 0.29 |
| Edge share (all edge vs. all interior) | −0.50 points | 0.71 |

R² = 0.36. Average pressure rate = 7.0%.

One standard deviation of bend is worth 0.76 points of pressure rate, about **11% more pressures** for a typical lineman. That makes bend about as strong a predictor as draft position, which already reflects everything scouts know about a player. Figure 4 shows the result for every player after evening out the other factors.

Weight and edge share stop mattering once bend is included. Part of why lighter players and edge rushers get more pressure may be that they bend better. That also means our estimate is probably **conservative**: teams likely move good benders to the edge, so controlling for edge share removes some of bend's real effect along with the role effect.

## 5. Robustness Checks

- **Luck-adjusted pressure:** Using the shrunk pressure rate (Section 3), bend still predicts pressure (p = 0.013).
- **Every draft class:** Bend and pressure rate are positively related in all three classes: 0.43 in 2023 (21 players), 0.37 in 2024 (22) and 0.47 in 2025 (20).
- **Edge vs. interior:** Bend points the same way in both groups. It's significant for 30 interior linemen (p = 0.017) but not for 33 edge rushers (p = 0.25). Nearly every edge rusher bends well, so bend may separate interior linemen more. With about 30 players per group, this is a supporting check, not a headline.
- **Beyond athleticism:** Bend still predicts pressure after adding the NFL's own athleticism score (p = 0.03).

## 8. How Teams Could Use It

Bend gives scouts a number for a trait they have only been able to judge by eye. It is cheap: every defensive lineman already runs the hoop drill, so teams just need to measure the tracking data they already have.

It is most useful when it **disagrees with where a player is projected to go**. A high-bend prospect projected for day 3 may be worth a closer look, like Cedric Johnson and Javon Solomon. A low-bend prospect projected for round 1 may deserve a second opinion, like Darius Robinson.

Bend is one tool among several. It doesn't capture power, hand technique or first-step quickness, and some low-bend players, like Jared Verse, still succeed. But it adds information that draft position, size and athleticism don't.
