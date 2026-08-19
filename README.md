# Mc Donald Chiromo Daily Ledger

A single-page, mobile-friendly savings & task tracker. Pure HTML/CSS/JS —
no build step, no dependencies, no backend. Everything (state, styling,
logic) lives in `index.html`, and data is stored in the browser's
`localStorage`.

## Local preview

Just open the file directly:

```bash
open index.html          # macOS
xdg-open index.html      # Linux
start index.html         # Windows
```

Or serve it locally (recommended, avoids any file:// quirks):

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploy to GitHub Pages

1. Create a new GitHub repository (or use an existing one) and push this
   folder's contents to it:

   ```bash
   git init
   git add .
   git commit -m "Initial commit: Mc Donald Chiromo Daily Ledger"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<your-repo>.git
   git push -u origin main
   ```

2. On GitHub, go to **Settings → Pages**.
3. Under **Build and deployment → Source**, choose **Deploy from a branch**.
4. Pick the **main** branch and the **/ (root)** folder, then **Save**.
5. GitHub will publish the site at:

   ```
   https://<your-username>.github.io/<your-repo>/
   ```

   (First deploy can take a minute or two.)

The included `.nojekyll` file tells GitHub Pages to skip Jekyll
processing, since this is a plain static site.

## Notes

- Data is saved per-browser via `localStorage` — it does not sync across
  devices and clearing browser data will reset it.
- Optimized for mobile (Android) use: large tap targets, stacked forms
  on narrow screens, safe-area padding for notched devices.
- No API keys, secrets, or server-side code — safe to publish as a
  fully public static site.
