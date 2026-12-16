---
name: research-database-query-analysis
description: 科研数据库查询与跨表分析：先读数据字典与 schema，记录连接参数、权限与数据快照版本，按字段语义写可执行 SQL，连接键与聚合粒度正确、防行数膨胀，编码型字段不当数值，结果可回查原查询并复算。
---

# 科研数据库查询与跨表分析

## 用途与适用条件
在**授权数据快照**上完成数据库连接、查询语句、结果抽取、字段解释与跨表分析，交付可复核、可复算的查询结果。
**不适用（边界）**：不做数据库运维与权限治理；不跨授权范围访问；不做实验设计。

## 输入契约（运行时固定）
- `/input/case.json`（`case_id`、`output_contract`）、`/input/task.md`；材料为 SQLite 数据库/数据快照 + 数据字典（表、字段、含义、单位、取值范围）。
- 使用 `scientific-python`（sqlite3 / pandas.read_sql）真实执行查询。

## 五条硬规则（违反即失败）
1. **先读 schema 与数据字典**：列出库表、字段、类型、单位、主外键；连接前确认权限（只读/可写）与数据快照版本；不猜连接参数。
2. **字段语义与类型正确**：编码型字段（如状态码、ID）**不当数值聚合**；单位（μg vs mg）按字典解释；样本状态与实验状态等易混字段不张冠李戴。
3. **连接键与聚合粒度正确**：跨表 JOIN 用对主外键；**漏写连接条件导致行数膨胀**必须识别；聚合粒度与问题匹配（去重后计数 vs 原始行计数）。
4. **结果可回查复算**：保留可执行 SQL、连接对象、快照版本、执行日志与结果行数；交付表能回到原查询。
5. **不静默改数**：缺失/重复记录在统计前说明处理口径；查询为空/报错如实报告，不伪造。

## 六阶段工作流（按序执行）

### Phase 0：连接与权限
记录连接参数、权限范围（只读/可写）、数据快照版本；只读查询不写库。

### Phase 1：schema 发现
列出表名、字段、类型、主外键；与数据字典对齐，建立 `schema_map`；字典缺字段标 `unmapped`。

### Phase 2：字段解释
依据字典解释字段含义、取值范围、统计口径；识别易混字段并说明取舍。

### Phase 3：查询设计
按问题生成可执行 SQL：时间范围、筛选条件、排序/分页；连接键与聚合粒度显式写清；预判行数膨胀风险。

### Phase 4：执行与调试
真实执行；报错定位（表名/字段名/语法/连接键）；记录 SQL、执行时间、返回行数。

### Phase 5：结果抽取与跨表分析
结果集导出为结构化表（字段类型/单位/编码/缺失/重复处理说明）；跨表结论写清关联路径与一对多控制。

### Phase 6：交付与复算
输出 `/app/output/`：`query_*.sql`、`results_*.csv`、`schema_map.yaml`、`run.log`、`result.json`。

## 输出契约（`/app/output/result.json`）
```json
{
  "case_id": "<原样保留>",
  "status": "success|partial|failed",
  "task_type": "research-database-query-analysis",
  "result": {
    "connection": {"source": "", "permission": "readonly|readwrite", "snapshot_version": ""},
    "schema_map": [{"table": "", "column": "", "dtype": "", "unit": "", "meaning": "", "key": ""}],
    "queries": [{"sql": "", "purpose": "", "join_keys": [], "agg_granularity": "", "row_count": 0, "exec_time_s": 0}],
    "cross_table_analysis": [{"question": "", "join_path": "", "inflation_control": "", "conclusion": ""}],
    "outputs": ["results_1.csv"]
  },
  "sources": [{"location": "<库/表/字段/字典条目>", "quote": "", "confidence": "high|medium|low"}],
  "uncertainty": ["<字段歧义/权限不足/快照版本不明/需人工确认项>"],
  "change_records": [{"object": "", "change": "", "reason": ""}],
  "checks": {"schema_read": true, "types_correct": true, "join_keys_correct": true, "no_row_inflation": true, "traceable_to_query": true, "reproducible": true}
}
```
保留 `output_contract` 全部字段。

## 异常处理
- 连接失败/权限不足：`status=failed`，保留失败现场，不猜参数、不越权。
- 空结果/字段歧义：如实报告并说明，不伪造。
- 一对多膨胀：改用 DISTINCT/正确聚合粒度或拆分查询，记录处理。
- 编码/类型不一致：按字典修正或标 uncertainty。

## 最小调用示例（示例，非正式案例结果）
```text
输入：case_id="demo"，材料为 SQLite 快照（samples/batches/readings）+ 数据字典，任务=按批次统计某指标均值。
执行：连库→schema 对齐→字段解释→JOIN 设计（防膨胀）→执行→导出→复算。
示意输出：query.sql 真实执行；结果行数经去重核对无膨胀；results.csv 每行可回到 SQL；schema_map 与字典一致。
```
