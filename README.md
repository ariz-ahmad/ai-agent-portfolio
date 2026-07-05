# AI Agent Engineering — Project Portfolio

Six agent-engineering projects, each a standalone repo, each built by extending
real code from *AI Agents in Action* rather than starting from scratch. The
throughline isn't the code — it's what happened every time something was
actually **run** instead of assumed: real bugs surfaced, a couple of textbook
assumptions turned out wrong, and every gap that couldn't be verified got
disclosed instead of hidden.

## Projects

| # | Project | What it demonstrates | Repo |
|---|---|---|---|
| 01 | **A2A Handshake Demo** | Agent-to-Agent protocol: discovery, JSON-RPC dispatch, spec-compliant error handling between two independent agents | [a2a-handshake-demo](https://github.com/ariz-ahmad/a2a-handshake-demo) |
| 02 | **Weather MCP Server** | A published Model Context Protocol server — tools, a resource, and a prompt template over both stdio and SSE | [weather-mcp-server](https://github.com/ariz-ahmad/weather-mcp-server) |
| 03 | **RAG Assistant + Eval Suite** | Hybrid retrieval, forced citations, a groundedness guardrail, and a published eval score (not just a demo) | [agents-sdk-rag-assistant](https://github.com/ariz-ahmad/agents-sdk-rag-assistant) |
| 04 | **Voice Inventory Tracker** | Realtime voice agent (WebRTC) with a custom backend tool that's actually safe to retry | [voice-inventory-tracker](https://github.com/ariz-ahmad/voice-inventory-tracker) |
| 05 | **AI/LLM Digest Agent** | Multi-agent deep-research loop, bounded by real cost/iteration limits, automated on a real weekly schedule | [ai-digest-research-agent](https://github.com/ariz-ahmad/ai-digest-research-agent) |
| 06 | **Cognitive Incident-Response Agent** | Full cognitive architecture (perception/planning/execution/evaluation/attention/memory) with metacognition, benchmarked against a flat baseline | [cognitive-incident-agent](https://github.com/ariz-ahmad/cognitive-incident-agent) |

## Verification ledger

Everything below was found by actually running the project end to end — not
by reading the code and assuming it worked.

**9 real bugs found and fixed:**

- RAG eval set asserted the SDK has "three tool categories" — the docs
  actually list five. Caught by checking the source, not trusting the first
  draft.
- The RAG groundedness guardrail was flagging faithful paraphrases as
  fabrication (15.8% false-block rate). Re-tuned to judge substance over
  wording — down to 5.3%.
- The book's Brave Search MCP package (`@anthropic/brave-search-mcp`) 404s on
  npm, and no API key was configured. Swapped to the Agents SDK's built-in
  `WebSearchTool` — used in both the digest agent and the cognitive agent.
- First real research-agent run (`max_iterations=6`) produced an incomplete
  digest (1 of 3 sub-topics). Raised the cap based on the observed shortfall,
  not a guess, and re-ran for a genuinely complete report.
- The memory MCP server's `search_nodes` does exact substring matching, not
  fuzzy search — silent empty results until the module was told to query one
  keyword at a time.
- The cognitive agent's perception module classified a plain lookup question
  as "ambiguous" — its definition of ambiguity was broad enough to cover
  almost any real question.
- The book's own attention-routing logic made `EVALUATE` structurally
  unreachable — confidence silently froze at 0.5 for an entire run. Only
  surfaced by running the full assembled loop, never showed up testing
  modules in isolation.
- Stagnation/contradiction signals were never cleared once acted on in that
  same reference logic, causing an infinite re-planning loop.
- A confident early hypothesis could terminate a multi-part plan before the
  rest was tested — the same partial-answer failure as the flat baseline —
  until a plan-completion guard was added.

**3 gaps disclosed, then closed for real:**

- Docker build/run for the voice inventory tracker was unverified in the dev
  environment (daemon wasn't running) — later actually built, run, and
  curl-tested in a real container.
- The digest agent's GitHub Actions workflow was written but never executed
  — later actually dispatched in the real repo and confirmed to run the full
  research loop and commit a real digest back automatically
  ([run 28735189483](https://github.com/ariz-ahmad/ai-digest-research-agent/actions/runs/28735189483)).
- Live mic + Realtime voice session for the inventory tracker still needs a
  human with a real microphone — outside what any automated environment can
  drive.

## The capstone comparison

Project 06 benchmarks the full cognitive architecture against a flat ReAct
agent on the same five incident-diagnosis queries:

| Query type | Flat baseline | Cognitive agent | Result |
|---|---|---|---|
| Already-tried-and-failed fix | Correct | Correct + full audit trail | Tie |
| Genuinely ambiguous | Guesses one cause | Asks a clarifying question first | **Win** |
| Needs two combined causes | Finds only one | Combines both, with fixes for both | **Win** |
| Simple, single-doc lookup | Correct, direct | Correct, direct, no over-engineering | Tie |
| Outside the knowledge base | Fabricates confidently | Discloses "can't ground this" first | **Win** |

2 wins, 2 ties, 0 losses — and the wins are exactly the two failure modes
(ambiguity, knowledge boundaries) a flat single-shot agent has no mechanism to
catch at all.

## Stack

Python · OpenAI Agents SDK · FastAPI · Model Context Protocol (MCP) ·
ChromaDB · WebRTC / OpenAI Realtime API · GitHub Actions · Docker
