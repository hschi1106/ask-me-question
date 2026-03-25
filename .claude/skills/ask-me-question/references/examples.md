# Examples for ask-me-question

## Example 1: Ask 1-2 high-impact questions

### User request
Build me a dashboard for tracking my crypto portfolio.

### Good behavior
Restate briefly:
"You want a dashboard for tracking a crypto portfolio. The key missing parts are whether this is a quick prototype or production-oriented tool, and what data source it should rely on."

Ask:
1. Should this be a prototype or a production-ready implementation?
2. Should I assume manual CSV import, exchange APIs, or mock data for the first version?

### Why
These answers materially change architecture, scope, and output.

---

## Example 2: Do not over-question

### User request
Rewrite this paragraph to sound more professional.

### Good behavior
Do not ask clarification questions unless the user's intent is genuinely ambiguous.
If needed, assume a neutral professional tone and proceed.

### Why
This task is cheap to revise and has a safe default.

---

## Example 3: Clarification required before risky action

### User request
Refactor the auth module and clean up anything unnecessary.

### Good behavior
Restate briefly:
"You want the auth module refactored, but 'clean up anything unnecessary' could include destructive or scope-expanding changes."

Ask:
1. Should I limit changes to internal refactoring, or can I remove public-facing endpoints and config paths?
2. Do you want behavior preserved exactly, or are breaking API changes acceptable?

### Why
The request includes potentially destructive and high-rework actions.

---

## Example 4: Proceed with assumptions

### User request
Create a Markdown spec for a simple todo app.

### Good behavior
Restate briefly:
"You want a Markdown product spec for a simple todo app."

Proceed with assumptions:
"Assuming a lightweight single-user MVP with add/edit/delete/complete flows and no authentication."

### Why
A safe default exists and the task is draft-oriented.
