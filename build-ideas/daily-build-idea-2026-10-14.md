# Daily build idea — 2026-10-14 run log

Anchor inventory source: ~/workspace/user/github/sheldon-ai-work.md (12 repos; KB last scanned 2026-10-12)

Repo grounding (read-only shallow clone of pm-confessional to /tmp/repo-scan, verified today):
- `lib/integrations-gemini-direct/src/client.ts:20,23` — `FLASH_MODEL = "gemini-2.5-flash"`, `FLASH_LITE_MODEL = "gemini-2.5-flash-lite"` (exact pins; match the Oct 7 migration brief).
- `artifacts/api-server/src/routes/regrets/index.ts` — the search route: three-tier rerank policy (top1 cosine ≥ HIGH → skip rerank; LOW ≤ top1 < HIGH → rerank with Flash Lite; top1 < LOW → rerank with full Flash + low_confidence flag). Already instrumented (rerank_ms, tokens, rerank_model in timings).
- `artifacts/api-server/src/eval/` EXISTS — extractor eval only: hand-labeled `cases.ts`, Claude Sonnet 4.6 groundedness judge (`judge.ts`, score 0/1/2), judge meta-eval (`judge-tests.ts`, aborts unless ≥0.85 agreement), exit-1 `run.ts`. NOTHING imports it outside /eval/ (no CI gate).
- The SEARCH path has no eval: only `scripts/src/eval-thresholds.ts` (print-and-eyeball script, 10 hardcoded queries, no labels, no judges, no gate).
- Correction to prior assumption: pm-confessional is not "unevaluated" — the extractor is eval-gated; the search/rerank path (the part the pending migration changes) is the unevaluated half.

Last-7d Google scan (web search + change-monitor seen.md through Oct 14 00:03):
- Gemini 4 Argon GA Oct 13 (`gemini-4-argon`): frontier, 1M unified context, long decode, tunable thinking, #1 Vals Index (incl. finance), intro $2/$10 Mtok through Nov 30 → $4/$20. Paid Gemini API / AI Studio / Google Cloud / Antigravity Ultra. FIRST Google frontier model GA in this run window — chosen as the fresh feature.
- Oct 13 00:03 alert: OAuth agentic-client requirement for AI agents (separate client IDs; some Workspace MCP endpoints will reject non-agentic clients).
- Oct 13 18:03: Skills in Workspace rollout DELAYED until further notice (Gemini-app Skills start Oct 13 as scheduled) — Workspace Skills ideas are off the table for now.
- Gemini 3.1 Flash-Lite preview; gemini-3.5/3.7-flash silent auto-routing deprecation (Oct 8 changelog); gemini-3.1-flash-image shutdown Oct 29.

Prior pitches not repeated (Oct 2–13): scoring-pipeline divergence ×2, pm-confessional stateful sessions (Oct 3), qqq-eval-suite Managed Agent judge (Oct 5), qqq-anomaly-lab ingestion agent (Oct 6), redink-ui eval-receipt drawer (Oct 7), ProductMangementOS antigravity triage (Oct 8), skill-gate Skill port (Oct 9), portfolio-brief-gate ADK graph (Oct 10), coherence-gate Memory Bank (Oct 11), scoring-pipeline ADK divergence agent (Oct 12), qqq-eval-suite model-identity receipts (Oct 13).

Candidates ranked (implementable today / Google-stack / frontier learning / hiring-manager signal / repo-specific):
1. pm-confessional — golden search eval + eval-gated migration, judges calibrated on Gemini 4 Argon head-to-head vs the repo's Claude Sonnet 4.6 judge, winner hosted as ADK agent on Agent Engine gating the client.ts switch. CHOSEN: exact files named; the migration brief (Oct 7, awaiting his yes) checklist step 3 ("re-run retrieval learnings as regression gate") is currently vibes — this makes it a real gate; Argon is <24h GA and has never judged anything in his stack; the twist is in-repo and concrete.
2. qqq-eval-suite — Argon judge calibration on the 47 golden traces (judge_evals.py:39 pin). Strong backup, but qqq-eval-suite was pitched Oct 5 and Oct 13; judge-adjacent.
3. scoring-pipeline Step 4 on Argon — too close to Oct 12's ADK divergence-agent pitch.
4. redink-ui — Argon-generated filing explanations in the triage UI — weak twist; UI pitched Oct 7.
5. coherence-gate — OAuth agentic-client migration for its MCP tooling — maintenance plumbing, below the learning bar.

Delivered: pm-confessional search-path eval gate idea (shape per task body). GitHub issue NOT created (explicit-yes rule). "psis" still unconfirmed; not re-asked (standing guidance: let it sit).
