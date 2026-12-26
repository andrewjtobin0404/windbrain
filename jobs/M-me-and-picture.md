# Job M. "Me", and the profile picture

## Why

The app's fourth tab is called "Settings" (`screens/settings-visitor.png` shows it for a visitor who is not signed in). For a signed-in user its first rows are the user's own: a profile row with a circle that shows the first letter of their name, then their rig, their sessions and the spots they follow; the app's own settings come under those. The owner asks two things:

1. "Instead of settings, does it make more sense to call this section "Me"?"
2. "use the user's two initials ... Give users the option to upload their own profile picture, a photo of themselves or anything else. Use best/Apple practices for how to display the profile picture. For example, does it appear in the navigation bar above "Me" or only on the actual "Me" page?"

The app is a web app opened in a phone's browser or from a home-screen icon, with a tab bar of four tabs at the foot: Forecast, Calendar, Spots, Settings.

## M1. What the personal tab is called and holds (`M/M1-tabs.csv`)

For Apple's own iPhone apps that have an account area, and for at least twelve widely used, well-made phone apps of other makers (sports and session tracking, weather, maps, music, messaging, shopping; say which version or date you looked at, and from what source: the maker's own help pages and App Store screenshots first): the name of the personal tab or entry ("Me", "You", "Profile", "Account", "Settings", a picture with no word); where it sits (a tab, a picture in a corner, a row in a list); its icon; what its first screen holds, in order; where the app's settings are from there. One row an app, with the source of each row.

## M2. What Apple's guidelines say (`M/M2-apple.md`)

From Apple's Human Interface Guidelines and Apple's developer documentation, quoted with the page and the date you opened it: on tab bars (how many tabs, naming, icons); on profile and account entry points; on avatars and monograms (initials: how many letters, which letters for one-word and many-word names and for names in scripts without capitals such as Hebrew; colours; fallbacks); on picking a photo (the system photo picker, what permission it needs); on cropping to a circle. Where the guidelines are silent, say so; do not fill in.

## M3. Choosing, cutting and keeping a picture in a web app (`M/M3-picture.md`)

With sources (browser makers' documentation, standards, the documentation of the platform named below):

- How a web page on an iPhone and on Android lets a user choose a photo or take one, what the user is asked, and what the page receives (formats, including Apple's own photo format; typical sizes; the orientation flag).
- How to cut it to a square and make it small in the browser before anything is sent (canvas; which output formats every current phone browser can write; what size and quality well-known services use for an avatar, with their published figures).
- What should be removed before it is stored (location and other data inside the photo), and how.
- Where a small web app usually keeps such pictures, and the published limits of each choice. The app's server is a Google Apps Script web app; give the documented limits that matter for that (the size of one stored property and of all of them, of one request, of a spreadsheet cell, of a file made in the owner's Drive, daily quotas), each with its source.
- Privacy and safety practice that published guidance asks of a service that lets users upload a picture seen by others, and of one where only the user sees it. The owner has not yet decided who sees a picture.

## M4. One page (`M/M4-summary.md`)

What most of the apps in M1 do on each of the owner's questions, in one line each, with the count ("9 of 14"). Then what Apple's guidance says on each, or that it is silent. No recommendation beyond that.
