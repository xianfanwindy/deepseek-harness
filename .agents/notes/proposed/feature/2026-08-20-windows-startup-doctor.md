# Agent Note: Windows-first startup doctor for DSH

Status: proposed

English | [中文](2026-08-20-windows-startup-doctor.zh.md)

## Problem

Windows users can encounter a DSH startup failure before any Cordis plugin, model-facing tool, or Web interface becomes available. The visible error may originate from PowerShell command resolution, an unsupported Node.js runtime, a stale installation shim, an unreadable Harness home, an invalid profile manifest, a broken package link, or an invalid Cordis patch. Diagnosing these failures currently requires manual inspection across several independent files and executables.

An ordinary Cordis plugin cannot diagnose the most important case because its code loads only after the launcher and target profile have progressed far enough to mount plugins. A useful diagnostic package must run independently of DSH while retaining a real DSH integration for users whose installation can boot.

The diagnostic result must also be safe to share. Startup errors and configuration paths may expose usernames, credentials, URLs, or environment values. A report generator that copies raw configuration or subprocess output would create a new disclosure risk.

## Proposal

Publish an unofficial Windows-first package named `dsh-doctor-windows`. The package provides an independent `dsh-doctor` CLI and a thin Cordis plugin. Both entries call one diagnostic core; the core has no Cordis dependency and does not require a working DSH installation.

The CLI is the primary entry. It inspects the Windows bootstrap chain, Harness home, and an optional profile without loading target plugins. The Cordis entry registers a `dsh_doctor` tool that exposes the same findings after DSH can boot. The tool returns results to the active session and cannot write a report file.

The package is read-only with respect to DSH_HOME, profiles, PATH, the Registry, ACLs, and installed packages. A Windows filesystem capability check may create, rename, and remove one private directory below the operating-system temporary directory. The CLI writes a durable report only when the user supplies `--output`.

Version 1 supports Windows 10 and Windows 11, PowerShell 5.1 and PowerShell 7, and a `dsh` command installed on PATH. It does not support macOS, Linux, automatic repair, plugin installation, remote telemetry, report upload, or a GUI.

## Package architecture

The package has four internal responsibilities:

- The CLI parses arguments, resolves the diagnostic target, renders the selected format, and maps findings to an exit code.
- The diagnostic core runs checks and returns structured findings without rendering or writing files.
- The redaction and report layer converts collected evidence into one sanitized intermediate result consumed by terminal, Markdown, and JSON renderers.
- The Cordis plugin converts optional tool arguments into a core request and returns the sanitized result without adding diagnostic behavior.

Each finding has a stable `checkId`, severity, conclusion, sanitized evidence, and manual remediation. The severity values are `BLOCKER` for a confirmed startup-preventing condition, `WARNING` for a material risk or incomplete check, `INFO` for relevant context, and `PASS` for a successful check.

The core does not import or execute a package referenced by the target profile. It may run bounded, known commands such as `dsh --version`, recording their exit code and sanitized stderr. It does not run `dsh --dump-config` by default because profile initialization and module-fallback healing can mutate the Harness home.

## Diagnostic checks

The Windows command checks resolve every `dsh`, `node`, and `pnpm` candidate visible through PATH, identify the command PowerShell selects, verify that the target exists, and detect stale or competing `.ps1`, `.cmd`, and executable entries. They report an Execution Policy that blocks the selected PowerShell shim.

The runtime checks verify the detected DSH installation's declared Node.js range rather than embedding an unversioned assumption. For the current design baseline, DSH requires `^22.19.0 || >=24.0.0`. They compare the command version with the resolved installation metadata and verify required entry files or built artifacts without importing them.

The Harness-home checks resolve an explicit `--dsh-home`, then `$DSH_HOME`, then `~/.dsh`. They verify path kind, reachability, and read access; list discovered profiles when no profile is selected; and parse the selected profile's `package.json`, `dsh.profile.bundles`, profile `cordis.patch.yml`, and home `cordis.patch.yml`. An empty or comments-only Cordis patch is a blocker because it does not parse as the required list.

The module checks resolve each external bundle from the installation and profile anchors, verify its manifest and declared `dsh.bundle.patch`, and verify the referenced patch and package entry files. They detect missing or broken links below profile `node_modules` without repairing them.

The Windows filesystem checks report broken junction and symbolic-link targets, target-directory read denial, unusually long paths, UNC or network homes, and known synchronized-directory locations. Only an observed access or resolution failure is a blocker; location heuristics remain warnings.

## CLI and report contract

The initial command interface is:

```powershell
npx dsh-doctor-windows
npx dsh-doctor-windows --profile web
npx dsh-doctor-windows --profile web --format markdown --output .\dsh-doctor-report.md
npx dsh-doctor-windows --profile web --format json
```

The supported options are `--profile <name>`, `--dsh-home <path>`, `--format terminal|markdown|json`, `--output <path>`, `--no-color`, `--verbose`, `--version`, and `--help`. Without `--profile`, the CLI checks the bootstrap chain and Harness home and lists discovered profiles without selecting one implicitly.

Exit code `0` means no blocker was found, `1` means at least one blocker was found, and `2` means invalid CLI arguments or failure to initialize the doctor itself. One failed check becomes a warning and does not abort unrelated checks.

Markdown and terminal reports contain a severity summary, environment versions, the sanitized target, grouped findings, manual remediation, and explicit limitations. JSON adds `schemaVersion` and stable `checkId` values for automation. All renderers consume the same sanitized intermediate result.

## Data handling

The doctor never reads the contents of `.credentials.yaml` or `.env`. It reports only whether an `.env` file exists. It parses profile manifests and Cordis patches but does not reproduce their source text; syntax findings carry only a sanitized path, line, column, and error category.

Redaction replaces the user home, Harness home, and temporary root with stable placeholders. It removes URL user information, query strings, and fragments; values associated with credential-like keys; recognized authorization forms; and high-entropy values in captured stderr. Report renderers never receive the raw collection result.

The package performs no network request and contains no telemetry. A user may inspect the local report before sharing it, and the report states that redaction reduces rather than eliminates disclosure risk.

## Distribution and compatibility

Development and releases live in a separate `xianfanwindy/dsh-doctor-windows` repository. The project publishes packed artifacts and, after name availability is verified, an npm package. The repository uses the `dsh-plugin`, `deepseek-harness`, and `windows` topics and identifies itself as unofficial in its README and official plugin-category Discussion entry.

Because DSH is pre-release software, each doctor release records the DSH versions tested by its CLI and Cordis entry. An untested version produces a compatibility warning. The Cordis-facing dependencies use peer dependencies where required so installation does not create a second copy of a DSH or Cordis API package.

## Alternatives considered

**Ship only a standalone CLI.** This is the smallest reliable startup diagnostic, but it is a companion utility rather than a complete DSH plugin and cannot expose the same result inside a recovered session.

**Ship only a recovery profile.** A minimal profile integrates more deeply with DSH, but it cannot diagnose a missing launcher, unsupported Node.js runtime, broken installation, or profile loader failure because those conditions prevent the recovery profile from starting.

**Patch the official launcher.** Built-in diagnostics could reuse private loader behavior, but the public contribution path accepts independent plugins rather than external core changes. Coupling the doctor to private loader code would also make it unavailable when the installed launcher itself is broken.

**Apply automatic repairs.** Editing PATH, ACLs, manifests, links, or plugin installations would turn evidence collection into a destructive system-management tool. Version 1 provides specific manual remediation and leaves every mutation under user control.

## Acceptance criteria

- The packed CLI runs on a clean Windows host when `dsh` is absent and returns a blocker instead of crashing.
- Fixtures cover a missing command, unsupported Node.js version, stale or competing shim, invalid profile JSON, empty Cordis patch, missing bundle artifact, and broken junction.
- Terminal, Markdown, and JSON reports exclude sentinel usernames, paths, URL credentials, tokens, environment secrets, and high-entropy stderr values.
- A default run leaves DSH_HOME, profiles, PATH, Registry, ACLs, and installed packages byte-for-byte unchanged; any filesystem capability probe is confined to a private temporary directory that is removed afterward.
- Windows integration tests exercise PowerShell 5.1 and PowerShell 7 invocation behavior, while package smoke tests install and run the packed artifact from a clean temporary directory.
- The Cordis bundle installs and removes through `dsh plugin`, registers `dsh_doctor` on a tested DSH version, and returns the same stable finding IDs as the CLI for equivalent inputs.
- The README documents installation, removal, privacy behavior, compatibility, limitations, and representative failure reports without claiming exhaustive diagnosis.

## Risks

DSH profile and package formats may change during the pre-release period. Version-scoped rules and compatibility warnings reduce false conclusions, but supporting a new DSH release may require a doctor update.

Static module resolution cannot reproduce every loader behavior without executing code. The report must distinguish confirmed blockers from incomplete checks and must not present a warning as proof of the startup cause.

Redaction cannot prove that arbitrary diagnostic text contains no private information. Minimal collection, a single sanitized intermediate representation, sentinel regression tests, and explicit review guidance reduce but do not remove this risk.

Windows path, shim, and permission behavior varies across local disks, network shares, managed devices, and synchronized folders. Heuristics remain warnings unless a direct operation establishes the failure.
