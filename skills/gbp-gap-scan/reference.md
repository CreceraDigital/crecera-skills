# GBP Gap Scan — Reference Documentation

## Purpose

This tool performs competitive Google Business Profile (GBP) analysis for local service businesses. It answers: "What categories and services are my competitors using on GBP that I'm not?" The output feeds GBP optimization and the website build that backs it.

## Data Sources

### 1. DataForSEO Business Listings API (Categories)

**Tool:** `dataforSEO:business_data_business_listings_search`

This returns structured GBP data including primary category, all additional categories, category IDs, rating, review count, address, phone, website, and business description. It does NOT return the GBP "Services" menu — that requires scraping.

**Key fields in the response:**
- `title` — business name
- `cid` — Google Maps CID (used to construct the Maps URL for scraping)
- `category` — primary GBP category (human readable)
- `category_ids` — all categories as machine-readable slugs
- `additional_categories` — all additional categories (human readable)
- `rating.value` — star rating
- `rating.votes_count` — number of reviews
- `url` / `domain` — business website
- `address_info` — structured address
- `is_claimed` — whether the GBP is verified

**Querying strategy:**

For each service category + geography combination, make a call like:

```
categories: ["painter"]
filters: [["category", "=", "Painter"]]
location_coordinate: "41.8781,-87.6298,25"
limit: 10
is_claimed: true
order_by: ["rating.votes_count,desc"]
```

The `filters` parameter is critical — without it, DataForSEO returns ANY business that has the category anywhere (including plumbers who list "painter" as an additional category). The filter `["category", "=", "Painter"]` restricts to businesses where that's the PRIMARY category.

**Category filter values must match exactly** — use title case as Google displays it. Common painting categories:
- "Painter"
- "Painting contractor"
- "Painting"

For other trades, discover the exact category names by first running a query WITHOUT the filter, examining what primary categories appear, then filtering.

**To find the client specifically:**

```
title: "Example Painting Co."
categories: ["painter"]
location_coordinate: "41.8781,-87.6298,50"
limit: 5
```

The `title` parameter searches within business names.

### 2. Firecrawl Scraping (Services)

**Tool:** `firecrawl-mcp:firecrawl_scrape`

The GBP "Services" section is only available by scraping the actual Google Maps profile page. We use the CID from DataForSEO to construct a direct URL.

**URL format:** `https://www.google.com/maps?cid={cid}`

**Scrape configuration:**

```json
{
  "url": "https://www.google.com/maps?cid=0000000000000000000",
  "formats": ["json"],
  "jsonOptions": {
    "prompt": "Extract all services listed under the Services section of this Google Business Profile. Include the service group name and individual service name for each.",
    "schema": {
      "type": "object",
      "properties": {
        "business_name": { "type": "string" },
        "services": {
          "type": "array",
          "items": {
            "type": "object",
            "properties": {
              "service_group": { "type": "string" },
              "service_name": { "type": "string" }
            }
          }
        }
      }
    }
  },
  "location": { "country": "US" },
  "waitFor": 8000
}
```

**Important notes:**
- Set `waitFor: 8000` minimum — Google Maps is JS-heavy and needs time to render
- Set `location.country: "US"` to get US-localized results
- Firecrawl may timeout occasionally — retry once, then skip and note the business as "services unavailable"
- Rate limit to ~1 request per 3 seconds to avoid throttling
- Some businesses have no services listed — this is normal, record as empty array

## Geography Coordinates

Common US city coordinates for the `location_coordinate` parameter (latitude,longitude,radius_km):

```
Chicago:           41.8781,-87.6298,25
St. Louis:         38.6270,-90.1994,25
Detroit:           42.3314,-83.0458,25
Kansas City MO:    39.0997,-94.5786,25
Nashville:         36.1627,-86.7816,25
Brevard County FL: 28.2639,-80.7214,40
New York:          40.7128,-74.0060,20
Los Angeles:       34.0522,-118.2437,30
Houston:           29.7604,-95.3698,30
Phoenix:           33.4484,-112.0740,30
Dallas:            32.7767,-96.7970,25
Atlanta:           33.7490,-84.3880,25
Denver:            39.7392,-104.9903,25
Seattle:           47.6062,-122.3321,20
Miami:             25.7617,-80.1918,25
Boston:            42.3601,-71.0589,20
Minneapolis:       44.9778,-93.2650,25
Portland OR:       45.5152,-122.6784,20
San Diego:         32.7157,-117.1611,25
Tampa:             27.9506,-82.4572,25
```

If a geography isn't listed, search the web for "{city} latitude longitude" to get coordinates. Use a radius of 25km for most cities, 40km for counties/sprawling areas, 20km for dense metro cores.

## Data Processing Logic

### Deduplication

Businesses may appear across multiple service category queries in the same geography. Deduplicate by CID — each unique CID should only appear once in the final dataset, but track WHICH queries surfaced them (useful for understanding which search terms a competitor ranks for).

### Category Normalization

Google's category naming is mostly consistent, but watch for variants:
- "Handyman/Handywoman/Handyperson" should be normalized to "Handyman"
- "Electric generator shop" and "Generator shop" are different categories — keep both
- Categories are case-sensitive in the data but should be compared case-insensitively

### Service Normalization

Services are free-text entered by business owners, so expect variants:
- "Interior Painting" vs "Interior painting" vs "Interior House Painting"
- Normalize by lowercasing and trimming, but present in original case
- Group by `service_group` when available

### Gap Classification

A **category gap** exists when:
- 1 or more competitors have the category AND the client does not

A **service gap** exists when:
- 1 or more competitors list the service AND the client does not

Priority ranking for gaps:
1. **Frequency** — how many competitors have it (more = higher priority)
2. **Market breadth** — how many geographies the gap appears in (cross-market gaps are universal updates)
3. **Relevance** — is the service actually something the client offers but hasn't listed? (flag for manual review)

### Cross-Market Analysis

When scanning multiple geographies, track which gaps appear in each market. Gaps that appear in 3+ markets are "universal" and should be the first GBP updates. Market-specific gaps may reflect regional service differences.

## Output Schema

### Gap Summary Markdown Structure

```markdown
# GBP Category & Service Gap Analysis
## {Client Name} — {Date}

### Scan Parameters
- Service categories researched: {list}
- Geographies: {list}
- Total competitors analyzed: {count}
- Total unique categories found: {count}
- Total unique services found: {count}

### Category Gap Summary
| Priority | Category | Type | Gap Frequency | Markets | Used By |
|----------|----------|------|---------------|---------|---------|

### Service Gap Summary
| Priority | Service | Service Group | Gap Frequency | Markets | Used By |
|----------|---------|---------------|---------------|---------|---------|

### Cross-Market Patterns
Categories/services that appear as gaps in 3+ markets...

### Recommended GBP Updates
#### Immediate (high frequency, multi-market)
#### Secondary (moderate frequency)
#### Consider (low frequency, single market)

### Website Implications
- Service pages to create: {list}
- Schema types to implement: {list}
- FAQ topics to generate: {list}
```

### Raw JSON Structure

```json
{
  "scan_metadata": {
    "client_name": "Example Painting Co.",
    "scan_date": "YYYY-MM-DD",
    "categories_searched": ["painter", "drywall repair", "cabinet painting"],
    "geographies": [
      { "name": "Chicago", "coordinates": "41.8781,-87.6298,25" }
    ]
  },
  "client": {
    "name": "Example Painting Co.",
    "cid": "0000000000000000000",
    "primary_category": "Painter",
    "additional_categories": ["Painting contractor", "Dry wall contractor"],
    "services": [
      { "service_group": "Painting Services", "service_name": "Interior Painting" }
    ],
    "rating": 4.8,
    "reviews": 120
  },
  "competitors": [
    {
      "name": "Competitor A",
      "cid": "1111111111111111111",
      "primary_category": "Painter",
      "additional_categories": [...],
      "services": [...],
      "rating": 4.8,
      "reviews": 360,
      "found_in_queries": ["painter"],
      "found_in_markets": ["Chicago"]
    }
  ],
  "category_gaps": [
    {
      "category": "Carpenter",
      "type": "additional",
      "frequency": 4,
      "markets": ["Chicago"],
      "used_by": ["Competitor B", "Competitor C", "Competitor D", "Competitor E"]
    }
  ],
  "service_gaps": [
    {
      "service": "Cabinet Painting",
      "service_group": "Finishing",
      "frequency": 1,
      "markets": ["Chicago"],
      "used_by": ["Competitor C"]
    }
  ]
}
```

## Error Handling

- **DataForSEO empty results:** If a category returns no results for a geography, note it and continue. The category name may not match Google's exact naming — try variants (e.g., "Painter" vs "Painting contractor").
- **Firecrawl timeouts:** Retry once with `waitFor: 12000`. If still failing, skip the business and note "services unavailable" in the output.
- **Client not found:** If the client doesn't appear in DataForSEO results by name, try searching by domain or expanding the search radius. If still not found, ask the user for the client's Google Maps URL or CID.
- **Rate limits:** Space DataForSEO calls 1 second apart, Firecrawl calls 3 seconds apart. For large scans, process in batches of 10.

## How the Output Feeds the Website

The gap analysis output maps to the website build:

1. **GBP Optimization** — Add missing categories and services to the client's GBP
2. **Service Pages** — Each service gap = a potential service page (e.g., "Cabinet Painting in Chicago")
3. **Schema Markup** — Map categories to LocalBusiness types; map services to Service schema with areaServed
4. **FAQ Generation** — Service gaps suggest FAQ topics ("Do you offer cabinet painting?")
5. **Strategic Content** — Cross-market gaps inform city-specific landing pages
