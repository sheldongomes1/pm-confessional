# daily-build-idea — 2026-11-14 (05:00 EST run)

## KB scan
- Read `~/workspace/user/github/sheldon-ai-work.md` (KB last scanned
  2026-11-09; surface-ledger ADRs to 0026, 220 tests, Vertex AI notes
  90% first-pass, 18/18 verified).
- Prior pitches Oct 2–Nov 13 reviewed; nothing repeated. Most recent
  anchors: Nov 3 surface-ledger, Nov 4 signal-intelligence-system,
  Nov 5 + Nov 8 scoring-pipeline, Nov 6 skill-gate, Nov 7
  pm-confessional, Nov 9 qqq-anomaly-lab, Nov 10 coherence-gate,
  Nov 11 qqq-eval-suite, Nov 12 portfolio-brief-gate, Nov 13
  redink-ui. **pm-confessional rested 7 days** and carries the
  only hard dated deadline in the inventory: the Dec 1 Gemini 2.5
  auto-route, 17 days out. Its threshold re-derivation was logged
  as a live follow-up on Nov 7 after being passed over three times
  as "a re-measurement, not a new capability" — but two things that
  did not exist on Nov 7 change that verdict today (see release
  scan). This pitch is a new capability (an agent-ified reranker +
  a repeatable eval harness), not a re-run of the script.

## Anchor chosen: pm-confessional (Lenny's podcast PM Confessional)
Repo facts (verified in a fresh read-only clone today):
- `lib/integrations-gemini-direct/src/client.ts:20,23` — pins
  unchanged since the Nov 3 check: `FLASH_MODEL =
  "gemini-2.5-flash"`, `FLASH_LITE_MODEL =
  "gemini-2.5-flash-lite"`. Both reroute Dec 1; the Flash pin
  routes to gemini-3.5-flash-lite, so the two-tier distinction the
  code relies on stops meaning what it says.
- `artifacts/api-server/src/routes/regrets/index.ts:362` — the
  tiering decision itself: `const rerankModelId =
  isLowConfidence ? FLASH_MODEL : FLASH_LITE_MODEL;` Low-confidence
  queries get the full model, everything else gets Lite. After
  Dec 1 this branch picks between two pins that no longer point
  at two different capability tiers.
- `artifacts/api-server/src/routes/coach.ts:145` — coach also calls
  `FLASH_MODEL` directly.
- `scripts/src/eval-thresholds.ts` — the instrument for the owed
  re-derivation, still as Nov 7 found it: 10 verification queries,
  candidate HIGH thresholds 0.65/0.70/0.80, `LOW_CONFIDENCE =
  0.45`, runs both models and prints top-1/top-3 per setting.
  Touches only the DB + Gemini API; no deployed env change.
- Grep for adk / google-adk across `lib/`, `artifacts/`,
  `scripts/`, `package.json` returns nothing: **no ADK anywhere
  in the repo**. The reranker is a direct API call, not an agent,
  and there is no eval harness around it — only the one-off
  threshold script.

## 7-day release scan (Nov 7–14, memory + web search today)
- **Gemini 4 Hydrogen (Nov 12)** — THE model hook. Fast everyday
  Gemini 4 tier, drops the "Flash" branding. $1.50/$7.50 per 1M
  in/out flat across 1M context, four thinking levels
  (low/medium/high/xhigh), free tier on the Gemini API — the first
  Gemini 4 model free users can reach. Google's own guidance for
  the family: run evals at every thinking level, pick the lowest
  level that holds quality. Used Nov 13 only as the cheap model
  for the A2UI agent, never as the rerank replacement — and it is
  the direct successor to the tier pm-confessional's pins belong
  to. Nothing newer overnight (Nov 13–14 news is Hydrogen
  re-coverage + the $395/$449 Gemini eyewear preorders, no repo
  fit; Gemini app Wallet is consumer, no repo fit).
- **ADK 2.14.0 (Nov 7) / 2.14.1 (Nov 12)** — THE harness hook.
  November releases bring stable execution environments/sandboxes
  and new evaluation capabilities for running multiple test
  iterations; the cost/latency eval metrics (duration, token
  consumption, model call counts) landed in 2.10.0. This is what
  turns the owed threshold re-derivation from a one-off script
  run into a repeatable eval harness — the missing piece that made
  the Nov 7 version a "re-measurement."
- **Antigravity Orchestrator (Nov 12)** — Carbon plans, Hydrogen
  executes, in one session; noted as context, not used: the
  rerank decision is a single-model call, not a multi-step
  session, so Orchestrator is the wrong shape here.
- Carbon GA (Nov 10) used Nov 11; Decisions API (Nov 11) used
  Nov 12; A2UI 1.0 (Nov 11) used Nov 13.

## Candidates (ranked)
1. CHOSEN — pm-confessional: retire the 2.5 pins with a Hydrogen
   rerank agent + ADK 2.14 eval harness. Depends on actual repo
   facts: the two pinned 2.5 models, the tiering branch at
   regrets/index.ts:362 that dies as a distinction on Dec 1, the
   skip-rerank-when-cosine-high learning, the 10-query
   eval-thresholds.ts instrument, and the complete absence of ADK
   in the repo. No other repo has a dated model-pinning deadline
   with the eval instrument already written and the harness
   missing.
2. surface-ledger: Hydrogen bakeoff for the AI commit-note
   generator (Gemini 3 Flash via Vertex, 90% first-pass, 18/18
   verified; re-run the 18-note golden set across Hydrogen
   thinking levels). Passed over again: it was the Nov 13
   runner-up, and a bakeoff re-measures an already-verified
   generator rather than building a new capability.
3. coherence-gate: ADK 2.14.1 stable execution environments /
   sandboxes for the dual-family extraction agent. Passed over:
   a deployment migration in the same shape as the Nov 7 Agent
   Compute Engine candidate; the Cloud Run demo already works.
4. ProductMangementOS: an ADK agent over the MCP task server
   (`core/mcp/server.py`) with cross-session memory. Passed over:
   same objection as Nov 7 — no multi-turn agent sessions exist
   there to remember across; and the "psis" anchor is still
   unconfirmed with Sheldon.
5. qqq-anomaly-lab: trusted semantic models (GA Nov 5) so an
   agent queries BigQuery with governed definitions. Passed over
   again: no querying agent exists yet, and scoring-pipeline
   Step 5 (the natural consumer) still does not exist.

## Chosen idea (ranked #1 of 5 candidates)
Title: [build] Retire the 2.5 pins: a Hydrogen rerank agent with an ADK 2.14 eval harness

## Issue draft (saved, NOT filed — hard rule 2026-10-18)
- Title: `[build] Retire the 2.5 pins: a Hydrogen rerank agent with an ADK 2.14 eval harness`
- Labels: muse + build
- Target repo: sheldongomes1/pm-confessional (the idea's own repo)
- Body sections: Pitched (2026-11-14), Where, What, Novel aspect,
  Why it matters, Smallest next step — full text in the chat message below.

## Chat message delivered (via run result; filing NOT attempted)
**Build idea for today** — Retire the 2.5 pins: a Hydrogen rerank agent with an ADK 2.14 eval harness.
- Where: pm-confessional — `lib/integrations-gemini-direct/src/client.ts` (lines 20/23 still pin `gemini-2.5-flash` / `gemini-2.5-flash-lite`), the rerank call in `artifacts/api-server/src/routes/regrets/index.ts:362` (`isLowConfidence ? FLASH_MODEL : FLASH_LITE_MODEL`), and `scripts/src/eval-thresholds.ts` (10 verification queries, HIGH candidates 0.65/0.70/0.80, LOW 0.45).
- What: Dec 1 is 17 days out, and on that day the Flash pin silently becomes gemini-3.5-flash-lite — so the two-tier rerank branch at line 362 stops picking between two capability tiers at all, and the HIGH 0.70 / LOW 0.45 thresholds tuned on the 2.5 models stop describing the models actually serving. Replace both pins with Gemini 4 Hydrogen ($1.50/$7.50 per 1M, 1M context, free tier on the Gemini API) and re-derive the thresholds on it — but don't re-run the one-off script. Promote the reranker to an ADK agent (google-adk 2.14.1, TypeScript track; no ADK exists in the repo today) with a tool that calls back into the retrieval layer, so the agent itself decides per query whether to rerank, which thinking level to use, and when the cosine signal is strong enough to skip — the repo's own skip-when-cosine-is-high learning, now enforced by the agent instead of a hardcoded branch. Gate the whole migration on ADK 2.14's new multi-iteration eval: k repeated runs per verification query with the cost/latency metrics (duration, tokens, model call counts), sweeping HIGH 0.65/0.70/0.80 × Hydrogen thinking levels low/medium/high/xhigh, and pick the lowest thinking level that holds quality — Google's own guidance for this model family.
- Novel aspect: The reranker stops being a direct API call with a hardcoded model branch and becomes an agent with tool access and a repeatable eval harness — the two harness aspects the repo has never had (no ADK, no eval loop around retrieval quality, only the one-off threshold script). The frontier pattern is evaluation as the migration gate: the Dec 1 deadline is met by a measured calibration with cost and latency attached to every threshold, not by swapping a model string and hoping. Hydrogen's four thinking levels are what make the sweep worth running — the threshold and the thinking level get chosen together, per query type.
- Why it matters: The lesson is that a model migration is an eval problem, not a string replacement — and the repo's headline learning (skip the rerank when cosine is high) gets to survive the migration because it's re-proven on the new model instead of assumed. To a Google hiring manager it reads as: he caught a silent auto-route 17 days out, rebuilt the reranker as an agent, and shipped the migration behind a repeatable eval with cost attached — the week Google shipped both the replacement model and the eval harness for it.
- Smallest next step: Don't touch the pins yet — run one query through the new harness first. Point `eval-thresholds.ts` at Hydrogen (thinking level high) for a single verification query at HIGH 0.70, run it 5 times, and record duration + tokens + whether the top-1 regret matches the 2.5-flash answer. One query, five runs, and you know whether the harness works before you sweep anything.
GitHub issue draft saved — it'll be filed on your next tap.

## Open follow-ups carried forward
- pm-confessional Dec 1 threshold re-derivation — this pitch IS
  that follow-up, rebuilt as a new capability (agent + harness)
  rather than a script re-run. If Sheldon files it, the follow-up
  closes; if not, it stays owed and the Dec 1 risk stands.
- "psis" anchor still unconfirmed with Sheldon (ProductMangementOS
  assumed, last pitched Oct 30).
