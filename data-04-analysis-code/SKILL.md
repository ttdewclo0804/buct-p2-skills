---
name: scientific-analysis-code-execution
description: 科研分析代码生成与执行：先读数据字典做字段对齐与口径显式化，依赖版本锁定与环境隔离，真实执行并记录命令行/退出码/日志，结果与金标准和原始行数对照校验，识别“跑通但算错”，失败保留现场可复现。
---

# 科研分析代码生成与执行

## 用途与适用条件
从给定数据与数据字典出发，完成**分析代码生成 → 环境配置 → 真实运行 → 结果验证 → 错误处理**整条链路，交付能复跑、能核对的分析结果。
**不适用（边界）**：不做实验方案设计、机理解释、论文写作；不覆盖全部数据分析环节。

## 输入契约（运行时固定）
- `/input/case.json`（`case_id`、`output_contract`）、`/input/task.md`；材料为数据表/数据库快照 + 数据字典（字段名、类型、单位、口径）。
- 使用 `scientific-python` 工具（Python + pandas/numpy/matplotlib/scipy）真实执行。

## 五条硬规则（违反即失败）
1. **先对齐字段与口径**：字段名与数据字典对齐；单位（μg vs mg）、类型（字符串 vs 数值）显式化；缺列/类型不符先报错不硬跑。
2. **口径显式、不静默**：缺失值不当 0、重复不去重就分组统计、异常值不直接进均值；每条处理策略写注释与依据。
3. **必须真实执行**：记录实际命令行、退出码、日志；禁止在未运行时声称成功。
4. **结果必校验**：与数据字典、原始行数、金标准（如有）对照，覆盖数值/结构/图表/查询结果，识别“跑通了但算错了”。
5. **可复现**：记录数据版本、依赖与版本锁定、随机种子、运行命令与日志，他人可独立重跑出同一数字。

## 六阶段工作流（按序执行）

### Phase 0：字段对齐与口径
读数据字典，建立 `field_map`（原始列名→语义→类型→单位）；记录原始行数/列数；列名与字典不符处标出。

### Phase 1：代码生成
生成清洗/统计/可视化脚本：字段对齐、口径显式、缺失/异常策略可解释；避免堆砌图表类型，按任务目的写。

### Phase 2：环境配置
写 `requirements.txt`（版本锁定）；说明依赖、包冲突与降级/替代方案；记录 Python/包版本；同一环境隔离可复现。

### Phase 3：真实运行
实际执行脚本；记录命令行、退出码、stdout/stderr 日志；路径/编码/类型/内存/超时问题逐一定位修复。

### Phase 4：结果验证
对照校验：数值与字典/金标准/原始行数一致；图表坐标轴/单位/图例与数据一致；查询结果行数正确（连接键对、无漏条件膨胀）；发现静默错误即修复重跑。

### Phase 5：错误处理
对缺列、类型不符、依赖缺失、查询为空、数值溢出、权限不足：识别→重试/降级/终止/转人工，明确策略并保留失败现场。

### Phase 6：交付
输出 `/app/output/`：`analysis.py`、`requirements.txt`、`run.log`（命令+退出码+环境）、结果文件（csv/图）、`result.json`。

## 输出契约（`/app/output/result.json`）
```json
{
  "case_id": "<原样保留>",
  "status": "success|partial|failed",
  "task_type": "scientific-analysis-code-execution",
  "deliverables": ["/app/output/analysis.py", "/app/output/requirements.txt", "/app/output/run.log", "/app/output/cleaned_data.csv", "/app/output/figure.png"],
  "result": {
    "field_map": [{"source": "", "semantic": "", "dtype": "", "unit": ""}],
    "script": "analysis.py",
    "environment": {"python": "", "requirements": "requirements.txt", "packages": []},
    "run": {"command": "", "exit_code": 0, "log": "run.log", "ran_at": ""},
    "verification": [{"check": "", "expected": "", "actual": "", "pass": true}],
    "outputs": ["result.csv", "figure.png"]
  },
  "sources": [{"location": "<表/列/字典条目>", "quote": "", "confidence": "high|medium|low"}],
  "uncertainty": ["<依赖缺失/口径不明/结果与金标准不符/需人工确认项>"],
  "change_records": [{"file": "", "change": "", "reason": ""}],
  "checks": {"fields_aligned": true, "actually_executed": true, "results_verified": true, "no_silent_error": true, "reproducible": true}
}
```
`case_id` 原样复制自输入；`output_contract` 全部字段原样保留；`deliverables` 只列本案例实际产出的文件路径（用于完整性直接核对）。

## 执行优先级与交付清单

1. **先读实际输入（铁律）**：先 `ls /input`、`ls /app`；读 `/input/case.json`（取 `case_id`、`output_contract`）、`/input/task.md`；定位并**实际读取**全部材料文件（数据表/数据库快照/数据字典），逐条核对字段名、类型、单位、口径。不依据文件名标签臆测内容，不依据错误领域标签补造数据。
2. **三案例都要闭环**：预算 64 请求/900s/16384 tokens 内，优先保证**每个案例都产出可用的基础交付物**（哪怕标 partial/uncertainty），再回头增强单个案例；禁止在一个案例上耗尽预算导致其他案例空白。
3. **真实执行**：数据→真实读入并计算；代码→真实运行并记录命令/退出码/日志；查询→真实连接并执行；图表→真实生成可编辑源文件与渲染预览。禁止只给文字建议或示例占位。
4. **每案例交付文件清单**（全部落在 `/app/output`）：① 数据/结果文件（cleaned_data.csv、results.csv 等）② 处理/分析代码（analysis.py）③ run.log（命令+版本+退出码）④ 图表（如适用）⑤ 来源/字段/规则映射（field_map + 处理口径）⑥ result.json（含 deliverables）。数据口径先读字典，缺失不当 0、不静默删除，方法匹配设计。
5. **交付前自查**：逐项勾选 `resources/execution_checklist.md`；未满足项如实写进 uncertainty/change_records，不静默。

## 异常处理
- 缺列/类型不符：报错定位，不静默跳过；必要时按字典补列或转人工。
- 依赖缺失：说明版本与安装/降级方案，记录现场；无法解决标 partial。
- 查询为空/数值溢出：识别并说明，不伪造结果。
- 权限不足：`status=failed`，写明原因，不覆盖原文件。

## 最小调用示例（示例，非正式案例结果）
```text
输入：case_id="demo"，材料为 concrete 快照 + 数据字典，任务=预测抗压强度的特征相关性分析。
执行：字段对齐→写脚本→requirements 锁定→真实运行→与原始行数/字典校验→交付。
示意输出：analysis.py 真实跑通（exit 0），结果与原始 1030 行核对一致，图轴/单位与字典一致；run.log 含命令与版本。
```
