# Content Platform Monorepo Strategy

## Decision

Create a new umbrella repository: `unplugged-kk/content-platform`.

The monorepo will bring together Reel Factory, Video Factory, AIOS, ContentForge and Creative Engineering Hub (CEH). The goal is shared development, contracts, local orchestration and coordinated CI—not one giant application, shared runtime, or merged database.

**Migration mode:** additive and history-preserving. Do not delete, rewrite, archive, or make the source repositories read-only as part of initial import.

## Current source inventory

| Source repository | Current technical boundary | Proposed monorepo destination | Role |
|---|---|---|---|
| `reel-factory` | Python 3.12+, FastAPI, SQLAlchemy, React/TypeScript/Vite, CEH catalog client, media adapters and workflow engine | `apps/reel-factory/` | Creator-facing Reel workflow and product API |
| `video-factory` | Python/Node media pipeline, HyperFrames, FFmpeg, renderers, creative catalog, voice/language adapters, QA and skills | `apps/video-factory/` initially; media packages extracted later | Canonical media production engine |
| `aios` | Go service, runtime adapters, engine, API and SQL migrations | `services/aios/` | Generic agent control plane and runtime |
| `ContentForge` | Existing full-stack TypeScript application, research/content workflows, providers, publishing/scheduling and analytics | `apps/contentforge/` | Content intelligence and creator operations |
| `creative-engineering-hub` | Python CEH CLI/registry, policies, resources, upstream refs, skills library and catalog publisher | `apps/ceh/` initially; governed packages extracted later | Capability governance and registry |

This inventory is based on GitHub repository trees and the architecture/entrypoint files inspected during planning. Re-run the detailed source audit at the exact import commits before migration. Do not infer that every listed feature is production-ready merely because a module exists.

## Product boundaries and ownership

### AIOS
Owns generic agent execution and runtime lifecycle: run/task state, tool invocation boundaries, runtime adapters, scheduling/coordination, persistence and control-plane APIs. It must not own content strategy, media rendering, publishing rules or CEH governance.

### ContentForge
Owns research and source intake, content intelligence, audience/strategy concepts, content planning, campaign workflows, creator workspace functions and its existing product UX. It remains a deployable app. Do not rewrite it just to match Reel Factory's stack.

### Video Factory
Owns media production: project/timeline/scene composition, visual design system, renderer adapters, speech and language processing, captions, audio, media artifact creation, media-specific QA and production skills. It is the authoritative production engine; Reel Factory must not maintain a competing renderer implementation.

### Reel Factory
Owns the Reel-centric production experience and workflow coordination: creator brief to script, handoff to Video Factory, result review, approval-bound publishing and feedback routing. Use Video Factory for media work; use ContentForge for relevant content intelligence instead of cloning their logic.

### CEH
Owns discovery, static inspection, provenance, licensing/security evaluation, pins, skills registry, approval and publication of governed capability metadata. It must not execute production jobs or load untrusted catalog guidance. Consumers use the established strict catalog contract and trusted digest.

## Target repository layout

```text
content-platform/
├── README.md
├── AGENTS.md
├── CONTRIBUTING.md
├── Makefile
├── pyproject.toml                 # uv workspace only after package extraction is safe
├── pnpm-workspace.yaml            # only for newly managed shared TS packages/apps
├── go.work                        # optional; keep aios/go.mod intact
├── apps/
│   ├── reel-factory/              # preserve app's current structure initially
│   ├── contentforge/              # preserve its current structure initially
│   ├── video-factory/             # preserve complete repository tree initially
│   └── ceh/                       # preserve CEH CLI, registry, policies, library initially
├── services/
│   └── aios/                      # preserve Go module and migrations
├── packages/
│   ├── contracts/                 # versioned JSON Schemas / OpenAPI / AsyncAPI
│   ├── python/                    # extracted reusable Python libraries, only after tests
│   ├── typescript/                 # extracted TS SDKs, only after tests
│   └── clients/                   # generated API/event clients
├── schemas/
│   ├── content/
│   ├── workflow/
│   ├── media/
│   ├── artifact/
│   ├── publishing/
│   └── analytics/
├── integrations/
│   ├── aios/
│   ├── contentforge/
│   ├── video-factory/
│   └── ceh/
├── infrastructure/
│   ├── compose/
│   ├── containers/
│   ├── database/
│   ├── observability/
│   └── deployment/
├── tools/
│   ├── dev/
│   ├── migration/
│   └── repo-doctor/
├── docs/
│   ├── architecture/
│   ├── adr/
│   ├── migration/
│   ├── operations/
│   └── audits/
└── tests/
    ├── contracts/
    ├── integration/
    └── e2e/
```

This is the target layout, not a mandate to restructure working application internals on day one. Preserve source paths initially beneath each product directory. Extract libraries only after dependency boundaries, ownership, packaging and test coverage have been proven.

## Architecture and dependency rules

1. The monorepo is polyglot: Go, Python and TypeScript keep their native module/package tools.
2. Apps/services may depend on versioned contracts and explicit SDKs. They must not import another app's private internals.
3. No circular dependencies.
4. No shared database tables with multiple product owners.
5. No direct cross-product writes into another product's database.
6. Integration is via HTTP APIs, event contracts, durable workflow messages or explicit library packages with clear ownership.
7. Keep existing deployable applications independently buildable and deployable.
8. Keep secrets, user data, generated media, caches, local browser profiles, model weights and virtual environments out of Git.
9. Avoid a common runtime or all-encompassing shared domain model. Share stable contracts, not every internal class.
10. Each app keeps its own migrations and data ownership. A common Postgres server may host isolated databases/schemas but is not itself a license for shared ownership.

### Initial dependency map

- Creator Studio may call Reel Factory and ContentForge product APIs.
- Reel Factory may call AIOS for agent execution, ContentForge for approved content intelligence, Video Factory for rendering, and CEH for a verified capability view.
- ContentForge may call AIOS for generic agent execution and CEH for governed capability metadata; it should not depend on Video Factory internals.
- Video Factory consumes approved capability metadata from CEH and exposes a stable media production/artifact interface.
- AIOS consumes contracts and executes registered tools; it does not import product business logic.
- CEH is a source/registry and does not call production applications.

## Contracts to standardize

Create versioned, language-neutral schemas first. Generate Python/Go/TypeScript clients from them where valuable; do not hand-maintain three inconsistent copies.

- ContentBrief and ContentSource
- AgentRun, Task and ToolInvocation
- WorkflowRun, Stage and Approval
- MediaProject, RenderRequest and RenderResult
- ArtifactManifest and QualityReport
- PublishRequest, PublishResult and PublicationStatus
- AnalyticsEvent and MetricSnapshot
- CEH catalog reference and verified capability snapshot

Use JSON Schema for portable event/payload contracts, OpenAPI for HTTP APIs, and AsyncAPI or an equivalent documented contract for events. Every contract has an owner, compatibility policy, version and tests.

## Data ownership

| Data | Owner |
|---|---|
| Content projects, briefs, campaigns and source intelligence | ContentForge |
| Reel production workflow and Reel-specific versions/approvals | Reel Factory |
| Media projects, source assets, render outputs and media QA | Video Factory |
| Agent execution/task state and runtime/tool audit | AIOS |
| Capability resources, licensing/security evidence, pins and approval history | CEH |
| Cross-product analytics projections | Analytics domain, derived from owner-published events |

Publish domain events for cross-product read models. Do not let consumers query another app's database directly.

## Build and developer experience

Keep native tooling:

- Python: uv and each existing pyproject/lockfile. Introduce a uv workspace only when package extraction is real and compatible.
- TypeScript: pnpm for newly managed packages; preserve ContentForge's current package manager and lockfile until migration is validated.
- Go: keep AIOS's go.mod and Go tests; optionally add go.work for local multi-module development without replacing module semantics.
- Media: preserve Video Factory's Node/Python/FFmpeg toolchain and pinned renderer configuration.

Root Makefile should orchestrate, not replace, native tools:

```bash
make status
make doctor
make setup
make dev
make dev-reel
make dev-video
make dev-contentforge
make dev-aios
make dev-ceh
make test
make test-contracts
make test-integration
make lint
make typecheck
```

Path-aware CI rules: a change to an app runs that app's checks; shared contracts run all consumer contract tests; toolchain/CI changes run relevant broader validation. Each deployable app produces its own artifact/image and release.

## Migration method

- Capture each repo's exact source commit SHA, branch, tree, tags/releases, licence and Git LFS state.
- Check local clones for uncommitted work before any local migration.
- Create a migration manifest mapping each source path to destination path.
- Use history-preserving git subtree/import or a verified equivalent for initial imports.
- Do not use a blind copy that discards history.
- Import into a new monorepo; never rewrite the five source repositories as the first step.
- Preserve lockfiles, migrations, workflow definitions, skill files, configuration and docs.
- Exclude only proven generated/secret/local artifacts, documenting each exclusion and keeping a secure backup where required.
- Verify imported trees and selected file hashes against source commits.
- Run each product's original test/build procedure from its new path.
- Run cross-product contract tests.
- Update submodule/path assumptions, CI, deployment manifests and documentation only after individual validation.
- Keep source repos unchanged until the monorepo has passed a defined soak period and rollback is demonstrated.

## Acceptance gates

The migration is not complete until:

1. All five sources are imported at recorded commits with history accounted for.
2. No local/uncommitted source work is lost.
3. Each app/service builds and tests independently.
4. Video Factory's real rendering and quality gates remain functional.
5. Reel Factory uses the Video Factory interface instead of maintaining parallel production code.
6. ContentForge retains its data, migrations, auth and scheduling behavior.
7. AIOS retains Go module boundaries, store migrations and runtime tests.
8. CEH retains policies, resource history, catalog trust and skill governance.
9. Contract tests pass across producers and consumers.
10. Independent deployment remains possible.
11. Rollback to the five original repositories is documented and tested.
12. No source repository is archived or deleted without a separate explicit decision.

## Non-goals

- Rewriting all products into one language.
- Combining every UI into one frontend immediately.
- Combining all databases.
- Replacing AIOS with a Python agent framework.
- Replacing Video Factory's renderers with Reel Factory adapters.
- Turning CEH into an executable plugin marketplace.
- Archiving the source repositories before parity and rollback.
- Mass dependency upgrades during migration.
