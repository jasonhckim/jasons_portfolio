---
title: "An AI product-description pipeline for 500–700 styles a season at HYFVE"
description: "How I cut product-description time 80% at HYFVE with a vision-AI pipeline and a human-in-the-loop review that pushed clean-on-first-draft copy from about 30% to about 90%."
date: 2025-11-04
---

**TL;DR** — HYFVE ships about 500–700 styles a season, and a hired writer spent 5–10 minutes on each description while the copy drifted repetitive and stale. I built a vision-AI pipeline with a human-in-the-loop review that learns from every edit. Clean-on-first-draft copy went from about 30% to about 90%, and description time dropped 80%.

## The situation

HYFVE releases roughly 500 to 700 styles per season. Every one needs a product description, and good product copy is not optional in wholesale and marketplace selling — it carries the SEO, the attributes buyers filter on, and the first impression of the garment.

We paid a writer to produce that copy by hand, 5 to 10 minutes per style. Two problems came with that. The first was simple volume: at 500–700 styles, minutes per item turn into weeks of a season spent writing. The second was subtler and worse — at that pace, across that many near-similar garments, the copy got repetitive and stale. The same phrases, the same structure, product after product. It was expensive *and* it was flattening the catalog's voice.

## My role

As HYFVE's AI architect, I built a pipeline to draft descriptions from the product images themselves. The structure matters, because the goal was never "let AI write the catalog" — it was to draft the tedious 95% automatically and spend human attention where it counts.

The pipeline reads the source material, generates a draft with vision AI that looks at the actual product image rather than guessing from a style name, and then enforces the unglamorous rules deterministically: character limits on titles and descriptions, required attributes like fabric, silhouette, neckline, sleeve and length, and the specific formatting each marketplace — Faire, FashionGo, Shopify — expects. The model drafts; plain code guarantees the output is valid. Everything lands in an editable sheet, not straight into the store.

## Who was skeptical — and the quality problem

The fair concern was quality. We already had a human writer whose main failure mode was staleness; the obvious worry was that AI copy would be *more* generic, not less. Early on, that worry was justified. Only about 30% of the drafts were good enough to use without edits. The other 70% needed fixing, and a tool that's wrong two times out of three is barely a tool.

So the problem to solve wasn't "can AI write a description" — clearly it could. It was "can it write one we don't have to rewrite."

## What went wrong, and how I fixed it

The fix was a human-in-the-loop feedback loop, and it's the part I'm most proud of. A person still reviewed every description before it went anywhere. But instead of silently fixing the bad ones and moving on, the reviewer captured *what* was good and *what* was bad in each draft and fed that back into the system, so the AI learned from it over time.

That changed the review from a cost into an investment. Every edit a reviewer made taught the pipeline something about HYFVE's voice and standards. Over time the share of drafts that were good without any fixes climbed from about 30% to about 90%. The reviewer's job shifted from rewriting most of the copy to approving most of it and correcting the occasional miss.

The thing I'd underline is that I didn't try to reach 90% by prompting harder in isolation. The quality came from wiring the human's judgment back into the system on purpose, so the people with the standards were continuously teaching the tool instead of just cleaning up after it.

It's worth being precise about why that worked where prompting alone wouldn't. The reviewer wasn't only judging drafts; they were encoding HYFVE's standards — what makes a description specific instead of generic, where the brand's voice sits, which attributes actually matter to our buyers. Feeding that back meant the system improved on the exact dimension the old hand-written copy had been failing on: staleness. We didn't trade a stale-but-human catalog for a fast-but-generic one. We got faster and more consistent at the same time, which is the combination that's usually hard to get.

## Results

- **Description time cut by 80%**, at a volume of 500–700 styles per season.
- **Clean-on-first-draft copy rose from about 30% to about 90%**, so the team fixes far less than it used to.
- Consistent titles, descriptions, and attributes that meet each marketplace's format, instead of hand-written copy drifting into repetition.

The writer's 5-to-10 minutes per style became a quick review, and the catalog stopped reading like the same sentence 600 times.

## Lessons

The first lesson is that a human-in-the-loop isn't a fallback you tolerate until the AI is good enough — it's the mechanism that *makes* it good enough. Keeping a person in the review seat and feeding their judgment back is what moved us from 30% to 90%. Pull the human out to save time and you freeze the quality where it started.

The second is to let AI own the draft and let deterministic code own the rules. Vision AI is genuinely good at describing a garment from its image; it is not the right tool to enforce a character limit or a marketplace's required fields. Splitting those responsibilities — model drafts, code validates, human approves and teaches — is what let the pipeline scale to a 500–700-style season without the copy getting worse.
