# ITJobs.pt Jobs Scraper

Extract structured data from [ITJobs.pt](https://ITJobs.pt) — ITJobs.pt — Portugal's leading tech job board for developers, analysts, and architects. Returns job titles, salaries, and company contacts with work model filtering and incremental tracking.

**[ITJobs.pt Jobs Scraper on Apify →](https://apify.com/blackfalcondata/itjobs-scraper?fpr=1h3gvi)**

---

## Key features

**Search with filters** — Search by keyword and location. Filter by work model, and more.

**Incremental mode** — Only get new or changed listings since your last run. Content hash per listing — no duplicates, no re-processing.

**Change classification** — Track unchanged, expired, cross-run repost detection across runs. Build audit trails of how listings evolve over time.

**Compact output** — Emit core fields only (AI-agent / MCP-friendly). Keeps response size small for LLM workflows.

**Description truncation** — Cap description length per listing to control output size and cost.

**Result cap** — Stop after N listings. Set to 0 for the full catalog.

**Export anywhere** — Download as JSON, CSV, or Excel. Stream via Apify API, webhooks, or integrations with Make, Zapier, Airbyte, Keboola.

**Structured data** — Every listing returns the same schema with consistent field naming. All fields always present — `null` when unavailable, never omitted.

---

## Use cases

**Data pipeline automation**
Integrate with your ETL pipeline to collect structured listings from ITJobs.pt on a schedule. Export to CSV, JSON, or directly to your database. Use compact mode to control output size.

**Market research**
Monitor listings, track trends, and analyze market dynamics with structured, deduplicated data from ITJobs.pt.

**Change monitoring**
Run daily or hourly in incremental mode to capture only new, updated, or expired listings. Perfect for price-tracking, churn analysis, and alerting pipelines.

**Compensation benchmarking**
Aggregate salary ranges across roles, industries, and locations on ITJobs.pt to inform pricing decisions, hiring plans, or candidate negotiations.

**Lead generation**
Extract employer contact details alongside listings to build outreach lists for recruiters, staffing agencies, or B2B sales teams.

**AI / LLM training data**
Structured JSON per listing is ready for RAG pipelines, embeddings, and agent workflows. Compact mode trims tokens for LLM context windows.

---

## Quick start

```json
{
  "query": "python",
  "maxResults": 5
}
```

---

## Input parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `query` | string | — | Keywords to search for (e.g. "python", "react senior"). Leave empty to browse all active listings. |
| `location` | string | — | City or region to filter by (e.g. "Lisboa", "Porto"). |
| `workModel` | enum | — | Filter results by work arrangement. |
| `contractType` | string | — | Filter by contract type (e.g. "Permanent", "Freelancer/Independent"). |
| `daysOld` | integer | `0` | Only return listings published within the last N days. 0 = no filter. |
| `maxResults` | integer | `100` | Maximum number of results to return. 0 = unlimited. |
| `descriptionMaxLength` | integer | `0` | Truncate job description to N characters. 0 = no truncation. |
| `compact` | boolean | `false` | Return core fields only — ideal for AI-agent and MCP workflows. |
| `incrementalMode` | boolean | `false` | Only emit jobs that are new or changed since the last run. Requires stateKey. |
| `stateKey` | string | — | Stable identifier for the tracked job universe. Required when incrementalMode is true. |
| `emitUnchanged` | boolean | `false` | Also emit jobs that have not changed since the last run (incrementalMode only). |
| `emitExpired` | boolean | `false` | Also emit jobs that disappeared since the last run (incrementalMode only). |
| `skipReposts` | boolean | `false` | Skip jobs whose content matches an expired listing from a prior run. |

---

## Output fields

Every listing returns the same 35-field schema. Missing values are `null` — never omitted.

- `jobId`
- `jobKey`
- `jobRef`
- `title`
- `company`
- `companyLogo`
- `companyUrl`
- `companyLinkedin`
- `location`
- `workModel`
- `employmentType`
- `contractType`
- `description`
- `descriptionText`
- `descriptionHtml`
- `descriptionMarkdown`
- `salaryText`
- `salaryRange`
- `salaryMin`
- `salaryMax`
- `salaryCurrency`
- `salaryType`
- `email`
- `phone`
- `postedAt`
- `updatedAt`
- `url`
- `portalUrl`
- `contentHash`
- `changeType`
- `searchQuery`
- `contentQuality`
- `detailFetched`
- `scrapedAt`
- `source`

---

## Sample output

One object per listing. Here is a real example from a production run:

```json
{
  "jobId": "3675f8c69fcd5f89ab8ecd533b4503ad3607fc87c75ec0175e78abca167f7b2b",
  "jobKey": "512432",
  "jobRef": null,
  "title": ".NET Developer",
  "company": "Devoteam",
  "companyLogo": "https://static.itjobs.pt/images/companies/dc/09c/1479/logo.png",
  "companyUrl": "https://pt.devoteam.com",
  "companyLinkedin": "https://www.linkedin.com/company/devoteam/",
  "location": "Porto",
  "workModel": "Hybrid",
  "employmentType": "Full-time",
  "contractType": null
}
```

*Truncated — full records contain 35 fields. See Output fields for the complete schema.*

**[Try ITJobs.pt Jobs Scraper now — $5 free credit, no credit card →](https://apify.com/blackfalcondata/itjobs-scraper?fpr=1h3gvi)**

---

## Pricing

Pay only for what you extract. No subscription required — Apify's free $5 credit covers thousands of results.

| Event | Price (USD) |
| --- | --- |
| Actor Start | $0.001 |
| Job listing | $0.0015 |

See the [actor on Apify](https://apify.com/blackfalcondata/itjobs-scraper?fpr=1h3gvi) for current pricing.

---

## FAQ

**How do I scrape ITJobs.pt?**
Use this actor on Apify to extract structured data from ITJobs.pt. Configure your search query and filters in the input, then click Start — no coding required.

**How do I get ITJobs.pt data as JSON, CSV, or Excel?**
The actor writes each listing to Apify's dataset. Download as JSON, CSV, or Excel from the Console, stream via the API, or push to Make, Zapier, Airbyte, or Keboola.

**Is it legal to scrape ITJobs.pt?**
Web scraping of publicly available data is generally legal. This actor only accesses publicly visible information. Always check ITJobs.pt's terms of service for your specific use case.

**How much does it cost?**
Pay-per-event pricing — you only pay for listings extracted. Apify's free $5 credit is enough to run thousands of results before you pay anything.

**How does incremental mode work?**
Each listing gets a content hash. On subsequent runs, only new or changed listings are emitted — saving time, compute, and storage. Expired listings can be tracked separately.

**Do I need an API key or credentials?**
No. Just sign up for Apify, paste your input, and click Start. No credit card required.

---

## Related products by Black Falcon Data

- [StepStone Scraper](https://apify.com/blackfalcondata/stepstone-scraper?fpr=1h3gvi) — Job listings from 18 European portals
- [Indeed Job Scraper](https://apify.com/blackfalcondata/indeed-job-scraper?fpr=1h3gvi) — Indeed job listings with salary data
- [Glassdoor Job Scraper](https://apify.com/blackfalcondata/glassdoor-job-scraper?fpr=1h3gvi) — Glassdoor listings with company ratings
- [Arbeitsagentur Scraper](https://apify.com/blackfalcondata/arbeitsagentur-scraper?fpr=1h3gvi) — Germany's official job portal (1M+ listings)
- [SEEK Scraper](https://apify.com/blackfalcondata/seek-scraper?fpr=1h3gvi) — Australia & NZ's largest job board
- [Naukri Scraper](https://apify.com/blackfalcondata/naukri-scraper?fpr=1h3gvi) — India's largest job portal

---

## Getting started with Apify

New to Apify? [Create a free account with $5 credit](https://console.apify.com/sign-up?fpr=1h3gvi) — no credit card required.

1. Sign up — $5 platform credit included
2. Open [ITJobs.pt Jobs Scraper](https://apify.com/blackfalcondata/itjobs-scraper?fpr=1h3gvi) and configure your input
3. Click **Start** — export results as JSON, CSV, or Excel

Need more later? [See Apify pricing](https://apify.com/pricing?fpr=1h3gvi).

---

## About Black Falcon Data

Black Falcon Data builds production-grade web scrapers for job boards and marketplace data. Browse our full actor catalog at [www.blackfalcondata.com](https://www.blackfalcondata.com).

---

*Last updated: 2026 04*
