# agent-config

> Unified, version-controlled personal agent configuration, engineering rules, MCP servers, plugins, and curated skills bootstrap pack for Codex, Claude Code, OpenCode, Gemini CLI and Antigravity.

<p align="left">
  <a href="README.md">English</a> ·
  <a href="README.zh-CN.md">简体中文</a>
</p>

---

## Overview

`agent-config` provides a decoupled, reproducible configuration framework for multi-agent development environments. Instead of maintaining monolithic, tool-specific configuration files on every machine, agent behavior is separated into five layers:

1. **Global Rules Layer** (`global/AGENTS.md`): Universal engineering principles, non-negotiables, task execution modes, and safety boundaries.
2. **User Context Layer** (`global/USER_CONTEXT.md.template`): Long-term user orientation, engineering preferences, and working styles, isolated from transient project states.
3. **Project Template Layer** (`global/templates/`): Modular starting points for general software projects and specialized domains such as robotics and embodied AI.
4. **Agent Adapter Layer** (`per-agent/`): Tool-specific configuration and MCP templates with no hardcoded credentials or machine-dependent paths.
5. **Capability Management Layer** (`bin/agentctl`): One canonical skill store, one writer, and per-agent projections for skills, MCP servers, and plugins.

```
                  +-----------------------------------+
                  |        global/AGENTS.md          |  Shared rules & non-negotiables
                  +-----------------------------------+
                                    |
                  +-----------------------------------+
                  |      ~/.codex/USER_CONTEXT.md    |  Long-term engineering profile
                  +-----------------------------------+
                                    |
       +----------------------------+----------------------------+
       |                                                         |
       v                                                         v
+-----------------------------+           +---------------------------------------------+
| global/templates/           |           | per-agent/                                  |
| ├── project-AGENTS.md       |           | ├── codex.config.toml.template              |
| └── robotics-AGENTS.md      |           | ├── claude.settings.json.template           |
+-----------------------------+           | ├── claude.mcp.json.template                |
                                          | ├── opencode.jsonc.template                 |
                                          | └── antigravity.mcp_config.json.template    |
                                          +---------------------------------------------+
                                    |
                                    v
                  +-----------------------------------+
                  |      bin/agentctl                |  Single writer for skills/MCP/plugins
                  +-----------------------------------+
                                    |
                  +-----------------------------------+
                  |   ~/.agents/skills/<name>        |  Canonical copy (hardlinked out)
                  +-----------------------------------+
```

---

## Agent Support Matrix

| Agent | Target Config Path | Integration Method | Key Features |
| :--- | :--- | :--- | :--- |
| **Codex** | `~/.codex/config.toml` | Native config + local `auth.json` | Custom provider, reasoning effort control, bundled plugins |
| **Claude Code** | `~/.claude/settings.json`<br>`~/.claude/mcp.json` | Merged settings + symlinked `CLAUDE.md` | Non-destructive JSON merge, hardware safety deny list, MCP baseline |
| **OpenCode** | `~/.config/opencode/opencode.jsonc` | Native config | CANN toolchain plugins, remote RAG retrieval integration |
| **Gemini CLI / Antigravity** | `~/.gemini/config/GEMINI.md`<br>`~/.gemini/config/mcp_config.json` | Global rule deployment + MCP baseline | Core MCP servers, skill consumption via `skills.json` |

---

## Directory Structure

```text
.
├── global/
│   ├── AGENTS.md                  # Unified personal engineering rules (§§1–13)
│   ├── USER_CONTEXT.md.template   # Long-term user context template
│   └── templates/
│       ├── project-AGENTS.md      # Template for standard software projects
│       └── robotics-AGENTS.md     # Template for robotics/CAN/ROS2/LeRobot projects
├── per-agent/
│   ├── codex.config.toml.template
│   ├── claude.settings.json.template
│   ├── claude.mcp.json.template
│   ├── opencode.jsonc.template
│   └── antigravity.mcp_config.json.template
├── skills/
│   ├── manifest.yaml              # Declarative registry of upstream skill sources
│   ├── curated.txt                # Whitelist of active, verified skills
│   └── agent-config-manager/      # The skill that teaches an agent to use agentctl
├── bin/
│   └── agentctl                   # Single-writer CLI for skills, MCP and plugins
├── tests/
│   └── test_agentctl.py           # Isolated tests using a temporary HOME
├── install.sh                     # Interactive bootstrap script
├── verify.sh                      # Secret scanning and installation validation
├── LICENSE                        # MIT License
├── README.md                      # English documentation
└── README.zh-CN.md                # Chinese documentation
```

---

## Quick Start

### 1. Installation

On a new development machine:

```bash
git clone https://github.com/MacroBright/Agent_configuration.git ~/agent-config
cd ~/agent-config
./install.sh
```

`install.sh` performs the following steps interactively:

- Detects installed agent environments (`Codex`, `Claude Code`, `OpenCode`, `Gemini CLI`).
- Creates timestamped backups (`*.bak-YYYYMMDD`) before modifying any existing configuration.
- Prompts for environment variables (model name, base URLs, API keys, vault paths).
- For **Claude Code**: performs a non-destructive merge, retaining custom environment variables and plugins, computing the union of `deny`/`ask` permissions, and adding missing MCP servers without overwriting existing ones.
- For **Gemini CLI / Antigravity**: provisions `mcp_config.json` and points `skills.json` at the canonical skill store.
- Installs `agentctl` at `~/.local/bin/agentctl` and installs `agent-config-manager` into the canonical skill store.
- Writes secrets exclusively to local files such as `~/.codex/auth.json` (`chmod 600`), ensuring credentials never enter git tracking.

### 2. Verification

After installation, or before committing changes, run:

```bash
./verify.sh
```

The verification script checks:

- **Secret Scanning**: Regex scan for leaked API keys, tokens, and private keys across the repo.
- **Repository Integrity**: Validates the presence and structure of all required templates, scripts, and manager files.
- **Agent Sanity Checks**: Verifies `AGENTS.md` placement, Claude JSON validity, `permissions.deny` rules, and Gemini/Antigravity configuration.
- **Skill Discovery**: Confirms that whitelisted skills have a valid `SKILL.md` and that projections resolve correctly.

---

## Capability Management

`agentctl` is the only component that installs, enables, disables, updates, or removes capabilities. It keeps one canonical copy under `~/.agents/skills/<name>`, projects that copy into each agent, and keeps MCP and plugin operations behind the same command surface. The repository records rules, templates, and the manager itself; it does not vendor third-party skills or secrets.

| Area | Source of Truth | Write Path |
| --- | --- | --- |
| Skills | `~/.agents/skills/<name>` | Hardlink projections plus one canonical copy |
| MCP | `~/.agents/agentctl/mcp.json` | Merged into each agent's native config |
| Plugins | Each agent's native inventory | Delegated to each agent's CLI |
| Instructions | This repository (`global/`, `per-agent/`) | Installed by `install.sh` |

### Skills

```bash
agentctl status                  # canonical count, links, duplicates
agentctl doctor                  # broken links, conflicts, duplicate copies
agentctl list                    # skills and the agents that can see them

agentctl install <path-or-git-url> [--name NAME] [--subpath skills] [--agent all]
agentctl enable  <name> --agent codex
agentctl disable <name> --agent claude
agentctl update  <name>          # or --all
agentctl remove  <name>          # dry-run; add --apply to execute
agentctl adopt                   # dry-run plan to converge existing copies
```

- `disable` removes one agent's projection only; the canonical copy stays.
- `update` works through the shared inode, so every enabled agent sees the new content immediately.
- `adopt` converges skill copies created by other tools. It never overwrites a differing canonical copy; conflicts are reported.
- If a hardlink is impossible (for example, a different filesystem), the fallback is a copy and `status` reports it as such.
- Gemini is a consumer rather than a projection: its `skills.json` points at the canonical directory, so no second tree is created.

### MCP

```bash
agentctl mcp list
agentctl mcp add <name> '{"command":"npx","args":["-y","pkg"]}'
agentctl mcp add <name> '{"url":"https://example.com/mcp"}'
agentctl mcp sync [--agent all]
agentctl mcp adopt
agentctl mcp enable  <name> --agent claude [--apply]
agentctl mcp disable <name> --agent claude [--apply]
agentctl mcp remove  <name> [--agent all] [--apply]
agentctl mcp duplicates [--json] [--all]
```

- `enable` / `disable` change one agent only; the registry entry and other agents stay untouched.
- Both are dry-run by default; add `--apply` to rewrite the target agent's config.
- `remove` deletes the registry entry itself, so prefer `disable` for ordinary de-duplication.
- `duplicates` groups definitions by Docker image, `uvx`/`npx` package, local script, or HTTP endpoint. It reports same-agent duplicates and cross-agent version drift as warnings, and cross-agent name/service variants as notes. It never prints env or header values.

Claude and Gemini use merged JSON. Codex uses a marked TOML block, so handwritten MCP entries are preserved. OpenCode is read-only for now because rewriting JSONC would drop comments. Secret-looking values are stored as `${ENV_NAME}`; the registry never contains the literal token.

### Plugins

```bash
agentctl plugin list [--json]
agentctl plugin install <selector> --agent <agent> [--apply]
agentctl plugin update [selector] --agent <agent> [--apply]
agentctl plugin uninstall <selector> --agent <agent> [--apply]
agentctl plugin enable|disable <selector> --agent claude [--apply]
```

Plugin writes are dry-run by default and only accept one `--agent` at a time. Capabilities differ by ecosystem:

| Agent | list | install | update | uninstall | enable/disable |
| --- | --- | --- | --- | --- | --- |
| Claude Code | yes | yes | yes | yes | yes |
| Codex | yes | yes | marketplace refresh | yes | no |
| OpenCode | yes | yes | yes (`--force`) | no | no |
| Gemini CLI | yes | no | no | no | no |

Unsupported actions exit with code `2`; they are capability gaps, not failures to retry. Plugin caches are not hardlinked across agents. Each ecosystem has its own manifest and update lifecycle, so the only safe deduplication is at the decision level: inventory first, avoid installing the same function in several agents.

### Let an agent manage it

The repository ships `skills/agent-config-manager`, a skill that tells an agent to use `agentctl` and never edit skill directories by hand. `install.sh` installs it into the canonical store and enables it for every detected agent.

With Codex, for example:

- "把这个 skill 只启用给 Claude，Codex 不需要"
- "盘点所有 agent 的 MCP，合并重复项"
- "更新所有 git 来源的 skill，先给我看计划"

The skill enforces dry-run-first for destructive operations, secret masking, and the capability matrix above.

### Coexistence

- **cc-switch** should only switch providers and models. If its skill sync stays enabled, use `skillSyncMethod=symlink` with `skillStorageLocation=unified`; `copy` and `auto` create competing duplicates. `verify.sh` reports the current values.
- **HarnessKit** is not a dependency of this setup. If installed separately, use it only for read-only inventory and audit.
- Do not run two tools that sync skills at the same time.

---

## Multi-Agent Collaboration Workflow (Decoupled)

To keep solo agent sessions fast, clean, and token-light, the multi-agent orchestration framework (blackboards, atomic task locks, dispatch primitives, adversarial verification subagents, PreCompact hooks, tmux orchestration, and `coagent audit --watch` watchdog) has been decoupled into a dedicated repository:

- **[`MacroBright/coagent_workflow`](https://github.com/MacroBright/coagent_workflow)**

Install it independently whenever you need multi-agent orchestration on complex projects.

---

## Coding & Testing Standards

All code generation, editing, and test authoring across agents must adhere to the following baseline engineering standards. In legacy codebases with established CI or linter rules, existing project conventions take precedence; all new code and refactors default strictly to these standards.

1. **Python Guidelines & Unit Testing**:
   - **Coding Style**: Strict adherence to [Python PEP 8](https://pep8.org/): four-space indentation, clear `snake_case` functions and variables, `CamelCase` classes, and grouped imports. Projects should use `flake8`, `black`, `ruff`, or `isort` as configured.
   - **Unit Testing**: Strict adherence to [pytest](http://www.pytest.org/en/latest/): `test_*.py` discovery, native `assert` introspection, `@pytest.fixture` for setup/teardown and dependency injection, and `@pytest.mark.parametrize` for boundary coverage.
2. **C++ Guidelines & Unit Testing**:
   - **Coding Style**: Strict adherence to [Google C++ Coding Guidelines](http://google.github.io/styleguide/cppguide.html): self-contained headers, standardized include ordering, RAII memory management with smart pointers, no raw `new`/`delete`, `kConstant` naming, `member_variable_` suffixes, and a Google-based `.clang-format`.
   - **Unit Testing**: Strict adherence to [Googletest Primer](https://github.com/google/googletest/blob/master/googletest/docs/primer.md): `TEST` for independent tests and `TEST_F` with `testing::Test` fixtures for shared state, non-fatal `EXPECT_*` checks versus fatal `ASSERT_*` guards, `EXPECT_NEAR`/`EXPECT_FLOAT_EQ` for floating-point comparisons, integrated with CTest via CMake `gtest_discover_tests`.
3. **Other Programming Languages (Respective Google Style Guides)**:
   - Other languages do not blindly adopt C++ conventions; each adheres to its own Google Style Guide. See the [Google Open Source Style Guides (zh)](https://github.com/zh-google-styleguide/zh-google-styleguide) and the [official index](https://google.github.io/styleguide/).
   - **C**: Google C/C++ subset style with self-contained headers, boundary defense, memory safety, and clear error return codes.
   - **Shell / Bash**: [Google Shell Style Guide](https://google.github.io/styleguide/shellguide.html): `#!/usr/bin/env bash`, `set -euo pipefail`, mandatory `local` variables in functions, and robust quoting.
   - **TypeScript / JavaScript**: [Google TypeScript/JavaScript Style Guide](https://google.github.io/styleguide/tsguide.html): explicit types, `const` over `let`, no `var`, and no indiscriminate `any`.
   - **Go and others**: Respective Google Style Guides and idiomatic formatters such as `gofmt`.

---

## Domain Templates

### Standard Project (`global/templates/project-AGENTS.md`)

Designed for general application engineering. Defines project scope, technology stack, build and test commands, formatting standards, and verification criteria.

### Robotics & Embodied AI (`global/templates/robotics-AGENTS.md`)

Designed for physical system development. Enforces strict engineering guardrails:

- **Layer Isolation**: Five-layer architecture (hardware → driver → control → ROS2 → AI policy); direct cross-layer bus writes are prohibited.
- **Real-Time Safety**: Zero dynamic memory allocation (`malloc`, `new`, `std::vector::resize`) in high-frequency control loops; mandatory CAN DLC/CRC verification and a 50 ms watchdog timeout.
- **Kinematic Standards**: Strict SI units (radians, rad/s, Nm, N, m); software limit saturation clamping; singularity damping (DLS).
- **Asynchronous Policy Inference**: Isolates LeRobot neural-network compute from real-time control threads; applies action-chunk smoothing and safety-envelope interception.
- **Hardware Safety Protocol**: Mandates a five-step validation ladder (`vcan0` → simulation → unpowered dry-run → low-speed test → explicit human signoff).

---

## Skills Architecture

Skills are managed as a single canonical store with declarative sources:

- `skills/manifest.yaml` tracks upstream repositories and sources.
- `skills/curated.txt` defines the whitelist of active skills. Third-party skill code is not vendored into this repository.
- `~/.agents/skills/` is the canonical store, kept flat for cross-agent discoverability.
- `agentctl` projects each skill into Codex, Claude Code, and OpenCode as hardlinks. Gemini reads the canonical directory directly.
- Enabling or disabling a skill for one agent only changes that agent's projection; it never duplicates content.
- `agent-config-manager` is the operational playbook for agents managing this setup.

---

## Security Model

1. **Zero Secret Storage**: No plaintext API keys, tokens, or credentials are saved in this repository.
2. **Path Abstraction**: Machine-specific paths use `{{PLACEHOLDER}}` tokens rendered at installation time.
3. **Secret-Aware MCP Registry**: Secret-looking MCP values are stored as `${ENV_NAME}` references rather than literal tokens.
4. **Destructive Action Prevention**: Permission policies block destructive shell commands (`rm -rf *`, `dd`, `mkfs`) and unverified hardware writes (`openocd`, `jlink`, `dfu-util`).
5. **Automated Audit**: `verify.sh` scans for credential patterns and installation drift before changes are pushed.

---

## Development

```bash
python3 -m unittest discover -s tests -v
bash -n install.sh
bash -n verify.sh
./verify.sh
```

The tests use a temporary `HOME` and mock agent CLIs, so they do not touch real configuration or installed skills.

---

## License

MIT License. Referenced third-party skills, plugins, and marketplaces remain subject to their respective upstream licenses.
