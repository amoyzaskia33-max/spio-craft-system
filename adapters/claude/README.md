# Claude Adapter

Use this adapter to apply the same SPIO system inside Claude without changing the core logic.
Adapter ini menyesuaikan workflow di Claude, bukan mengubah doctrine SPIO.

## What Stays Constant

- keep `core/` as the source of truth
- use `skills/` as reusable workflows
- preserve the same review order across strategy, design, engineering, security, and delivery

## Recommended Use Pattern

1. start from the relevant `core/` doctrine, not from ad hoc prompting
2. load only the `skills/` needed for the current task
3. keep task boundaries and output expectations explicit
4. reuse compact repository context instead of restating doctrine each time

## How To Apply In Claude

- keep trigger conditions and task boundaries explicit
- prefer compact context over repeated long prompts
- preserve review order instead of collapsing everything into one response
- keep tool-specific workflow here, not in core doctrine
