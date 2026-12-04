# LinkedIn Ad Library Scraper: Ads & Targeting · $0.80/1K

LinkedIn Ad Library: search by company, keyword, payer, country, date or URL. Ad text, image, video, link, CTA, run dates, impressions by country, targeting, who paid, advertiser list, new-ads monitor, video transcript and AI analysis. No login. Hard cost cap.

**[Run it on Apify](https://apify.com/pomlabs/linkedin-ad-library-scraper?utm_source=github&utm_medium=readme&utm_campaign=linkedin-ad-library-scraper)**: no install, free credit on a new Apify account.

Every public ad in the LinkedIn Ad Library, as clean data: search by company, keyword, payer, country, date or pasted address. No login, no cookies.

**$0.80 per 1,000 ads.** Ad details (dates, impressions, targeting, payer, full text) add $0.60 per 1,000. Higher plans pay less. You can cap the cost of every run.

## What you get for each ad

- Advertiser name, logo, company page and ID
- Format (single image, video, carousel, document, event, article, text, message, conversation, job, spotlight, follow company)
- Ad text, headline, description, call-to-action buttons, landing page and every link
- Images, video and document addresses; optional download of the files
- Run dates, days running, active or inactive
- Impressions range and impressions by country (when LinkedIn publishes them)
- Targeting details and who paid for the ad
- B2B intent score with the reasons

LinkedIn publishes dates, impressions and targeting only for some ads (mostly those shown in the European Union). Rows never invent a value: a field that LinkedIn does not publish is left out.

## Ways to search

| You send | You get |
|---|---|
| `companies`: names, company pages or numeric IDs | The ads of each company |
| `keyword` or `keywords` | Ads that mention the words |
| `payer` or `payers` | Ads paid for by that name |
| `startUrls`: pasted Ad Library addresses | The same search, with its filters |
| `adUrls` or `adIds` | Those ads |
| `searches`: a list, each with its own filters | Many searches in one run |
| `urlsFromFile` | Lines of a .txt, .csv or Google Sheet |

Filters: `countries`, `dateOption`, `startDate`, `endDate`, `impressionsMin`, `impressionsMax`, `adTypes`, targeting used or not used, `includeKeywords`, `excludeKeywords`, `activeOnly`, `minDaysRunning`.

## More than a list

- **Advertiser list:** `"resultType": "advertisers"` shows who advertises most for a keyword, with share of the sample and sample ads.
- **New-ads monitor:** `"mode": "new-only"` returns only ads you have not received yet. Add `webhookUrl` to be told.
- **AI extras (optional):** marketing analysis of each ad, text written on the picture, video transcript.
- **No lost inputs:** a company or search with nothing gets a free row that says why.

## Input examples

```json
{"companies": ["HubSpot"], "countries": ["DE"], "maxItems": 100}
```

```json
{"keyword": "crm", "startDate": "2026-09-01", "endDate": "2026-09-30", "adTypes": ["video"], "maxItems": 500}
```

```json
{"keyword": "payroll", "resultType": "advertisers", "advertiserSampleAds": 960}
```

```json
{"companies": ["Salesforce", "HubSpot"], "mode": "new-only", "monitorName": "competitors", "maxAdsPerSearch": 0}
```

## Output example

```json
{
  "adId": "1615887163",
  "adUrl": "https://www.linkedin.com/ad-library/detail/1615887163",
  "advertiserName": "made2GROW GmbH | HubSpot Platin Partner",
  "advertiserId": "11573825",
  "format": "SINGLE_IMAGE",
  "headline": "Let's fix that. HUG Berlin · Nov 24",
  "body": "Sales: \"These leads are useless.\"\nMarketing: \"Sales never follows up.\" ...",
  "ctas": ["Attend"],
  "paidBy": "made2GROW GmbH",
  "startDate": "2026-11-12",
  "endDate": "2026-11-18",
  "daysRunning": 7,
  "impressions": "1k-5k",
  "impressionsPerCountry": [{"country": "Germany", "impressions": "100%", "percent": 100.0}],
  "targeting": [{"parameter": "Language", "included": ["English"], "excluded": []}],
  "status": "ok"
}
```

## Price

| Event | Price (free plan) |
|---|---|
| Ad delivered | $0.0008 |
| Ad details | $0.0006 |
| AI marketing analysis | $0.005 |
| Text read from the picture | $0.003 |
| Video transcript | $0.01 |

Free rows (nothing found, source busy, errors) are never charged.

## Notes

- Without `maxItems` or `maxAdsPerSearch`, each search stops at 40 ads. Set `maxAdsPerSearch` to 0 for every ad.
- The library holds the last 12 months, up to yesterday.

## Support, feedback and requests

Questions, bug reports, complaints, feature requests, or an idea for a new tool? Email us at **pomexplica+support@gmail.com**, in any language. We read our inbox every day and answer every message. Suggestions and feedback of every kind are welcome: tell us what you need and we will look into it.

## Call it by API

```bash
curl -X POST "https://api.apify.com/v2/acts/pomlabs~linkedin-ad-library-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"companies": ["HubSpot"], "maxAdsPerSearch": 20}'
```

Python:

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")
run = client.actor("pomlabs/linkedin-ad-library-scraper").call(run_input={"companies": ["HubSpot"], "maxAdsPerSearch": 20})
for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

## Use it from Claude, Cursor or any MCP client

```bash
claude mcp add linkedin-ad-library-scraper "https://mcp.apify.com?tools=pomlabs/linkedin-ad-library-scraper" -t http
```

## More Actors by Pom Labs

All our Actors: [apify.com/pomlabs](https://apify.com/pomlabs?utm_source=github&utm_medium=readme&utm_campaign=linkedin-ad-library-scraper)
