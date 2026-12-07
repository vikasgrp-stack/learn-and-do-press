# Learn and Do Press — the project

Last updated: 2026-12-07. Read this first if you are new here.

## What it is

**Learn and Do Press** is a small book imprint. One imprint, one website,
two kinds of books:

1. **Adult coloring books** under the **Slow Petal** series. Book 1 is
   *Botanical Calm*.
2. **Instructables-style how-to and learning guides on any topic.** Not DIY
   specifically — any topic a reader wants to learn by doing.

Books are sold three ways: Amazon KDP paperback, Etsy printable PDFs, and
the imprint's own storefront at
[learn-and-do-press.vercel.app](https://learn-and-do-press.vercel.app/).

The imprint name is decided: **Learn and Do Press**. Slow Petal is the
coloring series under it, not the name of the whole business. The website
shows items to sell — product cards, prices, category filters, buy buttons —
not a blog or a portfolio.

## Where it is now (2026-12-07)

Book 1, **Botanical Calm — An Adult Coloring Book**, is fully built:

- 110-page interior PDF: 1 title page, 50 one-sided coloring pages (each
  followed by a blank back), 9 Color Inspiration guide pages.
- Final cover PDF: front + spine + back in one file, with 0.125" bleed.
- Online Color Inspiration Guide for all 50 designs — built, **not yet
  shared publicly**. The back-cover QR code is still a placeholder until the
  guide is shared.
- KDP listing text ready to paste (title, subtitle, description, 7 keywords,
  2 categories, $9.99 price).
- The storefront is live with a Botanical Calm card marked "Coming soon to
  Amazon".

Still ahead, in order:

- Author name: **decided — pen names** (see `docs/PEN_NAMES.md`). Botanical
  Calm is by **Ivy Marlowe**.
- KDP account setup: John's own Amazon KDP account (account, tax, bank).
  Only John can do this.
- ISBN: KDP's free ISBN is the plan. The barcode box on the back cover is
  empty until then.
- Upload interior + cover to KDP, disclose AI-generated images (required),
  order a proof copy, check the print, then Publish.
- Flip the storefront card from "Coming soon" to the real Amazon buy link.

## The north star

A **repeatable pipeline** where each new book ships in days, not months.
Book 1 exists to prove the whole loop works: same template, same cover
system, same companion-page pattern, same publishing checklist — change only
the art, the titles, and the palettes.

Coloring-book income is a volume game: top earners run 50–300 titles. No
income is guaranteed. The goal is a catalog of many titles, each one cheap
to produce because the pipeline is already built, and each one teaching the
next one.

## Roadmap

1. **Publish Botanical Calm** (Book 1) — finish the loop end to end.
2. **Krishna Leela** — mythology/stories coloring, the biggest next audience
   (India + diaspora, devotional gifting, Janmashtami seasonality).
3. **A festival book timed to its season** (Diwali or Christmas, whichever is
   next) — publish 6–8 weeks before the date.
4. **A culture book** (Japan or India) — evergreen, no season needed.
5. **Kids' coloring / activity books and how-to guides** — proven Etsy
   sellers on the same printable-PDF pipeline (see `docs/CATEGORIES.md`).

## Repo layout

- `index.html` — the storefront homepage (live site).
- `README.md` — this repo in brief.
- `docs/` — contributor docs: this file, the pen-name bank, brand and
  template, publishing, categories, contributing.
- Book build files (interiors, covers, art) are not in this repo; the site
  embeds images as base64 data URIs because the GitHub upload route is
  text-only.
