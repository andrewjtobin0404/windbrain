# Wind Brain: the hand-over of Dec. 24, 2026

Read this page to its end, then the page of the job you are doing, then begin at once.

## 0. Where this folder is

Every path on this page and on the job pages is relative to this address:

`https://raw.githubusercontent.com/andrewjtobin0404/windbrain/handover-dec24/`

So this page is `https://raw.githubusercontent.com/andrewjtobin0404/windbrain/handover-dec24/START-HERE.md` and job W is `https://raw.githubusercontent.com/andrewjtobin0404/windbrain/handover-dec24/jobs/W-waves.md`. The whole folder as one zip file: `https://github.com/andrewjtobin0404/windbrain/archive/refs/heads/handover-dec24.zip`. The same folder for browsing: `https://github.com/andrewjtobin0404/windbrain/tree/handover-dec24`. If your tools can download and unpack the zip, do that first and work from the files. The full list of files is in `FILES.md`.

**You work alone and in one round.** The owner pastes one prompt and does not follow up. Do not ask him anything: every choice you would ask about, make yourself, say which reading you took, and go on. If you cannot do part of a job, say exactly what stopped you and do the rest.

## 1. What this is

Wind Brain is a web app that tells windsurfers what the wind is and will be at six spots in Israel: Ma'agan and Gino (Kfar Nahum) on the Sea of Galilee; Dor, Sdot Yam and Bat Galim on the Mediterranean; and Eilat (shown in the app as "Reef"). Its owner is one windsurfer, who is not a programmer. A coding assistant builds the app with him and wrote this hand-over. The answers come back to that builder, not to the owner, so write for a technical reader who will test every claim before using it.

The owner's goals, in his words: "to create the best possible estimates of the 'reality,' the best possible forecasts of that reality" and to "update the app for optimal functionality and user experience." The "reality" is the wind on the water where he surfs: the 10-minute mean wind at 10 m above the water at one point in each spot's surf area, and the highest 3-second gust in those ten minutes.

You answered 24 research assignments for this build earlier in December. This hand-over does not ask those again. It asks for eight things the build still lacks.

## 2. The jobs, in the order of their worth to the build

| Job | Page | In one line |
|---|---|---|
| W | `jobs/W-waves.md` | Wave measurements near the three Mediterranean spots, the change from open sea to each surf area, and what wave height does to a windsurfing day |
| A | `jobs/A-wind-on-the-water.md` | Your own estimate, from physics, published measurements and wind maps, of how each meter relates to the wind where he surfs |
| S | `jobs/S-sign-in-on-the-iphone.md` | Why this kind of web app loses its sign-in on an iPhone, and the designs that keep it |
| U | `jobs/U-design-review.md` | A review of every screen against Apple's standards, from four chairs |
| T | `jobs/T-test-rule.md` | A statistician's review of the rule by which the app adopts a better forecast |
| B | `jobs/B-meters.md` | Where each wind meter stands and how high its sensor is |
| C | `jobs/C-readings.md` | A plan for the owner's own readings at the water with the meter he has |
| D | `jobs/D-notice.md` | The port notice on leaving the Sea of Galilee before sunset |

**If the prompt that sent you here names one job, do that job only, as deeply as you can.** If it names none, do them in the order of the table, each whole before the next. If time or room runs out, stop at the end of a table or section, write STOPPED HERE with what is left, and return what you have. A job done whole is worth more than three done thinly.

## 3. What is in this folder

- `facts/SPOTS.md`: the six surf areas and every instrument near each, with position, distance, bearing and sensor height as far as known.
- `facts/WAVES.md`: what the build has measured about waves, for job W.
- `facts/TEST-RULE.md`: the rule and the figures behind it, for job T.
- `facts/SIGN-IN.md`: how the app keeps a sign-in, for job S.
- `screens/`: 40 pictures of the app's pages as a visitor sees them on a phone, for job U; `screens/INDEX.md` lists them.

The build's own figures for the wind on the water are **left out on purpose** (job A says why). Do not go looking for them.

## 4. Rules for every job

1. **A fact counts only with its source:** the document you opened in this job, the place in it, and the words copied (in the original language, with an English translation where it is not English). An abstract or a second-hand value is marked as such. Sources that disagree are both given, not averaged.
2. **A blank is NOT FOUND, with the searches you made.** Never fill one from general knowledge or from the type of thing it is. The one exception is where a job asks for your estimate; there every step is marked measured, published or judgement.
3. **A number with a range is the required form of an estimate.** "Unknown", "it depends" and "needs validation" are not answers where a job asks for an estimate. Where the evidence is thin the range is wide, and you say what would narrow it.
4. Every wind number comes with its height, its averaging time and its kind (mean or gust). Knots; 1 kn = 1852/3600 m/s. Directions are where the wind comes from, in true degrees. Wave heights say which height (significant, maximum) and where (which point, what depth).
5. Every number you compute comes from a script you include, which runs offline on files you include.
6. Public sources only. Nothing behind a sign-in. **Never open the web pages of Windguru or WindFinder.** Contact nobody. Use no account of the owner's. Do not try to find or open the app itself: the pictures in `screens/` are what you review.
7. No essays, no advice on how the build should be run, no restating of these instructions. Tables and short text.
8. Before you finish, make a second pass of your own over every table: each row has its source or its mark; each "not found" lists its searches; each computed number can be made again from your script. Say at the top of your `README.md` what the pass found and changed.
9. Nothing you return goes into the app on your word. Where you are unsure, say so plainly; a wrong figure stated firmly costs the build more than an honest range.

## 5. What to send back

One zip file named `wind-brain-answers-dec24.zip`. In it:

- `README.md`: which jobs are whole, which stopped and where, what your second pass changed, and every place where you believe a page of this folder is wrong.
- One folder for each job you did, named by its letter, holding the files that job's page names.
- `sources.csv`: id, full citation, address, date opened, the words copied, read whole or in part. Every row of every table points here by id.

No key, password, private address or personal detail of anyone in any file.

Tell the owner one thing only when you finish: "Done. Put this file in your chat with the builder, or in your Google Drive folder Wind Brain build archive." If you can write to that Drive folder yourself, put the file there and say so.
