# Enterprise Agents Roadmap Constitution

> 本宪章为 **10 周《企业级 Agents 开发实战营》公开学习与工程实践仓库**（`https://github.com/jianghr-rr/enterprise-agents-roadmap`）的最高工程治理准则。覆盖 5 大阶段 / 10 周（`W01`–`W10`）、三大企业级 Agent 应用（`GitHubSentinel`、`LanguageMentor`、`ChatPPT`）、`LangChain v0.3 / LCEL / LangGraph` 实验以及 `MCP + A2A` 协议协同实战。

## Core Principles

### I. 仓库定位与目录边界（Repository Scope & Directory Boundaries）

仓库严格划分目录职责，避免学习笔记与工程代码混杂：

- `schedule/`：存放 10 周总课表与每日打卡安排（如 `schedule/agents_study_schedule.md`）。
- `notes/01..05/`：存放 5 大阶段的架构图（Mermaid）、Prompt 拆解、调研对比与踩坑复盘。
- `specs/`：存放采用 `001-<feature-name>` 编号的 Spec Kit 特性规格目录（`spec.md`、`plan.md`、`tasks.md` 及可选 `checklists/`）。
- `projects/`：存放各自独立的实战子工程目录与独立依赖环境，包括 `projects/github-sentinel/`、`projects/langgraph-labs/`、`projects/language-mentor/`、`projects/chatppt/` 与 `projects/mcp-a2a-lab/`。

**刚性边界**：
- 工程源代码、依赖锁文件、测试用例与服务启动脚本**严禁**写入 `notes/` 或仓库根目录。
- 纯听课笔记整理与每日学习打卡可直接更新 `notes/` 与 `schedule/`，不强制新建 Spec；凡进入工程编码阶段，必须落入对应 `projects/<subproject>/`。

### II. Spec 驱动 Agent 迭代（Spec-Driven Agent Iteration）

- 凡涉及新版本特性或实验交付（包括 `GitHubSentinel` v0.1→v0.8、`LangGraph` 多轮客服 / Multi-Agent / Reflection、`LanguageMentor` v0.1→v0.4、`ChatPPT` 文本/语音/图像多模态、自研 `MCP Server` / `A2A` 协同 Demo），**必须**严格按 `spec.md → plan.md → tasks.md → implement` 流程推进。
- 每份 `spec.md` 与 `plan.md` **必须**明确定义以下四项工程要素：
  1. **输入输出契约**：核心接口、数据结构与结构化输出 Schema。
  2. **工具边界**：允许调用的外部 API、本地工具权限范围与只读/写操作界限。
  3. **失败回退策略**：当发生网络超时、模型限流、JSON 解析失败或本地服务（Ollama / Whisper / MCP Server）不可用时的降级、重试或显式 Fail-Fast 报错行为。
  4. **可复现验收用例**：独立可测的用户场景与明确的通过标准。

### III. Python 环境与可复现规范（Python Environment & Reproducibility）

- 所有工程代码统一使用 **Python 3.11+**。
- 每个子工程**必须**在各自目录下通过 `uv` 维护独立的依赖环境（优先使用 `pyproject.toml` + `.python-version`；若对照课程原仓库需要，可额外保留或同步导出独立 `requirements.txt`），**严禁**在仓库根目录混装业务依赖，以隔离 `langchain` / `langgraph`、`gradio` 5、`transformers` 与 `mcp` / `a2a` SDK 之间的版本冲突。
- 涉及外部服务或交互式应用（Ollama 私有模型、Whisper ASR、自研 MCP Server、Gradio 5 应用、`GitHubSentinel` v0.7+、`ChatPPT` v0.7+），**必须**优先提供**一键启动命令**或可复现的 `Dockerfile`（含启动前环境变量校验），并在子工程 `README.md` 写明完整环境准备、启动与验证步骤，确保换机可复现。

### IV. Prompt、模型路由与验证门槛（Prompt Decoupling, Model Routing & Verification）

- **Prompt 与配置解耦**：核心 System Prompt、报告/大纲模板、教学纠错提示词及模型路由配置**必须**从业务逻辑代码中解耦，集中存放在对应子工程的 `prompts/`（或配置目录）中，以便版本对比、审阅与回归调优。
- **多供应商模型路由**：模型调用层**必须**抽象出统一配置入口（`provider` / `base_url` / `model` / `api_key`），支持通过环境变量或配置文件在云端模型（OpenAI / DeepSeek / 通义等）与本地 **Ollama** 私有化模型之间无缝切换，**严禁**在业务代码中硬编码模型供应商或凭据。
- **离线单测与回放门槛**：关键非 LLM 确定性逻辑（如 GitHub API 数据解析与筛选、`python-pptx` 渲染、结构化 JSON Schema 校验、MCP Tool / Resource Schema 与 Handler、LangGraph 条件边与状态流转）**必须**配备可离线运行的 `pytest` 单元测试（使用 Mock LLM 响应与本地 Fixture），保证在无公网 LLM API Key 时可执行 `uv run pytest` 全部通过；真实 LLM / ASR / 多模态 / MCP 客户端链路则须在 `specs/` 或 `notes/` 记录可复现的脱敏冒烟验证步骤。

### V. GitHub 进度联动（GitHub Progress & Issue Synchronization）

- 每个 Spec 文档（`spec.md`）与任务清单（`tasks.md`）**必须**显式标明对应的**学习周次（`W01`–`W10`）**、所属阶段与 **GitHub Weekly Issue 编号（`#1`–`#10`）**。
- 提交信息采用 Conventional Commits 规范并标注周次与模块 scope（例如 `spec(w01/github-sentinel): ...`、`feat(w04/langgraph): ...`、`docs(w01): ...`）。
- 阶段或周度任务完成后，**必须**通过 commit 或 PR 关联关闭对应 Weekly Issue（`closes #<week>`），并同步更新对应阶段的 `notes/0x-.../README.md` 实操记录表以及根目录 `README.md` 阶段看板。

### VI. 公开仓库安全红线（Public Repository Security Redlines）

本仓库为 Public 公开仓库，安全红线为不可妥协的硬性约束：

- **严禁提交任何密钥与凭证**：包括 OpenAI、DeepSeek、通义千问、Anthropic、Hugging Face Token、GitHub PAT、SMTP 密码/授权码、LangSmith API Key 等。
- **严禁提交真实 `.env` 与敏感数据**：不得提交真实 `.env` 文件、个人隐私数据（真实邮箱、手机号、家庭/公司内网地址、含鉴权头的原始日志或截图），以及**任何带追踪参数、签名或鉴权 token 的私密链接**。
- **脱敏占位规范**：所有密钥与环境配置统一只提交 `.env.example` 占位模板（附字段说明与示例格式），真实配置仅存放在本地 `.env`（受根目录 `.gitignore` 保护）。

## Technical Stack, Multimodal & Protocol Constraints

- **多模态与运行时产物轻量化**：**严禁**向 Git 提交大体积二进制产物与本地运行时状态，包括模型权重（`.pt`、`.pth`、`.bin`、`.safetensors`、`.gguf`）、音频文件（`.wav`、`.mp3`、`.m4a`、`.flac`）、批量生成的 `.pptx` / 图片输出（`outputs/`）及本地 SQLite Checkpointer 数据库（`*.db`、`*.sqlite*`）；仅允许保留极简测试 Fixture 或生成脚本。
- **生产级容器交付要求**：`GitHubSentinel`（v0.7+）与 `ChatPPT`（v0.7+）容器化阶段**必须**提供可复现 `Dockerfile`、结构化运行日志与启动参数 Fail-Fast 校验。
- **MCP 与 A2A 协议契约要求**：自研 MCP Server 与 A2A Demo **必须**显式定义 Tool / Resource / Prompt 的输入输出 Schema、传输层边界（`Stdio` vs `Streamable HTTP / SSE`）以及 A2A `Agent Card` 与 Task 生命周期契约；客户端接入示例配置（Cherry Studio / Cline JSON 等）**严禁**硬编码真实 Token。

## Development Workflow & Quality Gates

### SDD 执行链路与 Spec 元信息

在 Antigravity（`.agents/skills/`）或 Claude Code（`.claude/skills/`）中按以下 Spec Kit 技能链推进：

- 核心流程：`/speckit-constitution` → `/speckit-specify` → `/speckit-plan` → `/speckit-tasks` → `/speckit-implement`
- 增强校验：`/speckit-clarify`（消除需求歧义）、`/speckit-checklist`（核查需求完整性）、`/speckit-analyze`（跨文档一致性检查）、`/speckit-converge`（对照现有实现补齐剩余任务）

`specs/` 目录统一采用 `001-<feature-name>/` 递增编号（兼容 `.specify/scripts/bash/create-new-feature.sh`），且每份 `spec.md` 头部**必须**声明：
- **Stage**：所属阶段（如 `Stage 1 / 阶段一`）
- **Week / Issue**：对应学习周与 Weekly Issue（如 `W01 / #1`）
- **Target Project**：落地的子工程路径（如 `projects/github-sentinel`）

### 质量与合规检查门槛

- **Plan 阶段门禁**：每次运行 `/speckit-plan` 时，必须在 `Constitution Check` 中逐项核对目录归属、输入输出/工具边界/失败回退定义、`uv` 隔离方案、Prompt 解耦与离线可测性。
- **提交前自检门禁**：每次 `git commit` 前确认无真实 `.env` / 密钥 / 隐私信息 / 带追踪参数私密链接、无大体积二进制产物、对应子工程离线 `uv run pytest` 通过，且周度收尾已同步更新 `notes/0x-.../README.md`。

## Governance

- **宪章最高效力**：本宪章约束仓库内所有 `specs/` 文档、`projects/` 代码实现与评审决策；若局部技术方案与宪章冲突，必须先调整方案或通过正式修订流程更新宪章。
- **语义化版本管理**：宪章采用 `MAJOR.MINOR.PATCH` 版本号管理：
  - `MAJOR`：移除、重定义或引入不兼容的核心治理原则；
  - `MINOR`：新增原则、合并/重构原则表述或实质性扩充工程约束；
  - `PATCH`：文字润色、勘误或非实质性补充说明。
- **变更与审查**：任何宪章修订需同步更新版本号与 `Last Amended` 日期，并在提交时说明变更依据。

**Version**: 1.1.0 | **Ratified**: 2026-12-14 | **Last Amended**: 2026-12-14
