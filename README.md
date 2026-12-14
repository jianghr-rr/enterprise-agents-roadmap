# 企业级 Agents 开发实战营 · 10 周系统学习计划

> **课程来源**：极客时间 [企业级 Agents 开发实战营](https://u.geekbang.org/lesson/736)
> **学习周期**：`2026-12-14` ～ `2027-02-21`（共 10 周 · 70 天）
> **投入节奏**：每周 `8.5 – 10h`（工作日 `~1h/天` + 周末 `2–2.5h/天`）
> **进度追踪**：[📋 完整 10 周每日课表](schedule/agents_study_schedule.md) ｜ [🎯 Milestones (5 大阶段)](https://github.com/jianghr-rr/enterprise-agents-roadmap/milestones) ｜ [✅ Weekly Issues (W01–W10)](https://github.com/jianghr-rr/enterprise-agents-roadmap/issues) ｜ [📝 学习笔记目录](notes/README.md)

---

## 学习路线图

```mermaid
flowchart LR
    S1["阶段一：Agent方法论与GitHubSentinel (W01-W03)"] --> S2["阶段二：LangChain v0.3与LangGraph (W04-W05)"]
    S2 --> S3["阶段三：LanguageMentor英语私教 (W06)"]
    S3 --> S4["阶段四：ChatPPT多模态Agent (W07-W08)"]
    S4 --> S5["阶段五：MCP/A2A协议与毕业收官 (W09-W10)"]
```

---

## 五大阶段总看板

| 阶段 | 核心专题与实战项目 | 课表周次 | 日期区间 | 笔记目录 | GitHub Milestone | 状态 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **一** | Agent 开发方法论 & GitHubSentinel（v0.1–v0.8 / Ollama / 发布） | W01 – W03 | 2026-12-14 ~ 2027-01-03 | [01-methodology-and-github-sentinel](notes/01-methodology-and-github-sentinel/README.md) | [Milestone 1](https://github.com/jianghr-rr/enterprise-agents-roadmap/milestone/1) | [ ] |
| **二** | LangChain v0.3 / LCEL & LangGraph（多轮客服 / Multi-Agent / Reflection） | W04 – W05 | 2027-01-04 ~ 2027-01-17 | [02-langchain-and-langgraph](notes/02-langchain-and-langgraph/README.md) | [Milestone 2](https://github.com/jianghr-rr/enterprise-agents-roadmap/milestone/2) | [ ] |
| **三** | LanguageMentor 英语私教 Agent（产研设计 / 场景对话 / 词汇与 Prompt） | W06 | 2027-01-18 ~ 2027-01-24 | [03-language-mentor](notes/03-language-mentor/README.md) | [Milestone 3](https://github.com/jianghr-rr/enterprise-agents-roadmap/milestone/3) | [ ] |
| **四** | ChatPPT 多模态 Agent（python-pptx / Gradio 5 / Whisper ASR / 图像识别 / 配图与发布） | W07 – W08 | 2027-01-25 ~ 2027-02-07 | [04-chatppt-multimodal](notes/04-chatppt-multimodal/README.md) | [Milestone 4](https://github.com/jianghr-rr/enterprise-agents-roadmap/milestone/4) | [ ] |
| **五** | MCP & A2A 协议实战（Cherry Studio / Cline / MCP Server / A2A 协同 / 毕业总结） | W09 – W10 | 2027-02-08 ~ 2027-02-21 | [05-mcp-a2a-and-capstone](notes/05-mcp-a2a-and-capstone/README.md) | [Milestone 5](https://github.com/jianghr-rr/enterprise-agents-roadmap/milestone/5) | [ ] |

---

## 官方参考代码仓库

- Agents 项目合集：[DjangoPeng/agent-hub](https://github.com/DjangoPeng/agent-hub)
- 项目一 GitHubSentinel：[DjangoPeng/GitHubSentinel](https://github.com/DjangoPeng/GitHubSentinel)
- 项目二 LanguageMentor：[DjangoPeng/LanguageMentor](https://github.com/DjangoPeng/LanguageMentor)
- 项目三 ChatPPT：[DjangoPeng/ChatPPT](https://github.com/DjangoPeng/ChatPPT)
- LCEL 代码示例：[openai-quickstart / LCEL](https://github.com/DjangoPeng/openai-quickstart/tree/main/langchain/jupyter/LCEL)
- LangGraph 代码示例：[openai-quickstart / langgraph](https://github.com/DjangoPeng/openai-quickstart/tree/main/langchain/langgraph)

---

## 仓库目录结构

```text
enterprise-agents-roadmap/
├── README.md                                  # 5 大阶段总看板、打卡与 SDD 指南
├── .specify/                                  # GitHub Spec Kit 治理与模板骨架
│   ├── memory/constitution.md                 # 项目工程宪章（依赖隔离 / 脱敏 / Prompt / 验收门槛）
│   ├── templates/                             # spec / plan / tasks / checklist 标准模板
│   └── scripts/bash/                          # Spec Kit 分支与特性脚手架脚本
├── .agents/skills/ & .claude/skills/          # Antigravity（默认）与 Claude Code Spec Kit 技能集成
├── specs/                                     # 按 001-<feature> 管理的 Spec / Plan / Tasks
│   └── README.md
├── projects/                                  # 按模块隔离的 uv Python 3.11+ 工程代码区
│   └── README.md
├── schedule/
│   └── agents_study_schedule.md               # 10 周完整每日打卡课表（含 70 天细化安排）
└── notes/                                     # 按 5 大阶段沉淀架构图、Prompt 设计与实操复盘
    ├── README.md
    ├── 01-methodology-and-github-sentinel/README.md
    ├── 02-langchain-and-langgraph/README.md
    ├── 03-language-mentor/README.md
    ├── 04-chatppt-multimodal/README.md
    └── 05-mcp-a2a-and-capstone/README.md
```

---

## 每周打卡与提交工作流

1. **每日打卡**：在 [Issues](https://github.com/jianghr-rr/enterprise-agents-roadmap/issues) 中打开本周对应的 Weekly Issue（`#1` = `W01` ～ `#10` = `W10`），完成当天任务后勾选对应复选框。
2. **沉淀笔记与代码**：将本周 Prompt 模板、Agent 状态图设计、MCP/A2A 调试记录写入对应阶段的 `notes/0x-.../` 目录中。
3. **提交关单**：周末完成本周全部任务后，通过 commit 自动关闭对应的 Weekly Issue，同步推进 Milestone 进度条：
   ```bash
   git add .
   git commit -m "docs(w01): complete Agent paradigms & GitHubSentinel v0.1 notes, closes #1"
   git push origin main
   ```

---

## Spec-Driven Development（Spec Kit）工作流

仓库已接入 **GitHub Spec Kit**（`specify-cli`），用于规范三大 Agent 项目、LangGraph 实验及自研 MCP Server / A2A Demo 的工程落地：

1. **项目宪章**：所有工程规范（`uv` + Python 3.11+ 子工程隔离、零密钥 `.env.example` 脱敏、Prompt 资产化、离线 `pytest` 单测门槛等）见 [constitution.md](.specify/memory/constitution.md)。
2. **五步标准流**：`Constitution → Specify → Plan → Tasks → Implement`（在 Antigravity 或 Claude Code 中依次使用 `/speckit-specify` → `/speckit-plan` → `/speckit-tasks` → `/speckit-implement`）。
3. **索引与目录**：需求规格统一归档于 [specs/README.md](specs/README.md)（`001-<feature-name>`），可运行工程代码隔离落地于 [projects/README.md](projects/README.md)。
