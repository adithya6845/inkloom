# Inkloom web application

This workspace contains Inkloom's React Router server-rendered application and
its Cloudflare Worker entry point. The Worker serves the web app and the Hono
API from one origin; the app's route manifest is in `app/routes.ts`, and the
Worker entry is `workers/app.ts`.

For prerequisites, local services, environment setup, and workspace-wide test
commands, see the repository's [development guide](../../README.md#develop-locally).

The app-level scripts are declared in `package.json`. From the repository root,
use `pnpm dev` and `pnpm build`; the app-specific equivalents are
`pnpm --filter @inkloom/web dev` and `pnpm --filter @inkloom/web build`.
