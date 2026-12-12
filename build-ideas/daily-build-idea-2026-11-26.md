# Daily build idea — 2026-11-26

## Chat message (delivered in main chat)

**Build idea for today** — Replace the hand-rolled RAG with managed retrieval that cites the minute
- Where: `sheldongomes1/pm-confessional` — a new Agent Retrieval VIDEO data store + a thin SearchDocuments client replacing `lib/integrations-gemini-direct/src/embed.ts` and `scripts/src/embed-regrets.ts` (custom text-embedding-004 → pgvector ingestion).
- What: Agent Retrieval's managed ingestion + SearchDocuments went Public Preview on Nov 24 (Google Developers Blog, Kaz Sato — verified on the primary source today). Point a VIDEO data store at the Lenny episode media and the service transcodes, segments into windows, and embeds frames *and* audio with Gemini Embedding 2 — no chunking, transcription, or embedding code of his own. One SearchDocuments call returns passages with start/end timestamps (0.3–0.5s per query in Google's test), so answers can cite "Lenny said it at 14:20" instead of returning a transcript chunk with no position. Managed ingestion is free during preview; v1beta REST, us-east4 / europe-west4.
- Novel aspect: The retrieval decision moves inside the agent. Wrap SearchDocuments as a tool on an ADK agent hosted on Agent Engine, running in a stateful Interactions API session: the agent decides when to search, what to ask, and whether the returned timestamps actually answer the question — and the session carries retrieved context across follow-ups instead of re-searching every turn. Sheldon has built pipelines that retrieve-then-generate; he hasn't built an agent that owns retrieval as a tool inside a persistent session.
- Why it matters: His own documented learnings — skip the rerank when cosine is high, Flash Lite cut rerank to ~1.5s — become the eval baseline the managed service has to beat on a golden set of Lenny questions, and every cited timestamp is deterministically checkable. To a Google hiring manager it reads as: he deleted a whole retrieval stack the week Google shipped its managed replacement, and proved the replacement with his own numbers.
- Smallest next step: Take one episode's audio, upload it to a GCS bucket, create a VIDEO data store (20s windows, audio_mode ENABLED), and run one SearchDocuments query for a moment whose timestamp he already knows. If the returned startOffset matches, the migration is worth building.

GitHub issue draft saved — it'll be filed on your next tap.

## Issue draft (NOT filed — hard rule 2026-10-18)

- Title: `[build] Replace the hand-rolled RAG with managed retrieval that cites the minute`
- Labels: `muse` + `build`
- Target repo: `sheldongomes1/pm-confessional`
- Pitched: 2026-11-26

### Where
`sheldongomes1/pm-confessional` — new Agent Retrieval VIDEO data store + thin SearchDocuments client, replacing `lib/integrations-gemini-direct/src/embed.ts` (custom text-embedding-004 embedding into pgvector, 768-dim) and the ingestion path in `scripts/src/embed-regrets.ts`. The retrieval surface the app calls today is the pgvector cosine search fed by those two files; the rerank thresholds that gate it live in `scripts/src/eval-thresholds.ts` (HIGH 0.70 / LOW 0.45).

### What
Agent Retrieval (formerly Vector Search 2.0) gained managed ingestion + SearchDocuments in Public Preview on Nov 24, 2026 (Google Developers Blog, Kaz Sato, "From Files to Cited Answers in One API Call" — verified directly on the primary source today, Nov 26). Point a data store at files in Cloud Storage and the service parses, segments, and embeds them with Gemini Embedding 2; SearchDocuments searches the store with one API call and returns matching passages with page numbers (documents) or start/end timestamps (video). For video, `document_type: VIDEO` with `audio_mode: ENABLED` embeds the first audio track together with the frames, so a query matches the moment a speaker mentions a topic even when the picture shows something else — no transcript or captions required. Google's test: 19 minutes of video searchable by visuals and spoken audio in 0.3–0.5s per query; 18 investor PDFs searchable with page citations in ~9 minutes. v1beta REST; preview regions us-east4 / europe-west4; managed ingestion free during preview (billing starts at GA), backing Collection billed under standard Agent Retrieval pricing. Reranking via `semantic-ranker-fast@latest` is a one-toggle option for document stores (not supported on VIDEO stores).

The gap, verified live today in the repo via the connected GitHub account (read-only):

- Latest commit is still `263d4b43` (2026-05-30) — unchanged since the last scan. Root listing, `lib/` listing, `lib/integrations-gemini-direct/src/` listing (`client.ts`, `embed.ts`, `index.ts`, `batch/`) all match the inventory.
- `lib/integrations-gemini-direct/src/embed.ts` embeds every regret/transcript chunk with text-embedding-004 into pgvector (`toVectorLiteral`, 768-dim, `RETRIEVAL_DOCUMENT` / `RETRIEVAL_QUERY` task types). `scripts/src/embed-regrets.ts` is the ingestion script. Nothing in the repo returns a citation position: search results are transcript chunks with a cosine score and no timestamp or page, so an answer can never say *where* in an episode a claim comes from.
- The app's documented learnings (LEARNINGS.md) are all about optimizing this hand-rolled stack: instrument before optimizing, skip the LLM rerank when cosine similarity is high, Flash → Flash Lite cut rerank 2–10s to ~1.5s. Google just shipped a managed replacement for the whole layer those learnings tune.

Build the replacement:

1. **Ingest once, managed** — create a VIDEO data store (20s fixed windows, `audio_mode: ENABLED`) and import the episode media from GCS. The service transcodes, segments, and embeds; re-imports update rather than duplicate.
2. **Search in one call** — replace the pgvector cosine + rerank path with SearchDocuments; every result carries `videoDetails: {startOffset, endOffset}` and the source file URI, so the answer cites the exact moment.
3. **Agent owns retrieval** — wrap SearchDocuments as a tool on an ADK agent hosted on Agent Engine, in a stateful Interactions API session. The agent decides when to search, what to ask, and whether the returned timestamps answer the question; the session carries retrieved context across follow-ups instead of re-searching every turn.
4. **Prove it against his own numbers** — the eval is the repo's existing discipline turned on the new service: a golden set of Lenny questions with known answers and known timestamps. Binary per question: correct answer AND cited timestamp within the window. The managed service has to beat the current pipeline's rerank-threshold behavior (HIGH 0.70 / LOW 0.45 in `scripts/src/eval-thresholds.ts`); a citation whose timestamp doesn't contain the answer is FAIL, not a near-miss.

### Novel aspect
Retrieval as an agent tool inside a persistent session, not a pipeline stage. Sheldon has built retrieve-then-generate pipelines (this repo), ADK packaging (coherence-gate), and agent observability — but no agent that decides for itself when to search, and no stateful Interactions API session carrying retrieval context across turns. The frontier pattern here is the agent controlling its own evidence-gathering: it searches, inspects the timestamps it got back, and only then answers — with the citation as the receipt. The timestamp is what makes the pattern demonstrable: a wrong minute is checkable in seconds, the same way a wrong page was checkable in the Nov 24 scoring-pipeline pitch.

### Why it matters
The repo's core competence — fast, well-tuned retrieval over Lenny's podcast — just became a managed service, and the managed service adds the one thing the hand-rolled stack never had: citable positions in the audio. The build is a deletion as much as an addition (embed.ts, the ingestion script, the pgvector schema, and the rerank tuning all become candidates for removal), and the eval that decides whether the deletion is safe is his own golden set. To a Google hiring manager it reads as: he retired a retrieval stack the week Google shipped its replacement, moved retrieval inside the agent, and proved the swap with his own numbers instead of the launch post's.

### Smallest next step
Don't migrate yet — prove the timestamp is real first. Take one episode's audio, upload it to a GCS bucket, create a VIDEO data store (20s windows, audio_mode ENABLED), and run one SearchDocuments query for a moment whose timestamp he already knows. If the returned startOffset matches, the migration is worth building; if it doesn't, the gap is the finding.

### Caveats (from the primary source)
- Public Preview only: v1beta REST, us-east4 / europe-west4 only, Python SDK support planned (not shipped) — the first client is a REST call, not an SDK import.
- Managed ingestion is free during preview; billing starts at GA, and the backing Collection is billed under standard Agent Retrieval pricing — cost the golden-set eval before assuming the preview bill is the real bill.
- Video imports transcode and embed every segment (Google's five videos took 20–45 minutes); run one import at a time per data store.
- Reranking is not supported on VIDEO data stores — the rerank-toggle comparison in the eval applies to a document store over transcripts, not to the video store.
- Delete a data store with `force=true` and `backing_collection_deleted=true`, or the Collection is left behind.
- Assumption to verify before building: where the episode media lives today (the repo's search surface is transcript chunks in pgvector; the media files' location isn't stated in the repo). The smallest next step covers this — one episode file into GCS.

### Related, not blocking
- `lib/integrations-gemini-direct/src/client.ts` still pins gemini-2.5-flash (and flash-lite), which auto-routes Dec 1 (Flash → gemini-3.5-flash-lite) and whose rerank thresholds were tuned on the 2.5 pins. The migration is a natural moment to re-pin and re-derive thresholds with `scripts/src/eval-thresholds.ts` — but it is a separate change from the retrieval swap, and the Nov 3 pin check already has the decision recorded as Sheldon's.

## Candidates considered and ranked

1. **pm-confessional + Agent Retrieval managed ingestion / SearchDocuments (CHOSEN).** Gap verified live today (embed.ts hand-rolls text-embedding-004 → pgvector; no citation position anywhere in the repo; latest commit 263d4b43, 2026-05-30). Hook verified on the primary source today (Google Developers Blog, Nov 24, Kaz Sato; Public Preview; free managed ingestion during preview). New agentic pattern for Sheldon (agent-owned retrieval inside a stateful Interactions API session on Agent Engine), exact files named, measurable with a golden-set timestamp eval in his own discipline. pm-confessional last anchored Nov 14 (Hydrogen rerank agent) — 12 days ago, different gap, different feature.
2. **qqq-eval-suite / scoring-pipeline + Agent Retrieval document store for 10-Qs.** Passed over: too close to the Nov 24 pitch — same repo family, same judge, file slicing vs managed ingestion is the same week's idea. Page-cited passages for the divergence judge is a real follow-on, but it would read as a re-pitch of yesterday's idea with a different Google API.
3. **skill-gate + Mass Spec Skills-style "skill leverage" eval.** Passed over: DeepMind's Nov 25 Mass Spec Skills result (~97% exact-match for Flash/Argon/Carbon alike with validated skills vs <4% without) is a strong template for measuring how much a skill lifts a cheap model toward frontier on the same golden cases — but skill-gate was anchored yesterday (Nov 25), it would be the third skill-gate pitch in 9 days, and it's a benchmark design borrowed from a DeepMind blog, not a shipped capability to build with. Watch item: keep the leverage metric in mind for the next skill-gate idea.
4. **coherence-gate + Agent Retrieval for term-sheet/booking evidence.** Rejected: the booking record arrives via an MCP tool, not files; term sheets are already dual-family extracted; there is no GCS file corpus to ingest, so the feature adds plumbing without a gap.
5. **signal-intelligence-system + Agent Retrieval for gap evidence.** Rejected: GapVerifier's search tool already got a policy judge Nov 23; swapping its retrieval is plumbing with no eval story and no timestamp/page hook.
6. **ProductMangementOS ("psis") + Agent Retrieval.** Rejected: stale since Feb 2026, "psis" still unconfirmed, no golden set, no media corpus.

## Release scan (Nov 19–26 window)
- **Agent Retrieval managed ingestion + SearchDocuments, Public Preview (Nov 24, Google Developers Blog — THE hook, verified on the primary source today).** Managed ingestion from GCS with Gemini Embedding 2; SearchDocuments returns cited page numbers / video timestamps in one call; audio mode for video; free managed ingestion during preview; v1beta, us-east4/europe-west4. Alerted by the Nov 25 05:03 monitor run; not yet used as a build-idea hook.
- **DeepMind Mass Spec Skills for Antigravity (Nov 25, DeepMind blog — verified by the 17:03 monitor run).** Validated domain skills let Gemini 3.8 Flash match Carbon/Argon at ~97% exact-match on 100 benchmark spectra vs <4% without skills; token cuts ~4x Flash, ~2x Argon, ~20% Carbon. No shipped feature to build with; informed candidate 3 above. Watch item: skill-leverage metric for skill-gate.
- Gemini 4 Neon for cyber GA (Nov 23; alerted Nov 25 11:03) + Jan 12, 2027 cache-write billing at 1.25x for Gemini 4 Hydrogen and later — noted, no repo fit (Neon already used Nov 19 for portfolio-brief-gate).
- Google Pay & Wallet Developer MCP server (surfaced in search results today) — open-standard tool connecting dev assistants/IDEs with real-time API and account context. Niche; no repo fit (no payments surface in any anchor repo).
- Nothing new and material in the Nov 25 23:03 monitor window; Nov 26 05:03 monitor run had not yet reported at the time of this run.
- Watch items unchanged: Dec 1 Gemini 2.5 auto-route + Argon/Carbon intro-pricing end (Nov 30), Dec 3 Omni 1.1 auto-route, Dec 17 Gems removal, Dec 31 Jules shutdown, Feb 1, 2027 Workspace MCP enforcement, Agent Retrieval GA (new, from Nov 25).

## Run notes
- Research read-only. No GitHub writes of any kind during this run (hard rule 2026-10-18). No issue filed; draft saved here and in today's memory entry.
- Repo state verified live: pm-confessional via the connected GitHub account (`/opt/hatch/bin/github call-read-tool get_file_contents`, read-only). Root listing, `lib/` listing, `lib/integrations-gemini-direct/src/` listing, `scripts/src/` listing; `embed.ts` read in full via raw.githubusercontent (text-embedding-004, 768-dim pgvector, `toVectorLiteral`). Latest commit still 263d4b43 (2026-05-30).
- Hook verified on the primary source: Google Developers Blog post read in full today (Nov 24, Kaz Sato; regions, v1beta, pricing, audio mode, reranking limits, deletion caveat all confirmed from the post itself).
- The Jev bakeoff decision thread is untouched by this idea: no entrant, no re-run, no promotion-gate change. The Nov 4 Jev promotion-gate draft + Jev identity question remain blocked on Sheldon's decision, as before.
