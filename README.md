# Chehar Scheme Portal — Prototype

Region-wise dealer, scheme & order management portal for **Chehar Detergent Pvt Ltd**.
Single-file web app (`docs/index.html`). Data is stored in the browser (localStorage) for the prototype; the final build runs on Firebase (Auth + Firestore + Storage).

Built by **Sangam InfoAnalytics**.

---

## What's in this folder

```
chehar-deploy/
├── docs/
│   └── index.html      ← the whole app (this is what gets served)
├── wrangler.toml       ← Cloudflare Pages config (serves the docs/ folder)
├── .gitignore
└── README.md
```

> The entire app is `docs/index.html`. There is no build step — Cloudflare just serves the `docs` folder.

---

## STEP 1 — Push to GitHub

Open a terminal **inside this `chehar-deploy` folder** and run:

```bash
git init
git add .
git commit -m "Chehar Scheme Portal prototype"
git branch -M main
```

Create an empty repo on GitHub (github.com → New repository → name it `chehar-scheme-portal`, do NOT add a README/license). Then connect and push:

```bash
git remote add origin https://github.com/<your-username>/chehar-scheme-portal.git
git push -u origin main
```

Every later change: `git add . && git commit -m "update" && git push`.

---

## STEP 2 — Connect the repo to Cloudflare Pages

This is the GitHub + Cloudflare flow (auto-deploys on every push).

1. Go to **dash.cloudflare.com** → **Workers & Pages** → **Create** → **Pages** → **Connect to Git**.
2. Authorize GitHub and pick the **chehar-scheme-portal** repo.
3. On the build settings screen:
   - **Framework preset:** `None`
   - **Build command:** *leave empty*
   - **Build output directory:** `docs`
4. Click **Save and Deploy**.

In about a minute the site is live at:
`https://chehar-scheme-portal.pages.dev`

From now on, **every `git push` to `main` auto-deploys** — no extra steps.

---

## STEP 3 (optional) — Custom domain

Cloudflare Pages → your project → **Custom domains** → **Set up a domain**
→ enter e.g. `portal.chehardetergent.com` and follow the DNS prompt.

---

## Demo logins (Reset button restores demo data anytime)

| Role       | Login ID | Password   |
|------------|----------|------------|
| Admin      | admin    | admin123   |
| Dealer     | dealer1  | dealer123  |
| Customer   | cust1    | cust123    |
| Shopkeeper | shop1    | shop123    |

---

## Notes for the Firebase production build

- Replace localStorage with Firestore collections: `users`, `products` (with `prices` map per region), `schemes` (product-wise, multiple per product), `pricing` (shopkeeper margin approvals), `orders`, `bills`, `whatsapp`.
- Firebase Auth handles login/password for ~3000 users.
- Firebase Storage holds bill-photo uploads.
- WhatsApp messages (currently simulated in the "WhatsApp" tab) go live via the WhatsApp Business API / AiSensy, routed to each region's dealer.
