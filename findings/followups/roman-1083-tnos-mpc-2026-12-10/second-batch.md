---
parent: roman-1083-tnos-mpc-2026-12-10
id: second-batch
title: "Second MPC batch: longer arcs for PBR281, PBR352, PBR500 and three new faint TNO candidates"
kind: follow-up
author: Paul Barbaste (@Paulhb7)
date: 2026-12-10
summary: "Six more ADES files sent to the MPC at 09:22 UTC: additional sub-stack positions extend three arcs to 9.5-13 h, and three fainter slow movers (PBR603, PBR327, PBR312), each seen in every filter and in both halves of the night by two methods."
evidence:
  - label: MPC submissions (station 289)
    value: "PBR281 additional 2026-12-10T09:21:56.802_0000COVY; PBR352 additional 09:21:57.965_0000COVZ; PBR500 additional 09:21:59.106_0000COVa; PBR603 new 09:22:00.258_0000COVb; PBR327 new 09:22:01.443_0000COVc; PBR312 new 09:22:02.983_0000COVd"
  - label: Longer arcs
    value: "PBR281 12.3 h (15 sub-stacks, F146/F106/F158), PBR352 9.5 h (14, F106/F158; F146 skipped near diffraction spikes), PBR500 13.0 h (11 single exposures + 14 sub-stacks). Residual rms 0.012-0.017 arcsec for the new positions, 0.015-0.023 arcsec for those sent at 08:53"
  - label: New candidates
    value: "PBR603 (13 sub-stacks), PBR327 (13), PBR312 (16), all over 13.3 h in F146, F106 and F158. Rates -0.79/-0.21, -0.79/-0.19 and -0.99/+0.04 arcsec/h (RA cos Dec, Dec); residual rms 0.017-0.020 arcsec"
  - label: Independent detections
    value: "Each new object is a sub-threshold track (6-11 detections) of the tracklet linker and a peak of the shift-and-stack search (S/N 15.3, 14.6, 12.6; null-control threshold S/N 12). On static-sky-subtracted images each is detected alone in F146, F106 and F158 (stack S/N 8-17) and in both halves of the night"
  - label: No static source
    value: "The static-sky template at every measured sub-stack position stays at S/N <= 0.6; for PBR500 four positions near a galaxy were removed before submission"
  - label: Novelty check (2026-12-10)
    value: "380 known objects from JPL sb_ident recomputed as seen from Roman: none well determined within 107 arcsec, all moving >= 10 arcsec/h. MPC ITF: no entry within 2,500 arcsec, no station-289 entry. Not in the 176 published objects (rpinho1/roman-1083-ecl-moving-objects) nor in the Skydex entries roman-ecliptic-stare-asteroids and the 133-faint-asteroids entry on the same program (nearest >= 38 arcsec, rates >= 5 arcsec/h)"
reproduce:
  command: null
  files:
    - path: findings/followups/roman-1083-tnos-mpc-2026-12-10/code/second-batch/README.md
      label: How the sub-stack positions were measured and calibrated
    - path: findings/followups/roman-1083-tnos-mpc-2026-12-10/code/second-batch/summary.csv
      label: Submission IDs, positions, filters, arcs, rates and residual rms
    - path: findings/followups/roman-1083-tnos-mpc-2026-12-10/code/second-batch/PBR603_ades.psv
      label: PBR603 ADES file as submitted
    - path: findings/followups/roman-1083-tnos-mpc-2026-12-10/code/second-batch/PBR327_ades.psv
      label: PBR327 ADES file as submitted
    - path: findings/followups/roman-1083-tnos-mpc-2026-12-10/code/second-batch/PBR312_ades.psv
      label: PBR312 ADES file as submitted
    - path: findings/followups/roman-1083-tnos-mpc-2026-12-10/code/second-batch/PBR281_additional_ades.psv
      label: PBR281 additional observations as submitted
    - path: findings/followups/roman-1083-tnos-mpc-2026-12-10/code/second-batch/PBR352_additional_ades.psv
      label: PBR352 additional observations as submitted
    - path: findings/followups/roman-1083-tnos-mpc-2026-12-10/code/second-batch/PBR500_additional_ades.psv
      label: PBR500 additional observations as submitted
---

## Findings
- The three candidates first submitted at 08:53 UTC are now measured over most of the 13.8 h visit. The additional positions come from sub-stacks of 6-10 consecutive exposures shifted along the motion (ADES `notes=K`, `exp` = summed exposure, mean epoch and spacecraft position), recalibrated on Gaia DR3, on images with a static-sky template subtracted. No exposure already submitted was reused.
- One linear fit per object describes all positions within the stated uncertainties (reduced chi-square 0.3-0.7). A common curvature of about 0.04 arcsec at mid-arc comes from Roman's own motion around L2 (Pluto seen from Roman shows 0.058 arcsec), not from the measurements.
- PBR603, PBR327 and PBR312 are slightly fainter than PBR281, PBR352 and PBR500 on the same shift-and-stack scale (AB about 26.6-26.9 against 26.1-26.4, calibrated on the published TNOs, ±0.25 mag). Each was found by two independent methods and confirmed on the pixels in every filter separately.

## Caveats
- All seven candidates are classified by rate and direction only; a 13.8 h arc gives no orbit, and slow main-belt objects near their stationary point can mimic this motion.
- PBR312 moves almost due west, with no Dec component, which sets it slightly apart from the other TNO candidates in this field (about -0.8, -0.2 arcsec/h). It is clean in all three filters, but the MPC may classify it differently.
- The new candidates are near the shift-and-stack threshold (about 2 false peaks expected above S/N 12 across the 18 detectors). The two-method detection and the per-filter, split-half pixel checks are what make them worth reporting; three other shift-and-stack peaks seen by one method only were not submitted.

![PBR603: per-filter and split-half co-moving stacks on static-sky-subtracted Roman WFI images, with control apertures.](https://raw.githubusercontent.com/macrogrants/skydex/main/findings/followups/roman-1083-tnos-mpc-2026-12-10/assets/second-batch/PBR603_pixcheck.webp)

![PBR327: per-filter and split-half co-moving stacks.](https://raw.githubusercontent.com/macrogrants/skydex/main/findings/followups/roman-1083-tnos-mpc-2026-12-10/assets/second-batch/PBR327_pixcheck.webp)

![PBR312: per-filter and split-half co-moving stacks.](https://raw.githubusercontent.com/macrogrants/skydex/main/findings/followups/roman-1083-tnos-mpc-2026-12-10/assets/second-batch/PBR312_pixcheck.webp)
