<!--
  SEO.md is the SEO operating manual for this repository.
  The seo-init skill generates it by scanning your codebase and interviewing you,
  but hand-editing is first-class: this is a document, not a lock-in format.
  Every seo-* skill reads this file in full before taking any action.
  Fill every <angle bracket> prompt. Keep or delete the guidance comments as you like.
-->

# SEO.md

## Product

<!-- The skills must NEVER invent product facts. If it is not written here, it does not exist. -->

- Name: <product name>
- One-liner: <what it does, for whom, in one sentence>
- URL: <https://example.com>
- Category: <e.g. "refund management for e-commerce">
- Does NOT do: <scope limits, so content never overpromises>

## Audience

<!-- The ICP is the compass. If a topic does not serve this exact reader, it gets cut. -->

- Who: <role, company type, team size>
- Stage: <e.g. "pre-revenue solo founders", "ops teams of 5-50">
- Sophistication: <what they already know; what must never be over-explained>
- Out of scope: <audiences NOT to write for, and topics that only serve them>

## Positioning & Voice

- Tone: <e.g. "practitioner to practitioner, direct, concrete, zero fluff">
- Person: <"you", informal or formal>
- Banned words & patterns: em dash (U+2014, the classic AI tell), <add your own>
- Wedge vs competitors: <the angle nobody else can credibly copy>

## Market & Language

<!-- Drives all keyword research: location and language for volume data. -->

- Content language: <e.g. en>
- Target market: <e.g. United States>

## Conversion

- Money page: <e.g. /demo>
- Primary CTA: <e.g. "book a demo">
- Conversion event: <email capture | signup | booked call>
- Email infrastructure: <none, or the tool, e.g. "Resend + audience list">
  <!-- If present, the seo-tool skill may offer an optional email gate on tool RESULTS. -->

## Content System

- Framework: <e.g. Next.js 15 App Router>
- Content lives in: <e.g. content/blog/*.mdx>
- How to add a page: <exact convention: file location, frontmatter fields, slugs>
- Editorial components:
  <!-- Inventory every component content can use, each with an EXACT usage snippet.
       If there are none, write "plain markdown" and the skills will use GFM only. -->
  - <ComponentName>: `<ComponentName prop="value">text</ComponentName>`
- Build & validate: <e.g. npm run build>
- Publish mode: pr
  <!-- commit     = commit straight to the default branch (full autopilot)
       pr         = branch + pull request (recommended default)
       files-only = write files, never touch git -->

## Editorial Rules

<!-- These defaults are battle-tested on a live SaaS. Override deliberately, not casually. -->

- Word floor: 1100 hard minimum, target 1200-1800.
  <!-- Below the floor, pages tend to end up "Crawled - currently not indexed" in
       Search Console. Never pad to reach it: if the topic cannot fill 1100 useful
       words, cut the topic, not the standard. -->
- Stats: only real numbers with a linked source. No source, no number. Ever.
- Linking: every piece links to at least 1 internal page and 1 external source.
- One primary keyword per piece, forever. Two pieces on one keyword cannibalize both.
- Hook: the title and the first three sentences decide whether anything gets read.
  A disproportionate share of effort goes there.
- Batch dates: when shipping several pieces at once, stagger publishedAt over a
  realistic past window, varied times, at most one piece dated today.
- Images: real screenshots when citing third-party products; never AI-generated images.

## Keyword Strategy

- Seed keywords: <5-15 seeds along the customer journey>
- Competitors: <domains to watch and differentiate from>
- Do not attack: <head terms owned by giants; walls you will not climb as a young site>
- Money queries: <the 1-3 queries that matter most commercially>

## Content Mix & Cadence

- Mix targets: 70% articles / 15% tools / 15% programmatic
- Cadence: 3 per week
- Programmatic batch cap: 10 pages per run

## Data Sources

<!-- What keyword data can the skills use? Keep what applies, delete the rest.
     Setup instructions: "Hook up real keyword data" in the seo-md README.
     No DataForSEO account yet? https://app.dataforseo.com/?aff=225554
     (affiliate link that supports the project). -->

- DataForSEO MCP: <yes | no>
- Google Search Console: <yes + property | no>
- None: the skills degrade to WebSearch and SERP heuristics (Google autocomplete,
  People Also Ask, competitor sitemaps). Volumes become estimates and are flagged
  as such in the backlog.

## State

- Backlog: .seo/backlog.json
- Decision log: .seo/log.md
