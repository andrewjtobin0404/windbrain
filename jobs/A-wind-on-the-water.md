# Job A. Your own estimate of the wind on the water, spot by spot

## Why

No instrument stands in any of the six surf areas. The build has made its estimate of the wind there from years of the meters' records, satellite radar and the owner's sessions, and the app uses it. What it lacks is a second, independent estimate made a different way. Yours comes from physics, published measurements and public wind maps. Where the two agree, the estimate stands on two legs; where they differ, the difference says what to measure.

**That is why the build's own figures are not in this folder.** Do not search for them, and do not shade your estimate toward what you guess they are. Earlier this month your package answered "wait" for the wind at every spot. A best estimate with an honest range is what is asked for here; it is not a claim of proof.

Do the spots in this order: Dor, Sdot Yam, Eilat, Bat Galim, Ma'agan, Gino. At each, do the wind he surfs first (named in `facts/SPOTS.md`), then the others.

## A1. How the wind works (`A/A-accounts.md`; one account for each kind of wind at each spot, 300 words at most)

What drives it; the route the air takes over the ground to this water; its hours and season; why it arrives steady or gusty; and what that predicts for the difference between each nearby meter and the water. Every statement marked published (with the source and the words copied) or judgement. Use your own answers to the earlier assignments 07, 08 and 12 to 15; add what you find now.

## A2. The estimate (`A/A-estimates.csv`)

One row for each spot, kind of wind, 30° direction sector, meter and speed band. Columns, in this order:

1. `spot`
2. `surf_point` (from `facts/SPOTS.md`; at Gino give both 0.2 to 0.5 km and 1 to 1.5 km from the shore; at Sdot Yam also give a point 0.8 km north of the launch, where he surfed in December)
3. `kind_of_wind`
4. `sector_from_deg` (the 30° sector the wind comes from, as read at the meter)
5. `meter` (its code in `facts/SPOTS.md`, or its name)
6. `speed_band_at_meter_kn` (under 8, 8 to 15, 15 to 25, over 25)
7. `condition` (only where it changes the answer: hour, air warmer or colder than the water, season; otherwise "any")
8. `ratio_central`: the 10-minute mean wind at 10 m above the water at the surf point, divided by the meter's reading as its operator delivers it
9. `ratio_low`, 10. `ratio_high`: the range you would give four chances in five of holding the truth
11. `f_height`: the part from the meter's height and mounting (its reading brought to 10 m above its own surface)
12. `f_exposure`: the part from shelter and roughness at the meter, in this sector
13. `f_surface_change`: the part from the change between the meter's surface and the water, given the kilometres of water upwind of the surf point and of the meter in this sector
14. `f_terrain`: the part from valleys, gaps, capes, ridges and lee slopes
15. `f_thermal`: the part from the air being warmer or colder than the water, and from breezes
16. `basis_of_each_part`: for parts 11 to 15, the source ids, or the word "judgement"
17. `gust_ratio_central`, 18. `gust_ratio_low`, 19. `gust_ratio_high`: the same for the highest 3-second gust at 10 m above the water, divided by the meter's gust as delivered (say in `condition` what the meter's gust is)
20. `use_this_meter` ("lead", "stand-in" or "do not use in this sector"), with the reason in 21, `note`
22. `what_would_narrow_it`: the one reading on the water that would shrink this range most

Rules:

- Parts 11 to 15 multiply to the central ratio. Where two parts cannot be told apart, put the product in one and write "with" in the other; never count one effect twice.
- A row for every sector in which the wind he surfs blows, for every meter in `facts/SPOTS.md` that could serve as lead or stand-in. For sectors in which a wind never blows at the spot, one row saying so.
- Where a published formula is used (the growth of the new layer over water after the shore, a height profile with stability, flow through a gap), give the formula, its source with the words copied, the values put in and the result, in `A/A-workings.md`, and put the arithmetic in a script you include.
- Where published measurements of the same situation exist (wind off the land over its first kilometres of water; a breakwater or pier station against open water; a lake's lee shore), use them before any formula, and say how like this site they are.
- Use public wind maps that model terrain and roughness at fine scale where you can fetch them: the Global Wind Atlas (mean wind at 10 m, 250 m cells, by sector where served) at each surf point and each meter's position, and any wind atlas or fine-scale model study published for Israel. Report their ratio between the two places beside your own in `A/A-atlas.csv` (spot, surf point, meter, sector, product, height, value at the surf point, value at the meter, ratio, how you fetched it). A product you could not fetch is NOT FETCHED with what you tried.

## A3. The ten readings that would teach the most (`A/A-readings.md`)

Across all six spots, the ten single readings on the water, each with the spot, the kind of wind, where to stand or float, the instrument, and by how much it would narrow which rows of A2.
