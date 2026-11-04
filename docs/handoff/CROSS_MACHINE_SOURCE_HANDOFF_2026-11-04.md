# docs.iai.one — cross-machine source handoff (2026-11-04)

Verdict: **SOURCE_HANDOFF_ONLY / REQUEST_CHANGES / PUBLIC_RELEASE_HOLD**. This branch exposes the committed source and a defect inventory for remote audit. No deployment or public-route claim follows from it.

## Source receipt

- Repository: `tranhatam-collab/docs.iai.one`, distinct from `iai.one-platform` and the other IAI product repositories.
- Base: `main@611b4fe028ea61a063b1de23ba432f1838a211ec`; local checkout and GitHub main matched on 2026-11-04. Original tracked worktree was clean.
- Handoff branch: `OMCODE/remote-source-handoff-20261104`. Fetch its exact tip SHA and verify a clean clone on the second machine.
- All 12 tracked files of the base are in Git. No local untracked project files were included.

## P1 source defects confirmed at base HEAD

1. `apps/docs/public/assets/docs-config.js` declares **24 navigation paths**; only **4** corresponding `index.html` pages are tracked (`/`, `/api/`, `/app/`, `/architecture/`). The remaining 20 paths have no matching HTML in this repository. `apps/docs/public/index.html` links to missing paths such as `/getting-started/`. A public 404/soft-404 outcome was **not** probed, but this source cannot supply those pages as described.
2. README describes `package.json`, `wrangler.toml`, `scripts/check-links.mjs`, `npm run check:links`, and a larger page set; none of those files exist at the committed HEAD. README deployment and QA instructions are therefore not executable from this clone.
3. The repo has no committed CI workflow or exact-SHA deployment/provenance receipt. Live `docs.iai.one`, DNS, Cloudflare Pages configuration, browser journeys, accessibility and links were not checked in this handoff.

## Required second-machine work

1. Decide the canonical docs architecture and owner for every proposed path. Either author and review the 20 missing pages or remove their navigation/CTA entries; do not serve a misleading fallback as if content existed.
2. Reconcile README with the actual source. Add a reproducible build/deploy configuration and a link-integrity checker that fails on all missing internal routes and assets; run it in CI on exact SHA.
3. Review documentation claims against the actual IAI source repos and current product state. Keep planned capability wording distinct from implemented/runtime evidence.
4. Verify preview and production separately: exact artifact/SHA, true 404 for unknown routes, navigation/search on desktop/mobile, SEO, accessibility, rollback and independent review. Obtain Founder approval before public release.

Do not infer a complete docs experience from the static homepage or from README. Production remains **HOLD** for this source candidate.
