---
name: gbp-audit
description: Audit a local business's Google Business Profile(s) against top local competitors. Scrapes the client's profiles and the top Maps results per metro, finds missing and junk categories and services, checks review velocity, and outputs a client-ready XLSX checklist, a Markdown report and a JSON file. Use when asked to "audit the GBP", "GBP category audit", "which GBP categories should we add", or "benchmark our Google Business Profile against competitors".
---

# GBP Audit — Google Business Profile Category & Services Audit

Scrape, audit, and benchmark a business's Google Business Profile(s) against top local competitors. Produces a gap analysis showing which GBP categories and services to add, ranked by competitive priority. Outputs a client-ready XLSX workbook, a Markdown report and a JSON file that can feed a website build.

## What This Skill Produces

| Deliverable | Contents | Purpose |
|-------------|----------|---------|
| XLSX Workbook | 5 sheets: GBP inventory, competitor categories, recommendations checklist, before/after summary, category matrix | Client review + sign-off |
| Markdown Report | Same content as XLSX in readable format | Quick share / copy-paste |
| `gbp-audit-[slug].json` | Structured GBP data + recommendations | Input for service pages, schema and the site build |

---

## Prerequisites

- **Apify MCP** (`actors-mcp-server`) — for Google Maps scraping
- **Playwright MCP** — for GBP services extraction (Phase 4)
- **DataForSEO MCP** (optional) — review history for Phase 3.5; the Apify scrape can stand in
- **Python** — `python` with `openpyxl` installed

---

## Workflow

### Phase 0: Input Collection

Ask the user for:

1. **Business name** — as it appears on GBP (e.g., "Brightline Painting Co.")
2. **Primary service type** — used for competitor searches (e.g., "painter", "plumber", "HVAC contractor")
3. **GBP URLs** — Google Maps short URLs (`maps.app.goo.gl/...`) or full URLs, one per line
   - If only city/name is known, ask for city + state and use search in Phase 1
4. **Output directory** — where to save files (default: current working directory)
5. ⛔ **Which address VERIFIED each profile** (and whether it is hidden). Google treats the verifying address as the business's address whether or not customers see it, so it is the NAP for every citation — even when the client "targets" another city. It is often not visible on the listing and lives only in the owner's memory from setup; five minutes on the phone beats a week of citation work pointed the wrong way.
6. **Recent sensitive edits** — any address, name or primary-category change in the last 60 days, and whether a re-verification is pending. Category and service work waits 1–2 weeks after a sensitive edit.
7. **Baseline rank grid** — has a local rank grid (geogrid) been run for the main terms? If not, run it before recommending any change.

Store as `audit_config`:
```json
{
  "business_name": "Brightline Painting Co.",
  "service_type": "painter",
  "gbp_urls": ["https://maps.app.goo.gl/..."],
  "output_dir": "."
}
```

---

### Phase 1: GBP Profile Scrape

**Resolve short URLs first** if `maps.app.goo.gl` links are provided:

```bash
curl -sIL "[short_url]" | grep -i "^location:" | tail -1
```

Extract the full `https://www.google.com/maps/place/...` URL from the Location header.

**Scrape all profiles** using the Apify `agents/google-maps-business` actor:

```
Actor: agents/google-maps-business
Input:
  startUrls: [array of full Google Maps URLs]
  language: "en"
  country: "US"
```

**Extract per profile:**
- `title` — GBP name
- `address` — full address
- `city` / `district` — market location
- `phone` — primary phone
- `categories` — all listed categories (array)
- `categoryName` — primary category
- `totalScore` — rating
- `reviewsCount` — review count
- `description` — GBP description
- `website` — linked URL

Store as `profiles[]` array.

Report: "Scraped X GBP profiles. Found [category counts]."

---

### Phase 2: Competitor Category Audit

For each **unique metro** in the profiles (group a city and its adjacent suburb as one search):

Run a Google Maps search via the same Apify actor:

```
Actor: agents/google-maps-business
Input:
  searchTerms: ["[service_type] [city] [state]"]
  language: "en"
  country: "US"
  maxItems: 10
```

Run all metro searches in parallel (async: true), then collect results.

**For each competitor result, extract:**
- `title` — competitor name
- `totalScore` — rating
- `categories` — all categories
- `categoryName` — primary category

Store as `competitors[metro][]` array. Filter out the client's own profiles from results.

---

### Phase 3: Category Gap Analysis

#### Step 1 — Build category frequency map

For each metro, count how many competitors use each category:

```
competitor_category_frequency[metro][category] = count
```

#### Step 2 — Cross-market gap matrix

For each unique category found across all competitor data:
- Count how many client GBP profiles already have it
- Count how many competitor metros use it
- Flag as missing if competitors use it but client doesn't

#### Step 3 — Per-profile recommendations

⛔ **Categories are a relevance filter, not a stack.** A profile with one accurate category and strong reviews beats a profile with nine; irrelevant categories dilute relevance and get reported. Category count is never a priority signal on its own. A category is recommended only when ALL of: (a) the business genuinely does that work, (b) there is credible evidence of it on the site — a page or a substantial section (Google reads the website and the wider web to validate what the business is; a dedicated page per category is the house preference, not a Google requirement; services need only a listing), and (c) the top-ranking competitors for that intent use it. Filter competitor frequency the same way — keyword-stuffed competitor profiles inject junk gaps (an unfiltered audit can easily surface 20+ of them).

For each client GBP profile:
- List current categories
- List recommended additions, sorted by:
  1. **Core** — the category that names what the business IS, missing from the profile (e.g. a painter lacking `Painter`), and every category the top-3 pack listings share that the client does and has a page for
  2. **High** — page-backed category used by competitors in this specific metro
  3. **Medium** — page-backed category used by competitors in other metros
- List **removals**: categories the business does not do, or that no page backs (stage them; see Notes)
- Calculate projected category count after additions (max 10) — a lower count with every category page-backed is the goal, not a higher count

#### Step 4 — Priority scoring

```
Priority score = (competitor_frequency / total_competitors) × metro_relevance_weight
```

Where `metro_relevance_weight` = 1.5 if the category is used in THIS metro, 1.0 if only in other metros.

---

### Phase 3.5: Reviews — count AND velocity

Pull each client profile's and each top-3 competitor's recent reviews (DataForSEO `business_data/google/reviews/task_post` by CID, depth 100, or the Apify scrape from Phase 1) and record per profile: total, rating, **reviews in the last 90 / 180 / 365 days**, the date of the newest review, and the span of the last 10. **Velocity is the metric** — a profile with 80 reviews and none in six months is behind a competitor with 40 arriving weekly, and velocity is what moves the "near me" terms. Flag any profile with **zero reviews in 90 days** as the #1 gap regardless of what the category audit says. Recommend the review system as a deliverable, not a note: the same neutral request to **every** genuine customer the same day by text with the direct link, one named owner of the send, a 3-day follow-up, automated at job-complete. ⛔ **No gating** — no "ask how it went first" filter, no choosing reviewers by account history, no incentives, no prescribed wording; Google's contribution policy prohibits selectively soliciting positive reviews. Cadence is an operational target for representative feedback, not a documented ranking threshold.

### Phase 4: GBP Services Audit (Playwright)

**Goal:** Extract the 30+ individual services listed inside each GBP profile. Services are keyword coverage on the profile; they do NOT decide how many website pages to build; page count should follow search intent.

For each client GBP profile, use Playwright to navigate to the full Google Maps URL and extract the services:

```
1. browser_navigate to the Google Maps URL
2. browser_wait_for: 5000ms (allow JS to render)
3. browser_snapshot — inspect the DOM
4. Look for the Services section (typically under "From the business" or "Services" tab)
5. If services panel exists: extract all service names grouped by category
6. If services are behind a "See all" button: browser_click to expand, then re-snapshot
```

**Expected output structure:**
```json
{
  "gbp_name": "Brightline Painting Co. - Denver",
  "services": {
    "Painting": ["Interior painting", "Exterior painting", "Cabinet painting", "Deck staining"],
    "Drywall": ["Drywall installation", "Drywall repair", "Ceiling repair"],
    "Gutter Services": ["Gutter cleaning", "Gutter repair", "Gutter guard installation"]
  },
  "total_service_count": 12
}
```

If Playwright fails to extract services (Google Maps is JS-heavy and may block):
- Note which profiles need manual services audit
- Provide the direct GBP dashboard URL: `business.google.com`
- Output a services input template for the user to fill in manually

---

### Phase 5: Export

#### Markdown Report

```markdown
# [Business Name] — GBP Category Audit
**Date:** [date]
**Prepared by:** [Your name or agency]

## Current GBP Inventory
[table: #, GBP Name, City, Primary Category, All Categories, # Cats, Reviews]

## Competitive Landscape
[per-market competitor tables]

## Cross-Market Gap Summary
[missing categories table with priority]

## Recommendations by Profile
[per-profile checklists with Add: items]

## Before/After Summary
[table: GBP, Before, After, Key Additions]

## Next Steps
1. Client reviews and approves category additions
2. Update all GBPs with approved changes
3. GBP services audit (if not extracted automatically)
4. Build or update the website pages that back each approved category
```

Save as: `[BusinessSlug]-GBP-Audit-[YYYY-MM].md`

#### XLSX Workbook

Generate using Python + openpyxl. 5 sheets:

**Sheet 1 — GBP Inventory**
- Columns: #, GBP Name, City, Primary Category, All Categories, # Cats, Reviews
- Color code: red = ≤1 category, amber = 2-3 categories, white/blue = 4+
- Freeze row 3

**Sheet 2 — Competitor Categories**
- Grouped by metro with colored market headers
- Bold/highlight categories the client doesn't have (★ suffix)

**Sheet 3 — Recommendations Checklist**
- Columns: GBP Profile, City, Category to Add, Priority, Approved? (dropdown: Yes/No/Review), Notes
- Color: red = critical, amber = high, green = medium
- Data validation dropdown on Approved column
- Freeze row 3

**Sheet 4 — Before/After Summary**
- Counts table + cross-market gaps table
- Color code before/after counts

**Sheet 5 — Category Matrix**
- Rows = all categories, Columns = all GBP profiles
- Green cell = has it, amber cell = recommended add, grey = N/A
- Count column showing # profiles with each category

Save as: `[BusinessSlug]-GBP-Audit-[YYYY-MM].xlsx`

#### JSON Output

```json
{
  "business_name": "Brightline Painting Co.",
  "service_type": "painter",
  "audit_date": "YYYY-MM-DD",
  "locations": [
    {
      "gbp_name": "Brightline Painting Co.",
      "city": "Denver",
      "state": "CO",
      "address": "123 Example St, Denver, CO 80202",
      "phone": "+15555550100",
      "website": "https://example.com/locations/denver/",
      "primary_category": "Painter",
      "current_categories": ["Painter", "Painting", "Dry wall contractor"],
      "recommended_categories": ["Painting contractor"],
      "recommended_removals": [],
      "services": {
        "Painting": ["Interior painting", "Exterior painting", "..."],
        "Drywall": ["..."]
      },
      "rating": 4.9,
      "reviews": 48,
      "reviews_last_90_days": 6
    }
  ],
  "category_gaps": [
    {
      "category": "Painting contractor",
      "affects_profiles": ["Denver", "..."],
      "priority": "high",
      "competitor_frequency": "4/5 markets"
    }
  ]
}
```

Save as: `[BusinessSlug]-GBP-Audit-[YYYY-MM].json`

The JSON carries everything a website build needs per location: business name, city/state, primary and secondary categories, services per category, phone and address (for schema markup).

---

## Error Handling

| Scenario | Recovery |
|----------|----------|
| Short URL doesn't resolve via curl | Try `curl -L` with redirect follow; or ask user for full Maps URL |
| Apify actor returns 0 items | Short URLs failed — resolve manually, retry with full URLs |
| Playwright can't extract services | Note profiles needing manual audit; provide GBP dashboard link |
| Competitor search returns client's own profiles | Filter by matching phone number or name |
| Profile has no reviews count | Set to "—"; don't treat as error |
| Metro has < 3 competitors returned | Note thin competitive data; use cross-metro recommendations instead |

---

## Notes on GBP Category Limits

- GBP allows **maximum 10 categories** per profile
- The primary category cannot be changed without risk of ranking impact — always confirm with client before changing primary; expect re-verification; do it on its own
- Adding categories does not remove existing ones — recommendations are additive first
- Some categories require Google verification before they appear (e.g., "General contractor")
- Category names must match Google's exact taxonomy — use Google's GBP dashboard autocomplete to confirm exact names
- Primary = the one thing a searcher types when they need what the business does (specific and winnable given review count); secondaries = everything the business legitimately does. When no exact category exists, **re-theme**: closest genuine category on the GBP, category term in the page URL and once in the H1, the real search term in the title and body.

## GBP edit doctrine (every recommendation ships with this sequence)

Google reacts to disruption, not untidiness. On a profile that ranks, churn is the risk.
1. **Add before you remove.** Add missing categories/services first so the profile is never thin; remove junk after.
2. **Small batches.** ~5 services at a time, a couple of days apart, 2–3 batches a week. Removals 15–20 a week, in order: location-modified and "near me" service names → "cheap"/"affordable" modifiers → plain variations.
3. **Add, don't rearrange.** Services are one shared list under all categories; "moving" one is a delete + re-add. Leave what is there; add the missing ones in their correct category.
4. **Never stack sensitive edits.** Address, business name and primary category each go alone; wait 1–2 weeks before category/service work; expect re-verification and treat it as the process working.
5. **Address moves are proof-first.** Lease, signage, state filing, insurance, IRS address change assembled BEFORE the edit; website + schema updated to the new address first; always edit the same listing, never create a new one (that is what keeps the reviews attached). Virtual offices, coworking and day-rental addresses are the top suspension triggers; one profile per legal entity per location.
6. **No city names in service NAMES** — an anti-spam convention (it creates duplicate services and reads as stuffing), not a published Google restriction; the city goes once in the description. No keywords added to the business name unless they are the registered trading name (that one IS policy).
7. **Expect a 2–4 week wobble** after edits. Do not reverse, do not stack; check GBP calls and direction requests held before treating a grid dip as real.
8. Every batch gets a dated line in the client change ledger so it can be lined up against the rank grid.
