# Job W. The waves at Dor, Sdot Yam and Bat Galim

## Why

The owner surfs the Mediterranean spots almost only in easterly winds, because the sea is then small. He says a day with any westerly in it is generally spoiled by the waves, that big waves are a big negative, and also that he would not rule a day out on waves alone. The app's day score did not look at waves, and it ranked a 20-knot southwesterly on a 2 to 2.8 m sea as the best day of a week. The build is adding a wave figure and a wave penalty. `facts/WAVES.md` holds what the build has measured. Three things are missing, and they are this job.

## W1. Public wave measurements near the three spots (`W/W1-measurements.csv`, `W/W1-notes.md`)

Find every public record of measured waves within about 60 km of Dor (32.596 N, 34.913 E), Sdot Yam (32.484 N, 34.882 E) and Bat Galim (32.834 N, 34.969 E): buoys, pressure gauges, radar, ADCPs; operators such as the ports company and its coastal engineering institute, the oceanographic institute at Haifa, the Hadera station, universities, the European marine services' in-situ collections.

One row for each instrument: name, operator, position, water depth, distance to the coast, what it measures (significant height, peak and mean period, direction), the years it covers, how to get the data (address of the file or service, format, licence in the operator's words), whether you downloaded any (how many hours, which dates), and the source. NOT FOUND with your searches where there is nothing.

Then, for each record you could download, compare it hour by hour with the Open-Meteo marine API's `wave_height` at the nearest sea point over the same hours (the API is public and needs no key; `facts/WAVES.md` gives the three points the app uses). Report, in `W/W1-compare.csv`: hours compared, the mean of each, the correlation, the straight line between them, and the same split by sea state (under 1 m, 1 to 2 m, over 2 m) and by wave direction (from the west, north-west, south-west). Include the script. The build has made this comparison against one buoy only; a second and third are what it lacks.

## W2. From open sea to the surf area (`W/W2-nearshore.md`, `W/W2-factors.csv`)

The wave model's figure is for open water some kilometres out. He surfs within about 1.5 km of the shore: at Dor off a shore of small islets and lagoons; at Sdot Yam just south of the ancient harbour of Caesarea, with the Hadera power station's harbour, breakwaters and coal jetty about 1.5 km further south; at Bat Galim off the north-facing shore at the tip of the Carmel headland, at the mouth of Haifa Bay. Check each of these against a chart; they are the build's reading of a map. `facts/SPOTS.md` has each surf point.

For each spot, and for waves coming from each 22.5° sector from south-west through north: your estimate of the ratio between the significant wave height in the surf area and at the model's open-water point, with a range that should hold four times in five, and what makes it (refraction, shoaling, shelter by headland, islands, reef or structures, breaking). Use published wave studies of these coasts and standard coastal engineering methods; give the bathymetry source you used and its resolution; show the arithmetic in a script. Mark each step measured, published or judgement. Say for which sectors and heights the surf area is in the breaking zone, where a height ratio stops meaning much.

Add: what the same wave height means for a windsurfer at each spot when the wind blows onshore, cross-shore and offshore (chop against swell, the period that matters), in one short table.

## W3. Wave height and a windsurfing day (`W/W3-evidence.md`, `W/W3-proposal.md`)

Find what is published or documented about how sea state changes a planing windsurfer's session on flat-water and slalom or freeride gear (he does not ride waves): speed lost, control, fatigue, the height and period at which sailors of ordinary ability stop going out. Sources may be sports science, sailing federations' wind and wave limits for board classes, forecast services' documented rating rules, coaching literature. Copy the words. Say plainly where the evidence is thin; it probably is.

Then propose a wave penalty of the kind in `facts/WAVES.md`, section 4: a factor between 0 and 1 for each hour, from that hour's wave height (and period or direction if you can justify them), which multiplies the hour's value in the day score. Give its numbers, the reason for each, and how it differs from the build's two candidates. Say what the owner's own session ratings would have to show to move each number, and how many rated sessions that needs.

## What the build will do with it

Test the app's wave figure against your measurements; set the nearshore factor by spot and direction; set your penalty beside its own.
