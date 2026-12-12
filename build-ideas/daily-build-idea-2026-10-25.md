# daily-build-idea — 2026-10-25 (05:00 EDT run)

## KB scan
- Read `~/workspace/user/github/sheldon-ai-work.md` (12 repos; KB last scanned 2026-10-19).
- Prior pitches Oct 2–24 reviewed; nothing repeated. Most recent anchors: Oct 22
  scoring-pipeline (Deep Review arbiter), Oct 23 coherence-gate (Chrysalis chain of
  custody), Oct 24 qqq-anomaly-lab (SAT peer-audit + Observer certificates).
  pm-confessional has NEVER been a chosen anchor in October — only a discarded
  candidate (Oct 22, Oct 24). Rested and ripe.
- Cloned `sheldongomes1/pm-confessional` (depth 1) to verify anchor facts today.

## Anchor chosen: pm-confessional (Lenny's podcast RAG / Decision Coach)
Repo facts (verified in clone today):
- `LEARNINGS.md` documents the current routing policy: 3-tier confidence policy
  (HIGH=0.70, LOW=0.45, fallback to bigger model below LOW); "skip rerank when
  cosine ≥ threshold" (every request paid 2–10s for Flash rerank before);
  Flash → Flash Lite cut rerank 2–10s to ~1.5s; LRU embedding cache 200ms → ~10ms.
  Doctrine: "instrument before optimizing" — the `X-Search-Timing` header told
  them embedding was 200ms and rerank 8000ms, and that ratio decided the work
  order. "Don't tune thresholds by vibes — run an offline eval."
- `scripts/src/eval-thresholds.ts` — permanent offline eval (`pnpm run
  eval-thresholds`): same 10 queries at thresholds 0.65/0.70/0.80, side-by-side
  matrix; rerank once with Flash Lite, Flash only below LOW.
- `artifacts/api-server/src/routes/coach.ts` — server-side confidence
  verification re-derives cosine from the embedding (bands 0.55/0.70,
  lines ~236–267); `retrieval_confidence` high/medium/low drives coach
  behavior (low → refusal + list IDs only, no citation).
- `lib/integrations-gemini-direct/src/embed.ts` — query embedding entry point.
- Ripe gap confirmed: the routing policy is a HAND-CODED threshold ladder.
  Three magic numbers (0.70/0.45/0.55) decide cost vs quality for every query,
  tuned by eyeballing a 10-query matrix. Nothing in the repo lets the
  strategies compete on their actual cost/quality tradeoff per query.

## 7-day release scan (Oct 18–25, via memory + web search today)
- "Price of Anarchy of First-Price Auctions in Agentic Markets" (Google
  DeepMind, arXiv 2610.20587, submitted Oct 14, coverage Oct 22–24): a
  decentralized serving-time market where agents bid to claim each user
  prompt; bid = expected reward − inference cost; highest bidder wins and
  pays its bid; no central operator needs to know private capabilities or
  costs. Result: first-price auctions captured 99.2% of oracle welfare on
  the EmbedLLM routing dataset in typical equilibrium; under conditional
  independence of values given prompt difficulty, the efficiency guarantee
  tightens to 1 − 1/e² of optimal (vs the general 1 − 1/e bound), via a
  "competitive floor" from distilled cheaper alternatives performing
  similarly. Authors: Trivedi, Eisenstein, Agarwal, Gemp, Kaisers, Fisch.
- "Decentralized LLM Workflows via Sequential Auctions" (DeepMind/Research,
  arXiv 2610.22201): extends the market to multi-step workflows; agents
  learn bid-shading policies (Mirror Descent, Thompson Sampling,
  Bayes-Optimal, PPO) with a lightweight MLP valuation head; imperfect
  competition sustains agent profit margins while keeping task success
  high at low cost; exact clones drive profit to zero, zero competition
  collapses value extraction — the middle ground is where markets work.
- EmbeddingGemma 2 (Oct 6, just outside window but unused in any pitch):
  740M-param open model, text/code/image/video/audio into one shared
  768-dim space, Apache 2.0, modular encoders (270M text / +170M vision /
  +300M audio), Matryoshka truncation to 256/128 dims. A podcast app's
  audio is natively searchable — becomes a fourth bidder, not a separate
  pitch.
- Agent Compute Engine (Oct 22, covered Oct 23–24): customer preview "in
  the coming months" — below GA bar, not used. Gemini API changelog: no new
  GA developer feature in the window (Argon GA Oct 13 already used).

## Candidates (ranked)
1. CHOSEN — pm-confessional: first-price auction market replaces the
   3-tier rerank policy. Depends on actual repo code: LEARNINGS.md's tier
   ladder is the baseline to beat, eval-thresholds.ts is the harness the
   auction is trained and judged on, coach.ts's confidence-verification
   block is the integration point, X-Search-Timing is the bid ledger.
2. pm-confessional — EmbeddingGemma 2 audio-clip retrieval: text query
   retrieves podcast audio segments directly in the shared 768-dim space.
   Discarded as standalone (weaker agentic twist); FOLDED into the chosen
   idea as the fourth bidder instead — the auction is what decides when
   audio retrieval is worth its cost vs transcript cosine.
3. redink-ui — auction-routed explanation strategies. Discarded: UI
   surfacing, and the pattern lands harder where the cost/quality ladder
   already exists in code (pm-confessional's LEARNINGS.md).
4. coherence-gate / scoring-pipeline / qqq-anomaly-lab — rested: all
   pitched within the last three days.
5. skill-gate — discarded: Nov 17 Gems→Skills verification is commissioned
   live work; a separate pitch adds noise.

## GitHub issue draft (NOT filed — per 2026-10-18 hard rule: no GitHub writes during the 5am run)

- Target repo: `sheldongomes1/pm-confessional`
- Title: `[build] Agentic-market retrieval: a first-price auction replaces the 3-tier rerank policy`
- Labels: `muse`, `build`

### Body

**Pitched:** 2026-10-25

**Where:** `sheldongomes1/pm-confessional` — new
`artifacts/api-server/src/lib/market/` module (`auction.ts` — first-price
auction + settlement ledger; `bidders.ts` — one bidder per retrieval
strategy; `policies.ts` — learned bid-shading: Mirror Descent, then
Thompson Sampling), wiring into
`artifacts/api-server/src/routes/coach.ts` (the server-side confidence
verification block, ~lines 236–267, becomes the auction call site),
`lib/integrations-gemini-direct/src/embed.ts` (bidder cost inputs), and
`scripts/src/eval-thresholds.ts` (extended into `scripts/src/eval-auction.ts`:
the same 10-query offline harness, now scoring tiered policy vs auction
on answer quality AND total inference cost). The `X-Search-Timing`
header gains the winning bidder + winning bid — the bid ledger the
repo's "instrument before optimizing" doctrine demands.

**What:** Delete the magic numbers. Today three hardcoded thresholds
(HIGH=0.70, LOW=0.45, server band 0.55) decide whether a query gets
cosine-only, Flash Lite rerank, or full Flash rerank — tuned by eyeballing
a 10-query matrix. Google DeepMind's agentic-markets work (arXiv
2610.20587, Oct 14; sequential auctions, arXiv 2610.22201) replaces a
central router with a market: each retrieval strategy bids for the query,
bid = expected answer quality − inference cost, highest bid wins and
pays its bid. DeepMind's result: first-price auctions captured 99.2% of
oracle welfare on a routing dataset, with a 1 − 1/e² efficiency bound
when value variation is mostly prompt difficulty — which is exactly
this repo's situation, since the whole tier ladder exists because query
difficulty varies. Bidders start as the three strategies already in the
repo (cosine-only, Flash Lite rerank, Flash rerank); a fourth bidder,
EmbeddingGemma 2 audio-clip retrieval (Oct 6, one shared 768-dim space
for text + podcast audio), joins in phase 2 — and the market, not a
human, decides when searching the audio is worth it. Bid-shading
policies are learned from the ledger (Mirror Descent first, Thompson
Sampling next, per the sequential-auctions paper), and the auction must
BEAT the tiered policy on the same offline eval before it serves live
traffic — thresholds-by-vibes replaced by a market with a scoreboard.

**Novel aspect:** Agentic markets — decentralized, competitive agent
coordination — which he has not built with yet. His multi-agent patterns
so far are cooperation (dual-family extraction in coherence-gate,
sub-agent arbiter pitched Oct 22, peer-audit team pitched Oct 24); this
is the first where agents COMPETE, with prices, profit margins, and
learned bid-shading as the mechanism. The competitive floor in
DeepMind's paper (cheap distilled models performing like the expensive
one) is literally his Flash Lite finding from LEARNINGS.md, now
formalized instead of hardcoded. And it teaches the serving-economics
question every agent platform team faces: who decides which model
answers, and what does that decision cost?

**Why it matters:** It turns his own documented learning — "the LLM was
the dominant cost, not embedding" — from a one-time tuning win into a
system that re-derives that tradeoff per query, forever. Reads to a
Google hiring manager as: he took a DeepMind serving-economics paper
published this month and implemented it against his own logged
cost/quality data, replacing a threshold ladder with a market. That's
the frontier version of the RAG cost problem, not another rerank tweak.

**Smallest next step:** Don't touch the live route yet — extend
`scripts/src/eval-thresholds.ts` into `eval-auction.ts`: for the same
10 queries, log what each of the three strategies would have cost and
scored, and print the first bid ledger (bid = quality − cost, fixed
heuristic bids). The auction earns the right to replace the ladder only
when that ledger shows it beating 0.70/0.45 on quality-per-dollar.

---
Filing: standing-approved 2026-10-16; files from main chat on Sheldon's tap.
GitHub issue draft saved — it'll be filed on your next tap.
