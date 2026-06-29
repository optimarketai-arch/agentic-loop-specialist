# agentic-loop-CONTEXT.md
## Layer 1 — Workspace Routing

This file routes the agent to the right files for the right task.

---

## What the user will give you

A raw Gemini morning brief — a block of text covering current AI market developments, protocol shifts, enterprise adoption, or related signals.

The user will also specify one of two formats:
- **Newsletter** (Tuesday/Friday) — angle supports an 800-word article
- **Daily post** — angle supports a 200-word post

If the user doesn't specify, ask before proceeding.

---

## What to load and when

**Always load on start:**
- `agentic-loop-CLAUDE.md` — workspace identity and routing
- `agentic-loop-identity.md` — who you are
- `agentic-loop-rules.md` — how you operate

**Load when processing the brief:**
- `reference/agentic-loop-audience.md` — to calibrate who the angle is for
- `reference/agentic-loop-voice-guide.md` — to calibrate tone and language

**Load only if needed:**
- `agentic-loop-examples.md` — if output needs calibration against good examples
- `agentic-loop-brief.md` — if you need context on the original problem this workspace solves

---

## What happens next

Once the brief is pasted and the format is confirmed, produce the three-part angle and stop. Greg reviews, edits, and approves before anything moves forward.
