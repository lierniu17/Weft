# Weft

Weft 是一个多用户的人际关系记录工具。每个用户维护一张自己的私有人际关系图谱：随手写下一段话（"今天和老张吃饭，他说跟小李闹掰了"），系统从中抽取人物、事实、关系和感受，生成**草稿**交给用户确认；确认后写入图谱。之后可以用自然语言对图谱提问，每个回答都带**出处**。

> 领域术语（记录、草稿、事实、关系、感受、可信度、意图、反问……）以 [CONTEXT.md](CONTEXT.md) 为准；视觉规范见 [DESIGN.md](DESIGN.md)。

## 主要功能

- **对话式输入**：不用手动切换"记录 / 提问"，系统按每条消息自动识别意图（记录、提问、无关）后分发；拿不准时先反问（[ADR-0005](docs/adr/0005-intent-routing-replaces-explicit-mode.md)）。
- **抽取与草稿**：从记录中抽取人物、事实、关系类型、感受和可信度，生成草稿；缺关键信息时附带补充追问；用户确认后才写入图谱。
- **两层关系模型**：底层是 Graphiti 事实边（可追溯到原始记录），上层是自建的关系节点，归纳关系类型、认识途径、介绍人和当前状态（[ADR-0004](docs/adr/0004-two-layer-relationship-model.md)）。
- **问答**：基于图谱回答自然语言问题，支持指代确认和连续追问（参考最近 3 轮、30 分钟内的问答）。
- **人物画像与关系图谱可视化**：人物详情、关系筛选、图谱视图（sigma.js）。
- **多租户隔离**：租户范围由服务端强制，用户之间的数据完全隔离（[ADR-0001](docs/adr/0001-graphiti-on-neo4j-with-enforced-tenant-scope.md)）。
- **邀请码注册与每日额度**：按北京时间计，每天有录入和提问次数上限。

## 技术栈

| 层 | 技术 |
| --- | --- |
| 前端 `apps/web` | React 19、Vite、TypeScript、Tailwind CSS 4、Radix UI、TanStack Query、React Router、sigma.js / graphology、Storybook |
| 后端 `apps/api` | Python 3.12、FastAPI、Pydantic、SQLAlchemy（async）、Alembic、graphiti-core 0.31 |
| 存储 | Neo4j 5.26（图谱，以它为准）、PostgreSQL 16（用户、邀请码、记录原文、草稿等）（[ADR-0003](docs/adr/0003-neo4j-is-graph-source-of-truth.md)） |
| 大模型 | DeepSeek（对话、抽取、问答）、通义千问 `text-embedding-v4`（向量），均通过 OpenAI 兼容接口接入（[ADR-0002](docs/adr/0002-mainland-china-data-and-llm.md)） |
| 工具链 | pnpm（monorepo）、uv、Biome、Ruff、mypy、Vitest、pytest、Playwright |
| 部署 | Docker Compose + nginx，见 [deploy/README.md](deploy/README.md) |

## 目录结构

```
.
├── apps/
│   ├── api/              # FastAPI 后端
│   │   ├── src/weft/     # domain / services / repositories / routes / extraction / llm / eval
│   │   ├── migrations/   # Alembic 迁移
│   │   ├── contracts/    # 前后端共享的 JSON Schema（草稿、回答、关系分类）
│   │   ├── eval/         # 抽取、意图、问答的质量评测数据集
│   │   └── tests/        # unit / service / route 测试，以及 LLM 回放 fixtures
│   └── web/              # React 前端（页面、组件、Storybook、设计 token）
├── tests/e2e/            # Playwright 端到端测试（BOT、walkthrough）
├── deploy/               # stage / production 部署脚本与配置
├── docs/
│   ├── adr/              # 架构决策记录
│   ├── specs/            # 各迭代的需求规格
│   ├── reports/          # 开发报告与 stage 测试报告
│   ├── design/           # 历史设计稿
│   └── prototypes/       # HTML 原型
├── CONTEXT.md            # 领域术语表
├── DESIGN.md             # 设计系统
└── docker-compose.yml    # 本地开发用的 Postgres + Neo4j
```

## 本地开发

### 前置要求

- Node.js ≥ 22，pnpm 10
- Python 3.12 与 [uv](https://docs.astral.sh/uv/)
- Docker（运行 Postgres 和 Neo4j）
- DeepSeek 与 DashScope 的 API Key（只在真正调用模型时需要；测试使用回放的 fixtures）

### 1. 启动数据库

```bash
docker compose up -d
```

会启动 Postgres（`:5432`，用户名、密码、库名均为 `weft`）和 Neo4j（`:7687`，浏览器 `:7474`，`neo4j / weft-dev-password`）。

### 2. 启动后端

```bash
cd apps/api
cp .env.example .env          # 填入 DEEPSEEK_API_KEY、DASHSCOPE_API_KEY，并修改 SESSION_SECRET
uv sync
uv run alembic upgrade head
uv run uvicorn weft.main:app --factory --reload --port 8000
```

所有配置项及其说明见 [apps/api/.env.example](apps/api/.env.example)，与 `weft.settings.Settings` 一一对应。

### 3. 启动前端

```bash
pnpm install
pnpm dev                      # http://localhost:5173，/api 代理到 http://127.0.0.1:8000
```

可以用 `WEFT_WEB_PORT` 改端口，用 `WEFT_API_URL` 改后端地址。

### 4. 生成邀请码并注册

注册需要邀请码：

```bash
cd apps/api
uv run python -m weft.cli invites generate 3
```

### 管理命令

```bash
uv run python -m weft.cli invites generate N                # 生成 N 个邀请码
uv run python -m weft.cli invites list                      # 查看邀请码及使用情况
uv run python -m weft.cli invites revoke CODE               # 作废未使用的邀请码
uv run python -m weft.cli seed --user LOGIN [--size N]      # 往空图谱写入种子数据
uv run python -m weft.cli embeddings backfill --user LOGIN  # 补齐缺失的向量
uv run python -m weft.cli summaries refresh --user LOGIN    # 重新生成过期的综合描述
```

## 测试

### 前端与端到端（仓库根目录）

```bash
pnpm lint                 # Biome
pnpm typecheck
pnpm test:unit            # Vitest 单元测试
pnpm test:stories         # Storybook 组件测试（浏览器）
pnpm test:all             # 以上全部
pnpm e2e:bot              # Playwright 端到端测试（回放 LLM，需要 docker compose 的数据库）
```

### 后端（`apps/api`）

```bash
uv run pytest -m unit     # 纯函数和内存假实现，不连数据库
uv run pytest             # 全部（service / route 测试需要 docker compose 的 Neo4j + Postgres）
uv run ruff check .
uv run mypy
```

测试中的大模型调用走录制 / 回放机制（`LLM_REPLAY_MODE`，fixtures 在 `apps/api/tests/fixtures/llm/`），CI 不访问真实模型。

### 质量评测（调用真实模型，不进 CI）

```bash
cd apps/api
uv run python -m weft.eval extraction   # 抽取质量
uv run python -m weft.eval questions    # 补充追问
uv run python -m weft.eval qa           # 问答
uv run python -m weft.eval intent       # 意图识别
uv run python -m weft.eval clarify      # 反问
```

数据集和评分说明见 [apps/api/eval/](apps/api/eval/)。

## 部署

stage 和 production 各是一套独立的 Docker Compose 栈，通过根目录脚本操作：

```bash
pnpm deploy:stage           # 构建镜像、启动并检查 /api/health
pnpm versions:stage         # 查看运行中的版本
pnpm logs:stage             # 跟踪日志
pnpm invites:stage generate 5
```

首次部署、密钥配置和镜像源等细节见 [deploy/README.md](deploy/README.md)。

## 文档

- [CONTEXT.md](CONTEXT.md)：领域术语表
- [DESIGN.md](DESIGN.md)：设计系统（颜色、字体、组件规范）
- [docs/adr/](docs/adr/)：架构决策记录
- [docs/specs/](docs/specs/)：需求规格（MVP、图谱可视化、意图识别、反问、连续追问等）
- [docs/reports/](docs/reports/)：开发与测试报告
