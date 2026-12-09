# Contributing to CynoGuard Console

Thanks for your interest in improving CynoGuard. This guide explains how to set up the project, propose changes, and get them merged.

## Before you start

- Read the [README](README.md) and [architecture notes](docs/architecture.md).
- For anything larger than a small fix, open an issue first so the approach can be discussed.
- Never commit credentials, tokens, private keys, or customer data.

## Development setup

Requirements: Node.js 20 or newer and npm.

```bash
git clone https://github.com/cynoguard/cynoguard-console.git
cd cynoguard-console
npm install
printf 'NEXT_PUBLIC_API_URL=http://localhost:4000\n' > .env.local
npm run dev
```

The console runs on `http://localhost:3000`.

> Some modules still call the production API directly. See [Known limitations](docs/architecture.md#11-known-limitations-and-refactor-targets) before testing against local services.

Useful commands:

```bash
npm run dev     # start the development server
npm run build   # production build
npm start       # run the production build
npm run lint    # run ESLint
```

## Branching

- Branch from `main`.
- Use a descriptive prefix: `feat/`, `fix/`, `docs/`, `chore/`, `refactor/`, or `test/`.
- Keep one logical change per branch and pull request.

## Commits

- Write the subject in the imperative mood: `fix project switcher state`.
- Keep the subject short; put context and reasoning in the body when it helps.
- Do not add generated attribution trailers.

## Pull requests

Before opening a PR:

- Rebase or merge the latest `main`.
- Run `npm run lint` and `npm run build`.
- Update the README or `docs/` when routes, configuration, or user-facing behaviour change.
- Include screenshots or a short recording for UI changes.
- Describe what changed, why, and how you tested it.
- Link the related issue, if there is one.

Pull requests need review from a maintainer before merging.

## Code style

- Follow the App Router conventions already used under `src/app`.
- Prefer server components unless a page needs browser APIs, Firebase auth, or local state; then use `"use client"`.
- Reuse the components in `src/components/ui` instead of adding parallel primitives.
- Keep data access in `src/lib/api` or `src/services/api`.
- Do not add a runtime dependency without discussing it in an issue first.

## Reporting bugs

Open an issue with:

- Steps to reproduce
- Expected and actual behaviour
- Browser and Node versions
- Screenshots or console errors (with secrets removed)

## Security

Do not report security vulnerabilities in a public issue. Use the repository's **Security** tab and open a private advisory. If a credential has been exposed, rotate it immediately and tell the maintainers.

## License

By contributing, you agree that your contributions are licensed under the [MIT License](LICENSE).
