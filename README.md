# Nafisa Boutique — Vite + Vercel

The original website design and HTML are preserved. Artwork is in `public/assets/`, so references such as `assets/sari-indigo-3d.png` continue to work in production.

## Local development
- Install Node.js LTS
- Run `npm install`
- Run `npm run dev`

## Production build
- Run `npm run build` (Vite outputs to `dist/`)
- Run `npm run preview` to preview the production build

## Deploy via GitHub to Vercel
1. Extract this ZIP.
2. Upload/commit the full project to a GitHub repository. Include `package.json`, `vite.config.js`, `vercel.json`, `index.html`, and `public/assets/`.
3. In Vercel, select **Add New → Project** and import the GitHub repository.
4. Set Build Command to `npm run build` and Output Directory to `dist` (Install Command: `npm install`).
5. Deploy. Later pushes to GitHub will automatically redeploy.

Keep `public/assets/` in the repository; it contains the sari images used by the site.
