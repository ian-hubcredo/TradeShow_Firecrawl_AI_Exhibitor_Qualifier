# Firecrawl Flow - Trade Show Exhibitor Scraper & Enrichment

## Overview

This automation helps you **instantly collect exhibitor information from any trade show or expo website** without any manual copy-pasting.

You simply provide the event website link and tell it what you're looking for. The system then:

- **Visits the website** and pulls out all exhibitor details including company names, booth numbers, descriptions, event dates, and locations.
- **Researches each company** using AI to find their website domain and verify they match your ideal customer profile.
- **Filters out companies that don't fit** by only keeping B2B tech companies with 50+ employees based in the USA, and removing marketing agencies and ad-tech firms.

The end result is a **clean, qualified list of exhibitors** you can use for outreach, meeting planning, or lead generation, all done in minutes instead of hours of manual research.

## How It Works

```
Form Input -> Firecrawl Extract -> Poll Results -> Parse Exhibitors -> AI Agent (enrich + filter)
```

### Workflow Diagram

```mermaid
flowchart LR
    A["Form Input\nURL + Prompt"] --> B["Firecrawl Extract\nScrape Website"]
    B --> C["Wait 30s"]
    C --> D["Get Results"]
    D --> E{"Data Ready?"}
    E -- "No" --> F["Wait 10s"]
    F --> D
    E -- "Yes" --> G["Parse Exhibitors\nFlatten into items"]
    G --> H["AI Agent - GPT-4.1\nEnrich + Filter"]
    H --> I["Qualified\nExhibitor List"]

    style A fill:#1B3A4B,color:#fff
    style B fill:#2C5F7C,color:#fff
    style C fill:#4A6D7C,color:#fff
    style D fill:#2C5F7C,color:#fff
    style E fill:#3D5A80,color:#fff
    style F fill:#4A6D7C,color:#fff
    style G fill:#2C5F7C,color:#fff
    style H fill:#1B3A4B,color:#fff
    style I fill:#274C36,color:#fff
```

### Workflow Steps

1. **Form Trigger** - User submits a website URL and a custom prompt through an n8n form titled "WEB SCRAPE".

2. **Firecrawl Extract** - Sends a `POST` to the Firecrawl `/v1/extract` API with a structured schema to pull:
   - Event logo, location, and date
   - List of exhibitors (name, booth number, description)

3. **Wait & Poll** - Waits 30 seconds for Firecrawl to finish processing, then fetches results via `GET /v1/extract/{id}`. If data is still empty, retries after 10 seconds.

4. **Parse Exhibitors** - A JavaScript Code node flattens the nested response into individual exhibitor items, each carrying the event-level context (date, location, logo).

5. **AI Agent (GPT-4.1)** - For each exhibitor, an OpenAI-powered agent:
   - Looks up the company's LinkedIn and public data
   - Applies B2B qualification filters:
     - Must be a **B2B technology company**
     - At least **50 employees**
     - **USA-headquartered**
     - **Not** a marketing/advertising/adtech agency
   - Returns structured JSON with event name, date, location, exhibitor name, and company domain

## Nodes

| Node | Type | Purpose |
|------|------|---------|
| On form submission | Form Trigger | Collects target URL + prompt |
| Extract | HTTP Request | Calls Firecrawl extract API |
| 30 Secs | Wait | Allows Firecrawl processing time |
| Get Results | HTTP Request | Polls Firecrawl for completed results |
| If | Conditional | Checks if data is ready or needs retry |
| 10 Seconds | Wait | Retry delay if data not yet available |
| Code | JavaScript | Flattens exhibitor array into individual items |
| AI Agent | LangChain Agent | Enriches & qualifies each exhibitor |
| OpenAI Chat Model | LLM (GPT-4.1) | Powers the AI agent |
| Structured Output Parser | Output Parser | Enforces JSON schema on agent output |

## Output Schema

```json
{
  "event_name": "",
  "event_date": "",
  "exhibitor_name": "",
  "event_location": "",
  "company_domain": ""
}
```

## Integrations

- **Firecrawl** - Web scraping and structured data extraction
- **OpenAI (GPT-4.1)** - AI-powered company enrichment and filtering

## Setup

1. Import `Firecrawl_Flow_copy.json` into your n8n instance.
2. Update credentials:
   - Replace the Firecrawl API key (`Authorization` header in Extract and Get Results nodes)
   - Configure your OpenAI API credentials
3. Activate the workflow and submit the form with a trade show URL and extraction prompt.
