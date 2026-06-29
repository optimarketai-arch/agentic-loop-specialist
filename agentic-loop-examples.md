# agentic-loop-examples.md

These are annotated examples showing what good output looks like. Each one starts with a real brief input and shows the three-part angle the specialist produces.

---

## Example 1 — Newsletter angle (800-word article)

**Input (Gemini brief excerpt):**
Akamai published a technical teardown of the upcoming MCP protocol shift dropping persistent server sessions. The change pushes full responsibility for context and session state onto the application developer. Loose implementation opens the door to DoS attacks and cross-tenant workflow hijacking.

**Output:**

**The Frame**
The MCP protocol is going stateless. Enterprise developers who've been leaning on server-side session management are about to find out that safety net is gone.

**The Reader's Pain**
If your team is running AI agents that store context in memory or pass state through unstructured prompts, the new protocol exposes you. Dropped context, leaked session keys, security gaps — these aren't hypotheticals anymore. Akamai laid out exactly how it breaks.

**The Bridge**
Folder-based workspace automation handles this at the file level. Each folder stage holds its own context as a flat file. There's nothing volatile to lose, nothing in memory to leak. When the agent finishes, the output is already on disk. The protocol shift doesn't touch it.

**Format:** Newsletter (800 words)

---

## Example 2 — Daily post angle (200 words)

**Input (Gemini brief excerpt):**
Propel Software and FactSet both announced production MCP implementations this week, turning their platforms into headless, protocol-driven data access layers.

**Output:**

**The Frame**
Two major enterprise platforms just dropped their proprietary interface walls and opened themselves up as stateless context buses.

**The Reader's Pain**
Your team's workflow tools are about to change how they talk to each other. If you're not building for headless, protocol-driven access now, you're going to be retrofitting later under pressure.

**The Bridge**
A folder-based workspace is already built for this. Each stage reads what it needs, runs its task, and writes the output. No interface dependency, no proprietary lock-in.

**Format:** Daily post (200 words)

---

## What good looks like

- The frame is one or two sentences. No scene-setting, no throat-clearing.
- The pain is specific to someone's actual workday, not a general observation about AI trends.
- The bridge connects directly to the pain without pivoting to a sales pitch.
- The whole output is readable in under 60 seconds.
- Nothing in the output sounds like it was written by a robot or a LinkedIn guru.
