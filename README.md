# Kaelo · 本地 AI 办公管家

> 一套跑在自己电脑上的 AI Agent：能开程序、点按钮、写文件、查知识库、跑命令，并在动手前先问人。
> 定位不是"聊天机器人"，是**在本机替你干活的执行引擎**——模型负责决策，程序负责约束。
>
> **命名说明**：**Lazaxa** 是项目的母源名称；**Kaelo** 是提交 iCAN 大学生创新创业大赛时使用的打包版本名。二者是同一套代码，本仓库即母源。

<p>
<img alt="Python" src="https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white">
<img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-0.136-009688?logo=fastapi&logoColor=white">
<img alt="MCP" src="https://img.shields.io/badge/MCP-stdio%2FHTTP-6E56CF">
<img alt="tests" src="https://img.shields.io/badge/tests-653-success">
<img alt="license" src="https://img.shields.io/badge/license-MIT-blue">
</p>

---

## 这个项目解决什么问题

直接用大模型操作电脑，会撞上三个绕不过去的坑：

1. **它不知道你电脑长什么样**——窗口叫什么、按钮在哪、文件放哪；
2. **它动手没有边界**——删文件、发消息、点支付，一步做错没法撤回；
3. **它聊完就忘**——上次踩过的坑，下次原样再踩一遍。

Kaelo 的做法是把这三件事写进程序，而不是写进提示词：

| 问题 | 做法 |
|---|---|
| 看不见屏幕 | GUI 工具层：枚举窗口、读控件树、按文字定位按钮、自动处理"另存为"这类原生对话框 |
| 动手没边界 | 权限 + 审批：工具分级（只读 / 写 / 危险），写操作进审批队列，前端确认后才执行 |
| 聊完就忘 | 长期记忆 + 经验沉淀：任务结果写回知识库，同类任务下次复用已验证的做法 |

---

## 架构

```
                         ┌───────────────────────────────┐
   浏览器 / 管理后台  ──▶ │  FastAPI  (uvicorn :8000)      │
                         │  routers/: chat agent kb keys  │
                         │            skills phone health │
                         └───────────────┬───────────────┘
                                         │
                    ┌────────────────────▼────────────────────┐
                    │            Agent Core (app/agent)        │
                    │                                          │
                    │  loop.py        决策循环 / 反思 / 收敛    │
                    │  registry.py    工具注册与参数校验         │
                    │  permissions.py 工具分级与权限判定          │
                    │  approval.py    审批队列（人工确认）        │
                    │  context.py     上下文压缩与预算控制        │
                    │  plan_store.py  计划存储与断点续跑          │
                    │  skills.py      技能按需加载                │
                    │  mcp_bridge.py  MCP 客户端桥接              │
                    └───────────────┬──────────────────────────┘
                                    │
        ┌───────────────┬───────────┴──────────┬─────────────────┐
        ▼               ▼                      ▼                 ▼
   GUI 工具组      Shell / 文件工具        RAG 知识库        MCP 外部服务
   tools/gui.py    tools/shell.py          rag.py            mcp_server.py
   tools/gui_dialogs.py  tools/web.py      memory.py         (:8765)
   tools/windows.py      tools/office.py   tools/kb.py       blender / adb
   tools/adb.py          tools/verify.py   tools/obsidian.py
```

模型侧只做两件事：**决定调用哪个工具、给什么参数**。工具是否存在、参数是否合法、这一步要不要人批，全部由程序判定。

---

## 核心模块

| 模块 | 文件 | 规模 | 说明 |
|---|---|---|---|
| 决策循环 | `app/agent/loop.py` | 65 KB | 工具调用 → 观察 → 再决策；含停止条件、重复调用检测、失败重试与反思 |
| 工具注册 | `app/agent/registry.py` | 18 KB | 工具声明、JSON Schema 参数校验、执行前后钩子 |
| 权限闸门 | `app/agent/permissions.py` | 11 KB | 按工具分级判定放行 / 需审批 / 拒绝 |
| 审批链路 | `app/agent/approval.py` | 12 KB | 生成待批动作、等待人工确认、处理超时与拒绝 |
| GUI 操作 | `app/agent/tools/gui.py` | 100 KB | 窗口枚举、控件定位、文本读取、点击输入、里程碑校验 |
| 系统对话框 | `app/agent/tools/gui_dialogs.py` | 17 KB | "另存为 / 打开"类原生对话框的自动识别与填写 |
| 知识库检索 | `app/rag.py` | 26 KB | 切块、嵌入、混合检索（向量 + BM25 + RRF）、原子写 |
| 长期记忆 | `app/memory.py` | 16 KB | 记忆注入与规则式沉淀 |
| 持久化 | `app/db.py` | 47 KB | MySQL 建表唯一权威，`sql/migrations/` 为版本化镜像 |
| 后台任务 | `app/jobs.py` | 28 KB | 边聊边做：worker 互斥、任务传话、状态查询 |
| 评测 | `app/evals.py` | 17 KB | 金标问题回归，防止改动把效果改坏 |

工具集 69 个（16 个工具模块）：`gui` `gui_dialogs` `windows` `shell` `adb` `office` `web` `obsidian` `kb` `memory` `plan` `subagent` `supervise` `verify` `security` `mcp_tools`。

---

## 快速开始

需要 Windows 10/11、Python 3.11+、8 GB 内存、2 GB 空闲磁盘。

```text
1. 解压到任意目录（建议 D:\Kaelo）
2. 双击 1-install.bat      # 检测 Python、建虚拟环境、装依赖
3. 双击 2-start.bat        # 起后端 :8000 与 MCP Server :8765
4. 浏览器打开 http://127.0.0.1:8000
```

停服务：双击 `3-stop.bat`。看到 `Kaelo backend ready` 与 `MCP Server ready` 即为启动成功。

### 手动启动

```powershell
python -m venv venv
.\venv\Scripts\python.exe -m pip install -r requirements.txt
.\venv\Scripts\python.exe -m uvicorn app.main:app --host 127.0.0.1 --port 8000
.\venv\Scripts\python.exe mcp_server.py --http --port 8765
```

### 配置

密钥全部走环境变量或 `.env`，代码里没有硬编码凭证：

```env
DEEPSEEK_API_KEY=sk-xxxx        # 生成模型
DEEPSEEK_BASE_URL=https://api.deepseek.com
OLLAMA_HOST=http://localhost:11434
MYSQL_HOST=127.0.0.1
MYSQL_PORT=3306
MYSQL_USER=root
MYSQL_PASSWORD=
ADMIN_TOKEN=                    # 管理接口令牌；未配置时管理接口一律 401（fail-closed）
```

---

## 安全设计

- **密钥不进代码**：所有 Key 从环境变量读取，仓库内无明文凭证。
- **管理接口 fail-closed**：`ADMIN_TOKEN` 没配就直接 401，不给"忘了配"留口子。
- **写操作要人批**：按工具分级，删除、发送、覆盖类动作进审批队列。
- **对外接口限流**：API Key 与来源 IP 双维度滑动窗口，Key 泄露也刷不爆账单。
- **API Key 只存哈希**：数据库只留 SHA-256，明文只在创建时显示一次。

> 边界说明：这是**应用层护栏**，不是操作系统级沙箱。它约束"走这个入口的动作"，不能阻止有人绕过 Agent 直接操作电脑。

---

## 目录结构

```text
.
├── app/
│   ├── main.py             # FastAPI 组装入口（管理令牌中间件 + 挂载 routers）
│   ├── config.py           # 配置：模型 / 知识库 / 检索参数 / MySQL / 密钥
│   ├── agent/              # Agent 核心：循环、注册、权限、审批、上下文、技能
│   │   └── tools/          # 20+ 工具实现（gui / shell / office / kb / memory …）
│   ├── routers/            # 按端点拆分：chat agent kb keys skills phone history …
│   ├── rag.py              # 向量库：切块、嵌入、混合检索、原子写
│   ├── db.py               # MySQL 持久化层
│   ├── jobs.py             # 后台任务
│   ├── memory.py           # 长期记忆
│   ├── evals.py            # 评测
│   └── ...
├── tests/                  # 52 个 pytest 文件：GUI 里程碑、循环可靠性、提示词注入、权限
├── scripts/                # 维护脚本 + 13 个端到端验证脚本（评测、备份、体检）
├── web/                    # index.html（对话端）/ admin.html（管理后台）
├── data/                   # 知识库源文档（experience / knowledge / master）
├── sql/migrations/         # 版本化建表脚本
├── mcp_server.py           # MCP Server（stdio / HTTP 8765）
├── requirements.txt
├── 1-install.bat 2-start.bat 3-stop.bat
├── start.bat               # 开发用启动（检查 Ollama、释放端口）
├── docs/
│   ├── 部署说明.md          # 面向非开发者的三步部署手册
│   └── 项目说明.md          # 详细设计说明：知识库四库架构、检索策略、接口与表结构
└── LICENSE
```

---

## 测试

```powershell
.\venv\Scripts\python.exe -m pytest tests -q
```

测的不是"函数返回值"，而是**真实链路**：窗口控件定位、审批超时、循环重复调用、提示词注入、权限越界、事件协议一致性。

---

## 设计取舍

- **不用编排框架**：工具循环、审批、上下文压缩都是自己写的。这个 Agent 需要精确控制"第几步停下、停下来问谁"，框架的抽象层反而挡路。
- **本地优先**：知识库、向量、记忆、日志全部落在本机；云端只用于生成模型。
- **GUI 比 API 重要**：多数国产软件没有开放 API，能操作界面才算"能干活"。

---

## 已知局限

- 仅支持 Windows（GUI 工具层基于 Win32 控件树）。
- GUI 定位依赖控件树，游戏、Electron 自绘界面这类无标准控件的程序识别率会下降。
- 需要外接 LLM（DeepSeek 或本地 Ollama），纯离线需自行部署模型。
- 部分工具（Blender、手机 adb）需要额外环境，未配置时对应工具会报错但不影响其他功能。

---

## License

MIT，见 [LICENSE](LICENSE)。

---

<sub>作者 [Lazaxa](https://github.com/LKHHH-DOT) · 个人站点 [home.lazaxa.cn](https://home.lazaxa.cn)</sub>
