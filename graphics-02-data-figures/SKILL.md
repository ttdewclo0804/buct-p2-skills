---
name: scientific-data-chart-authoring
description: 科研数据图表生成与编辑：把源数据字段映射为柱高/点位置/色阶/误差线等图元，按目标样式调整字号线宽配色，校验轴标签单位/图例/误差线含义/显著性/样本量，建立图元到源数据行列的映射，交付可编辑矢量与合规导出。
---

# 科研数据图表生成与编辑

## 用途与适用条件
从表格/统计结果/实验记录生成或编辑柱状图、折线图、散点图、箱线图、热图或多面板图，交付**可编辑、可复核、可投稿**的图件，并保留图元→源数据的对应关系。
**不适用（边界）**：不做统计方法选择与显著性计算是否成立（由数据分析方向负责）；不做实验方案设计。

## 输入契约（运行时固定）
- `/input/case.json`（`case_id`、`output_contract`）、`/input/task.md`；材料为数据表 + 图型/样式要求。
- 组织方修订：concrete source-bound drawing workorder（如 source_value_chart）；须交付真实可编辑 SVG/PNG/PDF，来源保全的编辑。

## 五条硬规则（违反即失败）
1. **图元与源数据一一映射**：柱高/点位置/色阶/扇区角度/误差线长度必须来自源数据具体字段；每根柱子能回答“来自哪列哪行”。
2. **轴、单位、量级正确**：轴标签含单位与量级，刻度范围与数据一致；不写错单位、不截断基线（截断须标注）。
3. **图例与系列、误差线与显著性写清口径**：图例项与系列严格对应；误差线写明 SD/SE/95%CI；显著性标清方法与校正。
4. **科学实体命名不拼错**：基因/蛋白/物种/化合物名称按来源与命名规范书写；中文不乱码、不变成方框。
5. **可编辑源文件 + 源数据关联 + 合规导出**：交付可编辑矢量；建立 `glyph→field,row` 映射；导出分辨率/色彩空间/字体嵌入/透明背景达标。

## 六阶段工作流（按序执行）

### Phase 0：读数据与要求
读数据表与图型/样式要求；确认字段语义、单位、类型；记录源数据版本。

### Phase 1：数据→图元映射
建立 `data_glyph_map`：每个系列/图元对应哪个字段、行、聚合口径；缺失/异常值处理留痕。

### Phase 2：绘图
按图型要求生成柱状/折线/散点/箱线/热图/多面板图，保证映射可解释。

### Phase 3：样式调整
按目标期刊/模板调字号、线宽、配色、图例位置、面板布局与留白，形成可复用样式配置。

### Phase 4：标注校验
逐项检查轴标签/单位/刻度范围、图例与系列对应、误差线/显著性含义、样本量与图注一致性，识别缺失/错配/遮挡。

### Phase 5：导出与源数据关联
导出可编辑矢量 + 合规位图；写 `glyph_source_map.md`（图元→字段/行号）支持双向回溯。

### Phase 6：交付
输出 `/app/output/`：`figure.svg`、`figure.pdf/png`、`data_glyph_map.md`、`result.json`。

## 输出契约（`/app/output/result.json`）
```json
{
  "case_id": "<原样复制自 /input/case.json>",
  "output_contract": { "<原样保留 /input/case.json 中 output_contract 的全部字段与值>": "" },
  "status": "success|partial|failed",
  "task_type": "scientific-data-chart-authoring",
  "deliverables": ["figure.svg", "figure.png", "figure.pdf", "data_glyph_map.md"],
  "result": {
    "data_profile": {"fields": [], "units": {}, "n": 0, "missing_handled": ""},
    "glyph_map": [{"glyph": "", "series": "", "field": "", "row_range": "", "agg": ""}],
    "figures": [{"source_file": "figure.svg", "exports": [], "axes": "", "legend": [], "error_bar_type": "", "significance": ""}]
  },
  "sources": [{"location": "<表/列/行>", "quote": "", "confidence": "high|medium|low"}],
  "uncertainty": ["<缺列/空值/量级异常/误差线含义不明/需人工确认项>"],
  "change_records": [{"element": "", "before": "", "after": "", "reason": ""}],
  "checks": {"glyphs_traced": true, "axes_units_correct": true, "legend_series_aligned": true, "entities_named_correctly": true, "editable_and_exported": true}
}
```
`case_id` 与 `output_contract` 必须原样复制自输入，`output_contract` 全部字段逐条保留；`deliverables` 列出本案例实际产出的文件路径（相对 `/app/output`）；`status` 只填 `success|partial|failed`，如实反映完成度；`sources`/`uncertainty`/`change_records` 诚实记录，不静默。

## 执行优先级与交付清单
1. **先读实际输入（铁律）**：先 `ls /input`、`ls /app`；读 `/input/case.json`（取 case_id、output_contract）、`/input/task.md`；定位并实际读取全部材料文件（数据表/数据字典/PDF/模板/草图）。不依据文件名标签臆测内容，不依据错误领域标签补造数据。
2. **三案例都要闭环**：预算 64 请求/900s/16384 tokens 内，优先保证**每个案例都产出可用的基础交付物**（哪怕标 partial/uncertainty），再回头增强单个案例；禁止在一个案例上耗尽预算导致其他案例空白。
3. **真实执行**：数据→真实读入并计算；代码→真实运行并记录命令/退出码/日志；查询→真实连接并执行；绘图/文档→真实生成可编辑源文件与渲染预览。禁止只给文字建议或示例占位。
4. **每案例交付文件清单**（全部落在 `/app/output`）：① 可编辑源文件 `figure.svg`（分层、文字可编辑、图元可选中）② 渲染预览与导出件 `figure.png`（≥300dpi）、`figure.pdf`（字体嵌入）③ 数据映射清单 `data_glyph_map.md`（图元→字段/行号可回溯来源）④ `result.json`（case_id + output_contract + deliverables + honest status/sources/uncertainty/change_records）。
5. **交付前自查**：逐项勾选 `resources/execution_checklist.md`；未满足项如实写进 `uncertainty`/`change_records`，不静默。

## 异常处理
- 数据缺列/空值/量级异常：标 uncertainty，不静默补齐或改数。
- 标签过长/字体缺失/中文乱码：换字体/缩写并记录；遮挡则调整布局。
- 导出失败：标 partial，保留现场，不交付坏文件。
- 预算不足：按 Phase 顺序先交付基础图件（源文件 + 渲染 + 映射 + result.json），再增量增强样式/校验；已交付边界写进 change_records。

## 最小调用示例（示例，非正式案例结果）
```text
输入：case_id="demo"，材料=统计结果表，任务=画分组柱状图+误差线。
执行：映射→绘图→样式→校验（轴/单位/图例/误差线口径）→SVG/PDF/PNG→写 glyph_source_map。
示意输出：每个柱高可回到源字段与行；误差线=SD（图注写明）；SVG 可编辑，PDF 字体嵌入。
```
