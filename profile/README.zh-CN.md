<p align="center"><img src="./assets/banner.png" alt="Context for AI：为 AI Agent 构建软件工程上下文" width="100%"></p>

<p align="center">
  <a href="https://context4ai.org">官网</a> ·
  <a href="https://context4ai.org/context/">文档</a> ·
  <a href="https://context4ai.org/intro/">4 分钟介绍</a> ·
  <a href="https://context4ai.github.io/benchmark-context-vs-anthropic-wiki/kb/">示例知识站点</a> ·
  <a href="https://github.com/context4ai">English</a>
</p>

## 关于我们

AI Agent 能读代码、跑命令、改代码，但每次任务都从零开始：重新检索原始仓库，猜测团队约定，也分不清一份文档是否还有效。真正能帮到它们的知识其实早已存在，只是分散在代码、设计文档、聊天记录和系统作者的脑子里。

**Context for AI** 开发开源工具，把这些知识变成 Agent 可以信赖的知识：为 Agent 而写、有来源依据、经团队审阅，并随代码变化持续更新。我们像对待代码一样对待知识：有来源、经审阅、带版本、可验证、能交付。

## 核心项目 Context

[**Context**](https://github.com/context4ai/context) 是面向研发团队与 AI Agent 的知识工作流。它把代码仓库、文档、笔记和历史 Agent 会话整理成经过审阅、带版本的知识，每条结论都能追溯到来源。Agent 先读知识，需要精确细节时再沿证据链读取原文。

<p align="center"><img src="./assets/ecosystem.zh-CN.png" alt="各类来源进入 Context；Context 由 Agent Graph 驱动工作流、通过 Source Graph 读取代码，产出知识包、文档站与 llms.txt 供 Agent 使用" width="100%"></p>

- **知识即索引。** Indexer 技能从每类来源中抽取要点，形成紧凑的知识库，体积约为来源的百分之一。
- **可追溯的证据。** 每个小节都记录文件、行范围和版本。
- **工作流，而不是一次性摘要。** 规划、审阅闸门、版本与变更日志，让团队可以数月持续维护同一份知识。
- **在你已有的 Agent 里运行。** 通过插件和 CLI，在 Claude Code、Codex、Cursor 或团队聊天机器人中使用。

```bash
npm install -g @c4a/context-cli@latest
context plugin install
```

## 项目

| 项目 | 做什么 |
|---|---|
| [**context**](https://github.com/context4ai/context) | 面向研发团队与 AI Agent 的知识工作流：把代码、文档和笔记整理成经过审阅、带版本、证据可追溯的知识。 |
| [**agent-graph**](https://github.com/context4ai/agent-graph) | 面向 Agent Skills 的 Graph Engineering：动态发现上下文，构建可观测、可测试、可恢复的 Agent 工作流的规范与工具链。Context 的工作流运行在它之上。 |
| [**sourcegraph**](https://github.com/context4ai/sourcegraph) | 固定 Git 版本的毫秒级代码搜索与阅读，通过网页、HTTP、MCP 和 CLI 供人、脚本和 AI Agent 使用。Context 通过它读取代码证据。 |
| [**portal**](https://github.com/context4ai/portal) | 社区门户与知识网站 [context4ai.org](https://context4ai.org)，本身也由 Context 构建。 |
| [**benchmark-context-vs-anthropic-wiki**](https://github.com/context4ai/benchmark-context-vs-anthropic-wiki) | Context 与 Anthropic Managed Agents 知识 Wiki 示例的对比：同一语料、同一组题目，比较建库与作答的成本、耗时和准确率。 |

## 在企业中

Context 已在多家大型企业的研发团队中使用。各企业运行基于社区版的内部版本：工作流、知识格式、审阅闸门和技能保持一致，各企业在此之上接入自己的基础设施。

<p align="center"><img src="./assets/enterprise.zh-CN.png" alt="企业知识经内部 Indexer 进入社区版 Context，再经托管 Agent 平台送达团队聊天机器人和编码 Agent，底层是代码搜索、知识包平台和使用数据；企业名称已脱敏" width="100%"></p>

- **Agent 服务。** 托管 Agent 平台运行知识 Bot、定时更新和运行报告。
- **IM 入口。** 研发人员在团队聊天中提问，以卡片形式收到带证据链接的回答。
- **内部 Indexer。** 针对公司框架、内部文档和数据定义的扩展，与社区 Indexer 遵循同一套 Indexer 契约。
- **内部基础设施。** 代码搜索、知识包平台与使用数据。

内部版本由每个社区版本转换而来：改进先在开源侧落地，企业专有内容不会进入社区仓库。

## 测评

| 测评 | 结果 |
|---|---|
| [Context vs Anthropic Wiki](https://context4ai.github.io/benchmark-context-vs-anthropic-wiki/) | 在示例公开的 10 道题上准确率持平；用 Claude Haiku 作答时，Context 每题便宜 31%，快约 8.5 秒。 |
| [知识测评 vs LLM-Wiki](https://context4ai.org/context/pages/06602fd2c6c83d3113540066149a34b9.html) | 在 24 个关于生产 Monorepo 的真实开发者问题上，完全解决的问题更多，耗时不到一半，成本约为九分之一。 |

## 参与

从[快速开始](https://context4ai.org/context/pages/2d2cb920187a515c51a72c1c7b071ab6.html)入手，到 [GitHub Discussions](https://github.com/context4ai/context/discussions) 提问；提交 Pull Request 前请阅读 [CONTRIBUTING.md](https://github.com/context4ai/context/blob/main/CONTRIBUTING.md)。所有项目均采用 MIT 许可证。
