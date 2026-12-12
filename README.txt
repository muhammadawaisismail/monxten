MONXTEN website — how to keep it and put it online
====================================================

WHAT IS IN THIS FOLDER
  index.html        The whole website: design, 3D animation and all 74 calculators.
  img/              The two inverter photos used on the opening screen.
  vendor/           Libraries the site uses, stored locally so the site never
                    depends on outside servers:
                      three.min.js  (3D animation, MIT licence)
                      katex/        (maths formulas, MIT licence)

Keep these files together. Do not rename the folders.


1) OPEN IT ON YOUR COMPUTER
  Double-click index.html. It opens in your browser and works without a server.
  Tip: keep a backup copy of this folder in Google Drive, OneDrive or a USB drive.


2) PUT IT ONLINE FOR FREE WITH GITHUB PAGES (recommended)
  You already have the GitHub Student Developer Pack, so this is the easiest route.

  a. Sign in at github.com and click "New repository".
     Name it, for example: monxten   (set it to Public)
  b. In the new repository click "Add file" > "Upload files".
     Drag in EVERYTHING inside this folder (index.html, img, vendor, README.txt).
     Click "Commit changes".
  c. Open Settings > Pages.
     Under "Build and deployment" choose: Source = Deploy from a branch,
     Branch = main, Folder = / (root). Click Save.
  d. After a minute or two your site is live at:
        https://YOUR-USERNAME.github.io/monxten/


3) CONNECT YOUR OWN DOMAIN (for example monxten.com)
  a. Buy or claim a domain. The Student Pack has included free-domain offers
     from registrars such as Namecheap or Name.com; check
     education.github.com/pack for the current offer.
  b. In GitHub: Settings > Pages > Custom domain, type your domain
     (for example www.monxten.com) and click Save. Tick "Enforce HTTPS"
     once it becomes available.
  c. At your domain registrar, open DNS settings and add:
        Type CNAME   Host: www   Value: YOUR-USERNAME.github.io
     and for the bare domain (monxten.com) add four A records:
        Type A   Host: @   Value: 185.199.108.153
        Type A   Host: @   Value: 185.199.109.153
        Type A   Host: @   Value: 185.199.110.153
        Type A   Host: @   Value: 185.199.111.153
     (These are GitHub Pages' addresses at the time of writing. Check GitHub's
     help page "Managing a custom domain for your GitHub Pages site" if they
     have changed.)
  d. DNS can take from a few minutes up to 24-48 hours to update.

  Other free hosts that work the same way (upload the folder):
  Cloudflare Pages, Netlify.


4) UPDATING THE SITE LATER
  Replace index.html (or any file) in the GitHub repository with the new
  version and commit. The live site updates within a minute or two.


NOTES
  - The site is static: there is no server, no database and no password
    anywhere in these files. All calculations run in the visitor's browser.
  - The heading font (Sora/Inter) loads from Google Fonts when online; without
    internet the site uses a normal system font and still works.
  - The owner/admin features described in the original brief (login, user
    management, database) need a separate backend and are not part of this
    static site.
  - Results are design estimates under the assumptions shown on each tool.
