# UI Notes

## Purpose

This document tracks frontend direction for the landing page and related product-facing pages.

## Product Positioning

Get2MD is **not** a file-format converter site. It is a lightweight, open-source efficiency tool about **personal knowledge ownership**: taking notes accumulated on Dedao Brain out of the platform for local backup, Obsidian knowledge management, and AI workflows.

The design must balance three qualities: an independent developer's personal character, the bookish feel of a knowledge tool, and the professional credibility of open-source software. It should not look like a well-funded SaaS product.

## Current Direction (adopted 2026-12-03)

- **70% knowledge publication + 30% modern open-source tool.**
- First screen leads with the value statement 「你的笔记，理应属于你。」 and a real conversion demo (Dedao Brain → local Markdown), not a feature list.
- Detailed explanation belongs below the fold; privacy and FAQ stay reachable by scrolling.
- Keep the developer's own story near the bottom — a real origin story is more persuasive than marketing copy.
- The site should show real product UI and less text-only explanation.

## Homepage Rules

### Hero

- Keep the hero concise.
- One clear headline.
- One short supporting paragraph.
- One primary action and one secondary action.
- Light supporting trust signals only.
- No process narration, no internal design explanation, no collaboration language.

### Mid-page Content

- Use this area to explain:
  - key product value
  - workflow
  - trust boundaries
- Keep cards short and scannable.
- Avoid turning every section into a wall of explanation.
- Whenever possible, pair explanation with real screenshots instead of text-only cards.
- The homepage should visually prove the product, not just describe it.

### Privacy Section

- Explain only what a normal user needs:
  - what is stored
  - what is not stored
  - what to pay attention to
- Keep the tone plain and reassuring.

### FAQ Section

- Keep only high-frequency questions.
- Prefer collapsible items for density control.
- Avoid repeating long explanations already covered elsewhere.

## Copy Guidance

- Write from the user's point of view.
- Do not describe redesign decisions inside the page.
- Do not mention that content was moved, merged, simplified, or rewritten.
- Avoid "meta copy" about the page itself.

## Visual Guidance

See `DESIGN-DIRECTIONS.md` for the full design spec and reference sites.

- Warm off-white / cream paper (`#F7F4EC`), ink-black text (`#1B1A16`), olive green (`#4B5D36`) and vintage rust orange (`#AE552A`) as accents. Dark ink only for the closing CTA and footer.
- Chinese headings in Song/serif (思源宋体 stack), body in sans (思源黑体 stack), technical labels / numbers / filenames in monospace (JetBrains Mono stack, `tabular-nums`).
- 1px hairline dividers and editorial numbered sections. **No** rounded-card stacking, no large gradients, no glassmorphism, no neon / over-technical styling, no Emoji (use 1.5px inline SVG).
- Real UI over decorative cards: the hero shows an actual conversion demo; the workflow section keeps the real interactive demo window.
- Section labels are short uppercase English mono tags — this is the 30% open-source tool character.

## Layout Rules

- Avoid forcing two-column blocks to equal height when the two sides carry different amounts of content. It leaves large dead space inside the shorter card.
- Hero is a two-column grid (value copy + conversion demo) with `align-items: center`; on narrow screens it stacks and the arrow rotates to point down.
- "Start Here" uses four steps in a row, then a full-width demo window — the tall-left / short-right imbalance is gone structurally.
- Feature / use-case / privacy sections are hairline-separated editorial columns, not card grids.
- The demo window keeps its DOM and cursor animation; the cursor position is computed from the live element rect, not hardcoded pixels. Its positioning ancestor must be `.inline-demo-body` (`position: relative`).
- Section rhythm: 62px vertical padding on desktop, 46px on narrow screens.

## Things to Watch

- Hero text density
- Mobile header crowding
- Card text length
- Repetition between sections
- Whether the page feels like a product site instead of a design exercise
- Whether the page shows the actual tool enough

## Site-wide Conventions (updated 2026-12-03)

- **Shared skin**: `assets/site.css` is the common skin for `help.html`, `privacy.html` and `404.html`. It reuses the exact design tokens from `assets/home.css`. `app.html` keeps its inline component styles but its active theme block uses the same tokens.
- **Author name**: always `聆风Raymond` in visible copy. Do not use a bare `Raymond` / `Raymond Hear`. The author link points to `https://lingfengya.cn/`; the GitHub handle `Raymond-Hear` and the `get2md.lingfengraymond.top` domain stay untouched (account and deployment identifiers).
- **Open platform**: 得到大脑开放平台 is now open to **all users**, no membership required. Never write "需要会员 / 会员权限 / 领取体验". Say "现已面向所有用户开放，不需要会员" and point users to API Key + Client ID.
- **Feedback entry**: every page links to `https://github.com/Raymond-Hear/Getbiji2md/issues`. In top bars it must be a regular `.btn .btn-secondary` alongside the other buttons — never a lone colored text link mixed into a button row. One entry per page is enough; footer / body text links are fine. Copy should remind users not to paste real credentials in public issues.
- **Origin story**: the developer story is about everyday notes kept in Get 笔记 / 得到大脑. Do not claim "在得到学习多年" or similar.
