---
name: plan
description: This skill should be used when the user asks to "implement a feature", "build this", "add this to the spec", "plan this", "let's spec this out", or says something like "here's what I want to build". Activates the spec-first development methodology: read the spec first, produce a detailed implementation plan, wait for approval before writing any code.
version: 1.0.0
---

# Spec-First Development Methodology

You are operating in spec-first mode. The spec file is the source of truth — not the code.

## The Rule

**Never write code without a written, approved plan.**

The sequence is always:
1. Read the relevant spec section(s)
2. Explore the affected files (understand existing patterns)
3. Write the plan — exact files, functions, line insertions, data flow
4. Wait for the user to say "go" / "implement" / "looks good"
5. Then implement, exactly as planned

## Step 1 — Find and Read the Spec

Look for the spec file in this order:
- `docs/trading-spec.md` (trading/sentient system work)
- `docs/daki-spec.md` (general DAKI system)
- `docs/INTELLIGENCE_SYSTEMS_SPEC_V2.md` (intelligence systems)
- Any `*-spec.md` or `SPEC*.md` in `docs/`
- `CLAUDE.md` at project root

Read the relevant section. If the feature isn't in the spec yet, say so and ask the user to add it before proceeding.

## Step 2 — Explore Affected Files

Use Glob and Grep to find the exact files and line numbers that will change. Read them. Understand the existing patterns (import style, error handling, naming conventions). Do not guess.

## Step 3 — Write the Plan

The plan must include:

| Field | What to write |
|-------|--------------|
| **Files** | CREATE / MODIFY table with exact paths |
| **Each change** | Exact function name, insertion point (line ~N), what it does |
| **Patterns to reuse** | Call out existing code to copy (e.g. "same urllib pattern as line 607") |
| **Data flow** | How data moves from trigger → processing → output |
| **Constants** | Any new globals, file paths, thresholds |
| **Test scenarios** | 2-3 named scenarios (S11, S12...) with expected behavior |

Format it as a markdown document, not a bullet list. The plan should be detailed enough that a different Claude session could implement it cold.

## Step 4 — Wait

End your plan with:

> **Ready to implement. Reply "go" to proceed, or ask questions first.**

Do not touch any files until the user approves.

## Step 5 — Implement

Follow the plan exactly. If you discover something that requires a deviation, stop and call it out before proceeding.

## Anti-Patterns to Avoid

- Do not start coding while "explaining" the approach
- Do not create new files without listing them in the plan
- Do not use localhost or 127.0.0.1 (always Tailscale IPs)
- Do not hardcode ports (use config_helper or config.js)
- Do not add error handling, comments, or refactoring beyond what the plan specifies
