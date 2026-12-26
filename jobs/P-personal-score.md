# Job P. The personal score

## Why

Today the app calls an hour "surfable" at 12 knots for everyone and gives every user the same day score (`facts/SCORE-TODAY.md`). The owner wants both, "and anything else that makes sense", to follow each user's style of windsurfing and their equipment: fin or foil, cambered or camberless sails, and the specifics of the rig. What the app keeps about a user is in `facts/WHAT-THE-APP-KEEPS.md`.

The builder will build this in steps, and tests every figure against the owner's own sessions before it is shown. What it lacks is the published ground: what makers, class rules, coaches and measured studies say. That is this job. **Find and cite; do not design the app.**

`facts/SUGGESTIONS.md` is another assistant's design, without sources. Part P6 asks you to test it.

## P1. The wind a rig can use (`P/P1-wind-window.csv`, `P/P1-notes.md`)

For windsurfing on a fin and for windsurf foiling (and, apart, wing foiling only where a source gives it beside the others; the app is for windsurfers):

1. **The low end:** the least mean wind at which a rider of a given weight planes (fin) or takes off and stays up (foil) with a given sail area. Every published chart, table or formula you can find that relates rider weight, sail area and wind: sail makers' range charts, board makers' guides, schools', class associations', and the calculators that publish their formula. For each: the source, what it says in its own figures, whether its wind is a mean or a gust and how measured where it says, and the formula you fit to it if it gives only a table (your script included).
2. **The high end:** the most wind a rider of a given weight holds with a given sail area, the same way.
3. **What moves the two ends,** each with sources and a size in knots or percent where a source gives one: cambers (none, two, three or more) and sail type (wave, freestyle, freeride, freerace, race); board volume, width and type; fin length; skill; pumping; water state; air density (temperature, altitude: one of the six spots is a lake 210 m below sea level); gustiness (does a rig's low end go by the mean wind, the lulls or the gusts?).
4. **Staying afloat:** the published rules of thumb on board volume against rider weight (a "sinker", a "floater"), and what wind each needs to be usable (waterstart, uphauling).
5. **Foils:** what front-wing area, rider weight and sail area give as take-off wind; the wind in which a foil rider stays up through a lull; the upper wind at which fin gear is preferred; minimum water depth by mast length, with sources.

One row for each source and case. Then, in `P1-notes.md`: where the sources agree, where they differ and by how much, and the one relation you would test first for each end, marked judgement, with its range. Set the app's own starting chart (the middle of a sail's range = 1.34 × weight ÷ area; `facts/WHAT-THE-APP-KEEPS.md`) beside what you found, at 60, 75 and 90 kg for sails of 4.5, 5.5, 6.5, 7.5 and 8.5 m².

## P2. What each style wants from a day (`P/P2-styles.csv`, `P/P2-notes.md`)

For Freeride, Freestyle, Freerace, Race (slalom and course), Wave, and Foil where it differs: what published sources (class rules and race management texts with their wind limits, coaching texts, makers' descriptions of what a board is for, magazines' tests marked as such) say about

- the wind range sought, low and high;
- how much unsteady wind matters, and which measure they use (gust factor, lulls, range);
- the wind's direction to the shore: which is sought, which is avoided, which is dangerous;
- waves and chop: the heights sought or avoided, and whether period or direction is named;
- anything else a source names as making or spoiling a day for that style (current, depth, crowding, water temperature).

One row for each source and statement, in its own words. In the notes: for each style the three things sources name most, and where they contradict each other. Racing classes publish hard wind limits: give them exactly, with the rule's number.

## P3. How many styles, and how users say which (`P/P3-categories.md`)

How makers, federations and the large forecast and session apps divide windsurfing into styles; which divisions recur; where "bump and jump", "freemove" and "freestyle wave" sit. Whether any app or service publishes how it asks a user for their style and gear. A table of the schemes found, each with its source. No recommendation beyond one line.

## P4. Is there evidence that a personal score works (`P/P4-evidence.md`)

Any published study, data set or product write-up that tests a wind or surf forecast score against riders' own ratings or against session data (GPS speed, planing share, session length), in windsurfing, kitesurfing, wing foiling, sailing or surfing. What they measured, how many sessions, what predicted a good rating and what did not. NOT FOUND is a likely and acceptable answer; say what you searched.

## P5. Chop (`P/P5-chop.md`)

The app has wind and, at sea, significant wave height; it has no chop as such. What published sources give for estimating short wind-driven chop from wind speed, fetch and depth (the standard fetch-limited relations, with their formulas and ranges of validity), and what windsurfing sources call light, moderate and heavy chop in centimetres, if any does.

## P6. The pasted design, tested (`P/P6-suggestions-tested.csv`)

Go through `facts/SUGGESTIONS.md` and take out every claim that is a number or a rule (each wind range, each constant, each threshold in centimetres or knots, each weight in percent, each "gate"). One row each: the claim in its own words; what your sources of P1 to P5 say on the same point, with the source id; one of AGREES, DIFFERS (by how much), NO SOURCE FOUND, or WRONG (with why). Do not improve the design; say only what stands.

## What the builder will do with it

Set each relation of P1 beside the sail ranges the app already works out and beside the owner's reported sessions (which sail, which wind, underpowered or overpowered); choose the personal "surfable" window from that; take the styles' weights from P2 as starting values to be shown beside the present score, not instead of it; and tell the owner where the pasted design stood and where it did not (P6).
