# Label Studio 项目架构与开发框架

> **版本**: 1.24.0.dev0 | **许可证**: Apache-2.0 | **组织**: HumanSignal

---

## 1. 项目概述

Label Studio 是一个开源数据标注工具，支持音频、文本、图片、视频、时间序列等多种数据类型的标注。它由四个核心仓库组成：

| 仓库 | 说明 |
|------|------|
| [label-studio](https://github.com/HumanSignal/label-studio) | **主仓库** — 后端服务 + 前端应用 + 数据管理器 |
| [label-studio-sdk](https://github.com/HumanSignal/label-studio-sdk) | Python SDK，用于构建自动化与集成 |
| [label-studio-converter](https://github.com/HumanSignal/label-studio-converter) | 格式转换器，标签格式 ↔ 各种 ML 库格式 |
| [label-studio-ml-backend](https://github.com/HumanSignal/label-studio-ml-backend) | ML 后端接口和示例 |

---

## 2. 整体技术栈

### 2.1 后端

| 层次 | 技术 | 版本 |
|------|------|------|
| 语言 | Python | ≥3.10, <4 |
| Web 框架 | Django | 5.1.x |
| REST API | Django REST Framework | 3.15.2 |
| API 文档 | drf-spectacular (OpenAPI) | 0.28.0 |
| 数据库 (开发) | SQLite | — |
| 数据库 (生产) | PostgreSQL | 17 (via pgautoupgrade) |
| 任务队列 | Redis + django-rq | 3.1 |
| Web 服务器 (生产) | uWSGI + Nginx | — |
| 包管理 | Poetry | ≥2.0.0 |
| 认证 | djangorestframework-simplejwt | 5.4.0 |
| 云存储 | boto3, google-cloud-storage, azure-storage-blob | — |
| ML 集成 | OpenAI SDK | 1.x |
| 错误追踪 | Sentry | — |
| 功能开关 | LaunchDarkly | — |

### 2.2 前端

| 层次 | 技术 | 版本 |
|------|------|------|
| 语言 | TypeScript | — |
| UI 框架 | React | 18.3.1 |
| Monorepo 管理 | NX | 21.4.0 |
| 构建工具 | Webpack 5 | — |
| CSS | Tailwind CSS 4 + CSS Modules | — |
| 状态管理 | mobx-state-tree 3.16 / jotai 2.11 | — |
| 组件库 | @humansignal/ui (自建) + antd 4 + shadcn/ui (Radix) | — |
| HTTP 客户端 | @tanstack/react-query 4 | — |
| 包管理 | Yarn | — |
| 单元测试 | Jest 30 + @testing-library/react | — |
| 集成测试 | Cypress 14 | — |
| 代码质量 | Biome | 2.x |
| 组件文档 | Storybook 9 | — |

### 2.3 基础设施

| 工具 | 用途 |
|------|------|
| Docker + Docker Compose | 容器化开发/部署 |
| GitHub Actions | CI/CD（40+ workflow） |
| Nginx | 反向代理 + 静态文件 |
| Poetry | Python 依赖管理 |
| NX | 前端 monorepo 编排 |

---

## 3. 项目目录结构

```
label-studio/
├── label_studio/              # 🔧 后端 Django 应用
│   ├── core/                  #    Django 核心（settings、URL 路由、中间件、模板）
│   │   ├── settings/          #       配置分层: base.py → label_studio.py
│   │   ├── utils/             #       工具函数
│   │   ├── management/        #       Django 管理命令
│   │   └── migrations/        #       数据库迁移
│   ├── server.py              #   入口脚本 (label-studio 命令)
│   ├── manage.py              #   Django manage.py
│   ├── tasks/                 #   任务管理模块
│   ├── projects/              #   项目管理模块
│   ├── organizations/         #   组织/多租户
│   ├── users/                 #   用户认证与权限
│   ├── annotation_templates/  #   标注模板
│   ├── data_import/           #   数据导入
│   ├── data_export/           #   数据导出
│   ├── data_manager/          #   数据管理器后端
│   ├── io_storages/           #   云存储集成
│   ├── labels_manager/        #   标签管理
│   ├── ml/                    #   ML 后端集成
│   ├── ml_models/             #   ML 模型管理
│   ├── ml_model_providers/    #   ML 模型提供商
│   ├── webhooks/              #   Webhook
│   ├── fsm/                   #   有限状态机
│   ├── jwt_auth/              #   JWT 认证
│   ├── session_policy/        #   会话策略
│   ├── templates/             #   Django 模板
│   ├── tests/                 #   后端测试
│   └── feature_flags.json     #   功能开关配置
├── web/                       # 🎨 前端 Monorepo (NX)
│   ├── apps/
│   │   ├── labelstudio/       #   Label Studio 主应用
│   │   ├── labelstudio-e2e/   #   端到端测试
│   │   └── playground/        #   独立开发环境
│   ├── libs/
│   │   ├── editor/            #   标注编辑器 (Label Studio Frontend)
│   │   ├── datamanager/       #   数据管理器
│   │   ├── ui/                #   共享 UI 组件库 (@humansignal/ui)
│   │   ├── core/              #   核心工具库 (@humansignal/core)
│   │   ├── app-common/        #   应用公共模块
│   │   ├── frontend-test/     #   前端测试工具
│   │   └── storybook/         #   Storybook 配置
│   ├── nx.json                #   NX monorepo 配置
│   ├── package.json           #   根 package.json
│   ├── webpack.config.js      #   Webpack 配置
│   ├── tailwind.config.js     #   Tailwind 配置
│   └── biome.json             #   Biome 配置
├── deploy/                    # 🚀 部署配置
│   ├── docker-entrypoint.sh   #   Docker 入口脚本
│   ├── nginx/                 #   Nginx 配置与证书
│   ├── pgsql/                 #   PostgreSQL 配置与证书
│   └── uwsgi.ini              #   uWSGI 配置
├── docs/                      # 📖 文档站 (Hexo)
├── scripts/                   # 📜 辅助脚本
├── pyproject.toml             #   Python 项目元数据 + Poetry + Ruff
├── Makefile                   #   常用命令快捷方式
├── Dockerfile                 #   生产镜像
├── Dockerfile.development     #   开发镜像
├── docker-compose.yml         #   生产环境编排
└── docker-compose.minio.yml   #   MinIO 附加服务
```

---

## 4. 后端架构

### 4.1 启动流程

```
label-studio 命令
  → label_studio/server.py: main()
    → _setup_env()                    # 设置 DJANGO_SETTINGS_MODULE
    → call_command('migrate')         # 自动运行迁移
    → _app_run(host, port)            # 启动 Django runserver 或 uWSGI
```

### 4.2 配置层级

```
core/settings/base.py          ← 基础配置（数据库、中间件、日志等）
        ↓ 继承
core/settings/label_studio.py  ← 生产/开发配置（读取环境变量）
```

**关键环境变量**：
- `DJANGO_DB`: `sqlite` (开发) 或 `default` (PostgreSQL)
- `DEBUG`: 调试模式
- `LOG_LEVEL`: 日志级别
- `DJANGO_SETTINGS_MODULE`: 固定为 `core.settings.label_studio`

### 4.3 Django App 模块一览

| 模块 | 职责 |
|------|------|
| `core` | 核心配置、路由、中间件、权限、参数解析 |
| `tasks` | 标注任务 CRUD、任务分配、任务锁定 |
| `projects` | 项目管理、标注配置、成员管理 |
| `organizations` | 多租户组织管理 |
| `users` | 用户注册、登录、权限 |
| `data_import` | 数据导入（JSON、CSV、云存储等） |
| `data_export` | 数据导出（多种格式） |
| `data_manager` | 数据管理器 API（列管理、过滤器、视图） |
| `io_storages` | 云存储连接器（S3、GCS、Azure） |
| `labels_manager` | 标签模板管理 |
| `ml` / `ml_models` / `ml_model_providers` | ML 后端集成 |
| `webhooks` | Webhook 触发与通知 |
| `fsm` | 有限状态机（审批流、标注流） |
| `jwt_auth` | JWT 签发与验证 |
| `session_policy` | 会话超时、并发控制 |

### 4.4 ORM & 数据库

- 开发环境使用 **SQLite**，生产使用 **PostgreSQL 17**
- Django ORM，迁移文件位于各模块的 `migrations/` 目录
- 使用 `django-migration-linter` 检查迁移安全性

---

## 5. 前端架构

### 5.1 Monorepo 结构 (NX)

```
web/
├── apps/
│   └── labelstudio/     ← 主应用：集成所有前端模块
├── libs/
│   ├── editor/          ← 标注编辑器（独立可嵌入）
│   ├── datamanager/     ← 数据管理器
│   ├── ui/              ← 共享 UI 组件库
│   ├── core/            ← 核心工具库
│   └── ...
└── (NX 配置)
```

### 5.2 三大核心模块

#### 5.2.1 Label Studio App (`apps/labelstudio`)

主应用入口，负责：
- 路由管理与页面渲染
- 页面可以走 Django 模板（回退方案）或 React 组件
- 集成 editor、datamanager 等库

**页面创建流程**：
```
1. 在 web/apps/labelstudio/src/pages/ 下创建页面集目录
2. 创建 React 组件，设置 .title 和 .path 静态属性
3. 在页面集 index.js 中导出
4. 在 pages/index.js 中注册页面集
5. 在后端 urls.py 中添加对应 URL（避免 404）
```

#### 5.2.2 Label Studio Frontend — 标注编辑器 (`libs/editor`)

核心技术：**React 18 + mobx-state-tree 3.16**

核心目录结构：
```
libs/editor/src/
├── LabelStudio.tsx       # 主组件入口
├── Component.jsx         # 核心组件
├── standalone.js         # 独立模式入口
├── configureStore.js     # MST store 配置
├── tags/                 # 标注标签（物体识别、分类等）
├── regions/              # 标注区域管理
├── tools/                # 标注工具
├── stores/               # MST 状态树
├── components/           # UI 组件
├── core/                 # 核心逻辑
├── utils/                # 工具函数
├── mixins/               # 混入
└── hooks/                # React Hooks
```

**运行模式**：
- **嵌入模式**：嵌入在 Label Studio App 中，通过 Django 加载
- **独立模式** (`yarn lsf:serve`)：localhost:3000，用于独立开发和测试
- **Playground 模式**：用于 UI 组件联调

#### 5.2.3 Data Manager (`libs/datamanager`)

数据探索工具，支持：
- 网格视图和列表视图
- 自定义列显示
- 高级过滤与排序
- 与标注编辑器的事件联动

独立运行时需配置 `.env`：
```
NX_API_GATEWAY=http://localhost:8080/api/dm
LS_ACCESS_TOKEN=<your-token>
```

### 5.3 状态管理策略

| 库 | 用途 | 使用场景 |
|-----|------|---------|
| **mobx-state-tree** | 标注编辑器核心状态 | 标注数据、工具状态、区域管理 |
| **jotai** | 应用级原子状态 | 全局 UI 状态、用户偏好 |
| **@tanstack/react-query** | 服务端状态 | API 数据获取、缓存、同步 |

### 5.4 构建命令速查

```bash
# 在 web/ 目录下执行

# 主应用
yarn ls:dev        # HMR 开发模式
yarn ls:watch      # 持续构建（文件变更自动重编译）
yarn ls:build      # 生产构建
yarn ls:unit       # 单元测试
yarn ls:e2e        # 端到端测试

# 标注编辑器
yarn lsf:watch     # 持续构建
yarn lsf:serve     # 独立模式运行 (port 3000)
yarn lsf:unit      # 单元测试
yarn lsf:integration  # Cypress 集成测试

# 数据管理器
yarn dm:watch      # 持续构建
yarn dm:unit       # 单元测试

# 全局
yarn build         # 全部生产构建
yarn dev           # HMR 开发模式
yarn watch         # 持续构建模式
yarn test:unit     # 全部单元测试
yarn ui:serve      # Storybook (port 4400)
```

---

## 6. 设计系统

### 6.1 设计原则

- **Personality**: Human, optimistic, lighthearted, reliable, adaptable, fine-crafting
- **WCAG 2.1 Level AA** 可访问性合规
- 键盘导航、语义化 HTML、ARIA 属性、焦点指示器

### 6.2 设计令牌 (Design Tokens)

**位置**: `web/libs/ui/src/tokens/tokens.prefix.css`

**关键规则**：始终使用语义令牌，禁止硬编码数值。

| 类别 | ✅ 使用 | ❌ 禁止 |
|------|---------|---------|
| 间距 | `p-tight`, `m-base`, `gap-wide` | `p-200`, `m-400` |
| 排版 | `text-body-medium`, `text-label-small` | `text-16`, `text-14` |
| 颜色 | `bg-primary-surface`, `text-neutral-content` | `bg-grape-600` |

**颜色语义分类**：
- Primary: 品牌色 (grape/blue)
- Neutral: 灰度 (sand)
- Positive: 成功 (kale/green)
- Negative: 错误 (persimmon/red)
- Warning: 警告 (canteloupe/orange)

**暗色模式**：自动支持，使用语义令牌即可。

### 6.3 组件库 (@humansignal/ui)

**位置**: `web/libs/ui/src/lib/`

**导入**: `import { Button, Badge, Message } from '@humansignal/ui'`

**关键规则**：
- 始终使用 `<Button>` 而非 `<button>`
- 使用 `<EmptyState>` 渲染空状态
- 使用 `<Message>` 渲染信息提示框
- 使用 `<Tooltip>` 渲染提示
- 使用 `<Modal>` 渲染弹窗（含 Modal.Footer 标准布局）

**组件变体规范**：
- State: `primary`, `neutral`, `positive`, `negative`, `warning`, `gradient`
- Size: `smaller` (24px), `small` (32px), `medium` (40px), `large` (48px+)
- Look: `filled`, `outlined`, `string`

**反模式**：
- ❌ 使用数值令牌或硬编码颜色
- ❌ 行内样式（破坏暗色模式）
- ❌ 从 `/src/shad/` 直接导入（应通过 `@humansignal/ui`）
- ❌ 一个页面多个 primary/filled 按钮
- ❌ 重复造轮子（先检查 `@humansignal/ui` 中是否已有）

### 6.4 Storybook

```bash
cd web && yarn ui:serve     # 启动 Storybook (port 4400)
```

每个组件必须有 Storybook stories。

---

## 7. 开发环境搭建

### 7.1 本地开发（推荐）

**前置条件**: Python 3.12+, Node 22, Poetry, Yarn

```bash
# 1. 安装后端依赖
poetry install

# 2. 安装前端依赖
cd web && yarn install --frozen-lockfile

# 3. 运行后端（SQLite 模式，自动迁移）
make run-dev
# 等价于:
# DJANGO_DB=sqlite DEBUG=true poetry run python label_studio/manage.py runserver

# 4. 运行前端（HMR 模式）
make frontend-dev
# 等价于: cd web && yarn run dev
```

**HMR 配置**：在项目根目录创建 `.env`：
```
FRONTEND_HMR=true
```
前端 HMR 运行在 `localhost:8010`，Django 在 `localhost:8080`。

### 7.2 Docker 开发

```bash
# 设置 Docker 开发环境
make docker-dev-setup

# 启动所有服务（app + db + nginx）
make docker-run-dev

# 运行迁移
make docker-migrate-dev
```

### 7.3 数据库迁移

```bash
# 运行现有迁移
make migrate-dev

# 创建新迁移
make makemigrations-dev
```

### 7.4 Django Shell

```bash
make shell-dev
# 等价于: poetry run python label_studio/manage.py shell_plus
```

### 7.5 其他 Make 命令

| 命令 | 说明 |
|------|------|
| `make run-dev` | 启动 Django 开发服务器 (SQLite) |
| `make migrate-dev` | 运行数据库迁移 |
| `make frontend-dev` | 启动前端 HMR 开发服务器 |
| `make frontend-build` | 生产构建前端 |
| `make test` | 运行后端测试 |
| `make fmt` | 格式化变更文件 (pre-commit) |
| `make fmt-all` | 格式化全部文件 |
| `make configure-hooks` | 安装 pre-push 钩子 |
| `make update-urls` | 生成全量 URL 列表 |
| `make generate-swagger` | 生成 OpenAPI swagger.json |

---

## 8. 代码质量与 CI/CD

### 8.1 Linting

| 语言 | 工具 | 配置 |
|------|------|------|
| Python | **Ruff** | `pyproject.toml` `[tool.ruff]` |
| TypeScript/CSS | **Biome** | `web/biome.json` |
| 拼写检查 | **codespell** | `.codespellrc` |
| 安全扫描 | **Gitleaks** + **Bandit** | `.gitleaks.toml` |
| 提交规范 | **pre-commit** | `.pre-commit-config.yaml` |

### 8.2 Pre-commit 钩子

```bash
make configure-hooks    # 安装 pre-push 钩子
make fmt-check          # 检查分支变更
make fmt-check-all      # 检查全仓库
```

Pre-push 阶段自动运行：
- `ruff-check` + `ruff-format` (Python)
- `biome-check` (TypeScript/CSS)

### 8.3 Git 提交规范

- `feat:` — 新功能
- `fix:` — Bug 修复
- `docs:` — 文档更新
- 遵循 [Conventional Commits](https://www.conventionalcommits.org/)

### 8.4 CI/CD (GitHub Actions)

核心 workflow：

| Workflow | 触发条件 | 说明 |
|----------|---------|------|
| `tests.yml` | PR / push | 后端 Python 测试 |
| `tests-yarn-unit.yml` | PR / push | 前端单元测试 |
| `tests-yarn-lsf.yml` | PR / push | 编辑器集成测试 |
| `cicd_pipeline.yml` | master push | 完整 CI/CD 流水线 |
| `cicd_pipeline_develop.yml` | develop push | 开发分支 CI/CD |
| `docker-build.yml` | release | Docker 镜像构建 |
| `build_pypi.yml` | release | PyPI 发布 |
| `ruff.yml` | PR | Python 代码风格 |
| `biome.yml` | PR | 前端代码风格 |
| `codespell.yml` | PR | 拼写检查 |
| `gitleaks.yml` | PR | 密钥泄露检查 |

### 8.5 测试策略

**后端测试**：
```bash
make test
# 等价于: cd label_studio && pytest -v -m "not integration_tests"
```

- 单元测试: pytest, pytest-django
- API 测试: tavern
- 数据库: 同时测试 SQLite 和 PostgreSQL

**前端测试**：
```bash
yarn test:unit            # 全部单元测试
yarn lsf:integration      # 编辑器集成测试 (Cypress)
yarn ls:e2e               # 端到端测试
```

- 单元测试: Jest + @testing-library/react
- 集成测试: Cypress (含可视化截图对比)
- 端到端测试: Cypress

---

## 9. Docker 部署架构

### 9.1 生产镜像 (Dockerfile)

多阶段构建：

```
Stage 1: frontend-builder    → 编译前端资源
Stage 2: venv-builder        → 安装 Python 依赖 + collectstatic
Stage 3: py-version-generator → 生成版本信息
Stage 4: production          → 最终镜像（Python + Nginx + 应用代码）
```

**最终镜像**：
- 基础: `python:3.12-slim`
- Web 服务器: Nginx (反向代理)
- 应用服务器: uWSGI
- 入口: `deploy/docker-entrypoint.sh`
- 暴露端口: `8080`
- 用户: `1001` (非 root)

### 9.2 Docker Compose 服务

`docker-compose.yml` 定义三个服务：

```
nginx (port 8080, 8081)
  ↓ 反向代理
app (uWSGI, port 8000)
  ↓ 数据库连接
db (PostgreSQL 17, pgautoupgrade)
```

数据卷：
- `./mydata` → 应用数据
- `./postgres-data` → 数据库文件

---

## 10. 关键文件索引

| 文件/目录 | 用途 |
|-----------|------|
| `pyproject.toml` | Python 项目元数据、依赖、Ruff 配置 |
| `Makefile` | 开发常用命令快捷方式 |
| `label_studio/server.py` | Django 应用入口 |
| `label_studio/core/settings/base.py` | Django 基础配置 |
| `label_studio/core/settings/label_studio.py` | Django 环境配置 |
| `web/package.json` | 前端依赖与脚本 |
| `web/nx.json` | NX monorepo 配置 |
| `web/webpack.config.js` | Webpack 配置 |
| `web/tailwind.config.js` | Tailwind CSS 配置 |
| `web/biome.json` | Biome 代码质量配置 |
| `DESIGN.md` | 设计系统规范 |
| `CONTRIBUTING.md` | 贡献指南 |
| `Dockerfile` | 生产镜像 |
| `Dockerfile.development` | 开发镜像 |
| `docker-compose.yml` | 生产部署编排 |
| `.pre-commit-config.yaml` | Git 钩子配置 |
| `deploy/docker-entrypoint.sh` | Docker 容器入口脚本 |
