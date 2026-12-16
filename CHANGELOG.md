# Changelog

Notable changes to this portfolio. Newest first.

## 2026-12-16

### VibePick banner refresh

- Updated the Portfolio Projects heading from "An LLM in the loop. A scorer in
  charge." to "An LLM nominates. Real catalogues verify." to match VibePick's
  nomination-first architecture.
- Refreshed the VibePick banner kicker, headline and lede: one LLM call
  interprets and nominates, the Node API verifies every nominee against TMDB,
  Open Library and iTunes, and failed draws never cost a daily pick.
- Updated feature points from "LLM intent → score" to "LLM interprets +
  nominates" and "Five verified picks per draw".

## 2026-12-14

### Portfolio Projects section

- Moved the VibePick feature banner out of `03 / Selected work` into its own
  `04 / Portfolio Projects` section, directly after Selected work.
- Added the section heading “An LLM in the loop. A scorer in charge.” and kept
  the intro: “Personal builds where I own the whole stack — AI-assisted where it
  earns its place, deterministic where it matters, and deployed on
  infrastructure I can explain.”
- Rewrote the banner copy for a technical audience: an LLM turns mood and
  context into intent, a deterministic scorer ranks catalogue candidates, and a
  Node API verifies each pick and resolves artwork, previews and store links.
- Feature points now name the architecture, data sources and stack:
  LLM intent → score, five verified picks, TMDB / Open Library / iTunes, and
  React 19 / Node / Vercel.
- CTA reads “Open the live build” and still points to the deployed VibePick app.
- Removed the extra project cards from the first draft; the banner is the whole
  section.
- Renumbered Credentials to `05` and Connect to `06`.
- Reverted unrelated copy edits to the hero, about, experience, Selected work
  descriptions and Connect, so this change stays focused on the new section.
- Commit: `5dc9e33`.

### VibePick feature banner

- Added a hand-built horizontal banner for VibePick with fanned recommendation
  cards (album, top-pick movie, book), angled colour wedges, dot-grid texture
  and the live-app CTA.
- Built entirely in HTML and CSS — no image mockups — with responsive layouts
  from 360px up and support for `prefers-reduced-motion`.
- Commit: `da1c819`.

## Deployment

- Live site: <https://andrewthomas245.github.io/kyaw-htut-naing-portfolio/>
- Hosted on GitHub Pages, deployed from `main`.
