# Content Platform Monorepo Migration Plan

## Status

Planning document. Source repositories are unchanged. Do not begin destructive migration based on this plan alone.

## Sources

- https://github.com/unplugged-kk/reel-factory
- https://github.com/unplugged-kk/video-factory
- https://github.com/unplugged-kk/aios
- https://github.com/unplugged-kk/ContentForge
- https://github.com/unplugged-kk/creative-engineering-hub

## Phase 0 — Freeze evidence, not code

For each source, record:

- Repository ID, default branch, latest commit SHA, tags, visibility, licence.
- Recursive tree and submodule/LFS inventory.
- Build/test/dev commands and CI workflows.
- Application entrypoints and API routes.
- Domain/data ownership and migrations.
- Docker/deployment topology.
- Secrets and environment requirements (names only; never values).
- Large/binary assets, fonts, models and generated files.
- Cross-repository imports, hard-coded paths, links and scripts.
- Known active work and uncommitted local modifications.

Output: `docs/audits/source-inventory.md`, `docs/audits/dependency-map.md`, `docs/migration/source-commits.json`, `docs/migration/path-map.csv`.

## Phase 1 — Bootstrap the monorepo

Create root docs and native-tool orchestration only. Do not change application code.

- Root README and AGENTS.
- Makefile with a help/status target.
- CI skeleton with path filters and contract-test job.
- Contributor guidelines.
- Architecture and migration docs.
- Monorepo doctor that detects missing runtimes and source app directories.

Acceptance: clean checkout, root help/status, CI lint and repository checks work.

## Phase 2 — History-preserving imports

Import one repository at a time, starting with Video Factory and then CEH, AIOS, ContentForge and Reel Factory (or another order justified by dependency findings).

For each import:

1. Record source commit SHA.
2. Produce import branch/commit.
3. Verify destination tree paths and file hashes.
4. Verify Git history is present.
5. Check ignored/removed files against exclusion manifest.
6. Run the original tests/build from the imported location.
7. Record issues before importing the next source.

Do not solve every cross-project integration during import.

## Phase 3 — Keep products independently runnable

- Keep separate .env files/examples and configuration namespaces.
- Keep product-specific database migration tools and databases.
- Keep native package lockfiles and Go module.
- Add independent dev targets and Docker build contexts.
- Avoid exposing one product's internal package to another by relative filesystem imports.

Acceptance: each application starts and passes its baseline tests as a standalone unit in the monorepo.

## Phase 4 — Define shared contracts

Start with artifact/media production because Reel Factory and Video Factory overlap there. Next define workflow/agent and content/publication/analytics contracts.

Do not extract a "shared" class merely because two files look similar. Extract only when:
- The semantics are genuinely identical.
- An owner is named.
- Compatibility and migration are documented.
- Contract tests cover producers and consumers.

## Phase 5 — Replace duplicate paths

- Reel Factory delegates rendering, timeline and media QA to Video Factory.
- Reel Factory and ContentForge use explicit content/research interfaces rather than importing internals.
- Both products can delegate agent executions to AIOS through its API/contract, while retaining product-specific prompts and business logic.
- CEH remains the canonical upstream governance and catalog.
- Adopt common publishing semantics while preserving platform-specific constraints and ContentForge's existing behaviors.

Remove legacy implementations only after equivalence and rollback tests pass.

## Phase 6 — Unified development and deployment

- Root Make targets.
- Path-aware CI and dependency graph.
- Independent Docker images.
- Shared local infrastructure only where safe.
- Centralized logs/metrics/traces with service identity.
- Secrets and auth remain scoped to deployment boundaries.
- Release notes and versions per app plus contract versioning.

## Phase 7 — Cutover / legacy repos

Do this only after explicit readiness review:

- Monorepo has all required source history and assets.
- Local + CI tests pass.
- Existing data and deployment are verified.
- Contract and E2E tests pass.
- Rollback from monorepo to last source commits is tested.
- Integrations and links are updated.
- Source repositories are preserved and only then considered for archive/read-only.

## Rollback

The five original repositories remain unchanged during migration. Rollback means redeploying their last verified source commits and switching any routing/configuration back. Do not delete source repositories or data. Maintain a mapping from monorepo commit/path to source repository/commit.

## Stop conditions

Stop a migration step if history is missing, source tree hashes differ unexpectedly, local work is unaccounted for, a production DB migration is destructive, credentials are exposed, a renderer regression appears, or existing tests fail without an understood and accepted reason.
