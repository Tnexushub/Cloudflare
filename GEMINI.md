# Cloudflare Worker: `ai`

## Project Setup
- Repository: `Tnexushub/Cloud`
- Platform: Cloudflare Workers
- Config file: `wrangler.jsonc` (`name`: `"ai"`, `main`: `"src/index.js"`)
- Deploy method: Automatic deploy on push to `main` via `npx wrangler deploy`
- Secrets: Stored in Cloudflare runtime Variables and Secrets (never hardcode API keys or tokens in source files)

## Folder Layout
- `src/index.js` — Main `fetch` entry point and request router only
- `src/routes/` — One file per page or API endpoint
- `src/lib/` — Shared helpers, API clients, and database logic
- `public/` — Static assets (HTML, CSS, client JS) if served

## Rules for Every Edit
1. Keep every file small and focused (100–300 lines max). Never merge separate modules into one giant file.
2. Read only the files related to the requested change instead of rewriting unrelated files.
3. Preserve existing routes, bindings, and environment variable names unless asked to change them.
4. Keep `wrangler.jsonc` valid and aligned with any new bindings added.
5. Update the Folder Layout list above whenever creating, renaming, or deleting a file.
