# AGENTS.md

Guidance for AI assistants working in this repository. **Before working in a folder, plugins included, read its `AGENTS.md` and those of the folders above it,** if your tool has not loaded them already.

## What this repo is

DrsXrTestProject is the UE 5.8 host project for developing and testing **DrsXrFramework**, an XR framework (Meta Quest over Link and standalone Android), included as a submodule at `Plugins/DrsXrFramework`. Almost all real code is there; this repo holds content, config and an empty game module. **For the framework's architecture and layer rules, see `Plugins/DrsXrFramework/AGENTS.md`.**

- `Plugins/MetaXR` is the private MetaXR fork, a submodule on its `drs` branch ([DrStevenWright/MetaXR](https://github.com/DrStevenWright/MetaXR)). Clones without access don't fetch it, and everything builds and runs without it. The `.uproject` lists `OculusXR` disabled by default (enable it there or in the editor's Plugins window) and `Optional`, so an enabled entry is skipped when the fork is missing. It is integrated with DrsXrFramework's XR arbiter, so its modules load only when the arbiter picks Meta. DrsXrFramework must never depend on it.
- `Plugins/PICOOpenXR` is the private PICO OpenXR fork, a submodule on its `drs` branch ([DrStevenWright/PICOOpenXR](https://github.com/DrStevenWright/PICOOpenXR)). Like MetaXR, clones without access don't fetch it, and the `.uproject` lists `PICOOpenXR` disabled by default and `Optional`. It is integrated with the XR arbiter, so its modules load only when the arbiter picks Pico. DrsXrFramework must never depend on it. How the fork is kept is in [`Plugins/PICOOpenXR/README.md`](Plugins/PICOOpenXR/README.md).
- `Plugins/DrsXrTestContent` is the content plugin for the test and showroom maps, a submodule ([DrStevenWright/DrsXrTestContent](https://github.com/DrStevenWright/DrsXrTestContent)), used only by this project. Its source files stay outside git, in a `DrsAssets` folder next to the project; its own `AGENTS.md` has the asset rules.
- **DrsXrFramework must never depend on this project**, including its dev-only tooling such as the MCP editor plugins.
- The project enables only `DrsCore`, which enables the rest of the framework through its `.uplugin`. The `.uproject` also enables two kinds of dev-only editor tooling: the MCP editor plugins (`ModelContextProtocol`, `AllToolsets`, `Terminal`), which bring in GameFeatures, which is why `DefaultGame.ini` scans `GameFeatureData` assets; and the experimental `AIAssistant` plugin.
- `Config/DefaultEngine.ini` sets `/DrsCore/BP_DrsGameMode` as the global game mode and `/DrsCore/BP_DrsGameInstance` as the game instance, and holds the XR rendering and Android/Quest packaging settings, with `Config/Android/AndroidEngine.ini`. Comments there say which ones the framework depends on, and why; keep them when you change a setting. Only the package and display names are this project's own.

## Commands

From the project root in PowerShell. Bootstrap fetches submodules, finds the engine from `EngineAssociation` (launcher install or registered source build), generates project files and builds `DrsXrTestProjectEditor` Win64 Development. Options: `-EngineDir <path>`, `-SkipSubmodules`, `-ProjectFile <path>`.

```
powershell -ExecutionPolicy Bypass -File Plugins/DrsXrFramework/Tools/Bootstrap.ps1 -Build
```

To rebuild without regenerating project files:

```
& "<EngineDir>\Engine\Build\BatchFiles\Build.bat" DrsXrTestProjectEditor Win64 Development -Project="<root>\DrsXrTestProject.uproject" -WaitMutex
```

The framework's check commands are under Commands in `Plugins/DrsXrFramework/AGENTS.md`, and its test command is in `Plugins/DrsXrFramework/ProjectRules/Testing.md`; use `DrsXrTestProject.uproject` as the host, and run the checks inside `Plugins/DrsXrFramework`.

## Conventions

The shared conventions are [DevConventions](https://github.com/DrStevenWright/DevConventions), a submodule at `Conventions/`, with the brand values in [`Branding.json`](Branding.json). New conventions go there unless they name something only this project has; see "Where a new rule goes" in [`Conventions/README.md`](Conventions/README.md). Ask when unsure.

- **Code style:** [`Conventions/UnrealCpp.md`](Conventions/UnrealCpp.md). In short: Epic's standard with the `Drs` prefix, except that arguments and locals are camelCase with no `b`, and every code file starts with the MIT copyright line.
- **Assets:** [`Conventions/UnrealAssets.md`](Conventions/UnrealAssets.md). In short: Epic's type prefixes (`BP_`, `M_`, `T_`), no `Drs` in an asset name, except a Blueprint named for its parent class (`BP_DrsPawn` for `ADrsPawn`).
- **Git:** [`ProjectRules/GitWorkflow.md`](ProjectRules/GitWorkflow.md), which builds on [`Conventions/GitWorkflow.md`](Conventions/GitWorkflow.md). In short: Conventional Commits (`feat(core): summary`), no breaking-change markers while the framework's major version is 0, no AI attribution, squash merges. Framework changes go in the submodule first, with their own PR; the pointer here moves only after that PR merges, to its squash commit on DrsXrFramework `main`.

## The MetaXR fork

How the fork is kept (its `main` and `drs` branches, `DRS:` patches and Meta upgrades) is in [`Plugins/MetaXR/README.md`](Plugins/MetaXR/README.md). In short: every change on `drs` carries a `DRS:` comment, patches are squash merged, and Meta's releases are merged with a merge commit; after an upgrade, update the submodule pointer here.

With DrsXrFramework:

- The fork never loads OVRPlugin (a `DRS:` patch in `FOculusXRHMDModule::PreInit`), since it runs on Epic's OpenXR only (`XrApi=NativeOpenXR`).
- `OculusXRShaders` is its unarbitrated module that maps its shader directory (see "Vendor shaders" in `Plugins/DrsXrFramework/Platform/DrsXrPlatform/AGENTS.md`).
- It doesn't set the Android manifest entries that DrsXrPlatform's `DrsXrPlatform_UPL.xml` adds.

## Tooling

- **The editor's MCP server** is at `http://127.0.0.1:8000/mcp`, for any MCP client, and reachable only while the editor runs.
- **Editor Python** can be run through any tool that offers it, such as Rider's MCP server.

### Skills

Step-by-step instructions for recurring tasks, each a `SKILL.md` in the open skill format. If your tool doesn't list them itself, read the file when the task fits.

| Skill | Use it to |
|---|---|
| [`drs-asset-find`](.claude/skills/drs-asset-find/SKILL.md) | Find candidate assets for a test or showroom map and make a shortlist |
| [`drs-asset-fetch`](.claude/skills/drs-asset-fetch/SKILL.md) | Download the chosen asset's source files |
| [`drs-asset-generate`](.claude/skills/drs-asset-generate/SKILL.md) | Build a new asset from a script, when none is suitable |
| [`drs-asset-prepare`](.claude/skills/drs-asset-prepare/SKILL.md) | Import an asset into DrsXrTestContent and make it Quest-ready |
| [`drs-asset-record`](.claude/skills/drs-asset-record/SKILL.md) | Record an asset's licence |
| [`sync-xr-project`](.claude/skills/sync-xr-project/SKILL.md) | Carry shared changes to DrsXrProject, or check the two projects for drift |

### Claude Code

The `unreal-mcp` plugin connects Claude Code to the editor's MCP server. `.claude/settings.json` enables it from the `drs-claude-tools` marketplace ([DrStevenWright/DrsClaudeTools](https://github.com/DrStevenWright/DrsClaudeTools)). It shows as `plugin:unreal-mcp:unreal-mcp`, its tools are `mcp__plugin_unreal-mcp_unreal-mcp__*`, and it connects by itself when the editor starts after the session; if not, press Reconnect on Unreal MCP under Connectors (`/mcp` in a terminal session). Don't add `unreal-mcp` back to a project `.mcp.json`: a project server of the same name hides the plugin's and can't be reconnected in a running session.
