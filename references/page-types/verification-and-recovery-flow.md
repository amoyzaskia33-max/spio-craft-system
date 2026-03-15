# Verification And Recovery Flow

Use this reference for verification, recovery, or re-entry flows where user anxiety may already be high, not for general form layout.
Pair it with `form-and-auth-patterns.md` when the recovery flow still depends on a core auth surface.

## Reassurance Signals

- show what is happening and why in the first screenful
- keep brand, account, or session context visible when it improves trust
- explain which channel is being used: email, phone, authenticator, recovery method
- if timing matters, say what to expect and when

## Step Clarity

- each screen should ask for one clear action
- explain the current step before asking the user to respond
- if there is a code, link, or reset step, show what comes next after it
- do not make users guess whether they are verifying, recovering, or starting over

## Fallback Paths

- make resend, alternate method, support, or retry paths visible when they are safe
- keep fallback options secondary but discoverable
- if code expiry or resend timing matters, show it before the user gets stuck
- if lockout or cooldown exists, explain it clearly and calmly
- do not trap the user in a dead-end recovery screen

## Recovery Messaging

- acknowledge the problem without raising anxiety
- error feedback should be specific, local, and recoverable
- success states should restore confidence and explain the next step
- if identity checks are required, explain the reason before the request

## Motion Restraint

- keep transitions minimal and continuity-based
- use motion only for state confirmation or step change
- avoid dramatic animation around error, lockout, or failed verification moments
- if motion makes the flow feel less serious, remove it

## Anti-Patterns

- vague recovery screens with no trust context
- multiple competing options shown with no hierarchy
- celebratory or playful styling during account recovery
- high-friction flows that still leave the user unsure what to do next
