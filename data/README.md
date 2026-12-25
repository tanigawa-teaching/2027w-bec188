# Data

**The data files in this folder are synthetic.** A program made up every number, with arbitrary rules, so that the notebooks can run before the class flies its helicopters. They say nothing about how paper helicopters really fly. You may reuse these synthetic files under the [CC BY 4.0 license](../LICENSES/CC-BY-4.0.txt).

The data your class collects are not here. They are shared only with the class, on Bruin Learn.

## Files

| File | What it imitates |
| :---- | :---- |
| `helicopter_placeholder.csv` | The baseline flights (session 5) and the phase 1 flights (session 7) |
| `helicopter_placeholder_phase2.csv` | The phase 2 flights (session 14) |
| `helicopter_placeholder_flyoff.csv` | The fly-off (session 17); this file is added with Homework 5 |

## Columns

Each row is **one stopwatch reading of one drop**. In the baseline, phase 1, and phase 2 files, two people time every drop, so each drop has two rows. In the fly-off file, each drop has one row.

| Column | Meaning |
| :---- | :---- |
| `synthetic` | `True` in every row: the row is made up |
| `session` | Class session number: 5, 7, 14, or 17 |
| `phase` | `baseline`, `phase1`, `phase2`, or `flyoff` |
| `team` | Team number; the fly-off file uses 0 for the instructors' design |
| `design_id` | Which design was dropped: `REF` for the reference design that every team builds in the baseline, `T3-D2` for team 3's second phase 1 design, `T3-P1` for team 3's first phase 2 design |
| `wing_length_cm` | Wing length, in centimeters |
| `body_length_cm` | Body length, in centimeters |
| `body_width_cm` | Body width, in centimeters |
| `paper_clips` | Number of paper clips on the helicopter |
| `drop_id` | Drop number within one team and design, starting at 1 |
| `dropper_role` | Who dropped the helicopter: a role letter within the team (A, B, C, or D), or `other` at the fly-off |
| `timer_role` | Who timed the drop: a role letter within the team, or `referee` at the fly-off |
| `time_s` | The stopwatch reading, in seconds |
| `valid` | `True` if the drop counts, `False` if the helicopter did not spin as required or landed outside the landing zone |
| `lane` | Fly-off file only: the lane (1 or 2) of the drop |
| `drop_order` | Fly-off file only: the drop's place in the order of all fly-off drops, starting at 1 |

The columns hold team numbers and role letters, never names.
