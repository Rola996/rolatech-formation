
# RolaTech Platform - Netlify Ready Starter

This starter is configured to be deployed on **Netlify** (Next.js). It includes Supabase placeholders, admin UI to manage course prices in FCFA, certificate generation, and content folders for courses by level.

## Quick start (local)
1. Install dependencies:
```bash
npm install
```

2. Copy env sample and fill values:
```bash
cp .env.local.sample .env.local
# edit .env.local with SUPABASE and STRIPE keys
```

3. Run dev server:
```bash
npm run dev
```

## Deploy to Netlify (recommended)
1. Create a GitHub repo and push this project.
2. In Netlify, click **New site from Git** → connect GitHub → select repository.
3. In **Build settings**, set:
   - Build command: `npm run build`
   - Publish directory: `.next`
4. Under **Site settings → Environment** add the variables from `.env.local.sample` (especially `SUPABASE_SERVICE_ROLE_KEY` as secret).
5. Deploy site. Netlify will build the Next.js app and publish it.

## Notes about certificate generation (puppeteer)
- The API route `/api/generate-certificate` uses `puppeteer` to render a certificate HTML template and return a PDF.
- On Netlify Functions, you should use a Chromium build compatible with the platform (e.g. use `chrome-aws-lambda` or Netlify Build Plugins). See Netlify docs for running headless Chromium in functions.
- For local testing, install `puppeteer` (already in package.json).

## How to add courses (VS Code)
- Add Markdown files under `content/<level>/` (e.g. `content/beginner/lesson-01.md`).
- The API `/api/content?level=beginner` lists available lesson files (local dev).

## Admin
- Visit `/admin` to manage course prices and promotions.
- Use `scripts/seed_courses.js` to insert sample courses into Supabase (requires `SUPABASE_SERVICE_ROLE_KEY`).

