# Job S. Signed out again and again on the iPhone

## Why

The owner signs in to the app on his iPhone and finds himself signed out again, over and over, "on his phone above all". The build has not found the cause. `facts/SIGN-IN.md` says how the app keeps a sign-in today. He uses the app in the phone's browser and as an icon on the Home Screen.

## S1. The causes (`S/S1-causes.md`)

Every way in which a web app of this build, on current iOS and the two versions before it, can lose what it stored on the device, each with the vendor's own documentation or the browser engine's own notes quoted, the iOS versions it applies to, and whether it applies to (a) a page on the owner's own website domain in Safari, (b) the same page opened from a Home Screen icon, (c) a page served by Google Apps Script inside Google's sandbox frame, (d) a private tab. At least: the cap on script-written storage after days without a visit; separate storage for the browser and a Home Screen app, and for each Home Screen icon; storage of a frame from another site being partitioned or blocked; storage cleared under pressure or by settings; a changed address or a redirect that changes the origin; a new version of the page being served from another path.

For each cause: how likely it is here, given `facts/SIGN-IN.md`, and **a test the owner can do on his phone in five minutes with no tools** that tells whether it is the one (what to tap, what he will see if it is, what if it is not). Order the tests so that the fewest settle it.

## S2. The designs that keep a sign-in (`S/S2-designs.md`)

For an app whose page is a static file on a website and whose data comes from a Google Apps Script web app (no server of its own that can set a cookie on the website's domain), the ways to keep one owner signed in for months on an iPhone, in the browser and from the Home Screen: each with how it works, what it needs (a server-set cookie and how to get one in this setup, a passkey, sign-in with a Google account, the Storage Access API, asking for persistent storage, a small proxy), what it survives from S1, what it costs to build, its security weaknesses, and the documentation quoted. Then one recommendation, with the second-best and why not.

## S3. A check list for the builder (`S/S3-checklist.md`)

Ten lines at most: what to change in the page, in order, and how to prove each on a real iPhone.
