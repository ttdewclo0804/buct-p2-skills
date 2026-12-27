# 执行自查清单（统计分析与结果解读）

> 交付前逐项勾选；未满足项写进 result.json 的 `uncertainty` / `change_records`，不静默。

## 逐项勾选
- [ ] 已读 `/input/case.json`（取 case_id、output_contract）与 `/input/task.md`
- [ ] 已实际读取数据表、数据字典、数据库文件（不按文件名臆测内容）
- [ ] 数据字典字段语义/单位/类型/取值口径已建立 `field_spec`
- [ ] 缺失值未当 0；缺失策略来自字典/任务，删补行数与理由已记录
- [ ] 异常值已稳健诊断（物理界 + MAD/IQR），剔除/盖帽有依据，默认 keep+flag
- [ ] 重复记录已按主键去重，保留/合并行已记录，样本量未虚增
- [ ] 每条 `change_records` 含 before/after/rule/reason
- [ ] 描述统计含 n、缺失数、均值/中位数、SD/IQR、分位数、单位与口径
- [ ] 已做正态性（Shapiro-Wilk/Q-Q）与方差齐性（Levene）检验并记录统计量与 p
- [ ] 检验方法与设计匹配（独立/配对、两组/多组、参数/非参数）；三组未塞进两样本 t 检验
- [ ] ≥3 组两两比较已做多重比较校正（Tukey/Bonferroni/Holm）并写明方法与 α
- [ ] 推断结果含 p + 效应量（d/η²/OR 等）+ 95% CI + 样本量 + 方向
- [ ] 解释区分统计显著与实际意义，不写“p<0.05=证明有效”；区间未误读为个体取值范围
- [ ] 三个案例都产出基础交付物（闭环，无空白案例）
- [ ] 主结果文件已落 `/app/output`：cleaned_data.csv、results.csv、analysis.py、run.log、field_mapping.md、report.md、result.json
- [ ] run.log 含命令、包版本、随机种子、退出码
- [ ] field_mapping.md 记录来源/字段/规则映射，可回溯到源数据
- [ ] result.json 字段齐全：case_id 原样、output_contract 全字段、deliverables、status/sources/uncertainty/change_records
- [ ] 异常（样本量不足/组内方差为 0/假设不成立/单位不明/连接失败）如实记录，不硬算

## 最小可交付结果片段（示例，非正式案例结果）
```json
{
  "case_id": "demo-case-001",
  "output_contract": {"<字段名>": "<原样保留值>"},
  "status": "partial",
  "task_type": "statistical-analysis-interpretation",
  "deliverables": ["/app/output/cleaned_data.csv", "/app/output/results.csv", "/app/output/analysis.py", "/app/output/run.log", "/app/output/field_mapping.md", "/app/output/report.md", "/app/output/result.json"],
  "result": {
    "field_spec": [{"field": "sepal_length", "semantic": "花萼长度", "dtype": "float", "unit": "cm", "allowed": [0, 20]}],
    "preprocessing": {"n_before": 150, "n_after": 147, "missing_handled": [{"field": "sepal_length", "n": 3, "action": "flag_not_impute"}], "outliers": [{"field": "sepal_width", "n": 2, "action": "keep_flag"}], "duplicates_merged": [{"rule": "sample_id", "n": 1}]},
    "descriptive": [{"field": "sepal_length", "n": 147, "mean": 5.84, "median": 5.80, "sd": 0.83, "iqr": 1.30, "unit": "cm", "note": "缺失 3 已标记未填补"}],
    "inference": [{"comparison": "三组花萼长度", "method": "one-way ANOVA", "assumption_checks": [{"check": "Shapiro-Wilk", "p": 0.4}, {"check": "Levene", "p": 0.6}], "statistic": 119.3, "df": [2, 144], "p": 0.0001, "multiple_comparison": "Tukey HSD", "effect_size": 0.62, "effect_size_type": "eta-squared", "ci95": [0.52, 0.70], "direction": "组间存在差异"}],
    "interpretation": [{"claim": "三组均值存在统计学差异，效应量中等偏大，区间较窄", "evidence": "F(2,144)=119.3, p<0.001, η²=0.62, 95% CI [0.52,0.70]", "confidence": "high"}]
  },
  "sources": [{"location": "iris.csv sepal_length 列 + 数据字典", "quote": "单位 cm", "confidence": "high"}],
  "uncertainty": ["缺失 3 例按未填补处理，未做插补"],
  "change_records": [{"field": "sepal_length", "before": "150 行", "after": "147 行", "rule": "缺失标记", "reason": "字典未给出填补口径"}]
}
```
（以上片段为示例骨架，非正式案例答案。）
