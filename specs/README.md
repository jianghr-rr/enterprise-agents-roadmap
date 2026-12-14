# Spec-Driven Development 规格索引（`specs/`）

本目录遵循 **GitHub Spec Kit**（`specify-cli`）规范，管理《企业级 Agents 开发实战营》全周期中三大核心 Agent 项目、LangGraph 实验与 MCP/A2A 协议项目的需求规格、技术方案与任务拆解。所有实现必须遵守项目宪章 [constitution.md](../.specify/memory/constitution.md)。

---

## 一、Spec Kit 核心工作流

本项目已同时安装 **Antigravity**（默认，位于 `.agents/skills/`）与 **Claude Code**（位于 `.claude/skills/`）双 Agent 集成，支持以下技能命令：

| 阶段 | 核心指令 | 作用 | 可选增强指令 |
| :--- | :--- | :--- | :--- |
| **1. Constitution** | `/speckit-constitution` | 维护项目治理原则与工程底线 | — |
| **2. Specify** | `/speckit-specify` | 产出 `specs/<NNN>-<name>/spec.md`（用户场景与验收标准） | `/speckit-clarify`（消除需求歧义） |
| **3. Plan** | `/speckit-plan` | 产出 `plan.md`（架构设计、技术选型与宪章合规检查） | `/speckit-checklist`（生成质量核对清单） |
| **4. Tasks** | `/speckit-tasks` | 产出 `tasks.md`（按依赖与优先级排序的可执行任务） | `/speckit-analyze`（跨文档一致性分析） |
| **5. Implement** | `/speckit-implement` | 按任务拆解落地代码与离线测试到 `projects/` | `/speckit-converge`（对照现状补齐剩余任务） |

---

## 二、目录命名与元信息约定

- **目录命名**：统一采用 `001-<feature-name>` 数字递增格式（例如 `001-github-sentinel-v01`），与 `.specify/scripts/bash/create-new-feature.sh` 完全兼容。
- **必填关联元信息**：每份 `spec.md` 顶部须补充课程追踪字段，方便与课表及 GitHub Weekly Issues 双向联动：

```markdown
- **Stage**: Stage 1（阶段一：Agent 方法论与 GitHubSentinel）
- **Week / Issue**: W01 / #1
- **Target Project**: `projects/github-sentinel`
```

---

## 三、10 周 Spec 规划路线图

| 编号（建议） | 目标项目 | 阶段 / 周次 | 关联 Issue | 计划主题范围 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `001-github-sentinel-v01` | `projects/github-sentinel` | 阶段一 · W01 | `#1` | GitHubSentinel v0.1 订阅拉取与基础摘要生成 | Planned |
| `002-github-sentinel-reports-ui` | `projects/github-sentinel` | 阶段一 · W02 | `#2` | 条件筛选报告（v0.3）、前端界面（v0.4）、定时与邮件/HN 热点 | Planned |
| `003-github-sentinel-ollama-prod` | `projects/github-sentinel` | 阶段一 · W03 | `#3` | Ollama 私有化接入（v0.6）与生产级容器化发布（v0.7–v0.8） | Planned |
| `004-langgraph-customer-support` | `projects/langgraph-labs` | 阶段二 · W04 | `#4` | LCEL RAG Demo 与 LangGraph 带状态记忆多轮客服 | Planned |
| `005-langgraph-multiagent-reflection` | `projects/langgraph-labs` | 阶段二 · W05 | `#5` | LangGraph Multi-Agent 协作与 Reflection 反思智能体 | Planned |
| `006-language-mentor-mvp` | `projects/language-mentor` | 阶段三 · W06 | `#6` | LanguageMentor v0.1–v0.4 场景对话、引导记忆与词汇 Prompt | Planned |
| `007-chatppt-core-gradio` | `projects/chatppt` | 阶段四 · W07 | `#7` | ChatPPT v0.1–v0.3 结构化大纲、`python-pptx` 与 Gradio 5 母版 | Planned |
| `008-chatppt-multimodal-docker` | `projects/chatppt` | 阶段四 · W08 | `#8` | Whisper ASR、多模态图像理解、Image Advisor 与 Docker 发布 | Planned |
| `009-custom-mcp-server` | `projects/mcp-a2a-lab` | 阶段五 · W09 | `#9` | 自研 MCP Server（Tools/Resources/Prompts）与客户端联调 | Planned |
| `010-a2a-mcp-synergy` | `projects/mcp-a2a-lab` | 阶段五 · W10 | `#10` | A2A Hello World 与 A2A + MCP 协同 Demo | Planned |
