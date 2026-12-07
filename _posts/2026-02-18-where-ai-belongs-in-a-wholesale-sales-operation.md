---
title: "Where AI belongs in a wholesale sales operation — and where it doesn't"
description: "Across every system I've shipped, the same line keeps showing up: AI for understanding and generation, deterministic code for anything that has to be reliable."
date: 2026-02-18
---

After building a handful of production systems for wholesale and DTC, I've
stopped asking "where can I add AI?" and started asking "what's the smallest
part of this that actually needs it?" The answer is consistent, and it's a line,
not a switch.

**AI goes where the work is understanding or generation:**

- Turning one product photo into model shots, colorways, and ghost-mannequin
  images — visual understanding of a garment that can't be scripted.
- Writing a catalog's worth of titles and descriptions from product images.
- Drafting the warm, personalized body of a post-purchase email.

**Deterministic code goes where the work has to be reliable:**

- Orchestrating jobs, retries, and status — predictable, debuggable, cheap.
- Validating every output against character limits, dimensions, and schemas.
- Scoring product recommendations so the same customer and history always give
  the same result, traceable to the tags that produced it.
- Preventing duplicate sends, enforcing access, mapping to marketplace formats.

The pattern underneath: **AI proposes, deterministic logic disposes.** The model
generates a candidate; plain code decides whether it's allowed to ship. That
split is why these systems can run unattended without quietly doing something
expensive or embarrassing.

It also keeps costs honest. Language and vision model calls are the pricey,
variable part of any pipeline, so I reserve them for the step that genuinely
needs judgment and let fast, free, deterministic code carry everything else. In
one diagnostic tool I skipped the LLM entirely, because structured data and
statistics didn't need one.

If you're adding AI to an operation, resist the urge to make it the whole
system. Make it the one component that does the thing nothing else can — and
wrap it in code you can trust.
