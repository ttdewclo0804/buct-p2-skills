---
name: statistical-analysis-interpretation
description: 统计分析与结果解读：先读数据字典与字段口径，缺失/异常/重复先处理再入统计，按数据结构与设计选检验并先做假设检验，报告 p 值+效应量+置信区间，区分统计显著与实际意义，全程可复算。
---

# 统计分析与结果解读

## 用途与适用条件
对固定科研数据完成**描述统计、推断统计、效应量、置信区间与结果解释**，交付能直接写进报告、且能复算的结论。
**不适用（边界）**：不做实验方案设计与样本量估算；不做论文写作；不覆盖统计建模创新。

## 输入契约（运行时固定）
- `/input/case.json`（`case_id`、`output_contract`）、`/input/task.md`；材料为数据表/数据库快照 + 数据字典（字段语义、单位、取值口径）。
- 案例可能基于 UCI 数据集快照（如 Concrete/Iris/Wine）或 SQLite 数据库；**先读数据字典与字段单位（μg vs mg、字符串 vs 数值）**。

## 五条硬规则（违反即失败）
1. **先读字典再算**：每个字段的语义、单位、类型、取值口径必须先确认；字典未覆盖标 `unmapped`。
2. **不静默改数**：缺失值**不当 0**、不整行删除而不记录删了多少；异常值先识别（稳健诊断）再决定；重复记录先去重（避免样本量虚增）。每一步记录对样本量/分布的影响。
3. **方法匹配设计**：先做正态性（Shapiro-Wilk / 目视 Q-Q）与方差齐性（Levene）检验；两组独立→t/Welch、配对→配对 t/Wilcoxon、三组及以上→ANOVA/Kruskal-Wallis（**不得塞进两样本 t 检验**）；非正态小样本用非参数法。
4. **多重比较必校正**：≥3 组的两两比较用 Tukey/Bonferroni/Holm 等，写明校正方法与 α。
5. **结论不越界**：报告 p 值 + 效应量（Cohen's d / η² / OR 等）+ 置信区间 + 样本量；**不写“p<0.05=证明有效”**，区分统计显著与实际意义；不可解释处标 uncertainty。

## 六阶段工作流（按序执行）

### Phase 0：口径盘点
读数据字典，建立 `field_spec`（语义/类型/单位/取值）；记录 `n`、缺失率、重复组、异常候选；数据源与版本记 `input_manifest`。

### Phase 1：数据预处理（留痕）
1. 缺失：区分未检测/录入缺失/真值 0；策略只来自字典/任务，默认**标记不填补**，记录删补行数与理由。
2. 异常：物理界 + 稳健 MAD/IQR 诊断，默认 `keep+flag`，剔除/盖帽需有依据。
3. 重复：按主键（样品号/受试者/时间戳）去重，记录保留/合并行。
4. 每一步写 `change_records`（before/after/rule/reason）。

### Phase 2：描述统计
给样本量 n、缺失数、均值/中位数、SD/IQR、分位数、分布形态（偏度/峰度或目视），**每个统计量注明单位与口径**（如“单位 mg，n=150，缺失 3”）。

### Phase 3：假设检验与推断
1. 正态性 + 方差齐性检验（记录统计量与 p）。
2. 按设计选检验：独立/配对、两组/多组、参数/非参数。
3. 记录：检验名、统计量、自由度、p 值、方向。
4. 多重比较校正（如适用）。

### Phase 4：效应量与置信区间
给与设计匹配的效应量（均值差及其标准化效应量 d、ANOVA 的 η²/ω²、分类数据关联强度）、95% CI、解释（区间≠个体取值范围）。

### Phase 5：结果解释与报告
把统计结论翻译为可判断表述：差异大小、方向、确定度、剩余不确定性、需人工确认项；写 `/app/output/report.md`。

### Phase 6：可复现交付
输出 `/app/output/`：`cleaned_data.csv`、`results.csv`、`analysis.py`、`run.log`（含包版本、随机种子、命令、退出码）、`field_mapping.md`（来源/字段/规则映射）、`report.md`、`figures/`（如适用）、`result.json`（见下）。

## 输出契约（`/app/output/result.json`）
```json
{
  "case_id": "<原样保留>",
  "output_contract": {"<字段名>": "<原样保留值>"},
  "status": "success|partial|failed",
  "task_type": "statistical-analysis-interpretation",
  "deliverables": ["/app/output/cleaned_data.csv", "/app/output/results.csv", "/app/output/analysis.py", "/app/output/run.log", "/app/output/field_mapping.md", "/app/output/report.md", "/app/output/figures/*.png", "/app/output/result.json"],
  "result": {
    "field_spec": [{"field": "", "semantic": "", "dtype": "", "unit": "", "allowed": []}],
    "preprocessing": {"n_before": 0, "n_after": 0, "missing_handled": [], "outliers": [], "duplicates_merged": []},
    "descriptive": [{"field": "", "n": 0, "mean": null, "median": null, "sd": null, "iqr": null, "unit": "", "note": ""}],
    "inference": [{"comparison": "", "method": "", "assumption_checks": [], "statistic": null, "df": null, "p": null, "multiple_comparison": "", "effect_size": null, "effect_size_type": "", "ci95": [null, null], "direction": ""}],
    "interpretation": [{"claim": "", "evidence": "", "confidence": "high|medium|low"}]
  },
  "sources": [{"location": "<表/列/字典条目>", "quote": "", "confidence": "high|medium|low"}],
  "uncertainty": ["<样本量不足/假设不成立/单位不明/需人工确认项>"],
  "change_records": [{"field": "", "before": "", "after": "", "rule": "", "reason": ""}],
  "checks": {"dictionary_read": true, "no_silent_data_change": true, "method_matches_design": true, "assumptions_checked": true, "effect_size_and_ci_present": true, "reproducible": true}
}
```
保留 `case_id` 与 `output_contract` 全部字段；`deliverables` 列出本案例实际产出的文件路径，便于直接核对完整性。

## 执行优先级与交付清单
1. **先读实际输入（铁律）**：先 `ls /input`、`ls /app`；读 `/input/case.json`（取 `case_id`、`output_contract`）、`/input/task.md`；定位并**实际读取**全部数据表/数据字典/数据库文件，确认字段语义、单位（μg vs mg）、类型与取值口径。不依据文件名标签臆测内容，不依据错误领域标签补造数据。
2. **三案例都要闭环**：预算 64 请求 / 900s / 16384 tokens 内，优先保证**每个案例都产出可用的基础交付物**（哪怕标 `partial` + uncertainty），再回头增强单个案例；禁止在一个案例上耗尽预算导致其他案例空白。
3. **真实执行**：数据真实读入并计算（不写示例占位）；代码真实运行并记录命令/包版本/随机种子/退出码到 `run.log`；图表真实生成源文件与预览。
4. **每案例交付文件清单**（全部落 `/app/output`）：① `cleaned_data.csv`（清洗后数据）+ `results.csv`（统计结果表）② `analysis.py`（处理/统计代码）③ `run.log`（命令+版本+种子+退出码）④ `figures/`（描述/推断图，如适用）⑤ `field_mapping.md`（来源/字段/规则映射：字典映射+清洗规则+检验选择依据）⑥ `result.json`。数据口径先读字典，缺失不当 0、不静默删除，方法匹配设计。
5. **交付前自查**：逐项勾选 `resources/execution_checklist.md`；未满足项如实写进 `uncertainty`/`change_records`，不静默。核心顺序：先读数据字典 → 缺失不当 0 → 先做正态/方差齐性假设检验 → 方法匹配设计 → 多重比较校正 → p+效应量+置信区间 → 区分统计显著与实际意义。

## 异常处理
- 样本量过小/组内方差为 0/缺失率过高：标 `uncertainty`，用适用方法或 `partial` 说明限制，不硬算。
- 假设不成立：换非参数方法并说明；无法判断则 `uncertainty`。
- 单位/字段口径不明：保留原值标 uncertainty，不猜换算。
- 数据库连接失败：`status=failed`，保留失败现场，不伪造结果。

## 最小调用示例（示例，非正式案例结果）
```text
输入：case_id="demo"，材料为 iris 快照 + 数据字典，任务=比较三组花冠长度差异。
执行：口径→预处理→描述→正态/方差齐→ANOVA→Tukey 校正→效应量 η² 与 95% CI→解释。
示意输出：n=150、组均值与 SD（单位 cm）；ANOVA F/p；Tukey 两两 p 已校正；η² 与 CI；结论写“差异有统计学意义，效应量中等，区间较窄”。
```
