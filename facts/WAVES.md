# What the build has measured about waves

Written Dec. 24, 2026 by the build. Not independently checked. Heights are significant wave height unless said.

## 1. The owner and the sea

He windsurfs on flat-water gear; he does not ride waves. At the Mediterranean spots he surfs almost only in easterly winds, which blow off the land and leave the sea small. His rule for the day score at sea: waves count, or the wind direction as a stand-in for them; any westerly in the wind generally spoils the day; an easterly is better than fine because it flattens the sea; a plain northerly or southerly is tolerable; big waves are a big negative; but he would not rule a day out on waves alone. He has rated two days at sea and recorded about two dozen sessions, none in a westerly, so a wave penalty cannot be fitted to his own ratings.

## 2. The app's wave figure

For today and the coming days at Dor, Sdot Yam and Bat Galim the app now takes the hourly `wave_height` of the Open-Meteo marine API at these sea points (the API's nearest sea cell is used):

| Spot | Point asked for |
|---|---|
| Dor | 32.604 N, 34.888 E |
| Sdot Yam | 32.488 N, 34.863 E |
| Bat Galim | 32.846 N, 34.963 E |

and brings it to the scale of the one buoy it could be tested against: centimetres = 5 + 81 x metres.

## 3. The one test made

A wave buoy lay 0.67 km off the beach at Sdot Yam. It left the water on Nov. 24, 2026. The build may not pass on its readings, only counts and means.

Over the 10,352 hours from Mar. 27, 2025 to Oct. 30, 2026 in which the buoy was in the water, the service's hourly figure at the sea cell off Sdot Yam followed the buoy closely: correlation 0.91 (0.90 to 0.94 in each of the buoy's four spells in the water). It reads somewhat high: the buoy averaged 0.65 m where the service had 0.75 m; the straight line is buoy = 0.05 + 0.81 x service. The gap grows with the sea: the buoy is 0.86 to 0.89 of the service under 1.5 m, 0.78 at 2 m or more (106 hours), and 0.72 in the one winter spell. On which side of 1.0 m the hour fell, they agreed in 9,649 of the 10,352 hours; in 614 the service was at 1.0 m or more and the buoy under.

The line was fitted at Sdot Yam only and is used at Dor and Bat Galim untested.

## 4. The service's forecast of the waves, by days ahead

Dec. 1, 2025 to Dec. 20, 2026, 385 days, the hours from 8 AM to 5 PM, at Dor's cell, measured against the service's own record of the hour (Sdot Yam's and Bat Galim's are the same to 0.01 m):

| Days ahead | Mean miss of an hour | Lean | Correlation | Days on the wrong side of 1.0 m (of 385) |
|---|---|---|---|---|
| 1 | 0.05 m | -0.02 m | 0.99 | 12 |
| 2 | 0.10 m | -0.06 m | 0.98 | 21 |
| 3 | 0.12 m | -0.08 m | 0.96 | 22 |
| 5 | 0.18 m | -0.11 m | 0.90 | 35 |
| 7 | 0.25 m | -0.14 m | 0.79 | 58 |

## 5. Waves by wind

In wind of 17 kn or more off Dor (Mar. 2024 to Oct. 2026) the service's sea record averages 0.77 m in easterlies and 2.08 m in south-westerlies to westerlies.

## 6. The two candidate penalties

Each hour's value in the day score is multiplied by a factor from that hour's wave height, on the service's scale:

- **A:** no loss up to 1.0 m; falling in a straight line to 0.5 at 2.0 m; 0.5 above.
- **B:** no loss up to 0.8 m; falling in a straight line to 0.35 at 1.8 m; 0.35 above.
- In both, a day that scores 3.0 of 10 or more without the waves is never taken below 3.0 by them.

Counted on Mar. 15, 2024 to Oct. 29, 2026 with the score's arithmetic simplified (no gusts; 10 AM to 4 PM only; the direction is the forecast model's):

| | Dor | Sdot Yam |
|---|---|---|
| Days with an hour at 12 kn or more | 631 | 591 |
| Of them scoring 6.0 or more today | 364: 60 easterly, 132 south-westerly to westerly, 172 other | 318: 12, 126, 180 |
| Easterly good days that stay good, A / B | 60 of 60 / 59 of 60 | 12 of 12 / 12 of 12 |
| South-westerly good days that stay good, A / B | 86 of 132 / 56 of 132 | 86 of 126 / 54 of 126 |
| South-westerly good days' mean score: today, A, B | 8.2, 6.6, 5.5 | 8.3, 6.6, 5.6 |
| Other good days that stay good, A / B | 167 of 172 / 158 of 172 | 174 of 180 / 163 of 180 |
| Of the 60 best days, south-westerly to westerly: today, A, B | 28, 4, 2 | 31, 8, 5 |

The build's working choice is B. It is one setting and can be changed.

## 7. What the build does not know

Whether the service's figure is right at Dor and Bat Galim; how the height changes between the sea cell and each surf area, by wave direction; whether period or direction should enter the penalty; what wave height an ordinary flat-water windsurfer stops going out in.
