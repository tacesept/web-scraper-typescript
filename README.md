# web-scraper-ts

A TypeScript web crawler that visits pages on a single domain, extracts useful page data, and writes the results to `report.json`.

## Features

- Crawls pages recursively from a base URL
- Limits concurrent requests with configurable concurrency
- Stops after a configurable maximum number of pages
- Restricts crawling to the same hostname as the base URL
- Extracts:
  - page URL
  - heading (`h1`, fallback to `h2`)
  - first paragraph (`main p`, fallback to first `p`)
  - outgoing links
  - image URLs
- Outputs a sorted JSON report

## Requirements

- Node.js 18+ (uses built-in `fetch`)
- npm

## Installation

```bash
npm install
```

## Usage

Run the crawler with:

```bash
npm start -- <baseURL> <maxConcurrency> <maxPages>
```

Example:

```bash
npm start -- https://example.com 5 100
```

Arguments:

- `baseURL`: Starting page for the crawl
- `maxConcurrency`: Maximum number of simultaneous fetches (must be > 0)
- `maxPages`: Maximum number of pages to crawl (must be > 0)

When finished, the crawler writes `report.json` in the project root.

## Output format

The generated `report.json` is an array of page objects sorted by URL:

```json
[
  {
    "url": "https://example.com/",
    "heading": "Example Domain",
    "first_paragraph": "This domain is for use in illustrative examples in documents.",
    "outgoing_links": ["https://www.iana.org/domains/example"],
    "image_urls": []
  }
]
```

## Run tests

```bash
npm test
```

## Notes

- `report.json` is ignored by git (`.gitignore`), so each run can generate a local report without creating repository noise.
