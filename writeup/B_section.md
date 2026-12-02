## 3. Measuring NFL Pass Rush

We measured NFL performance with **pressure rate**: pressures divided by pass rushes, in regular-season games only (2023–2025), since preseason snaps often come against backups.

- **A pass rush** is any play where the lineman has a recorded get-off time or a recorded time to pressure.
- **A pressure** is any rush with a recorded time to pressure.
- **Edge share** is the fraction of a player's rushes from the edge rather than the interior. Edge rushers both bend more and get more pressure, so edge share is a control in every model.

This gives 33,513 pass rushes from 98 defensive linemen, with an overall pressure rate of 8.1%. We kept the **69 linemen with at least 100 rushes** (median 297) so each player's rate rests on enough plays. **63 of them also ran the run the hoop drill**, and they form the main analysis.

Pressure on any single rush is mostly luck, so a player with a few hundred rushes can look better or worse than he really is. As a check, we built a **shrunk pressure rate** that pulls each player toward the league average in proportion to how little we know about him. The data say to treat each player as if he also had about 183 average rushes, so a typical lineman with 297 rushes keeps about 62% of his own rate. The main result holds with the shrunk rate (Section 5).

## 7. In-Game Bend, Limitations and How We Found This

**Does Combine bend show up in games?** We measured bend on every NFL pass rush the same way as at the Combine: peak speed × turn rate, from the snap until the pass, a sack or 3 seconds. Raw in-game bend mostly measures role (correlation 0.89 with edge share), so we graded each rush against the average for its alignment and season. This role-adjusted in-game bend predicts pressure after the same controls (p = 0.022), so bending in real games matters. But Combine bend is only a weak preview of it (correlation 0.26, and p = 0.30 once edge share and weight are included), likely because the hoop has no blocker. We claim that Combine bend predicts NFL pressure, not that it predicts in-game bend.

**How we found this.** Bend came from a search of about 700 Combine-to-NFL tests across receivers, offensive linemen and defensive linemen. It was the one candidate with a clear football reason that survived our checks, but it does not pass a strict correction for that many tests. We see it as promising, not proven.

**Other limitations.**

- Only 63 players, and 2025 rookies have just one season of rushes.
- Bend does not predict sack rate, and dropping single players moves its t-statistic between 1.85 and 3.03.
- Pressure also depends on teammates, coverage and the quarterback.
- Edge vs. interior is a two-way label that can't capture every alignment.

**Next steps:** more draft classes, other Combine drills, and bend measured against a blocker.
