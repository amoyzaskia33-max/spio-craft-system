# Dashboard Trust Patterns

Use this reference for broad dashboards and admin surfaces where calm hierarchy, scanability, and trust matter most under real use.
For denser metric composition, use `dashboard-data-emphasis.md`. For interpretation-heavy analytics, use `analytics-trust-patterns.md`.

## Hierarchy Pattern

- lead with one clear summary layer, not equal-weight cards everywhere
- make the primary metric or primary task obvious
- use secondary rows for supporting data, not competing headlines
- keep filters, date range, and context visible without dominating the screen

## Card Behavior

- each card should have one job
- cards should differ by priority, not only by label
- avoid decorative surfaces that make every card look equally important
- if a card adds no decision value, remove or merge it

## Data Emphasis

- emphasize current status first, trend second
- use color for meaning, not decoration
- show comparison or delta only when it changes a decision
- charts should clarify pattern, not perform complexity

## Status Communication

- success, warning, and risk states should be immediate to scan
- critical alerts should rise above routine status
- badges and labels should be concise, consistent, and calm
- show freshness or last-updated context when recency affects trust
- avoid dashboards that look alarming when nothing is wrong

## Empty And Error States

- empty states should explain what is missing and what to do next
- error states should preserve trust and show recovery path
- loading states should stay quiet and readable
- never let skeletons, spinners, or shimmer become the loudest element

## Motion Restraint

- use motion for refresh, filter change, panel reveal, or state confirmation
- keep transitions short and continuity-based
- avoid bouncing counters, celebratory charts, or decorative hover drift
- if motion makes the dashboard feel less stable, remove it

## Anti-Patterns

- card soup with no priority
- color noise that weakens meaning
- over-rounded, over-shadowed surfaces that fake depth
- charts used where a sentence or number would be clearer
- motion that makes serious information feel playful or unreliable
