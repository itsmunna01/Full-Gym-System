# Fitness Care — Gym Website

A React + TypeScript + Vite frontend for the Fitness Care gym website, including a public landing page and a client-side admin dashboard demo.

## Run locally

Requirements: Node.js 22 or newer.

```bash
npm ci
npm run dev
```

Create a production build:

```bash
npm run build
npm run preview
```

## Deploy to GitHub Pages

This repository is configured for the project-site URL:

https://itsmunna01.github.io/Full-Gym-System/

A GitHub Actions workflow in `.github/workflows/deploy.yml` builds the Vite app and deploys the `dist` directory whenever a commit is pushed to `main`.

One-time repository setup:

1. Open **Settings → Pages**.
2. Under **Build and deployment → Source**, select **GitHub Actions**.
3. Open the **Actions** tab and wait for **Deploy to GitHub Pages** to finish successfully.
4. Visit the URL above.

The Vite base path and in-app admin links are configured for the repository subpath. The admin demo route is:

https://itsmunna01.github.io/Full-Gym-System/admin

## Important: admin dashboard limitations

GitHub Pages hosts static files only. It cannot run an Express/Node.js API or an SQLite database. The current admin screen is a frontend demonstration:

- The demo sign-in is client-side only and is **not secure authentication**. The demo credentials are present in public frontend code and must never be used for real accounts.
- Member and trainer records are stored in the current browser's `localStorage`; they are not shared with other devices or staff members.
- Clearing browser storage or using another browser/device will not preserve or synchronize those records.

For a real gym management system, connect the frontend to a hosted backend and database (for example, a secured API with PostgreSQL/Supabase or Firebase), and implement server-side authentication and authorization before storing real member information.

## Tech stack

- React 19
- TypeScript
- Vite
- Tailwind CSS 4
