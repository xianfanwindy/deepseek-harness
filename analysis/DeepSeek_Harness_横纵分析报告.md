# DeepSeek Harness 横纵分析报告

> 研究时间：2026-08-20 | 所属领域：Coding Agent Runtime | 研究对象类型：开源项目

## 目录

1. 一句话定义与结论先行
2. 研究边界与证据等级
3. 纵向分析：从 DeepSeek Code 内核到开放式 Harness
4. 当前系统：代码、架构与运行链
5. 横向分析：与 OpenCode、Qwen Code、OpenHands、Goose 的竞争图谱
6. 横纵交汇：历史选择如何塑造今天
7. 风险、采用建议与未来三种剧本
8. 本次本地验证记录
9. 信息来源

## 一、一句话定义与结论先行

**DeepSeek Harness（`dsh`）不是一个“给 DeepSeek API 套壳的聊天客户端”，而是一套以 Cordis 为运行时、把模型适配器、工具、会话日志、Agent Loop、权限、Sandbox、UI 和子代理都做成可替换插件的本地优先 Coding Agent 平台。**

如果只看 README，它像又一个开源 Coding Agent；如果顺着 Git 历史和代码结构往里走，真正不同的地方才会露出来：多数同类把“插件”放在 Agent 外围，DeepSeek Harness 试图把 Agent 本身也拆成插件树。默认产品只是这棵树的一种装配结果。

我的判断是：这是一个**工程基础扎实、设计野心很大、公开时间极短、稳定性承诺仍然很弱**的项目。它值得插件作者、Agent Runtime 研究者、需要深度定制执行环境的团队立即试用；但若目标是把它直接当作稳定生产平台，今天还需要版本锁定、安装通道验收、真实 Provider 回归、安全策略审计和升级演练。

截至 2026-08-20，官方仓库仍明确标注 Developer Preview，当前公开版本是 `0.1.0-rc.8` Pre-release，并警告会出现 Compatibility-breaking Changes。[官方 README](https://github.com/deepseek-ai/deepseek-harness) [Releases](https://github.com/deepseek-ai/deepseek-harness/releases)

本次得到的核心结论可以压缩成五点：

- **产品定位**：它是可组合的 Coding Agent Runtime，不是模型评测框架，也不是 DeepSeek V3.2 论文的复现仓库。
- **结构性优势**：Cordis 的 Reversible Effects、Reactive Composition，加上 Append-only Session Log，使插件替换、热卸载、会话重放与审计有统一基础。
- **工程成熟度**：245 个 Workspace Projects、分层测试和跨平台 CI 表明它不是玩具；但工程投入高不等于 API、发布和用户体验已经稳定。
- **现实风险**：Pre-release 分发、Windows Sandbox/ACL、外部内容导致的 Indirect Prompt Injection、非 Loopback Web 暴露、第三方插件供应链，都是必须由部署方显式管理的风险。
- **竞争位置**：OpenCode 更像成熟的日常开发产品，Qwen Code 更强调多协议与本地模型覆盖，OpenHands 更强于容器化和组织级运行，Goose 更偏通用自动化；DeepSeek Harness 的独特位置是“把整个 Agent Runtime 当作可重组插件图”。

## 二、研究边界与证据等级

这份报告把四类证据分开处理，避免把“看过代码”“跑过命令”“CI 配置存在”和“现实生产可靠”混成一件事。

| 证据等级 | 本报告中的含义 | 可以支持什么 | 不能支持什么 |
|---|---|---|---|
| A：本次当前执行 | 在本地 Fork 的 `141eb6f` 上实际运行 | 当前 Windows / Node 24 环境的安装与 Source CLI 基础可用性 | 全平台、全功能、真实模型端到端可靠性 |
| B：源码静态证据 | 读取当前 `master` 的代码、配置和文档 | 架构、默认值、扩展点、测试设计与风险面 | 未执行路径一定正确、所有 CI 当前全绿 |
| C：官方远程证据 | GitHub Metadata、Release Notes、DeepSeek API Changelog、官方论文 | 发布时间、版本、官方定位和明确声明 | 未公开的内部动机、真实生产采用规模 |
| D：第三方研究或社区反馈 | arXiv 安全评估、GitHub Discussions | 已观察到的问题类型和待复核线索 | 普遍漏洞率、所有版本都受影响、官方已确认缺陷 |

本报告不会把 Star 数当作用户数，也不会把测试文件数量当作质量结论。它们只能说明关注度和工程投入。性能方面，仓库的 `BENCHMARK.md` 只是最小运行入口说明，没有给出完整数据集、固定镜像、重复次数和正式 Score；因此本报告不声称 DeepSeek Harness 在 SWE-bench、Terminal-Bench 或其他 Benchmark 上胜过竞品。

## 三、纵向分析：从 DeepSeek Code 内核到开放式 Harness

### 3.1 前史：模型能力开始依赖 Harness

DeepSeek Harness 出现之前，DeepSeek-V3.2 已经把一个问题摆到桌面上：Agent 结果不是模型参数的单变量函数。Thinking Content 是否在 Tool-use 回合间保留、Context 如何裁剪、工具结果如何追加、执行框架如何管理长轨迹，都会改变最终表现。

DeepSeek-V3.2 于 2025-12-01 进入正式 API，技术报告于 12 月 2 日提交 arXiv。论文描述了 Thinking in Tool-use 的上下文管理，并在 Agent Benchmark 中使用既有框架；其中 Terminal-Bench 的 Thinking 评测使用 Claude Code，而不是尚未诞生的 DeepSeek Harness。[DeepSeek API Changelog](https://api-docs.deepseek.com/updates/) [DeepSeek-V3.2 Technical Report](https://arxiv.org/abs/2512.02556)

这个时间关系很重要。它排除了一个容易出现的误读：**DeepSeek Harness 不是 V3.2 论文评测时就存在的官方 Harness。** 它更像 V3.2 之后，DeepSeek 把“模型之外的 Agent 系统变量”逐步固化成产品和开源 Runtime 的结果。

### 3.2 2026 年 6 月：DeepSeek Code 的内核孵化

仓库的 Git 历史早于 GitHub 仓库公开时间。首个零父提交出现在 2026-06-10，初始定位是承载 DeepSeek Code 的 Monorepo；随后很快搭起 TypeScript Workspace、Vitest、LLM、Session、System Prompt、Tools、Agent、Agent Loop 等 Service Interface，并把 Cordis 以 Vendor Source 的方式纳入仓库。[初始提交](https://github.com/deepseek-ai/deepseek-harness/commit/b67e81ac97647270b3002d78532baf3a5b68cbc3) [服务接口提交](https://github.com/deepseek-ai/deepseek-harness/commit/d5a1d9bb7599ce58834ac5a1073c2dbc18653451)

从这个起点可以看出，团队没有先写一个巨大的 `runAgent()` 再逐步拆分。模型、日志、工具与 Loop 从早期就被当作独立 Capability。Cordis 也不是后来为了宣传“插件化”才加上的装饰；它从代码起源阶段就定义了 Runtime 的组织方式。

这里有一个代价。Vendor Cordis 能让 DSH 精确控制底层演进，也让整个项目承担了 Meta-framework 与产品 Runtime 两层复杂度。今天仓库里 Host/Client 双 TypeScript Aggregate、Typert 生成图、Cordis Patch Layer、数百 Workspace Packages，都是这个早期选择的后果。

### 3.3 2026 年 7 月：从一个产品转向一个 Harness SDK

2026-07-03 的关键提交把 README 从 DeepSeek Code 产品叙事改成“用于构建 Agent Harness 的 Plugin-based SDK”。[Rebrand Commit](https://github.com/deepseek-ai/deepseek-harness/commit/ed022780a2ef)

这不是名字替换。一个 Coding Agent 产品通常把 CLI、工具、模型和会话作为产品内部模块；一个 Harness SDK 则要允许调用方替换这些模块，甚至提供完全不同的 UI 和执行世界。后续历史与这个方向一致：

- 7 月中旬引入独立 TUI，将 Interactive Terminal 与 Pipe-friendly Stdio 分开。
- 7 月下旬逐步退役早期 Readline / REPL 示例入口，把 Web UI 收束成默认用户入口，同时保留 Headless、ACP、JSON-RPC 和 SDK 作为装配面。
- Profile、Bundle、`cordis.patch.yml` 与 `--patch` Overlay 逐渐变成用户可见的定制机制。
- Subagent、Job、Plan、Goal、Skill、MCP、Workflow 不再是 Loop 内的硬编码分支，而是 Capability 或 Consumer Plugin。

一个表面矛盾由此产生：产品越来越完整，底层却越来越“没有产品中心”。官方架构文档写得很直接：Model Adapter、Tool Registry、Session Log、Agent Loop 都是插件，没有需要 Patch 的 Privileged Core；扩展应通过并列 Mount Plugin 完成。[Architecture](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/architecture.md)

### 3.4 2026 年 8 月：公开、爆发与 RC 快速硬化

GitHub API 显示仓库于 2026-08-13 公开创建。截至 8 月 20 日，本次快照记录到 168,067 Stars、17,981 Forks、713 Subscribers。这个增长速度说明 DeepSeek 品牌与开源 Coding Agent 需求形成了强烈共振，但不能直接换算成稳定活跃用户或生产部署。[GitHub Repository API](https://api.github.com/repos/deepseek-ai/deepseek-harness)

公开后不到一周，项目连续发布两个 Pre-release：

| 版本 | 发布时间 | 主要方向 |
|---|---|---|
| `dsh-v0.1.0-rc.7` | 2026-08-17 | 插件设置卡、Codex / Claude Code 子代理进入 Job Panel、MCP / ACP 图片持久化、DeepSeek Low Reasoning Effort、PTY 修复 |
| `dsh-v0.1.0-rc.8` | 2026-08-19 | Native Image Request、图文 Goal / Plan、Codex / Claude Profile Bundle、Windows Persistent PowerShell、并发 Web Search、SQLite 与 Session Fork 性能 |

RC.8 还修复了自定义 OpenAI-compatible Gateway 的请求格式差异与 Reasoning Content 回传问题。这个细节比“又加了一个功能”更重要：当模型以 Thinking + Tool-use 工作时，Reasoning Trace 的回传是协议正确性，而不是 UI 展示选项。[RC.8 Release](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.1.0-rc.8)

公开仓库带着约 1.2 万条历史 Commit 和庞大 Monorepo 一次性出现，解释了为什么它同时呈现两种相反气质：代码像经历了长时间内部开发，Release 与外部生态却只有几天历史。

### 3.5 纵向阶段总结

| 阶段 | 时间 | 核心问题 | 形成的能力 |
|---|---|---|---|
| 模型 / Agent 前史 | 2025-09 至 2025-12 | Thinking、Tool-use、Long Context 需要框架配合 | 为后续 Harness 提供系统需求背景 |
| DeepSeek Code 内核 | 2026-06 | 如何搭出可持续演进的 Coding Agent | Cordis、Service Interface、Session / Tool / Loop 分层 |
| Harness SDK 转型 | 2026-07 上旬至中旬 | 如何从单一产品抽出可复用 Runtime | Everything is a Plugin、多入口、可替换 Capability |
| 产品入口收束 | 2026-07 下旬至 08-13 | 如何让复杂 Runtime 变成可使用产品 | Web 默认入口、Profile / Bundle、Headless / ACP / SDK |
| 公开 RC 硬化 | 2026-08-13 至今 | 如何承接爆发式关注并补齐跨平台与分发 | RC.7 / RC.8、多模态、子代理、Windows、发布修复 |

## 四、当前系统：代码、架构与运行链

### 4.1 规模：不是一个 CLI 包，而是多平面 Monorepo

本次本地 Fork 的 Commit 为 `141eb6fef83422698aef7a981029e843e8161534`。静态盘点得到：

- 7,807 个 Git-tracked Files；
- 2,700 个 TypeScript / TSX Files；
- `packages/` 下 233 个 `package.json`，`pnpm install` 实际识别 245 个 Workspace Projects；
- 1,894 个名称或路径与 Test / Spec 相关的 Tracked Files，此数字包含 Fixture 与 Snapshot，不能等同于 1,894 个独立测试；
- 15 个 `.github/workflows/` 文件；
- 最大的 Package Group 是 `client`（40 个），其后是 `session`（13 个）、`subagent` 与 `typert`（各 11 个）、`shell`（10 个）、`core` 与 `host`（各 8 个）。

这套规模意味着它不是“安装一个 npm 包就能读懂”的项目。使用者可以把它当成产品运行；贡献者面对的却是 Host、Client、Python SDK、Native Sandbox、Web UI、CLI、Config Generator 和 Release Pipeline 的组合。

### 4.2 Cordis：时间可逆与空间可组合

Cordis 的目标是解决两个维度：组件卸载时能否完整撤销副作用，以及组件能否声明并响应其他能力的出现或消失。其论文草稿把前者称为 Temporal Composability，后者称为 Spatial Composability；Runtime 用 Reversible Effects、Reactive Coeffects、Declarative Loader 与 HMR 实现。[Cordis Paper](https://github.com/cordiverse/paper)

在 DSH 中，这套理论落成三条具体工程纪律：

1. 注册动作是 Effect，插件卸载时必须有 Disposer。
2. Capability 通过共享 `Context` 暴露，消费者声明依赖，而不是在启动顺序中偷偷假设某个全局单例已经存在。
3. 产品形态由 Plugin Tree 组合，不由 Agent Loop 内部的 Mode Switch 决定。

这就是“Everything is a Plugin”真正有分量的地方。它不只是允许安装一个 MCP Server 或增加一条 Command，而是允许替换 LLM、Session Persistence、Agent Loop、Tool Pipeline、Sandbox Provider 与 UI Surface。

### 4.3 Profile、Bundle 与 Patch：产品是装配结果

启动时，`dsh` 从有序 Layer 构造 Plugin Tree：Base Bundle 先挂入公共能力，Web 或 Headless Bundle 增加入口，再叠加 Profile 自身 Patch、Home-level Patch 与命令行 `--patch` Overlay。Patch 按 Row ID 替换整段 Config，后层覆盖前层。

默认 Base Bundle 已装配：

- DeepSeek 与可选 Multi-provider LLM Adapter；
- Append-only Session、JSONL Persistence、可选 SQLite Query；
- Local Subprocess、Shell、Filesystem、Terminal、LSP；
- Local Sandbox、Permission Preset 与 User Approval；
- Goal、Plan、Todo、Skill、Subagent、Workflow、Job；
- Context Compaction、Tool-result Pruning、Checkpoint；
- Settings、Credential References、Attachment、Telemetry。

当前默认模型路由是 `deepseek-official / deepseek-v4-flash`。Telemetry Plugin 默认挂载，但配置的 `mode` 是 `DSH_TELEMETRY_MODE || 'DISABLED'`；也就是说源码默认值是禁用，部署方仍应检查环境变量和最终 Dump Config，而不是只看 UI 中是否隐藏某个 Provider。

`dsh --profile headless --dump-default-config` 能把最终装配树打印出来。这是一个很实用的审计面：面对层层 Patch，部署审计不必靠猜。

### 4.4 Agent Loop：所有模型可见内容都要能从日志重建

`packages/core/agent-loop` 的默认实现名为 `ReactLoopAgent`。它不是 React UI，而是对输入队列、Turn、Step、LLM Stream 与 Tool Call 的反应式驱动。

核心数据流可以简化为：

```text
User / Command / Subagent Input
  -> Inbox 排队与认领
  -> Session 记录 turn/start 与 request header
  -> 从 Session Log 组装 Prompt、Messages 与 Tool Schemas
  -> LLM Adapter 流式生成
  -> Tool Calls 分组与并发调度
  -> Approval / Guard / Sandbox / Tool Body
  -> Tool Result 写回 Session
  -> 下一 Step，或 turn/end
```

仓库用一句很强的 Invariant 描述它：Model-visible means logged。任何进入模型请求的内容，都必须能从 Session Log 重建。于是 Append-only `SessionEvent` 不只是聊天历史，它还支撑 Resume、Fork、UI Projection、Telemetry 与 Replay。

这个选择的优势是审计与可恢复性。代价是 Session Schema、Projection 和兼容策略会成为系统骨架。RC.8 的 SQLite 格式变更明确不兼容，也印证了 Developer Preview 阶段仍在重塑这根骨架。

### 4.5 Capability Seam：Definition、Provider、Consumer 三件套

DSH 把可替换能力拆成三种角色：

- Service Definition 声明接口；
- Service Provider 提供具体实现；
- Consumer 把能力暴露给模型或其他子系统。

例如 Shell 不是一个直接调用 `child_process` 的工具。它由 Shell Capability、Local / PowerShell Provider、Subprocess Provider、Sandbox Wrapper 与 Model-facing Tool 组合。Filesystem、LSP、Terminal 共享同一执行世界；如果把这一组替换到 E2B 或 Remote Provider，多个上层工具一起迁移，而不是各自维护“Remote 版本”。

这是一种正确但要求很高的模块化。它强迫团队处理生命周期、Scope、错误传播、Teardown 与跨边界 ID，而不是只抽一个 TypeScript Interface。

### 4.6 工具执行与权限：防线存在，但不是安全结论

当前 Base Bundle 在 Windows 上使用 PowerShell Tool 与 Windows ACL Sandbox Provider，默认 Permission Mode 为 `workspace-write`，Approval 为 `ask`；`danger-full-access` 会把 Approval 改为 `never`。工具调用还有 `pre-execute`、Monotonic Guard、Timeout、Post-execute 等扩展点。

这些机制说明“可以建立策略”，不代表任意组合天然安全：

- Local Sandbox 的主要词汇是 Filesystem Effects，不等同于 Network Isolation、Process Isolation 或 VM Boundary。
- Windows ACL 对大 Workspace 的第一次授权可能带来明显成本；社区在 RC.7 上报告过同步递归导致 UI / RPC 停顿，当前 RC.8 需要目标环境复测。
- Web Server 如果绑定到非 Loopback 地址，必须单独处理 TLS、Authentication、Origin 与 Network Access；不要把“本地默认端口”误当作服务端安全设计。
- Skill、MCP、Web Result、Document 与 Code Comment 都可能把不可信指令带入模型上下文。工具结果可追加 Additional Context，这使 Provenance 与 Sink Authorization 成为部署责任。

一份 2026-08-17 提交的第三方预印本在受控配置下执行 14,560 次 DSH 运行，报告 Fake Completion、Hidden Unicode、Skills Channel 等切片存在 Indirect Prompt Injection 成功案例。论文使用模拟 Sink，测量一个固定 DSH Commit、一个模型后端与一套 Baseline Config；这些百分比不能泛化成“DSH 的普遍漏洞率”，但足以证明外部内容到敏感动作之间需要独立策略层。[Security Assessment, arXiv:2608.16393](https://arxiv.org/abs/2608.16393)

### 4.7 测试与发布：工程化强，外部成熟度弱

项目设计了 Unit、Per-file Coverage、Live-provider E2E、Keyless Snapshot、Browser Snapshot、Built-artifact Smoke 等测试层；CI 还覆盖 Node Compatibility、Python SDK / Runtime、Windows / Wine、macOS、Linux Sandbox 与 Native Landlock Release。测试策略明确区分 Source Plane 与 Artifact Plane，也要求 Model-visible 行为通过真实装配入口留下 Snapshot。

这是一套成熟的工程观。可它仍不能消除三类外部不确定性：

1. Real API Suite 在无 Key 时会 Self-skip，Keyless Green 不等于真实 Provider 已验证。
2. GitHub Issues / Pull Requests 受限，公开反馈主要集中在 Discussions 与 Discord；外部修复流程仍不如传统开放 PR 项目透明。
3. RC.8 的社区讨论已出现 npm Registry Propagation、Cache、Runtime Closure 与 Windows ACL 性能线索，说明发布与安装链仍处在磨合期。

## 五、横向分析：竞争图谱

### 5.1 先排除错误竞品

`lm-evaluation-harness`、OpenAI Evals、SWE-bench 与 Harbor 都很重要，但不是 DeepSeek Harness 的直接竞品。

- `lm-evaluation-harness` 运行语言模型的 Zero / Few-shot Evaluation。
- OpenAI Evals 管理 Eval Registry、Solver 和 LLM System Evaluation。
- SWE-bench 提供真实 GitHub Issue 修复任务与评测 Harness。
- Harbor 负责用统一 Runner / Adapter 调度多种 Agent 完成固定任务。

它们解决“如何测 Agent / Model”，DSH 解决“如何组成并运行 Agent”。最合理的关系是互补：将 DSH 作为被测 Runtime 接入 Harbor / SWE-bench 类外部评测层，而不是让 DSH 自己同时当选手、裁判与记分板。

### 5.2 四个代表性对照

| 维度 | DeepSeek Harness | OpenCode | Qwen Code | OpenHands / Agent Canvas | Goose |
|---|---|---|---|---|---|
| 核心定位 | 可组合 Coding Agent Runtime | 成熟的开源 Coding Agent 产品 | Terminal-first、多协议 Coding Agent | Self-hosted Agent Control Plane 与 Runtime | 本地通用 Agent / Automation |
| 主要入口 | Web、Headless、ACP、JSON-RPC、Python SDK | CLI、Desktop / Web 生态 | CLI、IDE、Headless、SDK、IM 集成 | Web、Docker、Remote / Cloud Backend | CLI、Desktop、API |
| 差异化 | Model / Tool / Log / Loop 全部插件化 | 多 Provider 与日常使用体验、插件生态 | MCP、Skills、Subagent、Sandbox、本地模型覆盖 | 容器、远端执行、长驻任务与组织管理 | MCP / ACP 与跨代码、研究、自动化 |
| 会话与复现 | Append-only Event Log、Replay / Fork / Projection | Session / Share / Import | Session Management、Headless、可配置 Sandbox | Docker Image 与 Remote Runtime 更利于环境复现 | Session / Diagnostics，实验复现需外部补足 |
| 隔离路线 | Local FS Sandbox + 可替换 Whole-world Provider | 权限与插件生态为主 | macOS Seatbelt，Linux / Windows 可选 Docker / Podman | Docker / Remote Backend 是核心路径 | 本地运行，扩展承担边界 |
| License | MIT | MIT | Apache-2.0 | Core 多为 MIT，Enterprise 目录需单独看 | Apache-2.0 |
| 当前成熟度 | RC / Developer Preview | 社区与产品路径成熟 | 功能面广，Qwen 生态强 | 组织级部署与研究生态较成熟 | 基金会治理与通用场景成熟 |

### 5.3 OpenCode：产品完成度的直接压力

OpenCode 与 DSH 在用户心智上最直接竞争：用户都可以进入一个真实 Repository，让 Agent 读写文件、运行命令、规划并持续工作。OpenCode 的优势不是更“理论化”的 Runtime，而是产品面与 Provider 生态已经形成惯性。个人开发者通常不会为了替换 Agent Loop 而选择工具，他们会为了安装简单、模型多、界面顺手和社区插件丰富而选择。

DSH 对 OpenCode 的反击点是深层可替换性：如果团队需要把 Session、Tool Policy、Subagent、Provider 和 UI 当成自己产品的一部分，DSH 的 Capability Seam 更有吸引力。问题在于，大多数用户只有在真的遇到定制边界时才会为这种能力付出复杂度成本。

### 5.4 Qwen Code：多协议、本地模型与企业入口

Qwen Code 与 DSH 的功能重叠很高：MCP、Skills、Hooks、Subagent / Team、Sandbox、Headless、IDE、SDK 都在同一张能力地图上。Qwen Code 的独特入口是 Qwen / 本地模型生态、中文用户覆盖与 Docker / Podman Sandbox 的明确文档路径。

DSH 更像 Runtime 设计优先，Qwen Code 更像能力覆盖优先。前者适合重写组合关系，后者适合快速接入多个终端与模型环境。对于只想在企业内把本地模型、IDE 与 IM 打通的团队，Qwen Code 的路径可能更短；对于要研究 Loop、Session Event、Tool Policy 或把多个 Agent Surface 统一到一个 Runtime 的团队，DSH 更有结构吸引力。

### 5.5 OpenHands：执行环境和组织运行的强对照

OpenHands 的重要性不在于它的 UI 是否像 DSH，而在于它把 Docker、Remote Runtime、Cloud Backend 与 Agent Management 放在中心位置。它更接近组织级 Agent Control Plane。

DSH 的 Local Sandbox 是 Capability Seam，因此理论上可以换成 E2B、Container 或 MicroVM 的 Whole-world Provider；但“能替换”与“默认产品已经用隔离环境稳定交付”是两回事。面对不可信 Repository、外部贡献代码或长时间无人值守任务，OpenHands 的容器化路径更直接。DSH 若要进入同一采购清单，需要把 Remote / Container Provider 从可选架构能力变成有稳定运维文档和回归矩阵的产品能力。

### 5.6 Goose：从 Coding Agent 向通用自动化扩张

Goose 的边界更宽：Coding、Research、Writing、Automation 都是主要场景，MCP Extension 与 ACP 生态使它能够快速连接外部能力。DSH 也有 Web、MCP、Schedule、Workflow 和 Plugin，但当前品牌与默认 Profile 仍明显围绕 Coding Agent。

这形成两种生态策略。Goose 用“可连接的外部能力”拓宽场景；DSH 用“可重组的内部 Runtime”加深控制。短期前者更容易积累用户可见 Use Case，后者更容易成为其他 Agent 产品的底座。

### 5.7 当前生态位

把几个项目放到一张二维图上，可以看到 DSH 的位置：

```text
产品即用性高
  OpenCode       Qwen Code
        \         /
         \       /
          DSH -------- Runtime 可重组性高
         /  \
 OpenHands   Goose
隔离/组织运行   通用自动化
```

这个位置不是“全能”。它意味着 DSH 有机会成为 Agent Runtime 的 Linux-like 组装层，也意味着它可能陷入一个经典困境：架构最漂亮的项目，未必最先建立稳定插件 ABI、安装体验和用户工作流。

## 六、横纵交汇：历史选择如何塑造今天

### 6.1 优势的历史根源

**今天的 Plugin Tree，来自 6 月没有把 DeepSeek Code 写成单体应用。** 早期 Cordis Vendoring 与 Service Interface 决定了模型、工具和 Loop 能被并列替换。7 月从产品重命名为 Harness SDK，只是把已经存在的结构公开说出来。

**今天的可审计性，来自 Session 被选成事实源。** Prompt、Tool Result、Turn、Fork、Resume、UI Projection 围绕 Event Log 组织，形成“Model-visible means logged”的强约束。多数项目把 Session 当数据库表，DSH 把它当 Runtime 的历史账本。

**今天的多入口能力，来自把入口视作 Adapter。** TUI、Web、Headless、ACP、JSON-RPC、Python SDK 可以共享同一 Agent Runtime，而不是各自实现一套 Agent。

**今天的跨平台野心，来自 Capability Seam。** Shell、Filesystem、Subprocess、Terminal、Sandbox 的拆分使 Windows PowerShell、Linux Landlock、macOS Seatbelt 和 E2B 理论上能落到同一上层 Tool Surface。

### 6.2 劣势的历史根源

**Monorepo 的学习成本是“Everything is a Plugin”的反面。** 当连 Agent Loop 和 UI Presentation 都是插件时，一个简单功能可能跨 Definition、Provider、Consumer、Bundle、Client Projection、Snapshot 与文档。245 个 Workspace Projects 不是偶然膨胀，而是架构策略累积的可见结果。

**兼容性压力来自 Runtime 仍在重新划边界。** Profile Patch、Session Format、SQLite Schema、Provider Request Format 与 Generated Contract 都属于用户或插件可能依赖的面。Developer Preview 允许团队快速纠正结构，却把升级成本转给早期采用者。

**本地优先带来的便利，也把安全责任留在用户机器上。** Local File / Process 能力让 Coding Agent 真正有用；同一能力在读取不可信 Web、Skill 或 Repository Content 时也形成 Source-to-Sink 风险。Sandbox Seam 是必要条件，不是充分条件。

**公开时间太短，无法用生态指标证明耐久性。** 168k Stars 很惊人，但 Release 只有 RC.7 和 RC.8，GitHub Issues / PR 还不是开放主通道。项目的内部历史很长，外部兼容历史却几乎为零。

### 6.3 与主要竞品的路径差异

OpenCode 从用户产品和 Provider 生态向下扩展；Qwen Code 从模型生态和多入口能力向外扩展；OpenHands 从受控执行与组织管理向 Agent Surface 扩展；Goose 从 MCP / ACP 连接与通用任务向工作流扩展。

DSH 的路径相反：它先把 Agent Runtime 分解，再向上长出产品。因此它今天看起来同时像 SDK、Framework、CLI、Web App 和 Agent Host。这个混合身份不是定位混乱，而是历史路径的结果。真正的问题是团队能否把这种可组合性压缩成普通用户不需要理解的默认体验，同时为高级用户保留完整替换能力。

### 6.4 最关键的交叉判断

我的判断是，DeepSeek Harness 的长期价值不会由“默认 Web UI 好不好用”单独决定，而会由三件事决定：

1. 能否形成稳定的 Plugin / Capability Compatibility Contract；
2. 能否把 Session Log 转化为 Replay、Eval、Audit 与 Regression 的公共接口；
3. 能否给不可信内容与敏感动作之间建立默认安全策略，而不是只提供扩展点。

如果这三件事成立，Cordis 与 Event Log 会从内部工程选择变成生态护城河。若不能成立，复杂 Runtime 会停留在“团队自己很会用”，外部用户则更愿意选择更简单的 Coding Agent 产品。

## 七、风险、采用建议与未来三种剧本

### 7.1 风险矩阵

| 风险 | 概率 / 影响 | 证据 | 建议 |
|---|---|---|---|
| API 与配置 Breaking Change | 高 / 高 | Developer Preview；RC.8 明示 Storage Format Incompatible | 锁定 Tag、保存 Dump Config、升级前做 Replay 与安装回归 |
| npm 分发与 Runtime Closure | 中高 / 高 | Discussions 中出现 Registry Propagation、Cache、Missing Closure 线索 | 在目标 OS 用全新 Cache 做 `npx` / npm / 源码三通道 Smoke |
| Indirect Prompt Injection | 中高 / 高 | 第三方 14,560-run 受控研究；Tool Result 可进入 Model Context | 保留 Provenance、敏感 Sink 参数级授权、审批独立于模型判断 |
| Local Sandbox 被误当完整隔离 | 高 / 高 | FS Policy 不等于 Network / Process / VM Isolation | 不可信任务优先 Container / Remote / MicroVM Provider |
| 非 Loopback Web 暴露 | 中 / 高 | Web 可指定 Host；本地服务不自动等于 Authenticated Service | 默认 Loopback；反向代理补 TLS/Auth；限制 Origin 与网段 |
| Windows ACL 性能与语义 | 中 / 中高 | 社区 RC.7 大 Workspace 报告；平台机制差异 | 在真实大型 Monorepo 复测；必要时用 Remote Workspace |
| 插件供应链与 Patch 误配置 | 中 / 高 | 第三方 Plugin 可加入 Runtime；多层 Patch 覆盖 | Pin 版本、审计 Manifest、输出最终 Config、最小权限 |
| 维护复杂度 | 高 / 中 | 245 Workspaces、双 TS Aggregate、Native / Python / Web 多平面 | 只贡献目标 Capability；遵循最小测试面；避免 Fork 大改 Core |

### 7.2 谁适合现在采用

适合现在投入：

- 想研究或改造 Agent Loop、Session、Tool Policy、Subagent 的 Runtime 团队；
- DeepSeek 模型的重度用户，需要处理 Thinking、Tool-use、多模态与自定义 Gateway；
- 想把 Web、Headless、ACP、JSON-RPC、Python SDK 统一到同一 Agent 底座的产品团队；
- 能接受 Pin RC 版本、维护 Patch、执行安全与升级回归的工程组织。

应该谨慎：

- 只想安装一个稳定 CLI 完成日常编码的个人用户；
- 需要严格 SemVer 与多年 Plugin ABI 的企业平台；
- 要在不可信 Repository 上无人值守执行，却没有 Container / Remote Sandbox 的团队；
- 把 GitHub Stars、默认 Sandbox 或 CI Green 当成生产认证的采购流程。

### 7.3 三种未来剧本

#### 最可能：成为 DeepSeek 生态的高级 Runtime，同时维持多 Provider

DeepSeek Harness 继续以 DeepSeek 模型体验为默认路径，但保留 OpenAI-compatible 与多 Provider Adapter；Web 产品逐步稳定，Plugin / Profile 生态形成。它不会取代所有 Coding Agent，而会成为 DeepSeek 官方能力、第三方插件和多入口产品的参考实现。

这个剧本需要 1.0 前明确兼容面，减少安装闭包问题，并把当前庞大内部约束变成可理解的 Extension Cookbook 与 Compatibility Tests。

#### 最危险：架构复杂度跑赢生态速度

Breaking Change、Session / Config Migration、Package Closure 和平台差异持续出现。内部团队能跟上，外部 Plugin 作者无法稳定适配；普通用户转向 OpenCode / Qwen Code，组织用户转向 OpenHands。DSH 仍是优秀源码样本，却没有形成广泛 Runtime 生态。

这个风险不是代码质量差，而是抽象层过多、公开兼容历史太短。越强的可组合性，越需要稳定的组合规则。

#### 最乐观：成为 Agent Runtime 的可审计公共层

DSH 把 Session Event、Tool Trace、Environment Fingerprint、Model Version、Prompt / Config Digest 与 Replay Manifest 标准化，再接入 Harbor / SWE-bench 等外部 Eval Runner。Plugin Compatibility、Permission Policy Conformance 与 Golden Session Replay 成为公开测试套件。

届时它的价值不只是“运行 DeepSeek Coding Agent”，而是给不同模型、工具、UI 与执行环境提供同一套可审计 Runtime。Cordis 的时空可组合性也会从项目内部设计语言，变成外部开发者真正能感受到的能力。

## 八、本次本地验证记录

本次在 Windows 11 / PowerShell、Node `v24.12.0`、Fork Commit `141eb6f` 上完成以下当前执行：

| 验证 | 结果 | 说明 |
|---|---|---|
| Fork 远程创建 | 通过 | `xianfanwindy/deepseek-harness`，Parent 为 `deepseek-ai/deepseek-harness` |
| 浅克隆与 Remote | 通过 | `origin` 指向 Fork，`upstream` 指向官方仓库 |
| `corepack pnpm --version` | 通过 | `11.7.0`，与根 `packageManager` 一致 |
| `corepack pnpm install --frozen-lockfile` | 通过 | 245 Workspaces；Supply-chain Policy 检查 1,215 条 Lockfile Entry；安装 935 Packages |
| Source CLI `dsh --help` | 通过 | 从 `apps/cli/src/bin.ts` 启动并输出命令帮助 |
| `dsh web --help` | 通过 | 输出 Host、Port、Trusted Host、`--no-open` 等选项 |
| Headless Default Config Dump | 通过 | 成功装配 Base + Headless Patch，Telemetry 默认 Disabled |

安装阶段报告 Linux Native Package 在 Windows 上 Unsupported Platform，这是可预期的 Optional Platform 差异；还报告了 5 组 Cyclic Workspace Dependencies。循环依赖不等于当前故障，但显示 Package Graph 复杂，适合纳入后续架构治理。

本报告没有使用真实 `DEEPSEEK_API_KEY`，因此没有执行 Live-model E2E；也没有把公开 CI 配置当作当前 Commit 全绿的替代证据。最终交付前另行运行仓库要求的 Typecheck / Push Check，并记录结果。

## 九、信息来源

### DeepSeek Harness 一手资料

1. [DeepSeek Harness 官方仓库与 README](https://github.com/deepseek-ai/deepseek-harness)
2. [GitHub Repository Metadata API](https://api.github.com/repos/deepseek-ai/deepseek-harness)
3. [Architecture](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/architecture.md)
4. [Development Guide](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/development.md)
5. [Testing Policy](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/testing.md)
6. [Tool Execution Pipeline](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/tool-execution-pipeline.md)
7. [Sandbox Subsystem](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/subsystems/sandbox.md)
8. [Web Server Subsystem](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/subsystems/web-server.md)
9. [Initial Commit, 2026-06-10](https://github.com/deepseek-ai/deepseek-harness/commit/b67e81ac97647270b3002d78532baf3a5b68cbc3)
10. [Service Interface Commit](https://github.com/deepseek-ai/deepseek-harness/commit/d5a1d9bb7599ce58834ac5a1073c2dbc18653451)
11. [Rebrand to Harness SDK Commit, 2026-07-03](https://github.com/deepseek-ai/deepseek-harness/commit/ed022780a2ef)
12. [Release `dsh-v0.1.0-rc.7`](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.1.0-rc.7)
13. [Release `dsh-v0.1.0-rc.8`](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.1.0-rc.8)
14. [BENCHMARK.md](https://github.com/deepseek-ai/deepseek-harness/blob/master/BENCHMARK.md)
15. [CI Workflow](https://github.com/deepseek-ai/deepseek-harness/blob/master/.github/workflows/ci.yml)
16. [GitHub Discussions](https://github.com/deepseek-ai/deepseek-harness/discussions)

### 技术前史与第三方研究

17. [DeepSeek API Changelog](https://api-docs.deepseek.com/updates/)
18. [DeepSeek-V3.2 Technical Report, arXiv:2512.02556](https://arxiv.org/abs/2512.02556)
19. [Cordis: A Programming Paradigm for Spatiotemporal Composability](https://github.com/cordiverse/paper)
20. [Security Assessment of DeepSeek Harness with A.I.G, arXiv:2608.16393](https://arxiv.org/abs/2608.16393)

### 横向对照

21. [OpenCode](https://github.com/anomalyco/opencode)
22. [OpenCode Providers](https://dev.opencode.ai/docs/providers)
23. [Qwen Code](https://github.com/QwenLM/qwen-code)
24. [Qwen Code Sandbox Guide](https://github.com/QwenLM/qwen-code/blob/main/docs/users/features/sandbox.md)
25. [OpenHands](https://github.com/OpenHands/OpenHands)
26. [OpenHands Runtime Architecture](https://github.com/OpenHands/docs/blob/main/openhands/usage/architecture/runtime.mdx)
27. [Goose](https://github.com/aaif-goose/goose)
28. [lm-evaluation-harness](https://github.com/EleutherAI/lm-evaluation-harness)
29. [OpenAI Evals](https://github.com/openai/evals)
30. [SWE-bench](https://github.com/SWE-bench/SWE-bench)
31. [Harbor](https://github.com/harbor-framework/harbor)

**方法论说明：** 本报告使用横纵分析法：纵轴追踪项目演进，横轴对比当前同类，再据此评估优势、负担与未来路径。
