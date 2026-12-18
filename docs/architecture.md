# Architecture

This document describes the main workflow node by node, the data that flows between the sections, and the design decisions behind them. For setup see the [README](../README.md).

## Overview

Two n8n workflows:

- **Prozorro Tender Radar** (`workflow/prozorro-tender-radar.json`): the pipeline, 33 functional nodes in five sections plus sticky notes.
- **Tender Radar Error Handler** (`workflow/error-handler.json`): `Error Trigger` → Telegram message with the workflow name, the last executed node, the error message and a link to the execution. It is set as the main workflow's error workflow and fires only when a run crashes as a whole. Per-item failures are handled inside the main workflow (section 5).

Storage is one Google Sheet with four tabs:

| Tab | Purpose |
|---|---|
| `Profile` | Company profile and business settings, `key` / `value` rows |
| `State` | `feedOffset`: the Prozorro feed cursor saved after each run |
| `Tenders` | One row per processed tender (24 columns, see `samples/tenders-header.csv`); also the dedupe index |
| `Errors` | One row per failed item: `timestamp`, `workflow`, `node`, `tenderId`, `message` |

## 1. Ingest

| Node | What it does |
|---|---|
| `Schedule Trigger` / manual trigger | Every 2 hours, timezone Europe/Kyiv |
| `Set Config` | Technical settings: sheet ID, chat ID, model IDs, feed page size, first-run lookback, `ignoreCursor` |
| `Read Profile`, `Read State`, `Read Known Tenders` | Load the profile, the cursor and the IDs already processed |
| `Fetch Tender Feed` | Code node. Pages through `/api/2.5/tenders` from the saved offset (or from `now - firstRunLookbackHours`), requests only a few fields via `opt_fields`, keeps only tenders in `active.tendering` in the profile regions with enough days to the deadline, using feed fields only. Returns candidates and the new offset |
| `Save Feed Cursor` | Writes the new offset to `State` before any expensive step, so a later failure never causes a re-read of the same feed window |
| `Select New Candidates` | Drops IDs already present in `Tenders` |

## 2. Score

| Node | What it does |
|---|---|
| `Fetch Tender Details` | `GET /api/2.5/tenders/{id}` for each survivor. Error output goes to section 5 |
| `Prefilter Tenders` | Rules on the details: CPV prefix or keyword match required, no exclusion keyword, budget in range. Trims the tender to the fields the model needs |
| `Build Classify Request` | Builds the Messages API body: profile in the system prompt, tender JSON as the user message, `thinking` disabled, `effort: low`, structured output schema `{relevant, score, reason}` |
| `Classify Relevance` | HTTP Request to `api.anthropic.com/v1/messages` with the Header Auth credential |
| `Parse Classification` | Picks the content block with `type === 'text'`, parses JSON in try/catch, writes `parseError` instead of throwing |
| `Rank And Select` | Sorts by score, marks the top `maxAnalysesPerRun` at or above `scoreThreshold` for analysis; other relevant ones get status `deferred`, the rest `new` |
| `Needs Deep Analysis` | If node: true → section 3, false → `Append Scored Row` |

## 3. Documents

| Node | What it does |
|---|---|
| `Select Documents` | Up to 4 documents per tender in PDF, DOC, DOCX, RTF or ODT, prioritized by type and title (tender documentation, technical specification, draft contract); everything else (signatures, images, archives) is skipped and counted in `docsSkipped` |
| `Has Document` | Skips the download chain when a tender has no usable documents |
| `Download Document` | Downloads the file as binary |
| `Build Upload Body` | Builds a multipart body that asks Drive to convert the file to a Google Doc |
| `Upload And Convert` | `POST` to the Drive upload API with the custom OAuth credential (`drive.file` scope) |
| `Export Text` | Exports the Google Doc as `text/markdown`, which keeps tables |
| `Delete Temp File` | Runs on both success and error of `Export Text`, so no temporary file is left in Drive |
| `Group Documents` | Collects texts back into one item per tender, cleans whitespace, caps each document at 80,000 and each tender at 150,000 characters, sets a `truncated` flag |

## 4. Analyze and alert

| Node | What it does |
|---|---|
| `Build Analysis Request` | Profile in the system prompt; tender data (including Prozorro qualification criteria) and documents in the user message. Adaptive thinking, `effort: high`, `max_tokens: 16000`, structured output schema (summary, requirements, risks, verdict, fitScore, nextSteps), server-side model fallbacks |
| `Analyze Documentation` | HTTP Request to the Messages API |
| `Parse Analysis` | Same safe parsing as for classification. Also receives the error output of `Analyze Documentation`, so a failed analysis is stored with status `error` and is not paid for again on the next run |
| `Append Analyzed Row` | Writes the full analysis to `Tenders` (requirements as ✅ / ❌ / ❓ lines) |
| `Build Digest` | Short HTML message (about 500 characters): verdict, fit score, title, buyer, budget, deadline, main risk, links to Prozorro and the sheet |
| `Send Telegram Alert` | One message per analyzed tender |

## 5. Error branch

The error outputs of `Fetch Tender Details`, `Classify Relevance`, `Download Document`, `Upload And Convert`, `Export Text` and `Analyze Documentation` all go to one `Format Error` Code node. It uses `$prevNode.name` to tell which node failed and `itemMatching` to recover the tender ID, then `Append Error` writes the row (set to continue on its own error, so logging never breaks the run).

## Design decisions

- **Funnel by cost.** Region and deadline are checked on feed data, details are fetched only for new candidates, rules run before any model call, Haiku runs only on prefiltered tenders, Sonnet only on the top few per run.
- **Two models.** Haiku for high-volume scoring with a short structured answer, Sonnet for long Ukrainian legal and technical text whose conclusions a person acts on.
- **Markdown instead of PDF input.** Converting through Google Drive is free, keeps tables, and makes the analysis input several times smaller than sending PDFs as documents.
- **Own Google OAuth client.** n8n Cloud's managed Google credential is not available in the HTTP Request node, which is needed for the Drive convert and export calls. The `drive.file` scope limits access to files the workflow itself creates.
- **Short alert, full data in the sheet.** Telegram shows only what is needed to decide whether to open the tender; the sheet keeps everything for filtering and review.
- **Cursor saved early.** Losing a run's work is cheaper than re-reading and re-paying for the same tenders.
- **Prompts in the repo.** `prompts/` holds the source text of both system prompts; the Code nodes embed the same text.

## Known limitations

- Scanned PDFs without a text layer were not verified; Drive conversion may return little or no text for them.
- Haiku scores some borderline tenders above the threshold that Sonnet later rates `partial` or `no_fit`. The scoring prompt will be recalibrated once more scored tenders are collected.
- Large execution data on n8n Cloud makes partial runs from a single node unreliable; test with full runs.
