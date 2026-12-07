---
title: "Story By: a wholesale line sheet that updates in real time, no login required"
description: "How I replaced static, constantly re-sent PDF line sheets at HYFVE with one live link — no login for buyers — now used by every sales rep across accounts like Fashion Nova, Dillard's, and Von Maur."
date: 2026-09-15
---

**TL;DR** — HYFVE's wholesale line sheets were static: every time a price changed, sales had to rebuild the sheet and resend it. I built Story By, a line sheet that updates in real time behind a single shareable link with no login for buyers. Every HYFVE sales rep now uses it across accounts including Fashion Nova, Dillard's, Cavender's, Dry Goods, and Von Maur, with fewer pricing emails and much less rework for reps.

## The situation

Wholesale buying still runs on line sheets, and most of them are static documents. At HYFVE that created a specific, recurring problem: when a price changed suddenly, the line sheet was already out in the world. Sales had to rebuild it with the new numbers and resend it to every buyer who had the old one. Then the next change came, and they did it again.

Every one of those resends is a chance for a buyer to be looking at the wrong price, a chance for a reply asking "is this current?", and an hour of a rep's time spent rebuilding a document instead of selling. The artifact that was supposed to help close orders had become a maintenance burden.

## My role

I built Story By at HYFVE to replace that workflow. The goal was simple to state and easy to get wrong: a line sheet a rep could share once and never rebuild, that a buyer could open and trust was current.

The core decision was to make the line sheet live. Instead of a PDF that's a snapshot of prices at the moment it was generated, Story By updates in real time. A rep shares one link; when a price changes, the link already reflects it. No rebuild, no resend, no stale copies floating around in inboxes.

## Who was skeptical — the login question

The decision I had to defend was going without a login. The instinct, especially with recognizable accounts involved, is to put the line sheet behind a sign-in. It feels safer and more controlled.

I pushed back on that, because a login gateway adds friction at exactly the wrong moment. Wholesale buyers are not all tech-savvy, and the ones who aren't simply won't use a tool that makes them create an account and remember a password before they can see anything. Every field between a buyer and the product is a place they drop off. A no-login link collapses that to a single tap, which is the difference between a tool buyers actually open and one they ignore. Easier entry for the buyer won the argument.

The tradeoff I accepted is that a shareable link is a lower wall than a sign-in. For this audience that was clearly the right call: the cost of a buyer not using the tool at all is far higher than the cost of making access simple, and a line sheet that sits unopened behind a password protects nothing worth protecting. The entire reason the project existed was to stop circulating stale PDFs — and that only works if buyers actually open the live version. A login would have quietly recreated the old problem, with buyers falling back to whatever out-of-date document they already had.

## What it does

Beyond being live and link-based, Story By carries the practical pieces a real line sheet needs:

- **Filters**, so buyers can move through the catalog the way they'd flip through a physical book.
- **Color swatches** per style, so colorways are obvious without opening each product.
- **PDF export**, for buyers who still want the familiar document.
- **CSV import**, so merchandising a new season is a spreadsheet rather than a data-entry project.
- **Hangtag and Avery 8163 sticker printing** from the same catalog, so the back-of-house printing isn't a separate manual chore.

It launched with 97 spring styles, built on Next.js and Supabase.

## Results

Every HYFVE sales rep uses Story By. It's in front of real accounts — Fashion Nova, Dillard's, Cavender's, Dry Goods, Von Maur, and more. The two effects reps feel most directly are fewer emails about updated pricing, because the link is always current, and much less work overall, because nobody rebuilds and resends a sheet every time a number moves.

I'm going to be honest about the limits of what I can claim here: I don't have measured figures for how much time this saves or how it moved orders, so I'm not going to put a number on it. What I can say is that the specific, repetitive pain it removed — rebuild, resend, field the "is this current?" replies — is real, and that it's used daily across the team's biggest accounts.

## Lessons

The first lesson is that removing friction beats adding features. The single most important design choice was the one about *not* building something — no login — and it's the reason buyers actually use it. It's tempting to gate access because it feels responsible; for this audience it would have quietly killed adoption.

The second is that "live" is a feature, not an implementation detail. The old PDFs weren't failing because they looked bad; they were failing because they were snapshots in a world where prices move. Making the line sheet update in real time didn't just save the rebuild work — it changed what a line sheet is, from a document you maintain to a link you share once. When the underlying problem is staleness, the fix is to stop producing snapshots.
