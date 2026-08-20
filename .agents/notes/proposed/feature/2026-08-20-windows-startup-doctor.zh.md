# Agent Note: Windows-first DSH 启动诊断工具

Status: proposed

[English](2026-08-20-windows-startup-doctor.md) | 中文

## 问题

Windows 用户可能会在任何 Cordis 插件、模型可调用工具或 Web 界面可用之前遇到 DSH 启动失败。可见错误可能来自 PowerShell 命令解析、不受支持的 Node.js 运行时、陈旧的安装 shim、无法读取的 Harness 家目录、无效的 profile manifest（元数据清单）、损坏的包链接或无效的 Cordis patch。诊断这些故障目前需要人工检查多个相互独立的文件和 executable。

普通 Cordis 插件无法诊断最重要的场景，因为只有 launcher 和目标 profile 已经推进到能够挂载插件时，它的代码才会加载。有效的诊断包必须独立于 DSH 运行，同时为能够启动的安装保留真实的 DSH 集成。

诊断结果还必须能够安全分享。启动错误和配置路径可能暴露用户名、凭据、URL 或环境变量值。复制原始配置或子进程输出的报告生成器会制造新的信息泄露风险。

## 提案

发布名为 `dsh-doctor-windows` 的非官方 Windows-first 包。该包提供独立的 `dsh-doctor` CLI（命令行界面）和一个轻量 Cordis 插件。两个入口调用同一个诊断核心；核心不依赖 Cordis，也不要求 DSH 安装能够正常工作。

CLI 是主要入口。它在不加载目标插件的前提下检查 Windows 启动链、Harness 家目录和可选 profile。Cordis 入口注册一个 `dsh_doctor` 工具，在 DSH 能够启动后公开相同 findings。该工具只向活动会话返回结果，不能写入报告文件。

该包不会修改 DSH_HOME、profile、PATH、Registry、ACL 或已安装包。Windows 文件系统能力检查可以在操作系统临时目录下创建、rename 并删除一个私有目录。只有用户提供 `--output` 时，CLI 才会写入持久报告。

版本 1 支持 Windows 10 和 Windows 11、PowerShell 5.1 和 PowerShell 7，以及安装在 PATH 上的 `dsh` 命令。它不支持 macOS、Linux、自动修复、插件安装、远程遥测、报告上传或 GUI。

## 包架构

该包有四项内部职责：

- CLI 解析参数、解析诊断目标、渲染选定格式，并把 findings 映射为退出码。
- 诊断核心执行检查并返回结构化 findings，不负责渲染或写文件。
- 脱敏与报告层把采集证据转换成一份已脱敏中间结果，供 terminal、Markdown 和 JSON 渲染器共同消费。
- Cordis 插件把可选工具参数转换成核心请求，并返回已脱敏结果，不增加诊断行为。

每个 finding 都包含稳定的 `checkId`、严重等级、结论、已脱敏证据和人工修复建议。严重等级包括：`BLOCKER` 表示已确认会阻止启动的条件，`WARNING` 表示实质风险或未完成检查，`INFO` 表示相关上下文，`PASS` 表示检查成功。

核心不会导入或执行目标 profile 引用的包。它可以运行受限且已知的命令，例如 `dsh --version`，并记录 exit code 和已脱敏 stderr。默认不运行 `dsh --dump-config`，因为 profile 初始化和 module fallback 修复可能修改 Harness 家目录。

## 诊断检查

Windows 命令检查解析 PATH 中可见的每一个 `dsh`、`node` 和 `pnpm` 候选项，识别 PowerShell 实际选择的命令，验证目标仍然存在，并检测陈旧或相互竞争的 `.ps1`、`.cmd` 与 executable 条目。如果 Execution Policy 阻止选中的 PowerShell shim，检查会报告该事实。

运行时检查读取检测到的 DSH 安装所声明的 Node.js 版本范围，而不是内嵌一项无版本依据的假设。当前设计基线中的 DSH 要求为 `^22.19.0 || >=24.0.0`。检查会比较命令版本与解析到的安装元数据，并在不导入入口的前提下验证必要入口文件或构建产物。

Harness 家目录检查依次解析显式 `--dsh-home`、`$DSH_HOME` 和 `~/.dsh`。它验证路径类型、可达性和读取权限；没有选择 profile 时列出发现的 profiles；选择 profile 时解析其 `package.json`、`dsh.profile.bundles`、profile `cordis.patch.yml` 和 home `cordis.patch.yml`。空白或仅含注释的 Cordis patch 无法解析为所需列表，因此属于 blocker。

模块检查从安装目录和 profile 两个锚点解析每个外部组合包，验证其 manifest 和声明的 `dsh.bundle.patch`，再验证所引用的 patch 与包入口文件。它会检测 profile `node_modules` 下缺失或损坏的链接，但不会修复它们。

Windows 文件系统检查报告损坏的 junction 和 symbolic link 目标、目标目录读取拒绝、异常长路径、UNC 或网络家目录，以及已知同步目录位置。只有观察到的访问或解析失败才是 blocker；位置启发式始终只是 warning。

## CLI 与报告约定

初始命令接口如下：

```powershell
npx dsh-doctor-windows
npx dsh-doctor-windows --profile web
npx dsh-doctor-windows --profile web --format markdown --output .\dsh-doctor-report.md
npx dsh-doctor-windows --profile web --format json
```

支持的选项包括 `--profile <name>`、`--dsh-home <path>`、`--format terminal|markdown|json`、`--output <path>`、`--no-color`、`--verbose`、`--version` 和 `--help`。未指定 `--profile` 时，CLI 检查启动链和 Harness 家目录，并列出发现的 profiles，不会隐式选择其中一个。

退出码 `0` 表示没有发现 blocker，`1` 表示发现至少一个 blocker，`2` 表示 CLI 参数无效或 doctor 自身初始化失败。单项检查失败会成为 warning，不会中止无关检查。

Markdown 与 terminal 报告包含严重等级摘要、环境版本、已脱敏目标、分组 findings、人工修复建议和明确限制。JSON 额外提供 `schemaVersion` 和稳定的 `checkId`，供自动化消费。所有渲染器都消费同一份已脱敏中间结果。

## 数据处理

doctor 永远不会读取 `.credentials.yaml` 或 `.env` 的内容，只报告 `.env` 文件是否存在。它会解析 profile manifest 和 Cordis patch，但不复制其源文本；语法 finding 只携带已脱敏路径、行号、列号和错误类别。

脱敏过程使用稳定占位符替换用户家目录、Harness 家目录和临时目录根路径。它会清除 URL 用户信息、query string 和 fragment，清除与凭据类键关联的值、可识别的 authorization 形式，以及捕获的 stderr 中的高熵值。报告渲染器永远不会收到原始采集结果。

该包不发起网络请求，也不包含遥测。用户可以在分享前检查本地报告；报告会说明脱敏只能降低而不能消除信息泄露风险。

## 发布与兼容性

开发与发布位于独立的 `xianfanwindy/dsh-doctor-windows` 仓库。项目会发布打包产物，并在确认名称可用后发布 npm 包。仓库使用 `dsh-plugin`、`deepseek-harness` 和 `windows` topics，并在 README 和官方插件分类 Discussion 条目中明确标注 unofficial。

由于 DSH 是 pre-release 软件，每个 doctor 版本都会记录其 CLI 和 Cordis 入口已经验证的 DSH 版本。未经验证的版本会产生兼容性 warning。Cordis 入口所需的依赖使用对等依赖（peer dependency），避免安装过程创建 DSH 或 Cordis API 包的第二份副本。

## 考虑过的替代方案

**只发布独立 CLI。**这是最小且可靠的启动诊断方案，但它只是配套工具，并不是完整 DSH 插件，也无法在恢复后的会话中公开相同结果。

**只发布恢复 profile。**最小 profile 与 DSH 集成得更深，但无法诊断 launcher 缺失、不支持的 Node.js 运行时、损坏的安装或 profile loader 失败，因为这些条件会阻止恢复 profile 启动。

**修改官方 launcher。**内置诊断可以复用私有 loader 行为，但公开贡献路径接收独立插件而不是外部 core 变更。让 doctor 耦合私有 loader 代码，还会导致已安装 launcher 自身损坏时无法使用它。

**执行自动修复。**修改 PATH、ACL、manifest、链接或插件安装，会把证据采集变成具有破坏性的系统管理工具。版本 1 提供具体的人工修复建议，并让每项修改都由用户控制。

## 验收标准

- 打包后的 CLI 可以在没有 `dsh` 的干净 Windows 主机上运行，并返回 blocker 而不是崩溃。
- fixture（测试前置数据）覆盖命令缺失、不支持的 Node.js 版本、陈旧或相互竞争的 shim、无效 profile JSON、空白 Cordis patch、bundle 产物缺失和 junction 损坏。
- terminal、Markdown 和 JSON 报告不会包含 sentinel 用户名、路径、URL 凭据、token、环境 secret 或 stderr 高熵值。
- 默认运行让 DSH_HOME、profile、PATH、Registry、ACL 和已安装包保持逐字节不变；任何文件系统能力探测都局限在随后删除的私有临时目录中。
- Windows 集成测试覆盖 PowerShell 5.1 与 PowerShell 7 的调用行为，包的冒烟测试则从干净临时目录安装并运行打包产物。
- Cordis 组合包可以通过 `dsh plugin` 安装和移除，在已验证的 DSH 版本上注册 `dsh_doctor`，并且对等价输入返回与 CLI 相同的稳定 finding ID。
- README 记录安装、移除、隐私行为、兼容性、限制和代表性故障报告，不宣称诊断能够穷尽全部故障。

## 风险

DSH profile 和包格式在 pre-release 阶段可能发生变化。按版本划分的规则与兼容性 warning 可以减少错误结论，但支持新的 DSH 版本可能需要更新 doctor。

静态模块解析无法在不执行代码的情况下复现每一种 loader 行为。报告必须区分已确认 blocker 与未完成检查，不能把 warning 表述为启动原因的证据。

脱敏无法证明任意诊断文本完全不包含私密信息。最少采集、唯一的已脱敏中间表示、sentinel 回归测试和明确的人工复核指引可以降低但不能消除该风险。

Windows 路径、shim 和权限行为会因本地磁盘、网络共享、受管设备和同步目录而不同。除非直接操作确定失败，否则启发式判断始终只是 warning。
