# daily-build-idea — 2026-11-07 (05:00 EST run)

## KB scan
- Read `~/workspace/user/github/sheldon-ai-work.md` (KB last scanned
  2026-11-02; surface-ledger first recorded there, created 2026-11-01).
- Prior pitches Oct 2–Nov 6 reviewed; nothing repeated. Most recent
  anchors: Oct 31 portfolio-brief-gate, Nov 1 redink-ui, Nov 2
  qqq-eval-suite, Nov 3 surface-ledger, Nov 4 signal-intelligence-system,
  Nov 5 scoring-pipeline, Nov 6 skill-gate. pm-confessional has NEVER
  been a chosen anchor — first pick today.

## Anchor chosen: pm-confessional (Lenny's podcast PM Confessional)
Repo facts (verified in a fresh clone today, read-only):
- Last commit 2026-05-30. Archive is 298 episodes, frozen at that
  commit; Lenny's publishes weekly, so on the order of twenty episodes
  have aired since and none are searchable.
- Ingestion is a manual full-archive re-scan: `POST /api/ingest/start`
  in `artifacts/api-server/src/routes/ingest/index.ts` (in-memory
  `isIngesting` flag, `ingest_status` table, frontend polls
  `/api/ingest/status` every 3s). No watcher, no schedule, no
  new-episode detection — grep for cron/schedule/watch across
  `artifacts/api-server/src`, `scripts/src`, `lib` returns nothing.
  Phase 4 only scans `scanned_at IS NULL` episodes, so a re-run does
  pick up new ones — but only when a human triggers the whole scan.
- Transcripts already cached: `episodes.markdown` (~30 MB across the
  archive) exists precisely so re-extraction avoids a ~3hr MCP refetch.
- Quality gate is post-hoc only: `scripts/src/audit-regrets-deep.ts`
  sets `regrets.audit_verdict` (HEADLINE_MISMATCH, AMBIGUOUS,
  GENERAL_ADVICE, THIRD_PARTY, LENNY_NOT_GUEST); public queries filter
  `audit_verdict IS NULL` so flagged rows hide but are preserved
  (`lib/db/src/schema/regrets.ts`). There is no propose → review →
  approve step, no steward queue, no rollback beyond the flag itself.
- Miss-funnel telemetry already exists to aim enrichment: PostHog
  `search_completed` (with `top1_cosine`, `rerank_model`), `coach_refused`
  (with `session_id`, `query`, `top1_cosine`, `n_loose_matches`),
  `loose_results_shown`, `low_conf_suggestion_clicked`; coach persists
  `retrieval_confidence` + `top1_cosine` on `coaching_sessions`.
- `lib/integrations-gemini-direct/src/client.ts`: `FLASH_MODEL =
  "gemini-2.5-flash"`, `FLASH_LITE_MODEL = "gemini-2.5-flash-lite"` —
  both reroute Dec 1 (verified again today).
- `scripts/src/eval-thresholds.ts`: offline eval over 10 verification
  queries at HIGH thresholds 0.65/0.70/0.80 — the instrument for the
  still-owed Dec 1 threshold re-derivation.

## 7-day release scan (Oct 31–Nov 7, via web search + direct page read today)
- Google Cloud blog, Agentic Data Cloud updates (blog dated Nov 4,
  announced Nov 5): **Knowledge Catalog self-learning enrichment**
  (preview) — agents mine Workspace/GitHub/Jira/Confluence/SharePoint,
  learn from user intent and interactions, close context gaps, package
  domain knowledge into reusable Open Knowledge Format (OKF) context
  sets. **New studio experience** (preview): data stewards review,
  audit, and approve proposed enrichment updates with full versioning
  and rollback. **Trusted semantic models GA** (BigQuery, Looker/LookML,
  Databricks, Snowflake, dbt, SAP). Internal benchmarks claimed: ~4x
  accuracy, up to 33% lower latency, up to 75% fewer tokens (no test
  conditions given). Verified by reading the blog directly today.
  THE chosen hook — the exact pattern (self-learning enrichment +
  steward approve + versioned rollback, aimed at real questions) maps
  onto pm-confessional's frozen archive and post-hoc-only audit.
- Google Cloud, Nov 6: **Agent Compute Engine** launched — isolated
  microVMs per agent, credentials outside the sandbox, governance
  controls extended across Agent Runtime, Cloud Run, Agent Sandboxes,
  GKE, Agent Compute Engine; plus open-source Agent Substrate on GKE.
  Noted as context; used only as a passed-over candidate.
- Gemini API changelog, Nov 5: Office/OpenDocument file support —
  used Nov 6 (skill-gate). Gemini Omni 1.2 Flash GA (15s video, 30%
  lower pricing) — no repo fit; below the bar.
- Nov 4: MongoDB ADK memory integration; Redis MemoryETL — noted as
  context; used only as a passed-over candidate.

## Candidates (ranked)
1. CHOSEN — pm-confessional: governed new-episode enrichment agent.
   Depends on actual repo facts: the 298-episode archive frozen at
   May 30, manual-only `POST /api/ingest/start` full re-scan, no
   watcher, post-hoc-only `audit_verdict` gate with no approval queue,
   cached `episodes.markdown` transcripts, and the PostHog miss funnel
   as the aiming signal. No other repo has a frozen knowledge base
   with a review mechanism that is only half built.
2. pm-confessional: re-derive the rerank-skip thresholds (HIGH 0.70 /
   LOW 0.45) and confidence bands on the rerouted models via
   `scripts/src/eval-thresholds.ts` before Dec 1. Passed over for the
   third time: the eval script already supports it and it is a
   re-measurement, not a new capability. LOGGED as a live follow-up:
   the re-derivation is still owed before Dec 1.
3. coherence-gate: move the dual-family extraction agent onto Agent
   Compute Engine (Nov 6) for hardware-isolated microVMs with
   credentials outside the sandbox. Passed over: a deployment
   migration, not a new capability; the Cloud Run demo already works.
4. qqq-anomaly-lab: trusted semantic models (GA Nov 5) so an agent
   queries BigQuery with governed definitions instead of free-form
   SQL. Passed over: no agent queries the data layer ad hoc today;
   the pattern needs a querying agent first, and scoring-pipeline
   Step 5 (the natural consumer) does not exist yet.
5. ProductMangementOS: cross-session memory via the Nov 4 MongoDB ADK
   memory integration. Passed over: no multi-turn agent sessions exist
   there to remember across; memory without an agent is a library swap.

## Chosen idea (ranked #1 of 5 candidates)
Title: [build] Keep the archive alive: a governed new-episode enrichment agent with steward review

## Issue draft (saved, NOT filed — hard rule 2026-10-18)
- Title: `[build] Keep the archive alive: a governed new-episode enrichment agent with steward review`
- Labels: muse + build
- Target repo: sheldongomes1/pm-confessional (the idea's own repo)
- Body sections: Pitched (2026-11-07), Where, What, Novel aspect,
  Why it matters, Smallest next step — full text in the chat message below.

## Chat message delivered (via run result; filing NOT attempted)
**Build idea for today** — Keep the archive alive: a governed new-episode enrichment agent with steward review.
- Where: pm-confessional — a new `scripts/src/enrich-episode.ts` plus a steward review queue hooked into the existing ingest flow (`artifacts/api-server/src/routes/ingest/index.ts` — today `POST /api/ingest/start` only triggers a manual full-archive re-scan). Proposals land as rows in `regrets` with the `episode_id` FK and the existing `audit_verdict` gate deciding visibility (`lib/db/src/schema/regrets.ts`); transcripts are already cached in `episodes.markdown`, so no ~3hr MCP refetch; the aiming signal is the PostHog miss funnel (`coach_refused`, `loose_results_shown`, `top1_cosine`).
- What: The archive is frozen at 298 episodes from the May 30 commit, and Lenny's publishes weekly — on the order of twenty episodes have aired since, and none of them are searchable. Ingestion only runs when someone manually fires the full re-scan, and extracted regrets go live with only the post-hoc batch audit script as the gate: no propose, no review, no approve, no rollback. Build the watcher: detect new episodes via the MCP `list_content` enumeration, extract regrets per episode, and propose them into a steward queue — Sheldon approves or rejects, approval clears them visible, rejection sets `audit_verdict`, and every proposal is versioned per episode so a bad batch rolls back by `episode_id`. Aim it with the repo's own miss telemetry: episodes covering topics where search went low-confidence or the coach refused get enriched first — the "close context gaps from the questions people actually ask" pattern Google announced for Knowledge Catalog this week.
- Novel aspect: The enrichment agent runs as a Gemini managed agent on the Interactions API — one stateful session per episode, the cached transcript held in session context, extraction as turns in that session, and the stored interaction log filed as the receipt for the batch, the repo's receipts discipline applied to ingestion itself. Steward approval is an ADK workflow confirmation gate (`require_confirmation`): the agent proposes, never publishes — human approves, code enforces the `audit_verdict` filter. And the model string is pinned explicitly to gemini-3.8-flash: the new agent must not inherit the repo's `gemini-2.5-flash` / `gemini-2.5-flash-lite` pins, which silently reroute on Dec 1.
- Why it matters: The frontier lesson is that a knowledge base that only grows by manual full re-scans rots — and Google's own framing this week is that enrichment has to be self-learning *and* steward-governed, with versioning and rollback. To a Google hiring manager it reads as: he turned a frozen podcast archive into a self-maintaining knowledge base with a human approval gate, aimed by his own search-miss telemetry, the week Google shipped the same pattern.
- Smallest next step: Don't build the agent — prove the gap is real and the queue fills. Take the most recent Lenny episode not among the 298, run the existing Phase-4 extractor on it once, and check whether any of its regrets would have answered one of the low-confidence queries behind the `coach_refused` events. One episode, one match proves the loop.
GitHub issue draft saved — it'll be filed on your next tap.

## Open follow-ups carried forward
- pm-confessional Dec 1 threshold re-derivation (HIGH 0.70 / LOW 0.45
  + confidence bands) via `scripts/src/eval-thresholds.ts` — still
  owed before Dec 1; deferred as a pitch three times (Nov 4, 5, 6) as
  a re-measurement, not a new capability.
