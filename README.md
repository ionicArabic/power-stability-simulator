# Power Stability Simulator · Netlify site

```
netlify-site/
├─ netlify.toml              publish folder = public, short links /1 … /30
├─ public/                   ← this is what goes online
│  ├─ index.html             series page: all 30 days, live ones are clickable
│  ├─ assets/                presenter.jpg, og-home.png (link preview for the home page)
│  └─ day-01/                index.html (the simulation) + og.png (1200×630 link preview)
└─ templates/
   └─ day-template.html      starting point for day-02 … day-30 (not published)
```

## Deploy (first time)
**Option A, drag and drop:** Netlify → your site → Deploys → drag the `public` folder onto the page.
(Drag-and-drop ignores netlify.toml, so the /1 … /30 short links only work with option B.)

**Option B, GitHub (recommended):** push the whole `netlify-site` folder to a repo, then in Netlify
choose Site configuration → Build & deploy → Link repository. No build command. Every push publishes.

Deploying replaces whatever is at the root of power-system-simulations.netlify.app today.
If you want to keep the current simulator, put it in `public/grid-simulator/index.html` first.

## Add a new day (e.g. day 2)
1. Copy `templates/day-template.html` to `public/day-02/index.html`.
2. Replace every `{{...}}`: `{{NN}}` = 02, `{{N_AR}}` = ٢, `{{SIM_NAME}}`, `{{DAY_TITLE}}`, `{{ONE_SENTENCE}}`.
3. Put the simulation inside `<main>`.
   For a time-domain sim, keep the optional status strip, speed chips (1×/0.5×/0.25×) and `SimKit` script: multiply the frame dt by `SimKit.speed`, and drive any "swinging/under disturbance" state with `SimKit.settle(...)` so the verdict does not flicker. Keep status messages short (the strip is a fixed 2 lines). For a static sim, delete those three pieces.
4. Add `public/day-02/og.png` (1200×630, same style as day-01/og.png).
5. In `public/index.html`, change `const LIVE=[1];` to `const LIVE=[1,2];`.
6. Deploy. Never edit or rename a day folder after its post is live.

## Check a link preview before posting
- LinkedIn: https://www.linkedin.com/post-inspector/ (also refreshes a cached preview)
- Add a tag per platform to see where clicks come from: `/day-01/?utm_source=linkedin`
