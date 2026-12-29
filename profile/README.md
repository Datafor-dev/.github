<p align="center">
  <a href="https://datafor.dev">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Datafor-dev/.github/main/profile/datafor-logo-on-dark.svg">
      <img src="https://raw.githubusercontent.com/Datafor-dev/.github/main/profile/datafor-logo.svg" alt="datafor.dev" height="64">
    </picture>
  </a>
</p>

<h3 align="center">Clean web data back.</h3>

<p align="center">
  datafor.dev gives AI agents clean data back from the web: fixed JSON fields from tested code, with no page noise and no model guessing.
</p>

<p align="center">
  <a href="https://app.datafor.dev"><img src="https://img.shields.io/badge/Start%20free-no%20card-2ea44f?style=for-the-badge" alt="Start free"></a>
  <a href="https://datafor.dev/docs"><img src="https://img.shields.io/badge/Docs-datafor.dev-0a1730?style=for-the-badge" alt="Docs"></a>
  <a href="https://github.com/Datafor-dev/datafor-mcp"><img src="https://img.shields.io/badge/MCP-server-6f42c1?style=for-the-badge" alt="MCP server"></a>
  <a href="https://github.com/Datafor-dev/catalogs"><img src="https://img.shields.io/badge/Catalogs-2%2C500%2B%20APIs-1d6fa5?style=for-the-badge" alt="Catalogs"></a>
</p>

---

Web data API & MCP server for AI agents: thousands of ready-made scrapers, any URL as clean Markdown, search results and keyword data behind one API key. Up to 59x fewer tokens than sending the page to an LLM, and the same record every time.

## Why datafor.dev

An agent that reads a page through an LLM pays for the whole page to get a few fields, and the answer can change from run to run. A datafor.dev scraper is tested code for one website: no model runs, so the agent gets the same fields every time and reads only the data. JSON from a page we have no scraper for does use a model.

Ask in plain language through the MCP server, or call one REST endpoint from your code. Only requests that return data are billed, and failed requests are refunded automatically.

## Who it's for

| You are… | What you get | Start with |
|---|---|---|
| **An SEO analyst** | Live Google rankings by country, shopping ads and product cards, long-tail keyword ideas from autocomplete | [SERP API](https://datafor.dev/products/serp-api) |
| **A digital marketer** | Competitor pages as clean Markdown, keyword demand by market, what Google shows for your topics | [Market research](https://datafor.dev/use-cases/market-research) |
| **A marketplace seller** on Amazon or Trendyol | Search results with prices and ratings, every seller's price for a product, a store's full product list | [Trendyol API](https://datafor.dev/products/trendyol-api) · [Amazon API](https://datafor.dev/products/amazon-api) |
| **A Google Ads advertiser** | Keyword Planner volumes, competition, CPC bid ranges and 12-month trends without an Ads account | [Keyword Planner](https://datafor.dev/products/keyword-planner) |
| **Tracking competitors' products** | Product lists, prices, sizes, stock and new arrivals from Bershka, Pull&Bear, Kiğılı, Migros, Macrocenter and other brand sites | [Price monitoring](https://datafor.dev/use-cases/price-monitoring) |
| **Building on a specific site** | Thousands of ready-made APIs by brand and country: fashion, retail, e-commerce, travel, automotive, EV charging, grocery | [Catalogs](https://github.com/Datafor-dev/catalogs) |
| **Showing company logos** | Any company's logo from its domain or name, as an image URL for an `<img>` tag, at no credit cost | [Logo API](https://datafor.dev/products/logo-api) |

## What runs today

| | |
|---|---|
| **Google SERP** | Organic results, shopping ads and product cards as JSON, by country and language |
| **Keyword data** | Google Ads Keyword Planner numbers and autocomplete suggestions, one or two levels deep |
| **Any page to JSON** | Only the fields you name, as JSON, from any public page, every item on the page included |
| **Any page to Markdown** | Clean Markdown without menus and footers, HTML, links, images, the page's own structured data or a screenshot, from a chosen country or as a phone |
| **Marketplaces** | Amazon in 23 countries (search, category, product detail, seller offers); Trendyol search, stores, seller offers and reviews; Hepsiburada, Idefix, N11, Pazarama and MediaMarkt Turkey (products, prices, stock); Akakçe prices and brochures |
| **Stores and brands** | Inditex brands and Mango by country; 135 Shopify stores; Akinon, Ticimax, SAP Commerce and Magento stores (Koton, Lacoste, English Home, Koçtaş, Rossmann…); Migros, Şok, Sharaf DG, Xcite, Jarir in five Gulf countries and more |
| **Hotels** | Booking.com in every country: hotels in a city with prices for your dates, one hotel's price and price calendar, reviews, room types and every hotel of a country |
| **Food delivery** | Domino's, Trendyol Go Yemek and Yemeksepeti: restaurants near a location, menus, reviews and campaigns |
| **Jobs and companies** | LinkedIn job search, job postings, company pages and public posts |
| **Car prices** | New-car price lists, models and campaigns from 29 brands' own sites (Ford, Toyota, Volkswagen, Skoda, Hyundai, Renault, Tesla, BMW…), country by country; used-car ads in Qatar and dealer models in Kuwait |
| **EV charging** | Charging stations, live availability and tariffs from 19 operators (Tesla Superchargers in 53 countries, Enyakıt, Astor, Trugo, Powerdot, Electra, Ionity, Allego…) |
| **Brand catalogs** | Live catalogs run today; every other catalog is on the roadmap and built in order of demand. [Ask for one](https://datafor.dev/contact). |
| **Logo API** | Logos by domain, URL or company name, cached and resized |
| **MCP server** | Remote server with OAuth for Claude, ChatGPT, Cursor, VS Code and any MCP client, with credit approval before spending |

## Repositories

| Repository | |
|---|---|
| [**datafor-mcp**](https://github.com/Datafor-dev/datafor-mcp) | The official MCP server. Connect `https://mcp.datafor.dev/mcp`, or run `npx -y datafor-mcp` with an API key |
| [**datafor-sdk**](https://github.com/Datafor-dev/datafor-sdk) | Official TypeScript and Python SDKs and the `datafor` command line, generated from the API's OpenAPI spec |
| [**skills**](https://github.com/Datafor-dev/skills) | Agent skills for SEO research, competitor pages, marketplace sellers, Google Ads keyword plans, product tracking and page data extraction. Install as a Claude Code plugin: `/plugin marketplace add Datafor-dev/skills` |
| [**catalogs**](https://github.com/Datafor-dev/catalogs) | Every catalog and API, what is live today and what is on the roadmap, as a list and as JSON |

## Quick start

Connect your assistant (Claude Code shown; [other clients](https://datafor.dev/docs/mcp)):

```bash
claude mcp add --transport http --scope user datafor https://mcp.datafor.dev/mcp
```

Or call the API from your code ([get a key](https://app.datafor.dev/api-keys)):

```bash
curl https://api.datafor.dev/v1/run \
  -H "x-api-key: $DATAFOR_API_KEY" \
  -H "content-type: application/json" \
  -d '{"script_name": "google_serp", "params": {"query": "running shoes", "country": "de"}}'
```

## Pricing

Free plan: 1,000 credits at sign-up, then 150 every month, no credit card. Paid plans start at $20/month for 15,000 credits. Failed requests are refunded automatically. [See plans](https://datafor.dev/pricing)

---

<p align="center">
  <a href="https://datafor.dev">Website</a> ·
  <a href="https://datafor.dev/docs">Docs</a> ·
  <a href="https://datafor.dev/catalogs">Catalogs</a> ·
  <a href="https://datafor.dev/changelog">Changelog</a> ·
  <a href="https://www.linkedin.com/company/datafor-dev">LinkedIn</a> ·
  <a href="https://www.youtube.com/@Datafor_Dev">YouTube</a>
</p>

<p align="center"><sub>datafor.dev is an independent startup based in Tallinn, Estonia.</sub></p>
