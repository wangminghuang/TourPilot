# TourPilot（ClassTrack）

面向中小旅行社的业务全流程管理系统，覆盖 **客户 → 线路 → 导游 → 团组 → 订单 → 费用 → 报表** 的完整闭环，内置基于角色的访问控制（RBAC）。前后端分离，前端 React 19 + React Router v7，后端 Flask + PostgreSQL。

> 仓库名 `TourPilot`，代码内标识仍为 `ClassTrack`（`package.json` 的 `name`、Docker/IDE 配置沿用旧名），两者是同一个项目。

---

## 目录

- [功能模块](#功能模块)
- [角色与权限](#角色与权限)
- [技术栈](#技术栈)
- [系统架构](#系统架构)
- [目录结构](#目录结构)
- [数据模型](#数据模型)
- [快速开始](#快速开始)
- [环境变量](#环境变量)
- [API 一览](#api-一览)
- [前端路由](#前端路由)
- [Docker 部署](#docker-部署)
- [已知问题](#已知问题)
- [安全说明](#安全说明)

---

## 功能模块

| 模块 | 页面 | 主要能力 |
| --- | --- | --- |
| 工作台 | `/` | 各类业务数量统计、最近订单、团组预警、当前登录人信息 |
| 客户管理 | `/customers` | 客户建档（姓名、身份证、电话、紧急联系人、出行偏好）、客户订单联动、删除 |
| 线路管理 | `/routes` | 目的地、行程天数、景点、成人/儿童价、上下架状态、关联团组查看、删除 |
| 导游管理 | `/guides` | 导游档案（电话、从业年限、简介）、带团数量统计、删除 |
| 团组管理 | `/groups` | 按线路排期开班（出发/返回日期、成团人数、最少成团数）、状态汇总、取消团组、更换导游 |
| 订单管理 | `/orders` | 下单（客户 + 团组 + 人数）、应收/已收/尾款计算、未收款订单列表、取消订单（可扣手续费）、删除 |
| 费用管理 | `/expenses` | 按团组登记费用（类型、金额、说明）、按目的地与类型汇总、删除 |
| 报表中心 | `/reports` | 经营指标卡、月度成团趋势、线路热度、客户消费排行、团组利润（收入 − 支出） |
| 用户管理 | `/users` | 账号增删、角色分配、角色职责汇总（仅管理员） |
| 登录 | `/login` | 账号密码登录，Session 保持，登录/退出带全局加载动画 |

业务流转主线：

```mermaid
flowchart LR
  A[客户建档] --> B[线路维护]
  B --> C[排期开班<br/>团组]
  D[导游档案] -->|指派/更换| C
  A --> E[下单]
  C --> E
  E --> F[收款与尾款]
  C --> G[费用登记]
  E --> H[报表: 收入]
  G --> H
```

## 角色与权限

权限在 `backend/permissions.py` 的 `ROLE_PERMISSIONS` 中集中定义，后端用 `@permission_required("xxx")` 装饰器校验，前端按登录返回的 `permissions` 渲染菜单。

| 角色 | 可见模块 | 可执行操作 |
| --- | --- | --- |
| 管理员 | 全部 | 全部增删改，含用户管理、取消团组、更换导游、取消订单 |
| 销售 | 客户、订单、报表 | 客户增删、下单、删单、取消订单 |
| 计调 | 线路、导游、团组、报表 | 线路/导游/团组增删、取消团组、更换导游 |
| 财务 | 订单、费用、报表 | 查看订单、登记/删除费用 |
| 导游 | 导游、团组、报表 | 查看本人团组与相关报表 |

> 当前为“角色 → 权限点”的静态映射，粒度到模块级，未做数据行级隔离（例如销售只能查看自己的客户）。

## 技术栈

**前端**

| 项 | 版本 / 说明 |
| --- | --- |
| React | 19.2 |
| React Router | 7.15（框架模式，`ssr: false`，实际为 SPA + `react-router-serve`） |
| 语言 | TypeScript 5.9 |
| 样式 | TailwindCSS 4 + `tw-animate-css` |
| 组件 | shadcn/ui 4 + Radix UI + lucide-react + sonner（Toast） |
| 请求 | axios（`withCredentials: true` 携带 Session） |
| 构建 | Vite 7 + `@tailwindcss/vite` |
| 包管理 | pnpm（`pnpm-lock.yaml`） |
| 代码质量 | ESLint 10 + Prettier 3 |

**后端**

| 项 | 版本 / 说明 |
| --- | --- |
| 框架 | Flask ≥ 3.0，Blueprint 分层（`auth` / `api`） |
| 跨域 | flask-cors，`supports_credentials=True`，白名单来自 `CORS_ORIGINS` |
| 数据库驱动 | psycopg2-binary（`RealDictCursor`） |
| 会话 | Flask 原生 Session（Cookie，`SECRET_KEY` 签名） |
| 数据库 | PostgreSQL（7 张业务表） |
| 端口 | 5001 |

## 系统架构

```mermaid
flowchart TB
  subgraph Browser["浏览器（Client）"]
    UI["UI 组件层<br/>shadcn/ui · Radix · lucide"]
    RT["路由层<br/>app/routes 文件式路由"]
    DL["数据加载层<br/>loader · data-loader.ts · actions.ts"]
    AX["API 客户端<br/>axios · lib/api.ts"]
    UI --> RT --> DL --> AX
  end

  AX -->|"HTTP / JSON + Cookie<br/>/api/*"| FL

  subgraph Server["Flask 应用（5001）"]
    FL["路由层<br/>routes/auth.py · routes/api.py"]
    AU["鉴权与权限<br/>auth.py · permissions.py"]
    SV["服务层<br/>services/crud · orders · groups"]
    RP["数据访问层<br/>repositories/queries.py"]
    DB["连接与事务<br/>database.py"]
    FL --> AU --> SV --> RP --> DB
  end

  DB -->|psycopg2| PG[("PostgreSQL<br/>users · customers · routes · guides<br/>tour_groups · orders · expenses")]
```

分层约定：

- **路由层**：参数解析、权限校验、调用服务层，不写 SQL；
- **服务层**：承载业务规则（下单金额计算、取消订单扣费、更换导游、团组取消联动）；
- **数据访问层**：`repositories/queries.py` 集中所有 SQL，返回 `dict`，由 `database.serialize` 统一把 `Decimal` / `date` 转为 JSON 友好类型；
- 统一响应体 `{ "code": 0, "message": "...", "data": ... }`，异常由全局 `errorhandler` 兜底成 `code=500`。

## 目录结构

```text
TourPilot/
├── app/                        # 前端（React Router v7）
│   ├── components/             # 布局、页面容器、全局加载遮罩、状态提示、ui/（shadcn 基础组件）
│   ├── lib/
│   │   ├── api.ts              # axios 实例 + 各模块 API 封装 + 全部 TS 类型
│   │   ├── data-loader.ts      # 路由 loader 数据加载
│   │   ├── actions.ts          # 表单 action
│   │   ├── form.ts             # 表单字段工具
│   │   └── utils.ts            # cn() 等工具
│   ├── routes/                 # 页面：home / login / customers / routes-page / guides
│   │                           #       groups / orders / expenses / reports / users
│   ├── welcome/                # 欢迎页与 logo 资源
│   ├── routes.ts               # 路由表（layout + 页面）
│   ├── root.tsx                # 根组件、全局 Provider
│   └── app.css                 # Tailwind 入口与主题变量
├── backend/                    # 后端（Flask）
│   ├── app.py                  # create_app()、CORS、蓝图注册、/api/health
│   ├── auth.py                 # Session 用户加载、current_user_payload
│   ├── permissions.py          # 角色 → 权限点映射、permission_required
│   ├── config.py               # 环境变量与默认值
│   ├── database.py             # 连接、fetch_one/fetch_all/execute、serialize
│   ├── responses.py            # success() / error() 统一响应
│   ├── repositories/queries.py # 全部 SQL（统计、列表、报表）
│   ├── services/               # crud.py / orders.py / groups.py 业务规则
│   ├── routes/                 # auth.py / api.py 两个蓝图
│   └── requirements.txt
├── docs/ARCHITECTURE.md        # 更详细的架构与功能说明
├── schema.sql                  # 建表脚本（含 DROP，可重复初始化）
├── seed_data.py                # 演示数据（含 5 个角色账号）
├── Dockerfile                  # 前端多阶段构建镜像
├── package.json / pnpm-lock.yaml / pnpm-workspace.yaml
├── vite.config.ts / react-router.config.ts / tsconfig.json
└── components.json             # shadcn/ui 配置
```

## 数据模型

| 表 | 关键字段 | 关系 |
| --- | --- | --- |
| `users` | id, username(唯一), password, role | 角色：管理员 / 销售 / 计调 / 财务 / 导游 |
| `customers` | id, name, id_card, phone, emergency_contact, travel_preference | 1 : N `orders` |
| `routes` | id, destination, days, attractions, adult_price, child_price, status | 1 : N `tour_groups` |
| `guides` | id, name, phone, experience_years, description | 1 : N `tour_groups`（可空，`ON DELETE SET NULL`） |
| `tour_groups` | id, route_id, guide_id, departure_date, return_date, total_people, min_people, status | 1 : N `orders`、`expenses` |
| `orders` | id, customer_id, group_id, people_count, order_status, amount_receivable, amount_paid, balance | 多对一 客户 / 团组 |
| `expenses` | id, group_id, expense_type, amount, description | 多对一 团组 |

删除策略：删线路 / 客户 / 团组会级联删除其下团组、订单、费用（`ON DELETE CASCADE`）；删导游只把团组的 `guide_id` 置空。

## 快速开始

### 0. 前置要求

- Node.js ≥ 20、pnpm ≥ 9
- Python ≥ 3.10
- PostgreSQL ≥ 14（默认连接 `localhost:54321`，库名 `travel_agency`）

### 1. 初始化数据库

```bash
# 建库（端口按本地实际调整）
createdb -h localhost -p 54321 -U system travel_agency

# 建表 + 灌演示数据
psql -h localhost -p 54321 -U system -d travel_agency -f schema.sql
python seed_data.py
```

`schema.sql` 开头带 `DROP TABLE IF EXISTS`，可反复重建；`seed_data.py` 写入 5 个角色账号与样例业务数据。演示账号密码统一为 `123456`：

| 用户名 | 角色 |
| --- | --- |
| `admin` | 管理员 |
| `sales` | 销售 |
| `planner` | 计调 |
| `finance` | 财务 |
| `guide01` | 导游 |

### 2. 启动后端

```bash
python3 -m venv .venv

# Linux / macOS
source .venv/bin/activate
# Windows PowerShell
# .\.venv\Scripts\Activate.ps1

pip install -r backend/requirements.txt
python -m backend.app          # http://localhost:5001
```

健康检查：

```bash
curl http://localhost:5001/api/health
# {"code":0,"message":"ok","data":{"status":"healthy"}}
```

### 3. 启动前端

```bash
pnpm install
pnpm dev                       # http://localhost:5173
```

前端默认请求 `http://localhost:5001/api`，可用 `VITE_API_BASE_URL` 覆盖。跨域依赖后端 `CORS_ORIGINS` 允许 `http://localhost:5173` 并开启 `supports_credentials`，因此**必须带 Cookie**，不要随意更换前端域名。

### 4. 其他脚本

```bash
pnpm build        # 生产构建（输出 build/）
pnpm start        # 以 react-router-serve 启动构建产物
pnpm typecheck    # 类型检查
pnpm lint         # ESLint
pnpm format       # Prettier 格式化
```

## 环境变量

后端（`backend/config.py`，未设置时使用括号内默认值）：

| 变量 | 默认值 | 说明 |
| --- | --- | --- |
| `SECRET_KEY` | `travel-agency-api` | Session 签名密钥，**生产必须改** |
| `DATABASE_HOST` | `localhost` | PostgreSQL 主机 |
| `DATABASE_PORT` | `54321` | PostgreSQL 端口 |
| `DATABASE_NAME` | `travel_agency` | 库名 |
| `DATABASE_USER` | `system` | 用户名 |
| `DATABASE_PASSWORD` | `123456789` | 密码，**生产必须改** |
| `CORS_ORIGINS` | `http://localhost:5173` | 允许的前端源，多个用英文逗号分隔 |

前端：

| 变量 | 默认值 | 说明 |
| --- | --- | --- |
| `VITE_API_BASE_URL` | `http://localhost:5001/api` | 后端 API 基地址 |

## API 一览

统一前缀 `/api`，响应体 `{ code, message, data }`（`code=0` 为成功）。除 `/auth/login`、`/health` 外均需登录，并按权限点校验。

| 方法 | 路径 | 权限点 | 说明 |
| --- | --- | --- | --- |
| GET | `/health` | 公开 | 健康检查 |
| POST | `/auth/login` | 公开 | 登录，写入 Session |
| POST | `/auth/logout` | 登录 | 退出 |
| GET | `/auth/me` | 登录 | 当前用户与权限点 |
| GET | `/dashboard` | 登录 | 统计卡、最近订单、团组预警 |
| GET | `/users` | `users` | 用户列表 + 角色职责汇总 |
| POST | `/users` | `users` | 新建用户 |
| DELETE | `/users/<id>` | `delete_user` | 删除用户 |
| GET | `/customers` | `customers` | 客户列表 + 其订单 |
| POST | `/customers` | `customers` | 新建客户 |
| DELETE | `/customers/<id>` | `delete_customer` | 删除客户 |
| GET | `/routes` | `routes` | 线路列表 + 关联团组 |
| POST | `/routes` | `routes` | 新建线路 |
| DELETE | `/routes/<id>` | `delete_route` | 删除线路 |
| GET | `/guides` | `guides` | 导游列表 + 带团数 |
| POST | `/guides` | `guides` | 新建导游 |
| DELETE | `/guides/<id>` | `delete_guide` | 删除导游 |
| GET | `/groups` | `groups` | 团组列表 + 线路/导游选项 + 状态汇总 |
| POST | `/groups` | `groups` | 开班 |
| DELETE | `/groups/<id>` | `delete_group` | 删除团组 |
| POST | `/groups/<id>/cancel` | `cancel_group` | 取消团组 |
| POST | `/groups/<id>/change-guide` | `change_guide` | 更换 / 解除导游 |
| GET | `/orders` | `orders` | 订单列表 + 未收款订单 |
| POST | `/orders` | `orders` | 下单（计算应收、已收、尾款） |
| DELETE | `/orders/<id>` | `delete_order` | 删除订单 |
| POST | `/orders/<id>/cancel` | `cancel_order` | 取消订单（可传 `deduct_fee`） |
| GET | `/expenses` | `expenses` | 费用列表 + 按目的地/类型汇总 |
| POST | `/expenses` | `expenses` | 登记费用 |
| DELETE | `/expenses/<id>` | `delete_expense` | 删除费用 |
| GET | `/reports` | `reports` | 报表：指标卡、月度成团、线路热度、客户排行、团组利润 |

## 前端路由

| 路径 | 文件 | 备注 |
| --- | --- | --- |
| `/login` | `routes/login.tsx` | 独立页，不套布局 |
| `/` | `routes/home.tsx` | 工作台，包在 `components/layout.tsx` 中 |
| `/customers` | `routes/customers.tsx` | 客户管理 |
| `/routes` | `routes/routes-page.tsx` | 与前端路由常量重名，故文件名带 `-page` |
| `/guides` | `routes/guides.tsx` | 导游管理 |
| `/groups` | `routes/groups.tsx` | 团组管理 |
| `/orders` | `routes/orders.tsx` | 订单管理 |
| `/expenses` | `routes/expenses.tsx` | 费用管理 |
| `/reports` | `routes/reports.tsx` | 报表中心 |
| `/users` | `routes/users.tsx` | 仅管理员可见 |

## Docker 部署

`Dockerfile` 目前只构建**前端**（多阶段 `node:20-alpine` → `npm run build` → `react-router-serve`），后端需单独部署：

```bash
docker build -t tourpilot-web .
docker run -p 3000:3000 tourpilot-web
```

需要在构建期注入后端地址（Vite 变量在 build 阶段固化）：

```bash
docker build --build-arg VITE_API_BASE_URL=https://api.example.com/api -t tourpilot-web .
```

## 已知问题

- **Dockerfile 与仓库包管理器不一致**：仓库用 pnpm（`pnpm-lock.yaml`），Dockerfile 里是 `npm ci` + `package-lock.json`，直接 `docker build` 会因缺少 lock 文件失败。改成 `corepack enable && pnpm install --frozen-lockfile` 即可。
- **仓库内包含开发环境残留**：`.idea/`、`__pycache__/`，以及根目录旧版单文件 Flask 的遗留文件（`app.py`、`db.py`、`static/style.css`），可清理。
- **密码明文存储**：`users.password` 为明文，登录明文比对，生产应改为 `werkzeug.security` 哈希。
- **无自动化测试**：没有 `tests/`，也没有 CI 配置；后端 `requirements.txt` 未锁版本。
- **`docs/ARCHITECTURE.md` 写的是 SSR**，实际 `react-router.config.ts` 为 `ssr: false`（SPA 模式），以本 README 为准。

## 安全说明

- 首次部署前请务必修改 `SECRET_KEY` 与数据库密码，不要使用代码中的默认值；
- 演示账号（`admin/123456` 等）仅用于本地开发，上线前删除或改密；
- 生产环境建议在 Flask 前加 Nginx 反向代理并启用 HTTPS，Session Cookie 设置 `Secure` / `SameSite`；
- 请勿将数据库连接串、密钥等提交进仓库，统一走环境变量。

---

## License

仓库暂未声明开源许可证。如需对外分发，建议补充 `LICENSE`（如 MIT / Apache-2.0）。
