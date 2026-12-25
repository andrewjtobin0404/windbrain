# Job G. Every control, tapped

## Why

The owner, on Dec. 23, 2026: "Every menu should be tested and optimized for a professional user experience without glitches." And on Dec. 25: "I'm also experiencing occasional glitches in switching between spots from the top of the forecast page. I sometimes have to do it twice to make the switch happen."

Your design review of the first hand-over (job U) was made from pictures. This job is made with hands: the live site, used as a visitor on a phone-size screen. It needs the visit of START-HERE section 4. If the visit is not allowed, do only G4 from the pictures of the first hand-over and say so.

Read `facts/KNOWN.md` first. It lists what the builder has already found. **Do not leave those out:** for each, say whether you can make it happen on the live site and how often. A fault of the builder's list seen again from outside is worth as much as a new one, and one you cannot make happen in thirty tries is worth knowing too.

## G1. The inventory (`G/G1-controls.csv`)

Every control a visitor can reach, on every page, at every spot where it exists: page; spot; the control as it is labelled or drawn; what a person would expect it to do; what it did; passed or fault (with the fault's number in G2); how long before the screen answered the tap; picture. A control you did not press because it would send something (START-HERE section 4, limit 2) is listed as "not pressed" with the reason.

## G2. The faults (`G/G2-faults.md`)

One entry for each fault: the steps from a fresh opening of the site, tap by tap, with the waits in seconds; what should have happened; what did; how many times in ten tries; a picture before and after; the browser engine; how bad (stops a task | shows something wrong | looks broken | cosmetic); your reading of the cause, marked as judgement. Order them by how bad, then by how often.

## G3. Faults of timing, looked for on purpose (`G/G3-timing.csv`, `G/G3-notes.md`)

The fault the owner reports is of this kind: a tap that meets the page while it is still doing something. For each line below, ten tries, on a fresh opening each time, and the count of tries that went wrong and how:

- Open the list of spots 0.2, 0.5, 1, 2, 3, 5 and 8 seconds after the forecast first shows, and choose a spot at once. Then the same after a switch of spot instead of after the opening. Then with the list left open for 5 seconds before choosing.
- Choose a spot, and choose another the moment the first is shown. Tap a spot twice quickly.
- Open "Surf map" 0.5, 1, 2 and 5 seconds after a switch of spot; choose an hour on the map while its colours are still arriving; zoom while they arrive; close and open the section quickly.
- Open "Hour by hour" and scroll it sideways at once after a switch.
- Open each menu page and go back before it has finished loading. Use the browser's back and forward.
- Leave the tab hidden for 5 minutes, come back, and tap at once. The same after 30 minutes if you can.
- Cut the connection, tap through three controls, restore it.
- All of the first two lines again on the slowed connection of job L.
- Turn the screen on its side and back while a section is open.

`G3-timing.csv`: the line, the delay, tries, went wrong, what went wrong. `G3-notes.md`: for each kind of failure, what was on the screen, and what you believe the page was doing at that moment (judgement).

## G4. Things a visitor would read as wrong (`G/G4-reading.csv`)

On every page at every spot, at widths of 320 and 390 pixels and with the text size set to the largest the browser offers: two figures on one screen that disagree (the top of the page against "Hour by hour" against the map); a figure with no unit; a time that could be morning or evening; a label cut off or overflowing its box; an empty cell or a dash where a figure is expected, with the hour and the row; a "Loading…" that does not end (say how long you waited); a control too small to hit (under 44 by 44 points) or too close to another; text with too little contrast, measured. One row each: page, spot, what, where on the screen, picture.

The app's figures change every few minutes. Note the time of every picture, and do not report as a fault a figure that changed because time passed.
