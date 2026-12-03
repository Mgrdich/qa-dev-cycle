# qa-dev-cycle

A [Claude Code](https://claude.com/claude-code) skill that runs a simulated QA ↔ developer cycle on your work before real QA sees it.

Several QA subagents attack the change and file virtual Jira tickets. A triage agent judges each ticket. Developer agents fix the valid ones, and the QA agent who filed each ticket re-tests it and accepts or reopens. The loop repeats until nothing is open or a round cap is hit, and every ticket's history is tracked on a live board page.

## Install

```bash
git clone https://github.com/tukhar/qa-dev-cycle ~/.claude/skills/qa-dev-cycle
```

Then ask Claude Code to "run a QA/dev cycle on <feature>" or "play QA against ourselves".

## Contents

- `SKILL.md`: the coordinator procedure and rules
- `templates/`: briefs for the QA, triage and developer agents, and the verify message
- `scripts/ingest.py`: adds a QA agent's JSON tickets to `tickets.json`
- `scripts/board.py`: renders `tickets.json` as a board page (`site/index.html`)

## Guardrails

QA agents never edit the repo, developer agents never commit, only one developer writes a given file at a time, and paid or live calls stay within a budget you set.

## License

MIT
