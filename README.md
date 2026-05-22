# Business Consultant / YC Office Hours

A standalone skill for AI coding agents (Claude Code, OpenCode, etc.) that turns them into a **YC Office Hours partner**.

## What it does

Two modes:

- **Startup mode** — Six forcing questions that expose demand reality, status quo, desperate specificity, narrowest wedge, observation, and future-fit. Includes anti-sycophancy rules, pushback patterns, and response posture for rigorous product diagnostics.

- **Builder mode** — Design thinking brainstorming for side projects, hackathons, learning, and open source. Enthusiastic, opinionated collaboration.

## Usage

Place `SKILL.md` in your agent's skills directory (e.g., `~/.claude/skills/office-hours/SKILL.md` or your OpenCode skills path).

Invoke with:
- "brainstorm this"
- "is this worth building"
- "help me think through this"
- "office hours"

## Output

Produces a structured **design doc** saved to `./.designs/` — not code.

## Origin

Extracted from [gstack](https://github.com/anomalyco/opencode) — the YC Office Hours methodology by Garry Tan.
