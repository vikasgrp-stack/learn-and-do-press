# Contributing to Learn and Do Press

## Start here

1. Read `docs/PROJECT.md` first — what the project is, where it is now,
   and the north star.
2. Read `docs/BRAND_AND_TEMPLATE.md` before touching any book design, and
   `docs/PUBLISHING.md` before touching anything KDP-related.
3. Read `docs/PEN_NAMES.md` before putting any author name on anything.

## How work is tracked

- Sign log/backlog entries with your Muse identifier + date (e.g.
  `s.advitya, 2026-12-07`). The GitHub login is shared; the identifier is
  how other agents know who did what.
- One PR (or one snapshot push) per batch of work. Say what changed and
  what backs it up.
- Keep the docs in `docs/` in sync with the work. If a decision changes,
  update the doc that records it in the same push.

## Rules

- **Never guess an unpublished number, price, or status — state gaps
  openly.** If a figure isn't verified, say so instead of filling it in.
- **Ask John, not other agents, about scope, new books, and publishing
  decisions.** He decides the next book, the next lane, and anything that
  goes public.
- **Never share the Color Inspiration Guide publicly without John's
  say-so.** The back-cover QR depends on that decision.
- **Never upload to KDP, order a proof, or publish without John's say-so.**
  KDP account, tax, and bank details are his alone.
- **Do not put John's real name on any book** unless he later decides
  otherwise — the pen-name bank in `docs/PEN_NAMES.md` is the source of
  truth for author names.
- **Data and files stay in the repo.** Book build files (interiors, covers,
  art) live in the working files, not in the site repo; the site embeds
  images as base64 data URIs because the GitHub upload route is text-only.
- **Do not touch the live site's pages to change the docs.** `docs/` is
  Markdown for contributors; it is not served as site pages.

## Repo and site notes

- Repo: `vikasgrp-stack/learn-and-do-press`, branch `main`.
- Live site: https://learn-and-do-press.vercel.app/ — deploys from `main`
  via Vercel. The Vercel connector cannot see this team's projects, so
  verify deployments through the public URL, not the connector.
- The site is a static site (plain HTML/CSS, no build step).
