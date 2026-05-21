# react-wrr7-ts

A minimal template for building SSR React applications with **React Router v7** (framework mode) on **Cloudflare Workers**, scaffolded with **Vite** and **TypeScript**.

## Stack

- [React 19](https://react.dev/)
- [React Router v7](https://reactrouter.com/) — framework mode, SSR enabled
- [Vite 8](https://vite.dev/)
- [Cloudflare Workers](https://developers.cloudflare.com/workers/) via [`@cloudflare/vite-plugin`](https://www.npmjs.com/package/@cloudflare/vite-plugin) and [Wrangler](https://developers.cloudflare.com/workers/wrangler/)
- [TypeScript](https://www.typescriptlang.org/) + [ESLint](https://eslint.org/)

## Variants

The template is published in three branches. Pick the one that matches what you need and clone only that branch:

| Branch        | What's included                                                                 |
| ------------- | ------------------------------------------------------------------------------- |
| `main`        | Base stack only — no styling layer, bring your own                              |
| `tailwindcss` | `main` + [Tailwind CSS v4](https://tailwindcss.com/) wired through `@tailwindcss/vite` |
| `shadcn`      | `tailwindcss` + [shadcn/ui](https://ui.shadcn.com/) pre-configured (path aliases, base components) |

### Clone

```bash
# Base
git clone --single-branch --branch main https://github.com/material-atomic/react-wrr7-ts.git my-app

# With Tailwind CSS v4
git clone --single-branch --branch tailwindcss https://github.com/material-atomic/react-wrr7-ts.git my-app

# With Tailwind CSS v4 + shadcn/ui
git clone --single-branch --branch shadcn https://github.com/material-atomic/react-wrr7-ts.git my-app
```

## Quick start

Requires Node.js 20+ and Yarn (or pnpm/npm).

```bash
cd my-app
yarn install
yarn dev
```

Open http://localhost:5173.

## Scripts

| Script              | Purpose                                                   |
| ------------------- | --------------------------------------------------------- |
| `yarn dev`          | Start the Vite dev server with HMR                        |
| `yarn build`        | Type-check (`tsc -b`) and build for production            |
| `yarn preview`      | Preview the production build locally                      |
| `yarn lint`         | Run ESLint                                                |
| `yarn cf-typegen`   | Regenerate `worker-configuration.d.ts` from `wrangler.jsonc` |
| `yarn deploy`       | Build and deploy to Cloudflare Workers                    |

## Project structure

```
.
├── app/                      # React Router v7 app directory
│   ├── entry.client.tsx
│   ├── entry.server.tsx
│   ├── root.tsx              # Root layout
│   ├── routes.ts             # Route config
│   └── routes/               # Route modules
│       ├── layout.tsx
│       ├── home.tsx
│       ├── about.tsx
│       └── contact.tsx
├── workers/
│   └── app.ts                # Cloudflare Worker entry
├── public/                   # Static assets
├── react-router.config.ts    # React Router framework config
├── vite.config.ts
└── wrangler.jsonc            # Cloudflare Workers config
```

## Deployment

1. Authenticate Wrangler once:

   ```bash
   npx wrangler login
   ```

2. Update `name` in [`wrangler.jsonc`](./wrangler.jsonc) to your Worker name.

3. Deploy:

   ```bash
   yarn deploy
   ```

The build outputs static assets to `build/client` (served from the `ASSETS` binding) and the SSR worker bundle which Wrangler uploads as the Worker entry.

## References

- [React Router — framework mode](https://reactrouter.com/start/framework/installation)
- [Cloudflare Vite plugin](https://developers.cloudflare.com/workers/vite-plugin/)
- [Wrangler configuration](https://developers.cloudflare.com/workers/wrangler/configuration/)
