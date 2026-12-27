---
name: scientific-data-visualization
description: 科研数据可视化：先确认数据口径，按数据类型×分析目的选图，位置/长度优先于面积/角度的编码，补齐单位/图例/误差线定义/显著性/样本量，色盲友好与灰度可辨，发表级矢量导出，逐元素与源数据一致性自检。
---

# 科研数据可视化

## 用途与适用条件
把科研数据做成**不经二次修补即可投稿/进报告**的图件，同时交付绘图代码与可独立读懂的图注。
**不适用（边界）**：不做实验设计与统计方法创新；不做图像后期美化（PS）；不写论文正文。

## 输入契约（运行时固定）
- `/input/case.json`（`case_id`、`output_contract`）、`/input/task.md`；材料为数据表 + 数据字典 + 目标图意（比较/分布/相关/趋势/构成）。
- **先确认数据口径**：缺失/异常/重复如何处理、字段单位、统计假设是否成立，再选图。

## 五条硬规则（违反即失败）
1. **图型匹配数据与目的**：无序分类比较不画饼图（用条形）、时间序列不画并列柱（用折线/点线）、连续分布用直方/密度/箱线；推荐与不推荐都写理由。
2. **编码不夸大差异**：数值比较用位置/长度，**避免面积、角度、3D 或双轴夸大差异**；类别过多用分面/排序/聚合，不硬塞一张图。
3. **坐标轴诚实**：不截断基线（截断要显著标注）；对数轴明确标注；坐标轴标目+单位+刻度齐全。
4. **误差与显著性写清口径**：误差线必须说明是 SD / SE / 95% CI；显著性标记写清检验方法与校正；图注含样本量、统计方法，可独立于正文读懂。
5. **图上每个元素与源数据一一对应**：交付后做**一致性自检**（数值、系列、色标范围、误差线逐项核对），保证他人按代码可复跑出同一张图。

## 六阶段工作流（按序执行）

### Phase 0：数据口径确认
读数据字典（字段/单位/类型）；处理缺失/异常/重复并留痕；确认统计口径（均值/中位数、误差类型）。

### Phase 1：图表选择（写理由）
按「数据类型 × 分析目的」选图，给出推荐与不推荐原因（参见 `resources/chart_selection.md`）。

### Phase 2：编码与映射
位置/长度优先；颜色只作分类或连续映射（色标范围明确）；形状/分面处理多组；对数变换与双轴仅在有依据时用并标注。

### Phase 3：标注与图注
坐标轴标目+单位+刻度；图例；误差线定义；显著性标记（含方法/校正）；样本量；面板编号与顺序；图注可独立读懂。

### Phase 4：可读性
字号/留白/网格线；色盲友好 + 灰度可辨配色；缩放到单栏宽度仍可读；面板顺序合理。

### Phase 5：发表级导出
矢量 PDF/SVG + ≥300 dpi PNG；字体嵌入；中文/特殊符号不乱码；画布尺寸匹配栏宽；线宽与最小字号下限。

### Phase 6：一致性自检与交付
用代码逐元素核对图上数值与源数据一致；输出 `/app/output/`：`figures/`（PDF/SVG/PNG 图件）、`plot_*.py`、`run.log`、`data_profile.md`、`chart_mapping.md`、`caption.md`、`result.json`（见下）。

## 输出契约（`/app/output/result.json`）
```json
{
  "case_id": "<原样保留>",
  "output_contract": {"<字段名>": "<原样保留值>"},
  "status": "success|partial|failed",
  "task_type": "scientific-data-visualization",
  "deliverables": ["/app/output/figures/*.pdf", "/app/output/figures/*.svg", "/app/output/figures/*.png", "/app/output/plot_*.py", "/app/output/run.log", "/app/output/data_profile.md", "/app/output/chart_mapping.md", "/app/output/caption.md", "/app/output/result.json"],
  "result": {
    "data_profile": {"n": 0, "fields": [], "unit": "", "missing_handled": "", "outliers_handled": ""},
    "chart_plan": [{"purpose": "", "data_type": "", "chosen_chart": "", "reason": "", "not_chosen": "", "not_chosen_reason": ""}],
    "figures": [{"path": "", "encoding": "", "axes": "", "error_bar_type": "", "significance": "", "caption": ""}],
    "export": [{"path": "", "format": "", "dpi": 0, "fonts_embedded": true, "column_width": ""}]
  },
  "sources": [{"location": "<表/列/字典条目>", "quote": "", "confidence": "high|medium|low"}],
  "uncertainty": ["<缺失/异常处理口径不明/误差线含义不明/需人工确认项>"],
  "change_records": [{"field": "", "before": "", "after": "", "rule": "", "reason": ""}],
  "checks": {"chart_matches_data": true, "encoding_honest": true, "axes_labelled": true, "error_bars_defined": true, "colorblind_safe": true, "elements_match_source": true, "export_publication_ready": true}
}
```
保留 `case_id` 与 `output_contract` 全部字段；`deliverables` 列出本案例实际产出的文件路径，便于直接核对完整性。

## 执行优先级与交付清单
1. **先读实际输入（铁律）**：先 `ls /input`、`ls /app`；读 `/input/case.json`（取 `case_id`、`output_contract`）、`/input/task.md`；定位并**实际读取**全部数据表/数据字典/目标图意材料，确认字段单位、类型、缺失/异常/重复口径。不依据文件名标签臆测内容，不依据错误领域标签补造数据。
2. **三案例都要闭环**：预算 64 请求 / 900s / 16384 tokens 内，优先保证**每个案例都产出可用的基础图件**（哪怕标 `partial` + uncertainty），再回头增强单个案例；禁止在一个案例上耗尽预算导致其他案例空白。
3. **真实执行**：数据真实读入；绘图代码真实运行并记录命令/包版本/字体/退出码到 `run.log`；真实导出矢量与渲染预览，禁止只给“建议画什么图”的文字。
4. **每案例交付文件清单**（全部落 `/app/output`）：① `figures/`（PDF/SVG 矢量 + ≥300dpi PNG 预览）② `plot_*.py`（绘图代码）③ `run.log`（命令+版本+字体+退出码）④ `data_profile.md`（数据口径：缺失/异常/重复处理记录）⑤ `chart_mapping.md`（图型选择+编码映射+误差线口径+来源映射）⑥ `caption.md` + `result.json`。
5. **交付前自查**：逐项勾选 `resources/execution_checklist.md`；未满足项如实写进 `uncertainty`/`change_records`，不静默。核心顺序：图型匹配数据 → 位置/长度优先于面积/角度 → 误差线写清口径 → 色盲友好+灰度可辨 → 矢量+300dpi 导出 → 逐元素与源数据一致。

## 异常处理
- 缺失/异常口径不明：标 uncertainty，不静默处理。
- 样本量过小/类别过多：降级用合适图型，写理由。
- 字体缺失/中文乱码：改用系统可用字体并记录；导出失败标 partial 保留现场。

## 最小调用示例（示例，非正式案例结果）
```text
输入：case_id="demo"，材料为 wine 快照 + 数据字典，任务=比较 3 类酒精含量的分布。
执行：口径→选箱线+散点→编码→标注（单位 %、误差线=SD、样本量）→色盲友好配色→PDF/PNG 导出→自检。
示意输出：箱线图（单位 %v/v），图注写明 n、误差线含义；矢量 PDF + 300dpi PNG；逐元素与源数据一致。
```
