<p align="center"><img src="./assets/banner.png" alt="Context for AI: building software engineering context for AI agents" width="100%"></p>

<p align="center">
  <a href="https://context4ai.org">Website</a> ·
  <a href="https://context4ai.org/context/">Documentation</a> ·
  <a href="https://context4ai.org/intro/">4-minute intro</a> ·
  <a href="https://context4ai.github.io/benchmark-context-vs-anthropic-wiki/kb/">Demo knowledge site</a> ·
  <a href="https://github.com/context4ai/.github/blob/main/profile/README.zh-CN.md">中文</a>
</p>

## About us

AI agents can read code, run commands and write changes, yet every task starts cold. They search raw repositories again, guess at conventions, and cannot tell whether a document is still current. The knowledge that would help them already exists, spread across code, design documents, chat threads and the memories of the engineers who built the system.

**Context for AI** builds open-source tools that turn that knowledge into something agents can rely on: knowledge that is written for agents, grounded in its sources, reviewed by the team and kept current as the code moves. We treat knowledge the way engineering teams treat code — sourced, reviewed, versioned, tested and delivered.

## Context, the core project

[**Context**](https://github.com/context4ai/context) is a knowledge workflow for engineering teams and their AI agents. It turns code repositories, documents, notes and past agent sessions into reviewed, versioned knowledge in which every claim leads back to its source. Agents read the knowledge first and follow its evidence chain to the original only when they need exact detail.

<p align="center"><img src="./assets/ecosystem.png" alt="Sources flow into Context, which runs on Agent Graph and reads code through Source Graph, and is delivered as knowledge packages, documentation sites and llms.txt for agents" width="100%"></p>

- **Knowledge as an index.** Indexer Skills extract what matters from each source into a compact knowledge base, about 1/100 of the source size.
- **Evidence you can follow.** Every section records its file, line range and revision.
- **A workflow, not a summarizer.** Planning, review gates, versions and changelogs, so a team can maintain the same knowledge for months.
- **Runs in the agents you already use.** Claude Code, Codex, Cursor or a team chat bot, through a plugin and a CLI.

```bash
npm install -g @c4a/context-cli@latest
context plugin install
```

## Projects

| Project | What it does |
|---|---|
| [**context**](https://github.com/context4ai/context) | A knowledge workflow for engineering teams and their AI agents: turn code, documents and notes into reviewed, versioned knowledge with traceable evidence. |
| [**agent-graph**](https://github.com/context4ai/agent-graph) | Graph Engineering for Agent Skills: a specification and toolchain for dynamically discovering context and building observable, testable and recoverable agent workflows. Context's workflow runs on it. |
| [**sourcegraph**](https://github.com/context4ai/sourcegraph) | Millisecond code search and reading at pinned Git revisions for people, scripts and AI agents, over web, HTTP, MCP and CLI. Context reads code evidence through it. |
| [**portal**](https://github.com/context4ai/portal) | The community portal and knowledge website, [context4ai.org](https://context4ai.org), itself built with Context. |
| [**benchmark-context-vs-anthropic-wiki**](https://github.com/context4ai/benchmark-context-vs-anthropic-wiki) | Context vs the knowledge-wiki quickstart from Anthropic's Managed Agents: same corpus, same questions; build and answer cost, time and accuracy. |

## In the enterprise

Context is in use by R&D teams at several large enterprises. Each runs an internal edition built on the community release: the workflow, knowledge format, review gates and Skills stay the same, and each company connects its own infrastructure on top.

<p align="center"><img src="./assets/enterprise.png" alt="Company knowledge enters the community Context core through internal Indexers and reaches team chat bots and coding agents through a managed agent platform, on top of code search, a package platform and usage metrics; company names are masked" width="100%"></p>

- **Agent services.** A managed agent platform runs knowledge bots, scheduled updates and run reports.
- **IM entry.** Engineers ask in team chat and get answers as cards, with links to the evidence.
- **Internal Indexers.** Extensions for company frameworks, internal documents and data definitions, built on the same Indexer contract as the community Indexers.
- **Internal infrastructure.** Code search, a knowledge package platform and usage metrics.

Internal editions are converted from each community release, so improvements land in the open first, and company-specific content never enters the community repositories.

## Benchmarks

| Benchmark | Result |
|---|---|
| [Context vs Anthropic Wiki](https://context4ai.github.io/benchmark-context-vs-anthropic-wiki/) | On the quickstart's 10 published questions, accuracy is level; answering with Claude Haiku, Context is 31% cheaper and about 8.5 s faster per answer. |
| [Knowledge Evaluation vs LLM-Wiki](https://context4ai.org/context/pages/06602fd2c6c83d3113540066149a34b9.html) | On 24 real developer questions about a production monorepo, more questions fully solved in less than half the time, at about a ninth of the cost. |

## Get involved

Start with the [Quick Start](https://context4ai.org/context/pages/2d2cb920187a515c51a72c1c7b071ab6.html), ask in [GitHub Discussions](https://github.com/context4ai/context/discussions), and read [CONTRIBUTING.md](https://github.com/context4ai/context/blob/main/CONTRIBUTING.md) before opening a pull request. All projects are MIT-licensed.
