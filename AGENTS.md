# AGENTS.md

This file provides guidance to AI coding agents (Claude Code, etc.) when working with code in this repository.

## Project Overview

**yashandb-gorm** 是 YashanDB（崖山数据库）的官方 GORM 驱动（Dialector 实现），基于 GORM 框架，底层依赖 [yashandb-go](https://github.com/yashan-technologies/yashandb-go)（`database/sql` 驱动，CGO → yacapi C 库 → YashanDB）。

- 模块路径：`github.com/yashan-technologies/yashandb-gorm`
- 版本要求：Go 1.21+，`gorm.io/gorm` v1.31.1+
- 本仓库是唯一维护版本；内部 gitlab 版 `gorm-yasdb` 已停止维护，其改动已全部覆盖（2026-12 核对）

## Common Commands

```bash
# 构建 / 静态检查
go build ./...
go vet ./...

# 纯单元测试（无需数据库和客户端库）
go test -count=1 -run 'TestTryRemoveQuotes|TestNormalizeSchemaColumnNames|TestMismatchedCaseHandler' .

# 全量测试（需要 YashanDB 客户端库 + 可连接的实例，见下）
go test -v ./...

# 打包源码
python build.py package -o <output_path>

# 运行示例（需修改其中的 DSN）
go run ./example/main.go
go run ./example/number_demo/main.go
```

### 测试环境（重要）

- **纯单元测试**：`namer_test.go`、`query_test.go`，不依赖任何外部环境。
- **任何调用 `gorm.Open` 的测试（包括 DryRun 模式）** 都会加载底层驱动的 C 客户端库 `libyascli.so`（搜索路径：`LD_LIBRARY_PATH`、`$HOME/.yashandb/client/lib/`）。缺少客户端库时报 `YAS-20001 load yacli library error`，与数据库是否可达无关。
- **集成测试** 需要可连接的 YashanDB 实例。DSN 硬编码在 `conflict_test.go` 的 `testDSN` 常量中；目前仅 `dml_reserved_words_test.go` 支持 `YASDB_DSN` 环境变量覆盖。没有数据库时测试**直接失败，不会自动 skip**。

## Architecture

### 代码结构

```
yashandb-gorm/
├── yasdb.go            # Dialector 入口：Open/New/Config、Initialize、QuoteTo、
│                       #   RewriteConflict/Where/Limit、DataTypeOf、Explain
├── create.go           # 自定义 Create 回调（自增主键用 RETURNING 回填）
├── migrator.go         # Migrator：AutoMigrate、建表/改列、保留字引号、序列管理
├── namer.go            # Namer（包装 NamingStrategy）、ConvertNameToFormat（转大写）、
│                       #   TryRemoveQuotes、NormalizeSchemaColumnNames
├── reserved.go         # 520 个官方保留字（来自 V$RESERVED_WORDS）、IsReservedWord
├── query.go            # MismatchedCaseHandler：结果集大写列名 → schema 字段映射
├── schema_callback.go  # 注册 yasdb:normalize_schema 回调（create/query/update/delete/row/raw）
├── clauses/            # 自定义 clause：IN、Merge、ReturningInto、WhenMatched、WhenNotMatched
├── example/            # 使用示例（main.go、number_demo）
└── *_test.go           # 单元测试 + 集成测试（见上文测试环境）
```

### 数据流

```
GORM → yashandb-gorm (Dialector + 回调) → yashandb-go (database/sql) → CGO/yacapi → YashanDB
```

### 两种命名模式（核心设计）

由 `Config.NamingCaseSensitive` 控制：

- **默认模式（false）**：标识符统一转大写（`ConvertNameToFormat`），保留字转大写并加双引号。`Initialize` 注册两个回调：
  - `yasdb:normalize_schema`：把显式 `gorm:"column:..."` tag 的列名归一化为大写（幂等）；
  - `yasdb:column_mapping`（`MismatchedCaseHandler`）：YashanDB 返回未加引号的列名一律大写，而 GORM scan 大小写敏感，此回调建立 `Statement.ColumnMapping` 映射回 schema 字段。
- **大小写敏感模式（true）**：所有标识符原样加双引号，不包装 Namer，上述两个回调均跳过。
- **手动加引号的标识符**（如 `gorm:"column:\"name\""`）在两种模式下都原样输出，不做任何转换。

### SQL 生成要点

- 绑定占位符为 `:1` `:2` 风格（`numericPlaceholder`），不是 `?` 或 `$1`。
- **Upsert**：YashanDB 不支持 `ON CONFLICT`，`RewriteConflict` 改写为 `ON DUPLICATE KEY UPDATE`；`excluded.col` 转为 `VALUES(col)`；无可更新字段时用主键自赋值实现空操作。
- **自增主键**：通过序列实现，命名 `SEQUENCE__<表名>_`（`GenSequenceName`），`DataTypeOf` 生成 `default <seq>.nextval`；`CreateTable` 时同步 `CreateSequence`；Create 回调用 RETURNING 回填主键。
- **LIMIT/OFFSET**：无 ORDER BY 时自动补主键排序（无主键则 `ORDER BY (SELECT NULL FROM dual)`）。
- **保留字**：DDL/DML 中由 `QuoteTo`/`maybeQuoteName` 自动加引号；但**原始 SQL 片段**（如 `.Where("date = ?")`）不经过 QuoteTo，保留字需用户手动加引号。

## Conventions

- Commit 信息用 `feat:` / `fix:` 前缀，描述中英文均可；PR 合入 `master` 分支。
- 保留字列表以 `V$RESERVED_WORDS` 视图为准，更新时保持同步并注明来源。
- 纯逻辑改动附单元测试（不依赖 DB）；SQL 生成行为改动附 DryRun 断言或集成测试。
- 修改命名/引号行为时，两种模式（默认、大小写敏感）都要覆盖测试，参考 `join_integration_test.go`、`schema_integration_test.go` 的双模式写法。