# How the app keeps a sign-in today

Written Dec. 24, 2026 by the build, from the app's page code.

- The app has one owner. Signing in means typing a secret code once into a field on the page. The page sends the code to the app's server with a call of its own; the server answers yes or no. A visit to the page with the code in the address does the same. On yes the page keeps the code in the browser's `localStorage` under one key, for the page's own origin, and from then on sends it with each owner request. If writing to `localStorage` throws, the code is kept in memory for that open page only.
- There is no cookie, no server session, no expiry set by the app, and no refresh. The code stays valid on the server until the owner makes a new one. If the server ever answers that a stored code no longer works, the page removes it and asks again.
- The page reaches the user two ways. (1) From the owner's own website domain: a small static site loads the app's page as a file of its own and that page calls a Google Apps Script web app for its data. Here `localStorage` belongs to the website's origin. (2) Directly from the Google Apps Script web app's address, where Google serves the page inside its sandbox frame on a Google user-content origin; here `localStorage` belongs to that frame's origin, inside a page of another site.
- The owner uses an iPhone, in the browser and from a Home Screen icon. The build does not know which of the two ways his icon opens, how often he opens each, or whether he uses private tabs.
- When a new version of the app is deployed, the website serves a new page file from a new path on the same origin.
- What he reports: he signs in, and some time later he is signed out again; it happens again and again, on his phone above all. No pattern of days has been recorded.
