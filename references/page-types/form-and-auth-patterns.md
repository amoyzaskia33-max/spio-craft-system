# Form And Auth Patterns

Use this reference for the core form or authentication surface itself, where trust, clarity, and calm presentation matter most.
For anxious recovery or re-entry, use `verification-and-recovery-flow.md`. For the broader calm and inclusive lens, use `low-anxiety-and-inclusive-patterns.md`.

## Hierarchy And Grouping

- lead with the primary task: sign in, create account, verify, or recover
- group fields by user decision, not by backend structure
- keep labels, helper text, and actions in one readable column of logic
- if supporting actions exist, make them available without competing with the main path

## Validation Feedback

- validate early when it reduces wasted effort
- keep feedback specific, local, and actionable
- success states should confirm progress without celebration
- do not rely on color alone to explain what is wrong

## Empty And Error States

- empty fields should feel inviting, not blank and severe
- error states should preserve trust and point to recovery
- auth failure should explain what the user can do next without leaking sensitive detail
- loading states should stay quiet and credible
- verification and recovery flows should show visible trust context at the point of risk

## Motion Restraint

- use motion for input focus, state change, and confirmation only when it helps orientation
- keep transitions minimal around auth and sensitive actions
- avoid bounce, wobble, or playful motion on trust-heavy surfaces
- if motion makes the system feel less serious, reduce it

## Premium Calm Presentation

- use strong hierarchy, clean spacing, and neutral confidence
- keep signature elements subtle unless the client context can hold more expression
- choose `SPIO Quiet` by default for auth and high-trust forms
- let polish come from control, not decorative treatment

## Anti-Patterns

- decorative backgrounds that compete with the form
- floating labels or field effects that reduce legibility
- generic card styling that makes serious auth flows feel template-made
- over-expressive accents on password, payment, or verification surfaces
