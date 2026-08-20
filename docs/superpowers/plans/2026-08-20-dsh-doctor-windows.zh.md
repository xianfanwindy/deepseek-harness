# DSH Doctor Windows 实施计划

[English](2026-08-20-dsh-doctor-windows.md) | 中文

> **供 agentic workers 使用：**必须使用子 skill：通过 superpowers:subagent-driven-development（推荐）或 superpowers:executing-plans 逐项执行本计划。步骤使用 checkbox（`- [ ]`）语法跟踪。

**目标：**构建非官方 Windows-first `dsh-doctor-windows` 包；它无需 DSH 成功启动即可诊断启动失败，并通过轻量 Cordis 插件公开同一份已脱敏报告。

**架构：**一个依赖精简的诊断核心接收窄化的 `SystemAccess` 接口，执行相互独立的检查组，并生成不可信的原始报告。唯一的脱敏步骤把该报告转换成 terminal、Markdown、JSON 和 Cordis 渲染器能够接受的唯一类型。CLI 是主要 executable；Cordis 组合包导入同一个核心，并且永远不写文件。

**技术栈：**Node.js `^22.19.0 || >=24.0.0`、TypeScript ESM、pnpm 11.7、`js-yaml`、`semver`、采用 V8 coverage 的 Vitest、tsdown、oxlint、GitHub Actions `windows-latest`、Cordis 4.0.1，以及 DSH tools `0.1.0-rc.8`。

---

## 仓库映射

在 `xianfanwindy/dsh-doctor-windows` 创建新仓库。实现使用以下文件：

- `package.json`、`pnpm-lock.yaml`、`tsconfig.json`、`tsdown.config.ts` 和 `vitest.config.ts` 拥有包元数据、可复现依赖、构建输出和测试策略。
- `src/model.ts` 拥有请求、finding、报告类型、严重等级排序和摘要计算。
- `src/system.ts` 在可注入的 `SystemAccess` 接口后拥有有界子进程和文件系统访问。
- `src/checks/commands.ts` 拥有 PowerShell/PATH 命令解析、shim 冲突、Execution Policy，以及 Node/pnpm/DSH 命令存在性检查。
- `src/checks/profile.ts` 拥有 DSH 安装发现、DSH_HOME/profile 解析、bundle manifest、patch 文件和静态 Node 模块解析。
- `src/checks/windows.ts` 拥有 Windows 路径分类、链接/可读性检查和隔离临时目录能力探测。
- `src/redact.ts` 拥有占位符替换、URL 清理、凭据模式删除和 `SanitizedReport` brand。
- `src/doctor.ts` 独立运行检查组，把检查组抛错转换为 warning，并返回一份已脱敏报告。
- `src/render.ts` 只从 `SanitizedReport` 生成 terminal、Markdown 和 JSON。
- `src/cli.ts` 拥有参数、退出码、stdout/stderr，以及唯一的持久报告写入。
- `src/plugin.ts` 拥有 `dsh_doctor` 工具；`cordis.patch.yml` 把该插件插入 DSH profile。
- `tests/` 镜像以上职责；`tests/helpers.ts` 创建确定性的 fake system 和临时 profile 树。
- `.github/workflows/ci.yml`、`README.md`、`README.zh.md` 和 `LICENSE` 拥有 Windows 验证、用户说明、隐私保证和发布约定。

## 任务 1：初始化独立包和报告模型

**文件：**

- 创建：`package.json`
- 创建：`tsconfig.json`
- 创建：`tsdown.config.ts`
- 创建：`vitest.config.ts`
- 创建：`src/model.ts`
- 创建：`src/index.ts`
- 测试：`tests/model.spec.ts`

- [ ] **步骤 1：初始化仓库和包元数据**

运行：

```powershell
New-Item -ItemType Directory -Path E:\CodeX\dsh-doctor-windows
Set-Location E:\CodeX\dsh-doctor-windows
git init
git branch -M main
```

创建 `package.json`，只提供一个可被 npm 推断的 CLI binary、预构建 npm 产物和由 Host 拥有的 Cordis API 对等依赖：

```json
{
  "name": "dsh-doctor-windows",
  "version": "0.1.0",
  "description": "Read-only Windows startup diagnostics for DeepSeek Harness",
  "license": "MIT",
  "type": "module",
  "sideEffects": false,
  "packageManager": "pnpm@11.7.0",
  "engines": { "node": "^22.19.0 || >=24.0.0" },
  "main": "./lib/index.js",
  "types": "./lib/index.d.ts",
  "exports": {
    ".": { "types": "./lib/index.d.ts", "default": "./lib/index.js" },
    "./plugin": { "types": "./lib/plugin.d.ts", "default": "./lib/plugin.js" }
  },
  "bin": { "dsh-doctor": "./lib/cli.js" },
  "files": ["lib", "cordis.patch.yml", "README.md", "README.zh.md", "LICENSE"],
  "dsh": { "bundle": { "patch": "./cordis.patch.yml" } },
  "scripts": {
    "build": "tsdown",
    "typecheck": "tsc --noEmit",
    "lint": "oxlint .",
    "test": "vitest run",
    "test:coverage": "vitest run --coverage",
    "check": "pnpm run typecheck && pnpm run lint && pnpm run test:coverage",
    "prepack": "pnpm run build"
  },
  "dependencies": {
    "js-yaml": "^4.2.0",
    "semver": "^7.8.5"
  },
  "peerDependencies": {
    "@deepseek-ai/cordis": "^4.0.1",
    "@deepseek-ai/dsh-tools": "^0.1.0-rc.8"
  },
  "devDependencies": {
    "@deepseek-ai/cordis": "4.0.1",
    "@deepseek-ai/dsh-tools": "0.1.0-rc.8",
    "@types/js-yaml": "^4.0.9",
    "@types/node": "^22.20.0",
    "@types/semver": "^7.7.1",
    "@vitest/coverage-v8": "^4.1.8",
    "oxlint": "1.76.0",
    "tsdown": "^0.22.2",
    "typescript": "^6.0.3",
    "vitest": "^4.1.8"
  }
}
```

- [ ] **步骤 2：添加严格构建和测试配置**

创建 `tsconfig.json`、`tsdown.config.ts` 和 `vitest.config.ts`。配置 NodeNext、`strict: true`、`noUncheckedIndexedAccess: true`，构建 `src/index.ts`、`src/cli.ts` 和 `src/plugin.ts` 三个入口，使用 ESM `es2024`，并把 lines、functions、statements 和 branches 的 V8 阈值设为 95%。coverage 只排除生成声明和 `src/plugin.ts`；插件行为由集成测试覆盖。

- [ ] **步骤 3：编写失败的模型测试**

```ts ignore-check
import { describe, expect, it } from 'vitest'
import { summarizeFindings } from '../src/model.ts'

describe('summarizeFindings', () => {
  it('counts every severity independently', () => {
    expect(summarizeFindings([
      { checkId: 'a', severity: 'BLOCKER', conclusion: 'a' },
      { checkId: 'b', severity: 'WARNING', conclusion: 'b' },
      { checkId: 'c', severity: 'PASS', conclusion: 'c' },
      { checkId: 'd', severity: 'PASS', conclusion: 'd' },
    ])).toEqual({ blocker: 1, warning: 1, info: 0, pass: 2 })
  })
})
```

- [ ] **步骤 4：运行测试并验证预期失败**

运行：`corepack pnpm install && corepack pnpm test -- tests/model.spec.ts`

预期：FAIL，因为 `src/model.ts` 不存在。

- [ ] **步骤 5：实现规范模型**

```ts
export type Severity = 'BLOCKER' | 'WARNING' | 'INFO' | 'PASS'

export interface Finding {
  readonly checkId: string
  readonly severity: Severity
  readonly conclusion: string
  readonly evidence?: readonly string[]
  readonly remediation?: readonly string[]
}

export interface Summary {
  readonly blocker: number
  readonly warning: number
  readonly info: number
  readonly pass: number
}

export interface DiagnosticRequest {
  readonly profile?: string
  readonly dshHome?: string
  readonly signal?: AbortSignal
}

export interface DiagnosticReport {
  readonly schemaVersion: 1
  readonly generatedAt: string
  readonly environment: Readonly<Record<string, string>>
  readonly target: { readonly dshHome: string; readonly profile?: string }
  readonly summary: Summary
  readonly findings: readonly Finding[]
  readonly limitations: readonly string[]
}

export function summarizeFindings(findings: readonly Finding[]): Summary {
  const summary = { blocker: 0, warning: 0, info: 0, pass: 0 }
  for (const finding of findings) {
    const key = finding.severity.toLowerCase() as keyof Summary
    summary[key]++
  }
  return summary
}
```

从 `src/index.ts` 导出公共类型和后续的 `runDoctor` API，不导出原始文件系统 helper。

- [ ] **步骤 6：运行定向测试并提交**

运行：`corepack pnpm test -- tests/model.spec.ts`

预期：PASS，1 个测试。

```powershell
git add -- package.json pnpm-lock.yaml tsconfig.json tsdown.config.ts vitest.config.ts src/model.ts src/index.ts tests/model.spec.ts
git commit -m "chore: bootstrap doctor package"
```

## 任务 2：添加有界系统访问和 Windows 命令检查

**文件：**

- 创建：`src/system.ts`
- 创建：`src/checks/commands.ts`
- 创建：`tests/helpers.ts`
- 测试：`tests/commands.spec.ts`

- [ ] **步骤 1：定义可 fake 的系统接口和失败命令表**

`SystemAccess` 必须公开 `platform`、环境变量副本、`homeDir`、`tempDir`、`now`、`run(file, args, signal)`、`readText`、`readDir`、`stat`、`lstat`、`realpath`、`access`、`makeTempDir`、`rename`、`removeFile`、`removeDir` 和 `resolveModule(specifier, anchors)`。`run` 返回 `{ exitCode, stdout, stderr, error? }`，每条流最多 64 KiB，超时为五秒。`checkCommands` 返回 finding、limitation 和选中的 `node`/`dsh`/`pnpm` 命令路径，让后续检查组不重复发现。

```ts
export interface CommandSelection {
  readonly node?: string
  readonly dsh?: string
  readonly pnpm?: string
}
```

添加表驱动测试，并固定以下精确结果：

- 没有 `node` 候选项 → `command.node.missing` `BLOCKER`；
- 没有 `dsh` 候选项 → `command.dsh.missing` `BLOCKER`；
- 没有 `pnpm` 候选项 → `command.pnpm.missing` `WARNING`；
- 存在两个 `dsh` 候选项 → `command.dsh.multiple` `WARNING`，并列出已脱敏候选项；
- 选中 `.ps1` 且 policy 为 `Restricted` → `command.dsh.execution-policy` `BLOCKER`；
- 每个命令都有一个可用候选项 → 三条 `PASS` finding。

- [ ] **步骤 2：运行命令测试并验证失败**

运行：`corepack pnpm test -- tests/commands.spec.ts`

预期：FAIL，因为缺少 `checkCommands` 和 `createSystemAccess`。

- [ ] **步骤 3：实现有界真实系统访问**

使用 `node:child_process.execFile`，设置 `shell: false`、`windowsHide: true`、`timeout: 5000`、`maxBuffer: 65536`、UTF-8 解码和请求 signal。模块查找使用 `createRequire(join(anchor, 'package.json')).resolve(specifier)`；永远不对解析目标调用 `import()` 或 `require()`。文件系统方法只委托给 `node:fs/promises`。

- [ ] **步骤 4：实现命令发现**

`checkCommands` 通过 `powershell.exe -NoLogo -NoProfile -NonInteractive` 运行 `Get-Command -All -CommandType Application,ExternalScript`，解析压缩 JSON；存在 `pwsh.exe` 时，通过它执行相同探测。随后在不加载任一 shell profile 的情况下运行 `Get-ExecutionPolicy -List`。shell 探测失败会成为 `command.<shell>.probe` `WARNING`，不会抹去另一个 shell 的结果。

使用稳定 check ID，并按 shell、precedence 和 path 进行不区分大小写的候选项排序，再生成证据。本任务不读取 shim 内容。

- [ ] **步骤 5：运行测试并提交**

运行：`corepack pnpm test -- tests/commands.spec.ts`

预期：六个命令解析场景全部 PASS。

```powershell
git add -- src/system.ts src/checks/commands.ts tests/helpers.ts tests/commands.spec.ts
git commit -m "feat: diagnose Windows command resolution"
```

## 任务 3：诊断 Node.js 和 DSH 安装状态

**文件：**

- 创建：`src/checks/runtime.ts`
- 测试：`tests/runtime.spec.ts`
- 修改：`src/model.ts`

- [ ] **步骤 1：编写失败的运行时测试**

为以下精确场景创建 fixture：

- Node `20.18.0` 对照 `^22.19.0 || >=24.0.0` → `runtime.node.unsupported` `BLOCKER`；
- Node `22.19.0` → `runtime.node.supported` `PASS`；
- `dsh --version` exit 1 → `runtime.dsh.version-command` `BLOCKER`，携带已脱敏 stderr 证据；
- shim 目标不存在 → `runtime.dsh.shim-target` `BLOCKER`；
- 命令版本与安装 `package.json` 不同 → `runtime.dsh.version-mismatch` `WARNING`；
- 无法发现安装根目录 → `runtime.dsh.installation-unknown` `WARNING`，并添加 limitation。

- [ ] **步骤 2：运行测试并验证失败**

运行：`corepack pnpm test -- tests/runtime.spec.ts`

预期：FAIL，因为缺少 `checkRuntime`。

- [ ] **步骤 3：在不执行包代码的前提下实现运行时发现**

通过 `SystemAccess.run` 运行选中的 `node --version` 和 `dsh --version`。去掉开头 `v` 后，使用 `semver.valid`、`semver.validRange` 和 `semver.satisfies`。只读取选中的 `.cmd` 或 `.ps1` 文本定位 npm shim，并只接纳两种锚定形式：以 `node_modules\@deepseek-ai\dsh\lib\bin.js` 结尾的路径，或同级 `node_modules\@deepseek-ai\dsh\package.json`。其他 shim 形式产生安装未知 warning，不猜测路径。

读取已解析安装的 `package.json`，校验字符串 `version`、字符串 `engines.node` 和声明的 CLI 入口路径。永远不把 shim 或 manifest 源文本复制进 finding。`checkRuntime` 接收命令结果，返回 finding、limitation、规范化环境事实和可选安装根目录，供 profile 检查使用。

- [ ] **步骤 4：运行定向测试并提交**

运行：`corepack pnpm test -- tests/runtime.spec.ts`

预期：六个运行时场景全部 PASS。

```powershell
git add -- src/model.ts src/checks/runtime.ts tests/runtime.spec.ts
git commit -m "feat: diagnose DSH runtime installation"
```

## 任务 4：静态解析 DSH_HOME、profile、bundle 和 Cordis patch

**文件：**

- 创建：`src/checks/profile.ts`
- 测试：`tests/profile.spec.ts`
- 修改：`tests/helpers.ts`

- [ ] **步骤 1：编写失败的 profile fixture**

在测试拥有的临时目录下构建以下每个 fixture，并在 `afterEach` 中删除：

- 显式 `dshHome` 优先于 `$DSH_HOME`，后者优先于 `<home>/.dsh`；
- 没有 profile 参数时列出已排序的 profile 目录名，但不选择其中一个；
- profile JSON 格式错误 → `profile.manifest.parse` `BLOCKER`；
- 缺少 `dsh.profile.bundles` 或其不是数组 → `profile.bundles.invalid` `BLOCKER`；
- profile/home patch 为空或仅含注释 → `profile.patch.empty` `BLOCKER`；
- YAML 格式错误 → `profile.patch.parse` `BLOCKER`，只携带路径、行号和列号；
- bundle manifest 或声明的 patch 缺失 → `profile.bundle.missing` 或 `profile.bundle.patch-missing` `BLOCKER`；
- bundle 缺少 `dsh.bundle.patch` → `profile.bundle.not-bundle` `BLOCKER`；
- 插入的 bare plugin 名无法从安装锚点和 profile 锚点依次解析 → `profile.plugin.unresolved` `BLOCKER`；
- 有效 base、外部 bundle 和两份有效 patch → 只有 `PASS` finding。

- [ ] **步骤 2：运行 profile 测试并验证失败**

运行：`corepack pnpm test -- tests/profile.spec.ts`

预期：FAIL，因为缺少 `checkProfile`。

- [ ] **步骤 3：实现严格 manifest 和 YAML 解析**

使用 `path.resolve` 解析 DSH_HOME，永远不创建它。通过 `JSON.parse` 解析 JSON，通过 `js-yaml.load` 解析 YAML；要求每个已存在的 Cordis patch 都产生数组。把 YAML `mark.line` 和 `mark.column` 记录为从 1 开始的数字，不保留异常中的源文本片段。

先从 DSH 安装锚点、再从所选 profile 锚点解析每个 bundle 包。读取其 `package.json`，要求存在 `dsh.bundle.patch`，在包根目录内解析该相对路径，并验证它是普通文件。在已解析 patch 值中遍历名为 `name` 的对象属性；忽略绝对和相对路径，通过 `SystemAccess.resolveModule` 检查每个 bare package specifier，且不加载它。`checkProfile` 接收运行时结果，返回 finding、limitation、已解析 DSH_HOME、可选的所选 profile 和 profile 目录，以及已排序的可用 profile 名称。

- [ ] **步骤 4：运行定向测试并提交**

运行：`corepack pnpm test -- tests/profile.spec.ts`

预期：十个 profile 场景全部 PASS。

```powershell
git add -- src/checks/profile.ts tests/helpers.ts tests/profile.spec.ts
git commit -m "feat: diagnose DSH profile composition"
```

## 任务 5：添加 Windows 路径和隔离文件系统能力检查

**文件：**

- 创建：`src/checks/windows.ts`
- 测试：`tests/windows.spec.ts`

- [ ] **步骤 1：编写失败的 Windows 文件系统测试**

覆盖以下精确结果：

- DSH_HOME 不可读 → `windows.dsh-home.readable` `BLOCKER`；
- 所选 profile `node_modules` 下的 symbolic link 或 junction 损坏 → `windows.link.broken` `BLOCKER`；
- DSH_HOME 位于 `%OneDrive%` 下 → `windows.path.sync-root` `WARNING`；
- DSH_HOME 为 UNC 路径 → `windows.path.network` `WARNING`；
- 路径长度超过 240 个 UTF-16 code unit → `windows.path.long` `WARNING`；
- 在私有 OS 临时目录中成功 create/rename/remove → `windows.temp-capability` `PASS`；
- probe 清理失败 → `windows.temp-cleanup` `WARNING`，同时保留原始 probe 失败。

- [ ] **步骤 2：运行测试并验证失败**

运行：`corepack pnpm test -- tests/windows.spec.ts`

预期：FAIL，因为缺少 `checkWindows`。

- [ ] **步骤 3：实现直接检查和仅 warning 的启发式判断**

对目标目录使用 `access(path, constants.R_OK)`。只检查所选 profile 的 `node_modules` 直属条目；对链接调用 `lstat` 后再调用 `realpath`，永远不遍历包内容。通过 `path.startsWith('\\\\')` 检测 UNC，通过不区分大小写的包含关系检测 `%OneDrive%`/`%OneDriveCommercial%`/`%OneDriveConsumer%` 同步根目录，并通过字符串长度检测长路径。

`checkWindows` 接收 profile 结果，保证检查相同的已解析路径。临时 probe 调用 `makeTempDir('dsh-doctor-')`，通过 `writeFileExclusive` 创建一个文件，rename 一次，删除重命名后的文件，并在 `finally` 中删除私有目录。为这一项操作扩展 `SystemAccess.writeFileExclusive`；其他检查不接收写方法。

- [ ] **步骤 4：运行定向测试并提交**

运行：`corepack pnpm test -- tests/windows.spec.ts`

预期：七个 Windows 场景全部 PASS。

```powershell
git add -- src/system.ts src/checks/windows.ts tests/windows.spec.ts
git commit -m "feat: diagnose Windows filesystem readiness"
```

## 任务 6：强制唯一脱敏边界并编排独立检查

**文件：**

- 创建：`src/redact.ts`
- 创建：`src/doctor.ts`
- 测试：`tests/redact.spec.ts`
- 测试：`tests/doctor.spec.ts`
- 修改：`src/index.ts`

- [ ] **步骤 1：编写 sentinel 脱敏测试**

构造一份包含 `C:\Users\Alice`、所选 DSH_HOME、`%TEMP%`、`https://user:pass@example.com/a?token=SECRET#frag`、`Authorization: Bearer SECRET`、`DEEPSEEK_API_KEY=SECRET`、`ghp_0123456789abcdefghijklmnopqrstuv` 和 48 字符高熵 token 的原始报告。断言 `sanitizeReport` 后它们全部消失；断言占位符 `<USER_HOME>`、`<DSH_HOME>`、`<TEMP>` 出现，并且 URL 变为 `https://example.com/a`。

添加一个编排测试：命令检查抛错、profile 检查返回 blocker、Windows 检查通过。断言存在一条 `doctor.group.commands` warning，并且另外两个检查组的 findings 都存在，从而证明单个检查组不能中止整份报告。

- [ ] **步骤 2：运行两个测试并验证失败**

运行：`corepack pnpm test -- tests/redact.spec.ts tests/doctor.spec.ts`

预期：FAIL，因为缺少 `sanitizeReport` 和 `runDoctor`。

- [ ] **步骤 3：实现带 brand 的已脱敏报告**

```ts ignore-check
import type { DiagnosticReport } from './model.ts'

declare const sanitizedReport: unique symbol
export type SanitizedReport = DiagnosticReport & { readonly [sanitizedReport]: true }

export interface RedactionRoots {
  readonly userHome: string
  readonly dshHome: string
  readonly temp: string
}

export function sanitizeReport(report: DiagnosticReport, roots: RedactionRoots): SanitizedReport {
  const replacements: [string, string][] = [
    [roots.dshHome, '<DSH_HOME>'],
    [roots.userHome, '<USER_HOME>'],
    [roots.temp, '<TEMP>'],
  ]
  const active = replacements
    .filter(([value]) => value.length > 0)
    .sort(([a], [b]) => b.length - a.length)
  const text = JSON.stringify(report, (_key, value) => typeof value === 'string' ? redactText(value, active) : value)
  return JSON.parse(text) as SanitizedReport
}
```

通过不区分大小写的 escaped path 替换、每个 HTTP(S) token 的 URL 解析、credential-key 替换、已识别 bearer/GitHub/DeepSeek token 模式，以及保守的 32 字符高熵 fallback 实现 `redactText`。保持该函数私有，并分别测试每种模式。

- [ ] **步骤 4：实现编排**

`runDoctor(request, system = createSystemAccess())` 在非 Windows 上抛出初始化错误，只解析一次 DSH_HOME，按 command、runtime、profile、Windows 顺序执行检查组，并用 `runGroup(name, callback)` 包装每一组。检查组抛错会生成 `doctor.group.<name>` `WARNING`，只含已脱敏错误类别，不含原始 stack。该函数计算 summary、记录明确 limitation、只调用一次 `sanitizeReport`，并且只导出 `SanitizedReport`。

- [ ] **步骤 5：运行测试并提交**

运行：`corepack pnpm test -- tests/redact.spec.ts tests/doctor.spec.ts`

预期：PASS，包括全部 sentinel 和检查组隔离场景。

```powershell
git add -- src/redact.ts src/doctor.ts src/index.ts tests/redact.spec.ts tests/doctor.spec.ts
git commit -m "feat: produce sanitized diagnostic reports"
```

## 任务 7：添加确定性渲染器和 CLI 约定

**文件：**

- 创建：`src/render.ts`
- 创建：`src/cli.ts`
- 测试：`tests/render.spec.ts`
- 测试：`tests/cli.spec.ts`

- [ ] **步骤 1：编写失败的渲染器和 CLI 测试**

使用一份固定 `SanitizedReport` fixture。断言 terminal 和 Markdown 的严重等级顺序为 `BLOCKER`、`WARNING`、`INFO`、`PASS`；JSON 能够解析并保留 `schemaVersion`/`checkId`；非 verbose terminal 输出省略 evidence；verbose 输出包含 evidence；并在 compile-only `// @ts-expect-error` 断言中证明所有 renderer 都不接受 `DiagnosticReport`。

使用 fake 且不依赖 stdin 的 ports 调用导出的 `main(argv, ports)`。断言：没有 blocker → exit 0；存在 blocker → exit 1；profile 名包含 `/` 或 `\\` → exit 2 并向 stderr 输出用法；`--output` 执行唯一一次写入；没有 `--output` 时零写入；`--version` 读取包版本；非 Windows 初始化失败返回 exit 2。

- [ ] **步骤 2：运行测试并验证失败**

运行：`corepack pnpm test -- tests/render.spec.ts tests/cli.spec.ts`

预期：FAIL，因为缺少 renderer 和 `main`。

- [ ] **步骤 3：实现 renderer**

导出 `renderTerminal(report, { verbose, color })`、`renderMarkdown(report, { verbose })` 和 `renderJson(report)`。只使用 `SanitizedReport` 字段，把 findings 副本按固定严重等级 rank 和 `checkId` 排序，并让每种输出以一个换行结束。Markdown section 依次为 Summary、Environment、Target、Findings、Remediation 和 Limitations。JSON 使用两空格缩进。

- [ ] **步骤 4：实现没有隐藏写入的 CLI**

使用 `node:util.parseArgs` 和已批准选项。通过 `/^[A-Za-z0-9][A-Za-z0-9._-]*$/` 校验 profile，通过 `terminal|markdown|json` 校验 format，并拒绝重复 scalar 选项。`main` 接收 `{ stdout, stderr, writeFile, runDoctor, platform }` ports 以便测试；executable adapter 绑定 Node 实现。添加 `#!/usr/bin/env node`，并调用 `process.exitCode = await main(process.argv.slice(2), realPorts)`。

- [ ] **步骤 5：运行测试并提交**

运行：`corepack pnpm test -- tests/render.spec.ts tests/cli.spec.ts`

预期：renderer 排序、类型边界、输出写入、参数和退出码全部 PASS。

```powershell
git add -- src/render.ts src/cli.ts tests/render.spec.ts tests/cli.spec.ts
git commit -m "feat: add doctor CLI and report formats"
```

## 任务 8：添加轻量 Cordis 插件和可安装组合包

**文件：**

- 创建：`src/plugin.ts`
- 创建：`cordis.patch.yml`
- 测试：`tests/plugin.spec.ts`

- [ ] **步骤 1：编写失败的插件测试**

导入插件前用 `vi.mock` mock `./doctor.ts`，向 `ctx.tools.register` 传入 capture stub，同时保留真实 `defineTool`；断言注册的 `dsh_doctor` 工具接收可选 `profile`、返回规范的已脱敏报告对象、渲染简洁计数摘要、转发 `exec.signal`，且从不公开 output-path 参数。公共 `apply(ctx)` 签名保持无配置。

- [ ] **步骤 2：运行测试并验证失败**

运行：`corepack pnpm test -- tests/plugin.spec.ts`

预期：FAIL，因为缺少插件和组合包 patch。

- [ ] **步骤 3：把工具实现为轻量适配器**

```ts ignore-check
import type { Context } from '@deepseek-ai/cordis'
import { defineTool } from '@deepseek-ai/dsh-tools'
import { runDoctor } from './doctor.ts'

export const name = 'dsh-doctor-windows'
export const inject = ['tools']

export function apply(ctx: Context): void {
  ctx.tools.register(defineTool({
    name: 'dsh_doctor',
    description: 'Diagnose Windows DSH startup and profile problems without changing the installation.',
    parameters: {
      profile: { type: 'string', description: 'Optional DSH profile name to inspect.' },
    },
    output: {
      schema: doctorReportSchema,
      render: (_args, value) => [{
        type: 'text',
        text: `DSH Doctor: ${value.summary.blocker} blocker(s), ${value.summary.warning} warning(s).`,
      }],
    },
    execute: (args, exec) => runDoctor({ profile: args.profile, signal: exec.signal }),
  }))
}
```

在同一个模块中定义 `doctorReportSchema`，使用与 `SanitizedReport` 精确匹配的 object/array/string/integer 字段；每个 object 都设置 `additionalProperties: false`。版本 1 不增加插件配置或文件输出。

创建 `cordis.patch.yml`：

```yaml
- insert:
    - id: dsh-doctor-windows
      name: dsh-doctor-windows/plugin
```

- [ ] **步骤 4：运行测试并提交**

运行：`corepack pnpm test -- tests/plugin.spec.ts`

预期：PASS，并且插件 dispose 会注销工具。

```powershell
git add -- src/plugin.ts cordis.patch.yml tests/plugin.spec.ts
git commit -m "feat: add Cordis doctor tool"
```

## 任务 9：验证打包安装、Windows shell、隐私和发布文档

**文件：**

- 创建：`tests/package-smoke.spec.ts`
- 创建：`.github/workflows/ci.yml`
- 创建：`README.md`
- 创建：`README.zh.md`
- 创建：`LICENSE`
- 修改：`package.json`

- [ ] **步骤 1：编写失败的打包产物冒烟测试**

测试运行 `pnpm pack --pack-destination <temp>`，检查 tarball 文件列表，把它安装到干净临时 npm 项目，并在 PATH 不包含 DSH 的情况下执行已安装的 `dsh-doctor`。断言 exit 1、存在 `command.dsh.missing` finding、fake DSH_HOME 下没有文件变化，并且 tarball 只包含声明的 `files` 和 npm 元数据。

添加第二个 smoke：创建临时 DSH profile，运行 `dsh plugin --profile doctor add <tarball>`，验证 bundle layer 出现在 `dsh --profile doctor --dump-config` 中，随后移除它并验证该层消失。`dsh` 不可用时以明确消息跳过第二个 smoke；GitHub Actions 会在运行它之前安装已验证 DSH 版本。

- [ ] **步骤 2：运行 smoke 并验证预期失败**

运行：`corepack pnpm build && corepack pnpm test -- tests/package-smoke.spec.ts`

预期：CLI smoke 通过；bundle smoke 在修正打包 exports 和安装细节前失败。

- [ ] **步骤 3：添加 Windows CI**

创建一个 `windows-latest` workflow，Node matrix 为 `22.19.0` 和 `24.x`。运行 `corepack enable`、`pnpm install --frozen-lockfile`、`pnpm run check`、`pnpm run build`、`pnpm pack`，通过 `powershell.exe -NoProfile` 和 `pwsh -NoProfile` 分别运行 CLI，并在安装 `@deepseek-ai/dsh@0.1.0-rc.8` 后执行 bundle smoke。把 Markdown 样例报告和打包 tarball 上传为 workflow artifact；不要上传真实用户报告。

- [ ] **步骤 4：编写用户文档和 license**

中英文 README 必须具有匹配 section：What it checks、Install、CLI、Cordis plugin、Report and exit codes、Privacy、Compatibility、Limitations、Development 和 Uninstall。只记录 npm/tarball 安装；说明不支持 GitHub 源码直装，因为该包有意不提供 `prepare` script。把项目标为 unofficial、Windows-first、不会修改 DSH/系统配置且无遥测。包含七个精确的已接纳失败示例，以及 symlink/alias/profile 限制。

使用 MIT license 文本，copyright 为 `2026 xianfanwindy`。

- [ ] **步骤 5：运行完整发布证据**

运行：

```powershell
corepack pnpm run check
corepack pnpm run build
corepack pnpm pack
git diff --check
```

预期：全部测试和 coverage 阈值通过，build 生成 `lib/index.js`、`lib/cli.js`、`lib/plugin.js` 及声明文件，`pnpm pack` 成功，空白检查干净。

- [ ] **步骤 6：检查 tarball、提交并推送**

运行 `corepack pnpm pack --dry-run`，确认其中没有 source fixture、凭据文件、`.env` 或测试产物。

```powershell
git add -- package.json pnpm-lock.yaml tests/package-smoke.spec.ts .github/workflows/ci.yml README.md README.zh.md LICENSE
git commit -m "docs: prepare Windows doctor release"
git remote add origin https://github.com/xianfanwindy/dsh-doctor-windows.git
git push -u origin main
```

本任务不发布到 npm，也不创建官方 Discussion 条目。这些属于独立外部操作，需要在 GitHub Actions 对已推送 commit 通过后另行获得用户明确授权。

## 计划完成检查表

- `dsh` 缺失或损坏时 CLI 仍然可用，并且从 CLI 入口依赖图无法到达任何 Cordis import。
- 所有目标 plugin 代码只由 `src/plugin.ts` 加载；诊断检查解析 manifest 和 module，但不导入用户包。
- 只有 `src/cli.ts` 可以写持久报告；只有 `src/checks/windows.ts` 接收隔离临时写能力。
- 每个 renderer 和插件都接收 `SanitizedReport`，永远不接收 `DiagnosticReport`。
- 稳定 check ID、严重等级映射、退出码、报告 schema、七个失败 fixture 和隐私 sentinel 与已批准 Agent Note 一致。
- Windows CI 验证 Node 22.19 与 24、PowerShell 5.1 与 7、打包 CLI 执行，以及真实 `dsh plugin` add/remove 行为。
- npm 发布和官方插件 Discussion 在获得独立授权前保持未执行。
