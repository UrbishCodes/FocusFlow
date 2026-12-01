# Development

This file is for maintaining and shipping FocusFlow. It is intentionally separate from the user-facing README.

## Prerequisites

- Node.js 18+
- npm
- Rust toolchain for Tauri desktop builds
- Supabase CLI if you are working on backend functions or migrations

## Local setup

```bash
npm install
npm run dev
```

## Common build commands

```bash
npm run build
npm run tauri build
npm run tauri:build:windows
```

## Windows installer

The verified Windows installer build is produced by:

```bash
npm run tauri:build:windows
```

The NSIS installer is emitted under:

```text
src-tauri/target/release/bundle/nsis/
```

## Supabase

```bash
supabase login
supabase link --project-ref your-project-ref
supabase db push
supabase functions deploy macro-orchestrator
supabase functions deploy fallback-trigger
```

## Release flow

Releases are built by hand and uploaded to GitHub (there is no
`.github/workflows/release.yml` — do not expect a tag push to build
anything).

```bash
npm run tauri:build:windows   # NSIS installer -> src-tauri/target/release/bundle/nsis/
npm run tauri:build:linux     # .deb + .AppImage + .rpm -> src-tauri/target/release/bundle/
gh release create vX.Y.Z <artifacts...> --title vX.Y.Z --notes "..."
```

Keep the version in sync in all three places before tagging:
`package.json`, `src-tauri/tauri.conf.json`, `src-tauri/Cargo.toml`.

## Supabase env (required for working auth)

The desktop app reads these at Vite build time. Without them it still
launches (local-only mode) but sign-in/sync will not work:

```bash
# .env in the repo root (gitignored, never commit it)
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_ANON_KEY=your-anon-key
VITE_VAPID_PUBLIC_KEY=your-vapid-public-key   # optional, push only
```
