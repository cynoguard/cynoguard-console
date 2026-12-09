# CynoGuard Console

The customer-facing security console for [CynoGuard](https://cynoguard.com). Teams use it to watch bot traffic, lookalike domains, and social brand mentions across their organizations and projects.

## What this repository does

- Multi-tenant dashboard routed by organization and project (`/{org}/{project}/...`).
- Bot detection views: analytics, real-time logs, protection rules, API keys, and setup instructions.
- Domain monitoring views: watchlists, candidate domains, findings, and alerts.
- Social monitoring views: brand mentions, keyword configuration, and risk summaries.
- Organization, project, user, and account settings.
- Firebase authentication with a token bridge from the marketing site.
- Route handlers that proxy social-monitoring requests to the CynoGuard API.

## Architecture

```mermaid
flowchart LR
  User[Browser] -->|Firebase session| Console[CynoGuard Console]
  Marketing[cynoguard.com] -->|custom token| Bridge[/auth-bridge/]
  Bridge --> Console
  Console -->|REST + Bearer token| API[CynoGuard Server]
  Console -->|Next route handlers| API
  Console --> FB[Firebase Auth]
  API -->|Socket.IO| Console
```

See [docs/architecture.md](docs/architecture.md) for routing, auth flow, data access, and known limitations.

## Tech stack

| Area | Choice |
| --- | --- |
| Framework | Next.js 16 (App Router), React 19, TypeScript |
| Styling | Tailwind CSS 4, shadcn/ui, Radix UI |
| State | Redux Toolkit for session state; TanStack Query for server state |
| Charts | Recharts, D3 |
| Auth | Firebase Authentication |
| Data fetching | Fetch, Axios, Next.js route handlers |
| Forms and validation | React Hook Form, Zod |
| Deployment | Vercel |

## Quick start

Requirements: Node.js 20 or newer and npm.

```bash
git clone https://github.com/cynoguard/cynoguard-console.git
cd cynoguard-console
npm install
printf 'NEXT_PUBLIC_API_URL=http://localhost:4000\n' > .env.local
npm run dev
```

The console runs on `http://localhost:3000`. It expects the [CynoGuard Server](https://github.com/cynoguard/cynoguard-server) API to be available.

> Several modules still call `https://api.cynoguard.com` directly instead of `NEXT_PUBLIC_API_URL`. See [Known limitations](docs/architecture.md#11-known-limitations-and-refactor-targets).

### Environment variables

| Variable | Required | Purpose |
| --- | --- | --- |
| `NEXT_PUBLIC_API_URL` | Recommended | Base URL for API clients that read it; defaults to `http://localhost:4000` |

Firebase web configuration is embedded in `src/lib/firebase.ts`. Firebase web API keys are public identifiers, not secrets; access control must come from Firebase security rules and backend authorization.

### Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Create a production build |
| `npm start` | Run the production build |
| `npm run lint` | Run ESLint |

## Project layout

```text
src/
  app/                   App Router pages and route handlers
    [org]/               organization and project workspace
    auth-bridge/         custom-token sign-in bridge
    onboarding/          onboarding flow
    api/                 route handlers that proxy the backend
  components/            UI, charts, dashboard, onboarding, shared chrome
  config/                navigation definitions
  hooks/                 project resolution and UI hooks
  lib/                   API clients, Firebase, types, utilities
  services/api/          typed API wrappers
  store/                 Redux store and auth slice
  types/                 shared TypeScript types
```

## Documentation

- [Architecture](docs/architecture.md)
- [Contributing](CONTRIBUTING.md)
- [License](LICENSE)

## Related repositories

| Repository | Role |
| --- | --- |
| [cynoguard-server](https://github.com/cynoguard/cynoguard-server) | API and monitoring engine |
| [cynoguard-console](https://github.com/cynoguard/cynoguard-console) | Customer-facing security console (this repo) |
| [cynoguard-main](https://github.com/cynoguard/cynoguard-main) | Public marketing website |
| [cynoguard-client-sdk](https://github.com/cynoguard/cynoguard-client-sdk) | Browser bot-detection snippet |
| [cynoguard-verify](https://github.com/cynoguard/cynoguard-verify) | Hosted verification surface |
| [cynoguard-dev](https://github.com/cynoguard/cynoguard-dev) | Internal development workspace |

## License

[MIT](LICENSE) © CynoGuard
