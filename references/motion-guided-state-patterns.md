# Motion Guided State Patterns

Use this reference when SPIO motion needs to support state changes, not just page presentation.

## Step Change

- preserve the user's sense of place when moving from one step to the next
- let the next state replace the previous one cleanly instead of jumping without context
- use timing that feels immediate enough to keep momentum

## Local Confirmation

- confirm inline actions near the element that changed
- keep success and error feedback proportionate to the importance of the action
- avoid dramatic motion around trust-heavy outcomes
- keep related states inside the same motion family so the system feels stable, not improvised

## Loading To Ready

- use quiet continuity between waiting and ready states
- let skeletons, placeholders, or transitions hold layout stability
- do not use motion to disguise slow response

## Error Recovery

- keep the failed state readable and stable
- if the user needs to retry or correct something, avoid resetting the whole view
- use motion sparingly so recovery feels credible, not theatrical

## Expand, Reveal, Replace

- expand when extra detail belongs to the same decision path
- reveal when the next layer depends on a prior choice
- replace when the user is clearly moving into a new state or step
- if none of these add clarity, stay static

## Anti-Patterns

- multiple overlapping state transitions in one viewport
- bounce, wobble, or looping emphasis on serious flows
- transition patterns that change from screen to screen without reason
- motion that makes a task feel slower, riskier, or less trustworthy
