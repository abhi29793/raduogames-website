# RA Duo Games website

Files:
- `index.html` — homepage (hero with playable Color Tap mini game, games, about, contact)
- `privacy-policy.html` — privacy policy for Play Store listings and AdMob
- `assets/` — Jam Escape icon and screenshots used on the homepage (upload this folder too)
- `app-ads.txt` — fill in your AdMob publisher ID once AdMob is set up

Before going live, check the contact email (`raduogames@gmail.com`) in both HTML files matches the Gmail you actually create.

## Host it free on GitHub Pages (about 15 minutes)

1. Create a free account at github.com (use the studio Gmail).
2. Create a new **public** repository named `raduogames.github.io` (replace `raduogames` with your GitHub username if different).
3. Click **Add file > Upload files**, drag in `index.html`, `privacy-policy.html`, `app-ads.txt` and the `assets` folder, and click **Commit changes**.
4. Open **Settings > Pages**, set Source to **Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
5. In a minute or two the site is live at `https://<username>.github.io`.

## Connect raduogames.com (optional, after buying the domain)

1. In the repo, **Settings > Pages > Custom domain**, enter `raduogames.com` and save.
2. At your domain registrar's DNS settings add:
   - four `A` records for `@` pointing to `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - a `CNAME` record for `www` pointing to `<username>.github.io`
3. Wait for DNS (up to 24 hours), then tick **Enforce HTTPS** in Settings > Pages.

## What goes where in Play Console

- **Website** field in each game's store listing: `https://raduogames.com` (or the github.io URL)
- **Privacy policy URL**: `https://raduogames.com/privacy-policy.html`
- AdMob checks `https://raduogames.com/app-ads.txt` automatically once the website is in your store listing.

## Playable Jam Escape demo

The homepage demo loads the real Jam Escape web build from `play/jam-escape/`. Only `game.html` is saved in this folder. The rest of the build (main.dart.js, canvaskit/, assets/, flutter.js, flutter_bootstrap.js, manifest.json, version.json, favicon.png) comes from running `flutter build web --base-href ./` in the Jam Escape project and copying `build/web/*` (except its index.html) into `play/jam-escape/` before uploading to GitHub Pages. It adds about 10 MB, loaded only when a visitor taps "Play Jam Escape".
