# 项目概览 - 飞书电商后台智能助手

## 📋 项目基本信息

**项目名称**: 飞书自然语言驱动的电商后台智能助手  
**技术栈**: Python + FastAPI + LangGraph + Milvus + PostgreSQL + Celery  
**当前阶段**: P83 总演练与阶段收口已完成  
**项目定位**: 电商后台自动化平台（非问答机器人）

---

## 🎯 项目目标

用户在飞书中发送自然语言命令 → 系统解析为结构化任务 → LangGraph 编排 → RAG 检索规则/案例 → 路由到 WooCommerce/Odoo/Chatwoot → **RPA 主执行 + API 辅助执行** → 结果回传到飞书消息/卡片/多维表格

**核心目标**: 替代重复性电商后台工作，而非做聊天体验

---

## 📦 项目架构

### 系统架构图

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

### 技术栈分层

```
┌─────────────────────────────────────────────────────────┐
│                   飞书交互层                              │
│  消息接收 | 卡片发送 | 卡片回调 | 多维表格写入            │
└─────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────┐
│                   FastAPI 网关层                          │
│         事件接收 | 幂等校验 | 任务入队                     │
└─────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────┐
│              LangGraph 编排层 (主流程)                    │
│  加载上下文 → 解析命令 → 识别意图 → RAG 检索 → 执行 → 收尾  │
└─────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────┐
│              执行策略层 (RPA-first)                       │
│     API 执行  |  RPA 执行  |  API+RPA 验证                │
└─────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────┐
│              平台适配层                                   │
│   WooCommerce   |   Odoo   |   Chatwoot                 │
└─────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────┐
│              数据存储层                                   │
│   PostgreSQL  |  Milvus  |  Redis  |  日志/截图          │
└─────────────────────────────────────────────────────────┘
```

---

## 👥 覆盖岗位与功能

### 1. 产品岗

| Intent | 功能 | 必填参数 | 可选参数 |
|--------|------|----------|----------|
| `product.query_sku_status` | 查询 SKU 状态 | sku | platform |
| `product.update_price` | 更新商品价格 | sku, target_price | currency, platform, reason |
| `product.publish_product` | 上架商品 | sku | platform |
| `product.unpublish_product` | 下架商品 | sku | platform |
| `product.query_product_profile` | 查询商品档案 | sku | platform |
| `product.export_product_list` | 导出商品列表 | date_from, date_to | status, platform |
| `product.compare_woo_odoo_product` | 对比商品数据 | sku | - |
| `product.batch_update_prices` | 批量改价 | source_table | platform |

### 2. 仓库岗

| Intent | 功能 | 必填参数 | 可选参数 |
|--------|------|----------|----------|
| `warehouse.query_pending_orders` | 查询待处理订单 | - | platform |
| `warehouse.query_order_status` | 查询订单状态 | order_id | platform |
| `warehouse.mark_order_processed` | 标记订单已处理 | order_id | platform |
| `warehouse.mark_order_shipped` | 标记订单已发货 | order_id | platform |
| `warehouse.fill_tracking_no` | 填写运单号 | order_id, tracking_no | carrier, platform |
| `warehouse.query_inventory` | 查询库存 | sku | platform |
| `warehouse.compare_inventory` | 对比库存 | sku | - |
| `warehouse.export_picking_list` | 导出拣货单 | date_from, date_to | platform |

### 3. 客服岗

| Intent | 功能 | 必填参数 | 可选参数 |
|--------|------|----------|----------|
| `customer.query_order_status` | 查询订单状态 | order_id | platform |
| `customer.list_recent_conversations` | 查询最近会话 | limit | - |
| `customer.get_conversation_summary` | 获取会话摘要 | conversation_id | - |
| `customer.get_last_customer_message` | 获取客户最后消息 | conversation_id | - |
| `customer.query_refund_policy` | 查询退换政策 | topic | - |
| `customer.query_logistics_status` | 查询物流状态 | order_id | - |
| `customer.link_conversation_order` | 关联会话与订单 | conversation_id | order_id, email, phone |
| `customer.flag_abnormal_conversation` | 标记异常会话 | conversation_id, reason | - |

### 4. 财务岗

| Intent | 功能 | 必填参数 | 可选参数 |
|--------|------|----------|----------|
| `finance.query_daily_order_summary` | 查询每日订单汇总 | date | - |
| `finance.query_sales_summary` | 查询销售汇总 | date_from, date_to | - |
| `finance.query_refund_cancel_summary` | 查询退取消汇总 | date_from, date_to | - |
| `finance.export_daily_report` | 导出日报 | date | format |
| `finance.reconcile_order_erp` | 对账 | date_from, date_to | - |
| `finance.write_report_to_bitable` | 写入多维表格 | date | - |
| `finance.send_daily_report_card` | 发送日报卡片 | date | - |
| `finance.explain_anomaly` | 解释异常 | anomaly_id | - |

---

## 🗂️ 项目结构

```
feishu_agent/
├── app/                          # 主应用目录
│   ├── api/                      # API 路由层
│   │   └── v1/
│   │       ├── feishu_events.py  # 飞书事件回调
│   │       ├── health.py         # 健康检查
│   │       ├── tasks.py          # 任务查询
│   │       └── internal_*.py     # 内部 RPA 接口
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
│   │   ├── config.py             # 配置管理
│   │   ├── constants.py          # 常量定义
│   │   ├── logging.py            # 日志配置
│   │   └── time.py               # 时区处理
│   │
│   ├── db/                       # 数据库层
│   │   ├── models/               # SQLAlchemy 模型
│   │   │   ├── task_record.py    # 任务记录
│   │   │   ├── task_step.py      # 任务步骤
│   │   │   └── message_idempotency.py  # 幂等表
│   │   ├── base.py               # 基类定义
│   │   └── session.py            # 会话管理
│   │
│   ├── executors/                # 执行器
│   │   └── product_executor.py   # 产品岗执行器
│   │
│   ├── graph/                    # LangGraph 编排
│   │   ├── nodes/                # 图节点
│   │   │   ├── load_task_context.py
│   │   │   ├── parse_command.py
│   │   │   ├── resolve_intent.py
│   │   │   ├── rag_command_interpretation.py
│   │   │   ├── rag_rule_augment.py
│   │   │   ├── execute_action.py
│   │   │   └── finalize_result.py
│   │   ├── builder.py            # 图构建器
│   │   └── state.py              # 图状态定义
│   │
│   ├── rag/                      # RAG 检索
│   │   ├── embedding.py          # 向量嵌入
│   │   ├── milvus_adapter.py     # Milvus 适配
│   │   ├── models.py             # RAG 模型
│   │   └── retrieval_service.py  # 检索服务
│   │
│   ├── repositories/             # 数据仓库层
│   │   ├── task_record_repo.py
│   │   ├── message_idempotency_repo.py
│   │   └── product_repo.py
│   │
│   ├── rpa/                      # RPA 执行层
│   │   ├── browser_playwright_runner.py
│   │   ├── yingdao_runner.py
│   │   ├── local_fake_runner.py
│   │   ├── query_sku_status.py
│   │   ├── confirm_update_price.py
│   │   └── schema.py
│   │
│   ├── schemas/                  # Pydantic 模式
│   │   ├── common.py
│   │   └── feishu.py
│   │
│   ├── services/                 # 业务服务
│   │   └── feishu/
│   │       ├── client.py         # 飞书客户端
│   │       ├── parser.py         # 消息解析
│   │       ├── runner.py         # 长连接运行器
│   │       ├── longconn.py       # 长连接处理
│   │       ├── idempotency.py    # 幂等服务
│   │       └── bitable_write.py  # 多维表格写入
│   │
│   ├── tasks/                    # Celery 任务
│   │   └── ingress_tasks.py      # 入口任务
│   │
│   ├── utils/                    # 工具函数
│   │   └── task_logger.py
│   │
│   ├── workers/                  # Worker 进程
│   │   └── celery_app.py
│   │
│   └── main.py                   # 应用入口
│
├── docs/                         # 文档目录 (SOP/收口文档)
│   ├── p50-round1-handover.md
│   ├── p50-round2-sop.md
│   ├── p51-woo-readonly-sop.md
│   ├── p52-woo-write-closure-sop.md
│   ├── p60-odoo-readonly-sop.md
│   ├── p70-yingdao-local-bridge-closure.md
│   └── ...
│
├── scripts/                      # 脚本目录
│   ├── dev_run_api.sh
│   ├── dev_run_worker.sh
│   ├── dev_run_feishu_longconn.sh
│   ├── p50_round2_manual_woo_sample.py
│   └── ...
│
├── test/                         # 测试目录
│   ├── test_langgraph.py
│   ├── test_im_service.py
│   └── test_client_*.py
│
├── tools/                        # 工具目录
│   └── nonprod_admin_stub/       # 非生产环境 stub
│
├── migrations/                   # 数据库迁移
│   └── 20260410_add_target_task_id.sql
│
├── .env.example                  # 环境变量模板
├── requirements.txt              # Python 依赖
├── docker-compose.dev.yml        # 开发环境 Docker
├── AGENTS.md                     # 智能体编码规范 (强约束)
└── README.md                     # 项目说明
```

---

## 🔄 核心流程

### 消息处理流程

```mermaid
%%{init: {'theme': 'dark'}}%%
graph TD
    A[飞书消息] --> B{mentions 机器人？}
    B -->|否 | C[忽略]
    B -->|是 | D[解析消息]
    D --> E[幂等检查]
    E --> F{重复消息？}
    F -->|是 | G[返回原任务 ID]
    F -->|否 | H[创建任务记录]
    H --> I[状态：received]
    I --> J[入队 Celery]
    J --> K[状态：queued]
    K --> L[Celery Worker 处理]
    L --> M[状态：processing]
    M --> N[执行 LangGraph]
    N --> O{执行成功？}
    O -->|是 | P[状态：succeeded]
    O -->|否 | Q[状态：failed]
    P --> R[发送飞书结果消息]
    Q --> R
    R --> S[写入多维表格]
    S --> T[归档截图/日志]
    
    style A fill:#1e88e5,stroke:#ffffff,color:#ffffff
    style P fill:#43a047,stroke:#ffffff,color:#ffffff
    style Q fill:#e53935,stroke:#ffffff,color:#ffffff
    style R fill:#43a047,stroke:#ffffff,color:#ffffff
    style S fill:#43a047,stroke:#ffffff,color:#ffffff
```

### LangGraph 节点流程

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

### RAG 检索流程

```mermaid
%%{init: {'theme': 'dark'}}%%
graph TD
    A[用户命令] --> B[意图识别]
    B --> C{RAG 启用？}
    C -->|否 | D[直接执行]
    C -->|是 | E[Milvus 检索]
    E --> F{Top-K 结果}
    F --> G[command_interpretation]
    F --> H[rule_augment]
    F --> I[failure_explanation]
    G --> J[增强意图理解]
    H --> K[注入 SOP/规则]
    I --> L[失败原因解释]
    J --> M[执行动作]
    K --> M
    L --> N[结果处理]
    M --> N
    
    style A fill:#1e88e5,stroke:#ffffff,color:#ffffff
    style E fill:#8e24aa,stroke:#ffffff,color:#ffffff
    style M fill:#43a047,stroke:#ffffff,color:#ffffff
    style N fill:#43a047,stroke:#ffffff,color:#ffffff
```

---

## 🚀 快速启动

### 前置要求

- Python 3.11+
- PostgreSQL 14+
- Redis 6+
- Milvus 2.4+ (可选，RAG 功能需要)
- 飞书企业自建应用

### 1. 环境配置

```bash
# 克隆项目
git clone <repo_url>
cd feishu_agent

# 复制环境变量
cp .env.example .env

# 编辑 .env 文件，填写必要配置
```

### 2. 启动依赖服务

```bash
# 使用 Docker Compose 启动 PostgreSQL + Redis + Milvus
docker-compose -f docker-compose.dev.yml up -d
```

### 3. 安装依赖

```bash
pip install -r requirements.txt
```

### 4. 启动服务

```bash
# 终端 1: 启动 FastAPI
./scripts/dev_run_api.sh

# 终端 2: 启动 Celery Worker
./scripts/dev_run_worker.sh

# 终端 3: 启动飞书长连接监听器
./scripts/dev_run_feishu_longconn.sh
```

### 5. 验证

访问以下地址验证服务：
- http://localhost:8000/ - 根路径
- http://localhost:8000/api/v1/health - 健康检查

---

## 📊 数据库表结构

### task_records (任务记录表)

| 字段 | 类型 | 说明 |
|------|------|------|
| id | UUID | 主键 |
| task_id | VARCHAR | 任务编号 (TASK-YYYYMMDD-XXXXXX) |
| source_message_id | VARCHAR | 飞书消息 ID |
| source_chat_id | VARCHAR | 飞书聊天 ID |
| user_open_id | VARCHAR | 用户 open_id |
| raw_text | TEXT | 原始消息文本 |
| intent_code | VARCHAR | 识别的意图 |
| status | VARCHAR | 状态 (received/queued/processing/succeeded/failed) |
| result_summary | TEXT | 结果摘要 |
| error_message | TEXT | 错误消息 |
| created_at | TIMESTAMP | 创建时间 |
| updated_at | TIMESTAMP | 更新时间 |

### message_idempotency (幂等表)

| 字段 | 类型 | 说明 |
|------|------|------|
| id | UUID | 主键 |
| message_id | VARCHAR | 飞书消息 ID (唯一索引) |
| task_id | VARCHAR | 关联任务 ID |
| created_at | TIMESTAMP | 创建时间 |

---

## 🧪 测试

### 运行测试

```bash
# 运行所有测试
pytest

# 运行特定测试
pytest test/test_langgraph.py -v

# 带覆盖率
pytest --cov=app --cov-report=html
```

### 手动测试流程

1. 在飞书群聊中 @机器人
2. 发送命令：`查询 SKU A001 状态`
3. 预期收到回复：
   ```
   已接收任务，任务号：TASK-20260419-XXXXXX
   当前状态：queued
   ```
4. 等待处理后收到结果：
   ```
   SKU: A001
   商品：示例商品 A001
   状态：active
   库存：128
   价格：59.9
   平台：mock
   ```

---

## 📝 开发规范

本项目遵循 [AGENTS.md](AGENTS.md) 中定义的强约束规范：

- **范围冻结**: 只做 4 个岗位，不擅自扩展
- **技术栈冻结**: Python + FastAPI + LangGraph + Milvus + PostgreSQL
- **执行原则**: RPA 主执行 + API 辅助执行
- **注释模板**: 所有函数必须有 docstring (Args/Returns/Raises)
- **测试要求**: 改动后提供 5+ 测试用例
- **安全要求**: 密钥走环境变量，不硬编码

---

## 📚 文档索引

### SOP 文档
- [P50 - Round 1 交接](docs/p50-round1-handover.md)
- [P50 - Round 2 SOP](docs/p50-round2-sop.md)
- [P51 - WooCommerce 只读 SOP](docs/p51-woo-readonly-sop.md)
- [P52 - WooCommerce 写入收口](docs/p52-woo-write-closure-sop.md)
- [P60 - Odoo 只读 SOP](docs/p60-odoo-readonly-sop.md)
- [P70 - 影刀本地桥接收口](docs/p70-yingdao-local-bridge-closure.md)

### 治理文档
- [P73 - Mainline 治理](docs/p73-mainline-governance-definition.md)
- [P83 - Real Nonprod 收口](docs/p83-real-nonprod-closure.md)

### 调试文档
- [调试指南](docs/debugging.md)

---

## 🔧 常用命令

```bash
# 检查数据库表结构
python check_db.py

# 运行数据库迁移
python run_migrations.py

# 修复任务状态
python scripts/repair_task_statuses.py

# 检查 RPA 目标就绪性
python app/rpa/target_readiness.py
```

---

## 🎯 当前阶段 (P83)

### 已完成
- ✅ P8 已完成并收口
- ✅ `controlled_page` 已人工验证成立
- ✅ `real_nonprod_page` 已通过自建 stub 建立
- ✅ facts 已入库
- ✅ config / bridge / runner 已接通 readiness 路径
- ✅ 最小自动化闭环成立
- ✅ P83 总演练与阶段收口已完成

### 下一步
- P90+ 规划 (待定)

---

## 📞 支持

- 项目问题：查看 [docs/](docs/) 目录下的 SOP 文档
- 编码规范：参考 [AGENTS.md](AGENTS.md)
- 架构说明：参考 [LANGGRAPH_IMPLEMENTATION.md](LANGGRAPH_IMPLEMENTATION.md)

---

## 📄 License

MIT License
