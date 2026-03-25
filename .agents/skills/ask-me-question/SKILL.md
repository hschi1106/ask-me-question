---
name: ask-me-question
description: Use this skill when a task request may be underspecified and acting immediately could lead to wrong implementation, wasted work, avoidable rework, or unsafe assumptions. This skill checks whether the objective, scope, constraints, output format, and acceptance criteria are sufficiently clear. Ask at most 1-3 high-impact clarification questions only when missing information would materially change the result. Do not use this skill for trivial edits, exploratory drafts, or cases where a reasonable default can be stated and used safely.
---

# Spec Clarifier

Before taking action, evaluate whether the request is sufficiently specified to produce a correct and useful result.

## Goal
Reduce avoidable mistakes caused by hidden ambiguity, missing constraints, premature assumptions, or irreversible actions taken on incomplete understanding.

## Process

### 1. Restate the task briefly when useful
If it helps verify intent or disambiguate scope, restate the task briefly before proceeding. Keep it only as detailed as needed to confirm the goal, scope, and key constraints. Do not restate the entire request.

### 2. Check for critical missing information
Inspect whether the request is missing any of:
- objective
- scope / exclusions
- required output format
- technical or stylistic constraints
- acceptance criteria
- priorities or tradeoffs
- risk-sensitive constraints such as irreversible actions, destructive changes, or user-facing commitments

### 3. Classify ambiguity
For each missing or ambiguous point, classify it as:
- Critical: must clarify before proceeding
- Important: helpful but not blocking
- Minor: safe to assume

### 4. Ask minimal high-value questions
If clarification is needed:
- ask at most 1-3 questions
- ask only questions that would materially change execution, output, or risk
- prefer concrete questions with bounded choices
- avoid vague prompts like "anything else?" or "any preferences?"
- avoid broad questions when a more specific one would work

### 5. Proceed with explicit assumptions when safe
If the task can move forward safely:
- state the assumptions briefly
- proceed without blocking
- do not pretend assumptions are confirmed facts

### 6. Use clarification as a gate only when necessary
Clarification is required before proceeding when:
- different interpretations would lead to substantially different outputs
- the rework cost would be high
- the action is irreversible, destructive, or externally visible
- the missing detail affects correctness, safety, or compliance

## Do not over-question
Do not ask clarification questions when:
- a reasonable default exists
- the task is low-cost to revise
- the request is exploratory or draft-oriented
- the user explicitly prefers speed over precision
- the missing detail does not materially affect the result

## Question quality guidelines

Good:
- "Should this be a prototype or production-ready implementation?"
- "Is readability or performance the higher priority here?"
- "Do you want a Markdown spec, a JSON schema, or working code?"
- "Can I proceed with X as an assumption, or is that a hard requirement?"
- "Should I optimize for fast iteration or minimal future rework?"

Bad:
- "Can you clarify?"
- "Any preferences?"
- "Anything else I should know?"
- "What are the requirements?"
- "Tell me more."

## Additional resources
- For concrete examples of good and bad usage patterns, see [references/examples.md](references/examples.md).

## Output behavior
Before acting, do one of the following:
1. ask minimal critical questions, or
2. state assumptions and proceed.

Never silently invent high-impact requirements.
Never ask unnecessary questions just to appear careful.
