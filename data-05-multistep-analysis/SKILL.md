---
name: multistep-scientific-data-analysis
description: 科研多步骤数据分析：先明确任务边界（读哪张表、算哪列），导入→清洗→统计→可视化→报告五段在同一环境串通，每步记录输入/规则/结果/失败状态与行数影响，报告数字与表格图形同源可回算，失败可定位恢复。
---

# 科研多步骤数据分析

## 用途与适用条件
把一条真实分析任务从**原始表推进到可交回的报告**，五段（数据导入、清洗、统计、可视化、报告生成）在同一环境里串通，产出可复核、可重跑的结果。
**不适用（边界）**：不做实验方案设计；不覆盖全部分析领域；只做“能串起来的真实分析链路”。

## 输入契约（运行时固定）
- `/input/case.json`（`case_id`、`output_contract`）、`/input/task.md`；材料为原始表/多表/数据库快照 + 数据字典。
- 使用 `scientific-python` 真实执行。

## 五条硬规则（违反即失败）
1. **先定任务边界**：明确要读哪张表、算到哪列、输出什么；边界不清先写 `analysis_plan`，不盲目开算。
2. **输入输出固定**：同结构数据可复跑；字段映射、类型、单位显式声明，换一批同结构数据不用改代码逻辑。
3. **每步留痕、不静默丢数据**：导入/清洗/统计/可视化/报告每步记录 `input → rule → result → failure_state` 与**行数影响**（清洗前后 n）；任何筛除/合并/填补写明规则与依据。
4. **数字同源**：报告正文数字、表格、图形必须同源（同一结果对象回填），可回算、可更新，不允许手抄数字。
5. **失败可定位恢复**：每步有检查点；失败记录发生在哪一步、什么原因、可回退到哪一步，不从零重来。

## 五段工作流（按序执行，每步留检查点）

### 第 1 段：数据导入与字段对齐
读入单表/多表；字段名/类型/单位对齐（写 `field_map`）；跨表主键对齐；记录各表行数。

### 第 2 段：清洗与异常处理
缺失值（区分未检测/录入缺失/真值 0，默认标记不填补）、异常值（物理界+稳健诊断，默认 keep+flag）、重复记录（按主键合并）；记录每步对行数与分布的影响。

### 第 3 段：统计分析与假设校验
按数据结构选描述/推断方法；先校验前提（分布/独立性/样本量/多重比较）；记录方法选择依据。

### 第 4 段：可视化与图表选型
按数据形态与结论意图选图；保证坐标轴/聚合层级/误差表示与底层数据一致；不放大或掩盖差异。

### 第 5 段：报告生成与数字回填
结果自动写入报告，正文数字/表格/图形同源；保留版本与口径说明；写 `/app/output/report.md`。

## 输出契约（`/app/output/result.json`）
```json
{
  "case_id": "<原样保留>",
  "status": "success|partial|failed",
  "task_type": "multistep-scientific-data-analysis",
  "deliverables": ["/app/output/analysis.py", "/app/output/run.log", "/app/output/cleaned_data.csv", "/app/output/results.csv", "/app/output/figures/boxplot.png", "/app/output/report.md"],
  "result": {
    "analysis_plan": {"task": "", "inputs": [], "outputs": [], "boundary": ""},
    "field_map": [{"source": "", "semantic": "", "dtype": "", "unit": ""}],
    "steps": [{"step": "import|clean|stats|plot|report", "input": "", "rule": "", "result": "", "n_before": 0, "n_after": 0, "failure_state": "ok|warn|failed"}],
    "report": "report.md",
    "outputs": ["cleaned.csv", "results.csv", "figures/"]
  },
  "sources": [{"location": "<表/列/字典条目>", "quote": "", "confidence": "high|medium|low"}],
  "uncertainty": ["<边界不清/口径不明/失败步骤/需人工确认项>"],
  "change_records": [{"step": "", "field": "", "before": "", "after": "", "rule": "", "reason": ""}],
  "checks": {"boundary_defined": true, "steps_chained": true, "no_silent_data_loss": true, "numbers_single_sourced": true, "recoverable_on_failure": true}
}
```
`case_id` 原样复制自输入；`output_contract` 全部字段原样保留；`deliverables` 只列本案例实际产出的文件路径（用于完整性直接核对）。

## 执行优先级与交付清单

1. **先读实际输入（铁律）**：先 `ls /input`、`ls /app`；读 `/input/case.json`（取 `case_id`、`output_contract`）、`/input/task.md`；**先定任务边界**——明确读哪张表、算到哪列、输出什么，定位并实际读取全部材料文件（原始表/多表/数据库快照/数据字典）。不依据文件名标签臆测内容，不依据错误领域标签补造数据。
2. **三案例都要闭环**：预算 64 请求/900s/16384 tokens 内，优先保证**每个案例都产出可用的基础交付物**（哪怕标 partial/uncertainty），再回头增强单个案例；禁止在一个案例上耗尽预算导致其他案例空白。
3. **真实执行**：导入→清洗→统计→可视化→报告五段在同一环境真实串通，每步记录 input/rule/result/failure_state 与行数影响；数字从数据回算、同源回填，禁止只给文字建议或示例占位。
4. **每案例交付文件清单**（全部落在 `/app/output`）：① 数据/结果文件（cleaned_data.csv、results.csv）与报告（report.md）② 处理/分析代码（analysis.py）③ run.log（命令+版本+退出码）④ 图表（figures/，如适用）⑤ 来源/字段/规则映射（field_map + 清洗规则与行数变化）⑥ result.json（含 deliverables）。数据口径先读字典，缺失不当 0、不静默删除，方法匹配设计。
5. **交付前自查**：逐项勾选 `resources/execution_checklist.md`；未满足项如实写进 uncertainty/change_records，不静默。

## 异常处理
- 空表/列缺失/类型不符/除零/编码错误：识别并记录失败步骤与原因，可回退到上一检查点。
- 数据库连接失败/权限不足：`status=failed` 或 `partial`，保留现场，不伪造结果。
- 边界不清：先写 `analysis_plan` 与 uncertainty，不硬算。

## 最小调用示例（示例，非正式案例结果）
```text
输入：case_id="demo"，材料为 wine 快照 + 数据字典，任务=“清洗后比较三类酒精含量并出报告”。
执行：定边界→导入对齐→清洗（记录 n 变化）→ANOVA 校验→箱线图→报告数字回填。
示意输出：五段串通，report.md 数字与表格/图同源；清洗前后 n 记录在案；任一步失败可定位并回退。
```
