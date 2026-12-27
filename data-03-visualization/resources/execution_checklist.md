# 执行自查清单（科研数据可视化）

> 交付前逐项勾选；未满足项写进 result.json 的 `uncertainty` / `change_records`，不静默。

## 逐项勾选
- [ ] 已读 `/input/case.json`（取 case_id、output_contract）与 `/input/task.md`
- [ ] 已实际读取数据表、数据字典、目标图意材料（不按文件名臆测内容）
- [ ] 已确认数据口径：字段单位/类型、缺失/异常/重复如何处理并留痕
- [ ] 图型与「数据类型 × 分析目的」匹配，推荐与不推荐都写理由（参照 `resources/chart_selection.md`）
- [ ] 数值比较用位置/长度，未用面积、角度、3D、双轴夸大差异
- [ ] 坐标轴标目 + 单位 + 刻度齐全；未截断基线（截断则显著标注）
- [ ] 误差线写清口径（SD / SE / 95% CI），图注写明
- [ ] 显著性标记写清检验方法与多重比较校正
- [ ] 图注含样本量 n 与统计方法，可独立于正文读懂
- [ ] 配色色盲友好 + 灰度可辨（Okabe-Ito / viridis 等），色标范围明确
- [ ] 缩放到单栏宽度后字号/线宽仍可读（≥6pt / ≥0.5pt）
- [ ] 已导出矢量（PDF/SVG，字体嵌入）+ ≥300 dpi PNG
- [ ] 中文/特殊符号不乱码（用系统可用字体，如 Noto Sans CJK / SimHei）
- [ ] 逐元素与源数据一致性自检已做（数值、系列、色标范围、误差线逐项核对）
- [ ] 三个案例都产出基础图件（闭环，无空白案例）
- [ ] 主结果文件已落 `/app/output`：figures/（PDF/SVG/PNG）、plot_*.py、run.log、data_profile.md、chart_mapping.md、caption.md、result.json
- [ ] run.log 含命令、包版本、字体、退出码
- [ ] result.json 字段齐全：case_id 原样、output_contract 全字段、deliverables、status/sources/uncertainty/change_records
- [ ] 异常（类别过多/样本量不足/字体缺失/导出失败/口径不明）如实记录，不静默

## 最小可交付结果片段（示例，非正式案例结果）
```json
{
  "case_id": "demo-case-001",
  "output_contract": {"<字段名>": "<原样保留值>"},
  "status": "partial",
  "task_type": "scientific-data-visualization",
  "deliverables": ["/app/output/figures/boxplot_alcohol.pdf", "/app/output/figures/boxplot_alcohol.svg", "/app/output/figures/boxplot_alcohol.png", "/app/output/plot_boxplot.py", "/app/output/run.log", "/app/output/data_profile.md", "/app/output/chart_mapping.md", "/app/output/caption.md", "/app/output/result.json"],
  "result": {
    "data_profile": {"n": 178, "fields": ["alcohol"], "unit": "%v/v", "missing_handled": "0 缺失", "outliers_handled": "IQR 诊断，keep+flag"},
    "chart_plan": [{"purpose": "三组分布比较", "data_type": "连续单变量分组", "chosen_chart": "箱线图+散点", "reason": "位置比较+显示分布", "not_chosen": "柱状图", "not_chosen_reason": "只显示均值掩盖分布"}],
    "figures": [{"path": "/app/output/figures/boxplot_alcohol.pdf", "encoding": "位置", "axes": "酒精含量 (%v/v)", "error_bar_type": "无（箱线图用中位数+IQR）", "significance": "Kruskal-Wallis + Dunn 校正, * p<0.05", "caption": "三类酒精含量分布，n=178，中位数与 IQR 显示"}],
    "export": [{"path": "/app/output/figures/boxplot_alcohol.pdf", "format": "pdf", "dpi": 300, "fonts_embedded": true, "column_width": "89mm 单栏"}]
  },
  "sources": [{"location": "wine.csv alcohol 列 + 数据字典", "quote": "单位 %v/v", "confidence": "high"}],
  "uncertainty": ["箱线图未标注误差线，改为中位数+IQR 口径并在图注说明"],
  "change_records": [{"field": "alcohol", "before": "原始 178 行", "after": "178 行（无改动）", "rule": "无缺失", "reason": "数据字典确认口径"}]
}
```
（以上片段为示例骨架，非正式案例答案。）
