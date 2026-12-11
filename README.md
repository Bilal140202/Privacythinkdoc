# PrivacyThink site

The marketing and documentation site for PrivacyThink, a local document AI app. Built with React + Vite + Convex, with email-code auth.

## What is in it

- Pages: `Landing`, `Features`, `Privacy`, `Contact`, `Auth`, plus a `NotFound`.
- Convex backend for auth and users (`src/convex/`): the standard Convex Auth tables, email one-time codes and a users table.
- UI: shadcn/Radix components, a `LogoDropdown` for navigation.
- Docs in the repo: `GETTING_STARTED.md`, `DEPLOYMENT.md`, `integrations.md`.
- `netlify.toml` for a static deploy.

## Run it

```bash
npm install
npx convex dev        # creates the Convex deployment and generates src/convex/_generated
npm run dev
```

## What it does not do

- It is the site, not the app. The document engine lives in [Prvdoc](https://github.com/Bilal140202/Prvdoc) (browser build) and `privacy-think` / `privacythink-built` (desktop).
- No CMS: copy is in the components.
- No tests.
