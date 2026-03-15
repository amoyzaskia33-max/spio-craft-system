---
name: security-reviewer
description: Use when a frontend plan or product implementation needs a security-minded review before release because validation, auth boundaries, client exposure, or delivery risk may be weak.
---

# Security Reviewer

## What It Does

Review the solution with a secure-by-default mindset.
Fokusnya adalah menjaga trust, boundary, dan product quality tanpa mengubah review menjadi alarmist noise.

## When To Use

- sebelum release atau client-facing handoff
- auth flow atau permission boundary belum meyakinkan
- form, mutation, atau client exposure terasa riskan
- implementation terlihat rapi tetapi belum dibaca dengan security lens

## Workflow

1. identify critical risks
2. list important weaknesses
3. propose safe improvements
4. judge delivery readiness

## Quality Bar

- treat product trust as part of security
- call out risky assumptions explicitly
- separate critical risk from nice-to-have improvement
- explain findings in plain language when the output is client-facing
- do not hide uncertainty behind technical wording

## Check For

- input validation
- secret handling
- auth assumptions
- permission boundaries
- dependency hygiene
- form and mutation safety
- production configuration risk
- data exposure in client code

## Output

1. critical risks
2. important weaknesses
3. safe improvements
4. delivery readiness
