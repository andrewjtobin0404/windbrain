# Wind Brain: the second hand-over, Dec. 25, 2026

Read this page to its end, then the page of the job you are doing, then begin at once.

## 0. Where this folder is

Every path on this page and on the job pages is relative to this address:

`https://raw.githubusercontent.com/andrewjtobin0404/windbrain/handover-dec25/`

So this page is `https://raw.githubusercontent.com/andrewjtobin0404/windbrain/handover-dec25/START-HERE.md` and job L is `https://raw.githubusercontent.com/andrewjtobin0404/windbrain/handover-dec25/jobs/L-speed.md`. The whole folder as one zip file: `https://github.com/andrewjtobin0404/windbrain/archive/refs/heads/handover-dec25.zip`. The same folder for browsing: `https://github.com/andrewjtobin0404/windbrain/tree/handover-dec25`. If your tools can download and unpack the zip, do that first and work from the files. The full list of files is in `FILES.md`.

**You work alone and in one round.** The owner pastes one prompt and does not follow up. Do not ask him anything: every choice you would ask about, make yourself, say which reading you took, and go on. If you cannot do part of a job, say exactly what stopped you and do the rest.

## 1. What this is

Wind Brain is a web app that tells windsurfers what the wind is and will be at six spots in Israel: Ma'agan and Gino (Kfar Nahum) on the Sea of Galilee; Dor, Sdot Yam and Bat Galim on the Mediterranean; and Eilat (shown in the app as "Reef"). Its owner is one windsurfer, who is not a programmer. A coding assistant builds the app with him and wrote this hand-over. The answers come back to that builder, not to the owner, so write for a technical reader who will test every claim before using it.

The hand-over of Dec. 24, 2026 asked eight research jobs (W, A, S, U, T, B, C, D) and was answered with a file named `wind-brain-answers-dec24.zip`. **This hand-over asks none of that again.** It asks for four things of another kind: one errand, and three jobs that need what the builder does not have, which is a browser on the open internet looking at the live site from outside.

Why the builder cannot do these itself: by the owner's standing rules the builder's machine does not open the live app. It tests each new version against a stand-in server on its own machine. So it has never measured how long the live site takes, never tapped through it, and never looked at the cameras' pictures with any eyes but its own.

## 2. The jobs, in order

| Job | Page | In one line |
|---|---|---|
| Z | `jobs/Z-earlier-answers-in-parts.md` | The answers of Dec. 24 again, as files no larger than 8 MB each. Five minutes. Do it first |
| L | `jobs/L-speed.md` | Where the time goes when the live site is used, measured from outside, and the mends ranked |
| G | `jobs/G-glitches.md` | Every control a visitor can reach, tapped; faults with the steps that make them; faults of timing looked for on purpose |
| K | `jobs/K-cameras.md` | The beach cameras the next version links to, looked at twice, and a search for better ones |

**If the prompt that sent you here names one job, do that job only, as deeply as you can.** If it names none, do them in the order of the table, each whole before the next. If time or room runs out, stop at the end of a table or section, write STOPPED HERE with what is left, and return what you have. A job done whole is worth more than three done thinly.

## 3. What is in this folder

- `facts/HOW-IT-LOADS.md`: how the site reaches a phone, in the builder's words, and what the builder has measured so far. For jobs L and G.
- `facts/KNOWN.md`: the faults the builder already knows, mended in the next version or not. For job G.
- `facts/CAMERAS.md`: the six spots and the camera links chosen. For job K.
- The six surf areas with their positions are on a page of the first hand-over, still public: `https://raw.githubusercontent.com/andrewjtobin0404/windbrain/handover-dec24/facts/SPOTS.md`.

## 4. The live site: what you may do, and only if the owner's prompt says so

The first hand-over forbade opening the app. **This one allows it, on one condition: the prompt that sent you here says, in the owner's words, that you may open his public website as a visitor.** If the prompt does not say so, open nothing of the site, do the parts of each job that need no visit (each job page says which), and say at the top of your `README.md` that the visit was not allowed.

The site: `https://windbrainapp.com`. Its files are public in the repository `andrewjtobin0404/windbrain`, branch `main` (`index.html`, `sw.js`, `app/now.json` and the page file that `app/now.json` names). The page gets its figures from a second place, a Google Apps Script web app, which this hand-over calls **the app's server**.

The limits of a visit, every one of them binding:

1. **A visitor only.** Never sign in, never try a key or a password, never open an address that the page itself did not ask for. Do not call the app's server from a script of your own: the only requests that reach it are the ones the page makes while you use it as a person would.
2. **Read and tap; send nothing.** Do not turn on alerts or notifications, do not fill in or submit any form, do not use "Share", do not install anything. If a tap would send something of yours to the server, do not make it; list the control as "not pressed" with the reason.
3. **Gently.** One browser at a time. At least 3 seconds between openings of the site. No more than 400 openings of the site in all, across jobs L and G together; keep the count and report it.
4. **The app's server has no name in your answers.** Never write its address, any part of it, or any query string, in any file you return, and no screenshot of an address bar or a network panel that shows it. Write "the app's server" and the name of the call (the page names each call it makes).
5. A phone-size screen throughout: 390 by 844 CSS pixels, touch, a current mobile browser's identity. Say which browser engine and version you drove, and from which country your browser reached the internet (the owner is in Israel).
6. Stop at once, and say so, if the site answers with errors that look like a limit reached (repeated refusals, a quota message).

## 5. Rules for every job

1. **What you report, you saw or measured in this job,** and you say how: the tool, the time (Israel time, UTC+2, and UTC), the number of tries. A fault seen once in ten tries is reported as one in ten, not as a fault that "happens".
2. **A fact from a document counts only with its source:** the document you opened in this job, the place in it, and the words copied. Vendor documentation first; an issue tracker or someone's measurements are marked as such. Sources that disagree are both given.
3. **A blank is NOT FOUND or NOT DONE, with what you tried.** Never fill one from general knowledge. Where a job asks for your estimate, every step is marked measured, published or judgement, and a number comes with a range.
4. Every number you compute comes from a script you include, which runs offline on files you include (your recorded timings among them).
5. Public sources only. Nothing behind a sign-in. **Never open the web pages of Windguru or WindFinder,** and never a page that this folder marks "not to be opened". Contact nobody. Use no account of the owner's.
6. No essays, no advice on how the build should be run, no restating of these instructions. Tables and short text.
7. Before you finish, make a second pass of your own over every table: each row has its source, its measurement or its mark; each computed number can be made again from your script. Say at the top of your `README.md` what the pass found and changed.
8. Nothing you return goes into the app on your word. Where you are unsure, say so plainly; a wrong finding stated firmly costs the build more than an honest "seen once, could not repeat".

## 6. What to send back

**No file larger than 8 MB.** The builder's route to the owner's files takes nothing bigger, which is how the first answers got stuck.

- From job Z: the parts it names.
- From jobs L, G and K: `wind-brain-answers-dec25.zip`, or `wind-brain-answers-dec25-part1.zip`, `-part2.zip` and so on if one file would pass 8 MB (text, tables and scripts in part 1; pictures in the later parts). In it:
  - `README.md`: which jobs are whole, which stopped and where, whether the visit was allowed and how many openings you made, what your second pass changed, and every place where you believe a page of this folder is wrong.
  - One folder for each job you did, named by its letter, holding the files that job's page names.
  - `sources.csv`: id, full citation, address, date opened, the words copied, read whole or in part.
- Pictures: PNG or JPEG, no wider than 800 pixels, each under 150 KB, and none that shows an address bar.

No key, password, private address or personal detail of anyone in any file.

Tell the owner one thing only when you finish: "Done. Put these files in your Google Drive folder Wind Brain build archive." If you can write to that Drive folder yourself, put the files there and say so.
