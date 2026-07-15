# n8n Torob Scraper — Product Scraping from torob.com

[![n8n](https://img.shields.io/badge/n8n-1.0+-EA4AAA.svg)](https://n8n.io)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

> **An n8n workflow that scrapes product listings and prices from [torob.com](https://torob.com) — a Persian e-commerce search engine.**  
> Extracts product names, links, and price data from shop pages, then fetches individual product details with price comparisons across multiple sellers.

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [How It Works](#how-it-works)
- [Prerequisites](#prerequisites)
- [Import & Setup](#import--setup)
- [Customisation](#customisation)
- [Limitations](#limitations)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

This n8n workflow automates the scraping of product data from [torob.com](https://torob.com), a popular Persian price comparison and product discovery platform. It follows a two-pass scraping strategy:

1. **Pass 1** — Scrape the shop/category page to collect all product links.
2. **Pass 2** — Visit each product page individually to extract the product name and price data across different sellers/vendors.

The workflow uses HTML content extraction and CSS selector parsing — no API keys or external services required.

---

## Features

| Feature | Description |
|---|---|
| **No API key required** | Works purely via HTTP requests and HTML parsing of public pages. |
| **Auto link extraction** | Discovers all product links from a Torob shop or category page. |
| **Smart link filtering** | Filters out non-product links (external URLs, non-shop paths, empty links). |
| **Per-product price scraping** | Visits each product page and extracts the title (`h1`) and price data from the `.price-credit` selector. |
| **Seller-level pricing** | Extracts individual seller prices with their links — supports competitor analysis. |
| **Batch loop with delay** | Loops through products with a configurable delay (`Wait` node) to avoid rate limiting. |
| **Structured output** | Parses raw price text into structured `[link, price]` pairs using JavaScript expressions. |

---

## How It Works

### Workflow Flowchart

```
Manual Trigger
    │
    ▼
HTTP Request ──► GET https://torob.com/shop/<id>/<category>/
    │
    ▼
WebpageContentExtractor ──► Full HTML from the page
    │
    ▼
HTML Extract ──► Extract all <a href="..."> links from the page
    │
    ▼
Split Out ──► One item per link
    │
    ▼
Filter ──► Keep only valid product links:
           • link must not be empty
           • link must not start with "https" (relative paths only)
           • link must contain "shop"
    │
    ▼
Loop Over Items (SplitInBatches, batch=1)
    │
    ├──▶ HTTP Request1 ──► GET https://torob.com/<product-link>/
    │       │
    │       ▼
    │   HTML2 ──► Extract:
    │              • h1 → product name
    │              • .price-credit → price blocks
    │       │
    │       ▼
    │   Edit Fields (Set) ──► Build structured output:
    │                         • name: product title
    │                         • top5price: [[seller_link, price], ...]
    │       │
    │       ▼
    │   Wait ──► Delay between requests (prevents rate limiting)
    │
    └──▶ returns to Loop → continues until all products processed
```

### Step-by-Step

1. **Manual Trigger** — workflow starts when you click "Execute Workflow" in n8n.

2. **Category Page Fetch** — `HTTP Request` node fetches the HTML of a Torob shop page (e.g., `https://torob.com/shop/219780/اکسیو/محصولات/`).

3. **Content Extraction** — `WebpageContentExtractor` parses the raw HTML into a structured format.

4. **Link Extraction** — First `HTML` node uses CSS selector `a` with attribute `href` to extract all links, returned as an array.

5. **Split & Filter** — `Split Out` explodes the array into individual items. `Filter` node keeps only valid product links:
   - Must not be empty
   - Must be a relative path (not start with `https`)
   - Must contain `shop` in the path

6. **Batch Loop** — `Loop Over Items` (SplitInBatches, batch size = 1) iterates through each filtered link one at a time.

7. **Product Page Request** — `HTTP Request1` fetches the full HTML of each individual product page.

8. **Product Data Extraction** — `HTML2` extracts:
   - **Product name** — from `<h1>` tag
   - **Price blocks** — from `.price-credit` CSS class (captures all seller/vendor prices)

9. **Data Structuring** — `Edit Fields` (Set node) uses a JavaScript expression to parse each price block:
   
   ```javascript
   $json.price.map(item => {
     const s = String(item);
     const parts = s.split('\n');
     const price = (parts[0] || '').trim();     // e.g. "۱۳۱,۲۶۹,۰۰۰"
     const match = s.match(/\[(.*?)\]/);
     const link = match ? match[1].trim() : ''; // seller link
     return [link, price];
   })
   ```
   
   Output shape: `{ name: "...", top5price: [["/shop/...", "price"], ...] }`

10. **Rate Limit Delay** — `Wait` node (default: 1 second) pauses between requests to avoid being blocked.

---

## Prerequisites

- **n8n instance** (self-hosted 1.0+ recommended for community nodes)
- **Webpage Content Extractor** node — this is a **community node** that must be installed:
  1. In n8n, go to **Settings → Community Nodes**
  2. Install `n8n-nodes-webpage-content-extractor`
  3. Restart n8n if required
- **Basic knowledge of HTML/CSS selectors** for customisation

---

## Import & Setup

### 1. Import the workflow

1. Download [`workflow.json`](./workflow.json) from this repository.
2. In your n8n instance, go to **Workflows → Import from File**.
3. Select the downloaded file.

### 2. Install the community node

The workflow uses `WebpageContentExtractor` from the community. Install it via:

**n8n Settings → Community Nodes → Install** → Search for `n8n-nodes-webpage-content-extractor`

### 3. Configure the target page

Edit the **HTTP Request** node (the first one) and change the URL to your desired Torob shop page:

```
https://torob.com/shop/<SHOP_ID>/<CATEGORY>/
```

### 4. Run it

Click **Execute Workflow** to start scraping. Output appears in the `Edit Fields` node result pane.

---

## Customisation

### Changing the target shop

Replace the URL in the first `HTTP Request` node. You can find Torob shop URLs by browsing torob.com — any shop/category page works:
- `https://torob.com/shop/219780/اکسیو/محصولات/`
- `https://torob.com/shop/123456/لپ‌تاپ/`

### Adjusting scrape delay

The `Wait` node controls the delay between product page requests. Default is 1 second. Increase to 2-3s for more conservative rate limiting, or decrease for faster scraping.

### Modifying CSS selectors

- **Product name**: Change the `h1` selector in the `HTML2` node
- **Price blocks**: Change `.price-credit` in the `HTML2` node
- **Link extraction**: Change the `a` selector in the first `HTML` node

### Adding data persistence

To save results to a database, Google Sheet, or file, add nodes after `Edit Fields`:
- **Google Sheets** — `Google Sheets` node (append rows)
- **PostgreSQL** — `Postgres` node (INSERT rows)
- **File** — `Convert to File` + `Send` nodes

### Changing batch size

The `Loop Over Items` node currently processes one product at a time. To increase parallelism, change the batch size in its parameters (higher values = faster but more aggressive on rate limits).

---

## Limitations

- **Community node required** — The `WebpageContentExtractor` must be installed via n8n's community node system.
- **No pagination** — Only scrapes the first page of a shop/category. For multi-page scraping, a pagination loop would need to be added.
- **CSS selector fragility** — Torob may change its HTML structure (class names, selectors) at any time, which would break the extractors. The workflow may need periodic maintenance.
- **No authentication handling** — Only scrapes publicly visible data. Login-protected pages are not supported.
- **Rate limiting** — Torob may block aggressive scraping. The `Wait` node helps but may not be sufficient for large shops.
- **Persian numeral parsing** — Prices are extracted as Persian/Arabic numeral strings (e.g., `۱۳۱,۲۶۹,۰۰۰`). For numerical processing, add a transform node to convert Persian digits (`۰-۹`) to Western digits (`0-9`).

---

## Data Output Example

```json
{
  "name": "اکسیو مدل 2025",
  "top5price": [
    ["/shop/123456/", "۱۳۱,۲۶۹,۰۰۰"],
    ["/shop/789012/", "۱۲۸,۰۰۰,۰۰۰"],
    ["/shop/345678/", "۱۳۵,۵۰۰,۰۰۰"]
  ]
}
```

Each item in `top5price` is a `[seller_relative_link, price_string]` pair representing one seller's offer for that product.

---

## Contributing

Contributions are welcome! To contribute:

1. **Export** your modified workflow from n8n (Workflows → Download)
2. **Replace** `workflow.json` in this repository
3. **Update** this README if you changed functionality
4. Open a **Pull Request** with a clear description of changes

### Ideas for improvements
- Add pagination support for multi-page scraping
- Convert Persian numerals to Western numerals
- Add Google Sheets or database output
- Add Telegram notification when scraping is complete
- Add error handling for failed product page requests

---

## License

This project is licensed under the **MIT License**. See the [LICENSE](LICENSE) file for details.

---

<p align="center">
  Built with ❤️ using n8n for price monitoring and e-commerce research.<br>
  <i>Questions? Open an issue or start a discussion!</i>
</p>
