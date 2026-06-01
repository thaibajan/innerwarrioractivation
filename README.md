# Inner Warrior Activation — landing page

Single static page. No build step. Deploys to Vercel as-is.

Links are set: Calendly (`calendly.com/tanaa/coffeewithtanaa`) and Instagram (`@tanaabuilds`).

## Photos

Both photos are already included in `images/` (`hero.jpg` and `story.jpg`), optimised for web. To swap either later, just replace the file with the same name. If a photo is missing, the page falls back to a styled placeholder.

## Deploy to Vercel

1. Create a new GitHub repo, add `index.html` (+ the `images/` folder) at the root.
2. In Vercel: **Add New → Project → Import** the repo. Framework preset: **Other**. No build command needed.
3. Deploy. Then add your custom domain `innerwarrioractivation.com` under **Settings → Domains** and point your DNS at Vercel.
4. Once it's live, paste `https://innerwarrioractivation.com` into Stripe → Business details → Business website, and resubmit.
