# How the site reaches a phone, and what has been measured

Written by the builder on Dec. 25, 2026, from the source of the live version, v4.86. Each line says how it is known: **read** (in the code), **measured** (with the figure's conditions), or **not checked**. The website's files are public (START-HERE section 4): where this page and the files disagree, the files are right, and say so in your `README.md`.

## The parts

| Part | Where it is | How known |
|---|---|---|
| The website's first page (`index.html`), 88 KB stored, about 30 KB as sent | The website's host: GitHub's pages service behind the owner's domain | Measured Dec. 25 from a machine in the United States: 0.15 to 0.29 s for the whole file, three fetches |
| The service worker (`sw.js`) | The same host. It keeps the first page, icons and manifests on the device and gives the first page from the device at once, fetching a fresh copy in the background for the next visit | Read (its own comments) |
| The pointer (`app/now.json`, about 100 bytes) | The same host. It names the page file of the live version | Read; measured 0.14 to 0.25 s |
| The page file (the whole app's page: code, styles, pictures written into it), 921 KB stored, 301 KB as sent | The same host, under a name that changes with every version. The host sends it with a ten-minute cache life | Measured 0.19 to 0.47 s; the header read |
| Everything the page shows (readings, forecasts, scores, the maps' wind) | **The app's server:** a Google Apps Script web app. The page asks it by plain web requests, one call for each thing it needs | Read |

The first page shows a splash until the app says it is ready. How exactly the first page starts the page file, and what it keeps on the device to make the next opening quick, was last read by the builder on Nov. 23 and is **not checked** since: read it in `index.html`.

## The calls

- **One road.** Every request from the page to the app's server goes through one function. A call that has not answered in 12 seconds is given up (25 seconds for a few calls that read old days). Read.
- **The opening.** After the page starts it makes one call for the rows of the spot it opens on, and shows what the device kept from the last visit meanwhile, if anything. Read. How long that call takes on the live site: **never measured from outside.** The app times its own openings on the owner's devices only, and the builder has not yet read those tallies.
- **Parts fetched when wanted.** The page is not whole when it arrives. These come from the app's server on first use, and are then kept on the device and fetched again only when their content changes: the grid of the wind on the water for each spot's map (one for each of the six spots); the pages "About", the calendar, the log, the gear page, the scores and the settings. Read.
- **The surf map.** At the five spots of the sea-spot kind the page builds the map with every drawing of the spot's page, open or shut, and so asks for that spot's grid at the first drawing. At Ma'agan the grid is asked for only when the map is opened. Read. (The next version asks for it a few seconds after the opening at every spot.)
- **Quiet fetches after the opening.** A few seconds after the page starts it fetches the spots' maps, and from about nine seconds, when the page is idle, three of the pages above. Read.
- **A switch of spot** asks the server for the new spot's rows and, at the sea spots, its grid. The page draws at once from what it holds and draws again as each answer lands: one to three drawings for one action. Measured in the builder's test browser.

## The server's side

One call is one run of the script. The whole project is about 4.4 MB of source in 82 files. Read. A read call takes its answer, where it can, from the platform's cache service, where one prepared copy of what every visitor is shown is kept in pieces of up to 90,000 characters; a timed job that runs every five minutes renews it. Other calls read stored properties, a spreadsheet or files in the owner's Drive. Read on Nov. 23 and Dec. 7; **not checked** call by call. How long any of this takes on the live server: **not measured.**

## What the builder has measured, and its limits

Only its own test browser (Chromium, phone-size screen) against a stand-in server on the same machine, which answers at once. There, with the processor slowed four times: one to three drawings of 60 to 275 ms for each action, and none for opening the map or choosing an hour. From this the builder **infers**, and has not shown, that the owner's waits are spent on the network and the app's server and not in the page's own work. Job L is asked to confirm or refute exactly that.

The owner uses an iPhone, in Safari and from a Home Screen icon. Nothing has been measured on an iPhone.

## What the next version already changes

Do not propose these as new; say whether your measurements suggest they will help. (1) A stopwatch on the owner's devices: every call timed by its name, shown to him and read by the builder each morning. (2) Each map's grid of the wind on the water fetched a few seconds after the opening and after a switch of spot, before the map is opened, at every spot. (3) A part that is being fetched quietly, and whose page the visitor opens meanwhile, now draws when it lands; in the live version that page stays on "Loading…" until something else is tapped.
