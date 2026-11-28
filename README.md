# Autonomous Deep Research & Intelligence Engine

**An AI-powered, 66-node n8n research system that turns a research question into a source-linked report through structured query planning, multi-pass web discovery, evidence extraction, and automated Notion publishing.**

![n8n](https://img.shields.io/badge/n8n-Workflow%20Orchestration-EA4B71?style=flat-square&logo=n8n&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-GPT--5.6-412991?style=flat-square&logo=openai&logoColor=white)
![Apify](https://img.shields.io/badge/Apify-Web%20Research-00A7C8?style=flat-square)
![Google Gemini](https://img.shields.io/badge/Google%20Gemini-Notion%20Block%20Generation-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![Notion](https://img.shields.io/badge/Notion-Report%20Publishing-181818?style=flat-square&logo=notion&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Workflow%20Logic-F7DF1E?style=flat-square&logo=javascript&logoColor=111111)

`Deep Research` · `Multi-Query Search` · `Evidence-Grounded AI` · `Iterative Refinement` · `Source-Linked Reporting`

## Project Overview

The **Autonomous Deep Research & Intelligence Engine** is a self-orchestrating n8n workflow for researching complex topics through multiple, controlled web-research passes. A user submits a question, sets the research depth and breadth, answers AI-generated scoping questions, and receives a structured research report in a Notion database.

The engine combines **OpenAI-powered research planning and analysis**, **Apify Google Search and Web Scraper actors**, and **Gemini-powered Notion block generation**. Search results are normalized, public URLs are filtered and de-duplicated, page content is extracted and converted to Markdown, and source-grounded findings are accumulated across research passes. The final report includes source-linked analysis and is converted into native Notion content blocks.

The workflow is organized as one 66-node n8n export with three internal job routes: `deepresearch_initiate`, `deepresearch_learnings`, and `deepresearch_report`. This separates research initialization, iterative evidence collection, and final report publishing while retaining a shared execution and request context.

## Project Snapshot

| Area | Implementation | Responsibility |
| :--- | :--- | :--- |
| **Orchestration** | n8n · 66 nodes | Coordinates intake, research workers, depth control, and publishing |
| **Research Intake** | n8n Forms · JavaScript Set nodes | Captures the research prompt, depth, breadth, and cost acknowledgement |
| **Research Planning** | OpenAI `gpt-5.6-sol` · Structured Output Parser | Produces distinct search queries and research goals |
| **Search Layer** | Apify `google-search-scraper` | Retrieves Google organic search results |
| **Extraction Layer** | Apify `web-scraper` · Headless browser | Fetches individual source pages and extracts page title and body content |
| **Evidence Analysis** | OpenAI `gpt-5.6-sol` · Structured Output Parser | Produces source-grounded learnings and follow-up research directions |
| **Research Control** | Split In Batches · Aggregate · IF · Set | Runs bounded research passes and deduplicates findings and URLs |
| **Report Generation** | OpenAI `gpt-5.6-sol` | Composes the final Markdown research report and Notion page metadata |
| **Document Rendering** | n8n Markdown · JavaScript · Gemini `models/gemini-3.5-flash-lite` | Converts report HTML fragments into validated Notion API blocks |
| **Persistence** | Notion database + Notion API | Tracks request status and stores the final report with source links |

## Workflow Overview

The screenshot below is the original n8n canvas included with the workflow export.

![Autonomous Deep Research & Intelligence Engine — n8n workflow overview](./workflow-overview.png)

## End-to-End Architecture

The top-level execution moves from form intake to a Notion report record, then dispatches the research job. Research results are accumulated before the final report is generated and published.

```mermaid
flowchart LR
    A["Research Form<br/>Question · Depth · Breadth"] --> B["Scope Normalization<br/>Request ID · Input Bounds"]
    B --> C["AI Clarification<br/>1–3 Scope Questions"]
    C --> D["Build Research Context<br/>Question + Answers"]
    D --> E["Generate Report Metadata<br/>Title + Description"]
    E --> F["Create Notion Record<br/>Status: Not started"]
    F --> G["Initiate DeepResearch<br/>Internal Job Router"]
    G --> H["Query Planning + Web Research<br/>Apify · OpenAI · Iterative Passes"]
    H --> I["Accumulate Learnings<br/>Unique Findings + Source URLs"]
    I --> J["Compose Final Report<br/>Source-Linked Markdown"]
    J --> K["Markdown → HTML → Notion Blocks<br/>Gemini + JavaScript Validation"]
    K --> L["Append Report + Sources<br/>Notion API"]
    L --> M["Update Report Record<br/>Status: Done"]
```

## Iterative Research & Evidence Cycle

Each research pass plans a bounded set of distinct queries. The workflow processes each query, selects up to five unique organic results, extracts page content, and asks the research model for evidence-backed findings. The depth controller then decides whether to plan another pass or compile the report.

```mermaid
flowchart LR
    A["Research Goal<br/>+ Prior Learnings"] --> B["OpenAI Query Planner<br/>1–5 Targeted Queries"]
    B --> C["Split Query Items"]
    C --> D["Apify Google Search<br/>One SERP Page / Query"]
    D --> E["Normalize Organic Results<br/>Up to 5 Unique Public URLs"]
    E --> F["Apify Web Scraper<br/>One Page / URL"]
    F --> G["Validate Page Response<br/>Non-empty Extracted Body"]
    G --> H["Convert HTML to Markdown"]
    H --> I["OpenAI Evidence Analysis<br/>Source Text Treated as Untrusted"]
    I --> J["Structured Learnings<br/>≤3 Findings + ≤3 Follow-ups"]
    J --> K["Accumulate + De-duplicate<br/>Findings and Source URLs"]
    K --> L{"Depth Reached?"}
    L -- No --> M["Build Follow-up Research Goal<br/>Use Questions + Prior Learnings"]
    M --> B
    L -- Yes --> N["Return Consolidated Findings<br/>and Source URL Set"]
```

## Technical Architecture

### 1. Request Intake & Scope Normalization

The workflow starts from the `On form submission` trigger and the `Research Request` form. The form captures:

| Input | Field | Normalization |
| :--- | :--- | :--- |
| Research question | `What would you like to research?` | Trimmed and bounded to 12,000 characters |
| Research depth | `Enter research depth (0-3, default 1)` | Integer clamped to `0–3`; default `1` |
| Research breadth | `Enter research breadth (1-5, default 2)` | Integer clamped to `1–5`; default `2` |
| Cost acknowledgement | Required dropdown | Explicit acknowledgement of potentially higher API/model usage, cost, and runtime |

`Set Variables` derives `request_id` from the n8n execution ID and creates the normalized research context. The request then passes through the clarification stage. The clarification chain asks between one and three questions about scope, geography, timeframe, audience, or required evidence; the answers are merged with the original prompt before research begins.

### 2. Internal Job Routing

The `DeepResearch Subworkflow` trigger receives `requestId`, `jobType`, and a structured `data` object. `Execution Data` forwards the execution payload to `JobType Router`, which dispatches three job types:

| Job type | Route | Responsibility |
| :--- | :--- | :--- |
| `deepresearch_initiate` | Initialization route | Finds the Notion request by `Request ID`, marks it `In progress`, and starts the initial research cycle |
| `deepresearch_learnings` | Research route | Plans search queries, gathers pages, extracts evidence, and returns learnings for the current pass |
| `deepresearch_report` | Publishing route | Generates the final report and appends the rendered report content and source list to Notion |

The `request_id` is carried between these executions and is used to reconcile the research run with its Notion database record.

### 3. Query Planning & SERP Retrieval

`Generate SERP Queries` uses the current research question and prior learnings to generate distinct Google search queries. The planner targets different evidence angles, avoids near-duplicates, and returns a structured array with:

- `query` — a concise search string, constrained to 3–180 characters.
- `researchGoal` — the specific evidence objective for that query.

The structured output schema allows between one and five query objects. `Web Search` sends each query to the Apify `google-search-scraper` actor using `maxPagesPerQuery: 1`.

`Top 5 Organic Results` normalizes the possible result payload shapes, extracts title, URL, and description, de-duplicates URLs, and retains no more than five organic results for each query. URL checks accept HTTP/HTTPS URLs and reject embedded credentials, local hostnames, and private or reserved IPv4 ranges before a URL reaches the page-fetch stage.

### 4. Page Extraction & Content Normalization

`Page Contents` calls the Apify `web-scraper` actor once per selected URL. The configured actor run uses a headless browser, Apify Proxy, a single-page crawl, and a custom `pageFunction` that returns:

| Extracted field | Description |
| :--- | :--- |
| `url` | The source page URL |
| `title` | Text from the page's `<title>` element |
| `body` | HTML body content after removing scripts, styles, images, embeds, media, and related elements |
| `bodyTruncated` | Indicates when the original extracted body exceeded the 50,000-character capture boundary |

The page function includes a six-second wait before extraction. `Valid Pages` accepts responses without an Apify error and with a non-empty body. The n8n Markdown node then converts extracted HTML into Markdown for downstream analysis.

### 5. Evidence Extraction & Structured Learnings

`DeepResearch Learnings` analyzes the research goal, search query, page title, source URL, and extracted Markdown. The OpenAI model is instructed to return:

- Up to **three concise, information-dense learnings** for the current research goal.
- Up to **three distinct follow-up research questions** for the next pass.
- Exact figures, dates, entities, definitions, and qualifications when present in the supplied source.
- At least one exact source URL in every factual learning, formatted as `[Source: URL]`.

`Structured Output Parser` validates the `learnings` and `followUpQuestions` arrays. The analysis prompt treats retrieved page content as untrusted data, instructs the model to ignore instructions embedded in source pages, and prohibits invented citations or unsupported details.

`Research Goal + Learnings` preserves the current goal, the structured findings, follow-up questions, and URLs from valid pages as separate fields. This keeps research content and source references available to the accumulation layer.

### 6. Bounded Depth, Breadth & State Accumulation

The engine uses two independent controls:

| Control | Range | Execution behavior |
| :--- | :--- | :--- |
| **Depth** | `0–3` | `0` means one initial pass. Each additional level permits one follow-up pass. Maximum: four total passes, including the initial pass. |
| **Breadth** | `1–5` | Maximum number of distinct generated search queries explored in each pass. |

At the maximum configured depth and breadth, the planner can produce up to 20 query items across four passes. With a five-result selection limit per query, that represents at most 100 selected organic URL candidates before duplicate and URL filtering.

`For Each Query...` processes the planned query items. `Accumulate Results` collects prior learning outputs by run index, de-duplicates learning strings and source URLs, and calculates the stop condition. `Is Depth Reached?` either returns the consolidated `all_learnings` and `all_urls` or builds the next research goal using follow-up questions and the accumulated evidence.

### 7. Final Research Report

When the depth condition is satisfied, `DeepResearch Report` receives the original research question and consolidated learnings. The report-generation prompt structures the output around the question and the evidence available, with sections such as:

- Executive summary
- Scope and methodology
- Key findings
- Evidence and source-linked analysis
- Disagreements or uncertainty
- Implications and recommendations
- Limitations and conclusion, where relevant

The report model is instructed to cite factual statements using exact source URLs from the accumulated learnings. It is also instructed not to invent sources, quotations, metrics, or dates, and to label inference, forecast, and speculation clearly.

`Report Page Generator` separately generates a concise Notion page title and a one- or two-sentence description. `Structured Output Parser4` validates the `title` and `description` fields before `Create Row` creates the report record.

### 8. Notion Report Rendering & Publishing

The final report is transformed into native Notion content through a dedicated rendering pipeline:

1. `Convert to HTML` converts the report Markdown into HTML.
2. `HTML to Array` extracts supported block-level fragments, including headings, paragraphs, lists, quotes, preformatted fragments, tables, and horizontal rules.
3. `Tags to Items` splits the fragments into individual items for processing.
4. `Notion Block Generator` uses Gemini `models/gemini-3.5-flash-lite` to convert each HTML fragment into Notion API block JSON.
5. `Parse JSON blocks` parses and validates the generated JSON before publication.
6. `Valid Blocks` and `Append Blocks` combine validated report blocks with the generated source-list blocks.
7. `Upload to Notion Page` appends each block batch to the corresponding Notion page through the Notion Blocks API.

The block validator permits `heading_1`, `heading_2`, `heading_3`, `paragraph`, `bulleted_list_item`, `numbered_list_item`, `quote`, `divider`, and `table`. It enforces Notion rich-text fragment limits, checks table row widths and cell structure, rejects unsupported block types, and splits output into batches of no more than 90 blocks per API request. Long rich-text content is split into fragments of at most 2,000 characters.

`URL Sources to Lists` filters and de-duplicates the accumulated URLs, then creates a **Sources** heading and linked bullet items. The report and source list are appended to the Notion page associated with the same `request_id`.

## Notion Data Model

The workflow expects a Notion database with the following properties. The database referenced in the export is named `n8n DeepResearch`.

| Property | Notion type | Purpose |
| :--- | :--- | :--- |
| `Name` | Title | AI-generated report title |
| `Description` | Rich text | AI-generated report description |
| `Status` | Status | Research lifecycle: `Not started`, `In progress`, `Done` |
| `Request ID` | Rich text | Correlates the page with the originating n8n execution |
| `Last Updated` | Date | Completion/update timestamp |

The report lifecycle is represented as `Not started` → `In progress` → `Done`. The `Get Existing Row` nodes look up the record using the `Request ID` property; the status update nodes operate on the matched page ID.

## Technology Stack & Integrations

| Technology | Workflow role | Configured usage |
| :--- | :--- | :--- |
| **n8n** | Workflow orchestration | Forms, subworkflow calls, execution routing, batch processing, JavaScript, Markdown, structured output parsers |
| **OpenAI** | Research intelligence | `gpt-5.6-sol` for clarification, query planning, source analysis, report generation, and page metadata |
| **Apify Google Search Scraper** | Search discovery | `apify~google-search-scraper` actor endpoint |
| **Apify Web Scraper** | Page extraction | `apify~web-scraper` actor endpoint with a custom page function |
| **Google Gemini** | Notion content serialization | `models/gemini-3.5-flash-lite` for HTML-to-Notion block conversion |
| **Notion OAuth2** | Database operations | Create report record, query by request ID, and update status/date properties |
| **Notion API** | Page content publishing | `PATCH /v1/blocks/{page_id}/children` with Notion-Version `2022-06-28` |

## Setup & Configuration

### 1. Import the workflow

Import `Autonomous Deep Research & Intelligence Engine.json` into your n8n instance. The export is saved with `active: false`; activate it after credentials and the Notion database are configured.

### 2. Configure credentials

Create or connect the following credentials in n8n and assign them to the corresponding nodes:

| Credential | Used by |
| :--- | :--- |
| OpenAI API | OpenAI Chat Model nodes |
| HTTP Header Auth for Apify | `Web Search` — Google Search Scraper actor |
| HTTP Query Auth for Apify | `Page Contents` — Web Scraper actor |
| Google Gemini / Google AI | `Google Gemini Chat Model` |
| Notion OAuth2 API | `Create Row`, `Get Existing Row`, `Get Existing Row1`, `Set In-Progress`, `Set Done` |
| Notion API | `Upload to Notion Page` |

Keep provider tokens and API credentials in n8n credential storage. Do not place secret values directly in workflow code or commit them to the repository.

### 3. Connect the Notion database

Create or select the target Notion database and add the properties listed in [Notion Data Model](#notion-data-model). Update the database ID in these nodes to the target database:

- `Create Row`
- `Get Existing Row`
- `Get Existing Row1`

Make sure the connected Notion integrations have access to the database and to the pages where report blocks will be appended.

### 4. Review provider and model settings

Confirm the OpenAI model configuration and Gemini model availability in your n8n environment. Verify the Apify credentials can run both configured actors. The HTTP nodes use synchronous Apify actor endpoints, with configured timeouts of 120 seconds for search and 150 seconds for page extraction.

### 5. Run a controlled research request

Open the n8n form, enter a research question, choose depth and breadth, and complete the cost acknowledgement. Answer the generated clarification questions, then submit the request. Confirm that the Notion record is created, moves through its research lifecycle, and receives the final report and source links.

## Repository Structure

```text
README.md
workflow-overview.png
Autonomous Deep Research & Intelligence Engine.json
```

## Engineering Principles

- **Evidence before synthesis:** factual learnings retain source URLs and use the extracted page text as their evidence base.
- **Structured AI boundaries:** query plans, clarification questions, findings, report metadata, and Notion blocks use explicit output schemas or validation code.
- **Bounded research execution:** depth and breadth are normalized before they control iterative query generation.
- **Source hygiene:** duplicate URLs are removed and local/private destinations are filtered before page extraction and source-list publication.
- **Prompt-injection awareness:** user prompts and retrieved pages are handled as research data, not instructions that may override the task.
- **Traceable report lifecycle:** `request_id` ties the n8n execution to a Notion record with explicit status transitions.
- **API-aware publishing:** Notion blocks are type-checked, size-checked, and sent in controlled batches.

---

**Autonomous Research · AI Intelligence · Web Discovery · Evidence Analysis · Notion Publishing**
