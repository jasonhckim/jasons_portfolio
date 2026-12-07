---
title: "Build vs. buy: a Shopify CRO analyzer that runs for under $1 a month"
description: "The CRO audit that drove results at People's Design took hours by hand. Here's why I automated it myself instead of paying $200–500 a month for a SaaS tool."
date: 2025-12-08
---

Conversion-rate optimization isn't mysterious. It's mostly a diagnostic
discipline: pull the data across products, customers, traffic, and marketing;
find the specific leaks; write testable hypotheses. At **People's Design** that
discipline helped lift online revenue 20% and cut bounce rate 15%. The catch is
that each audit was hours of manual data-pulling before the thinking could even
start.

The market's answer is a monthly SaaS subscription, usually $200–500. I built
the audit instead, as a small cloud function that reads the Shopify Admin API
and emails a structured report. It replaces 4–8 hours of manual analysis with a
run of about five minutes, and it costs **under $1 a month** to operate.

The decision I'm most happy with is what I *didn't* use: an LLM. It's tempting
to wire a language model into everything right now. But store diagnostics are
structured data and well-understood statistics — conversion rates, CLTV,
abandonment, segmentation. Those want deterministic, auditable rules, where the
same inputs always produce the same outputs and there's no per-run API cost. A
language model would have multiplied the cost, pushed past the function's time
limit, and made results harder to trust. AI earns its place where there's
genuine ambiguity; a CRO report mostly isn't that.

Two honesty notes. First, build-vs-buy only tips toward *build* because I can
maintain it — a subscription you don't have to babysit is the right call for
most teams. Second, when I show the report format, the example figures are from
a synthetic test store, not a client result; the real client outcome here is the
People's Design revenue and bounce-rate work above.

The broader point: when a workflow is repetitive, structured, and well-defined,
owning a small piece of software beats renting a big one.
