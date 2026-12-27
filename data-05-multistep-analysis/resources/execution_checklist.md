# 科研多步骤数据分析 · 执行自查表

## 逐项勾选（每个案例交付前过一遍）

- [ ] 读输入：已 `ls /input`、`ls /app`，读 `/input/case.json`（case_id、output_contract）与 `/input/task.md`，实际读取全部原始表/多表/数据库快照/数据字典，未依据文件名臆测。
- [ ] 任务边界：analysis_plan 写明读哪张表、算到哪列、输出什么；边界不清先写 plan，不盲目开算。
- [ ] 字段对齐：field_map 覆盖「原始列名→语义→类型→单位」，跨表主键对齐，缺列/类型不符已显式记录。
- [ ] 五段串通：导入→清洗→统计→可视化→报告在同一环境真实执行，每步留 input/rule/result/failure_state。
- [ ] 不静默丢数据：缺失/异常/重复每步记录 n_before/n_after 与规则；缺失不当 0，筛除/合并/填补写明依据。
- [ ] 数字同源：报告正文数字/表格/图形来自同一结果对象回填，可回算、可更新，不手抄数字。
- [ ] 失败可定位恢复：每步有检查点，失败记录步骤/原因/回退位置，不从零重来。
- [ ] 三案例闭环：三个案例都产出基础交付物，未在一个案例上耗尽预算。
- [ ] 主结果文件：cleaned_data.csv / results.csv / figures/ / report.md 已落 `/app/output`。
- [ ] 来源映射：sources 覆盖表/列/字典条目引用，可回溯到来源。
- [ ] 可编辑源文件+预览：代码与运行日志齐全，图有源文件与渲染结果。
- [ ] 异常如实记录：空表/列缺失/类型不符/除零/编码错误/连接失败写入 uncertainty 与 change_records，不静默。
- [ ] result.json 字段齐全：case_id、output_contract、status、deliverables、sources、uncertainty、change_records 全部在列。

## 最小可交付结果片段（示例）

> 以下为**示例**骨架，正式案例以实际输入为准；deliverables 只列本案例真实产出的文件。

```json
{
  "case_id": "<原样保留>",
  "status": "partial",
  "task_type": "multistep-scientific-data-analysis",
  "deliverables": ["/app/output/analysis.py", "/app/output/run.log", "/app/output/cleaned_data.csv", "/app/output/results.csv", "/app/output/figures/boxplot.png", "/app/output/report.md"],
  "result": {
    "analysis_plan": {"task": "比较三类酒精含量", "inputs": ["wine.csv", "data_dict.md"], "outputs": ["report.md"], "boundary": "wine.csv 三列酒精字段"},
    "field_map": [{"source": "alcohol", "semantic": "alcohol_pct", "dtype": "float", "unit": "%v/v"}],
    "steps": [
      {"step": "clean", "input": "raw", "rule": "重复按主键去重；缺失标记不填补", "result": "去重 3 行", "n_before": 178, "n_after": 175, "failure_state": "ok"}
    ],
    "report": "report.md",
    "outputs": ["cleaned_data.csv", "results.csv", "figures/boxplot.png"]
  },
  "sources": [{"location": "wine.csv:alcohol", "quote": "", "confidence": "high"}],
  "uncertainty": ["3 行重复记录按主键合并，口径见 change_records"],
  "change_records": [{"step": "clean", "field": "row_id", "before": "178", "after": "175", "rule": "按主键去重", "reason": "重复记录按主键合并"}],
  "checks": {"boundary_defined": true, "steps_chained": true, "no_silent_data_loss": true, "numbers_single_sourced": true, "recoverable_on_failure": true}
}
```
