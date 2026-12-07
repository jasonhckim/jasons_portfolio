---
layout: case-study
title: "Post-Purchase Sales Agent"
kind: "Lifecycle automation"
status: "Production"
date_label: "2024"
stack: "Python · Google Cloud Run · BigQuery · OpenAI GPT-4 · Gmail API · Shopify"
outcome: "An agent triggers on each Shopify order, scores thousands of SKUs, and emails a personalized line sheet within minutes — saving 15–30 minutes of manual follow-up per order with duplicate-safe delivery."
image: ""
image_alt: "A Shopify order webhook turning into a generated line-sheet PDF and delivered email"
placeholder: "Order webhook → generated line-sheet PDF and the delivered email"
description: "A post-purchase automation that emails wholesale customers a personalized line sheet within minutes of ordering, replacing manual follow-ups."
---

## Problem

Wholesale customers order through Shopify, but the sales team lacks capacity to
follow up with personalized recommendations before shipping — a missed window
for order add-ons and engagement. The system has to trigger automatically on
order events, build recommendations from thousands of SKUs, and deliver a
professional line sheet within minutes, with no human in the loop.

## Outcome

- **Automation:** eliminates manual follow-up emails, freeing the sales team for high-value work
- **Speed:** personalized line sheets arrive within minutes of order placement (vs. hours or days)
- **Scale:** handles unlimited concurrent orders with no linear cost increase
- **Consistency:** every customer gets a follow-up — duplicate-safe (max one email per customer per day)

Each follow-up saves ~15–30 minutes of manual work per order and opens add-on
revenue that timing would otherwise lose.

## How it works

1. **Trigger** — a Shopify order webhook hits a Cloud Run service.
2. **Guard** — extract the customer and order; skip if a duplicate email was already sent today.
3. **Recommend** — pull 365 days of purchase history from BigQuery and score unpurchased SKUs by tag similarity (deterministic), plus 5 push styles; return the top 25.
4. **Match** — filter to active Shopify products, group by style and color, and validate inventory.
5. **Compose** — render a PDF line sheet (Jinja2 → pdfkit/weasyprint) and generate the email body with GPT-4 (template fallback).
6. **Send** — deliver via the Gmail API, then log the send to prevent repeats.

<div class="appendix" markdown="1">

## Technical appendix

### System architecture

```
Shopify Order Webhook
    ↓
Cloud Run (order_email_webhook/main.py)
    ├─ extract customer + order, check duplicate log
    ├─ fetch 365-day purchase history from BigQuery
    ↓
Recommendation Engine (deterministic tag-similarity scoring, +5 push styles, top 25)
    ↓
Match to active Shopify products (group by style/color, validate inventory)
    ↓
Generate PDF line sheet (Jinja2 → pdfkit/weasyprint, image fallback)
    ↓
Generate email body (GPT-4, template fallback)
    ↓
Send via Gmail API → log email id + timestamp (block further sends today)
```

Supporting daily jobs: `shopify-products-sync` and `shopify-orders-sync` (to
BigQuery) and `ai_tagger/tag_products.py` (batch AI tagging for untagged stock).

### AI vs. deterministic logic

**AI (GPT-4)** writes the personalized email body — tone and warmth that are
hard to template — and tags products missing Shopify tags so they're
recommendable. **Deterministic logic** drives recommendations (tag-similarity
scoring: consistent, fast, explainable), PDF generation, and CSV-based duplicate
prevention. AI is reserved for content where nuance adds value; matching and
filtering stay deterministic for speed, cost, and reliability.

### Failure modes & safeguards

- **Invalid AI output:** email generation falls back to an HTML template; tagging skips failing products rather than blocking the pipeline.
- **Edge cases:** missing email → 400, no send; empty history or no matching products → skip with a logged reason; missing images → transparent placeholder; pdfkit failure → weasyprint fallback.
- **Data quality:** daily BigQuery syncs keep inventory current; the email log stops duplicate sends per customer per day.
- **Operational:** `DRY_RUN` / `TEST_MODE` route mail to a test address; failures are isolated per customer, not per batch.

### What I'd improve next

- Collaborative-filtering or embedding-based recommendations; a real A/B framework for content and algorithms.
- Live inventory checks instead of daily syncs; open/click tracking fed back into scoring.
- SMS/in-app fallback on bounce; cached templates by segment to cut GPT-4 calls; structured logging and dashboards.

</div>
