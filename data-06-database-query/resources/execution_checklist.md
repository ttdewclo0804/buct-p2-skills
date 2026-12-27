# 执行自查表（逐项勾选）· research-database-query-analysis

## 一、读输入
- [ ] 已 `ls /input`、`ls /app`，确认材料文件真实存在
- [ ] 已读 `/input/case.json`，原样复制 `case_id` 与 `output_contract` 全部字段
- [ ] 已读 `/input/task.md`，明确每个案例的问题、时间区间、筛选条件与跨表维度
- [ ] 已实际读取数据字典与 schema（表/字段/类型/单位/主外键/取值范围）

## 二、完成度
- [ ] 3 个案例均产出至少一份基础交付物（不空白）
- [ ] 覆盖题目要求的表/字段/时间区间/筛选条件/跨表维度；未覆盖部分已说明

## 三、真实执行
- [ ] 数据库真实连接并执行查询，记录连接参数/权限/数据快照版本
- [ ] 记录 SQL、返回行数、执行时间、退出码到 `run.log`
- [ ] 无"像 SQL 的文本"或手填数字冒充执行结果

## 四、正确性
- [ ] 编码型字段（状态码/ID）未当作数值聚合
- [ ] 单位（μg vs mg）按字典解释
- [ ] 连接键用对，聚合粒度与问题匹配（去重后计数 vs 原始行计数）
- [ ] 一对多连接无行数膨胀（DISTINCT/正确粒度已核对）
- [ ] 缺失/重复记录统计前说明处理口径，不当 0、不静默删除
- [ ] 结果数值可独立复算、每行可回到原查询

## 五、交付物（/app/output）
- [ ] 数据/结果文件（`results_*.csv`、清洗表）
- [ ] 查询/分析代码（`query_*.sql`）
- [ ] `run.log`（命令 + sqlite3/pandas 版本 + 退出码 + 行数）
- [ ] 图表（如适用）
- [ ] `schema_map.yaml`（来源/字段/规则映射）
- [ ] `result.json`（字段齐全，见下）

## 六、result.json 字段
- [ ] `case_id` 原样；`output_contract` 全部保留
- [ ] honest `status`/`sources`/`uncertainty`/`change_records`
- [ ] `deliverables` 列出实际产出文件路径（与磁盘一致）

## 七、异常如实记录
- [ ] 连接失败/权限不足/空结果/字段歧义/一对多膨胀/类型不一致均有处置说明

---

## 最小可交付结果片段骨架（示例）
以下为示意结构（标注"示例"，非正式案例结果），Agent 可照抄骨架并替换占位符：

```json
{
  "case_id": "<从 /input/case.json 原样复制>",
  "status": "success",
  "task_type": "research-database-query-analysis",
  "deliverables": ["query_1.sql", "results_1.csv", "schema_map.yaml", "run.log", "result.json"],
  "result": {
    "connection": {"source": "case.db", "permission": "readonly", "snapshot_version": "v1"},
    "schema_map": [{"table": "samples", "column": "status", "dtype": "INT", "unit": "", "meaning": "样本状态码", "key": "fk"}],
    "queries": [{"sql": "SELECT ...", "purpose": "按批次统计均值", "join_keys": ["samples.id=readings.sample_id"], "agg_granularity": "每批次去重样本", "row_count": 42, "exec_time_s": 0.03}],
    "cross_table_analysis": [{"question": "", "join_path": "", "inflation_control": "", "conclusion": ""}],
    "outputs": ["results_1.csv"]
  },
  "sources": [{"location": "数据字典：samples.status", "quote": "样本状态码", "confidence": "high"}],
  "uncertainty": [],
  "change_records": [],
  "checks": {"schema_read": true, "types_correct": true, "join_keys_correct": true, "no_row_inflation": true, "traceable_to_query": true, "reproducible": true}
}
```
