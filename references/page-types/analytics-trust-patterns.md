# Analytics Trust Patterns

Use this reference when people need confidence in the data, the timeframe, and the meaning of change.
This is the analytics interpretation lens; pair it with `dashboard-data-emphasis.md` for layout composition and `dashboard-trust-patterns.md` for broader dashboard stability.

## Status Communication

- make scope, date range, and freshness visible near the data
- separate healthy variance from actual risk
- if the system is delayed, sampled, estimated, or incomplete, say so plainly
- alerts should rise above routine information without making the whole surface feel alarming

## Comparison Clarity

- compare like with like: same range, same unit, same baseline
- show delta only when the baseline is clear
- do not mix trend, target, and anomaly signals in one visual block unless the hierarchy is explicit
- if a metric is estimated, modeled, or delayed, label that near the interpretation point
- if uncertainty exists, keep it visible where interpretation happens

## Chart Restraint

- choose the simplest chart that supports the decision
- keep legends, labels, and annotations readable without hunting
- use motion lightly on refresh, filter change, or drill-in only when continuity helps
- do not use flourish, 3D effects, or visual drama to make analytics feel more valuable than they are

## Empty, Loading, And Error States

- empty states should explain what is missing and what the user can do next
- loading should preserve structure so the page remains readable while data arrives
- error states should preserve trust, show scope, and offer recovery
- partial data should never masquerade as complete certainty

## Calm Motion

- keep motion continuity-based and secondary to interpretation
- use transition patterns consistently across related states
- if refresh motion makes the surface feel unstable or theatrical, remove it

## Anti-Patterns

- analytics that hide freshness, uncertainty, or sampling
- comparisons with unclear baselines
- charts that look premium but weaken interpretation
- loading or empty states that feel louder than the data itself
