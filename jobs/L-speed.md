# Job L. Where the time goes

## Why

The owner, on Dec. 25, 2026, the day he began using the present version: "I'm getting a lot of lag in loading that feature and others. There is way too much lag in general." The feature he names is the surf map's colouring of the wind on the water. He then asked: "Maybe the lag is related to GitHub?" (the website is served by GitHub's pages service behind his own domain).

What the builder has, and has not: `facts/HOW-IT-LOADS.md`. In short, the builder has measured its own test browser against a stand-in server, where the page's own work is small; it has never measured the live site. It has built a stopwatch that will time every request on the owner's own phone from the next version on. What it lacks today is a measurement from outside and a second mind on the mends.

L1 and the measured half of L4 need the visit of START-HERE section 4. L2, L3, the documented half of L4 and L5 do not: do them whole in any case (L2 from the public repository's files).

## L1. The measurement (`L/L1-requests.csv`, `L/L1-steps.csv`, `L/L1-summary.md`)

Drive a real browser as START-HERE section 4 says. Run this script of a visit **five times cold** (a fresh browser profile each time: nothing kept, no service worker) and **five times warm** (the same profile again, at least one minute after the last visit, everything kept). If you can, run the cold and warm sets a second time on a slowed connection (about 1.6 Mbit/s down, 150 ms round trip) and say exactly what you set.

The steps of one visit, each begun only when the one before has settled:

1. Open the site. Wait until the forecast for the spot it opens on is shown.
2. Open the list of spots at the top of the page and choose the next spot. Repeat until all six have been shown, ending on the first.
3. At each of two spots, one on the sea and Ma'agan: open the "Surf map" section; wait for the colours of the wind on the water; choose another hour on the map; zoom out once.
4. At the same two spots: open "Hour by hour".
5. Open every other page a visitor can reach from the menu, one after another, and come back.

"Settled" means: no request in flight for one second and nothing on the screen changing for one second. Say how you detected it.

`L1-requests.csv`, one row for each request the browser made: run (cold or warm, number, connection), step, order, where it went (the website | the app's server | Google's hosts that carry the app's frame | other, named by its registrable domain), the call's name if the request carries one (the name only), method, status, bytes over the wire, bytes unpacked, started (ms from the step's start), wait to first byte, total time, served from the device's cache or the service worker (yes or no).

`L1-steps.csv`, one row for each step of each run: time from the tap to settled; time from the tap to the first change on the screen; the number of requests; the longest single request and where it went; anything shown meanwhile ("Loading…", an empty box, a spinner, nothing).

`L1-summary.md`: for each step, the median and the worst, cold and warm; the share of all waiting spent on each kind of host; the ten slowest calls by name with their median and worst; every request that was made more than once for the same thing; every request that failed or was retried. Then, if you can come back to it: step 1 cold again at two later times at least two hours apart, to show whether the app's server is slower after it has been left alone. Give the clock times.

If you cannot drive a real browser: say so at the top of `L1-summary.md`, time only plain fetches of the website's own files (never the app's server), and do the rest of the job whole.

## L2. The page as it is shipped (`L/L2-weight.md`)

From the public repository (`index.html`, `sw.js`, `app/now.json`, the page file it names), and from the browser's own profiler if you have one:

- Each file: size as stored and as sent, how it is cached (the headers quoted), and what a second visit therefore fetches again.
- The opening as a sequence: every step between the tap on the icon and the first forecast on the screen, in order, with what each waits for and how long it took in L1. Name the steps that wait on the network and could instead show what the device already holds.
- What is inside the page file by weight: code, styles, pictures written into the file, data written into the file. What of it is needed for the first screen and what only for pages or tools opened later or by the owner alone.
- The cost of reading and running the page's script on a middling phone (the profiler with the processor slowed four times, or a published way of estimating it, named): time to parse, time to run before the first forecast, the longest stretches during which the page cannot answer a tap, in each step of L1.
- The service worker: what it serves from the device, what it sends to the network, and any way in which it holds an opening back, with the lines quoted.

## L3. What the platform adds to every call (`L/L3-platform.md`)

For a Google Apps Script web app called by a page on another domain, each cause of delay in one call that is documented or has been measured by others, each with its source quoted, its usual size as a range, and whether it applies to a simple read that answers with text:

the redirect from the script's address to the host that carries the answer; the start of a script that has been idle; the loading of the whole project on every run, and what the project's size does to it (this project is about 4.4 MB of source in 82 files); the limit on runs at one time and what happens to a call beyond it; locks; reads of the cache service, of stored properties, of a spreadsheet and of files in Drive; the size of an answer and whether it is compressed on the way.

Then the known ways of cutting these, each with its source, what it costs to build, and what it risks. At least: writing what every visitor is shown to plain files on the website's own host on a timer, and reading those; one call where there are now several; showing what the device already holds at once and replacing it when the fresh answer lands; a small cache or relay in front of the app's server; keeping the script warm; taking the reads off the platform altogether. Mark every line: documented, measured by others, or your judgement.

## L4. Is it GitHub? (`L/L4-host.md`)

One line that answers the owner's question, then the numbers behind it: from L1, the time spent on the website's host against the time spent on the app's server, cold and warm, for the opening and for the surf map's colours; from the pages service's own documentation, how it caches and what limits it sets (quoted); anything published on its speed as seen from Israel, or NOT FOUND with your searches.

## L5. The list (`L/L5-list.md`)

At most twelve changes, ranked by seconds saved for what the owner complained of, against the work of building each. For each: what to change, named by the files of L2 and the calls of L1; the saving you expect, as a range, and the rows of L1 it rests on; how the builder proves it (which measurement, before and after); what it could break. Mark the three you would do first. A change that rests on no row of L1 is marked "not measured here".
