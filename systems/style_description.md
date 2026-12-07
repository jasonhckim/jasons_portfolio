---
layout: case-study
title: "Product Description Generator"
kind: "Catalog automation"
status: "Production"
date_label: "2024"
stack: "Python · Google Cloud Run · GPT-4o Vision · Google Sheets API · Shopify API · PyMuPDF"
outcome: "GPT-4o vision drafts SEO titles, descriptions, and structured attributes into an editable Google Sheet — a 50-product catalog drops from 4–8 hours to 5–10 minutes (95%+ faster) at a few cents per catalog."
image: ""
image_alt: "A PDF catalog page transformed into a generated Google Sheet of titles and attributes"
placeholder: "PDF catalog page → generated Google Sheet of titles & attributes"
description: "An AI catalog tool that turns PDF line sheets into SEO-optimized product titles, descriptions, and marketplace attributes — 95%+ faster than manual copywriting."
---

## Problem

Wholesale manufacturers produce hundreds of new styles per season, each needing
an SEO title (32–45 chars), a 300–350-character description, structured
attributes (fabric, silhouette, neckline, sleeve, length), and marketplace-
specific formatting for Faire, FashionGo, and Shopify. Manual copywriting runs
5–10 minutes per product — 4–8 hours for a 50-product catalog of repetitive work.

## Outcome

- **Time:** 4–8 hours → 5–10 minutes per 50-product catalog (**95%+ reduction**)
- **Consistency:** 100% adherence to character limits and required fields
- **Throughput:** ~50 products in 10–15 minutes
- **Cost:** ~$0.02–0.05 per catalog (OpenAI API + Cloud Run)

AI-generated descriptions match or exceed manual quality for factual B2B copy,
scale to 200+ products without extra staffing, and drop straight into the
existing Google Sheets + Shopify workflow — with a human review layer preserved.

## How it works

1. **Extract** — PyMuPDF pulls text and images per page from a PDF catalog and parses style numbers (DZ/HF regex); pages without images are skipped.
2. **Generate** — GPT-4o vision analyzes each product image, cross-references the PDF text, and returns a title, description, and attributes (3 retries with JSON fallback).
3. **Validate & format** — deterministic rules enforce character limits, fill missing attributes with "N/A", and map attributes to each marketplace schema.
4. **Write** — results land in an editable Google Sheet (main tab, Designer tab, Faire marketplace tab) with editors added.
5. **Sync (optional)** — a separate service matches products by style number and updates Shopify titles and descriptions.

<div class="appendix" markdown="1">

## Technical appendix

### System architecture

```
PDF Catalog (Google Drive)
    ↓
PDF Processor — extract text+images, parse style numbers, skip imageless pages
    ↓
AI Description Generator — GPT-4o vision + PDF cross-reference, 3 retries w/ JSON fallback
    ↓
Validation & Formatting — enforce 250–350 chars, fill N/A, map to marketplace schema
    ↓
Google Sheets Writer — main + Designer + Faire tabs, transfer ownership, add editors
    ↓
Shopify Sync (optional) — find by SKU, update title + description via API
```

Deployed as Cloud Run services (PDF processor + Shopify sync), triggered
manually or via Cloud Scheduler, authenticated with a service account.

### AI vs. deterministic logic

**AI (GPT-4o vision)** generates titles and descriptions and infers attributes
from images, prioritizing image evidence over inconsistent PDF text — work that
needs visual understanding of construction and B2B tone. **Deterministic logic**
handles PDF extraction, style-number regex, character-limit validation, schema
mapping, and sheet formatting — exact rules that must not vary. AI generates;
deterministic logic validates and formats.

### Failure modes & safeguards

- **Invalid AI output:** regex extraction if function calling fails; 3 retries with backoff; default "N/A" for missing fields; truncate to 349 / pad to 250 chars.
- **Edge cases:** skip imageless pages and failed PDFs; fall back to a blank sheet if the template copy fails; continue the batch on a single failure.
- **Data quality:** images override text; AI omits rather than assumes unclear features.
- **Human review layer:** all output is written to editable Sheets (never straight to Shopify), with explicit "Edit Title/Description" override columns.

### What I'd improve next

- Fine-tune on brand examples, add attribute confidence scores, and A/B test prompts.
- Pre-write validation layer, dead-letter queue for failed products, and a cost/latency dashboard.
- Multi-PDF batches, Slack/email notifications, description version control, and more marketplace rules.

</div>
