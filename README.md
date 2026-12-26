# Daniel's Games

Static HTML/CSS/JS games, published free via GitHub Pages (no build step).

- `carcombat/` — Extreme City Driving
- `sinkcity/` — Sink City
- `index.html` (root) — landing page linking all games; add a card per new game

## Publishing (GitHub Pages + custom domain)

Repo: `tekanaid-user/games` (public, so Pages is free). Custom domain `daniel.gabrails.com` is set in the root `CNAME` file.

1. Pages is enabled from branch `main`, folder `/ (root)` (equivalent API as owner):
   `gh api -X POST repos/tekanaid-user/games/pages -f source[branch]=main -f source[path]=/`
   then set the domain: `gh api -X PUT repos/tekanaid-user/games/pages -f cname=daniel.gabrails.com`
2. Push to `main`; Pages rebuilds in ~1 minute. The site appears at `https://tekanaid-user.github.io/games/` and, once DNS below resolves, at `https://daniel.gabrails.com/`.
3. **Cloudflare DNS** for the `gabrails.com` zone — add:
   - Type `CNAME`, Name `daniel`, Target `tekanaid-user.github.io`, **Proxy status: DNS only (grey cloud, proxy OFF)**. (Proxied records break GitHub Pages' certificate.)
4. In repo Settings → Pages → Custom domain, confirm `daniel.gabrails.com` shows **DNS check successful** and **Enforce HTTPS** is on. Certificate issuance can take a few minutes after DNS resolves.

## Adding a game

Create a folder (`newgame/index.html`, `style.css`, `game.js`), then add a card to the root `index.html`. Push to `main` and it's live — no other config.

## Future: Firebase (not set up yet)

Deferred by request. When ready, the free Spark plan covers Authentication (e.g. Google sign-in) and a small amount of Firestore. That means: create a Firebase project in the browser (needs Sam's Google account), enable Auth + Firestore, paste the web `firebaseConfig` into a config file, and deploy `firestore.rules`. GitHub Pages hosting stays as-is; Firebase is only used from the browser via its JS SDK, and the games work without it until you opt in.
