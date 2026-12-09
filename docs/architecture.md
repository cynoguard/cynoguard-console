# CynoGuard Console Architecture

This document describes the console as it exists in this repository: routing, authentication, data access, UI structure, and known gaps.

## 1. Purpose

CynoGuard Console is the authenticated web application where customers review security data. It is organized around an organization and a project:

- **Bot detection** — analytics, logs, rules, API keys, and integration setup.
- **Domain monitoring** — watchlists, candidate domains, findings, and alerts.
- **Social signals** — mentions, keywords, and summaries.
- **Organization management** — projects, users, and settings.

## 2. System context

```mermaid
flowchart LR
  Marketer[Marketing site] -->|custom token in URL| Bridge[/auth-bridge/]
  Bridge -->|Firebase sign-in| Console[CynoGuard Console]
  User[Browser] --> Console
  Console -->|REST + Firebase ID token| API[CynoGuard Server]
  Console -->|Next route handlers| Proxy[Console proxy routes]
  Proxy -->|REST| API
  Console <-->|Socket.IO| Socket[/ws namespace/]
  Console --> Firebase[Firebase Auth]
```

## 3. Runtime and layering

- **Framework:** Next.js 16 App Router, React 19, TypeScript.
- **Root layout:** dark theme, self-hosted fonts, Redux provider, TanStack Query provider, and a toast host.
- **Client state:** Redux Toolkit holds the authenticated user. TanStack Query handles server-state caching with a 30-second stale time.
- **Authentication:** Firebase client SDK. Tokens are exchanged with the backend for user and organization data.
- **Data access:** a mix of direct `fetch`/Axios calls to the backend, typed wrappers in `src/lib/api` and `src/services/api`, and Next.js route handlers that proxy social-monitoring calls.

Layer map:

| Layer | Location | Responsibility |
| --- | --- | --- |
| Route tree | `src/app` | Pages, layouts, and route handlers |
| UI | `src/components` | Sidebar, charts, dashboard widgets, onboarding, shadcn primitives |
| Hooks | `src/hooks` | Project resolution and UI helpers |
| API clients | `src/lib/api`, `src/services/api` | Typed backend calls |
| State | `src/store` | Redux store and auth slice |
| Config | `src/config` | Navigation definitions |
| Types | `src/types`, `src/lib/types` | Shared domain types |

## 4. Routing

| Route | Purpose |
| --- | --- |
| `/` | Root page |
| `/auth-bridge` | Receives a Firebase custom token and signs the user in |
| `/organizations` | Organization selection |
| `/onboarding/[token]/setup-organization` | Organization onboarding |
| `/[org]/overview` | Organization overview |
| `/[org]/projects` | Project selection and creation |
| `/[org]/settings` | Organization settings |
| `/[org]/user/account` | Account settings |
| `/[org]/[project]/overview` | Project overview |
| `/[org]/[project]/bots/overview` | Bot analytics |
| `/[org]/[project]/bots/overview/api-key/[keyId]` | Per-key detail |
| `/[org]/[project]/bots/logs` | Detection logs |
| `/[org]/[project]/bots/rules` | Protection rules |
| `/[org]/[project]/bots/api-keys` | API-key management |
| `/[org]/[project]/bots/setup` | Integration setup |
| `/[org]/[project]/bots/[id]/setup` | Setup for a specific key |
| `/[org]/[project]/domain-monitoring` | Watchlist |
| `/[org]/[project]/domain-monitoring/[watchlistId]` | Watchlist detail |
| `/[org]/[project]/domain/list` | Domain list |
| `/[org]/[project]/domain/alerts` | Domain alerts |
| `/[org]/[project]/social/overview` | Social overview |
| `/[org]/[project]/social/feed` | Mentions feed |
| `/[org]/[project]/social/keywords` | Keyword configuration |
| `/[org]/[project]/users` | Project users |
| `/dashboard/...` | Older dashboard routes still present in the tree |
| `/error/server-unavailable` | Backend-unavailable page |

The `[org]` layout provides the sidebar shell: project-aware navigation, header, and the app initializer.

## 5. Authentication and tenant resolution

The console does not render a local sign-in form. Authentication is bridged from another surface:

```mermaid
sequenceDiagram
  participant SignIn as Sign-in surface
  participant Bridge as /auth-bridge
  participant FB as Firebase Auth
  participant API as CynoGuard Server
  participant Store as Redux + localStorage

  SignIn->>Bridge: redirect with token, org, project, projectId
  Bridge->>FB: signInWithCustomToken(token)
  FB-->>Bridge: Firebase user
  Bridge->>Store: store organization, authId, active project
  Bridge->>API: GET /api/auth/user?orgName=...
  API-->>Bridge: user, organization, projects
  Bridge->>Store: set auth state
  Bridge->>Bridge: redirect to /{org}/{project}/overview
```

Important details:

- `AuthInitializer` (`src/components/auth-initializer.tsx`) consumes the query parameters and signs in with the custom token.
- `AppInitializer` (`src/components/app-initializer.tsx`) restores Redux from `localStorage`, persists changes, and refreshes user/organization/project data from `/api/auth/user`.
- `useProjectId` (`src/hooks/use-project-id.ts`) resolves the project ID from the URL by calling `/api/project-id?orgName=...&projectName=...`, with a localStorage fallback.
- The Redux auth slice stores `userId`, `firebaseId`, `email`, and names.
- Session metadata is also written to `localStorage` under `organization`, `organizationId`, `activeProject`, `activeProjectId`, and `auth`.

The backend remains the authority for authorization. Every protected API call must send a Firebase ID token as a Bearer token.

## 6. Data access

There are three access patterns in the codebase:

1. **Typed API modules** — `src/lib/api/client.ts` reads `NEXT_PUBLIC_API_URL` and defaults to `http://localhost:4000`. Modules such as `bot-management.ts`, `domain-monitoring.ts`, `dashboard.ts`, `settings.ts`, and `social-monitoring.ts` build on it.
2. **Service wrappers** — `src/services/api` provides another client whose base URL is `NEXT_PUBLIC_API_URL` or `/api`.
3. **Next.js route handlers** — social-monitoring calls are proxied through `src/app/api/...`. `forwardSocialMonitoringRequest` forwards the incoming `Authorization` header and body to a fixed backend base URL.

In practice, 32 occurrences across roughly 26 files still call `https://api.cynoguard.com` directly rather than using the environment variable. This is the main blocker to running the console against a local backend.

## 7. Modules

### Bot detection

- Overview KPIs, detection charts, geographic distribution, and per-key metrics.
- Detection logs with filters.
- Protection rules: strictness, session persistence, enabled signals, and whitelist entries.
- API-key creation, rotation, and connection status.
- Setup instructions for embedding the client snippet.

### Domain monitoring

- Watchlist creation and management.
- Candidate-domain tables, findings, scan history, and alerts.
- Add-domain and manual-candidate dialogs.
- Risk and similarity presentation.

### Social signals

- Mention feed with risk and sentiment.
- Keyword configuration with activate/deactivate and delete.
- Overview charts.
- Backend calls are routed through the console's proxy handlers so the browser does not call the API cross-origin for this module.

### Organization and project management

- Organization listing and selection.
- Project creation and switching.
- User and account settings.
- Onboarding steps for organization name, business details, team size, use case, and project setup.

## 8. UI system

- Tailwind CSS 4 with CSS variables for theme tokens.
- shadcn/ui and Radix primitives in `src/components/ui`.
- Sidebar, breadcrumbs, tables, dialogs, sheets, command palette, and toasts.
- Recharts and D3 for charts and maps.
- Lucide and React Icons for iconography.
- Framer-style motion is not a dependency here; animations come from CSS and component libraries.

## 9. Deployment

- Production is served at `console.cynoguard.com` (referenced by the backend CORS list and the platform README).
- The app is a standard Next.js build (`npm run build`) and is expected to run on Vercel or any Node host.
- `NEXT_PUBLIC_API_URL` is the intended backend switch.
- Firebase web configuration is compiled into the client bundle.

## 10. Security considerations

- Firebase web API keys are public identifiers. Security must come from Firebase rules and backend authorization, not from hiding the config.
- The console stores session metadata in `localStorage`. Treat it as a cache, not as proof of identity; the backend verifies the Firebase token.
- Proxy route handlers forward the caller's `Authorization` header. They do not add credentials of their own.
- Direct calls to the production API on hardcoded URLs can leak development traffic to production and bypass the intended environment switch.
- Duplicate route-handler trees exist under `src/app/api` and `src/components/api`. The latter is not a valid App Router location for routes and should be removed after confirming nothing imports it.

## 11. Known limitations and refactor targets

- Replace all hardcoded `https://api.cynoguard.com` references with `NEXT_PUBLIC_API_URL`.
- Consolidate the three data-access patterns into one client.
- Remove the duplicate handlers under `src/components/api`.
- Reduce reliance on `localStorage` for active project and organization state; the URL is already the source of truth.
- Remove or redirect the older `/dashboard/...` routes.
- Remove the tracked junk file named `et --hard HEAD~1` from the repository root.
- Replace mock data modules with fixtures used only in tests.
- Add tests. No test runner is configured in `package.json`.
- Add a `vercel.json` if deployment settings need to be versioned.

## 12. Related repositories

| Repository | Role |
| --- | --- |
| [cynoguard-server](https://github.com/cynoguard/cynoguard-server) | API and monitoring engine |
| [cynoguard-console](https://github.com/cynoguard/cynoguard-console) | Customer-facing security console (this repo) |
| [cynoguard-main](https://github.com/cynoguard/cynoguard-main) | Public marketing website |
| [cynoguard-client-sdk](https://github.com/cynoguard/cynoguard-client-sdk) | Browser bot-detection snippet |
| [cynoguard-verify](https://github.com/cynoguard/cynoguard-verify) | Hosted verification surface |
| [cynoguard-dev](https://github.com/cynoguard/cynoguard-dev) | Internal development workspace |
