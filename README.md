<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=howlongtobeat-scraper"><img src="images/banner.png" alt="HowLongToBeat Scraper API by Piloterr – scrape HowLongToBeat data as JSON" width="100%"></a>
</p>

# HowLongToBeat Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=howlongtobeat-scraper) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr HowLongToBeat Scraper API** lets you extract public data from HowLongToBeat as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **HowLongToBeat Game API** — Read one HowLongToBeat game by id or URL: hours to beat, review score, developer, publisher, platforms, genres and release date.
- **HowLongToBeat Search API** — Search HowLongToBeat by game name: ids, titles, links, box art and hours for main story, main plus extras and completionist.

Use it for listing monitoring, price benchmarks, stock sourcing or market analytics on second-hand and vehicle marketplaces.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [HowLongToBeat Game API](#howlongtobeat-game-api) | `/v2/howlongtobeat/game` | 100 | Read one HowLongToBeat game by id or URL |
| [HowLongToBeat Search API](#howlongtobeat-search-api) | `/v2/howlongtobeat/search` | 200 | Search HowLongToBeat by game name |

## Table of contents

- [How it works](#how-it-works)
- [HowLongToBeat Game API](#howlongtobeat-game-api)
- [HowLongToBeat Search API](#howlongtobeat-search-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=howlongtobeat-scraper).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## HowLongToBeat Game API

Read one HowLongToBeat game by id or URL: hours to beat, review score, developer, publisher, platforms, genres and release date.

`GET | POST https://api.piloterr.com/v2/howlongtobeat/game` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Game id or a HowLongToBeat game URL. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/howlongtobeat/game",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "42818",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type HowlongtobeatGame = {
  id?: number;
  url?: string;
  image?: string;
  score?: number;
  title?: string;
  genres?: string[];
  developer?: string;
  platforms?: string[];
  publisher?: string;
  description?: string;
  release_date?: string;
  time_to_beat?: number;
  reviews_count?: number;
  time_to_beat_extra?: number;
  time_to_beat_completionist?: number;
};

const params = new URLSearchParams({
  "query": "42818",
});

const response = await fetch(`https://api.piloterr.com/v2/howlongtobeat/game?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as HowlongtobeatGame;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/howlongtobeat/game
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "42818"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "id": 42818,
  "url": "https://howlongtobeat.com/game/42818",
  "image": "https://howlongtobeat.com/games/42818_Celeste.jpg",
  "score": 88,
  "title": "Celeste",
  "genres": [
    "Side",
    "Scrolling"
  ],
  "developer": "Extremely OK Games",
  "platforms": [
    "Google Stadia",
    "Linux"
  ],
  "publisher": "Extremely OK Games",
  "description": "Celeste is a platformer about climbing a mountain, from the creators of TowerFall. Uncover the mystery of the mountain's power and outrun…",
  "release_date": "2018-01-25",
  "time_to_beat": 8.3,
  "reviews_count": 5142,
  "time_to_beat_extra": 14.8,
  "time_to_beat_completionist": 39.2
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `id` | integer | HowLongToBeat game id. |
| `url` | string | Address of the game page. |
| `image` | string | Box art URL. |
| `score` | integer | Review score given by the site's users, out of 100, or null. |
| `title` | string | Game title. |
| `genres` | string[] | Genres listed for the game. |
| `developer` | string | Studio that developed the game, or null. |
| `platforms` | string[] | Platforms the game runs on. |
| `publisher` | string | Publisher of the game, or null. |
| `description` | string | Summary of the game shown on its page. |
| `release_date` | string | Worldwide release date as YYYY-MM-DD, or null. |
| `time_to_beat` | number | Hours for the main story, or null. |
| `reviews_count` | integer | Number of user reviews, or null. |
| `time_to_beat_extra` | number | Hours for the main story plus extras, or null. |
| `time_to_beat_completionist` | number | Hours to complete everything, or null. |

## HowLongToBeat Search API

Search HowLongToBeat by game name: ids, titles, links, box art and hours for main story, main plus extras and completionist.

`GET | POST https://api.piloterr.com/v2/howlongtobeat/search` · **200 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Game name or a HowLongToBeat search URL, 300 characters at most. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/howlongtobeat/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "celeste",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type HowlongtobeatSearch = {
  results?: {
    id?: number;
    url?: string;
    image?: string;
    title?: string;
    time_to_beat?: number;
    time_to_beat_extra?: number;
    time_to_beat_completionist?: number;
  }[];
  pagination?: {
    next?: unknown;
    page?: number;
    per_page?: number;
    total_pages?: unknown;
    total_results?: unknown;
  };
};

const params = new URLSearchParams({
  "query": "celeste",
});

const response = await fetch(`https://api.piloterr.com/v2/howlongtobeat/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as HowlongtobeatSearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/howlongtobeat/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "celeste"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "id": 42818,
      "url": "https://howlongtobeat.com/game/42818",
      "image": "https://howlongtobeat.com/games/42818_Celeste.jpg?width=100",
      "title": "Celeste",
      "time_to_beat": 8.5,
      "time_to_beat_extra": 15,
      "time_to_beat_completionist": 39
    }
  ],
  "pagination": {
    "next": null,
    "page": 1,
    "per_page": 7,
    "total_pages": null,
    "total_results": null
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] | Matching games: id, title, url, image, time_to_beat, time_to_beat_extra and time_to_beat_completionist in hours. |
| `results[].id` | integer |  |
| `results[].url` | string |  |
| `results[].image` | string |  |
| `results[].title` | string |  |
| `results[].time_to_beat` | number |  |
| `results[].time_to_beat_extra` | integer |  |
| `results[].time_to_beat_completionist` | integer |  |
| `pagination` | object | page (1), per_page (number of results), total_results, total_pages and next, the last three being null. |
| `pagination.next` | null |  |
| `pagination.page` | integer |  |
| `pagination.per_page` | integer |  |
| `pagination.total_pages` | null |  |
| `pagination.total_results` | null |  |

## Code examples in other languages

Ready-to-run examples live in the [`examples/`](examples) folder. Each one reads your key from the `PILOTERR_API_KEY` environment variable.

| Language | Game | Search |
|---|---|---|
| cURL (Bash) | [`game`](examples/curl/game.sh) | [`search`](examples/curl/search.sh) |
| PHP | [`game`](examples/php/game.php) | [`search`](examples/php/search.php) |
| C# | [`game`](examples/csharp/Game.cs) | [`search`](examples/csharp/Search.cs) |
| Go | [`game`](examples/go/game.go) | [`search`](examples/go/search.go) |
| Java | [`game`](examples/java/GameExample.java) | [`search`](examples/java/SearchExample.java) |
| Ruby | [`game`](examples/ruby/game.rb) | [`search`](examples/ruby/search.rb) |
| Node.js | [`game`](examples/nodejs/game.mjs) | [`search`](examples/nodejs/search.mjs) |

## Practical use cases

- **Listing monitoring** — Get alerted when new ads matching your criteria are published.
- **Price benchmarks** — Compute market prices per model, category or location.
- **Sourcing** — Find stock, vehicles, parts or equipment faster than manual browsing.
- **Market analytics** — Measure supply, turnover and pricing trends over time.
- **Data products** — Feed valuation models and dashboards with structured listings.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — HowLongToBeat plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=howlongtobeat-scraper).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape HowLongToBeat?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/howlongtobeat/game` **100**, `/v2/howlongtobeat/search` **200**. See the [Piloterr website](https://www.piloterr.com?utm_source=github&utm_medium=referral&utm_campaign=howlongtobeat-scraper) for plans.

### What data does the HowLongToBeat API return?

Each endpoint returns structured JSON: **HowLongToBeat Game** — `id`, `url`, `image`, `score`, `title`, `genres`; **HowLongToBeat Search** — `results[]`, `results[].id`, `results[].url`, `results[].image`, `results[].title`, `results[].time_to_beat`.

### Which languages are supported?

Any language that can make an HTTP request. This README shows Python and TypeScript; the [`examples/`](examples) folder contains cURL, PHP, C#, Go, Java, Ruby and Node.js.

## Official SDKs

Use Piloterr from your own language with a typed client:

| SDK | Package | Install |
| --- | --- | --- |
| Node.js | [`@piloterr/sdk`](https://www.npmjs.com/package/@piloterr/sdk) | `npm install @piloterr/sdk` |
| Python | [`piloterr`](https://pypi.org/project/piloterr/) | `pip install piloterr` |
| Go | [`piloterr-go`](https://pkg.go.dev/github.com/piloterr/piloterr-go) | `go get github.com/piloterr/piloterr-go` |
| .NET | [`Piloterr`](https://www.nuget.org/packages/Piloterr) | `dotnet add package Piloterr` |
| Ruby | [`piloterr`](https://rubygems.org/gems/piloterr) | `gem install piloterr` |
| PHP | [`piloterr/sdk`](https://packagist.org/packages/piloterr/sdk) | `composer require piloterr/sdk` |
| Java | [`piloterr-java`](https://github.com/piloterr/piloterr-java) | build from source, see its README |
| CLI | [`@piloterr/cli`](https://www.npmjs.com/package/@piloterr/cli) | `npm install -g @piloterr/cli` |
| MCP server | [`@piloterr/mcp`](https://www.npmjs.com/package/@piloterr/mcp) | `npx -y @piloterr/mcp` |

## Related scrapers

- [Agriaffaires Scraper API](https://github.com/piloterr/agriaffaires-scraper)
- [AllKeyShop Scraper API](https://github.com/piloterr/allkeyshop-scraper)
- [Amber Scraper API](https://github.com/piloterr/amberstudent-scraper)
- [Aqar Scraper API](https://github.com/piloterr/aqar-scraper)
- [Arabam Scraper API](https://github.com/piloterr/arabam-scraper)
- [Artnet Scraper API](https://github.com/piloterr/artnet-scraper)
- [All Piloterr scrapers on GitHub](https://github.com/piloterr)

## Support

- 💬 Join the [Piloterr Discord](https://discord.gg/CFj3ph8aHU) to ask questions and share what you build.
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=howlongtobeat-scraper).
- 🔑 [Get your API key](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=howlongtobeat-scraper).

---

<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=howlongtobeat-scraper">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=howlongtobeat-scraper">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>HowLongToBeat is a trademark of its respective owner. This repository is not affiliated with or endorsed by HowLongToBeat. Examples are released under the MIT license.</sub>
