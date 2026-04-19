# 飞书电商后台智能助手
---

## 一句话描述

**飞书自然语言驱动的电商后台智能助手** —— 用户在飞书中发送自然语言命令，系统执行真实的电商后台操作（RPA + API），结果回传到飞书消息 / 卡片/多维表格。

---

## 项目定位

| 维度 | 描述 |
|------|------|
| **项目名称** | 飞书自然语言驱动的电商后台智能助手 |
| **本质** | 电商后台自动化平台（非问答机器人） |
| **目标** | 替代重复性后台工作，而非做聊天体验 |

---

## 范围边界

### In Scope（必须实现）

**4 个岗位**：产品、仓库、客服、财务

**核心能力**：
- 飞书自然语言消息入口 + 消息回执 + 卡片发送 + 卡片回调 + 多维表格台账
- LangGraph 主编排 + RAG 检索（真实参与业务）
- **RPA 主执行 + API 辅助执行**
- 任务状态机 + 幂等控制 + 重试机制 + 截图归档

---

## 技术栈

| 层级 | 技术选型 |
|------|----------|
| **后端框架** | Python 3.11+ + FastAPI 0.115 |
| **工作流编排** | LangGraph 0.2 |
| **数据存储** | PostgreSQL（正式） / SQLite（本地临时） |
| **ORM** | SQLAlchemy 2.0 |
| **向量库** | Milvus 2.4 |
| **异步任务** | Celery 5.4 + Redis 5.0 |
| **RPA 执行** | Playwright 1.49 / 影刀 |
| **飞书集成** | lark-oapi 1.4 |
| **日志** | 结构化日志（JSON） |
| **时区** | Asia/Shanghai |

**执行原则**：RPA 是主执行链路，API 是辅助执行链路。至少一个动作支持 `api` / `rpa` / `api_then_rpa_verify` 三种模式。

---

## 系统架构

### 架构图

```mermaid
%%{init: {'theme': 'dark'}}%%
graph TD
    A[飞书消息/卡片] --> B[FastAPI 网关]
    B --> C[幂等校验]
    C --> D[LangGraph 工作流]
    
    D --> E[load_task_context]
    E --> F[parse_command]
    F --> G[resolve_intent]
    G --> H[rag_command_interpretation]
    H --> I[rag_rule_augment]
    I --> J[execute_action]
    J --> K[finalize_result]
    
    K --> L[执行策略层]
    L --> M[API 执行]
    L --> N[RPA 执行]
    L --> O[API+RPA 验证]
    
    M --> P[WooCommerce]
    N --> P
    O --> P
    
    M --> Q[Odoo]
    N --> Q
    O --> Q
    
    M --> R[Chatwoot]
    N --> R
    O --> R
    
    P --> S[飞书消息回执]
    Q --> S
    R --> S
    
    S --> T[飞书卡片]
    S --> U[飞书多维表格]
    S --> V[PostgreSQL + Milvus]
    
    style A fill:#1e88e5,stroke:#ffffff,color:#ffffff
    style K fill:#43a047,stroke:#ffffff,color:#ffffff
    style P fill:#fb8c00,stroke:#ffffff,color:#ffffff
    style Q fill:#fb8c00,stroke:#ffffff,color:#ffffff
    style R fill:#fb8c00,stroke:#ffffff,color:#ffffff
    style T fill:#43a047,stroke:#ffffff,color:#ffffff
    style U fill:#43a047,stroke:#ffffff,color:#ffffff
```

### 数据流

```
飞书消息 → 幂等检查 → 入队 Celery → LangGraph 编排 → RAG 检索 → 
执行策略层 (API/RPA/API+RPA) → 平台调用 (Woo/Odoo/Chatwoot) → 
结果回传 (飞书消息 + 卡片 + 多维表格) → 归档 (PostgreSQL + Milvus + 截图)
```

---

## 四岗位业务动作

### 产品岗

| Intent | 功能 | 必填参数 | 可选参数 | 默认值 |
|--------|------|----------|----------|--------|
| `product.query_sku_status` | 查询 SKU 状态 | sku | platform | auto |
| `product.update_price` | 更新价格 | sku, target_price | currency, platform, reason | CNY, woo |
| `product.publish_product` | 上架商品 | sku | platform | woo |
| `product.unpublish_product` | 下架商品 | sku | platform | woo |
| `product.query_product_profile` | 查询商品档案 | sku | platform | auto |
| `product.export_product_list` | 导出商品列表 | date_from, date_to | status, platform | all, woo |
| `product.compare_woo_odoo_product` | 对比商品数据 | sku | - | - |
| `product.batch_update_prices` | 批量改价 | source_table | platform | woo |

### 仓库岗

| Intent | 功能 | 必填参数 | 可选参数 | 默认值 |
|--------|------|----------|----------|--------|
| `warehouse.query_pending_orders` | 查询待处理订单 | - | platform | woo |
| `warehouse.query_order_status` | 查询订单状态 | order_id | platform | woo |
| `warehouse.mark_order_processed` | 标记已处理 | order_id | platform | woo |
| `warehouse.mark_order_shipped` | 标记已发货 | order_id | platform | woo |
| `warehouse.fill_tracking_no` | 填写运单号 | order_id, tracking_no | carrier, platform | woo |
| `warehouse.query_inventory` | 查询库存 | sku | platform | odoo |
| `warehouse.compare_inventory` | 对比库存 | sku | - | - |
| `warehouse.export_picking_list` | 导出拣货单 | date_from, date_to | platform | woo |

### 客服岗

| Intent | 功能 | 必填参数 | 可选参数 | 默认值 |
|--------|------|----------|----------|--------|
| `customer.query_order_status` | 查询订单状态 | order_id | platform | woo |
| `customer.list_recent_conversations` | 查询最近会话 | limit | - | 5 |
| `customer.get_conversation_summary` | 获取会话摘要 | conversation_id | - | - |
| `customer.get_last_customer_message` | 获取客户最后消息 | conversation_id | - | - |
| `customer.query_refund_policy` | 查询退换政策 | topic | - | refund |
| `customer.query_logistics_status` | 查询物流状态 | order_id | - | - |
| `customer.link_conversation_order` | 关联会话与订单 | conversation_id | order_id, email, phone | - |
| `customer.flag_abnormal_conversation` | 标记异常会话 | conversation_id, reason | - | - |

### 财务岗

| Intent | 功能 | 必填参数 | 可选参数 | 默认值 |
|--------|------|----------|----------|--------|
| `finance.query_daily_order_summary` | 查询每日订单汇总 | date | - | today |
| `finance.query_sales_summary` | 查询销售汇总 | date_from, date_to | - | - |
| `finance.query_refund_cancel_summary` | 查询退取消汇总 | date_from, date_to | - | - |
| `finance.export_daily_report` | 导出日报 | date | format | xlsx |
| `finance.reconcile_order_erp` | 对账 | date_from, date_to | - | - |
| `finance.write_report_to_bitable` | 写入多维表格 | date | - | today |
| `finance.send_daily_report_card` | 发送日报卡片 | date | - | today |
| `finance.explain_anomaly` | 解释异常 | anomaly_id | - | - |

---

## 平台接入

| 平台 | 角色 | 必须实现的功能 |
|------|------|----------------|
| **飞书** | 消息入口 + 结果出口 | 消息事件接收、文本/图片回执、卡片发送、卡片回调、多维表格写入 |
| **WooCommerce** | 主业务平台 | 商品查询、订单查询、改价、上下架、导出 |
| **Odoo** | ERP / 第二平台 | 库存查询、产品基础信息、与 Woo 对照 |
| **Chatwoot** | 客服平台 | 最近会话查询、会话摘要、最近消息、会话/订单联动 |

---

## 快速启动

### 前置要求

- Python 3.11+
- PostgreSQL 14+（本地或远程）
- Redis 6+（本地或远程）
- Milvus 2.4+（可选，RAG 功能需要）
- 飞书企业自建应用权限

### 1. 环境配置

```bash
# 复制环境变量模板
cp .env.example .env

# 编辑 .env，填写必要配置
```

**关键配置项**：

```ini
# 飞书配置
FEISHU_APP_ID=cli_xxxxx
FEISHU_APP_SECRET=xxxxx
FEISHU_BOT_NAME=commerce-agent-bot
FEISHU_BOT_OPEN_ID=ou_xxxxx

# 数据库配置
POSTGRES_HOST=localhost
POSTGRES_PORT=5432
POSTGRES_DB=feishu_rpa
POSTGRES_USER=postgres
POSTGRES_PASSWORD=postgres

# Redis / Celery
REDIS_HOST=localhost
REDIS_PORT=6379
CELERY_BROKER_URL=redis://localhost:6379/0
CELERY_RESULT_BACKEND=redis://localhost:6379/0

# Milvus（RAG 可选）
MILVUS_HOST=localhost
MILVUS_PORT=19530
ENABLE_RAG=false
```

### 2. 安装依赖

```bash
pip install -r requirements.txt
```

### 3. 启动依赖服务

```bash
# 使用 Docker Compose 启动 PostgreSQL + Redis + Milvus
docker-compose -f docker-compose.dev.yml up -d

# 初始化数据库
python run_migrations.py
```

### 4. 启动应用

**终端 1 - FastAPI**:
```bash
./scripts/dev_run_api.sh
# 或：python -m uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```

**终端 2 - Celery Worker**:
```bash
./scripts/dev_run_worker.sh
# 或：celery -A app.workers.celery_app worker --loglevel=info
```

**终端 3 - 飞书长连接监听器**:
```bash
./scripts/dev_run_feishu_longconn.sh
# 或：python -m app.services.feishu.runner
```

**注意**：长连接需要能访问公网（连接飞书服务器）。本地开发可使用 Webhook 模式测试。

### 5. 验证

访问以下地址验证服务：
- http://localhost:8000/ - 根路径
- http://localhost:8000/api/v1/health - 健康检查

---

## 测试流程

### 飞书消息测试

1. **配置飞书应用**
   - 在飞书开发者后台创建应用
   - 订阅事件：`im.message.receive_v1`
   - 配置应用版本，发布上线

2. **添加机器人到群聊**
   - 将应用添加到测试群
   - 确保机器人有发言权限

3. **发送测试命令**
   ```
   @机器人 查询 SKU A001 状态
   ```

4. **预期行为**
   - **立即回复**：
     ```
     已接收任务，任务号：TASK-20260419-XXXXXX
     当前状态：queued
     ```
   - **处理完成后回复**：
     ```
     SKU: A001
     商品：示例商品 A001
     状态：active
     库存：128
     价格：59.9
     平台：mock
     ```
   - **数据库变化**：`task_records` 表新增记录，状态流转：
     ```
     received → queued → processing → succeeded
     ```

### 单元测试

```bash
# 运行所有测试
pytest test/ -v

# 带覆盖率
pytest --cov=app --cov-report=html

# 运行特定测试
pytest test/test_langgraph.py -v
```

---

## 项目结构

```
feishu_agent/
├── app/                          # 主应用
│   ├── api/v1/                   # API 路由
│   │   ├── feishu_events.py      # 飞书事件回调
│   │   ├── health.py             # 健康检查
│   │   ├── tasks.py              # 任务查询
│   │   └── internal_*.py         # 内部 RPA 接口
│   │
│   ├── bridge/                   # 影刀本地桥接
│   │   └── yingdao_local_bridge.py
│   │
│   ├── clients/                  # 外部平台客户端
│   │   ├── odoo_inventory_client.py
│   │   ├── product_api_client.py
│   │   ├── product_provider_*.py
│   │   └── woo_readonly_prep.py
│   │
│   ├── core/                     # 核心配置
│   │   ├── config.py
│   │   ├── constants.py
│   │   ├── logging.py
│   │   └── time.py
│   │
│   ├── db/models/                # 数据库模型
│   │   ├── task_record.py
│   │   ├── task_step.py
│   │   └── message_idempotency.py
│   │
│   ├── graph/                    # LangGraph 编排
│   │   ├── state.py              # 图状态
│   │   ├── builder.py            # 图构建器
│   │   └── nodes/                # 图节点
│   │       ├── load_task_context.py
│   │       ├── parse_command.py
│   │       ├── resolve_intent.py
│   │       ├── rag_command_interpretation.py
│   │       ├── rag_rule_augment.py
│   │       ├── execute_action.py
│   │       └── finalize_result.py
│   │
│   ├── rag/                      # RAG 检索
│   │   ├── embedding.py
│   │   ├── milvus_adapter.py
│   │   ├── models.py
│   │   └── retrieval_service.py
│   │
│   ├── rpa/                      # RPA 执行层
│   │   ├── browser_playwright_runner.py
│   │   ├── yingdao_runner.py
│   │   ├── local_fake_runner.py
│   │   ├── query_sku_status.py
│   │   └── confirm_update_price.py
│   │
│   ├── services/feishu/          # 飞书服务
│   │   ├── client.py
│   │   ├── parser.py
│   │   ├── runner.py
│   │   ├── longconn.py
│   │   ├── idempotency.py
│   │   └── bitable_write.py
│   │
│   ├── tasks/                    # Celery 任务
│   │   └── ingress_tasks.py
│   │
│   └── main.py                   # 应用入口
│
├── docs/                         # SOP/收口文档
├── scripts/                      # 脚本工具
├── test/                         # 测试用例
├── tools/                        # 工具目录
├── migrations/                   # 数据库迁移
├── .env.example                  # 环境变量模板
├── requirements.txt              # Python 依赖
├── AGENTS.md                     # 编码规范（强约束）
├── PROJECT_OVERVIEW.md           # 项目概览
└── LANGGRAPH_IMPLEMENTATION.md   # LangGraph 实现说明
```

---

## 核心流程

### LangGraph 工作流

```mermaid
%%{init: {'theme': 'dark'}}%%
graph LR
    A[START] --> B[load_task_context]
    B --> C[parse_command]
    C --> D[resolve_intent]
    D --> E[rag_command_interpretation]
    E --> F[rag_rule_augment]
    F --> G[execute_action]
    G --> H[finalize_result]
    H --> I[END]
    
    style A fill:#43a047,stroke:#ffffff,color:#ffffff
    style I fill:#43a047,stroke:#ffffff,color:#ffffff
    style B fill:#1e88e5,stroke:#ffffff,color:#ffffff
    style C fill:#1e88e5,stroke:#ffffff,color:#ffffff
    style D fill:#1e88e5,stroke:#ffffff,color:#ffffff
    style E fill:#1e88e5,stroke:#ffffff,color:#ffffff
    style F fill:#1e88e5,stroke:#ffffff,color:#ffffff
    style G fill:#ffb300,stroke:#ffffff,color:#ffffff
    style H fill:#1e88e5,stroke:#ffffff,color:#ffffff
```

**节点说明**：

| 节点 | 功能 | 输入 | 输出 |
|------|------|------|------|
| `load_task_context` | 加载任务上下文 | task_id | task_record |
| `parse_command` | 解析自然语言命令 | raw_text | normalized_text |
| `resolve_intent` | 识别意图 | normalized_text | intent_code + slots |
| `rag_command_interpretation` | RAG 命令解释 | intent_code | 增强意图理解 |
| `rag_rule_augment` | RAG 规则增强 | intent + context | SOP/规则注入 |
| `execute_action` | 执行动作 | intent + slots | 执行结果 |
| `finalize_result` | 收尾处理 | 执行结果 | result_summary + status |

### 任务状态机

```
received → queued → processing → succeeded/failed
   ↑          ↑
   └──────────┘ (重试)
```

| 状态 | 说明 | 触发时机 |
|------|------|----------|
| `received` | 已接收 | 飞书消息到达，幂等检查通过 |
| `queued` | 已入队 | Celery 任务创建成功 |
| `processing` | 处理中 | Worker 开始执行 LangGraph |
| `succeeded` | 成功 | Graph 执行完成，无异常 |
| `failed` | 失败 | Graph 执行异常，超过重试次数 |

---

## 数据库表

### task_records（任务记录表）

| 字段 | 类型 | 说明 |
|------|------|------|
| id | UUID | 主键 |
| task_id | VARCHAR(64) | 任务编号（TASK-YYYYMMDD-XXXXXX） |
| source_message_id | VARCHAR(128) | 飞书消息 ID |
| source_chat_id | VARCHAR(128) | 飞书聊天 ID |
| user_open_id | VARCHAR(128) | 用户 open_id |
| raw_text | TEXT | 原始消息文本 |
| normalized_text | TEXT | 标准化文本 |
| intent_code | VARCHAR(64) | 识别的意图 |
| slots | JSONB | 提取的参数 |
| status | VARCHAR(32) | 状态（received/queued/processing/succeeded/failed） |
| result_summary | TEXT | 结果摘要 |
| error_message | TEXT | 错误消息 |
| started_at | TIMESTAMP | 开始时间 |
| finished_at | TIMESTAMP | 结束时间 |
| created_at | TIMESTAMP | 创建时间 |
| updated_at | TIMESTAMP | 更新时间 |

### message_idempotency（幂等表）

| 字段 | 类型 | 说明 |
|------|------|------|
| id | UUID | 主键 |
| message_id | VARCHAR(128) | 飞书消息 ID（唯一索引） |
| task_id | VARCHAR(64) | 关联任务 ID |
| created_at | TIMESTAMP | 创建时间 |

---

## 常用命令

```bash
# 检查数据库表结构
python check_db.py

# 运行数据库迁移
python run_migrations.py

# 修复任务状态
python scripts/repair_task_statuses.py

# 检查 RPA 目标就绪性
python app/rpa/target_readiness.py

# 运行非生产环境 stub
python tools/nonprod_admin_stub/app.py
```

---

## 文档索引

### 核心文档
- [AGENTS.md](AGENTS.md) - 编码规范（强约束）
- [PROJECT_OVERVIEW.md](PROJECT_OVERVIEW.md) - 项目概览
- [LANGGRAPH_IMPLEMENTATION.md](LANGGRAPH_IMPLEMENTATION.md) - LangGraph 实现说明

### SOP 文档
- [P50 - Round 1 交接](docs/p50-round1-handover.md)
- [P50 - Round 2 SOP](docs/p50-round2-sop.md)
- [P51 - WooCommerce 只读 SOP](docs/p51-woo-readonly-sop.md)
- [P52 - WooCommerce 写入收口](docs/p52-woo-write-closure-sop.md)
- [P60 - Odoo 只读 SOP](docs/p60-odoo-readonly-sop.md)
- [P61 - Odoo 调整库存 SOP](docs/p61-odoo-adjust-inventory-sop.md)
- [P62 - Odoo 治理基线 SOP](docs/p62-odoo-governance-baseline-sop.md)
- [P70 - 影刀本地桥接收口](docs/p70-yingdao-local-bridge-closure.md)
- [P73 - Mainline 治理](docs/p73-mainline-governance-definition.md)
- [P83 - Real Nonprod 收口](docs/p83-real-nonprod-closure.md)

### 调试文档
- [调试指南](docs/debugging.md)

---



## 开发规范

本项目遵循 [AGENTS.md](AGENTS.md) 中的强约束规范：

- **范围冻结**：只做 4 个岗位，不擅自扩展
- **技术栈冻结**：Python + FastAPI + LangGraph + Milvus + PostgreSQL
- **执行原则**：RPA 主执行 + API 辅助执行
- **注释模板**：所有函数必须有 docstring（Args/Returns/Raises）
- **测试要求**：改动后提供 5+ 测试用例
- **安全要求**：密钥走环境变量，不硬编码

---

## 常见问题

### Q: 本地开发必须配置飞书吗？

A: 不一定。可以使用 Mock 模式测试核心逻辑：
```ini
# .env 中配置
PRODUCT_QUERY_SKU_DEFAULT_EXECUTION_MODE=mock
PRODUCT_QUERY_SKU_DEFAULT_PLATFORM=sandbox
ENABLE_INTERNAL_SANDBOX_API=true
```

### Q: RAG 功能必须开启吗？

A: 不是。RAG 是可选功能，开发阶段可关闭：
```ini
ENABLE_RAG=false
```

### Q: 如何切换 RPA 执行模式？

A: 通过环境变量控制：
```ini
# mock | rpa | api_then_rpa_verify
PRODUCT_UPDATE_PRICE_CONFIRM_EXECUTION_BACKEND=mock
RPA_RUNNER_NAME=local_fake
```

### Q: 数据库可以用 SQLite 吗？

A: 可以。本地开发可临时使用 SQLite：
```ini
USE_SQLITE=true
```

但正式环境必须使用 PostgreSQL。

---

## License

MIT License

---

## 联系

- 项目问题：查看 [docs/](docs/) 目录下的 SOP 文档
- 编码规范：参考 [AGENTS.md](AGENTS.md)
- 架构说明：参考 [PROJECT_OVERVIEW.md](PROJECT_OVERVIEW.md)
