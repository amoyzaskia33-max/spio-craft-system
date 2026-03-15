# Codex CLI Adapter

Use this adapter as a workflow wrapper for applying the same SPIO system inside Codex CLI.
Adapter ini menerjemahkan cara kerja SPIO ke Codex, bukan mengubah doctrine di `core/` atau workflow di `skills/`.

## What Stays Constant

- keep `core/` as the source of truth
- use `skills/` as reusable workflows
- keep design, engineering, and security as one quality system

## Recommended Use Pattern

1. read the relevant `core/` file before shaping the task
2. load only the `skills/` needed for the current job
3. turn SPIO expectations into compact, reviewable task instructions
4. verify changes with file reads or command-backed checks

## How To Apply In Codex CLI

- translate outcomes into compact task instructions
- prefer verifiable file changes and command-backed checks
- keep prompts clear, scoped, and easy to review
- keep tool behavior in this adapter, not in core doctrine
