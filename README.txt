NEXUS GAMING - Progressive Web App (v2)
======================================

FILES
-----
  index.html            Home page
  games.html            Game library with genre filters and search
  news.html             News (fictional sample stories)
  about.html            About page
  contact.html          Contact form (front-end only, validated in the browser)
  offline.html          Offline fallback page
  manifest.webmanifest  Web app manifest (name, icons, start_url, display)
  manifest.json         Identical copy of the manifest (for compatibility)
  service-worker.js     Caches all pages/icons for offline use
                  App icons (PNG 192, 512, 512 maskable, 180, 32 + SVG)

1) OPENING ON YOUR PHONE
------------------------
Double-tapping index.html in a file manager opens the site in Chrome and you can
browse every page normally. All links are relative and all CSS/JS is inside the
HTML files, so nothing needs the internet.

However: Android Chrome only allows service workers and installing a site as a
real app ("Install app" / "Add to Home screen" with full-screen standalone mode)
when the site is served over HTTPS (or from localhost). When a file is opened
directly from storage (file://...), Chrome treats it as insecure, so the offline
cache and full PWA install are disabled. The app skips service-worker
registration in that case, so you won't see errors - it just behaves like a
normal web page.

2) EASIEST WAYS TO HOST IT FOR FREE (HTTPS)
------------------------------------------
Option A - Netlify Drop (no account needed for a quick test):
  1. On a computer, go to https://app.netlify.com/drop
  2. Drag the "nexus-gaming-pwa" FOLDER onto the page.
  3. You get an https://....netlify.app address. Open it on your phone.

Option B - GitHub Pages:
  1. Create a GitHub repository and upload the CONTENTS of the
     "nexus-gaming-pwa" folder (index.html must be at the top level).
  2. Repository Settings > Pages > Deploy from branch > main / root > Save.
  3. After a minute your site is live at https://<user>.github.io/<repo>/

3) INSTALL ON ANDROID CHROME
----------------------------
  1. Open the https:// address from step 2 in Chrome on your Android phone.
  2. Tap the three-dot menu (top right).
  3. Tap "Add to Home screen" or "Install app" and confirm.
  4. The NEXUS icon appears on your home screen and opens full-screen,
     and the pages keep working offline.

TIP: Extract the .zip version of this package on Android if the .tar.gz
version shows empty/null content - Android file managers handle .zip far
more reliably.
