# Job U. A design review of every screen

## Why

The owner's standard, in the build's summary of it: the design meets Apple's standards and best practice for a top-tier app. In his own words, every menu is to be "tested and optimized for a professional user experience without glitches". He asked for one review of the whole app from four chairs: an app developer, a meteorologist, a windsurfer, and a demanding designer. The build has only ever judged its own screens.

## What you have

`screens/`: 40 pictures at 430 points wide, as a visitor's phone shows them, listed one by one in `screens/INDEX.md`. Open every one; if you cannot open the pictures, say so at the top of your answer and do the other jobs. Names beginning `spot-` are each spot's page for today as it opens (the same six again with `-dark` for the phone's dark mode); `first-screen-dor` is what shows before scrolling; `day-` are a coming day and a past day; `open-…-hour-by-hour`, `-surf-map` and `-source-readings` show a page with those sections unfolded (once unfolded a section stays open in the pictures that follow it); then `spots`, `memory-bank` (the Calendar tab), `accuracy`, `settings`, `about`, `app-as-a-visitor`, `bell-as-a-visitor` and `spot-picker`. The bar of four tabs (Forecast, Calendar, Spots, Settings) is fixed to the bottom of the phone's screen; in the tall pictures it is drawn once across the middle of the page and hides a strip of what lies under it: that is the camera, not the app. The figures are from a calm day in December and the wave figures of coming days are made up, so judge the design and the words, not the numbers. The owner's own screens (his reports, gear and settings) are not included.

House rules that are his and are not to be reviewed away: the app says "surfing", never "riding"; a page shows what the app does for the user and never how it was built; words are short, specific and in the app's own terms; no notes about tests or missing data on a page; all six spots are built alike.

## U1. Findings (`U/U1-findings.csv`)

One row for each fault: `id`, `screen` (file name), `where_on_the_screen`, `chair` (developer, meteorologist, windsurfer, designer), `what_is_wrong`, `the_standard_it_breaks` (Apple's Human Interface Guidelines section or the accessibility guideline, with the words copied, or "judgement"), `severity` (stops a user, slows a user, looks unfinished, taste), `the_fix` (exact: the new words, the size, the spacing, the order), `effort` (small, medium, large). Look for, among other things: text too small or too faint to read in sunlight; touch targets under 44 points; contrast below 4.5 to 1 (measure it from the picture and give the two colours); things that look tappable and are not, or the reverse; a first screen that does not answer "can I surf today, and when"; figures without units or with units a windsurfer does not use; words that say how the app works instead of what the user gets; empty cells and dashes; inconsistency between spots or between light and dark; what a meteorologist would call wrong or misleading; what a windsurfer needs before driving to the beach and cannot find in ten seconds.

## U2. The ten that matter most (`U/U2-top-ten.md`)

The ten rows of U1 that would most improve the app for a windsurfer deciding whether to go, in order, each with a sketch in words of the screen after the fix.

## U3. What a top app in this field does that this one does not (`U/U3-compared.md`)

From public screenshots and reviews of the leading wind and surf forecast apps (do not open the web pages of Windguru or WindFinder; their app-store listings and third-party reviews are fine): five patterns worth taking, each with where you saw it and how it would look here. And three things this app does that they do not, which should be kept.
