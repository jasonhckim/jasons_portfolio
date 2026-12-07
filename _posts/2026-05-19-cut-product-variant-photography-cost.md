---
title: "Cutting variant photography cost 94% at HYFVE — and shipping it as Modasync"
description: "How I replaced studio variant photography with on-demand AI generation at HYFVE: a 94% cut in time and cost, a tool the sales, design, and marketing teams now rely on, and the product it became."
date: 2026-05-19
---

**TL;DR** — At HYFVE, producing color-variant imagery cost roughly 8–10 minutes and $26.25 per colorway, which compounds fast across a season. As HYFVE's AI architect I built a system that generates e-commerce-ready variants on demand. It took each variant down to about half a minute and $1.54 — a 94% cut in both time and cost — and became the product [Modasync](https://modasync.ai/).

## The situation

If you sell apparel, color variants are where imagery cost quietly hides. At HYFVE, every colorway meant the traditional workflow: physical samples, studio time, and retouching — about 8 to 10 minutes of work per variant. That sounds small until you multiply it. A single collection of 20 styles with 5 color variants each is more than 13 hours of photographer time, north of $2,400 at a $185/hour rate, before a single product page goes live.

The cost is easy to ignore because it's spread thin across a whole season. But it's one of the largest line items in simply getting a catalog online, and it sits directly between a finished design and a buyer being able to see it. When I looked at where our teams lost the most time for the least strategic reason, variant imagery was at the top of the list.

## My role

I was the AI architect at HYFVE. My mandate wasn't to add AI for its own sake — it was to make the sales, marketing, and design teams faster at the work they already did. Variant imagery was an obvious target because three different teams were all blocked by the same bottleneck, each for a different reason.

Sales wanted to take on-hanger product photos and put them onto AI models, so buyers could get a real feel for a concept and curate pieces for their own business and branding. Design needed to fill in missing concept pictures without booking a shoot. Marketing needed to build marketing assets quickly. Same underlying capability, three different jobs.

## Who was skeptical

Everyone, at the start — and fairly. The early output was rough. Sales didn't trust that an AI model shot would represent the garment honestly to a buyer. Design has the highest bar for what's acceptable, and the first images didn't clear it. Marketing wondered whether the results would ever be usable without more cleanup than they saved.

I didn't try to win that argument with a slide. I shipped something usable, put it in front of the people who were skeptical, and asked them what was wrong with it. That feedback is what turned a rough prototype into software the whole team now uses.

## What went wrong, and how I fixed it

My first real mistake was ambition. I tried to chain several models together to produce a single image, thinking more models meant more capability. What it actually meant was more complexity: more places to fail, slower runs, and output I couldn't predict or reproduce. It was impressive in a demo and unreliable in practice, which is the worst combination.

The fix was to get specific instead of clever. Once I worked out exactly what each team needed from an image — not "a better photo" in the abstract, but the precise transformation sales, design, and marketing each asked for — I rebuilt around that. A clear, purpose-built structure that produced the output we actually wanted, rather than a general-purpose pipeline that produced something close.

With the structure right, the production details fell into place: batching 100+ images asynchronously instead of generating them one at a time, validating every output for format, dimensions, and artifacts, and retrying failures automatically so one bad generation never sank a whole batch. Finished images push straight to Shopify instead of being uploaded by hand.

## Results

The headline numbers held up in production:

- **8.5 minutes → about 0.5 minutes** per variant
- **$26.25 → $1.54** per variant — a **94% cut** in both time and cost
- Full colorway coverage ready in hours, not weeks, with 100+ images per batch

Beyond the numbers, it became a tool all three teams use for their own jobs: sales putting on-hanger photos onto AI models for buyers, design filling in missing concept pictures, and marketing building assets. It also replaced the outside AI services we'd been paying for separately, so the savings weren't only in photography.

For sales in particular, that capability changed the buyer conversation. Instead of asking a buyer to imagine a flat, on-hanger garment on a body, we could show the concept directly, and the buyer could curate from it for their own business and branding. That's hard to put a dollar figure on, but it's the kind of thing that turns a skeptical team into one that reaches for the tool first. By the time the rough edges were gone, the people who'd been least convinced at the start were the ones using it most — which, more than any single metric, is how I knew it had landed.

It worked well enough internally that the obvious question followed: if it unblocks our catalog, would it unblock other brands' catalogs too? That's how it became a product, [Modasync](https://modasync.ai/).

## Lessons

Two things stuck with me. First, resist the urge to over-engineer. Chaining models together felt sophisticated and made everything worse; the breakthrough came from narrowing down to exactly what we needed and building the right structure for that specific output. Capability came from precision, not from adding parts.

Second, automating the expensive step doesn't remove human judgment — it relocates it. We still keep physical samples for final approval, and the design team still owns what "on-brand" means. The model proposes; a person signs off. The 94% came from deleting the tedious middle of the process, not the decisions at either end. The teams that try to remove the human entirely are the ones who end up shipping off-brand catalogs — and I'd rather have the whole team trust the tool than have it be clever and unused.
