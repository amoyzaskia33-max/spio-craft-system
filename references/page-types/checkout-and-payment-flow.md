# Checkout And Payment Flow

Use this reference when SPIO handles checkout or payment where trust, commitment, and accuracy matter more than visual theater.

## Default Order

1. order summary
   job: show exactly what is being purchased
   include: item, quantity, plan or term, subtotal, total
2. payment and customer details
   job: collect only what is needed to complete the transaction
   include: billing fields, payment method, key helper text
3. fees and policy context
   job: remove last-minute ambiguity
   include: tax, fee visibility, renewal or billing timing, refund or cancellation cue
4. final confirmation
   job: make commitment explicit before the user pays
   include: final amount, payment method, irreversible-action awareness, confirm CTA

## Order And Price Clarity

- keep the order summary visible at the moment of commitment
- show subtotal, fees, and final total without hiding steps in expandable traps
- if billing recurs, say when and how clearly
- do not bury meaningful charges in low-contrast microcopy

## Confirmation Logic

- the final CTA should match the commitment: pay, subscribe, place order, confirm purchase
- use one decisive confirmation moment, not multiple weak asks
- if the action is irreversible or expensive, make that explicit before submission
- after success, confirm what happened, what was charged, and what comes next

## Error Handling

- payment failure should explain what the user can safely do next
- validation should stay local and specific
- do not clear completed fields unless security truly requires it
- keep the order summary visible during failure recovery so the user does not lose context
- error messaging should protect trust without leaking sensitive details

## Style And Motion Restraint

- default toward `SPIO Quiet`
- let spacing, typography, and price clarity do most of the work
- keep motion limited to field feedback, loading, and state confirmation
- avoid visual drama around payment, totals, or failure states

## Anti-Patterns

- hidden fees that appear too late
- decorative checkout steps that slow commitment
- success styling that feels celebratory before trust is re-established
- payment forms that look premium but make billing harder to understand
