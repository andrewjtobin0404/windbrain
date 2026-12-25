# Faults the builder already knows

The live version is v4.86. The next one is built and tested on the builder's machine and not yet live. "Shown" means the builder made the fault happen in its own test browser against a stand-in server; it has never seen any of these on the live site.

## Mended in the next version: say whether you can make each happen on the live site, and how often

| # | The fault in the live version | What the builder knows of its cause |
|---|---|---|
| F1 | The list of spots at the top of the page, once opened, closes by itself, or a choice made in it does not take, so that the owner has to do it twice | Shown. For a few seconds after the page opens and after every switch of spot, answers from the server keep landing, and each makes the page draw itself again. A drawing threw away the open list. Whether this is the only cause of what the owner sees on his iPhone is not known |
| F2 | A page from the menu stays on "Loading…" and never fills | Read in the code, and shown: it happens when the page is opened while its part is being fetched quietly in the background (from about nine seconds after the opening, when idle). It fills as soon as anything else is tapped |
| F3 | The surf map opens on a plain view; the colours of the wind on the water appear only after the visitor presses a button | By design until now. The owner wants the wind on the water as the opening view |
| F4 | The colours of the wind on the water stop short of the picture's edge when the map is zoomed out, at Dor above all | Shown. The grid of wind values is narrower than the picture |
| F5 | At Ma'agan the map's colours arrive late, after the map is opened | Read: the grid is asked for only at that moment |
| F6 | No link to a beach camera for a visitor | By design until now |

## Known and not yet mended

| # | The fault | What is known |
|---|---|---|
| F7 | "Hour by hour" has hours with no gust figure and cells left empty | Reported by the owner; cause not yet found. Where you see one, give the spot, the row, the hour and the time you looked |
| F8 | After sunset the top of the page still reads "Now" for the rest of the evening instead of the day's peak | By design until now; the rule for the switch is written and not built |
| F9 | The forecast does not reach seven days | To be extended |
| F10 | The app is slow | Job L |
| F11 | The owner is signed out again and again on his iPhone; his sign-in box does not close cleanly | Owner only; a visitor cannot see it. Job S of the first hand-over |
