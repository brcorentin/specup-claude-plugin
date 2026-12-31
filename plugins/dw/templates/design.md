---
summary: Design of the <Project name> Linear Project — screens, states, flows and copy.
code_paths: []
tickets: []
canvas: <claude.ai canvas URL>
updated: YYYY-MM-DD
---
<!--
dw template: design doc, saved as docs/design/<project-slug>.md. Owner: designer.
Artboard sources are snapshotted next to it in docs/design/<project-slug>/ (canvas.json + *.dc.html).
Foundations (bootstrap): "Stories" = "Foundations, no stories yet"; §1 lists the app shell, home empty state,
auth and global-state screens, pattern screens (form, list); §4 "Reuse" becomes "Visual direction" (palette roles,
type scale, spacing, radii) when no Design System artifact was created.
Write everything, headings included, in workflow.json → language. Drop this comment.
No implementation details: no component names of the code base, no framework, no API.
-->

# <Project name> — design

**Canvas**: <URL> (private to its owner until shared) · **Snapshot**: `docs/design/<project-slug>/` · **Stories**: <ID>, <ID> · **Design system**: <claude.ai Design System link, or "derived from the existing product">

## 1. Screens

| Screen | State | Artboard | Stories / AC | Notes |
| :- | :- | :- | :- | :- |
| Checkout | default | [`checkout.dc.html`](<URL>#artboard-checkout) | <ID> AC-1, AC-2 | … |
| Checkout | empty | [`checkout-empty.dc.html`](<URL>#artboard-checkout-empty) | <ID> AC-3 | … |

Criteria without UI impact: `<ID> AC-4` (…), or "none".

## 2. Flows

One subsection per flow: the screens in order, what moves the user from one to the next, where it can fail and what the user sees then.

## 3. Content and copy

Final texts that the developer must reproduce verbatim and QA must assert: titles, labels, helper texts, buttons, empty states, error messages (one table per screen or a list). Formats: dates, amounts, pluralisation. Glossary terms used.

## 4. Rules

- **Validation and limits**: field constraints shown to the user (max lengths, formats), when buttons are disabled.
- **Responsive**: breakpoints and what changes (stacking, hidden elements, scrolling tables).
- **Feedback**: loading, success and error patterns.
- **Accessibility**: focus order, labels of icon-only controls, contrast choices.
- **Reuse**: existing screens or patterns of the product this design follows (name the screen, not the code).

## 5. Decisions and alternatives

Non-trivial choices, the alternative considered, why.

## 6. Open points

Empty or accepted before the gate. After the gate: deviations accepted by the user.
