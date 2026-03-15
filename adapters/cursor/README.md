# Cursor Adapter

Use this adapter as a workflow wrapper for applying the same SPIO system inside Cursor.
Adapter ini menerjemahkan cara kerja SPIO ke Cursor, bukan mengubah doctrine di `core/` atau workflow di `skills/`.

## What Stays Constant

- keep `core/` as the source of truth
- use `skills/` as reusable workflows
- keep product quality above tool convenience

## Recommended Use Pattern

1. map the task to the relevant `core/` doctrine and `skills/`
2. keep instructions close to the files or components being changed
3. ask for small, reviewable diffs instead of broad rewrites
4. run review lenses before accepting inline edits as finished

## How To Apply In Cursor

- keep instructions close to touched files and active tasks
- prefer file-level clarity over broad speculative changes
- preserve SPIO review lenses even when work happens inline in the editor
- keep tool behavior in this adapter, not in core doctrine
