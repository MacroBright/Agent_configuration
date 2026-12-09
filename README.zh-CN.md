# agent-config

> 个人跨 Agent（Codex、Claude Code、OpenCode、Gemini CLI、Antigravity）一键开荒整合包：统一规则、配置模板、MCP 服务、插件与精选 Skills 管理。

<p align="left">
  <a href="README.md">English</a> ·
  <a href="README.zh-CN.md">简体中文</a>
</p>

---

## 项目概述

`agent-config` 为多 Agent 开发环境提供分层解耦、可复现的统一配置基础设施。针对多机器、多 Agent 场景下配置文件碎片化、规则冲突、密钥难管理等问题，本仓库采用五层解耦设计：

1. **全局规则层** (`global/AGENTS.md`)：定义跨 Agent 通用的工程原则、非协商条款、任务执行模式与安全红线。
2. **用户上下文层** (`global/USER_CONTEXT.md.template`)：定义长期技术方向、工程偏好与协作风格，独立于具体项目生命周期。
3. **领域模板层** (`global/templates/`)：提供通用软件工程与机器人/具身智能专用领域的项目级规则起点。
4. **工具适配层** (`per-agent/`)：按 Agent 分离配置模板与 MCP 服务，无硬编码路径与密钥。
5. **能力管理层** (`bin/agentctl`)：单一来源的技能库、唯一写入者，以及面向各 Agent 的投影机制，统一管理 skills、MCP 与插件。

```
                  +-----------------------------------+
                  |        global/AGENTS.md          |  跨 Agent 通用规则与非协商条款
                  +-----------------------------------+
                                    |
                  +-----------------------------------+
                  |      ~/.codex/USER_CONTEXT.md    |  用户长期技术上下文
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
                  |      bin/agentctl                |  skills/MCP/插件唯一写入者
                  +-----------------------------------+
                                    |
                  +-----------------------------------+
                  |   ~/.agents/skills/<name>        |  规范副本（以硬链接向外投影）
                  +-----------------------------------+
```

---

## Agent 支持矩阵

| Agent | 目标配置路径 | 部署方式 | 核心特性 |
| :--- | :--- | :--- | :--- |
| **Codex** | `~/.codex/config.toml` | 原生配置 + 本地 `auth.json` | 自定义 Provider、推理深度控制、桌面端插件段 |
| **Claude Code** | `~/.claude/settings.json`<br>`~/.claude/mcp.json` | 增量合并 + 软链 `CLAUDE.md` | 非破坏性 JSON 合并、硬件安全黑名单 (`deny`/`ask`)、MCP 基线 |
| **OpenCode** | `~/.config/opencode/opencode.jsonc` | 原生配置 | CANN 昇腾工具链插件、远程 RAG 检索 MCP 集成 |
| **Gemini CLI / Antigravity** | `~/.gemini/config/GEMINI.md`<br>`~/.gemini/config/mcp_config.json` | 规则分发 + MCP 基线 | 核心 MCP 服务、通过 `skills.json` 消费规范技能库 |

---

## 目录结构

```text
.
├── global/
│   ├── AGENTS.md                  # 跨 Agent 共享的个人通用工程规则（§§1–13）
│   ├── USER_CONTEXT.md.template   # 长期用户上下文模板
│   └── templates/
│       ├── project-AGENTS.md      # 通用新项目规则起点
│       └── robotics-AGENTS.md     # 机器人/具身智能项目专用规则
├── per-agent/
│   ├── codex.config.toml.template
│   ├── claude.settings.json.template
│   ├── claude.mcp.json.template
│   ├── opencode.jsonc.template
│   └── antigravity.mcp_config.json.template
├── skills/
│   ├── manifest.yaml              # 第三方 Skill 来源声明清单
│   ├── curated.txt                # 活跃、已校验的 Skill 白名单
│   └── agent-config-manager/      # 指导 Agent 使用 agentctl 的管理技能
├── bin/
│   └── agentctl                   # skills、MCP、插件唯一写入 CLI
├── tests/
│   └── test_agentctl.py           # 使用临时 HOME 的隔离测试
├── install.sh                     # 交互式一键安装与引导脚本
├── verify.sh                      # 密钥扫描与安装状态校验脚本
├── LICENSE                        # MIT 许可证
├── README.md                      # 英文文档
└── README.zh-CN.md                # 中文文档
```

---

## 快速上手

### 1. 安装与初始化

在新环境或需要同步配置的机器上：

```bash
git clone https://github.com/MacroBright/Agent_configuration.git ~/agent-config
cd ~/agent-config
./install.sh
```

`install.sh` 脚本执行流程：

- 自动检测本机已安装的 Agent 环境（`Codex`、`Claude Code`、`OpenCode`、`Gemini CLI`）。
- 在修改任何现有配置前，自动建立带时间戳的备份文件（`*.bak-YYYYMMDD`）。
- 交互式获取必要环境参数（模型名、Base URL、API Key、本地知识库路径等）。
- **针对 Claude Code**：采用增量合并策略——保留用户既有环境变量与插件，合并 `deny`/`ask` 安全权限规则，仅补充缺失的 MCP 服务，绝不覆盖或删除既有条目。
- **针对 Gemini CLI / Antigravity**：配置 `mcp_config.json`，并将 `skills.json` 指向规范技能库。
- 将 `agentctl` 安装到 `~/.local/bin/agentctl`，并把 `agent-config-manager` 安装进规范技能库。
- 密钥统一写入 `~/.codex/auth.json` 等本地文件（权限锁定为 `chmod 600`），绝不进入 Git 跟踪。

### 2. 状态校验

在完成配置修改或执行 `git push` 前，运行复检脚本：

```bash
./verify.sh
```

该脚本将自动执行以下检查：

- **密钥扫描**：全仓库扫描高熵密钥、Token 及私钥模式（要求 0 命中）。
- **仓库完整性**：校验所有必须的规则、模板、脚本与管理器文件。
- **Agent 安装正确性**：校验 `AGENTS.md` 位置、Claude JSON 语法合法性、`permissions.deny` 规则数及 Gemini/Antigravity 配置状态。
- **技能可发现性**：确认白名单技能均具备合法的 `SKILL.md`，且各 Agent 投影可正确解析。

---

## 能力管理

`agentctl` 是唯一负责安装、启用、禁用、更新与卸载能力的组件。它在 `~/.agents/skills/<name>` 保留一份规范副本，将副本投影到各 Agent，并把 MCP 与插件操作收敛到同一套命令接口。仓库只记录规则、模板与管理器本身，不打包第三方技能或密钥。

| 领域 | 真实来源 | 写入路径 |
| --- | --- | --- |
| Skills | `~/.agents/skills/<name>` | 硬链接投影 + 单一规范副本 |
| MCP | `~/.agents/agentctl/mcp.json` | 合并写入各 Agent 原生配置 |
| 插件 | 各 Agent 原生清单 | 委托给对应 Agent CLI |
| 指令 | 本仓库 (`global/`、`per-agent/`) | 由 `install.sh` 安装 |

### Skills

```bash
agentctl status                  # 规范副本数、链接数、重复项
agentctl doctor                  # 断链、内容冲突、重复副本
agentctl list                    # 技能及各 Agent 可见状态

agentctl install <path-or-git-url> [--name NAME] [--subpath skills] [--agent all]
agentctl enable  <name> --agent codex
agentctl disable <name> --agent claude
agentctl update  <name>          # 或 --all
agentctl remove  <name>          # 默认 dry-run，加 --apply 执行
agentctl adopt                   # 收敛既有副本的 dry-run 计划
```

- `disable` 只移除某个 Agent 的投影，规范副本保留。
- `update` 通过共享 inode 生效，所有已启用 Agent 立即看到新内容。
- `adopt` 收敛其他工具创建的技能副本；遇到内容不同的规范副本绝不覆盖，只报告冲突。
- 若跨文件系统无法建立硬链接，则回退为复制，并由 `status` 明确标记。
- Gemini 是消费者而非投影目标：其 `skills.json` 直接指向规范目录，不产生第二份技能树。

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

- `enable` / `disable` 只改一个 Agent；注册表条目与其他 Agent 保持不变。
- 两者默认 dry-run，加 `--apply` 才写入目标 Agent 配置。
- `remove` 会删除注册表条目本身；日常去重优先用 `disable`。
- `duplicates` 按 Docker 镜像、`uvx`/`npx` 包、本地脚本或 HTTP 端点聚合。同 Agent 重复与跨 Agent 版本漂移作为警告；跨 Agent 名称/服务分发差异作为提示；绝不输出 env 或 header 的值。

Claude 与 Gemini 使用 JSON 合并；Codex 使用带标记的 TOML 区块，手写 MCP 条目会被保留；OpenCode 目前只读，因为重写 JSONC 会丢失注释。疑似密钥的值统一存为 `${ENV_NAME}`，注册表中不会出现真实 Token。

### 插件

```bash
agentctl plugin list [--json]
agentctl plugin install <selector> --agent <agent> [--apply]
agentctl plugin update [selector] --agent <agent> [--apply]
agentctl plugin uninstall <selector> --agent <agent> [--apply]
agentctl plugin enable|disable <selector> --agent claude [--apply]
```

插件写入默认 dry-run，且一次只接受一个 `--agent`。各生态能力不同：

| Agent | list | install | update | uninstall | enable/disable |
| --- | --- | --- | --- | --- | --- |
| Claude Code | 是 | 是 | 是 | 是 | 是 |
| Codex | 是 | 是 | marketplace refresh | 是 | 否 |
| OpenCode | 是 | 是 | 是（`--force`） | 否 | 否 |
| Gemini CLI | 是 | 否 | 否 | 否 | 否 |

不支持的动作以退出码 `2` 结束，表示能力缺失，不应反复重试。插件缓存不做跨 Agent 硬链接去重；各生态有独立清单与更新周期，唯一安全的去重方式是在决策层先盘点、再避免把同一能力重复装进多个 Agent。

### 让 Agent 自己管理

仓库内置 `skills/agent-config-manager`，要求 Agent 通过 `agentctl` 操作，禁止手工编辑技能目录。`install.sh` 会把它安装进规范技能库，并为检测到的每个 Agent 启用。

例如在 Codex 中可以直接说：

- “把这个 skill 只启用给 Claude，Codex 不需要”
- “盘点所有 agent 的 MCP，合并重复项”
- “更新所有 git 来源的 skill，先给我看计划”

该技能强制破坏性操作先 dry-run、密钥脱敏，并遵循上面的能力矩阵。

### 共存规则

- **cc-switch** 只应负责 Provider/模型切换。若保留其技能同步，必须使用 `skillSyncMethod=symlink` 与 `skillStorageLocation=unified`；`copy`/`auto` 会产生竞争性副本。`verify.sh` 会输出当前取值。
- **HarnessKit** 不是本方案的依赖。若单独安装，只用于只读盘点与审计。
- 不要让两个工具同时执行技能同步。

---

## 多 Agent 协作工作流（已解耦）

为保持日常单兵开发的上下文纯净与低 Token 消耗，多 Agent 协作工作流（接力黑板、工单原子锁、调度三原语、对抗门禁子代理、PreCompact 抗失忆钩子、tmux 三工位编排与 `coagent audit --watch` 语义看门狗）已彻底拆分至独立仓库：

- **[`MacroBright/coagent_workflow`](https://github.com/MacroBright/coagent_workflow)**

需要开展复杂多 Agent 协同攻坚时，按需单独安装并按项目显式启用即可。

---

## 代码编写与单元测试规范

跨 Agent 代码生成与重构严格遵循以下基准。既有成熟项目在不冲突前提下尊重既有 CI/Linter 约定，新代码默认遵循：

1. **Python 代码与测试规范**：
   - **编码规范**：遵循 [Python PEP 8](https://pep8.org/)，4 空格缩进，`snake_case` 函数与变量、`CamelCase` 类、导入分层，推荐搭配 `flake8`/`black`/`ruff`/`isort`。
   - **单元测试**：遵循 [pytest 官方规范](http://www.pytest.org/en/latest/)，测试文件统一为 `test_*.py`，直接使用原生 `assert`，利用 `@pytest.fixture` 隔离状态、`@pytest.mark.parametrize` 覆盖边界用例。
2. **C++ 代码与测试规范**：
   - **编码规范**：遵循 [Google C++ Coding Guidelines](http://google.github.io/styleguide/cppguide.html)，头文件自包含、命名规范（类 `CamelCase`、变量 `snake_case`、私有成员 `_` 后缀、常量 `kConstant`）、RAII 智能指针、禁裸 `new`/`delete`。
   - **单元测试**：遵循 [Googletest Primer](https://github.com/google/googletest/blob/master/googletest/docs/primer.md)，使用 `TEST` / `TEST_F`，区分 `EXPECT_*` 非致命检查与 `ASSERT_*` 致命断言，浮点比较使用 `EXPECT_NEAR`/`EXPECT_FLOAT_EQ`，通过 CMake `gtest_discover_tests` 接入 CTest。
3. **其余编程语言规范（各自对应之 Google 编程规范）**：
   - 其余语言遵循各自对应的 Google 编程规范，统一参考 [Google 开源项目风格指南中文版](https://github.com/zh-google-styleguide/zh-google-styleguide) 与 [Google Style Guides 官方索引](https://google.github.io/styleguide/)。
   - **C 语言**：Google C 风格，头文件自包含、函数/结构体命名明确、严格指针判空与边界防护。
   - **Shell / Bash**：遵循 [Google Shell Style Guide](https://google.github.io/styleguide/shellguide.html)，`set -euo pipefail`，函数内变量强制 `local`，严格双引号防护。
   - **TypeScript / JavaScript**：遵循 [Google TypeScript/JavaScript Style Guide](https://google.github.io/styleguide/tsguide.html)，显式类型、`const` 优先、禁 `var` 与滥用 `any`。
   - **Go 及其他**：遵循各自 Google 官方风格与标准格式化工具。

---

## 领域专用模板

### 通用项目模板 (`global/templates/project-AGENTS.md`)

适用于通用软件工程项目。定义项目目标、技术栈、构建/测试命令、代码格式化策略与验证标准。

### 机器人与具身智能模板 (`global/templates/robotics-AGENTS.md`)

针对物理执行机构与嵌入式控制系统制定的高可靠性工程规范：

- **五层架构解耦**：硬件总线 → 驱动层 → 控制与安全层 → ROS2 中间件 → 策略/AI 层，严禁上层直接跨层发送底层总线帧。
- **确定性实时性与 CAN 规范**：高频控制循环内绝对禁止动态内存分配；CAN 报文强制校验 ID/DLC/CRC；通信超时触发看门狗切断力矩。
- **运动学与动力学标准**：全链路强制 SI 单位；指令经过饱和硬截断；接近奇异点启用阻尼最小二乘 (DLS) 或零空间投影。
- **异步推理**：神经网络推理运行于独立异步线程，与实时控制解耦；动作块应用平滑滤波并设置安全包络。
- **五步物理安全梯级**：虚拟 CAN (`vcan0`) → 闭环仿真 → 断电空跑 → 低速单关节 → 人工显式批准。

---

## 技能管理策略

技能采用「单一规范库 + 声明式来源」模式管理：

- `skills/manifest.yaml`：声明第三方技能来源。
- `skills/curated.txt`：维护活跃技能白名单；第三方技能源码不打包进仓库。
- `~/.agents/skills/`：规范技能库，保持扁平结构以确保跨 Agent 可发现。
- `agentctl` 将技能以硬链接投影到 Codex、Claude Code 与 OpenCode；Gemini 直接读取规范目录。
- 对单个 Agent 启用或禁用只改变该 Agent 的投影，不复制内容。
- `agent-config-manager` 是 Agent 管理这套配置的操作手册。

---

## 安全设计原则

1. **零密钥入库**：仓库内禁止存储任何真实 API Key、Token 或证书。
2. **路径抽象**：机器相关路径统一使用 `{{占位符}}`，仅在安装时本地渲染。
3. **MCP 密钥引用**：疑似密钥的 MCP 值统一存为 `${ENV_NAME}`，注册表不保存字面量。
4. **破坏性操作防护**：预置规则拦截高危系统命令（`rm -rf *`、`dd`、`mkfs`）与未确认的硬件烧录（`openocd`、`jlink`、`dfu-util`）。
5. **自动化审计**：`verify.sh` 在推送前扫描密钥模式与安装漂移。

---

## 开发

```bash
python3 -m unittest discover -s tests -v
bash -n install.sh
bash -n verify.sh
./verify.sh
```

测试使用临时 `HOME` 与 mock Agent CLI，不会触碰真实配置或已安装技能。

---

## 许可证

本项目基于 MIT 许可证开源。引用的第三方 Skill 库、插件与市场遵循其各自的开源许可证。
