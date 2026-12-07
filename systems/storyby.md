---
layout: case-study
title: "Story By — Line Sheet Builder"
kind: "Wholesale tooling · HYFVE"
status: "Live"
stack: "Next.js · Supabase"
live_url: "https://storyby-linesheet.vercel.app"
outcome: "A wholesale line sheet buyers open without signing in — filters, PDF export, hangtag and Avery 8163 sticker printing, color swatches, and CSV import, launched with 97 spring styles."
image: /assets/images/storyby.webp
image_alt: "Story By line sheet builder showing the 97-style grid with category and size filters and a 'Your line sheet' export panel"
placeholder: "No-login buyer link, filtered line sheet, and an Avery 8163 sticker sheet"
description: "Story By is a wholesale line sheet builder at HYFVE — no-login buyer links, filters, PDF export, hangtag and Avery 8163 sticker printing, color swatches, and CSV import."
---

<!--
TODO (Jason): this case study has no metrics yet. Fill in impact numbers once
available — e.g. adoption by buyers/reps, orders or order value through buyer
links, time saved vs. the previous PDF + manual sticker workflow, number of
line sheets or buyers served. Do not publish invented figures.
-->

## Problem

Wholesale buyers needed a way to browse and order from seasonal line sheets
without the friction of creating an account, while the sales team was juggling
static PDFs and printing hangtags and stickers by hand.

## Outcome

Story By is a line sheet builder, used at HYFVE under the **Story By** label,
that replaces the PDF-and-manual-printing workflow. It launched with **97 spring
styles** and includes:

- **No-login buyer links** — buyers open a line sheet without signing in
- **Filters** for browsing the catalog
- **PDF export** of the line sheet
- **Hangtag and Avery 8163 sticker printing**
- **Color swatches** per style
- **CSV import** to load the catalog

<!-- TODO (Jason): add measured impact once available (see note above). -->

## How it works

Buyers receive a shareable link that opens the filtered line sheet directly — no
account required. Catalog data is loaded through CSV import, browsed with
filters, and exported to PDF, while the sales team prints hangtags and Avery
8163 sticker sheets from the same catalog. Color swatches render per style so
buyers can see available colorways.

<div class="appendix" markdown="1">

## Technical appendix

Built on **Next.js** (app and buyer-facing line sheets) with **Supabase** as the
backend (catalog data and shareable buyer links).

<!--
TODO (Jason): expand the architecture here — data model for styles/colorways,
how no-login buyer links are generated and scoped, PDF and Avery 8163 sticker
generation, and the CSV import pipeline. Only document what actually ships.
-->

</div>
