# AI Agent Engineering — Project Portfolio

Two connected projects, built by extending real code and concepts from
*AI Agents in Action* (Manning, ISBN 9781633434530) — not six shallow demos,
but a small system where the second project genuinely depends on the first.
The throughline: every claim here was verified by actually running the
thing, not by reading the code and assuming it worked — real bugs surfaced,
a couple of textbook assumptions turned out wrong, and every result that
looked "too clean" got re-checked rather than reported as-is.

## Projects

| # | Project | What it demonstrates | Repo |
|---|---|---|---|
| 01 | **RAG Platform** | Hybrid retrieval over the real OpenAI Agents SDK docs, exposed as a genuine MCP server, with a published eval score (94.7%), an enforced groundedness guardrail, and real Phoenix tracing | [agents-sdk-rag-assistant](https://github.com/ariz-ahmad/agents-sdk-rag-assistant) |
| 02 | **Cognitive SDK Advisor** | A full 6-module cognitive architecture with metacognitive safeguards, connected to Project 01's retrieval server at runtime, benchmarked against all four classical reasoning patterns (Chain-of-Thought, ReAct, Tree-of-Thought, Reflexion) | [cognitive-sdk-advisor](https://github.com/ariz-ahmad/cognitive-sdk-advisor) |

**Why two, not six**: an earlier version of this portfolio had six
independent, shallower projects. Depth beat breadth — these two are built to
the same real-domain, real-verification standard, and Project 02 literally
runs on Project 01 rather than sitting next to it unrelated.

## How they connect

Project 02's "go investigate" stage has no private knowledge base of its
own. It connects, at runtime, to Project 01's retrieval MCP server over the
same protocol any MCP client would use — the same server Project 01 answers
questions with directly. Two independently-deployable systems, one shared
capability, composed the way real internal services are.

## Verification ledger

Everything below was found by actually running each project end to end.

**Real bugs found and fixed:**

- An eval question in Project 01 asserted the SDK has "three tool
  categories" — the docs actually list five. Caught by checking the
  source, not trusting the first draft.
- The groundedness guardrail was flagging faithful paraphrases as
  fabrication (15.8% false-block rate). Re-tuned to judge substance over
  wording — down to 5.3%.
- The old groundedness check relied on a process-local Python variable the
  search tools mutated as a side effect. That silently breaks once
  retrieval moves to a separate MCP server process (no shared memory
  across processes) — a real architectural bug only visible after
  splitting retrieval out into its own server. Fixed by reading the
  retrieved context back out of the run's own recorded tool-call history
  instead.
- The book's own attention-routing logic made `EVALUATE` structurally
  unreachable in Project 02 — confidence silently froze at 0.5 for an
  entire run. Only surfaced by running the full assembled loop; never
  showed up testing modules in isolation.
- Stagnation/contradiction signals were never cleared once acted on in
  that same reference logic, causing an infinite re-planning loop.
- A confident early hypothesis could terminate a multi-part plan before
  the rest was tested, until a plan-completion guard was added.

**Gaps disclosed, then closed for real:**

- Phoenix tracing was wired up but unverified until Docker was actually
  available in-session — then verified with a real screenshot: 78
  recorded spans, real cost ($0.11), real latency percentiles.

## The honest comparison, not a clean sweep

Project 02 benchmarks the full cognitive architecture against **four**
reasoning patterns from the book (not just one) on five questions grounded
in real, verified Agents SDK documentation facts:

| Question | What happened | Verdict |
|---|---|---|
| Already-checked-and-still-broken | ReAct, ToT, Reflexion, and the cognitive agent all found the real documented answer. CoT alone (no retrieval) gave a plausible but subtly wrong explanation. | Ties the grounded baselines, **beats ungrounded CoT** |
| Genuinely ambiguous | All five gave a similar, reasonable multi-cause answer | Tie |
| Compositional (compare two concepts) | All five compared correctly | Tie |
| Simple lookup | All five correct, appropriately direct | Tie |
| Blends a real fact with an unverified premise | All **four baselines** confidently blended both with no disclosure. The cognitive agent explicitly separated confirmed fact from unconfirmed premise. | **Clear win** |

The honest takeaway: reasoning patterns with real retrieval access are
already strong on grounded documentation questions. Where the added
cognitive architecture actually earns its complexity is narrower and more
specific than "wins everywhere" — it's knowledge-boundary awareness, catching
the moment a partial finding gets silently over-extended into a fully
confident answer. That's a smaller, truer claim than a clean sweep, and it's
what the book's chapter 10 is actually arguing.

## Stack

Python · OpenAI Agents SDK · Model Context Protocol (MCP) · ChromaDB ·
Arize Phoenix · GitHub Actions · pytest
