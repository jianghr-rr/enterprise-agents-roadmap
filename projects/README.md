# 工程实践子项目索引（`projects/`）

本目录按五大阶段拆分为 **5 个相互隔离的 Python 子工程**。根据 [项目宪章](../.specify/memory/constitution.md)（原则二），各子工程目录在对应周次启动并完成 Spec 设计后创建，各自维护独立的 `pyproject.toml`、`.python-version`（`>=3.11`）与 `.venv`，严禁在仓库根目录混装业务依赖。

---

## 一、子工程规划总表

| 子工程目录 | 所属阶段 | 课表周次 | 核心技术栈 | 官方参考仓库 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `projects/github-sentinel/` | 阶段一 | W01 – W03 | Python 3.11+、GitHub API、OpenAI/Ollama、Gradio/GUI、SMTP、Docker | [DjangoPeng/GitHubSentinel](https://github.com/DjangoPeng/GitHubSentinel) | Planned |
| `projects/langgraph-labs/` | 阶段二 | W04 – W05 | LangChain v0.3、LCEL、LangGraph、`Checkpointer`、Multi-Agent、Reflection | [openai-quickstart / LCEL & langgraph](https://github.com/DjangoPeng/openai-quickstart/tree/main/langchain) | Planned |
| `projects/language-mentor/` | 阶段三 | W06 | 场景对话状态管理、Prompt 模板化、历史记忆与词汇积累 | [DjangoPeng/LanguageMentor](https://github.com/DjangoPeng/LanguageMentor) | Planned |
| `projects/chatppt/` | 阶段四 | W07 – W08 | `python-pptx`、Gradio 5、Whisper Large v3（ASR）、多模态视觉、Docker | [DjangoPeng/ChatPPT](https://github.com/DjangoPeng/ChatPPT) | Planned |
| `projects/mcp-a2a-lab/` | 阶段五 | W09 – W10 | `mcp` Python SDK（Stdio / Streamable HTTP）、A2A Python SDK、Agent Card | [DjangoPeng/agent-hub](https://github.com/DjangoPeng/agent-hub) | Planned |

---

## 二、新建子工程标准脚手架（`uv` + Python 3.11+）

当某周进入 `/speckit-implement` 阶段首次创建子工程时，按以下标准流程初始化环境：

```bash
# 1. 创建子工程并锁定 Python 3.11+
uv init --python 3.11 projects/<subproject>
cd projects/<subproject>

# 2. 按需添加依赖与测试工具
uv add <runtime-dependencies>
uv add --dev pytest

# 3. 准备标准目录与脱敏配置模板
mkdir -p src prompts tests
touch .env.example README.md

# 4. 执行离线单元测试（不得依赖真实公网 LLM API Key）
uv run pytest
```

### 每个子工程的最低交付清单
- [ ] `pyproject.toml` 与 `.python-version`（`>=3.11`）
- [ ] `.env.example`（所有外部 API Key / BaseURL / Model 占位符与说明，真实 `.env` 严禁入库）
- [ ] `prompts/`（集中管理的系统提示词与结构化模板）
- [ ] `tests/`（核心解析、路由、渲染或协议 Handler 的离线 `pytest` 单测）
- [ ] `README.md`（安装、配置、启动与测试命令）
