# The rule by which the app adopts a better forecast, and the figures behind it

Written Dec. 24, 2026 by the build. The standards are the build's own (the owner left them to it). Not independently checked.

## 1. The setting

At each spot the app shows one forecast of the hourly wind for today and the next days (the "shown forecast"). Beside it, out of sight, it now works out a second forecast (the "challenger"): a learned mix of four or five weather models with the models' hours either side, its weights brought up to date each night from the day's measured wind, aged so that a day counts half after 45 days, held within 1.5 kn an hour of the shown forecast. Each night both are scored against the spot's measured wind for the day. The question is when the app may replace the shown forecast by the challenger without a person deciding.

## 2. The standards as set on Dec. 21, 2026

1. One question a spot, fixed before any result: is the challenger closer to the measured wind than the shown forecast, in knots, over every hour of the spot's scored window, calm hours and calm days included?
2. The same hours for both. An hour the challenger cannot make counts as the shown forecast's own hour, with a gain of nothing.
3. A challenger is frozen, with its date, before the first day it is scored on. A changed form is a new challenger.
4. At most three challengers a spot in one trial, all reported.
5. A challenger may move an hour by no more than a fixed cap.
6. The pass mark, by blocks of four weeks. A day's figure is the shown forecast's miss less the challenger's, averaged over the scored hours and over 0 to 4 days ahead. A block of 28 days needs 14 scored days. The challenger passes when the mean of the block means, less a margin worked from the blocks' own scatter (one-sided, 5 percent shared over the tries, with the allowance a small number of blocks needs), is above zero.
7. A full year, or one season. Thirteen blocks in a row speak for the year. A shorter trial speaks only for its own season: it needs every block of that season, four at least. Reason: in a trial on 19 months of real forecasts at two spots, a swap of models "passed" three to six months in up to a third of the periods tried while being no better over the whole period.
8. A trial must hold a stated number of windy spells of each kind that matters at the spot.
9. A trial is scored against the spot's measured wind as the build fixed it; if that figure changes, the scores are made again.
10. An adopted challenger goes on being scored against the forecast it replaced, by the same blocks, and is withdrawn when, over the blocks since it was adopted (three at least), the replaced forecast passes the same test against it.
11. Every change is listed for the owner with its date, spot and figures, with an alert to his phone. One switch stops all changes.
12. The test is itself tested: the shown forecast against itself does not pass; a challenger made worse on purpose fails.

## 3. What the challenger has already shown

Scored once on a full year of past forecasts as issued (November 2025 to October 2026), after its form was frozen, against each spot's measured wind. Gain is the shown forecast's mean miss less the challenger's, in knots an hour; in brackets the gain less the margin of standard 6.

| Spot | Days, blocks | Shown forecast's miss, kn (same day; four days ahead) | Challenger's gain | Its block means | On hours measured at 12 kn or more |
|---|---|---|---|---|---|
| Sdot Yam | 359, 13 | 2.21; 2.46 | +0.299 (+0.222): pass | ahead in 13 of 13 (+0.12 to +0.50) | gains 0.48 on a miss of 2.81 |
| Dor | 364, 13 | 2.32; 2.67 | +0.194 (+0.114): pass | ahead in 12 of 13 (-0.01 to +0.42) | gains 0.29 on a miss of 2.96 |
| Eilat | 274, 12 | 2.44; 2.88 | +0.113 (+0.052): pass | ahead in 11 of 12 (-0.04 to +0.29) | gains 0.01 on a miss of 2.02 |
| Bat Galim | 203, 7 | 1.72; 2.13 | +0.017 (-0.021): no pass | ahead in 4 of 7 (-0.05 to +0.05) | gains 0.30 on a miss of 2.97 (142 hours) |
| Ma'agan (Aug. 11 to Dec. 22, 2026 only) | 5 blocks | 2.45 | +0.47: pass by its rule | four blocks at +0.5 to +0.6, the last at +0.06 | not made |

Gino passed earlier against its own meter and was not scored again. The read at the three sea spots was made by the build alone and has not been independently re-made.

In autumn 2026 the weather service changed the grid of two of the mix's models, so their figures for the same place and hour are no longer the ones the year was scored on (they differ by about half a knot an hour for one, and by 0.5 to 1.5 kn at three spots for the other). Measured on the test's last four weeks with the new grid's figures, the gain was the same at all four spots (Dor +0.27 both ways). Ma'agan's last block, the only one on the new grid there, is the +0.06.

## 4. The change now proposed, before any new day is scored

For a challenger that has already passed a full year's judging read (section 3), the build proposes to replace standard 7's "four more blocks on new days" by:

1. One block of four weeks on new days, at least 14 scored days, in which the challenger's mean gain must be above zero at that spot.
2. Then the app shows the half-way point between the two forecasts at that spot.
3. After the next block, if the challenger's mean gain over both blocks is above zero, the app shows the challenger. Standard 10 then watches it.

The reasoning: the year is the proof; the new block shows only that the app, working live on today's model grids, reproduces it.

## 5. What is asked of job T

See `jobs/T-test-rule.md`.
