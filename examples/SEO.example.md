<!--
  Example SEO.md, fully filled in for a fictional SaaS called Refundly.
  Use it to calibrate the level of detail your own SEO.md needs.
  Vague sections produce vague content; specific sections produce content
  that reads like a human who knows the field wrote it.
-->

# SEO.md

## Product

- Name: Refundly
- One-liner: Refund and return management for small e-commerce brands, turning refund chaos into a 2-minute workflow.
- URL: https://refundly.example.com
- Category: e-commerce operations / returns management
- Does NOT do: shipping labels, warehouse management, chargeback disputes with banks. Never imply we handle chargebacks; we hand off to the merchant's PSP.

## Audience

- Who: founders and ops leads of Shopify/WooCommerce brands doing 100 to 5,000 orders per month, usually a team of 1 to 10.
- Stage: past first sales, drowning in support tickets, no dedicated ops hire yet.
- Sophistication: they know their store metrics cold (AOV, return rate) but have never heard of "reverse logistics". Never over-explain e-commerce basics; always explain logistics jargon.
- Out of scope: enterprise retailers with ERP integrations, dropshippers looking for tricks to deny legitimate refunds. Topics that only serve them get cut.

## Positioning & Voice

- Tone: practitioner to practitioner. Direct, concrete, numbers over adjectives. We say "refunds" not "reverse logistics solutions".
- Person: "you", informal.
- Banned words & patterns: em dash (U+2014), "game-changer", "seamless", "unlock", "supercharge", "in today's fast-paced world".
- Wedge vs competitors: built by a founder who ran a 3,000-order/month brand; competitors are logistics suites that treat refunds as an afterthought. We talk margin impact, they talk features.

## Market & Language

- Content language: en
- Target market: United States

## Conversion

- Money page: /demo
- Primary CTA: "See your refund leak in 15 minutes" (demo booking)
- Conversion event: booked demo; secondary: email capture via the refund-cost calculator
- Email infrastructure: Resend, list "tool-leads"

## Content System

- Framework: Next.js 15 App Router
- Content lives in: content/blog/*.mdx
- How to add a page: create content/blog/<slug>.mdx with frontmatter (title, description, publishedAt, keywords[]); the route and sitemap pick it up automatically.
- Editorial components:
  - Callout: `<Callout type="info" title="Watch out">One short paragraph.</Callout>` (types: info, warning, success)
  - Stats: `<Stats items="32%|of returns are preventable|Refund rate|average for apparel" />` (pairs of value|label)
- Build & validate: npm run build
- Publish mode: pr

## Editorial Rules

- Word floor: 1100 hard minimum, target 1200-1800. Never pad; cut the topic instead.
- Stats: only real numbers with a linked source (NRF, Shopify reports, academic studies). No source, no number.
- Linking: at least 1 internal link to a published post and 1 external source per piece.
- One primary keyword per piece, forever.
- Hook: title + first three sentences get a disproportionate share of the effort. Open with a hard number or a sacred cow, never a tepid generality.
- Batch dates: stagger publishedAt across a realistic past window; at most one piece dated today.
- Images: real screenshots when citing Shopify apps or tools; never AI-generated images.

## Keyword Strategy

- Seed keywords: return policy, refund policy generator, return rate, reduce returns, return fraud, exchange vs refund, restocking fee, return label cost, post purchase experience, RMA process
- Competitors: loopreturns.com, returngo.ai, aftership.com/returns
- Do not attack: "refund" (dictionary intent), "return policy" head term (owned by Shopify's own docs and TermsFeed), "amazon returns" (navigational).
- Money queries: "returns management software", "reduce return rate shopify", "return fraud prevention"

## Content Mix & Cadence

- Mix targets: 70% articles / 15% tools / 15% programmatic
- Cadence: 3 per week
- Programmatic batch cap: 10 pages per run

## Data Sources

- DataForSEO MCP: no
- Google Search Console: yes, property sc-domain:refundly.example.com
- Fallback: WebSearch and SERP heuristics for anything GSC cannot answer; estimated volumes flagged in the backlog.

## State

- Backlog: .seo/backlog.json
- Decision log: .seo/log.md
