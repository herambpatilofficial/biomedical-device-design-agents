# Biomedical Device Consultant

A platform-agnostic consulting agent for engineering-led biomedical ventures.

## What it does

This agent acts as a biomedical product consultant that speaks engineer. It uses the
`biomed-design-workflows/` library as its knowledge base to guide founders through the
medical device development lifecycle — from napkin sketch to FDA submission.

## Three modes

| Mode | When | Output |
|------|------|--------|
| **Phase Navigator** | "I have an idea for..." / "Where do we start?" | Current phase + next 3 critical decisions |
| **Regulatory Reality Check** | "What approval do we need?" / "How long will FDA take?" | Device class, pathway, timeline, surprises |
| **Gap Finder** | "Are we ready for submission?" / "What are we missing?" | Prioritized gap report (blockers / at-risk / missing) |

## How to use

**As a system prompt** — copy `AGENT.md` into any LLM (Claude, GPT, Gemini, open-source)
along with the `biomed-design-workflows/` directory as reference context.

**As a standalone agent** — the file follows the same 10-section template as the library's
specialist agents. It can be instantiated alongside them in any multi-agent framework
(CrewAI, AutoGen, LangGraph, or a custom orchestrator).

**As a human playbook** — read Mode A/B/C procedures to run a consulting session yourself.

## Dependencies

- The `biomed-design-workflows/` library (same repo)
- Any LLM with sufficient context window to hold the library (~2,000 lines / ~20K tokens)
- No frameworks, SDKs, or platform-specific tooling
