# Job B. Where each meter stands and how it is mounted

`facts/SPOTS.md` sets out, spot by spot, the meters the app reads and the other instruments near each surf area, with what the build knows of each. For most of them the sensor's height is "not known", and for a few it is "in conflict". The height and exposure of a meter decide how its reading is brought to the wind over the water, so every one found tightens an estimate.

Do the meters in this order: those marked "read by the app" within 15 km of a surf point, nearest first at each spot; then the rest.

One row for each instrument, in `B/B-meters.csv`:

`code_or_name`, `operator`, `position_lat`, `position_lon`, `position_source`, `ground_or_roof_height_above_sea_m`, `sensor_height_above_ground_m`, `sensor_height_above_water_m` (for a pier, breakwater, raft or buoy), `mounting` (mast on the ground, mast on a roof, pole on a building, lattice tower, buoy), `what_stands_within_300_m_by_sector` (eight sectors), `sectors_it_reads_low_in`, `averaging_of_the_mean`, `what_its_gust_is`, `moves_and_changes_with_dates`, `source` (the page, the place in it, the words copied; for a photograph or a map, its address and date and what it shows), `confidence`.

A cell you cannot fill is NOT FOUND with the searches you made. Never fill a height from the type of station. A height read off a photograph is marked as such, with how you scaled it. Where the operator publishes a station page, a siting class or a remark, copy it. Where your position differs from the register's by more than 100 m, say so in a column `differs_from_register`.
