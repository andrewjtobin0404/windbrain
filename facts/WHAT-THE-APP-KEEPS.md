# What the app keeps about a user and their equipment

Kinds of field only. No user's own values are in this folder.

**About the person:** weight in kilograms (30 to 160, optional); skill, one of three: learning, intermediate, advanced (optional).

**The rig,** as a list of items, each one of three kinds:

| Kind | What is kept |
|---|---|
| Sail | size in m² (1 to 12); a model name; any of the tags "free race", "race", "wave", "freestyle"; a wind range in knots, low and high, either set by the user or worked out by the app (below); whether it is retired |
| Board | volume in litres (40 to 250); a model name; any of the tags "free race", "slalom", "freestyle", "wave"; whether it is retired |
| Fin | length in cm (10 to 70, optional); a model name; any of the tags "Tuttle", "Power Box", "weed", "carbon"; whether it is retired |

One set-up is kept for each user, named "Windsurf · fin". The record has a place for a second kind of set-up; none exists yet.

**A sail's wind range, when the user has not set one:** the app spreads the user's sails over the wind by a starting chart: the middle of a sail's range is the wind in knots equal to 1.34 × the rider's weight in kg ÷ the sail's area in m²; the biggest sail's lower edge is where planing is taken to start (weight ÷ area, or three quarters of its middle if that is higher); a sail meets the next one at the geometric middle of their two middles; the smallest sail runs 30% past its middle. Figures are rounded to half a knot. A learner gets no worked-out ranges. The app then moves a range by at most 3 kn from the user's own session reports.

**A session,** when the user reports one: the date, the sail and the fin used, a rating of the day from 1 to 10, whether they were underpowered, powered right or overpowered, and the chop (light, moderate, heavy). The hours on the water and the track come from the user's sports-tracking account when it is connected.

**Advice the app gives today from this:** for a day's forecast, which sail and which fin to rig.

**What is not kept today:** the style of windsurfing the user prefers; the number of cambers in a sail, or its battens; mast and boom; a board's width or length; a foil of any kind (front wing area, mast length, fuselage); harness lines; the user's height.

**What the forecast carries for each hour at each spot:** mean wind and gust in knots, direction, and at the Mediterranean spots a significant wave height in centimetres. At Eilat and on the Sea of Galilee the next version adds a wave figure that is the app's own estimate from the wind and the open water upwind. The app does not carry wave period, swell direction, current, tide or water depth by the hour, and holds no table of which wind directions are onshore, side-shore or offshore at a spot.
