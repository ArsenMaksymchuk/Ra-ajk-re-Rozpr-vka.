# Deployment

## Netlify (fastest, no account needed for a test)
1. Open app.netlify.com/drop.
2. Drag this folder onto the page.
3. You get a link like `something.netlify.app` in a few seconds.
4. Create a free account and click **Claim site** to keep it online, then rename it (e.g. `rozpravka-kosice`).

## Vercel (drag & drop)
1. vercel.com → Add New → Project.
2. Drag this folder in (or push it to GitHub and import it).
3. Framework preset: **Other**. No build command, output directory: `.`
4. Deploy.

## Vercel CLI
```bash
npm i -g vercel
cd rozpravka-site
vercel --prod
```

## Custom domain
Project → Settings → Domains → add e.g. `rozpravka-kosice.sk` and follow the DNS instructions from your registrar.

## Before going live
Get the owner's approval — the site uses the café's name, photos and reviews.
