---
created: 2026-12-27
updated: 2026-12-27
tags:
  - type/note
  - duckdb
  - sql
  - olap
  - database
  - data-engineering
  - parquet
status: done
source: 98.Raw/2026-12-27-duckdb-学习资料.md
---

# DuckDB 学习指南

> 一句话：**DuckDB 是 MIT 开源、进程内（embedded）、列式向量化执行的分析型关系数据库（OLAP）**，被称为“分析界的 SQLite”：不用装数据库服务，直接 SQL 查 Parquet/CSV/JSON 和 Pandas/Polars/Arrow；适合单机分析、数据科学、本地 ETL 和嵌入式 BI，不适合高并发 OLTP 或多写者在线服务。
>
> 版本快照（2026-12-27）：官方稳定版 **2.0.1 LTS** 与 **1.5.6**（1.5 支持至 2027-03；2.0 LTS 支持至至少 2027-10）。本机量化项目 `.venv` 当前 **1.5.6**（2026-12-18 观测；个人主机 i5-3570K 无 AVX2，2.x wheel 曾 SIGILL，升级前需实测）。完整整理见 [[98.Raw/2026-12-27-duckdb-学习资料|完整学习资料 raw]]。

## 1. 定位与对比

| 场景 | 适合引擎 | 原因 |
|---|---|---|
| 本地分析、聚合、join、窗口函数 | **DuckDB** | 列式 + 向量化，扫描百万/亿级行高效 |
| 直接查询 Parquet/CSV/JSON | **DuckDB** | 原生读取、投影/过滤下推、无需导入 |
| Notebook/脚本/Pandas/Polars/Arrow 分析 | **DuckDB** | `pip install duckdb` 即用、零拷贝查询 DataFrame |
| 单机 ETL、数据质量检查、批处理 | **DuckDB** | SQL 表达能力 + 文件写出（Parquet） |
| 嵌入式分析/轻量 BI/边缘设备 | **DuckDB**（或 Wasm） | 无服务依赖、单文件/进程内 |
| 移动 App / 桌面应用状态存储、高频单行事务 | **SQLite** | 行式、并发读写更适合 OLTP；DuckDB 可读 SQLite |
| 在线 Web 服务、多用户高并发事务 | **PostgreSQL** | 多客户端并发、MVCC、索引与约束成熟 |
| 可移植列式文件资产/数据湖存储 | **Parquet** | 文件格式；DuckDB 是查询它的引擎，二者互补 |

DuckDB 官方设计目标：**简单（无服务、无外部依赖）、可移植（全平台 + Wasm + 多种语言 API）、功能丰富（SQL/ACID/MVCC/索引）、快（列式向量化）、可扩展、MIT 免费**。

## 2. 核心架构：为什么快

- **进程内嵌入式**：无守护进程、无端口；`duckdb.connect()` 默认内存库（退出即失），`connect('file.duckdb')` 持久化。
- **列式存储 + 向量化执行**：一次处理一个 vector（约 2048 个值），提高 CPU 缓存与 SIMD 利用率；适合扫描/聚合/join。
- **优化器**：谓词/投影下推、join 重排、统计信息利用；Parquet/CSV 可按列和 row group 跳过数据。
- **并行**：单进程内 Morsel-driven 多线程；2.0 增加异步 I/O 线程池（默认 4×CPU，最多 256，可配 `async_threads`）。
- **ACID / MVCC**：进程内多写线程用乐观并发控制；改同一行可能报事务冲突。
- **原生存储**：单文件 `.duckdb`，支持 ART 二级索引（点查）和磁盘 spill（`memory_limit`、`temp_directory`）。
- **扩展机制**：Parquet、JSON、ICU、httpfs/S3、Postgres、Iceberg、Delta、DuckLake、FTS、Spatial 等都是扩展；核心扩展可自动加载。

## 2.5 设计动机与内部架构（2023 知乎回答补充）

来自知乎回答《如何评价 DuckDB?》（谭巍，2023-05-02）的技术视角（回答写在 DuckDB 2.0 之前，个别细节已有演进而非矛盾）：

- **血统**：荷兰 CWI 数据库组（MonetDB、Vectorwise 同源）在做嵌入式分析项目 MonetDBLite 时发现边缘计算 AP 分析市场的需求与限制，后来启动 DuckDB；目标包括：
  1. **OLAP + ETL 混合负载**：处理分析查询的同时不完全牺牲 OLTP 性能，支持批量 append/update；
  2. **传输效率**：进程内与宿主应用共享地址空间，DBMS 与机器学习/绘图等应用之间传数据方便；
  3. **弹性/可靠性**：边缘硬件差异大、更易故障，嵌入式 DBMS 要检测问题并防止数据损坏；
  4. **资源协作**：DB 不是机器唯一使用者，要能优雅适应 CPU/内存资源争用。
- **主要组件**：Parser → Logical Planner（binder + plan generator + 统计信息传播）→ Optimizer（动态规划 join order，复杂 join graph 回退贪心；子查询消除；表达式 rewrite；采样 + HyperLogLog 基数估计；physical planner 选 hash/sort-merge join）→ Execution Engine + Transaction/Storage Managers。
- **执行引擎演进**：最早是 pull-based Volcano + `GetChunk`（并行靠 Exchange Operator，存在 plan explosion、数据倾斜、中间结果物化成本）；**2021 年切换为 push-based pipelines + Morsel-driven 并行**。算子抽象为 Source / Operator / Sink；push 模型让控制流显式化，可利用 vector cache、scan sharing、backpressure、async I/O。
- **Vector 设计**：自定义向量格式类似 Arrow 但更偏执行优化（与 Velox 团队交流）；统一 `selection` 数组访问不同物理格式；字符串短串 inline、长串 4-byte prefix + 8-byte pointer；`STRUCT` 用多个 vector 表达、`LIST` 用 offset+length 表达，从而复用现有算子计算嵌套类型；**因可移植性不采用 JIT**（避免 LLVM 等大依赖）。
- **事务与 MVCC**：ACID；受 HyPer 启发的 MVCC 变体、快照隔离 + 乐观并发控制；更新同一行会 abort 当前事务；in-place 更新 + undo buffer。
- **存储**：单文件 block-based（block 4K，WAL 独立文件）；表水平切 row group（当时约 120K 行），row group 内列存；**轻量级压缩**（RLE/bitpacking/dictionary/FOR/delta）优先于 gzip/zstd 等重量级压缩，便于部分解压与执行；每个块带每列 min/max 索引（zonemap）和轻量级索引。
- **内存/外部存储**：lock-free buffer manager（约 256KB 粒度）；支持 larger-than-memory（out-of-core）执行，内存不足时 hash join 退化为 sort-merge join 等，追求性能平滑下降；外部格式（Parquet/CSV/JSON/Arrow/Pandas/SQLite/Postgres）、可插拔 catalog、可插拔文件系统/HTTP/S3、扩展（`INSTALL`/`LOAD`）、WASM。
- **版本演进注记（2.0 后）**：回答中“Parser 源自 Postgres”已被 2.0 的 PEG parser 取代（可加载 `legacy_parser` 回退）；“无服务器进程”仍是默认，但 2.0 新增可选 Quack 客户端-服务器模式；其余 MVCC、push-based pipelines、向量化、轻量压缩、zonemap 等基础设计延续。

## 3. DuckDB 2.0 重点新功能（2026-10-21，Cinnamon Teal）

| 功能 | 要点 |
|---|---|
| **Quack 客户端-服务器模式** | `CALL quack_serve(token='...')`；客户端 `ATTACH 'quack:localhost' AS qk (TOKEN '...'); CONNECT qk;`；CLI `duckdb -serve` / `-connect`；默认只监听 localhost，对外建议 TLS 反代；**默认仍可纯进程内使用** |
| **`CONNECT`** | 可连接支持该语法的远程库，包括 PostgreSQL/MySQL，并带远程下推优化 |
| **异步 I/O** | Parquet/CSV/原生存储异步读，远程对象存储（S3 等）吞吐更高 |
| **VARIANT 类型** | 半结构化/无模式数据（JSON 等）列式存储；自动 shred 压缩；Parquet 读写支持；`variant_*` 函数 |
| **CLI Agent Mode** | 检测到 coding agent 自动用紧凑 Markdown 表、截断提示、JSON 错误、长查询成本预估；手动用 `-agent` / `-no-agent` |
| **PEG SQL 解析器** | 替代 PostgreSQL 派生解析器，错误位置更精确，扩展可 hook 语法；可加载 `legacy_parser` 回退 |
| **Triggers** | `CREATE TRIGGER`，BEFORE/AFTER、ROW/STATEMENT、transition tables、RETURNING；适合审计/增量维护物化视图（部分组合尚不支持） |
| **扩展仓库** | 可自建签名扩展仓库（RSA 公钥固定）；C API v2；DuckLake 1.1 / Iceberg / Delta 更新 |
| **SQL 方言** | 数据修改 CTE、`$variable` 简写、`NEAREST` join、嵌套 schema、JSON mutation 函数、`FETCH FIRST`、`CREATE SECURE VIEW`、`PARTITION_PATH`、GeoJSON 写入等 |
| **Python** | 2.0 要求 Python ≥ 3.11；新增 Python Appender；连接并发/游标规则有更新 |

其他易忽略改进：CLI `.schema` 美化、`.manual`、`.history`/`shell_history()`、直接算表达式；`SHOW` 查配置；`regexp_extract` flags；窗口函数可扩展。

## 4. 安装与入口

```bash
# CLI（Linux/macOS）
curl https://install.duckdb.org | bash
# 指定版本 1.5.6
curl https://install.duckdb.org | DUCKDB_VERSION=1.5.6 bash
# CLI via pip / uvx / Docker
pip install duckdb-cli
uvx duckdb-cli
docker run --rm -it -v "$(pwd):/workspace" -w /workspace duckdb/duckdb:2.0.1

# Python（2.0 要求 Python >= 3.11）
pip install duckdb
```

- 其他客户端：R、Java/JDBC、Node（`@duckdb/node-api`）、Go、Rust、C#、C/C++、ODBC、Wasm。
- **UI**：`INSTALL ui; LOAD ui; CALL start_ui();`（当前进程内临时本地 Web 服务，退出即停）；官方桌面应用 `dux` 仍为 preview（2026-12 时 macOS/Windows，暂无 Linux）；也可 JupyterLab、DBeaver、DataGrip、VS Code DuckDB 扩展。
- 本机现状：量化项目 `.venv` 有 DuckDB 1.5.6；系统无 `duckdb` CLI、系统 Python 无 duckdb 包；`~/venvs/duckdb` 当前不存在（2026-12-27 检查）。

## 5. 最小上手示例

### CLI

```sql
duckdb my.duckdb

CREATE TABLE trades (
    symbol VARCHAR,
    ts TIMESTAMP,
    price DECIMAL(10, 2),
    qty BIGINT
);

SELECT symbol, count(*) n, avg(price) avg_price
FROM trades
GROUP BY symbol;

-- 直接查文件
SELECT * FROM 'data/trades.parquet' LIMIT 5;
SELECT * FROM read_csv_auto('data/trades.csv') LIMIT 5;
SELECT * FROM 'data/events.json' LIMIT 5;

DESCRIBE SELECT * FROM 'data/trades.parquet';
.schema
.manual read_parquet
```

### Python

```python
import duckdb
import pandas as pd

con = duckdb.connect()                    # 内存库
# con = duckdb.connect("my.duckdb")      # 文件库

df = con.sql("SELECT * FROM 'data/trades.parquet' WHERE symbol = '600009.SH'").df()

pandas_df = pd.DataFrame({"a": [1, 2, 3]})
print(con.sql("SELECT sum(a) FROM pandas_df").fetchall())

rel = con.sql("SELECT 42 AS answer")
rel.fetchall(); rel.df(); rel.pl(); rel.to_arrow_table(); rel.fetchnumpy()

con.sql("SELECT 42 AS x").write_parquet("out.parquet")
con.execute("COPY (SELECT 42 AS x) TO 'out.csv' (FORMAT csv)")

# 2.0 Python Appender（逐行生成数据）
con.execute("CREATE TABLE releases (version VARCHAR, codename VARCHAR)")
with con.appender("releases") as app:
    app.append_row("2.0", "Cyanoptera")
    app.append_rows([("1.5", "Variegata"), ("1.4", "Andium")])

# 并行线程：每个线程用独立 cursor
with con.cursor() as cur:
    cur.sql("SELECT count(*) FROM releases").fetchall()

con.close()
```

> 库代码不要用模块级全局 `duckdb.sql()`（共享默认连接）；显式创建连接对象。一个 connection 同时只能执行一个调用，多线程用 `con.cursor()`。

## 6. Parquet / CSV / JSON 与数据湖

```sql
-- 单文件 / 列表 / 目录递归 / glob
SELECT * FROM 'test.parquet';
SELECT * FROM read_parquet(['a.parquet', 'b.parquet']);
SELECT * FROM read_parquet('data/');
SELECT * FROM 'data/*.parquet';
SELECT *, filename FROM read_parquet('data/*.parquet');

-- 元数据
SELECT * FROM parquet_metadata('test.parquet');
SELECT * FROM parquet_schema('test.parquet');

-- 写 Parquet（默认 Snappy；可指定 zstd/row group 等）
COPY (SELECT * FROM tbl) TO 'out.parquet' (FORMAT parquet);
COPY tbl TO 'out.parquet' (FORMAT parquet, COMPRESSION zstd, ROW_GROUP_SIZE 100000);
EXPORT DATABASE 'target_dir' (FORMAT parquet);

-- CSV / JSON
SELECT * FROM read_csv_auto('file.csv');
SELECT * FROM read_json_auto('file.json');
```

要点：

- **投影下推**（只读需要列）和**过滤下推**（row group/page index/pruning）；2.0 读写 Parquet page index。
- `read_parquet` 支持 `hive_partitioning`（自动）、`union_by_name`、`schema`（字段 ID/名称映射、cast、增删、2.0 支持 nested children）、`filename`、`file_row_number`、`file_row_group_number`、`prefetch_strategy`、`allow_empty` 等。
- 目录路径递归读取 `.parquet`；只读当前目录用 `dir/*.parquet`。
- `CREATE VIEW v AS SELECT * FROM read_parquet('...')` **创建时就绑定文件**，数据文件必须先存在（量化项目踩过的坑）。

扩展连接：

```sql
SELECT extension_name, installed, description FROM duckdb_extensions();
INSTALL AND LOAD spatial;
INSTALL postgres; LOAD postgres;
ATTACH 'dbname=mydb user=postgres' AS pg (TYPE postgres, READ_ONLY);
UPDATE EXTENSIONS;
```

- `httpfs`（HTTP/S/S3）、`iceberg`、`delta`、`ducklake`、`postgres`、`mysql`、`sqlite`、`fts`、`spatial`、`ui`、`quack`、`legacy_parser` 等。
- 核心扩展自动加载；社区扩展 `INSTALL x FROM community;`；2.0 可建签名扩展仓库；不要从不可信来源加载 unsigned 扩展。

## 7. SQL 特性速查

- 标准 SQL + CTE、窗口函数、GROUPING SETS/CUBE/ROLLUP、`QUALIFY`、`PIVOT`/`UNPIVOT`、`ASOF JOIN`（时间序列近似对齐）、`USING SAMPLE`、`SELECT * EXCLUDE (col)`。
- 嵌套类型：`LIST`、`STRUCT`、`MAP`；Lambda：`list_transform([1,2,3], lambda x: x + 1)`（2.0 起旧 `->` 默认关闭）。
- 2.0：数据修改 CTE、嵌套 schema、`NEAREST` join、JSON mutation 函数、`FETCH FIRST`、`$variable` 简写。
- 内省：`DESCRIBE`、`SHOW`、`EXPLAIN` / `EXPLAIN ANALYZE`、`PRAGMA`、`duckdb_extensions()`、`duckdb_functions()`、`shell_history()`。

## 8. 并发、事务与限制

- **同一进程**：读写模式可读写；多线程由 MVCC + 乐观并发控制；无冲突的并发写可成功，append 不冲突；同时改同一行后提交者可能报事务冲突（重试）。
- **多进程**：同一 `.duckdb` 文件只读模式可多进程同时读；**默认不支持多进程同时写**。2.0 可用 Quack 客户端-服务器模式，或 DuckLake + PostgreSQL catalog 实现多实例并发读写。
- **文件锁**：不要在共享目录/NAS/不同文件系统上随意并发访问 DuckDB 文件。
- **事务**：ACID；2.0 显式事务中任何错误都会中止事务，需 `ROLLBACK`。
- **不适合**：高并发 OLTP、多租户在线服务、密集单行点更新、跨机器分布式大计算；它是单机分析引擎（但可读远程 Parquet / 数据湖）。

## 9. 性能调优清单

- 优先 **Parquet**（列式、压缩）而非每次都解析 CSV；按常用过滤字段做 Hive 分区/排序（改善 zonemap 裁剪）。
- 不要无脑 `SELECT *`；只选需要列 + 下推过滤条件。
- 用 `EXPLAIN ANALYZE` 检查计划/耗时；注意文件数、row group 大小、压缩算法。
- 常用设置：

```sql
SET threads = 4;
SET memory_limit = '4GB';
SET temp_directory = '/path/to/tmp';
SET preserve_insertion_order = false;  -- 常见批量导入/聚合加速选项
```

- 批量导入优先 Arrow/Pandas DataFrame 或 `INSERT INTO ... SELECT`；逐行生成用 Appender（Python 2.0+）。
- 大量小文件会拖慢扫描；远程对象存储可利用 2.0 异步 I/O；离线环境预装扩展。
- Python 库代码：显式 `duckdb.connect()`；多线程用 `cursor()`；避免全局 `duckdb.sql()`。

## 10. 2.0 迁移与版本兼容（重要）

- 支持周期：**2.0 LTS 至少到 2027-10；1.5 延长到 2027-03；1.4 到 2026-11-17**。
- **存储格式**：2.0 默认写 storage version 69，**2.0 之前版本无法读 2.0 新建数据库**；2.0 可读写旧版本文件并保持旧格式（旧版仍可读）。
  - 写兼容旧版文件：`-storage-version v1.5.6`、`storage_compatibility_version` 或 `ATTACH ... (STORAGE_VERSION ...)`。
  - 旧库转 2.0 格式：旧版 `EXPORT DATABASE 'tmp'` → 新版 `IMPORT DATABASE 'tmp'`（或 `COPY FROM DATABASE`）。
  - 多进程共享文件必须统一/兼容版本，先在影子环境测试。
- **Lambda**：旧 `x -> x+1` 默认禁用，用 `lambda x: x+1`；临时 `SET lambda_syntax = 'enable_single_arrow';`（2.1 移除）。
- **解析器行为变化**：`~`/`!~` 改为部分正则匹配；`!` 阶乘优先级变紧；`X'...'`/`B'...'` 变 BLOB/BITSTRING。
- **事务**：显式事务内错误会中止事务（可设 `default_transaction_invalidation_policy` 恢复旧行为）。
- **整数除零**：`//`、`%` 除零报错，可用 `TRY(...)` 或 `TRANSACTION` 设置；`1/0` 仍为 inf。
- **其他**：`MERGE INTO` 多源匹配同目标行 2.0.0 报错但 2.0.1 因性能回退；untyped NULL 保持 NULL 类型；ICU 改扩展；S3 URL 参数禁用；Python 需 ≥3.11 且有 API 变化；C API v2 未稳定。

## 11. 与本库量化项目的关系

- 现有决策：**Parquet 真相源 + DuckDB 视图**；追加式修订/PIT；`quant_data_dir` 会话变量；研究层与实盘层分离，实盘留给 PostgreSQL + TimescaleDB。见 [[06.Personal/量化/量化金融数据库选型-可行性研究|量化金融数据库选型（可行性研究）]]、[[06.Personal/量化/量化研究层数据库Schema设计|量化研究层数据库 Schema 设计（A 股 V1）]]、[[06.Personal/量化/量化系统设计原则-可互换迁移与一致性|量化系统设计原则：可互换迁移与一致性]]。
- 量化项目注意点（2026-12-18 记录）：DuckDB 1.5.6；创建 `read_parquet` 视图前必须已有 Parquet 数据；`quant_data_dir` 每个连接重新 `SET VARIABLE`；本机 i5-3570K 无 AVX2，2.x wheel 曾 SIGILL；研究层离线单写，避免多进程写同一 `.duckdb`；实盘热路径继续用 PostgreSQL。
- 2.0 的 Quack 服务模式对研究层不是必需；若将来需要多客户端并发访问，再评估 Quack/DuckLake，不要默认把 DuckDB 当在线服务。

## 12. 学习路线（建议 7 步）

1. **基础**：CLI + Python 安装；`SELECT`/`CREATE TABLE`/`DESCRIBE`/`COPY`；`.schema`、`.manual`、`EXPLAIN`。
2. **文件直查**：CSV/JSON/Parquet；多文件/目录/glob/`filename`/Hive 分区/元数据函数。
3. **Python 集成**：Pandas/Polars/Arrow 查询；Relation 链式；结果转换；写 Parquet；Appender；cursor 并发。
4. **分析 SQL**：窗口、CTE、`QUALIFY`、`PIVOT`、`ASOF JOIN`、LIST/STRUCT/MAP、Lambda。
5. **扩展与外部数据**：httpfs/S3、postgres/sqlite、iceberg/delta/ducklake、UI/dux。
6. **性能与运维**：Parquet 分区/排序、row group、`memory_limit`/`threads`/`temp_directory`、`EXPLAIN ANALYZE`、并发事务。
7. **实战**：用 1–2GB CSV/Parquet 建本地分析库：导入、分区、视图、10 个分析查询、对比文件布局/内存设置；再评估 1.5.6 与 2.0 兼容性。

## 13. 常见易错点

- `duckdb.connect()` 无参数是内存库，退出即失；持久化要传文件路径。
- 多进程同时写同一 `.duckdb` 不支持；改成单写者/Quack/DuckLake 或多进程只读。
- `CREATE VIEW ... read_parquet(...)` 创建时就绑定文件；先放好 Parquet 再建视图。
- `duckdb.sql()` 共享默认连接；多线程用 `cursor()` / 独立连接。
- 把 DuckDB 当 Web 应用 OLTP 数据库会踩坑（并发/多租户/事务模型不匹配）。
- 2.0 新格式旧版读不了；共享文件部署必须统一版本或写旧格式。
- 依赖固定 1.5.6 的旧环境（无 AVX2）别盲目升级 2.x；先在影子环境测试。

## 原文配图（知乎回答，共 10 张）

以下配图取自知乎回答《如何评价 DuckDB?》（谭巍，2023-05-02），已保存到 `99.Attachments/duckdb-zhihu-01.webp` … `duckdb-zhihu-10.webp`（原文图 11 为空占位 SVG，跳过）。

![[99.Attachments/duckdb-zhihu-01.webp|知乎回答配图 1]]
![[99.Attachments/duckdb-zhihu-02.webp|知乎回答配图 2]]
![[99.Attachments/duckdb-zhihu-03.webp|知乎回答配图 3]]
![[99.Attachments/duckdb-zhihu-04.webp|知乎回答配图 4]]
![[99.Attachments/duckdb-zhihu-05.webp|知乎回答配图 5]]
![[99.Attachments/duckdb-zhihu-06.webp|知乎回答配图 6]]
![[99.Attachments/duckdb-zhihu-07.webp|知乎回答配图 7]]
![[99.Attachments/duckdb-zhihu-08.webp|知乎回答配图 8]]
![[99.Attachments/duckdb-zhihu-09.webp|知乎回答配图 9]]
![[99.Attachments/duckdb-zhihu-10.webp|知乎回答配图 10]]

## 参考来源

- [Why DuckDB](https://duckdb.org/why_duckdb)
- [DuckDB 2.0.0 LTS 发布公告（2026-10-21）](https://duckdb.org/2026/10/21/announcing-duckdb-200)
- [Gems of DuckDB 2.0.0（2026-10-26）](https://duckdb.org/2026/10/26/gems-of-duckdb-200.html)
- [迁移到 DuckDB 2.0](https://duckdb.org/docs/2.0/operations_manual/migration)
- [Installation](https://duckdb.org/docs/2.0/installation)
- [Python API](https://duckdb.org/docs/2.0/clients/python/overview)
- [Parquet](https://duckdb.org/docs/2.0/data/parquet/overview)
- [Concurrency](https://duckdb.org/docs/2.0/connect/concurrency)
- [Extensions](https://duckdb.org/docs/2.0/extensions/overview)
- 离线文档：https://blobs.duckdb.org/docs/duckdb-docs.md （Markdown，约 5MB）
- 知乎《如何评价 DuckDB?》（谭巍，2023-05-02）：[[98.Raw/2026-12-27-zhihu-duckdb-如何评价|原文 raw]]
