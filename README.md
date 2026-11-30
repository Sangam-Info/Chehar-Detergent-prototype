# Chehar Scheme Portal — Prototype Deployment

Clean static build — a single self-contained file: `docs/index.html`.
No build step, no dependencies, no server code. Verified: **zero console errors / warnings.**

> Prototype note: data is stored in the browser (localStorage). This is the clickable
> prototype for client sign-off. The production app replaces this with Firebase
> (Auth + Firestore + Storage). Hosting below is identical either way.

```
deploy/
├─ docs/
│  └─ index.html      ← the app (this is what gets served)
├─ wrangler.toml      ← Cloudflare Workers config
└─ README.md
```

---

## 1) GitHub deployment (GitHub Pages)

1. Create a repo (e.g. under the `Sangam-Info` org): **chehar-scheme-portal**.
2. Push this folder:
   ```bash
   cd deploy
   git init
   git add .
   git commit -m "Chehar Scheme Portal — prototype build"
   git branch -M main
   git remote add origin https://github.com/Sangam-Info/chehar-scheme-portal.git
   git push -u origin main
   ```
3. On GitHub: **Settings → Pages → Build and deployment → Source: Deploy from a branch**,
   **Branch: `main` / folder: `/docs`** → Save.
4. Live in ~1 min at:
   **https://sangam-info.github.io/chehar-scheme-portal/**

---

## 2) Cloudflare deployment

### Option A — Cloudflare Pages connected to GitHub (recommended; auto-deploys on every push)
1. Cloudflare dashboard → **Workers & Pages → Create → Pages → Connect to Git**.
2. Pick the `chehar-scheme-portal` repo.
3. Build settings:
   - Framework preset: **None**
   - Build command: *(leave empty)*
   - Build output directory: **`docs`**
4. Deploy → live at **https://chehar-scheme-portal.pages.dev**

### Option B — Cloudflare Pages direct upload (no GitHub needed)
```bash
cd deploy
npx wrangler pages deploy docs --project-name chehar-scheme-portal
```
Live at **https://chehar-scheme-portal.pages.dev**

### Option C — Cloudflare Workers (same style as memoria.*.workers.dev)
```bash
cd deploy
npx wrangler login      # one time
npx wrangler deploy
```
Live at **https://chehar-scheme-portal.<your-account>.workers.dev**
(config is in `wrangler.toml`, assets → `./docs`)

---

## Custom domain (optional, later)
Cloudflare Pages/Workers → project → **Custom domains** → add e.g.
`scheme.chehardetergent.com` (point the CNAME as Cloudflare instructs).

---

Built by **Sangam InfoAnalytics**.
