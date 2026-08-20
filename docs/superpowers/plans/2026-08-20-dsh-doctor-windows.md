# DSH Doctor Windows Implementation Plan

English | [中文](2026-08-20-dsh-doctor-windows.zh.md)

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build an unofficial Windows-first `dsh-doctor-windows` package that diagnoses DSH startup failures without requiring DSH to boot and exposes the same sanitized report through a thin Cordis plugin.

**Architecture:** One dependency-light diagnostic core receives a narrow `SystemAccess` interface, runs independent check groups, and produces an untrusted raw report. A single redaction step converts that report into the only type accepted by terminal, Markdown, JSON, and Cordis renderers. The CLI is the primary executable; the Cordis bundle imports the same core and never writes files.

**Tech Stack:** Node.js `^22.19.0 || >=24.0.0`, TypeScript ESM, pnpm 11.7, `js-yaml`, `semver`, Vitest with V8 coverage, tsdown, oxlint, GitHub Actions `windows-latest`, Cordis 4.0.1, and DSH tools `0.1.0-rc.8`.

---

## Repository map

Create a new repository at `xianfanwindy/dsh-doctor-windows`. The implementation uses these files:

- `package.json`, `pnpm-lock.yaml`, `tsconfig.json`, `tsdown.config.ts`, and `vitest.config.ts` own package metadata, reproducible dependencies, build output, and test policy.
- `src/model.ts` owns requests, findings, report types, severity ordering, and summary calculation.
- `src/system.ts` owns bounded subprocess and filesystem access behind the injectable `SystemAccess` interface.
- `src/checks/commands.ts` owns PowerShell/PATH command resolution, shim conflicts, Execution Policy, and Node/pnpm/DSH command presence.
- `src/checks/profile.ts` owns DSH installation discovery, DSH_HOME/profile parsing, bundle manifests, patch files, and static Node module resolution.
- `src/checks/windows.ts` owns Windows path classification, link/readability checks, and the isolated temporary-directory capability probe.
- `src/redact.ts` owns placeholder replacement, URL scrubbing, credential-pattern removal, and the `SanitizedReport` brand.
- `src/doctor.ts` runs check groups independently, converts a thrown group into a warning, and returns one sanitized report.
- `src/render.ts` owns terminal, Markdown, and JSON serialization from `SanitizedReport` only.
- `src/cli.ts` owns arguments, exit codes, stdout/stderr, and the only durable report write.
- `src/plugin.ts` owns the `dsh_doctor` tool; `cordis.patch.yml` inserts that plugin into a DSH profile.
- `tests/` mirrors these responsibilities; `tests/helpers.ts` creates deterministic fake systems and temporary profile trees.
- `.github/workflows/ci.yml`, `README.md`, `README.zh.md`, and `LICENSE` own Windows verification, consumer instructions, privacy guarantees, and distribution.

## Task 1: Bootstrap the independent package and report model

**Files:**

- Create: `package.json`
- Create: `tsconfig.json`
- Create: `tsdown.config.ts`
- Create: `vitest.config.ts`
- Create: `src/model.ts`
- Create: `src/index.ts`
- Test: `tests/model.spec.ts`

- [ ] **Step 1: Initialize the repository and package metadata**

Run:

```powershell
New-Item -ItemType Directory -Path E:\CodeX\dsh-doctor-windows
Set-Location E:\CodeX\dsh-doctor-windows
git init
git branch -M main
```

Create `package.json` with one npm-inferred CLI binary, prebuilt npm artifacts, and peer dependencies for Host-owned Cordis APIs:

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

- [ ] **Step 2: Add strict build and test configuration**

Create `tsconfig.json`, `tsdown.config.ts`, and `vitest.config.ts`. Configure NodeNext, `strict: true`, `noUncheckedIndexedAccess: true`, the three build entries `src/index.ts`, `src/cli.ts`, and `src/plugin.ts`, ESM `es2024`, and V8 thresholds of 95% for lines, functions, statements, and branches. Exclude only generated declarations and `src/plugin.ts` from coverage; plugin behavior receives an integration test instead.

- [ ] **Step 3: Write the failing model test**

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

- [ ] **Step 4: Run the test and verify the expected failure**

Run: `corepack pnpm install && corepack pnpm test -- tests/model.spec.ts`

Expected: FAIL because `src/model.ts` does not exist.

- [ ] **Step 5: Implement the canonical model**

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

Export the public types and later `runDoctor` API from `src/index.ts` without exporting raw filesystem helpers.

- [ ] **Step 6: Run the focused test and commit**

Run: `corepack pnpm test -- tests/model.spec.ts`

Expected: PASS, 1 test.

```powershell
git add -- package.json pnpm-lock.yaml tsconfig.json tsdown.config.ts vitest.config.ts src/model.ts src/index.ts tests/model.spec.ts
git commit -m "chore: bootstrap doctor package"
```

## Task 2: Add bounded system access and Windows command checks

**Files:**

- Create: `src/system.ts`
- Create: `src/checks/commands.ts`
- Create: `tests/helpers.ts`
- Test: `tests/commands.spec.ts`

- [ ] **Step 1: Define a fakeable system interface and failing command table**

`SystemAccess` must expose `platform`, a copied environment, `homeDir`, `tempDir`, `now`, `run(file, args, signal)`, `readText`, `readDir`, `stat`, `lstat`, `realpath`, `access`, `makeTempDir`, `rename`, `removeFile`, `removeDir`, and `resolveModule(specifier, anchors)`. `run` returns `{ exitCode, stdout, stderr, error? }` and caps each stream at 64 KiB with a five-second timeout. `checkCommands` returns findings, limitations, and selected `node`/`dsh`/`pnpm` command paths so later groups never repeat discovery.

```ts
export interface CommandSelection {
  readonly node?: string
  readonly dsh?: string
  readonly pnpm?: string
}
```

Add table tests with these exact outcomes:

- no `node` candidate → `command.node.missing` `BLOCKER`;
- no `dsh` candidate → `command.dsh.missing` `BLOCKER`;
- no `pnpm` candidate → `command.pnpm.missing` `WARNING`;
- two `dsh` candidates → `command.dsh.multiple` `WARNING` naming sanitized candidates;
- selected `.ps1` plus `Restricted` policy → `command.dsh.execution-policy` `BLOCKER`;
- one usable candidate for every command → three `PASS` findings.

- [ ] **Step 2: Run the command tests and verify failure**

Run: `corepack pnpm test -- tests/commands.spec.ts`

Expected: FAIL because `checkCommands` and `createSystemAccess` are missing.

- [ ] **Step 3: Implement bounded real system access**

Use `node:child_process.execFile` with `shell: false`, `windowsHide: true`, `timeout: 5000`, `maxBuffer: 65536`, UTF-8 decoding, and the request signal. Implement module lookup with `createRequire(join(anchor, 'package.json')).resolve(specifier)`; never call `import()` or `require()` on the resolved target. Filesystem methods delegate only to `node:fs/promises`.

- [ ] **Step 4: Implement command discovery**

`checkCommands` runs `Get-Command -All -CommandType Application,ExternalScript` through `powershell.exe -NoLogo -NoProfile -NonInteractive`, parses compressed JSON, and performs the same probe through `pwsh.exe` when that executable is present. It then runs `Get-ExecutionPolicy -List` without loading either shell profile. A shell probe failure becomes `command.<shell>.probe` `WARNING`; it does not erase results from the other shell.

Use stable check IDs and sort candidates case-insensitively by shell, precedence, and path before creating evidence. Do not read shim contents in this task.

- [ ] **Step 5: Run tests and commit**

Run: `corepack pnpm test -- tests/commands.spec.ts`

Expected: PASS for all six command-resolution scenarios.

```powershell
git add -- src/system.ts src/checks/commands.ts tests/helpers.ts tests/commands.spec.ts
git commit -m "feat: diagnose Windows command resolution"
```

## Task 3: Diagnose Node.js and DSH installation state

**Files:**

- Create: `src/checks/runtime.ts`
- Test: `tests/runtime.spec.ts`
- Modify: `src/model.ts`

- [ ] **Step 1: Write failing runtime tests**

Create fixtures for these exact cases:

- Node `20.18.0` against `^22.19.0 || >=24.0.0` → `runtime.node.unsupported` `BLOCKER`;
- Node `22.19.0` → `runtime.node.supported` `PASS`;
- `dsh --version` exit 1 → `runtime.dsh.version-command` `BLOCKER` with sanitized stderr evidence;
- shim target absent → `runtime.dsh.shim-target` `BLOCKER`;
- command version differs from installation `package.json` → `runtime.dsh.version-mismatch` `WARNING`;
- no discoverable installation root → `runtime.dsh.installation-unknown` `WARNING` and a limitation entry.

- [ ] **Step 2: Run the test and verify failure**

Run: `corepack pnpm test -- tests/runtime.spec.ts`

Expected: FAIL because `checkRuntime` is missing.

- [ ] **Step 3: Implement runtime discovery without executing package code**

Run the selected `node --version` and `dsh --version` commands through `SystemAccess.run`. Use `semver.valid`, `semver.validRange`, and `semver.satisfies` after stripping a leading `v`. Locate npm shims by reading only the selected `.cmd` or `.ps1` text and accepting these two anchored forms: a path ending in `node_modules\@deepseek-ai\dsh\lib\bin.js`, or a sibling `node_modules\@deepseek-ai\dsh\package.json`. Any other shim form yields the unknown-installation warning rather than a guessed path.

Read the resolved installation `package.json`, validate string `version`, string `engines.node`, and the declared CLI entry path. Never copy shim or manifest source text into a finding. `checkRuntime` consumes the command result and returns findings, limitations, normalized environment facts, and an optional installation root for profile checks.

- [ ] **Step 4: Run focused tests and commit**

Run: `corepack pnpm test -- tests/runtime.spec.ts`

Expected: PASS for all six runtime scenarios.

```powershell
git add -- src/model.ts src/checks/runtime.ts tests/runtime.spec.ts
git commit -m "feat: diagnose DSH runtime installation"
```

## Task 4: Parse DSH_HOME, profiles, bundles, and Cordis patches statically

**Files:**

- Create: `src/checks/profile.ts`
- Test: `tests/profile.spec.ts`
- Modify: `tests/helpers.ts`

- [ ] **Step 1: Write failing profile fixtures**

Build every fixture below a test-owned temporary directory and remove it in `afterEach`:

- explicit `dshHome` wins over `$DSH_HOME`, which wins over `<home>/.dsh`;
- no profile argument lists sorted profile directory names but does not select one;
- malformed profile JSON → `profile.manifest.parse` `BLOCKER`;
- missing or non-array `dsh.profile.bundles` → `profile.bundles.invalid` `BLOCKER`;
- empty or comments-only profile/home patch → `profile.patch.empty` `BLOCKER`;
- malformed YAML → `profile.patch.parse` `BLOCKER` with path, line, and column only;
- missing bundle manifest or declared patch → `profile.bundle.missing` or `profile.bundle.patch-missing` `BLOCKER`;
- bundle without `dsh.bundle.patch` → `profile.bundle.not-bundle` `BLOCKER`;
- an inserted bare plugin name that cannot resolve from installation then profile anchors → `profile.plugin.unresolved` `BLOCKER`;
- valid base plus external bundle and two valid patches → `PASS` findings only.

- [ ] **Step 2: Run the profile test and verify failure**

Run: `corepack pnpm test -- tests/profile.spec.ts`

Expected: FAIL because `checkProfile` is missing.

- [ ] **Step 3: Implement strict manifest and YAML parsing**

Resolve DSH_HOME with `path.resolve` and never create it. Parse JSON with `JSON.parse` and YAML with `js-yaml.load`; require every existing Cordis patch to produce an array. Capture YAML `mark.line` and `mark.column` as one-based numbers without retaining the exception's source snippet.

Resolve each bundle package from the DSH installation anchor first and the selected profile anchor second. Read its `package.json`, require `dsh.bundle.patch`, resolve that relative path within the package root, and verify it is a regular file. Walk parsed patch values for object properties named `name`; ignore absolute and relative paths, and check each bare package specifier with `SystemAccess.resolveModule` without loading it. `checkProfile` consumes the runtime result and returns findings, limitations, the resolved DSH_HOME, optional selected profile and profile directory, plus sorted available profile names.

- [ ] **Step 4: Run focused tests and commit**

Run: `corepack pnpm test -- tests/profile.spec.ts`

Expected: PASS for all ten profile scenarios.

```powershell
git add -- src/checks/profile.ts tests/helpers.ts tests/profile.spec.ts
git commit -m "feat: diagnose DSH profile composition"
```

## Task 5: Add Windows path and isolated filesystem capability checks

**Files:**

- Create: `src/checks/windows.ts`
- Test: `tests/windows.spec.ts`

- [ ] **Step 1: Write failing Windows filesystem tests**

Cover these exact results:

- unreadable DSH_HOME → `windows.dsh-home.readable` `BLOCKER`;
- broken symbolic link or junction under the selected profile `node_modules` → `windows.link.broken` `BLOCKER`;
- DSH_HOME below `%OneDrive%` → `windows.path.sync-root` `WARNING`;
- UNC DSH_HOME → `windows.path.network` `WARNING`;
- path length greater than 240 UTF-16 code units → `windows.path.long` `WARNING`;
- successful create/rename/remove in a private OS-temp directory → `windows.temp-capability` `PASS`;
- failed probe cleanup → `windows.temp-cleanup` `WARNING` while preserving the original probe failure.

- [ ] **Step 2: Run the test and verify failure**

Run: `corepack pnpm test -- tests/windows.spec.ts`

Expected: FAIL because `checkWindows` is missing.

- [ ] **Step 3: Implement direct checks and warning-only heuristics**

Use `access(path, constants.R_OK)` for the target directory. Inspect only entries directly below the selected profile's `node_modules`; call `lstat` and then `realpath` for links, and never traverse package contents. Detect UNC with `path.startsWith('\\\\')`, synchronized roots from case-insensitive containment below `%OneDrive%`/`%OneDriveCommercial%`/`%OneDriveConsumer%`, and long paths by string length.

`checkWindows` consumes the profile result so it inspects the same resolved paths. The temporary probe calls `makeTempDir('dsh-doctor-')`, creates one file through `writeFileExclusive`, renames it once, deletes the renamed file, and removes the private directory in `finally`. Extend `SystemAccess` with `writeFileExclusive` for this one operation; no other check receives a write method.

- [ ] **Step 4: Run focused tests and commit**

Run: `corepack pnpm test -- tests/windows.spec.ts`

Expected: PASS for all seven Windows scenarios.

```powershell
git add -- src/system.ts src/checks/windows.ts tests/windows.spec.ts
git commit -m "feat: diagnose Windows filesystem readiness"
```

## Task 6: Enforce one redaction boundary and orchestrate independent checks

**Files:**

- Create: `src/redact.ts`
- Create: `src/doctor.ts`
- Test: `tests/redact.spec.ts`
- Test: `tests/doctor.spec.ts`
- Modify: `src/index.ts`

- [ ] **Step 1: Write sentinel redaction tests**

Construct a raw report containing `C:\Users\Alice`, the selected DSH_HOME, `%TEMP%`, `https://user:pass@example.com/a?token=SECRET#frag`, `Authorization: Bearer SECRET`, `DEEPSEEK_API_KEY=SECRET`, `ghp_0123456789abcdefghijklmnopqrstuv`, and a 48-character high-entropy token. Assert that none appears after `sanitizeReport`; assert placeholders `<USER_HOME>`, `<DSH_HOME>`, and `<TEMP>` do appear and that the URL becomes `https://example.com/a`.

Add an orchestrator test where command checks throw, profile checks return a blocker, and Windows checks pass. Assert one `doctor.group.commands` warning plus both other groups' findings, proving one group cannot abort the report.

- [ ] **Step 2: Run both tests and verify failure**

Run: `corepack pnpm test -- tests/redact.spec.ts tests/doctor.spec.ts`

Expected: FAIL because `sanitizeReport` and `runDoctor` are missing.

- [ ] **Step 3: Implement the branded sanitized report**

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

Implement `redactText` with case-insensitive escaped path replacements, URL parsing for each HTTP(S) token, credential-key replacement, recognized bearer/GitHub/DeepSeek token patterns, and a conservative 32-character high-entropy fallback. Keep this function private and test every pattern separately.

- [ ] **Step 4: Implement orchestration**

`runDoctor(request, system = createSystemAccess())` rejects non-Windows with an initialization error, resolves DSH_HOME once, executes command, runtime, profile, and Windows groups in that order, and wraps each group in `runGroup(name, callback)`. A thrown group produces `doctor.group.<name>` `WARNING` with the sanitized error class, not the raw stack. The function calculates summary, records explicit limitations, calls `sanitizeReport` exactly once, and exports only `SanitizedReport`.

- [ ] **Step 5: Run tests and commit**

Run: `corepack pnpm test -- tests/redact.spec.ts tests/doctor.spec.ts`

Expected: PASS, including every sentinel and group-containment case.

```powershell
git add -- src/redact.ts src/doctor.ts src/index.ts tests/redact.spec.ts tests/doctor.spec.ts
git commit -m "feat: produce sanitized diagnostic reports"
```

## Task 7: Add deterministic renderers and the CLI contract

**Files:**

- Create: `src/render.ts`
- Create: `src/cli.ts`
- Test: `tests/render.spec.ts`
- Test: `tests/cli.spec.ts`

- [ ] **Step 1: Write failing renderer and CLI tests**

Use one fixed `SanitizedReport` fixture. Assert terminal and Markdown severity order is `BLOCKER`, `WARNING`, `INFO`, `PASS`; JSON parses and preserves `schemaVersion`/`checkId`; non-verbose terminal output omits evidence; verbose output includes evidence; and no renderer accepts a `DiagnosticReport` in a compile-only `// @ts-expect-error` assertion.

Call an exported `main(argv, ports)` with fake stdin-independent ports. Assert: no blocker → exit 0; blocker → exit 1; invalid profile name containing `/` or `\\` → exit 2 and stderr usage; `--output` performs the only write; no `--output` performs none; `--version` reads package version; non-Windows initialization failure exits 2.

- [ ] **Step 2: Run the tests and verify failure**

Run: `corepack pnpm test -- tests/render.spec.ts tests/cli.spec.ts`

Expected: FAIL because renderers and `main` are missing.

- [ ] **Step 3: Implement renderers**

Export `renderTerminal(report, { verbose, color })`, `renderMarkdown(report, { verbose })`, and `renderJson(report)`. Use only fields from `SanitizedReport`, sort a copied findings array by fixed severity rank then `checkId`, and end every output with one newline. Markdown sections are Summary, Environment, Target, Findings, Remediation, and Limitations. JSON uses two-space indentation.

- [ ] **Step 4: Implement the CLI without hidden writes**

Use `node:util.parseArgs` with the approved options. Validate profile with `/^[A-Za-z0-9][A-Za-z0-9._-]*$/`, validate format against `terminal|markdown|json`, and reject repeated scalar options. `main` receives `{ stdout, stderr, writeFile, runDoctor, platform }` ports for tests; the executable adapter binds Node implementations. Add `#!/usr/bin/env node`, and call `process.exitCode = await main(process.argv.slice(2), realPorts)`.

- [ ] **Step 5: Run tests and commit**

Run: `corepack pnpm test -- tests/render.spec.ts tests/cli.spec.ts`

Expected: PASS for render ordering, type boundary, output writes, arguments, and exit codes.

```powershell
git add -- src/render.ts src/cli.ts tests/render.spec.ts tests/cli.spec.ts
git commit -m "feat: add doctor CLI and report formats"
```

## Task 8: Add the thin Cordis plugin and installable bundle

**Files:**

- Create: `src/plugin.ts`
- Create: `cordis.patch.yml`
- Test: `tests/plugin.spec.ts`

- [ ] **Step 1: Write the failing plugin test**

Mock `./doctor.ts` with `vi.mock` before importing the plugin, pass a capture stub for `ctx.tools.register` while retaining the real `defineTool`, and assert that the registered `dsh_doctor` tool accepts optional `profile`, returns the canonical sanitized report object, renders a concise count summary, forwards `exec.signal`, and never exposes an output-path parameter. Keep the public `apply(ctx)` signature configuration-free.

- [ ] **Step 2: Run the test and verify failure**

Run: `corepack pnpm test -- tests/plugin.spec.ts`

Expected: FAIL because the plugin and bundle patch are missing.

- [ ] **Step 3: Implement the tool as a thin adapter**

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

Define `doctorReportSchema` in the same module with exact object/array/string/integer fields matching `SanitizedReport`; set `additionalProperties: false` on every object. Do not add plugin configuration or file output in version 1.

Create `cordis.patch.yml`:

```yaml
- insert:
    - id: dsh-doctor-windows
      name: dsh-doctor-windows/plugin
```

- [ ] **Step 4: Run tests and commit**

Run: `corepack pnpm test -- tests/plugin.spec.ts`

Expected: PASS and plugin disposal unregisters the tool.

```powershell
git add -- src/plugin.ts cordis.patch.yml tests/plugin.spec.ts
git commit -m "feat: add Cordis doctor tool"
```

## Task 9: Verify packed installation, Windows shells, privacy, and publication docs

**Files:**

- Create: `tests/package-smoke.spec.ts`
- Create: `.github/workflows/ci.yml`
- Create: `README.md`
- Create: `README.zh.md`
- Create: `LICENSE`
- Modify: `package.json`

- [ ] **Step 1: Write the failing packed-artifact smoke test**

The test runs `pnpm pack --pack-destination <temp>`, inspects the tarball file list, installs it into a clean temporary npm project, and executes the installed `dsh-doctor` with PATH excluding DSH. Assert exit 1, a `command.dsh.missing` finding, no file below the fake DSH_HOME changes, and the tarball contains only declared `files` plus npm metadata.

Add a second smoke that creates a temporary DSH profile, runs `dsh plugin --profile doctor add <tarball>`, verifies the bundle layer appears in `dsh --profile doctor --dump-config`, then removes it and verifies the layer disappears. Skip this second smoke with an explicit message when `dsh` is not available; GitHub Actions installs the verified DSH version before running it.

- [ ] **Step 2: Run the smoke and verify the expected failure**

Run: `corepack pnpm build && corepack pnpm test -- tests/package-smoke.spec.ts`

Expected: the CLI smoke passes; the bundle smoke fails until packed exports and installation details are corrected.

- [ ] **Step 3: Add Windows CI**

Create one `windows-latest` workflow with a Node matrix of `22.19.0` and `24.x`. Run `corepack enable`, `pnpm install --frozen-lockfile`, `pnpm run check`, `pnpm run build`, `pnpm pack`, the CLI through both `powershell.exe -NoProfile` and `pwsh -NoProfile`, and the bundle smoke after installing `@deepseek-ai/dsh@0.1.0-rc.8`. Upload the Markdown sample report and packed tarball as workflow artifacts; do not upload a real user report.

- [ ] **Step 4: Write consumer documentation and license**

The English and Chinese READMEs must have matching sections: What it checks, Install, CLI, Cordis plugin, Report and exit codes, Privacy, Compatibility, Limitations, Development, and Uninstall. Document npm/tarball installation only; state that direct GitHub source installs are unsupported because the package intentionally ships no `prepare` script. Mark the project unofficial, Windows-first, read-only with respect to DSH/system configuration, and telemetry-free. Include the exact seven accepted failure examples and the symlink/alias/profile limitations.

Use the MIT license text with copyright `2026 xianfanwindy`.

- [ ] **Step 5: Run the complete release evidence**

Run:

```powershell
corepack pnpm run check
corepack pnpm run build
corepack pnpm pack
git diff --check
```

Expected: all tests and coverage thresholds pass, build emits `lib/index.js`, `lib/cli.js`, `lib/plugin.js` plus declarations, `pnpm pack` succeeds, and whitespace check is clean.

- [ ] **Step 6: Inspect the tarball, commit, and push**

Run `corepack pnpm pack --dry-run` and confirm no source fixture, credential file, `.env`, or test artifact is present.

```powershell
git add -- package.json pnpm-lock.yaml tests/package-smoke.spec.ts .github/workflows/ci.yml README.md README.zh.md LICENSE
git commit -m "docs: prepare Windows doctor release"
git remote add origin https://github.com/xianfanwindy/dsh-doctor-windows.git
git push -u origin main
```

Do not publish to npm or create the official Discussion entry in this task. Those are separate external actions requiring explicit user authorization after GitHub Actions passes on the pushed commit.

## Plan completion checklist

- The CLI remains usable when `dsh` is missing or broken, and no Cordis import is reachable from the CLI entry graph.
- All target plugin code is loaded only by `src/plugin.ts`; diagnostic checks resolve manifests and modules without importing user packages.
- Only `src/cli.ts` can write a durable report; only `src/checks/windows.ts` receives the isolated temporary write capability.
- Every renderer and the plugin accept `SanitizedReport`, never `DiagnosticReport`.
- Stable check IDs, severity mapping, exit codes, report schema, seven failure fixtures, and privacy sentinels match the approved Agent Note.
- Windows CI verifies Node 22.19 and 24, PowerShell 5.1 and 7, packed CLI execution, and real `dsh plugin` add/remove behavior.
- npm publishing and the official plugin Discussion remain unperformed until separately authorized.
