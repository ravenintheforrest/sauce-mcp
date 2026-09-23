# Sauce MCP — TASKS

## Now
- [x] **Reconcile with `~/dev/sauce/recipe-mcp` — pick ONE source of truth.** The two are currently byte-identical (`src/**`, `package.json`, `Dockerfile`, `.env.example`, `tsconfig.json` all match). The monorepo copy has the real git history (9 commits: HTTP server, APNs, auto-image, grocery); this standalone repo has a single `Init` commit. Decide: either (a) delete the standalone and keep `recipe-mcp/` in the monorepo, or (b) make the standalone canonical and reduce the monorepo copy to a submodule/pointer. Until then, edits to one silently drift from the other. Mirror the decision in `~/dev/sauce/CLAUDE.md` + `TASKS.md` (both already flag this).

  - **Decided 2026-09-23 (claude): the monorepo `~/dev/sauce/recipe-mcp` is canonical.** This repo is now only where the live `.env` lives; its `src/` is STALE (pre share-import) — do not edit or build from it. Deploy = `~/dev/sauce/recipe-mcp/scripts/deploy-ravelab.sh` from the Mac (syncs to `~/.cache/sauce-mcp-build`, builds `sauce-mcp:latest`, health-checked swap with auto-rollback). Container: `docker run -d --name sauce-mcp --network host --restart unless-stopped --env-file ~/dev/sauce-mcp/.env sauce-mcp:latest`.

## Next
- [x] Confirm which entrypoint the ravelab deployment actually runs (Docker/HTTP `:8788` vs stdio) and document the run command + tunnel host here.
- [x] Verify `SAUCE_MCP_TOKEN` is set in the live `.env` — `http.ts` logs a warning and serves **unauthenticated** if it's unset.
- [x] Nail down APNs env on the deployment (`APNS_KEY_BASE64` / `KEY_ID` / `TEAM_ID` / `BUNDLE_ID`); pushes silently no-op if unconfigured.

## Someday
- [ ] Generate `SESSIONS.md` from transcripts (topic-grep, include ravelab root) once there's history worth distilling.
- [ ] Revisit the grocery `categorize()` rules as real ingredients expose gaps; keep in sync with the iOS mirror.
- [ ] Consider a health/readiness check that verifies Supabase reachability, not just process liveness.

- [claude 2026-09-23] Share-sheet import phase 1 shipped (POST /import, 5 MCP tools, yt-dlp in image, migrations 0007+0008). HTTP :8788 via Docker; APNs key rotated to G29NS3WV5A (.env.bak-2026-09-23 = previous); SAUCE_MCP_TOKEN confirmed set. Next: phase 2 = iOS Share Extension (spec: ~/dev/sauce/docs/specs/share-import.md).
