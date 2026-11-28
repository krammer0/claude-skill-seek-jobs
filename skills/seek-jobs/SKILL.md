---
name: seek-jobs
description: Search SEEK job listings in Australia and New Zealand and get them as JSON - title, company, location, salary, work type and full description. Use when the user asks for jobs, job listings or job openings in Australia or New Zealand, or mentions SEEK, or names an AU or NZ city (Sydney, Melbourne, Brisbane, Auckland) with a job search - or says "find data engineer jobs in Sydney", "SEEK jobs", "AU job market". Not for US or UK job searches (use the google-jobs skill).
---

# seek-jobs

Get SEEK job listings with the [SEEK Jobs Scraper](https://apify.com/krammer/seek-jobs-scraper?utm_source=github&utm_medium=claude-skill) Actor over the Apify API.

## Setup

```sh
test -n "$APIFY_TOKEN" || echo "set it: export APIFY_TOKEN=<token from Apify Console > Settings > API & Integrations>"
```

## How to call it

```sh
curl -sS -X POST "https://api.apify.com/v2/acts/krammer~seek-jobs-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"keywords": "data engineer", "location": "Sydney NSW", "maxResults": 20}'
```

## Input fields

From the Actor input schema. Use only these keys.

| Field | Type | Default | Notes |
|---|---|---|---|
| `keywords` | string | — | The search words. Empty + a `classification` browses a role family. |
| `location` | string | — | City, state or region (for example `Sydney NSW`). A JSON list such as `["Sydney NSW", "Melbourne VIC"]` runs one search per location. Empty = whole country. |
| `country` | string | `AU` | `AU` (seek.com.au) or `NZ` (seek.co.nz). |
| `dateRange` | string | `""` | `""`, `1`, `3`, `7`, `14` or `31` days. |
| `workType` | string | `""` | `""`, `242` full time, `243` part time, `244` contract/temp, `245` casual/vacation. |
| `workArrangement` | string | `""` | `""`, `1` on-site, `2` hybrid, `3` remote. |
| `classification` | string | — | Role family numeric id (for example `6281` for IT). |
| `subClassification` | string | — | Sub-category id, used with `classification`. |
| `salaryMin` / `salaryMax` | integer | `0` | SEEK's own salary bracket, in AUD or NZD. |
| `sortMode` | string | `relevance` | `relevance` or `date`. |
| `maxResults` | integer | `100` | 0 = all up to SEEK's 500 per search. |
| `includeDetails` | boolean | `true` | Fetch each job's full description and apply info. |

## Output fields

Main keys: `jobId`, `title`, `canonicalUrl`, `company`, `location`, `locationState`, `locationSuburb`, `salaryText`, `salaryMin`, `salaryMax`, `salaryCurrency`, `salaryType`, `employmentType`, `workArrangement`, `category`, `subCategory`, `teaser`, `postedDate`, `applyUrl`, `description`, `detailFetched`.

A value SEEK does not give is `null`, never a guess. `detailFetched: false` means the description page could not be read; the listing fields are still there.

## Examples

Recent jobs in two cities without descriptions (cheaper and faster):

```sh
curl -sS -X POST "https://api.apify.com/v2/acts/krammer~seek-jobs-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"keywords": "python developer", "location": "[\"Sydney NSW\", \"Melbourne VIC\"]", "dateRange": "7", "includeDetails": false, "maxResults": 50}' \
  | jq '.[] | {title, company, location, salaryText}'
```

Remote jobs in New Zealand, sorted by date:

```sh
curl -sS -X POST "https://api.apify.com/v2/acts/krammer~seek-jobs-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"keywords": "data analyst", "country": "NZ", "workArrangement": "3", "sortMode": "date", "maxResults": 30}'
```

## Errors

- HTTP 401: the token is missing or wrong.
- Run failure (non-200): show the error text. A failed search is not charged.
- Empty list: no job matched. Widen the location or clear `dateRange` and `workType`.
- `maxResults` above 500: SEEK caps one search at 500. Narrow the search to get the rest.

## Cost

Each call uses the user's Apify quota. You pay per job delivered. Start with a small `maxResults` (for example 20) and `includeDetails: false`. Price depends on the plan; see the Actor page.
