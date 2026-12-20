# HungerGamesPhoBo

A webcam photobooth in the style of the reaping-day movie booths (a personal side project).
It takes 3 photos and puts them on a 2×6 inch strip with a poster panel at the bottom.

- 3 frames: **Navy sky**, **Cream wreath**, **Navy valley**
- The bottom pictures are in `art/` (`navy-sky.webp`, `cream-wreath.webp`, `navy-valley.webp`).
  The page reads them from `art/posters.js`, which holds the same three pictures packed as text,
  so the page also works when you open `index.html` straight from the folder.
  If `art/posters.js` is missing, the page draws its own sunrise art instead.
- Type your own small line (top of the navy strip, bottom of the others).
  The big title and second line go on post pictures.
- 3, 5 or 10 second countdown, flash and shutter sound
- Photo looks: booth (bright), natural, black and white, warm, cool
- Download the strip as a PNG (1200 × 3600 px = 2×6 in at 600 dpi)
- Print 4×6 with two strips side by side, like a real booth
- Tick up to 3 strips to make one post picture (4:5, for Facebook or Instagram)
- **Your PNG**: load any PNG frame with see-through windows and the booth puts the photos behind it

Photos never leave the device. Nothing is uploaded anywhere.

## Use it on a computer

Double-click `index.html`. It opens in your browser (Chrome or Edge work best).
Click **Allow** when it asks for the camera.

## Put it online with GitHub Pages (so it works on your phone)

Phones only let a web page use the camera if the page has an `https://` link.
GitHub Pages gives you one.

1. Commit and push this folder to GitHub.
2. On GitHub, open the repository → **Settings** → **Pages** (left side).
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**,
   **Branch** to **main**, folder **/ (root)**, then click **Save**.
4. Wait about 1 minute. The link shows at the top of the Pages screen:
   `https://<your-username>.github.io/<repository-name>/`
5. Open that link on your phone (Chrome on Android, Safari on iPhone) and tap **Allow** for the camera.
   Use the **Camera** menu to switch between the front and back camera.

Note: a GitHub Pages site can be opened by anyone who has the link, even if the repository is private.
On a free GitHub account, Pages does not work for private repositories at all.
