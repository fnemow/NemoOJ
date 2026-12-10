<div align="center">

# NemoOJ · nemo的算法小站

**支持 Java 8 / Python 3.12 / C++17 的全栈在线算法练习平台与隔离判题系统**

[![CI](https://github.com/fnemow/NemoOJ/actions/workflows/ci.yml/badge.svg)](https://github.com/fnemow/NemoOJ/actions/workflows/ci.yml)
[![Agent Evaluation](https://github.com/fnemow/NemoOJ/actions/workflows/agent-evaluation.yml/badge.svg)](https://github.com/fnemow/NemoOJ/actions/workflows/agent-evaluation.yml)
![Java](https://img.shields.io/badge/Java-17%20%7C%20Spring%20Boot%203.5-orange)
![Vue](https://img.shields.io/badge/Vue-3.5%20%7C%20TypeScript-42b883)
![Python](https://img.shields.io/badge/Python-3.12%20%7C%20LangGraph-3776ab)
![Docker](https://img.shields.io/badge/Sandbox-Docker%20%2B%20cgroup%20v2-2496ed)

[在线站点](https://www.fw-nemo.cn/) · [核心特性](#-核心特性) · [系统架构](#-系统架构) · [本地构建](#-本地构建与测试) · [部署指南](#-部署指南) · [文档索引](#-文档索引)

</div>

---

## 📖 项目简介

**NemoOJ** 是一个面向算法学习与代码评测的微服务架构在线判题系统（Online Judge）。平台支持 **Java 8**、**Python 3.12** 与 **C++17** 三种语言及 **ACM / 核心代码（FUNCTION）** 双模式评测，底层基于 Docker 容器与宿主机 cgroup v2 实现严格资源隔离，并集成基于 **LangGraph** 的异步 AI 辅助学习工作流（代码诊断分析、个性化刷题计划、私人题目生成与沙箱交叉验证、站点问答助手）。

> 在线访问：**[https://www.fw-nemo.cn/](https://www.fw-nemo.cn/)**

---

## ✨ 核心特性

### 1. 多语言与双模式判题
- **三语言评测引擎**：覆盖 **Java 8**、**Python 3.12** 与 **C++17（GCC 14）**，统一通过 `RuntimeCapabilities` 与策略版本校验。
- **ACM 与核心代码双模式**：核心代码（`FUNCTION`）模式由可信 Runner 自动生成评测驱动并剥离调试输出，支持基础类型、数组/矩阵、自定义节点与 **14 种 DSL 数据结构**（链表、二叉树等），`EXACT` 数值对比不经过浮点转换以避免 64 位大整数精度丢失。
- **可靠异步判题链路**：采用 **Outbox + RabbitMQ + 租约锁（Lease）+ `clientRequestId` 幂等键** 保障任务不丢失、不重复判题；支持在线试运行（Try-Run）与完整判题结果诊断。

### 2. 高隔离容器沙箱（`nemo-sandbox`）
- **最小权限容器隔离**：每次编译和每个测试用例独立拉起容器运行——**禁用网络（`networkDisabled`）**、**私有 cgroup namespace**、**只读根文件系统（`readonlyRootfs`）**、**全量 Drop Capabilities**、**`no-new-privileges`** 与非 root 用户（`65534:65534`），编译产物通过宿主机工作目录 `rw -> ro` 只读挂载交接给运行容器。
- **精确资源与异常管控**：显式配置 Linux CFS `CpuPeriod / CpuQuota`、PID 上限、内存与禁用 Swap、单文件 `RLIMIT_FSIZE`、64MB `/tmp` tmpfs 及 stdout/stderr 字节截断；直接从宿主机 `/host-cgroup` 读取 cgroup v2 的 `memory.peak` 与 `memory.events (oom_kill)`，避免高频 `docker exec` 采样开销。
- **四级优先级调度**：沙箱准入器按 **`FORMAL`（正式提交） > `TRY_RUN`（在线试运行） > `BACKGROUND`（后台验题） > `HEALTH`（健康检查）** 调度，结合 `cpuShares` 倾斜与空闲宽限期，确保后台任务不拖慢前台正常判题。

### 3. 做题工作台与平台管理
- **现代做题工作台**：基于 Vue 3 + Element Plus + Monaco Editor，支持题库标签筛选、自然题号、个人提交贡献日历、历史提交详情，以及按账号/题目版本/语言隔离的 IndexedDB 本地代码草稿。
- **安全与权限体系**：支持邀请码注册、用户角色权限控制、VIP 会员有效期管理、用户反馈处理、题目多版本发布与后台管理。

### 4. 异步 AI 学习工作流（`nemo-agent`）
- **多能力异步编排**：基于 **LangGraph + PostgreSQL Checkpoint + RabbitMQ**，提供提交代码分析、阶段性刷题计划生成、网站悬浮答疑助手、题目维护建议等功能。
- **私人题生成与沙箱实测闭环**：结合可信题目契约模板与双解法对照（标程 vs 暴力解 Oracle），将生成题目送入沙箱真实容器验证可行性；接入站内每日预算锁与 HMAC 签名回调鉴权，避免无限制 API 调用。

---

## 🏗️ 系统架构

### 模块交互拓扑

```mermaid
flowchart LR
    U["用户浏览器<br/>(Vue 3 / Monaco)"] --> P["Nginx / Gateway<br/>(Spring Cloud Gateway :8101)"]

    subgraph Core["核心微服务 (OJ-backend-microservice)"]
        US["user-service<br/>用户 / 权限 / VIP / 邀请码"]
        QS["question-service<br/>题库 / 提交 / 版本 / AI 任务"]
        JS["judge-service<br/>判题调度 / Lease / 对比"]
    end

    P --> US
    P --> QS
    QS -->|Outbox + RabbitMQ| JS
    JS -->|签名 HTTP / V2| SBX["nemo-sandbox<br/>Docker 隔离执行沙箱"]
    SBX -->|容器调度 & cgroup v2| DK["Java / Python / C++<br/>临时隔离容器"]

    QS -->|RabbitMQ / HMAC 回调| AG["nemo-agent<br/>LangGraph AI 工作流"]
    AG -->|Sandbox Validation| SBX
    AG --> PG[("PostgreSQL<br/>Checkpoints")]
    AG --> LLM["外部 LLM API"]

    US & QS --> DB[("MySQL 8.0 / Redis 7")]
```

### 仓库目录结构

| 目录 / 文件 | 说明 | 关键技术 |
| :--- | :--- | :--- |
| [`OJ-backend-microservice/`](OJ-backend-microservice) | 后端微服务（Gateway、User、Question、Judge 及共享模块） | Java 17, Spring Boot 3.5, Spring Cloud 2025 |
| [`nemo-sandbox/`](nemo-sandbox) | 独立 Docker 代码执行沙箱服务 | Java 17, `docker-java` 3.7.1, Prometheus Metrics |
| [`nemo-frontend/`](nemo-frontend) | 前端做题工作台与管理后台 | Vue 3.5, TypeScript, Vite 7, Element Plus, Monaco |
| [`nemo-agent/`](nemo-agent) | 异步 AI Agent 服务与离线/线上业务测评工具 | Python 3.12, LangChain 1.x, LangGraph, `aio-pika` |
| [`deploy/`](deploy) | Compose 编排、SQL 迁移（`V1`–`V22`）、运行时镜像与运维脚本 | Docker Compose, Nginx, WireGuard, HAProxy |
| [`build/`](build) | 构建基线文档、Maven 镜像配置与本地辅助脚本 | `maven-settings.xml`, OSV 安全扫描 |
| [`doc/`](doc)、[`record/`](record) | 系统设计文档、结构模板说明与性能优化记录 | 架构与验收资料 |

---

## 🛠️ 技术栈

| 层次 | 组件 / 依赖 |
| :--- | :--- |
| **后端微服务** | JDK 17 · Spring Boot `3.5.16` · Spring Cloud `2025.0.3` · Spring Cloud Alibaba `2025.0.0.0` · MySQL 8.0 · Redis 7 · RabbitMQ `3.13` |
| **隔离沙箱** | JDK 17 · `docker-java` `3.7.1`（HttpClient5）· Linux Docker（cgroup v2）· 运行时镜像（Java 8 / Python 3.12 / GCC 14 C++17） |
| **前端工作台** | Node.js `>=20.19.0` · Vue `3.5` · TypeScript `5.9` · Vite `7.1` · Pinia `3.0` · TanStack Vue Query `5.90` · Element Plus · Monaco Editor |
| **AI 工作流** | Python `>=3.12,<3.14` · LangGraph `1.x` · LangChain `1.x` · `langgraph-checkpoint-postgres` · `aio-pika` · PostgreSQL |

---

## 🚀 本地构建与测试

> 详细的 Maven 仓库代理、产物清单与分层测试说明见 [`build/README.md`](build/README.md)。

### 1. 后端微服务（`OJ-backend-microservice`）

仓库内置 [`build/maven-settings.xml`](build/maven-settings.xml)（使用阿里云 HTTPS 仓库代理；若需直连 Central，可替换其中的 `<url>`）：

```bash
cd OJ-backend-microservice

# 打包并执行全部单元测试（JDK 17 + Maven 3.6.3+）
mvn -s ../build/maven-settings.xml -B clean package

# 仅执行单元测试
mvn -s ../build/maven-settings.xml -B test
```

如需运行依赖真实 MySQL / Redis / RabbitMQ 的集成测试（`*IT.java`）：

```bash
# 先使用 deploy/migration 初始化测试库 nemo_oj_it，再执行：
IT_DB_PASSWORD='<口令>' mvn -s ../build/maven-settings.xml -B -P integration verify
```

### 2. Docker 判题沙箱（`nemo-sandbox`）

```bash
cd nemo-sandbox

# 编译打包与单元测试（纯计算服务，不依赖数据库）
mvn -s ../build/maven-settings.xml -B clean package
```

> 若在 Linux + Docker 环境下构建 Python 3.12 / C++17 / 分离式协议（`libjson-lite.a`）判题运行时镜像，或运行三语言 `FunctionDockerIT` 集成测试，请参考 [`deploy/runtimes/README.md`](deploy/runtimes/README.md)。

### 3. 前端工程（`nemo-frontend`）

详细开发边界与环境变量约定见 [`nemo-frontend/README.md`](nemo-frontend/README.md)：

```bash
cd nemo-frontend
cp .env.example .env.local
npm ci

# 启动开发服务器（http://localhost:5173，API 通过 Vite 代理到 :8101）
npm run dev

# 类型检查、代码规范、单元测试与生产构建（输出到 dist/）
npm run type-check
npm run lint
npm run test:unit
npm run build
```

> E2E 测试（`npm run test:e2e`）首次运行前需安装浏览器：`node ./node_modules/playwright/cli.js install chromium`。

### 4. AI Agent 与业务测评（`nemo-agent`）

详细测评说明见 [`nemo-agent/evaluation/BUSINESS_EVALUATION.md`](nemo-agent/evaluation/BUSINESS_EVALUATION.md)：

```bash
# 创建 Python 3.12 虚拟环境并安装测试依赖
python -m venv .venv
source .venv/bin/activate   # Windows PowerShell: .\.venv\Scripts\Activate.ps1
pip install -e './nemo-agent[test]'

# 运行评估器单测与离线全量 Mock 评测（不发起外部模型请求）
export PYTHONPATH="$PWD/nemo-agent"
pytest nemo-agent/tests/test_evaluation.py -q
python -m nemo_agent.evaluation check --split all
python -m nemo_agent.evaluation run --mode mock --split all --out build/eval-demo-01
```

---

## 📦 部署指南

仓库提供多种基于 Docker Compose 的部署模板：

- **单机标准部署**：[`deploy/docker-compose.yml`](deploy/docker-compose.yml) + [`deploy/DEPLOY.md`](deploy/DEPLOY.md)（含公网 `proxy`、`app`、`data`、`sandbox` 网络隔离）。
- **双机云上分离部署（核心 OJ + AI Agent 经 WireGuard 互通）**：[`deploy/TWO_HOST_DEPLOY.md`](deploy/TWO_HOST_DEPLOY.md)、[`deploy/compose.core-cloud.yml`](deploy/compose.core-cloud.yml)、[`deploy/compose.agent-cloud.yml`](deploy/compose.agent-cloud.yml) 及 4 GB 轻量叠加层 [`deploy/compose.core-4g-preview.yml`](deploy/compose.core-4g-preview.yml)。
- **公网 HTTPS 与故障手册**：[`deploy/PUBLIC_DEPLOY.md`](deploy/PUBLIC_DEPLOY.md)、[`deploy/RUNBOOK.md`](deploy/RUNBOOK.md)。

部署前核心准备步骤：

1. **复制并填写本地敏感配置**（所有 `REPLACE_ME` 与 API Key 均不可提交到 Git）：
   ```bash
   cp deploy/.env.example deploy/.env
   # 如需部署 AI Agent，同时准备 deploy/.env.agent（参考 deploy/.env.agent.example）
   ```
   ```powershell
   # PowerShell
   Copy-Item deploy/.env.example deploy/.env
   ```
2. **保证沙箱宿主机工作路径一致**：沙箱通过宿主机 Docker daemon 启动兄弟容器，务必按 [`deploy/DEPLOY.md`](deploy/DEPLOY.md) 将 `/var/lib/nemo-oj/sandbox` 同路径挂载并赋权 `65534:65534`。
3. **执行数据库迁移**：按顺序应用 [`deploy/migration/`](deploy/migration) 下的 `V1`–`V22` SQL 脚本（存量库可使用 [`deploy/migration/apply_migrations.sh`](deploy/migration/apply_migrations.sh)）。
4. **启动核心服务与准备判题镜像**：按 [`deploy/DEPLOY.md`](deploy/DEPLOY.md) 与 [`deploy/runtimes/README.md`](deploy/runtimes/README.md) 配置并校验带 digest 的语言镜像后逐段启动服务。

---

## 📚 文档索引

| 主题 | 文档 |
| :--- | :--- |
| 构建基线与分层测试 | [`build/README.md`](build/README.md) |
| 多语言运行时与沙箱验收 | [`record/introduction/MultiLanguage.md`](record/introduction/MultiLanguage.md) · [`deploy/runtimes/README.md`](deploy/runtimes/README.md) |
| RabbitMQ 与判题幂等调度 | [`record/introduction/RabbitMQ.md`](record/introduction/RabbitMQ.md) |
| AI Agent 架构与业务测评 | [`record/introduction/AIAgentImplementationDesign.md`](record/introduction/AIAgentImplementationDesign.md) · [`nemo-agent/evaluation/BUSINESS_EVALUATION.md`](nemo-agent/evaluation/BUSINESS_EVALUATION.md) |
| 前端设计规范与接口契约 | [`nemo-frontend/README.md`](nemo-frontend/README.md) · [`record/introduction/FrontendDesign.md`](record/introduction/FrontendDesign.md) |
| ACM 模板与自定义数据结构 | [`doc/ACMInputOutputTemplates.md`](doc/ACMInputOutputTemplates.md) · [`doc/DataStructureTemplates.md`](doc/DataStructureTemplates.md) |
| 单机 / 双机 / 公网部署与运维 | [`deploy/DEPLOY.md`](deploy/DEPLOY.md) · [`deploy/TWO_HOST_DEPLOY.md`](deploy/TWO_HOST_DEPLOY.md) · [`deploy/RUNBOOK.md`](deploy/RUNBOOK.md) |

---

## 🔒 安全与公开说明

- 数据库密码、模型 API Key、SMTP 授权码、HMAC 密钥及 TLS 私钥**只能保存在本地受限环境文件（如 `.env`）中，严禁提交到版本库**。
- 本公开仓库由开发工作区整理生成源码快照，不包含真实运行环境配置、数据库数据、Cookie、缓存与虚拟环境；部分部署模板含特定主机与网络示例参数，实际使用前请按目标环境核对并自行验证。
- 离线 Mock 评测（`nemo_agent.evaluation run --mode mock`）仅用于验证工作流与规则检查可运行性，不代表真实模型的业务准确率。
