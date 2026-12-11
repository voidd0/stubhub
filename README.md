# StubHub Event and Ticket Scraper: export to CSV or JSON with Python, Node.js or curl

Scrape StubHub events by search term (performer, team, venue) or from performer, category and event page links into event rows: event name, date, time, venue, city, location, ticket price display, active listings flag, and direct event link.

This repository has ready scripts for the [StubHub Event and Ticket Scraper](https://apify.com/v0iddo/stubhub) Actor on Apify. The Actor does the
fetching, paging and cleaning; the scripts here run it with your input and save the results as a CSV or JSON file.

## Quick start

1. Create an Apify account and copy your API token from
   [Console > Settings > Integrations](https://console.apify.com/settings/integrations).
2. Install the client and run the script with the example input:

```bash
pip install "apify-client>=2"
export APIFY_TOKEN=your_token
python run.py input.json -o results.csv --max-items 50
```

Edit `input.json` for your own run. You can also run the Actor in the browser on its
[Apify page](https://apify.com/v0iddo/stubhub), schedule it there, and connect its output to Google Sheets, Slack, Zapier or Make.

## Input

The example input (`input.json`):

```json
{
  "pageUrls": [
    "https://www.stubhub.com/new-york-yankees-tickets/performer/5650",
    "https://www.stubhub.com/concert-tickets/category/1"
  ],
  "maxItems": 20
}
```

| Field | Type | What it does |
| --- | --- | --- |
| `pageUrls` | array | StubHub performer pages (https://www.stubhub.com/taylor-swift-tickets/performer/136034) or category pages (https://www.stubhub.com/concert-tickets/category/1). |
| `searchTerms` | array | Performer, team, venue or event names as typed in the StubHub search box (New York Yankees, Celine Dion). |
| `maxItems` | integer | The run stops after this many result rows. |

## Output

One row per result. A real row from a run of the example input (more in
[`examples/sample-output.json`](examples/sample-output.json)):

```json
{
  "eventId": "162104785",
  "eventName": "Toronto Blue Jays at New York Yankees (Home Opener)",
  "startDate": "Mar 25 2027",
  "startTime": "1:35 PM",
  "venueName": "Yankee Stadium",
  "venueCity": "Bronx",
  "venueLocation": "Bronx, NY, USA",
  "minPriceDisplay": null,
  "hasActiveListings": true,
  "url": "https://www.stubhub.com/new-york-yankees-bronx-tickets-3-25-2027/event/162104785/"
}
```

Fields: `eventId`, `eventName`, `startDate`, `startTime`, `venueName`, `venueCity`, `venueLocation`, `minPriceDisplay`, `hasActiveListings`, `url`.

## Node.js

```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });
const run = await client.actor('v0iddo/stubhub').call({"pageUrls": ["https://www.stubhub.com/new-york-yankees-tickets/performer/5650", "https://www.stubhub.com/concert-tickets/category/1"], "maxItems": 20});
const { items } = await client.dataset(run.defaultDatasetId).listItems();
```

Full example: [`examples/node/run.mjs`](examples/node/run.mjs).

## Any language: one HTTP request

```bash
curl -X POST "https://api.apify.com/v2/acts/v0iddo~stubhub/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H 'Content-Type: application/json' \
  -d '{"pageUrls": ["https://www.stubhub.com/new-york-yankees-tickets/performer/5650", "https://www.stubhub.com/concert-tickets/category/1"], "maxItems": 20}'
```

The response is the JSON array of results.

## Cost

The Actor is paid per result: **$2.55 per 1,000 results**, nothing per run. `maxItems` caps the rows, and so the cost, of one run. A new Apify account gets $5 of platform credit every month.

## License

MIT for the code in this repository. Made by [vøiddo](https://voiddo.com/?src=gh).
