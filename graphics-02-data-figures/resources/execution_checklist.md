# 执行自查表（科研数据图表生成与编辑）

> 交付前逐项勾选；未满足的项如实写进 `result.json` 的 `uncertainty` / `change_records`，不得静默。

## 一、逐项勾选自查表
- [ ] 读输入：`ls /input`、`ls /app`；已读 `/input/case.json`（取 case_id、output_contract）与 `/input/task.md`
- [ ] 已定位并实际读取全部数据表/数据字典/模板/草图；未按文件名臆测、未按领域标签补造数据
- [ ] 三个案例每个都产出基础交付物，未在一个案例上耗尽预算
- [ ] 真实执行：数据真实读入；绘图真实生成 SVG + PNG/PDF；未用示例占位冒充正式结果
- [ ] 图元可回源：`glyph_map` 含 glyph/series/field/row_range/agg，柱高/点位置/色阶/扇区角度/误差线长度与源数据一致
- [ ] 轴标签含单位与量级；刻度范围与数据一致；截断基线已标注
- [ ] 图例与系列一一对应；误差线写明 SD/SE/95%CI；显著性标清方法与校正
- [ ] 科学实体名（基因/蛋白/物种/化合物）按来源与规范书写；中文不乱码、不成方框
- [ ] 可编辑源文件：`figure.svg` 分层、文字可编辑、图元可选中
- [ ] 渲染预览与导出：`figure.png` ≥300dpi、`figure.pdf` 字体嵌入、色彩空间达标
- [ ] 数据映射清单：`data_glyph_map.md` 已写图元→字段/行号双向映射
- [ ] `result.json` 字段齐全：case_id + output_contract（原样）+ status + deliverables + sources + uncertainty + change_records + checks
- [ ] 异常（缺列/空值/量级异常/字体缺失/导出失败）已如实记录，未静默补齐或改数

## 二、最小可交付结果片段（示例）
> 下方为骨架示例，值为占位，仅用于照抄结构；正式运行须替换为真实路径、真实来源与真实数值，不得照搬示例值。

```json
{
  "case_id": "demo",
  "output_contract": { "format": "svg+png+pdf", "target": "journal" },
  "status": "partial",
  "task_type": "scientific-data-chart-authoring",
  "deliverables": ["figure.svg", "figure.png", "figure.pdf", "data_glyph_map.md"],
  "result": {
    "data_profile": {"fields": ["group", "mean", "sd"], "units": {"mean": "mg/L"}, "n": 12, "missing_handled": "0 行缺失"},
    "glyph_map": [{"glyph": "bar_groupA", "series": "A", "field": "mean", "row_range": "rows 2-4", "agg": "mean"}],
    "figures": [{"source_file": "figure.svg", "exports": ["figure.png", "figure.pdf"], "axes": "y=mean (mg/L)", "legend": ["A", "B"], "error_bar_type": "SD", "significance": "无"}]
  },
  "sources": [{"location": "data.csv!B2:D5", "quote": "A 2.1 0.3", "confidence": "high"}],
  "uncertainty": ["误差线口径原文未注明，按 SD 处理并已标注"],
  "change_records": [{"element": "图例", "before": "系列名与列名不一致", "after": "按列名对齐", "reason": "图例与系列对应"}],
  "checks": {"glyphs_traced": true, "axes_units_correct": true, "legend_series_aligned": true, "entities_named_correctly": true, "editable_and_exported": true}
}
```
