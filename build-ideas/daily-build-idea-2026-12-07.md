# Daily build idea — 2026-12-07

## Chat message (to be delivered in main chat)

**Build idea for today** — Let the optimizer re-tune the rerank, on the new models
- Where: `sheldongomes1/pm-confessional` — a new Python ADK harness in `eval/adk-optimizer/` that mirrors the rerank decision as an `LlmAgent`, sweeping model / HIGH / LOW thresholds / thinking level over the 10 verification queries in `scripts/src/eval-thresholds.ts`, with the winning config ported back into `lib/integrations-gemini-direct/src/client.ts` and the search route's thresholds.
- What: The rerank thresholds HIGH 0.70 / LOW 0.45 were tuned by hand-reading a matrix on `gemini-2.5-flash` and `gemini-2.5-flash-lite` — but since Dec 1 those IDs silently route to `gemini-3.8-flash` and `gemini-3.5-flash-lite`, so the thresholds now run on models they were never tuned on. ADK Python v2.16.0 (Dec 3) ships `GridSearchAgentOptimizer`: it tries every combination in a parameter grid, scores each on the same eval examples, and returns the Pareto front across quality, total tokens, and latency. Feed it the 10 queries with hand-labelled correct top-1 regrets, sweep model × HIGH (0.65/0.70/0.80) × LOW × thinking level, and let it return the frontier instead of another hand-read matrix.
- Novel aspect: This is the first time his eval loop tunes itself — multi-objective agent optimization, not hand-tuning. The optimizer clones the rerank agent with parameter overrides and scores each clone on the same eval set, so the output is a quality-vs-cost-vs-latency frontier, not a single "best" number. It also forces the missing piece into existence: the current script prints top-1 statements but never scores them against labels, so the optimizer needs ground truth he doesn't have yet.
- Why it matters: The Dec 1 auto-route quietly invalidated the one tuned number in the whole app, and re-deriving it by hand on the new models would repeat the same vibes-based process. To a Google hiring manager it reads as: he caught a silent model swap breaking his tuning, and answered it with systematic, eval-driven optimization — the exact discipline the Dec 1 note already said was owed.
- Smallest next step: Hand-label the correct top-1 regret for each of the 10 queries in `eval-thresholds.ts` — one afternoon of reading, no code — then run one optimizer pass over a 2-model × 3-threshold grid and see whether the Pareto front even moves off 0.70.

GitHub issue draft saved — it'll be filed on your next tap.

## Issue draft (NOT filed — hard rule 2026-10-18)

- Title: `[build] Let the optimizer re-tune the rerank, on the new models`
- Labels: `muse` + `build`
- Target repo: `sheldongomes1/pm-confessional`
- Pitched: 2026-12-07

### Where
`sheldongomes1/pm-confessional` — new Python ADK harness in `eval/adk-optimizer/` mirroring the rerank decision as an `LlmAgent`, sweeping over the 10 verification queries in `scripts/src/eval-thresholds.ts`; winning config ported back into `lib/integrations-gemini-direct/src/client.ts` (model pins) and the search route's HIGH/LOW thresholds.

### What
The rerank thresholds HIGH 0.70 / LOW 0.45 were tuned by hand-reading a matrix on `gemini-2.5-flash` and `gemini-2.5-flash-lite`. Since Dec 1, 2026 those model IDs silently auto-route — `gemini-2.5-flash` → `gemini-3.8-flash`, `gemini-2.5-flash-lite` → `gemini-3.5-flash-lite`, billed at destination rates — so the thresholds now run on models they were never tuned on. The Dec 1 record already flags the thresholds as needing re-derivation; this is that re-derivation, done properly instead of by hand again.

ADK Python v2.16.0 shipped Dec 3, 2026 (GitHub release `google/adk-python`, verified in full on Dec 6): among the additions is `GridSearchAgentOptimizer` with `clone_agent_with_params` — it sweeps dotted parameter overrides across an agent tree, scores each candidate on the same eval examples via a sampler such as `LocalEvalSampler`, and returns the Pareto front across quality, total tokens, and latency.

The gap, verified live in the repo today:

1. `lib/integrations-gemini-direct/src/client.ts` still pins `FLASH_MODEL = "gemini-2.5-flash"` and `FLASH_LITE_MODEL = "gemini-2.5-flash-lite"` — both now aliases for different models. The rerank prompt in `scripts/src/eval-thresholds.ts` also sets `temperature: 0`, a legacy sampling key the 3.x migration guide says to drop (3.x uses `thinking_level`; `minimal` errors on 3.8 Flash, 3.5 Flash-Lite defaults to minimal).
2. `scripts/src/eval-thresholds.ts` is the tuning surface: 10 verification queries, candidate HIGH thresholds 0.65/0.70/0.80, `LOW_CONFIDENCE = 0.45`, rerank once with Flash Lite (Flash when top-1 cosine < 0.45), same top-20 candidate set per query. But it only prints a quality matrix of top-1 statements — there are no relevance labels anywhere, so nothing is ever scored. Hand-reading the matrix is the tuning method.
3. The rerank decision's real tunables — model, thinking level, HIGH, LOW — are exactly the dotted parameters an optimizer sweeps. A grid of 3 models × 3 HIGH × 2 LOW × 2 thinking levels over 10 queries is ~360 small rerank calls on Flash-class models: cheap, and every candidate is scored on identical inputs.

Build it:

1. **Labels first** — hand-label the correct top-1 regret for each of the 10 queries (and a top-3 acceptable set where two confessions are genuinely equivalent). This is the missing ground truth; without it the optimizer has nothing to score. One afternoon of reading, no code.
2. **Mirror the rerank as an ADK agent** — a small Python harness in `eval/adk-optimizer/`: an `LlmAgent` carrying the same rerank system prompt (0–10 relevance scores, JSON rankings) with model, `thinking_level`, HIGH and LOW as sweepable parameters, plus the cosine gate as a parameter. It calls the Gemini API directly and reads candidates from the same DB the TS script uses.
3. **Run the optimizer** — `GridSearchAgentOptimizer` over model × HIGH × LOW × thinking level, scored by `LocalEvalSampler` on the 10 labelled queries; objectives: top-1 accuracy, total tokens, p50 latency. Output is the Pareto front, not a single winner — Sheldon picks the operating point (e.g. cheapest config within 1 point of best accuracy).
4. **Port the winner back** — update the model pins in `client.ts` to the real serving models (`gemini-3.8-flash` / `gemini-3.5-flash-lite`), set HIGH/LOW from the frontier, drop `temperature: 0` from the rerank call, and record the chosen point plus the frontier in the eval-thresholds script header so the next model swap re-runs the optimizer instead of a hand-read.

### Novel aspect
This is the first time his eval loop tunes itself. He has built binary judges, golden sets, and hand-tuned thresholds by reading matrices — but never multi-objective agent optimization, where the optimizer clones the agent with parameter overrides and scores each clone on the same eval set. The frontier lesson is tuning as an eval problem: quality, cost, and latency are traded off explicitly on measured data, and the tuning artifact (labels + grid + Pareto front) is itself the receipt. It also exercises the newest ADK optimizer the week it shipped, on the repo whose documented learnings are literally "instrument before optimizing" and "skip the rerank when cosine is high" — both of which become parameters in the sweep rather than rules of thumb.

### Why it matters
The Dec 1 auto-route quietly invalidated the one tuned number in the whole app, and the thresholds were already flagged as needing re-derivation. Re-deriving them by hand on the new models would repeat the same vibes-based process that produced them. To a Google hiring manager it reads as: he caught a silent model swap breaking his tuning, and answered it with systematic, eval-driven optimization — quality, cost, and latency on one frontier, with labels as the receipt. It also closes the Dec 1 open item cleanly: the pins stop lying about which model serves, and the thresholds are earned on the models that actually run.

### Smallest next step
Don't write the harness yet. Hand-label the correct top-1 regret for each of the 10 queries in `eval-thresholds.ts` — one afternoon of reading, no code — then run one optimizer pass over a 2-model × 3-threshold grid and see whether the Pareto front even moves off 0.70. If the labels show the current thresholds already win on the new models, that's the finding; if they don't, the full grid follows.

### Caveats (verified)
- The optimizer sweeps ADK agent trees; the TS rerank is not an ADK agent. The harness mirrors the decision in Python, so the optimizer's verdict transfers as config, not as code — the TS search route still owns the production path, and the mirror must be kept faithful (same prompt, same candidate set, same gate logic) or the sweep measures the wrong thing.
- Labels are the prerequisite and the weakest link: 10 queries, one labeler (Sheldon), no inter-rater check. Keep the label set small and explicit; a top-3 acceptable set per query softens single-label noise.
- Grid cost is small but not zero: ~360 rerank calls, each scoring 20 candidates — Flash Lite pricing, but count it in the run log. The optimizer's own token objective measures exactly this.
- `thinking_level` semantics differ by model (3.8 Flash: low/medium/high, `minimal` errors; 3.5 Flash-Lite defaults to minimal) and `temperature: 0` must be dropped for 3.x — the sweep grid has to respect per-model valid values, not a single shared grid.
- The Dec 6 coherence-gate GroundingPlugin idea is untouched (different repo, different layer). The Dec 1 collapsed-pin item in coherence-gate's `config/models.yaml` is also untouched — same underlying Dec 1 event, different repo's fix.

## Candidates considered and ranked

1. **pm-confessional + GridSearchAgentOptimizer (CHOSEN).** Freshest unused hook (ADK 2.16.0, Dec 3); gap verified live in code today (stale pins in `client.ts`, hand-read matrix with no labels in `eval-thresholds.ts`, `temperature: 0` legacy key); exact files named; eval-first fit (labels + Pareto front are the receipt); closes a Dec 1 open item the record already flags; novel pattern (multi-objective agent optimization — his eval loop tuning itself). pm-confessional last anchored Dec 3 (Gemini 4 Live voice coach), different layer (rerank tuning vs voice).
2. **skill-gate + load_skill_from_markdown.** Passed over: building the Skill object from SKILL.md text is incremental — a distribution detail, not a new capability — and skill-gate was anchored Dec 1 (harness-matrix). No verified gap in the repo's actual code.
3. **surface-ledger + durable implicit caching (Dec 4 changelog).** Passed over: Gemini 4 models now keep evicted implicit cache prefixes in encrypted durable storage up to 12h at no extra fee. Real, but a platform behavior, not a build — the only honest work would be measuring Ask AI cache-hit rates, which is a measurement, not an implementable idea with a named file/endpoint.
4. **coherence-gate + GridSearchAgentOptimizer.** Rejected again, same reasons as Dec 6: the tree's agents are thin `BaseAgent` steps with almost no dotted parameters to sweep, each candidate is a full dual-family golden eval (Opus 5 at $5/$25), and sweeping gate parameters sits in tension with the frozen-threshold pre-registration discipline.
5. **qqq-eval-suite / scoring-pipeline + optimizer.** Passed over: the LLM narrative-divergence leg is still uncommitted (Nov 24 item, confirmed again in the Dec 6 log), so new layers on that stack are premature; and the 47 goldens score pipeline output, not a tunable agent's parameters.
6. **signal-intelligence-system + optimizer for Jev.** Rejected: sweeping Jev's labeling parameters after the fact breaks ADR-024's pre-registered promotion rule — Jev earns severity only under the pre-registered sign test, and a grid search over the same disagreements would be tuning after seeing the scorecard.
7. **coherence-gate + GeminiDecisionsClassifier.** Rejected again (Dec 6): routing lane decisions through the Decisions API contradicts "code decides"; lanes are deterministic by design.

## Release scan (Nov 30–Dec 7 window)
- **ADK Python v2.16.0, Dec 3 (GitHub release, verified in full Dec 6 — hook source).** `GridSearchAgentOptimizer` + `clone_agent_with_params` (multi-objective sweeps, Pareto front across quality/tokens/latency, `LocalEvalSampler`); experimental `GroundingPlugin` (used Dec 6, coherence-gate); `GeminiDecisionsClassifier` (now default in classifier samples); `load_skill_from_markdown`; Eventarc toolset stable; `google-genai` 3.x allowed; retry-config freeze (breaking), A2A task-store bounds, remote-sandbox path validation, SECURITY.md.
- **Gemini API changelog Dec 1–4 (verified via changelog summaries today).** Gemini 4 Live + Live Translate (Dec 2, used Dec 3 pm-confessional voice coach); mid-conversation system instructions (Dec 3, used Dec 4 surface-ledger); **durable implicit caching (Dec 4, NEW, unused)** — Gemini 4 models keep evicted implicit cache prefixes in encrypted durable storage up to 12h, no extra storage fee; Dec 1 auto-routes (2.5 Pro → 3.8 Flash, 2.5 Flash → 3.5 Flash-Lite) and Carbon/Argon standard pricing ($4/$20).
- **Vertex AI session TTL / Agent Engine sessions.** Session TTL support noted in the ADK 2.16 changelog; the underlying session API (expire_time/ttl, min 24h, default 365d) is older docs, not a Dec feature — not a fresh hook. Code Execution sandboxes (14-day state) date from November.
- **Nothing new Dec 5–7** beyond recirculation: searches today surfaced only the Dec 1–4 items above; the Dec 6 monitor runs found no new material.
- **Standing watch items:** Dec 15 Argon deprecation (auto-route to Carbon at Carbon rates); Dec 17 Gems removal; Dec 31 Jules shutdown; Feb 1, 2027 Workspace MCP enforcement; Jan 12, 2027 cache-write billing (Gemini 4 Hydrogen and later); Jan 1, 2027 Flash price doubling (hedge: deferred tier, Dec 5 idea); coherence-gate `config/models.yaml` gemini-2.5-pro alternative collapse (Dec 1, still open); pm-confessional rerank thresholds — CLOSED by today's idea (re-derivation via optimizer, once built); Hermes/Pi/OpenCode subscription support still pending.

## Run notes
- Research read-only. No GitHub writes of any kind during this run (hard rule 2026-10-18). No issue filed; draft saved here and in today's memory entry.
- Repo state verified live: `sheldongomes1/pm-confessional` via the connected GitHub account (read-only). `lib/integrations-gemini-direct/src/client.ts` read in full: `FLASH_MODEL = "gemini-2.5-flash"`, `FLASH_LITE_MODEL = "gemini-2.5-flash-lite"`, embedding model `gemini-embedding-001` at 768 dims. `scripts/src/eval-thresholds.ts` read in full: 10 verification queries, THRESHOLDS [0.65, 0.7, 0.8], LOW_CONFIDENCE 0.45, rerank with `temperature: 0`, prints quality matrix + bonus top-3, no labels, no scoring.
- Code search for `0.70` / `eval-thresholds` / `rerank` returned 0 results with `incomplete_results: true` (search-index caveat, same as Dec 2/Dec 5/Dec 6) — the direct file reads above are ground truth.
- Hook verified: ADK 2.16.0 release page read in full Dec 6 (github.com/google/adk-python/releases/tag/v2.16.0) — GridSearchAgentOptimizer confirmed there; Dec 1 auto-route confirmed via the Gemini API changelog (Dec 1–4 entries) and the Dec 1 memory record.
- pm-confessional last anchored Dec 3 (Gemini 4 Live voice coach) — a different layer (voice) from today's idea (rerank tuning).
