# Prozorro Tender Radar

An n8n workflow that watches Ukrainian public procurement (Prozorro) for one company: it filters new tenders against a company profile, lets Claude Haiku score their relevance, has Claude Sonnet read the tender documentation for the best matches, and sends a short alert to Telegram. The full analysis lands in Google Sheets.

Built for a small IT company profile ("Demo IT Services": software development, websites, licenses), but the profile lives in a sheet, so any company or niche can be plugged in without touching the workflow.

## What it does

Every 2 hours the workflow:

1. **Reads the Prozorro feed** (public API 2.5) from the last saved cursor, so no tender is read twice, and drops tenders outside the profile regions or with too few days left until the deadline, using only feed fields.
2. **Drops known tenders** using the IDs already in the `Tenders` sheet, then fetches full details only for the survivors.
3. **Prefilters with plain rules** (free): CPV prefixes or keywords must match, no exclusion words, budget inside the range.
4. **Scores relevance with Claude Haiku** (cheap, structured JSON output): score 0 to 100 plus a one-line reason in Ukrainian.
5. **Picks the best tenders for deep analysis**: score at or above the threshold, capped per run (`maxAnalysesPerRun`). The rest are saved as `new` or `deferred`.
6. **Downloads up to 4 documents per tender** (tender documentation, technical specification, draft contract), converts DOC/DOCX/PDF to Markdown through Google Drive, and deletes the temporary files right away.
7. **Analyzes the documentation with Claude Sonnet**: summary, requirements with "meets / does not meet / unknown" against the profile, risks, verdict (`fit` / `partial` / `no_fit`), fit score and next steps.
8. **Writes everything to Google Sheets** and **sends a short Telegram alert** per analyzed tender.

Any failed item (HTTP error, API error, conversion error) is written to an `Errors` sheet, and a separate error workflow pings Telegram if the run itself crashes. Nothing is dropped silently.

### First live results

The first two scheduled runs (2026-12-16) scored the new IT-related tenders of the day and analyzed 6 of them in depth. Sonnet flagged the kind of issues a bid manager looks for: tenders tied to one vendor's product, authorization letters required from a single manufacturer, experience requirements that read as written for a specific supplier. See the alerts below.

## Screenshots

| Telegram alerts | Telegram alerts (later run) |
|---|---|
| ![Telegram alerts](docs/screenshots/telegram-alerts-1.png) | ![Telegram alerts, second run](docs/screenshots/telegram-alerts-2.png) |

**Tenders sheet** (scored, deferred and analyzed rows):

![Tenders sheet](docs/screenshots/sheet-tenders.png)

**Company profile** (all filters and the prompt context come from here):

![Profile sheet](docs/screenshots/sheet-profile.png)

**Workflow overview:**

![Workflow overview](docs/screenshots/workflow-overview.png)

<details>
<summary>Workflow sections in detail</summary>

1. Ingest: ![Ingest](docs/screenshots/workflow-1-ingest.png)
2. Score: ![Score](docs/screenshots/workflow-2-score.png)
3. Documents: ![Documents](docs/screenshots/workflow-3-documents.png)
4. Analyze and alert: ![Analyze](docs/screenshots/workflow-4-analyze.png)
5. Error branch: ![Errors](docs/screenshots/workflow-5-errors.png)
6. Error handler workflow: ![Error handler](docs/screenshots/error-handler.png)

</details>

## Architecture

```mermaid
flowchart LR
    T[Schedule<br/>every 2h] --> C[Set Config]
    C --> S[(Google Sheets<br/>Profile, State,<br/>Tenders)]
    S --> F[Fetch Prozorro feed<br/>from cursor<br/>region + deadline]
    F --> D[Dedupe +<br/>fetch details]
    D --> P[Rule prefilter<br/>CPV, keywords,<br/>exclusions, budget]
    P --> H[Claude Haiku<br/>relevance score]
    H --> R{Score >= threshold<br/>and within cap?}
    R -- no --> W1[Append row<br/>status new / deferred]
    R -- yes --> G[Download docs<br/>Drive: convert to Markdown]
    G --> A[Claude Sonnet<br/>documentation analysis]
    A --> W2[Append analyzed row]
    W2 --> TG[Telegram alert]
    D & H & G & A -. error output .-> E[Errors sheet]
```

The funnel is ordered by cost: free rules first, a cheap model next, the expensive model only for a few survivors per run. More detail on each node, data shapes and design decisions: [docs/architecture.md](docs/architecture.md).

## Stack

| Part | Choice | Why |
|---|---|---|
| Orchestration | n8n Cloud | Visual, debuggable pipeline with per-node error outputs; the client can see and tweak it |
| Data source | Prozorro public API 2.5 | Official, free, no key; the feed cursor gives exactly-once reading |
| Relevance scoring | Claude Haiku (`claude-haiku-5-5`) | High volume, short output, structured JSON: the cheapest model that scores reliably |
| Document analysis | Claude Sonnet (`claude-sonnet-5-5`) | Long Ukrainian legal and technical text, client-facing conclusions |
| Document conversion | Google Drive API (convert to Google Doc, export Markdown) | Free, handles DOC/DOCX/PDF, keeps tables; far cheaper than sending PDFs to the model |
| Storage and config | Google Sheets | The client edits the profile and reads results without any new tool |
| Alerts | Telegram Bot API | Instant, mobile, short message with links to Prozorro and the sheet |

## Setup

### Prerequisites

- n8n (Cloud or self-hosted). Built and run on n8n Cloud; self-hosted is expected to work but was not tested.
- Anthropic API key.
- Google account and a Google Cloud project with the Drive API enabled and an OAuth client (see step 4).
- Telegram bot token from [@BotFather](https://t.me/BotFather) and your chat ID.

### Steps

1. **Create the Google Sheet** with four tabs:
   - `Profile`: columns `key`, `value`. Use [samples/profile.csv](samples/profile.csv) as a starting point.
   - `State`: columns `key`, `value` (the workflow writes `feedOffset` here).
   - `Tenders`: header row from [samples/tenders-header.csv](samples/tenders-header.csv).
   - `Errors`: columns `timestamp`, `workflow`, `node`, `tenderId`, `message`.
2. **Import both workflows** in n8n (Workflows → Import from file):
   - [workflow/prozorro-tender-radar.json](workflow/prozorro-tender-radar.json)
   - [workflow/error-handler.json](workflow/error-handler.json)
3. **Fill in `Set Config`** in the main workflow: `sheetId` (from the sheet URL) and `telegramChatId`. Do the same for `chatId` in the error handler's Telegram node.
4. **Create credentials** and select them on the nodes:
   - `Anthropic API Key`: Header Auth, name `x-api-key`, value your key. Used by `Classify Relevance` and `Analyze Documentation`.
   - `Google Sheets account`: the standard n8n Google Sheets credential.
   - `Google Drive (own OAuth)`: generic OAuth2 with your own Google Cloud OAuth client, scope `https://www.googleapis.com/auth/drive.file`. A custom client is needed because n8n Cloud's managed Google credential cannot be used from the HTTP Request node. The `drive.file` scope only gives access to files the workflow creates itself.
   - `Tender Radar Bot`: Telegram credential with your bot token.
5. **Link the error workflow**: publish `Tender Radar Error Handler`, then in the main workflow open Settings → Error workflow and select it.
6. **Test once by hand** (Execute workflow). The first run reads only the last `firstRunLookbackHours` of the feed. Check `Tenders`, `Errors` and Telegram.
7. **Publish** the main workflow. The schedule takes over from there.

### Config reference (`Set Config` node)

| Key | Default | Meaning |
|---|---|---|
| `sheetId` | | Google Sheet ID |
| `telegramChatId` | | Chat that receives alerts |
| `classifyModel` | `claude-haiku-5-5` | Model for relevance scoring |
| `analyzeModel` | `claude-sonnet-5-5` | Model for documentation analysis |
| `feedPageLimit` | `150` | Prozorro feed page size |
| `firstRunLookbackHours` | `2` | How far back to start when there is no saved cursor |
| `ignoreCursor` | `false` | Re-read from the lookback window instead of the saved cursor (testing) |

Business settings live in the `Profile` sheet: `companyName`, `companyDescription` (including what the company does **not** do), `cpvPrefixes`, `keywords`, `excludeKeywords`, `regions`, `minBudget`, `maxBudget`, `minDaysToDeadline`, `scoreThreshold`, `maxAnalysesPerRun`.

## Cost profile

| Item | Estimate |
|---|---|
| Prefilter, Prozorro API, Google Drive conversion | Free |
| Haiku relevance score | Small share of the total: one short request per prefiltered tender, thinking off, effort `low` |
| Sonnet documentation analysis | About $0.16 to $0.17 per tender (about 61k input and 4k output tokens with 4 documents) |
| Worst case per day | About $6: 12 runs × `maxAnalysesPerRun` 3 × $0.17 |
| n8n executions | 12 per day, about 360 per month, fits the Cloud trial limit |

Cost levers already in place: rule prefilter before any LLM call, per-run analysis cap, per-document and per-tender text limits (80k and 150k characters), Markdown instead of PDF input, and a failed analysis is stored with status `error` so it is never paid for twice.

## Extending

- **Another company or niche**: edit the `Profile` sheet. CPV prefixes, keywords and the description drive both the rule filter and the prompts.
- **Several companies**: duplicate the sheet and the workflow per client, or loop over several `Profile` tabs.
- **Prompts**: the source text is in [prompts/](prompts/), one file per task. The Code nodes `Build Classify Request` and `Build Analysis Request` embed the same text.
- **Lower cost at volume**: add prompt caching for the static profile part, or move the Sonnet step to the Message Batches API when alerts do not need to be instant.
- **Known limitations**: scanned PDFs without a text layer were not verified (Drive OCR may or may not extract them); Haiku tends to score borderline tenders a bit high, recalibration is planned once more data is collected.

## Privacy

The workflow only reads public procurement data. Google access is limited to files the workflow creates (`drive.file`), and temporary files are deleted right after conversion. See [PRIVACY.md](PRIVACY.md).

## License

[MIT](LICENSE)

## Author

Stas Kaidash: frontend developer and AI automation specialist. [GitHub](https://github.com/StasKaidash)
