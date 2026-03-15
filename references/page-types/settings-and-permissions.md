# Settings And Permissions

Use this reference when SPIO handles settings or permissions where user control, reversibility, and clarity matter more than expression.

## Grouping Logic

- group settings by user decision, not by backend category
- separate routine preferences from high-risk permissions or destructive actions
- let the current state stay visible without forcing the user to infer it
- if a section affects account, privacy, billing, or team access, make that obvious early

## Permission Explanation

- explain why a permission exists at the point it is asked or changed
- show what the permission affects in plain language
- make scope visible: personal, team, device, billing, or data access
- make the after-state clear: what changes once this permission is enabled, reduced, or revoked
- do not rely on legal tone when the user needs operational clarity

## Destructive Actions

- isolate destructive actions from routine settings
- use stronger confirmation only when the action is genuinely risky or hard to reverse
- explain consequence before asking for confirmation
- if recovery exists, surface it clearly

## State Clarity

- toggles, labels, and badges should reflect real current state
- pending, partial, or inherited states should be explicit
- save logic should be clear: instant, staged, or confirmed
- success and error feedback should stay calm and local

## Calm Hierarchy

- default toward `SPIO Quiet`
- keep hierarchy stronger than decoration
- use signature elements lightly, if at all
- if styling makes the user less certain about control, reduce it

## Anti-Patterns

- decorative settings cards with no priority logic
- permissions explained only after the user commits
- destructive actions styled like routine toggles
- surfaces that hide state, scope, or reversibility behind neat visuals
