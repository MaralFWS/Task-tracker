ACTION TRACKER — PWA
====================

HOW TO USE LOCALLY
------------------
You cannot open index.html directly as a file (PWAs need a web server).
Instead, run one of these one-liners in this folder:

  Python 3:   python3 -m http.server 8080
  Node:       npx serve .
  PHP:        php -S localhost:8080

Then open: http://localhost:8080

HOW TO HOST FOR YOUR TEAM (free, 5 minutes)
--------------------------------------------
1. Create a free account at https://github.com
2. Create a new repository (e.g. "action-tracker")
3. Upload all files in this folder
4. Go to Settings → Pages → Source: main branch / root
5. Your app is live at: https://YOUR-USERNAME.github.io/action-tracker
6. Share that URL with colleagues — they can install it as an app from Chrome/Edge

INSTALL AS APP
--------------
Once hosted, open the URL in Chrome or Edge.
Look for the install icon (⊕) in the address bar, or wait for the banner.
Click Install — it appears in your taskbar/dock like a native app.

DATA & SYNC
-----------
Each person's data is stored locally in their browser (localStorage).
To share updates: use Export → send the .json → colleagues Import it.

FILES
-----
index.html    — the full application
manifest.json — makes it installable as an app
sw.js         — enables offline mode and caching
icon-192.png  — app icon (small)
icon-512.png  — app icon (large)
