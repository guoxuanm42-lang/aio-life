# AIO-LIFE 人生管理系统

AIO-LIFE 是一个面向个人长期数据沉淀的全栈人生管理系统，围绕「记录、复盘、统计、智能化调用」构建。系统将时间、目标、待办、饮食、运动、财务、想法、编程成长等个人数据统一收敛到一个平台，并进一步通过 LLM 与 MCP 工具协议，把结构化数据开放给 AI Agent 使用。

这个项目不是单一的 CRUD 后台，而是一个个人数据中台雏形：前端负责多场景数据录入与可视化，后端负责统一权限、数据建模、文件存储、统计分析、MCP 工具注册与调用链路，部署层通过 Docker Compose 将前端、后端、对象存储等服务组合运行。

## 项目特点

- 全栈闭环：从 Vue3 管理端、Spring Boot 后端、MySQL/Redis/MinIO 存储，到 Docker Compose 部署均有完整实现。
- 个人数据中台：覆盖时间管理、目标待办、饮食运动、财务收支、想法沉淀、纪念日、荣誉、设备、编程数据等多个真实生活场景。
- AI Native 设计：内置 LLM 会话、模型密钥管理、MCP 工具管理、Agent 调用文档，支持将系统能力暴露为可被 AI 调用的工具。
- 工具化 MCP 能力：已实现饮食记录、想法记录、时间记录等 MCP Tools，并配套工具 Schema、调用日志、鉴权、调试入口和文档。
- 数据可视化：围绕时间、财务、饮食、想法、编程数据提供统计面板、趋势图、分布图和概览卡片。
- 工程化实践：使用 Sa-Token 做认证授权，MyBatis-Plus 做数据访问，MinIO 做图片/文件对象存储，Actuator + Prometheus 指标做服务观测。

## 功能模块

| 模块 | 说明 |
|---|---|
| 认证与权限 | 登录注册、验证码、JWT Token、用户中心、菜单权限、后端动态菜单 |
| 时间管理 | 时间记录、分类配置、时间分布统计、日维度统计和趋势分析 |
| 目标与任务 | 目标管理、待办看板、任务类型、任务列、复盘配置 |
| 想法沉淀 | 想法记录、主题搜索、结构化详情、状态流转、统计洞察 |
| 饮食与运动 | 饮食记录、图片管理、食材/步骤、营养与历史统计、运动记录 |
| 财务管理 | 收入、支出、年度统计、财务看板、Excel 导入能力 |
| 编程成长 | GitHub、CSDN、LeetCode、B 站等编码/学习数据看板 |
| AI 与消息 | LLM 会话、聊天记录、模型 Key 管理、系统消息通知 |
| MCP 工具中心 | MCP 工具注册、Schema 生成、工具调用、调用日志、模拟调试 |
| 文件与对象存储 | MinIO 图片上传、对象命名规范、文件访问封装 |

## 技术栈

### 前端

- Vue 3 + TypeScript
- Vben Admin / Ant Design Vue
- Vite + Turbo + pnpm workspace
- Pinia、Vue Router、ECharts、XLSX
- Dockerfile 构建前端镜像

### 后端

- Java 21
- Spring Boot 3.3
- Spring MVC、Spring AOP、Spring Cache、Spring Mail
- MyBatis-Plus + Druid + MySQL
- Sa-Token + JWT + Redis
- MinIO 对象存储
- LangChain4j + MCP Java SDK
- Actuator + Micrometer + Prometheus
- JUnit 测试与 Maven 构建

### 部署与基础设施

- Docker Compose 编排
- MySQL / Redis / MinIO
- 后端业务端口：`45678`
- 后端监控端口：`45679`
- 前端访问端口：`8080`
- MinIO API / Console 端口由 `.env` 配置

## 架构概览

```text
                    ┌─────────────────────────┐
                    │ Vue3 / Vben Admin 前端   │
                    │ 数据录入 / 看板 / 调试台 │
                    └────────────┬────────────┘
                                 │ REST API
                    ┌────────────▼────────────┐
                    │ Spring Boot 后端服务     │
                    │ Auth / Record / MCP / AI │
                    └──────┬────────┬─────────┘
                           │        │
          ┌────────────────▼─┐    ┌─▼────────────────┐
          │ MySQL / Redis     │    │ MinIO             │
          │ 业务数据 / 缓存    │    │ 图片与对象存储     │
          └───────────────────┘    └──────────────────┘
                           │
                    ┌──────▼──────┐
                    │ MCP / LLM    │
                    │ Agent 调用层 │
                    └─────────────┘
```

## 目录结构

```text
.
├── aio-life-front-main/
│   └── aio-life-front-main/       # 前端工程，基于 Vue3 + Vben Admin
├── aio-life-serve-main/
│   └── aio-life-serve-main/       # 后端工程，基于 Spring Boot 3 + Java 21
├── docker-compose.yml             # 前后端与 MinIO 编排
└── README.md
```

后端关键目录：

```text
src/main/java/top/aiolife
├── core        # 通用响应、异常、工具类
├── sso         # 登录认证、用户中心、消息、API Key
├── record      # 人生记录核心业务模块
├── system      # 菜单与系统配置
├── llm         # LLM 会话与密钥管理
└── mcp         # MCP 工具注册、Schema、调用、日志与工具实现
```

前端关键目录：

```text
apps/web-antd/src
├── api         # 后端接口封装
├── router      # 路由与权限守卫
├── store       # Pinia 状态管理
└── views       # 业务页面与数据看板
```

## 快速启动

### 1. 准备环境

- JDK 21
- Maven 3.9+
- Node.js 20.12+
- pnpm 10+
- Docker / Docker Compose
- MySQL、Redis、MinIO

### 2. 配置环境变量

在项目根目录创建 `.env`，按需填写以下变量：

```env
AIO_LIFE_DB_URL=127.0.0.1:3306
AIO_LIFE_DB_PASSWORD=your_mysql_password
AIO_LIFE_REDIS_HOST=127.0.0.1
AIO_LIFE_REDIS_PORT=6379
AIO_LIFE_REDIS_PASSWORD=

MINIO_ENDPOINT=http://localhost:1300
MINIO_USER=aio_life
MINIO_PASSWORD=aio_life
MINIO_BUCKET_NAME=aiolife
MINIO_PORT=1300
MINIO_CONSOLE_PORT=1301
```

### 3. 初始化数据库

后端 SQL 位于：

```text
aio-life-serve-main/aio-life-serve-main/sql
```

建议按日期顺序执行建表和增量 SQL，`README.md` 与 `initial/` 目录可作为初始化参考。

### 4. Docker Compose 启动

```bash
docker compose up -d --build
```

访问入口：

- 前端：http://localhost:8080
- 后端 API：http://localhost:45678/api
- 后端监控：http://localhost:45679/actuator/prometheus
- MinIO Console：按 `.env` 中的 `MINIO_CONSOLE_PORT` 访问

## 本地开发

### 后端

```bash
cd aio-life-serve-main/aio-life-serve-main
mvn spring-boot:run
```

### 前端

```bash
cd aio-life-front-main/aio-life-front-main
pnpm install
pnpm dev:antd
```

## 简历亮点提炼

- 独立设计并实现一个覆盖多生活场景的个人数据管理平台，完成从需求拆分、数据建模、前后端开发到 Docker 部署的完整闭环。
- 基于 Spring Boot 3 + Java 21 构建后端服务，使用 MyBatis-Plus、Sa-Token、Redis、MinIO 等组件实现认证授权、数据访问、缓存与对象存储。
- 在传统管理系统基础上接入 LangChain4j 与 MCP 协议，将饮食记录、想法记录、时间记录等业务能力封装为 AI Agent 可调用工具。
- 设计 MCP 工具注册、Schema 生成、调用日志、鉴权校验和模拟调试链路，提升工具调用的可观测性和可维护性。
- 基于 Vue3 + TypeScript + Vben Admin 构建多模块后台，沉淀时间、财务、饮食、想法、编程成长等数据看板和可视化分析页面。
- 使用 Docker Compose 统一编排前端、后端、MinIO 等服务，并通过 Actuator + Prometheus 暴露监控指标，具备基础运维与可观测能力。

## 项目定位

AIO-LIFE 的核心价值是把碎片化的个人行为数据变成可沉淀、可查询、可统计、可被 AI 使用的结构化资产。它既是一个个人效率工具，也是一套面向 AI Agent 时代的个人数据服务端。
