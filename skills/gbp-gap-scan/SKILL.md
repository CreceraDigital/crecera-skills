---
name: gbp-gap-scan
description: Competitive Google Business Profile category and service gap scan across several service types and cities. Pulls the top local listings from DataForSEO, scrapes each profile's Services menu with Firecrawl, and builds a gap matrix (XLSX), a prioritized summary (Markdown) and raw JSON. Use when asked for a "GBP gap scan", "what categories/services do competitors list that we don't", or a multi-market GBP comparison.
argument-hint: "Services: ... | Geographies: ... | Client: ... | Results per query: 10"
---

# GBP Category & Service Gap Scanner

Perform a competitive Google Business Profile category and service gap analysis for a local service business across multiple service types and geographies.

## Input

$ARGUMENTS

The input should follow this format:

```
Services: painter, drywall repair, cabinet painting
Geographies: Denver, Phoenix, Tampa
Client: Example Painting Co.
Results per query: 10
```

If any of these are missing, ask the user before proceeding.

## Workflow

Read the full reference doc before starting: [reference.md](reference.md) in this skill's folder. It has the exact API parameters, the Firecrawl extraction schema, city coordinates, normalization rules and the output schemas.

Then execute the workflow described there. The high-level steps are:

### Step 1 — Parse input
Extract the service categories, geographies, and client name from the user's input.

### Step 2 — Resolve geography coordinates
For each geography, get the latitude/longitude center point. Use well-known coordinates for major US cities. If unsure, use web search to confirm coordinates.

### Step 3 — Pull categories from DataForSEO
For each combination of service category × geography:
- Call `dataforSEO:business_data_business_listings_search` with the category, location coordinates, and `filters` to ensure the primary category matches
- Collect the top N results (default 10)
- Extract: business name, CID, primary category, additional categories, rating, review count, website/domain

Also search for the client by name to get their full category profile.

### Step 4 — Pull services from Firecrawl
For the client and each unique competitor (deduplicated by CID across all queries):
- Scrape `https://www.google.com/maps?cid={cid}` using Firecrawl with JSON extraction
- Extract all services with their service groups

Rate limit: add a 2-second delay between Firecrawl calls to avoid throttling. For large scans (50+ businesses), prioritize the client + top 15 competitors by review count.

### Step 5 — Build the gap matrix
Combine all data into a unified matrix:
- Rows: every unique category and service found across all businesses
- Columns: client + all competitors
- Mark X where a business has that category/service
- Flag GAPs where competitors have it but client doesn't
- Add a "frequency" column showing how many competitors use each category/service
- Add a "markets" column showing which geographies each category/service appears in

A gap is a candidate, not a recommendation. Only recommend adding a category or service the client genuinely offers; flag the rest for manual review.

### Step 6 — Generate outputs
Create three files:

1. **`gbp-gap-matrix-{client-slug}.xlsx`** — Full comparison matrix with:
   - Sheet 1: Category matrix (all geographies combined)
   - Sheet 2: Service matrix (all geographies combined)
   - Sheet 3: Gap summary (prioritized by frequency × market breadth)
   - Sheet 4: Per-geography breakdown
   - Sheet 5: Raw data (all businesses with all fields)

2. **`gbp-gap-summary-{client-slug}.md`** — Markdown summary with:
   - Top 10 category gaps ranked by frequency
   - Top 10 service gaps ranked by frequency
   - Cross-market gap patterns (gaps appearing in 3+ markets)
   - Recommended GBP updates (categories + services to add)
   - Website implications (service pages, schema types, FAQ topics)

3. **`gbp-raw-data-{client-slug}.json`** — Complete structured data for downstream processing

### Step 7 — Present results
Show the user the gap summary inline, then list the paths of the three files.
