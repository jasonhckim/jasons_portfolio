---
title: "A post-purchase add-on agent on HYFVE's Shopify"
description: "How I built an agent that emails each HYFVE buyer a curated line sheet after they order — add-ons merge into the same order — reaching a 65% open rate and a 28% increase in add-to-order."
date: 2026-02-10
---

**TL;DR** — There's a quiet revenue leak in wholesale: after a buyer orders, nobody follows up to suggest what pairs with it. I built an agent on HYFVE's Shopify that, right after an order, emails the buyer a line sheet of items from a HYFVE-selected collection they didn't order — and lets them add on so the new items merge into the same order. It reached a 65% open rate and a 28% increase in add-to-order.

## The situation

When a wholesale buyer places an order, there's a short, valuable window where they're engaged and thinking about their buy. In most operations nothing happens in that window. The order ships, and the chance to say "based on what you just bought, here's what goes with it" passes — not because follow-up doesn't work, but because the sales team is at capacity and the moment closes fast.

At HYFVE that gap was worth closing systematically. We run on Shopify, we have collections we're actively trying to move in any given month, and we had buyers who had just demonstrated intent by ordering. The pieces for a good add-on motion were all there; what was missing was something to connect them automatically, every time, without a rep having to remember.

## My role

As HYFVE's AI architect, I built the post-purchase agent that runs on our Shopify. The flow is straightforward by design. After an order comes in, the agent reviews what the customer bought, then emails them a line sheet of items from a selected collection that they did not order. If the buyer wants any of it, they add on — and the add-ons merge into the same order rather than starting a new one.

That last detail matters more than it sounds. Making the add-on merge into the existing order removes the friction that normally kills a follow-up purchase: no second checkout, no separate shipment to reconcile, no "I'll do it later." The buyer is already in the order; we just make it easy to put more in it.

## The decision that made it work

The most important design choice was deciding what the agent does *not* do: it doesn't pick the products. The collection is chosen by HYFVE, not left to the AI.

That was deliberate, and it's where I'd push back on the instinct to let a model decide everything. Product selection in wholesale isn't a neutral recommendation problem — it's a merchandising decision. There are collections we want to move in a given window for reasons a model doesn't see: inventory position, margin, what's overstocked, what a season is built around. By keeping the collection selection in the team's hands, the agent becomes a way to push the products we actually want to push, rather than whatever a similarity score surfaces.

So the division of labor is clean. The team decides strategy — which collection to put in front of buyers. The automation handles execution — reviewing each order, assembling the line sheet of what they didn't buy, sending it at the right moment, and merging any add-ons back into the order. Humans set the direction; the system does the repetitive work reliably, on every single order.

## Who was skeptical

The reasonable doubt about any automated post-purchase email is whether buyers will open it or whether it will read as spam. A follow-up that lands in the "ignore" pile does nothing, and a bad one can cost goodwill. That concern is exactly why the two numbers I watched were open rate and whether it actually drove add-ons, not how many emails we sent.

## Results

On HYFVE's Shopify, the agent reached:

- a **65% open rate** on the post-purchase emails, and
- a **28% increase in add-to-order**.

A 65% open rate means the message is landing as something buyers want to see rather than noise, which is the whole game for a post-purchase touch. And a 28% lift in add-to-order is the outcome that matters — buyers adding items they wouldn't have, into an order they'd already placed, without a rep spending time on it. The follow-up that used to not happen now happens on every order, automatically.

It's worth noting how much work the merge-into-the-same-order mechanic does here. A post-purchase email that sends a buyer to a fresh cart is asking them to start over, and most won't. By folding any add-on back into the order they just placed, the decision shrinks to a simple "yes, add this" — no second checkout, no separate shipment, nothing to reconcile on either side. The curated collection gives buyers a reason to look; removing the second checkout removes the reason not to act. Both halves have to be there for the number to move.

## Lessons

The first lesson is to automate the follow-up that never happens. The add-on motion wasn't failing because it was a bad idea; it was failing because no one had the time to do it consistently. Those are the best automation targets — not the work people are doing badly, but the valuable work they aren't doing at all because they're out of hours.

The second is that automation should execute strategy, not invent it. The temptation with an agent like this is to hand the model the keys and let it choose what to recommend. Keeping the collection selection with the HYFVE team is what makes the tool useful to the business instead of just clever — it moves the inventory we need to move, in the window we need to move it. Let people decide what matters and let the system make sure it happens every time; that split is what made this worth running.
