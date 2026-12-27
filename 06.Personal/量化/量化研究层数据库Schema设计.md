---
tags:
  - type/note
  - personal/quant
  - finance/trading
  - database/schema
created: 2026-12-18
updated: 2026-12-27
status: active
source: 98.Raw/2026-12-18-量化研究层数据库Schema设计会话.md
---
# 量化研究层数据库 Schema 设计（A 股 V1）

> 范围：本页是 `quant_trading` 项目研究层数据库 schema 的提纯版决策与使用要点；完整会话答复见 [[98.Raw/2026-12-18-量化研究层数据库Schema设计会话|Schema 设计会话原文]]。选型与迁移坑点见 [[06.Personal/量化/量化金融数据库选型-可行性研究|量化金融数据库选型（可行性研究）]]，设计原则见 [[06.Personal/量化/量化系统设计原则-可互换迁移与一致性|量化系统设计原则：可互换迁移与一致性]]。

## 一句话结论

研究层采用 **Parquet 真相源 + DuckDB 视图**；按市场分 schema（`ashare` / `futures` / `hk` / `us`），先完整落地 **A 股 `ashare` V1**；以 **追加式修订 + PIT + 来源优先级** 管理数据；原始价与复权因子分离，复权价动态计算；交付包含 DuckDB DDL、上海机场 fixture、示例查询和自动验证脚本。

## 核心决策

| 维度 | 决策 |
|---|---|
| 引擎与层次 | 引擎中立逻辑 schema + 数据契约；V1 落地 DuckDB + Parquet 研究层；未来映射 PostgreSQL/TimescaleDB 实盘层 |
| Schema 组织 | 一个 DuckDB catalog 内按市场隔离 schema，每个市场自包含；不建共享 `common`/`ref` schema |
| V1 范围 | 只做日线（1d）全量历史；`futures`/`hk`/`us` 仅预留命名契约，A 股验证通过后再扩展 |
| 数据源 | QMT / xtquant 为主；允许补充其他来源，统一用 `source` 标记 |
| 主键 | `instrument_id` 稳定文本，带市场命名空间，如 `ashare:600009.SH`；`symbol`/`exchange`/`currency` 独立列 |
| 修订 | append-only：`source`、`revision`、`is_final`、`ingest_ts`；不覆盖历史 |
| 当前值 | 每 `(业务键, source)` 取最大 `revision`，再按 `source_priority`（数值越小越优先）选来源 |
| PIT | 查原始数据集，按 `ingest_ts <= as_of_ts` 过滤后取当时可见最新修订 |
| 原始价/复权 | `daily_bar` 只存未复权价；`调整因子` 独立表；复权价不落库 |
| 时间/数值 | 业务日 `trade_date DATE`（交易所本地日）；系统时间 UTC `TIMESTAMPTZ`；价格 `DECIMAL(18,6)`、金额 `DECIMAL(20,2)`、因子 `DECIMAL(18,8)`、比率 `DECIMAL(12,6)`；成交量统一最小标准单位（A 股为股）；缺失保持 NULL |
| 数据目录 | `/home/vince/work/my_trade_ws/data/quant_trading/`（不进 git）；查询前 `SET VARIABLE quant_data_dir = ...` |

## A 股 V1 数据集（9 个）

| 数据集 | 业务键 | 分区 | 说明 |
|---|---|---|---|
| `instrument` | `instrument_id` | 不分区 | 标的主数据：资产类别、交易所、代码、名称、币种、板块、手数、最小价位、上市/退市日、状态 |
| `instrument_symbol` | 标识映射 | 不分区 | `ticker`/`vendor_symbol` 等映射；按 `source` 命名空间并存；`valid_from`/`valid_to` 记录更名 |
| `trading_calendar` | `(exchange, trade_date)` | 不分区 | `is_open` 交易日历 |
| `source_priority` | `(table_name, source)` | 不分区 | 显式来源优先级配置 |
| `daily_bar` | `(instrument_id, trade_date)` | `trade_year/trade_month` | 未复权原始 OHLC、`pre_close`、`volume`、`amount`、`num_trades` |
| `daily_trade_status` | `(instrument_id, trade_date)` | `trade_year/trade_month` | 停牌、ST、涨跌停价、`limit_status` |
| `daily_valuation` | `(instrument_id, trade_date)` | `trade_year/trade_month` | 股本、市值、换手率、PE TTM、PB、PS TTM、股息率 |
| `adjustment_factor` | `(instrument_id, trade_date, factor_method)` | `trade_year/trade_month` | 累计复权因子；`vendor` / `derived`，带 `method_version` |
| `corporate_action` | `(instrument_id, action_id)` | `ex_year` | 分红、送股、转增、配股、拆股/合股等事件及日期/金额/比例 |

## 复权与优先级语义

- 后复权：`hfq = raw_price × adj_factor`
- 前复权：`qfq = raw_price × adj_factor / latest_adj_factor`
- 生效因子显式按 `factor_method` 优先级 `vendor > derived` 选择，不静默混用。
- 复权视图只调整 open/high/low/close，volume/amount/num_trades 保持原始口径。
- `instrument_symbol` 是命名空间映射例外，不同来源映射并存，不做跨来源淘汰。
- 视图：`v_*_current` 当前值、`v_adjustment_factor_effective` 生效因子、`v_daily_bar_hfq` / `v_daily_bar_qfq`；`0002_views.sql` 中的 DuckDB 语法属于 adapter 层。

## 交付物与验证

代码在 `quant_trading` 仓库：

- `db/schema/ashare/0001_core_tables.sql`（Parquet 基础视图）
- `db/schema/ashare/0002_views.sql`（当前值 / 优先级 / 复权视图）
- `db/schema/fixtures/ashare_600009_sample.sql`（上海机场样例，2026-06-18~23）
- `db/schema/queries/ashare_600009_examples.sql`（8 组示例查询）
- `db/schema/verify_ashare_schema.py`（临时目录自动验证）
- `db/schema/README.md`（完整字段字典与契约）
- `openspec/specs/research-data-schema/spec.md`（OpenSpec 主 spec，10 条 Requirement）
- `quant_trading/AGENTS.md`：git worktree 规则 + grilling/OpenSpec 规则

验证结果（2026-12-18，量化项目 `.venv`，DuckDB 1.5.6）：

- `.venv/bin/python db/schema/verify_ashare_schema.py` → 通过。
- 断言：原始日线 5 行/当前 4 行；`2026-06-23` 取 revision 2 `close=30.10`；`2026-06-19` 后复权 `30.00`、前复权约 `29.50`；PIT 在 `2026-06-23 08:30 UTC` 仅见 revision 1 `close=30.05`。
- `openspec validate --specs --strict` → `✓ spec/research-data-schema`。

## DuckDB 使用要点与坑

- **DuckDB 是嵌入式数据库，不是服务**：无守护进程、无端口；Python/脚本/Notebook 打开即用，进程结束即关闭。`duckdb.connect()` 内存库退出即失；连文件才持久化。并发：通常单写进程，多个只读可在同进程并发；不适合多策略进程同时写同一个 `.duckdb` 文件。
- **UI 是临时的**：`INSTALL ui; LOAD ui; CALL start_ui()` 是在当前进程内临时起本地 Web 服务，连接关闭/进程退出即停。
- **视图创建顺序坑**：`CREATE VIEW ... read_parquet(...)` 在创建视图时就绑定 Parquet 文件，数据集必须先存在；因此初始化顺序是“先写/建 Parquet 数据集 → 再执行 0001/0002 DDL”。
- **`quant_data_dir` 是会话变量**：每个新连接都要 `SET VARIABLE quant_data_dir = ...`，SQL 内不写死绝对路径。
- **版本固定（机器状态）**：个人主机（i5-3570K，无 AVX2；2026-12-18 观测）DuckDB 需固定 `1.5.x`，2.x wheel 导入会 SIGILL（来源：`pyproject.toml` 注释）。
- **可视化**：本机 `.venv` 已装 JupyterLab/pandas/pyarrow；未装 `duckdb` CLI、DuckDB `ui` 扩展、matplotlib/plotly。先用 JupyterLab 查表，或安装图形库/加载 UI 扩展；正式数据目录当前为空。
- **OpenSpec 合并坑**：新 `openspec init` 生成未跟踪文件会阻止 `git merge --ff-only`；确认内容一致后清理未跟踪副本再合并。

## 后续扩展

1. 实现 QMT/xtquant loader，把上海机场真实日线、公司行为、复权因子写入数据目录并初始化 DuckDB 文件。
2. 增加连接/初始化封装（自动设置 `quant_data_dir`、检查数据集、按需建视图）。
3. 安装可视化依赖，做上海机场日线与复权走势图。
4. 扩展 `futures` / `hk` / `us` 市场特有表、分钟/tick（独立 `intraday_bar`/`tick` 表）、财务数据、指数成分与北向资金等；新变更先 grilling 再 OpenSpec。

## 相关笔记

- [[03.Engineering/SQL/DuckDB-学习指南|DuckDB 学习指南]]：DuckDB 2.0 LTS、Parquet/Python、并发与性能、迁移注意与常见坑。
- [[06.Personal/量化/量化金融数据库选型-可行性研究|量化金融数据库选型（可行性研究）]]
- [[06.Personal/量化/量化系统设计原则-可互换迁移与一致性|量化系统设计原则：可互换迁移与一致性]]
- [[06.Personal/量化/QMT|QMT 量化交易]]
- [[03.Engineering/Common_Area/AI/AI Workflow 编排（grill-with-docs × OpenSpec × Matt ticket flow）|AI 工作流编排（grill-with-docs × OpenSpec × Matt ticket flow）]]
- [[06.Personal/发展方向|发展方向（AI + 量化交易）]]
