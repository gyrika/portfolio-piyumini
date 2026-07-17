# Piyumini Abeysundara — Portfolio

A static one-page portfolio site. No build step, no framework — just `index.html`, `styles.css`, `script.js`, and an `assets/` folder with your two photos.

## Run it locally
Just open `index.html` in a browser, or serve the folder:
```
npx serve .
```

## Deploy to Vercel

**Option A — Vercel CLI (fastest)**
```
npm i -g vercel
cd portfolio
vercel
```
Follow the prompts (set up and deploy → yes, link to new project). Vercel will detect it as a static site automatically — no build command needed. Running `vercel --prod` afterward promotes it to your production URL.

**Option B — Drag and drop**
1. Go to https://vercel.com/new
2. Drag the whole `portfolio` folder onto the page
3. Deploy — Vercel serves it as-is since there's no build step

**Option C — GitHub**
1. Push this folder to a new GitHub repo
2. In Vercel, "Add New Project" → Import the repo
3. Framework preset: "Other" (or leave as detected) — no build command, output directory is the repo root
4. Deploy

## Editing content
All the text lives directly in `index.html` — search for the section you want (`id="profile"`, `id="projects"`, etc.) and edit in place. Colors and fonts are defined as CSS variables at the top of `styles.css` under `:root` if you want to adjust the palette later.
