# Boots – The Gift Stop: BA briefing forms

Mobile-friendly briefing and sign-off forms for BA1–BA4. Plain HTML, no build step.

Role links (add to your site URL):
- `#ba1` Spin the Wheel
- `#ba2` Hotline and queue
- `#ba3` Shark Mask trials and queue management
- `#ba4` Remote hotline

## Deploy on Cloudflare (from GitHub)
1. Push this folder to a GitHub repo.
2. Cloudflare dashboard > Workers & Pages > Create > Pages > Connect to Git.
3. Pick the repo. Framework preset: None. Build command: leave empty. Build output directory: `public`.
4. Save and Deploy. Your site is live at `https://<project>.pages.dev`.

Every push to the main branch redeploys automatically.

(Alternative: `npx wrangler deploy` uses `wrangler.jsonc` to publish `public/` as a Worker with static assets.)

## Notes
- Signed records stay on the BA's own phone; they screenshot or copy the confirmation and send it to the Team Leader.
- Edit briefing text in `public/index.html`.
