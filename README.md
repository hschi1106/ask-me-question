# ask-me-question

> 🤖 A multi-agent skill for one very specific habit:  
> **pause before guessing**

`ask-me-question` teaches coding agents to ask **fewer**, **sharper**, and **more consequential** clarification questions.

Instead of slowing everything down with generic follow-ups, it pushes the agent to ask only when ambiguity actually changes:

- correctness
- scope
- risk
- output format
- implementation direction

## ✨ Core Behavior

This skill tells an agent to:

- scan for missing objective, constraints, exclusions, and acceptance criteria
- classify ambiguity as `critical`, `important`, or `minor`
- ask at most `1-3` high-impact questions
- prefer concrete, bounded questions over vague prompts
- proceed with explicit assumptions when a safe default exists
- avoid inventing high-impact requirements silently

## 🧠 Tiny AI Stickers

- `🤖 multi-agent`
- `❓ 1-3 questions max`
- `🧭 ambiguity first`
- `⚠️ high-impact only`
- `🫧 no vague follow-ups`
- `🚀 assume-and-proceed when safe`

## 🪐 Supported Agents

| Agent | Path in this repo | Format |
| --- | --- | --- |
| Codex | `.agents/skills/ask-me-question/` | skill |
| Gemini CLI | `.agents/skills/ask-me-question/` | skill |
| Windsurf | `.agents/skills/ask-me-question/` | skill |
| Claude Code | `.claude/skills/ask-me-question/` | skill |
| GitHub Copilot | `.claude/skills/ask-me-question/` | skill |
| Cline | `.claude/skills/ask-me-question/` | skill |
| Cursor | `.cursor/rules/ask-me-question.mdc` | rule |

## 🗂️ Repo Layout

```text
.
├── .agents/skills/ask-me-question/
├── .claude/skills/ask-me-question/
└── .cursor/rules/ask-me-question.mdc
```

- `.agents/skills/ask-me-question/`
  Open-standard skill for Codex, Gemini CLI, and Windsurf.
- `.claude/skills/ask-me-question/`
  Claude-compatible skill for Claude Code, GitHub Copilot, and Cline.
- `.cursor/rules/ask-me-question.mdc`
  Cursor rule version of the same behavior.

## ⚡ Quick Install

### Codex

```bash
python3 ~/.codex/skills/.system/skill-installer/scripts/install-skill-from-github.py \
  --repo hschi1106/ask-me-question \
  --path .agents/skills/ask-me-question
```

Then restart Codex.

### Claude Code / GitHub Copilot / Cline

```bash
mkdir -p your-project/.claude/skills
cp -R .claude/skills/ask-me-question your-project/.claude/skills/
```

### Gemini CLI / Windsurf

```bash
mkdir -p your-project/.agents/skills
cp -R .agents/skills/ask-me-question your-project/.agents/skills/
```

Gemini CLI can also install from Git:

```bash
gemini skills install https://github.com/hschi1106/ask-me-question.git --path .agents/skills/ask-me-question
```

### Cursor

```bash
mkdir -p your-project/.cursor/rules
cp .cursor/rules/ask-me-question.mdc your-project/.cursor/rules/
```

## 🎯 Example

User request:

```text
Build me a dashboard for tracking my crypto portfolio.
```

Good behavior:

```text
You want a dashboard for tracking a crypto portfolio. The key missing parts are whether this is a quick prototype or production-oriented tool, and what data source it should rely on.

1. Should this be a prototype or a production-ready implementation?
2. Should I assume manual CSV import, exchange APIs, or mock data for the first version?
```

## 🧪 Validation

If you want to run the Codex validator locally:

```bash
python3 -m pip install pyyaml
python3 ~/.codex/skills/.system/skill-creator/scripts/quick_validate.py .agents/skills/ask-me-question
```

## 📄 License

MIT
