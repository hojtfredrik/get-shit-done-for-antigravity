# SPEC — Reach (Adamiro module)

> **Status**: `DRAFT`
>
> Planning Lock: no implementation until this spec is `FINALIZED`.
>
> Scope: a new Adamiro module for multi-platform content automation, starting with LinkedIn. Sketch for further development planning — not a final design.

---

## Vision

Reach is the Adamiro module that turns one idea into a week of distributed content with minimal friction for the creator. It does not write *for* the user; it removes the friction so the user writes more. The thesis: consistency on social platforms is a systems problem, not a willpower problem.

The motivating creator workflow:

1. Batch — write a week of posts in one block, not one per day.
2. Repurpose — one idea, multiple formats.
3. Pre-validate — start from proven angles in the niche, not blank pages.
4. Agent-assist — Voice-aware drafts that cut staring-at-blank-page time.
5. Distribute — one canonical post, fanned out to every platform that fits.

---

## Goals

1. **Batch drafting** — A creator can produce 7 days of drafts in a single ~90-minute session, with Reach pre-seeding drafts the night before.
2. **Format repurposing** — Any published post can be expanded into long-form / carousel / short-form variants without re-briefing the agent.
3. **Pre-validated swipe file** — Retrieve top-performing posts in the creator's niche as few-shot context for every draft.
4. **Voice integration** — All drafts pass through the creator's Voice profile (pillars, tone, banned words, sample posts) without duplicating that state inside Reach.
5. **Multi-platform fan-out** — One canonical post in WordPress publishes to LinkedIn, Substack, Instagram, and Stanley via per-platform adapters.

---

## Non-Goals (Out of Scope)

- Fully autonomous posting without human review. Every post requires explicit approval before fan-out.
- Replacing the creator's voice. Reach drafts; the human edits.
- Engagement automation (auto-replies, auto-DMs, comment bots).
- Analytics dashboards. Reach ingests engagement data; visualization belongs to Signals or a dedicated module.
- Image/video generation. v1 is text-first; media is attached, not synthesized.
- Cross-tenant content sharing. Each creator's swipe file and Voice profile is isolated.

---

## Constraints

- **Stack**: Adamiro standard — WordPress (PHP plugin + REST), n8n for orchestration, Claude API for drafting, Qdrant for semantic retrieval.
- **Voice ownership**: Voice is the system of record for tone/style. Reach reads via API, never duplicates.
- **Signals overlap**: Signals already ingests some niche/trend data. Reach must extend, not duplicate — a shared ingest layer is required (see Open Questions).
- **The Tank**: scope unconfirmed (see Open Questions). Spec assumes Reach is independent until clarified.
- **Human-in-the-loop**: a post cannot move from `draft` to `scheduled` without a human approval action.
- **Model-agnostic prompts**: per `PROJECT_RULES.md`, no hard dependency on a specific Claude version. Prompts live in versioned files, model is configurable.

---

## Success Criteria

- [ ] Creator can run a single "batch draft" workflow that produces 7 drafts, each grounded in Voice + swipe-file retrieval.
- [ ] One published post can be repurposed into 3 format variants in under 60 seconds of agent time.
- [ ] Swipe file retrieval returns relevant posts (creator-judged) for the creator's stated niche in ≥ 80% of queries.
- [ ] Fan-out to LinkedIn + Substack + IG + Stanley works from a single approval action, with per-platform failure isolated (one platform failing does not block the others).
- [ ] Adding a new platform adapter requires only a new n8n sub-workflow + adapter config — no changes to the core publish loop.
- [ ] No Reach component holds Voice state; profile lookups are read-only API calls.

---

## User Stories

### As a creator running a weekly batch
- I want Reach to pre-seed 7 drafts before my Sunday session
- So that I edit instead of stare at a blank page
- And my 90-minute block produces a full week of content

### As a creator with a high-performing post
- I want one click to spin off long / carousel / short variants
- So that one idea fuels 3+ posts without re-explaining context

### As a creator entering a new niche
- I want Reach to surface what's already winning in that niche
- So that my first posts start from proven angles, not guesses

### As a creator managing multiple platforms
- I want one approval to publish to all my platforms
- So that distribution stops being four manual copy-pastes

### As an admin operator
- I want each platform adapter to fail independently
- So that an Instagram API outage does not block LinkedIn posting

---

## Architecture Sketch

```
Reach/
├── workflows/ (n8n)
│   ├── batch-draft.json       # scheduled — pre-seeds N drafts before batch session
│   ├── repurpose.json         # published post → format variants
│   ├── publish-fanout.json    # approved post → per-platform sub-workflows
│   ├── perf-ingest.json       # engagement metrics → swipe-file scoring
│   └── platforms/
│       ├── linkedin.json
│       ├── substack.json
│       ├── instagram.json
│       └── stanley.json
├── wp-plugin/
│   ├── cpt-reach-post.php     # custom post type: draft | scheduled | published
│   ├── cpt-swipe-entry.php    # validated reference posts + metadata
│   ├── rest-api.php           # endpoints consumed by n8n
│   └── ui/                    # admin screens: queue, approve, repurpose
├── qdrant/
│   └── collections/
│       └── reach_swipe        # embeddings of validated posts (per-creator namespace)
└── prompts/
    ├── draft.md               # uses {voice.pillars}, {voice.tone}, {swipe.examples}
    ├── repurpose.md           # format-specific variants
    └── refine.md              # post-edit polishing pass
```

### Lever-to-service mapping

| Lever | Reach component | External dependency |
|---|---|---|
| Calendar Batching | `batch-draft.json` + WP queue | Voice (read profile) |
| Repurposing | `repurpose.json` + `prompts/repurpose.md` | Claude API |
| Pre-Validated Content | `perf-ingest.json` + Qdrant `reach_swipe` | Signals (shared ingest layer) |
| Agents | `prompts/draft.md` injected at n8n Claude node | Voice, Qdrant |
| Distribution | `publish-fanout.json` + `platforms/*` | LinkedIn / Substack / IG / Stanley APIs |

### Data flow — happy path

1. **Sunday 18:00** — `batch-draft` cron fires. For each creator with `batch_enabled`:
   - Fetch Voice profile (API call).
   - Pull top-5 swipe entries via Qdrant similarity on creator's pillars.
   - Call Claude with `draft.md` prompt. Store result as `reach_post` (status: `draft`).
2. **Creator's batch session** — opens WP admin → reviews drafts → edits → marks `approved` with target send date.
3. **Send date** — `publish-fanout` triggers. Resolves enabled platforms from creator config. Fans out to each `platforms/*` sub-workflow in parallel. Status per platform tracked on the `reach_post`.
4. **Post-publish** — `perf-ingest` nightly pulls engagement metrics. High-performers get scored into `reach_swipe` (creator's own posts can seed their swipe file).
5. **Repurpose** — creator selects a published post → triggers `repurpose.json` → 3 new drafts land in queue.

---

## Technical Requirements

| Requirement | Priority | Notes |
|---|---|---|
| WP custom post type for `reach_post` with state machine (draft → approved → scheduled → published → failed) | Must-have | State transitions logged for audit |
| n8n workflow per platform adapter, isolated failure | Must-have | Core fan-out continues if one adapter errors |
| Qdrant collection per creator (or namespace) for swipe entries | Must-have | Embeddings via Voice-aware model choice |
| Voice profile read API contract | Must-have | Documented schema; Reach must not write |
| Human approval gate before `scheduled` | Must-have | Enforced at WP layer, not just UI |
| Prompt files versioned in repo, model configurable per workflow | Must-have | Aligns with `PROJECT_RULES.md` model independence |
| Signals shared ingest layer for niche-trend data | Should-have | Defined jointly with Signals team; v1 can stub if blocked |
| Repurpose preserves attribution to source `reach_post` | Should-have | Enables performance attribution across variants |
| Platform adapter SDK / convention doc | Should-have | So adding TikTok/Threads is a single n8n file + config |
| Engagement scoring heuristic for swipe-file inclusion | Nice-to-have | v1 can use a simple threshold; tune later |
| Admin UI shows draft + Voice/swipe sources used | Nice-to-have | Transparency for creator trust |

---

## Open Questions

1. **The Tank** — role unconfirmed. If it's an ideation workspace, Reach should pull seed ideas from it before drafting. If it's a campaign container, `reach_post` needs a Tank-project tag. Decide before defining the WP schema.
2. **Signals boundary** — exact split of responsibilities for niche-trend ingestion. Proposal: Signals owns raw stream + dedup; Reach owns niche-specific filtering and embedding into `reach_swipe`. Needs Signals team sign-off.
3. **Voice profile API** — does it already exist with a stable contract, or does Reach drive that API's definition? Affects sequencing.
4. **Multi-tenant Qdrant strategy** — collection-per-creator vs. shared collection with metadata filter. Tradeoff: isolation vs. operational simplicity. Defer until creator count is known.
5. **Stanley** — is this an internal Adamiro surface or a third-party platform? Affects adapter design.
6. **Approval UX** — single-post approval vs. batch-approve-all. v1 default to single, but confirm with target creators.

---

## Phasing Suggestion (non-binding)

- **Phase 1 — Skeleton**: WP plugin scaffold, `reach_post` CPT, draft workflow calling Voice + Claude. No Qdrant, no fan-out. Manual copy-paste to publish.
- **Phase 2 — Swipe file**: Qdrant collection, `perf-ingest` stub (seed manually), retrieval in `draft.md`.
- **Phase 3 — Fan-out**: First two adapters (LinkedIn + one other). Approval gate enforced.
- **Phase 4 — Repurpose + remaining adapters**: `repurpose.json` and the rest of the platform sub-workflows.
- **Phase 5 — Signals integration**: replace `perf-ingest` stub with the real shared ingest layer.

---

*Last updated: 2026-05-19*
