<!--
Default issue template for frog-umbrella repos.

Title format: {Category} - {short description}, total ~5-8 words.
  - Category SHOULD match the epic name when the issue is part of an epic (e.g., "Public release - Brew-installable path").
  - Otherwise the category is the feature or work-area name (e.g., "Photo Upload - Drag-and-drop reorder").
  - Only use broad types ("Infra", "Bug", "Docs", "Spike", "Hygiene") for legitimately cross-cutting work that doesn't fit a feature area.
  - The title prefix is intentionally redundant with the epic label; it gives at-a-glance grouping in lists where labels aren't visible.

All lists are numbered. Use sub-items (1.1, 1.2) to group rather than flat-listing.
At logging time: fill in Summary / Why / AC / Out of Scope / Implementation notes / Open Questions for genuinely-open decisions / References.
At pickup time: walk Open Questions, fold into AC / Notes / OoS, remove the Open Questions section, then implement.
-->

## Summary
<!-- 1-3 sentences, plain language. What the ticket is about. -->

## Why
<!-- Observed friction or user need. The "if we don't do this, here's what bites" framing.
     Goes BEFORE acceptance criteria so refinement can ask "do the criteria actually serve the why?" -->

## Acceptance criteria
<!-- Numbered list of checkable outcomes. What "done" looks like. Often vague at logging; refinement sharpens. -->
1.

## Out of scope
<!-- Explicit non-goals. Anti-creep at refinement, not a primary signal. -->
1.

## Implementation notes
<!-- Subheaders by area (Server / Client / Tests / Docs) when useful. Wrap noisy or speculative material in <details> collapsibles so the issue stays scannable. -->
1.

## Open questions
<!-- Refinement-only. Each question must resolve into AC / Implementation Notes / Out of Scope and be removed before "ready for review." A done ticket has no Open Questions section. -->
1.

## References
<!-- Links to related issues, PRs, screenshots, conversation excerpts. -->
1.

<!--
Labels (apply at filing or refinement):
- type:bug | type:feature | type:chore | type:research
- area:ui | area:server | area:infra | area:docs (multiple OK)
- prio:0 (next) | prio:1 (daily-use bites) | prio:2 (qol) | prio:3 (someday)
- epic:<slug> (at most one)
- size:s | size:m | size:l (gut estimate at logging; refined at pickup)
-->
