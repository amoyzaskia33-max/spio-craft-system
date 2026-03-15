# Qwen Adapter

Use this adapter to apply the same SPIO system inside Qwen without changing the core logic.
Adapter ini menyesuaikan workflow di Qwen, bukan mengubah doctrine SPIO.

## What Stays Constant

- keep `core/` as the source of truth
- use `skills/` as reusable workflows
- keep design, engineering, and security as one quality system

## Recommended Use Pattern

1. read the relevant `core/` file before framing the task
2. load only the `skills/` needed for the current phase
3. make output shape explicit before asking for execution
4. keep checks and constraints short, direct, and reviewable

## How To Apply In Qwen

- keep instructions direct, explicit, and tightly scoped
- make output structure visible up front
- reduce ambiguity with named sections and clear constraints
- keep tool behavior in this adapter, not in core doctrine
