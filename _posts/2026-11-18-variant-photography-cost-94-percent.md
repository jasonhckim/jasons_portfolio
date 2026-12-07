---
title: "How we cut variant photography cost 94%, and what still needed a human"
description: "Modasync took variant imagery from 8.5 minutes and $26.25 to 0.5 minutes and $1.54 — here's what we automated and where people stayed in the loop."
date: 2026-11-18
published: false
image: ""
---

<!--
Draft. Every figure below comes from the Modasync (Fashion AI Studio) case
study in this repo. Do not add numbers that aren't in that case study.
-->

Fashion e-commerce lives and dies on product imagery, and color variants are
where the cost quietly piles up.

## The bottleneck

Traditional variant photography runs 8–10 minutes per color variant — physical
samples, studio time, and retouching. For a collection of 20 styles with 5
color variants each, that's 13+ hours of photographer time at $185/hour, north
of $2,400 per collection before anything goes live.

## What we automated

[Modasync](https://modasync.ai/) generates photorealistic product variants on
demand: color variants, fabric swaps, ghost-mannequin, and editorial styling,
with optional virtual try-on. Batches of 100+ images process asynchronously and
export straight to Shopify.

## The numbers

- Time per color variant: **8.5 minutes → ~0.5 minutes** (94% reduction)
- Cost per variant: **$26.25 → $1.54** at a $185/hour rate (94% reduction)

## What still needed a human

The 94% came from automating generation — not from removing judgment. People
stayed in the loop in a few specific places:

- **Final approval still used physical samples.** AI covered the catalog
  imagery; the physical sample was reserved for sign-off, not for every variant.
- **The design team validated quality.** "E-commerce-ready" meant output that
  the design team accepted against brand standards — a human bar, not a model
  score.
- **Prompt and template decisions were engineered.** Pantone color
  specifications, view-type assignments, and template variables were set up by a
  person before the queue ran.
- **Failures were triaged, not ignored.** Outputs were classified as retryable
  vs. permanent, with a regeneration step for the ones that needed another pass.

The lesson I keep coming back to: automate the expensive, repetitive step, and
spend the saved hours on the judgment the model can't make.
