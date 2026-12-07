---
layout: case-study
title: "Shopify CRO Analyzer"
kind: "CRO diagnostics · People's Design"
status: "Production"
date_label: "2024"
stack: "Python · Google Cloud Functions · Shopify Admin API · Gmail API · Secret Manager"
outcome: "Automated store audits that replace 4–8 hours of manual analysis with a 5-minute report — the repeatable version of the CRO work that lifted People's Design online revenue 20% and cut bounce rate 15%."
image: ""
image_alt: "Revenue and bounce-rate trend alongside a sample CRO report"
placeholder: "Revenue / bounce-rate trend and a sample CRO report page"
description: "An automated Shopify CRO analyzer that turns a 4–8 hour manual store audit into a 5-minute report across products, orders, customers, traffic, and marketing."
---

## Problem

E-commerce stores need regular performance diagnostics to find conversion
bottlenecks, but manual analysis is slow and error-prone. At **People's Design**,
data-driven CRO work across Shopify, Amazon, and Coupang lifted online revenue
**20%** and cut bounce rate **15%** — but each audit meant hours of manual data
pulling. This system makes that audit repeatable: it aggregates data across
products, customers, traffic, and marketing channels, quantifies pain points,
and generates testable hypotheses for non-technical stakeholders.

## Outcome

- **Time:** 4–8 hours → ~5 minutes per analysis cycle
- **Cost:** under $1/month to run vs. $200–500/month for SaaS alternatives
- **Coverage:** all products, orders, and customers (not just samples)
- **Frequency:** can run daily instead of monthly

The report consistently surfaces inventory issues early and prioritizes
optimization work with quantified impact.

<div class="callout" markdown="1">
**Illustrative example output (synthetic store — not a client result):** on a
test store the analyzer flagged 15 products under 1% conversion, mobile AOV 40%
below desktop, and 72% cart abandonment. These figures demonstrate the report
format; they are not measured client outcomes.
</div>

## How it works

1. **Trigger** — Cloud Scheduler calls the function on a daily or monthly cadence.
2. **Fetch** — a rate-limit-aware Shopify client pulls products, orders, and customers with pagination and backoff.
3. **Analyze** — specialized analyzers score traffic, products, carts, customers, and marketing (conversion, CLTV, abandonment, segmentation).
4. **Recommend** — rule-based templates turn thresholds into concrete suggestions (e.g. abandonment > 60% → cart-recovery automation).
5. **Deliver** — an HTML report is emailed via the Gmail API; execution status is returned.

<div class="appendix" markdown="1">

## Technical appendix

### System architecture

```
Shopify Admin API
    ↓
ShopifyAPIClient (retry + backoff, rate-limit + pagination handling)
    ↓
CROAnalyzer (orchestrates the pipeline)
    ├─ TrafficAnalyzer   — source attribution, bounce, device
    ├─ ProductAnalyzer   — conversion, inventory, pricing
    ├─ CartAnalyzer      — abandonment, checkout drop-off, cart value
    ├─ CustomerAnalyzer  — segmentation, CLTV, repeat purchase
    └─ MarketingAnalyzer — channel performance, ROI/ROAS
    ↓
ReportGenerator (text/HTML/JSON + A/B suggestions)
    ↓
EmailSender (Gmail API, service-account auth)
```

### AI vs. deterministic logic

This system is **deterministic by design**. All aggregation, metric
calculation, segmentation (VIP = top 10% by revenue), and health scoring use
auditable rules — same inputs, same outputs, no API latency or cost. The
"improvement suggestions" are rule-based templates, **not LLM calls**: full AI
integration would raise cost 10–100×, push past the function time limit, and
reduce predictability, while Shopify's structured data doesn't need AI
interpretation. Natural-language summaries and anomaly detection are the places
AI could be added later.

### Failure modes & safeguards

- **Invalid API responses:** retry with exponential backoff (5 attempts, max 10s); respects `Retry-After`.
- **Missing data:** sections degrade to "insufficient data" rather than crashing; conservative labeled estimates where views are unavailable.
- **Edge cases:** zero-order stores default to a neutral 50/100 health score; pagination handles 10k+ product catalogs.
- **Email failures:** Gmail errors are caught and logged; the function still reports status.
- **Timeouts:** configurable 90-day window, progress logging, 512MB allocation.

### What I'd improve next

- Connect Shopify Analytics (Plus), Google Analytics, and Facebook Pixel for accurate traffic and channel attribution.
- LLM executive summaries, time-series anomaly detection, and predictive CLTV.
- Cohort analysis, caching (Redis), incremental runs, and multi-store parallelism.
- Interactive dashboards, Slack/Teams delivery, PDF export with charts, and historical trend tracking.

</div>
