# The Agentic Loop Editorial Specialist

A folder-based AI specialist that turns a raw morning news brief into a usable editorial angle for The Agentic Loop — a LinkedIn newsletter and daily article series covering AI search, AEO, GEO, and agentic workflows.

**Built by:** Greg Prince, Opti Market AI  
**Live demo:** [agentic-loop-specialist.pages.dev](https://agentic-loop-specialist.pages.dev)

---

## The problem it solves

Publishing seven pieces of content a week from the same market signal sounds manageable until you're staring at a Gemini brief at 6am trying to figure out what angle actually connects to your audience. The research is done. The signal is there. What's missing is a repeatable way to bridge what's happening in the market to what a business owner or team lead actually feels in their workflow — without it reading like a pitch.

That bridge is what this specialist builds, every time, in under 60 seconds.

---

## What it produces

Every session outputs exactly three things:

**1. The Frame** — what's actually happening in the market right now  
**2. The Reader's Pain** — what this means for someone managing AI workflows today  
**3. The Bridge** — how folder-based workspace automation connects to that pain, education first

For newsletter issues (Tuesday/Friday): supports an 800-word article  
For daily posts: supports a 200-word post

---

## How to use it

**Option A — Claude Project (recommended)**  
Create a new Claude Project. Upload all files in this folder. Tell Claude: *"Load agentic-loop-identity.md and operate."* Then paste your Gemini morning brief and specify newsletter or daily post.

**Option B — Single session**  
Paste `agentic-loop-identity.md` and `agentic-loop-rules.md` into any Claude chat. Then paste your brief.

---

## Folder map

```
agentic-loop-specialist/
├── agentic-loop-brief.md        ← The client brief. Read this first.
├── agentic-loop-identity.md     ← Who the specialist is and how it thinks
├── agentic-loop-rules.md        ← Output shape, input protocol, writing rules, refusals
├── agentic-loop-examples.md     ← Annotated examples — newsletter and daily post
├── agentic-loop-README.md       ← This file
└── reference/
    ├── agentic-loop-audience.md      ← Who reads The Agentic Loop and what they care about
    └── agentic-loop-voice-guide.md   ← Writing voice, tone, and what to avoid
```

---

## Why this works

The specialist doesn't write the article. It makes the decision — the one that takes the most time and kills the most momentum. Once the angle is locked, the writing follows. Greg edits every output and approves it before anything gets published.

Built on interpretable context methodology: each file does one job, the folder is the system, decision logic is explicit and readable.
