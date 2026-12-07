---
title: "Turning an internal tool into a product: the road to Modasync"
description: "The variant-imagery system I built to unblock our own catalog became Modasync, a commercial product. Here's what changes when an internal tool goes external."
date: 2026-10-14
---

Most of what I build starts as a fix for a problem in front of me. Variant
photography was one of those: every color variant meant samples, studio time,
and retouching — roughly 8.5 minutes and $26.25 per variant, multiplied across a
season of SKUs. So I built a system that generates e-commerce-ready variants on
demand. It took that variant down to about half a minute and $1.54 — a 94% cut
in both time and cost — and processed 100+ images per batch straight into
Shopify.

Internally it was called Fashion AI Studio. It worked well enough that the
obvious question arrived: if it unblocks our catalog, would it unblock other
brands' catalogs too? That's how it became **[Modasync](https://modasync.ai/)**,
now a commercial product at $99/month.

The jump from internal tool to product is mostly a jump in everything that
*isn't* the core feature. A script you babysit becomes software strangers run
unattended. That meant hardening the parts I used to hold together by hand:
multi-tenant isolation so one brand's assets never touch another's, retries and
per-output failure handling so one bad generation doesn't sink a batch,
predictable cost per transformation despite variable model pricing, and a
review step, because the final sign-off on brand imagery still belongs to a
person.

That last point is the one I'd underline. Automating the expensive, repetitive
step didn't remove human judgment — it relocated it. Physical samples still
exist for final approval; the design team still decides what "on-brand" means.
The 94% came from deleting the tedious middle, not the decisions at the ends.

The lesson I keep relearning: the feature is the easy 20%. Turning it into
something other people can trust is the other 80% — and it's where the product
actually lives.
