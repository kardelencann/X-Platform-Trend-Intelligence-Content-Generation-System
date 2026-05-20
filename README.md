## X Platform Trend Intelligence & Content Generation System

A fully automated pipeline that tracks real-time trends on X (Twitter) across multiple countries, analyzes them with multi-source AI verification, surfaces them in an internal dashboard, and generates game-tailored social media content ideas using a RAG system built on the studio's own Game Design Documents.


## The Problem

X trends move fast. A trend that's relevant to your game at 09:00 may be irrelevant by noon. Manually checking trending topics across multiple countries, filtering noise from real news, judging whether a trend connects to your game's audience, and then writing content around it all before the window close is a full-time job nobody has time for.

This system replaces that entire loop.

## My Role

I designed and built this system end-to-end during my role as **AI Constructor Lead** at **HOGO Games**, working part-time alongside my final year of Computer Engineering.

The project started with a practical question: how do we make sure we never miss a trend that's relevant to one of our games? I built the first version (scraping, confidence scoring, Discord notifications) and iterated from there as the team's needs sharpened OBA dashboard integration, on demand refresh, async callback architecture, and finally the RAG layer that lets the AI write content ideas against actual GDD context rather than generic game descriptions.

Every component was built in response to a real team need, discussed first, then implemented independently by me.

## What This System Does
Five components working together: **scraping**, **AI analysis**, **content generation**, **RAG indexing**, and **dashboard integration**.

### Component 1: X Trends Scraper *(multi-country discovery)*

Runs twice daily at **08:00 and 15:00**. Reads the active country list from Google Sheets (configurable currently focused on Turkey 🇹🇷, Japan 🇯🇵, UK 🇬🇧, USA 🇺🇸), converts each ISO-2 country code to its Trends24 URL slug, and fetches the live trending topics page per country.

Each trend is normalized Turkish character variants unified, hashtag symbols stripped, whitespace collapsed and a composite `country::normalizedTrend` key is built to enable reliable deduplication across runs. The pipeline checks this key against a rolling history sheet (Google Sheets) before processing: trends seen in the last 24 hours are skipped. After the run, the history sheet is pruned to keep only recent rows, preventing unbounded growth.

New trends are split per-item and sent through a structured multi-phase research prompt:
1. Multi-source evidence gathering (at least 2 independent sources required)
2. Cross-reference and contradiction flagging
3. Confidence classification: **High** (factually verified), **Medium** (~50% certainty), **Low** (likely false, ~80% chance incorrect)
4. Topic categorization: Sports, Economy, Politics, Entertainment, etc.

 **Model note:** This stage originally ran on **Grok** (X API), which was the natural fit given its real-time access to X data. Following reliability issues over the past two weeks, the analysis layer was migrated to **Azure OpenAI GPT-5.2** (primary) and **Google Gemini Flash** (secondary). The prompt structure and output schema remained unchanged; only the model backend was swapped.

Output is parsed and normalized back into a structured object. A sports/football filter routes those trends separately to prevent the feed from being dominated by match day noise. Results are written to the trend history sheet and sent to Discord one message per country batch, with automatic splitting if the 1800 character Discord limit is approached.

### Component 2: X Trend Tracker: Optimized v2 *(trend-to-game matching & content ideation)*

Runs twice daily at **08:20 and 15:20**  20 minutes after the scraper, giving it fresh data to work with.

Reads the trend history sheet and runs **two parallel LLM matching chains** against the studio's game catalog:

- **Chain A (strategic):**  A thematic matching expert prompt. Scores each trend against each game on a 10 point scale across: thematic fit, target audience overlap, emotional resonance, gameplay to trend bridging, and timing. Returns the top 2 games per trend with justification.

- **Chain B (creative):**  A more playful, voice driven prompt designed to find the natural, "ulan bu cuk oturmuş" connection between trend and game that makes content feel organic rather than forced. Focuses on the moment a user opens X and what they're emotionally experiencing right now.

Both chains use **Azure OpenAI GPT-5.2** as the backbone model, with **Google Gemini Flash** as a secondary model for lighter tasks. Results are merged by game name, enriched with game metadata from a separate Google Sheet, and the final content ideas are sent to Discord formatted and grouped per matched game.


### Component 3: xTrendsOBA *(OBA dashboard integration dual mode)*

Exposes a **POST webhook** (`/x-trends`) that OBA calls to refresh trend data for a given country on demand.

The workflow supports two refresh modes, detected from the request body:

- **Sync mode:**  Processes the trend pipeline and responds with the full snapshot before closing the connection.
- **Async mode (`refreshMode: "async"`):**  Immediately acknowledges the request with `{ accepted: true }` (HTTP 200), runs the full pipeline in the background, then POSTs the completed snapshot to OBA's `snapshotIngestUrl` endpoint with Bearer token auth. This prevents OBA from timing out on slow countries.

The country code is strictly validated against a known slug map (30+ countries supported). After processing, the structured result `{ country, items: [{ name, confidenceLabel, reason, topic }] }` is pushed to OBA's snapshot ingest API. OBA renders this as the live trend table visible in the dashboard.


### Component 4: X Trend Tracker: v3 OBA Callback *(on-demand content generation from dashboard)*

Triggered when a user clicks the **"Fikir"** (Idea) button on any trend row in the OBA dashboard.

OBA sends a POST to the `/x-trends-idea` webhook with: `jobId`, `country`, `trendName`, `callbackUrl`, optional `userIdea` (the user's own thought typed into the panel), `game` (selected from a dropdown of studio titles), and `contentType` (tweet, thread, reel script, etc.).

The workflow:
1. **Validates all required fields** and normalizes game name for vector search
2. **Runs an AI Agent** (Azure OpenAI GPT-5.2) with a tool-calling architecture
3. The agent has access to **`game_pdf_documents`** a vector store tool that retrieves relevant chunks from the game's GDD. If a game is selected, the agent is instructed to call this tool at least once before generating ideas, ensuring content is grounded in actual game mechanics, narrative, and art direction rather than surface level assumptions.
4. The agent generates **3 content variants**, each with title, format, and body. A random engagement hook is appended (e.g. *"Sence bunu oyunda ilk kim dener?"*).
5. Output is parsed through a **Structured Output Parser** into a typed JSON schema: `{ summary, variants: [{ title, format, content }] }`.
6. The result is POSTed back to OBA via the `callbackUrl` with a secret header (`x-oba-x-trends-idea-secret`), alongside `jobId` and `workflowStatus`.
7. OBA receives the callback and renders the variants directly in the idea panel — the user sees their content ideas without ever leaving the dashboard.

The dashboard panel also lets users manually edit the `reason` (trend context) and `confidenceLabel` fields directly in OBA if they believe the AI's assessment is wrong, and save those changes back.

### Component 5: XTrend PDF Index Sync *(GDD RAG ingestion)*

Runs on a **daily schedule at 04:00** (and can be triggered manually).

Lists all PDF files in a designated Google Drive folder (`XTREND_PDF_DRIVE_FOLDER_ID`), downloads them one by one through a batched loop, and indexes them into a **PostgreSQL PGVector** store.

For each PDF:
1. **Game metadata is derived from the filename** brackets and parentheses stripped, descriptor suffixes (GDD, v2, Final, Draft, year tokens) removed, short prefix codes expanded producing normalized fields: `game`, `gameDisplay`, `gameRaw`, `gameNormalized`, `gameSearch`.
2. **Existing chunks for that file are deleted first** matched by `fileId` OR by `(sourceFile + game)` ensuring re uploads cleanly replace stale embeddings without duplicates.
3. The PDF is loaded and split with a **Recursive Character Text Splitter** (chunk size: 1200 tokens, overlap: 200).
4. Each chunk is embedded with **Google Gemini Embedding v2** and inserted into PGVector with all metadata fields attached.

This index is what the AI Agent in Component 4 queries when a user selects a game in OBA.


## Architecture Overview

### Component 1 — X Trends Scraper
<img width="1397" height="657" alt="image" src="https://github.com/user-attachments/assets/c6427e7c-3ad0-430e-a499-509f45d95806" />


### Component 2 — X Trend Tracker: Optimized v2
<img width="1748" height="327" alt="image" src="https://github.com/user-attachments/assets/ba41374e-07cb-4d47-95c8-1b47f36d7582" />


### Component 3 — xTrendsOBA
<img width="1436" height="422" alt="image" src="https://github.com/user-attachments/assets/85b3aca2-272f-4e55-b2a6-9f7e6e4e9e18" />


### Component 4 — X Trend Tracker: v3 OBA Callback
<img width="1080" height="612" alt="image" src="https://github.com/user-attachments/assets/aafdabbd-52b9-45fb-bb8a-7dd99867cea9" />


### Component 5 — XTrend PDF Index Sync
<img width="1211" height="571" alt="image" src="https://github.com/user-attachments/assets/8dc89c3c-ab36-45c5-91fa-959c04f80e0f" />



## OBA Dashboard

The dashboard surfaces inside the studio's internal platform (OBA) as a live, sortable, filterable trend table. Features include:

- Up to **50 trends** per country view
- Filter by **confidence level** (High / Medium / Low / All)
- Filter by **topic** (Sports, Economy, Politics, etc.)
- **Inline editing** of trend reason text and confidence label — for cases where the team believes the AI assessment is wrong
- **"Fikir" button** on each row — opens the idea generation panel with game selector, content type selector, and optional personal idea field
- **Manual refresh** button — calls the xTrendsOBA webhook on demand, triggering a fresh trend pull for the selected country without accessing n8n directly

**Trend table — main view**
<img width="1598" height="902" alt="Ekran görüntüsü 2026-05-18 163832" src="https://github.com/user-attachments/assets/f0051a3b-43f5-4f1c-b063-8cc598bbfbf2" />


**Idea generation panel — expanded on trend row**
<img width="1522" height="611" alt="Ekran görüntüsü 2026-05-18 163957" src="https://github.com/user-attachments/assets/da3b3e66-31a9-4d05-8896-dc14402741b2" />


## Confidence System

Trend confidence is determined by Grok's multi-source analysis and calibrated against observed outcomes:

| Label | Meaning | Observed Accuracy |
|---|---|---|
| **High** | Verified across ≥2 independent sources, no contradictions | Rarely wrong |
| **Medium** | Partially sourced, some ambiguity | ~50% reliable |
| **Low** | Single source, contradictory signals, or unverifiable | ~80% likely false |

Users can override confidence labels directly in OBA if they have context the AI doesn't.

## Key Engineering Decisions

**Async webhook architecture for OBA**
OBA has a request timeout that trend fetching + Grok analysis can exceed. The async mode solves this cleanly: OBA gets an immediate 200 ACK, the pipeline runs fully, then pushes the result back via callback. No polling, no timeout errors, no user-facing delay beyond the actual processing time.

**Dual LLM chains for content matching**
Running two differently prompted chains in parallel (strategic scorer vs. creative voice matcher) and merging by game name gives the team both a defensible rationale for why a trend fits a game *and* the raw creative spark needed to actually write content. Neither alone is sufficient.

**RAG grounded in actual GDDs, not game descriptions**
Game descriptions on store pages are marketing copy. GDDs contain mechanics, loop structure, narrative beats, art direction, and player psychology. Grounding content ideas in GDD chunks produces ideas that reference things the game actually does not what the store page says it does. The agent is explicitly instructed to query `game_pdf_documents` at least once when a game is selected, and to use only retrieved content rather than hallucinating game details.

**Deduplication at the trend key level**
Using `country::normalizedTrend` as the dedup key with Turkish character normalization applied means the same trend won't be reprocessed within 24 hours regardless of minor casing or punctuation differences between scrape runs. The history sheet is pruned per run to stay bounded.

**Filename-derived game metadata for GDD indexing**
GDD filenames in the wild contain version numbers, descriptor suffixes, bracket annotations, and year tokens. Rather than requiring clean filenames, the indexer strips all of this programmatically and derives a normalized game name that can be matched reliably against what OBA sends as the `game` field. The matching is fuzzy enough to handle naming drift but specific enough to filter wrong-game chunks.

**Sports/football filter as a first-class concern**
Sports trending topics on X (especially football match events) are extremely high volume and almost never relevant for content strategy outside sports games. Routing these through a separate branch rather than dropping them outright keeps them available if needed but prevents them from polluting the main content feed.


## Tech Stack

| Layer | Tool |
|---|---|
| Orchestration | n8n (self-hosted) |
| Trend source | Trends24 (HTML scraping via HTTP Request) |
| Trend analysis | Grok (X API) |
| Content generation | Azure OpenAI GPT-5.2 (primary), Google Gemini Flash (secondary) |
| RAG / Vector search | PostgreSQL + pgvector |
| GDD embedding | Google Gemini Embedding v2 |
| GDD storage | Google Drive (PDF) |
| Config & history | Google Sheets |
| Dashboard | OBA (internal studio platform) |
| Notifications | Discord webhook |
| Language | JavaScript (all custom nodes) |
| Timezone | Europe/Istanbul |


## Evolution

| Phase | What was added |
|---|---|
| **Phase 1** | Scraper built: Trends24 scraping, Grok analysis, confidence scoring, Discord notifications |
| **Phase 2** | Rolling trend history, deduplication via normalized trend key, country list moved to Google Sheets config |
| **Phase 3** | OBA dashboard integration, sync/async webhook modes, inline confidence and reason editing |
| **Phase 4** | Optimized Tracker v2: dual LLM matching chains, game enrichment from Sheets, Discord content ideas |
| **Phase 5** | OBA Callback v3: on-demand idea generation from dashboard, AI Agent with RAG tool, GDD PDF indexer |

Each phase added new capability without replacing what already worked.


## Repository Notes

> Source code and credentials are proprietary to HOGO Games.  
> This repository contains architecture documentation only.

*Built and maintained during my role as **AI Constructor Lead** at **HOGO Games**.*
