# Bounded Contexts and Ownership

## 1. AIOS — Agent Control Plane

Owns: generic agent/task execution, run lifecycle, runtime abstractions, tool execution boundary, persistence and execution audit.

Does not own: prompts for a specific content campaign, media rendering, creator calendar, social publishing business rules, CEH approval.

Initial integration: documented Go HTTP API and versioned event/payload contracts. Keep the existing Go service and its own store/migrations.

## 2. ContentForge — Content Intelligence

Owns: research/source intake, content strategy, audience/context, content projects/campaigns, content planning and its existing user-facing workflows.

Does not own: media rendering internals, generic agent runtime, external capability governance.

Initial integration: explicit ContentForge APIs/domain events. Preserve existing full-stack app, auth, migrations and frontend.

## 3. Video Factory — Media Production

Owns: media project, scene/timeline, asset use, renderer adapters, HyperFrames/FFmpeg, speech/language, caption generation, audio production, output artifacts and media QA.

Does not own: content calendars, account strategy, agent OS, CEH approvals, social account ownership.

Initial integration: formalize existing media artifact contract and renderer/production API. Reel Factory requests production and consumes artifact manifests.

## 4. Reel Factory — Creator Workflow

Owns: Reel brief-to-publication workflow, creator review and version-bound approvals, orchestration of upstream services and user experience.

Does not own: a separate renderer stack, general research database, generic agent runtime, capability registry.

Initial integration: delegate agent runs to AIOS when appropriate, content intelligence to ContentForge, media to Video Factory, governance metadata to CEH.

## 5. Creative Engineering Hub — Capability Governance

Owns: resource discovery, static inspection, provenance, pins, licence/security analysis, evaluations, approval lifecycle, skill library and trusted catalog publication.

Does not own: runtime execution, user content, production jobs or renderer deployment.

Initial integration: read-only catalog v2 with separately trusted expected digest. CEH's v2 catalog guidance is declarative metadata; the consumer must never execute catalog text or load instructions from an untrusted catalog.

## 6. Shared contracts

Contracts should be owned by the producing domain and versioned language-neutrally. Candidates:

- `ContentBrief`, `ResearchSource`, `ContentProject`
- `AgentRun`, `Task`, `ToolInvocation`
- `WorkflowRun`, `WorkflowStage`, `Approval`
- `MediaProject`, `RenderRequest`, `RenderResult`
- `ArtifactManifest`, `QualityReport`
- `PublishRequest`, `PublishResult`, `PublicationStatus`
- `AnalyticsEvent`, `MetricSnapshot`
- CEH catalog reference and verified capability snapshot

## 7. Data boundaries

Each context owns its storage and migrations. Cross-context data is read through APIs or replicated into projections from events. No service writes directly to another service's database tables. Use correlation IDs and provenance IDs when a workflow crosses systems.
