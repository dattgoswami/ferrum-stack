# Ferrum Stack

Building blocks for coding agents, in Rust and Python: agent runtimes, tools, memory, evals, and the
services that run them. This repo is the map. Each project lives in its own repo.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/stack-dark.svg">
  <img alt="Five Ferrum layers: agents, tools, memory and evals, runtime, and foundations, plus three standalone tools." src="docs/stack-light.svg">
</picture>

## Start here

- **See whether an agent can learn with a frozen model:** [cl-agent](https://github.com/dattgoswami/cl-agent) has the experiment, paper, and raw data.
- **Put one gateway in front of web, model, and tool traffic:** [ferrum-gateway](https://github.com/dattgoswami/ferrum-gateway).
- **Serve a local model from Rust:** [axon](https://github.com/dattgoswami/axon).

## Projects

**Agents**

| Project | Language | What it does |
|---|---|---|
| [forge-agent](https://github.com/dattgoswami/forge-agent) | Python | Coding agent that works test-first and logs every outcome so later runs can use it. |
| [ferrum-agent](https://github.com/dattgoswami/ferrum-agent) | Python | Plans, delegates, executes, and reviews work across agents, with human approval. |
| [cl-agent](https://github.com/dattgoswami/cl-agent) | Python | Captures agent runs, replays them, and turns them into reusable skills without fine-tuning. |
| [java-code-review-agent](https://github.com/dattgoswami/java-code-review-agent) | Python | Reviews Java repos with static analysis first, then an LLM that ranks and explains findings. |

**Tools**

| Project | Language | What it does |
|---|---|---|
| [ferrum-mcp](https://github.com/dattgoswami/ferrum-mcp) | Rust | MCP server with file, search, test, and git tools, limited to the workspaces you allow. |
| [ap2-rust](https://github.com/dattgoswami/ap2-rust) | Rust | Agent Payments Protocol: signed mandates, receipts, and constraint checks. |
| [taste-memory](https://github.com/dattgoswami/taste-memory) | Python | User preferences and versioned prompts for agents. |

**Memory and evals**

| Project | Language | What it does |
|---|---|---|
| [ferrum-memory](https://github.com/dattgoswami/ferrum-memory) | Python | Working memory, hybrid search, and prioritized replay of past episodes. |
| [synapse](https://github.com/dattgoswami/synapse) | Rust | In-memory graph database for agent goals, plans, steps, and outcomes. |
| [ferrum-evals](https://github.com/dattgoswami/ferrum-evals) | Python | Scores correctness, safety, and trajectories, plus continual-learning metrics. |
| [learning-layer](https://github.com/dattgoswami/learning-layer) | Python | Turns repeated agent failures into skills, and keeps a skill only if it beats a frozen test suite. |
| [the-measurement-standard](https://github.com/dattgoswami/the-measurement-standard) | Python | Protocol and tool for measuring whether an agent improved while its model stayed frozen. |
| [PersonalKB](https://github.com/dattgoswami/PersonalKB) | Python | Offline question answering over your own technical library. |

**Runtime**

| Project | Language | What it does |
|---|---|---|
| [ferrum-gateway](https://github.com/dattgoswami/ferrum-gateway) | Rust | Routing, auth, rate limits, and streaming for HTTP, with optional LLM and MCP adapters. |
| [secure-agent-runner](https://github.com/dattgoswami/secure-agent-runner) | Rust | Runs agent commands under policy, with workspace snapshots and replayable results. |
| [axon](https://github.com/dattgoswami/axon) | Rust | LLM inference server with dynamic batching and token streaming. |
| [ferrum-relay](https://github.com/dattgoswami/ferrum-relay) | Rust | Submit a fetch or compute job over HTTP and poll for the result. |
| [tokengate](https://github.com/dattgoswami/tokengate) | Rust | Token usage metering and exact-decimal cost tracking. |

**Foundations**

| Project | Language | What it does |
|---|---|---|
| [ferrum-core](https://github.com/dattgoswami/ferrum-core) | Rust | Shared errors, JSON logging, and tracing. Published on [crates.io](https://crates.io/crates/ferrum-core). |
| [forge-core](https://github.com/dattgoswami/forge-core) | Python | Shared tools, schemas, guardrails, and a Docker sandbox. |
| [nova-api-openstack](https://github.com/dattgoswami/nova-api-openstack) | Python | Proof of concept of the OpenStack VM lifecycle API. |

## Works on its own

These don't need anything above.

| Project | Language | What it does |
|---|---|---|
| [mcp-callguard](https://github.com/dattgoswami/mcp-callguard) | Python | Firewall for MCP tool calls: allow, deny, or ask, redact secrets, and keep an audit log. |
| [agent-flight-recorder](https://github.com/dattgoswami/agent-flight-recorder) | Rust, Python | Signed, tamper-evident records of what an agent did, which anyone can replay and verify. |
| [improvement-gate](https://github.com/dattgoswami/improvement-gate) | JavaScript | GitHub Action that fails a pull request when a metric you chose gets worse. |

## More detail

[docs/architecture.md](docs/architecture.md) has the full design: how the pieces connect, the agent loop,
and the port map.

## License

[Apache-2.0](LICENSE). Each linked project has its own license.
