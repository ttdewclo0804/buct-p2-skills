# 科研分析代码生成与执行 · 执行自查表

## 逐项勾选（每个案例交付前过一遍）

- [ ] 读输入：已 `ls /input`、`ls /app`，读 `/input/case.json`（case_id、output_contract）与 `/input/task.md`，实际读取全部数据表/数据库快照/数据字典，未依据文件名臆测。
- [ ] 字段对齐：field_map 覆盖「原始列名→语义→类型→单位」，缺列/类型不符已显式报错或记录，未静默跳过。
- [ ] 口径显式：缺失值不当 0、重复未去重不做分组统计、异常值不直接进均值；每条处理策略有注释与依据。
- [ ] 环境锁定：requirements.txt 版本锁定，记录 Python/包版本，说明降级/替代方案，随机种子已固定。
- [ ] 真实执行：命令、退出码、stdout/stderr 全部写入 run.log；未在未运行时声称成功。
- [ ] 结果校验：与数据字典、原始行数、金标准（如有）逐项对照，覆盖数值/结构/图表/查询结果，识别「跑通但算错」。
- [ ] 三案例闭环：三个案例都产出基础交付物，未在一个案例上耗尽预算。
- [ ] 主结果文件：cleaned_data.csv / results.csv / 图已落 `/app/output`。
- [ ] 来源映射：sources 覆盖表/列/字典条目引用，可回溯到来源。
- [ ] 可编辑源文件+预览：脚本与运行日志齐全，图有源文件与渲染结果。
- [ ] 异常如实记录：缺失/异常/失败查询/需人工确认项写入 uncertainty 与 change_records，不静默。
- [ ] result.json 字段齐全：case_id、output_contract、status、deliverables、sources、uncertainty、change_records 全部在列。

## 最小可交付结果片段（示例）

> 以下为**示例**骨架，正式案例以实际输入为准；deliverables 只列本案例真实产出的文件。

```json
{
  "case_id": "<原样保留>",
  "status": "partial",
  "task_type": "scientific-analysis-code-execution",
  "deliverables": ["/app/output/analysis.py", "/app/output/requirements.txt", "/app/output/run.log", "/app/output/cleaned_data.csv", "/app/output/figure.png"],
  "result": {
    "field_map": [{"source": "cement", "semantic": "cement_kg_m3", "dtype": "float", "unit": "kg/m3"}],
    "script": "analysis.py",
    "environment": {"python": "3.11", "requirements": "requirements.txt", "packages": ["pandas==2.2.3", "numpy==2.1.3", "scipy==1.14.1", "matplotlib==3.9.2"]},
    "run": {"command": "python analysis.py --input data.csv", "exit_code": 0, "log": "run.log", "ran_at": "2026-12-27T10:00:00+08:00"},
    "verification": [{"check": "行数", "expected": 1030, "actual": 1030, "pass": true}],
    "outputs": ["cleaned_data.csv", "figure.png"]
  },
  "sources": [{"location": "data.csv:cement", "quote": "", "confidence": "high"}],
  "uncertainty": ["某列缺失率 3%，按字典口径标记未填补"],
  "change_records": [{"file": "analysis.py", "change": "缺失值标记 NaN 未填 0", "reason": "字典口径：缺失不当 0"}],
  "checks": {"fields_aligned": true, "actually_executed": true, "results_verified": true, "no_silent_error": true, "reproducible": true}
}
```
