# Legacy Repo Migration Map

Use this map when extracting value from `archive/legacy-source/skill-old`.
This is an extraction support doc, not part of the default SPIO reading path.
Migrate ideas, not folders. Rewrite the useful parts into SPIO language instead of importing the legacy structure.

## Migration Rule

- keep `core` stable, portable, and tool-agnostic
- move only ideas that improve decision quality, clarity, trust, or authored distinctiveness
- strip framework code, template baggage, and hype language
- keep the legacy clone unchanged

## Strong Legacy Groups

### 1. Agent workflow operating system

- source: `superpowers`
- strongest ideas: disciplined planning, verification, review, debugging, subagent workflow
- default destination: selective `core` process notes and future `skills`, not a full transplant

### 2. Structure and hierarchy craft

- sources: `uiux-best-practices`, `unique-layout-patterns`, `design-system-builder`
- strongest ideas: hierarchy discipline, spacing logic, asymmetry with intent, modular composition
- default destination: `core` and `references`

### 3. Trust, calmness, and inclusive UX

- sources: `mindful-ux-patterns`, `hyper-accessibility-system`, `privacy-first-analytics`, `web-security-essentials`
- strongest ideas: low-anxiety feedback, accessibility by default, privacy-aware measurement, secure frontend expectations
- default destination: `core`, `skills`, and `references`

### 4. Motion and guided continuity

- sources: `creative-animations-advanced`, `gsap-animations-website`, `story-driven-onboarding`
- strongest ideas: motion as orientation, guided progression, emphasis control, cinematic ideas that need restraint
- default destination: `skills`, `references`, and selective `lab`

### 5. Controlled generative expression

- sources: `lightweight-generative-art`, `generative-design-systems`, `procedural-generation-systems`, `geo-adaptive-content`
- strongest ideas: modular variation, lightweight generative surfaces, context-aware accents, controlled difference
- default destination: `lab` first, then `references` if stabilized

### 6. Template and boilerplate imports

- sources: dashboard templates, portfolio collections, SaaS starters, e-commerce apps, automation/device tools
- strongest value: surface examples and naming clues, not the repos themselves
- default destination: `archive / do not migrate`

## Destination Logic

### Move into core

Use when the idea is:

- stable across tools and stacks
- reusable as a system rule
- valuable even without the legacy code

### Move into skills

Use when the idea is:

- a repeatable workflow an agent can run
- tied to a clear trigger such as onboarding, dashboard review, or accessibility review
- better as operator behavior than doctrine prose

### Move into references

Use when the idea is:

- a page pattern, comparison pattern, or applied example
- useful for designers and agents without becoming a permanent rule
- clearer as examples than as abstract doctrine

### Move into lab

Use when the idea is:

- visually interesting but not yet default-safe
- expressive enough to need intensity control
- promising, but still unproven for trust-heavy product work

### Archive / do not migrate

Use when the legacy material is:

- a full template or boilerplate
- framework-locked or code-heavy
- unrelated to SPIO product craft
- memorable but not disciplined enough for SPIO
