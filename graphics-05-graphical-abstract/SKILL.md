---
name: editable-graphical-abstract
description: 制作可编辑的科研图形摘要：从研究材料提取问题/方法/核心结果/结论，形成面板-要点映射，实体与空间关系、通路方向、数据编码与图例逐项对应来源，单页按问题→方法→结果→结论布置视觉层级，交付可编辑源文件与合规导出。
---

# 制作可编辑的科研图形摘要（Graphical Abstract）

## 用途与适用条件
在**单页之内**把研究问题、方法路线、核心结果和结论压缩成自洽视觉语言，交付可继续编辑、可回溯来源、可稳定复现的图形摘要。
**不适用（边界）**：不做论文正文写作、统计分析、实验方案设计；不做纯艺术插画。

## 输入契约（运行时固定）
- `/input/case.json`（`case_id`、`output_contract`）、`/input/task.md`；材料为研究描述/实验记录/论文图表。
- 组织方修订：concrete source-bound drawing workorder（graphical_abstract）；交付真实可编辑 SVG + PNG/PDF。

## 五条硬规则（违反即失败）
1. **问题—方法—结果—结论四要素主线**：形成“面板—要点”映射，明确哪些信息上图、哪些进图注；不把正文图表简单缩拼。
2. **实体与空间关系正确**：分子/细胞/组织/材料/器件/样本的层级、位置、相互作用方向与尺度关系不混淆、不颠倒因果。
3. **数据编码与图例一致**：颜色/长度/面积/亮度等视觉通道到核心结果的映射与原始数据一一对应；色觉差异与灰度打印可辨；比例尺/单位/条件标签齐备。
4. **不编造来源中没有的数值/实体/关系**：图中每个实体、关系、数值可回溯来源；找不到对应记录标 uncertainty。
5. **可编辑源文件 + 稳定复现 + 合规导出**：分层、命名清晰、文字可编辑的 SVG；相同输入结构一致；字体嵌入、画布尺寸、印刷要求达标。

## 六阶段工作流（按序执行）

### Phase 0：材料解析
读研究描述/实验记录，定位问题、方法、结果、结论与数值来源。

### Phase 1：面板—要点映射
建立 `panel_plan`：每面板承载的要点、来源位置、是否上图/进图注；确定阅读顺序。

### Phase 2：实体与空间关系
识别实体层级、位置、相互作用方向、尺度关系；避免层级错位与因果颠倒。

### Phase 3：数据编码与图例
核心结果映射到颜色/长度/面积/亮度等通道；图例、色阶、单位与原始数据一一对应；色觉友好与灰度可辨。

### Phase 4：版式与视觉层级
单页内多面板阅读顺序（问题→方法→结果→结论）、留白、字号层级、视觉焦点。

### Phase 5：可编辑源文件 + 导出
分层 SVG（可编辑文字/可替换字体）+ PDF/PNG（字体嵌入、分辨率、画布尺寸）；记录版本。

### Phase 6：交付
输出 `/app/output/`：`figure.svg/pdf/png`、`panel_plan.md`、`source_map.md`、`result.json`。

## 输出契约（`/app/output/result.json`）
```json
{
  "case_id": "<原样保留>",
  "output_contract": "<原样保留全部字段>",
  "status": "success|partial|failed",
  "task_type": "editable-graphical-abstract",
  "deliverables": ["/app/output/figure.svg", "/app/output/figure.png", "/app/output/figure.pdf", "/app/output/panel_plan.md", "/app/output/source_map.md"],
  "result": {
    "panel_plan": [{"panel": "", "point": "", "source": "", "on_figure": true}],
    "entities": [{"id": "", "name": "", "category": "", "source": ""}],
    "data_encoding": [{"channel": "color|length|area|brightness", "variable": "", "unit": "", "legend": "", "source": ""}],
    "figure": {"source_file": "figure.svg", "exports": [], "reading_order": "problem-method-result-conclusion"}
  },
  "sources": [{"location": "<原文段落/表/图>", "quote": "", "confidence": "high|medium|low"}],
  "uncertainty": ["<关键数值缺失/实体歧义/条件未说明/需人工确认项>"],
  "change_records": [{"element": "", "before": "", "after": "", "reason": ""}],
  "checks": {"four_elements_present": true, "entities_relations_correct": true, "encoding_legend_consistent": true, "editable_and_stable": true, "export_compliant": true}
}
```
保留 `output_contract` 全部字段；`deliverables` 列出本案例实际产出的文件路径，供“完整性”直接核对。

## 执行优先级与交付清单
1. **先读实际输入（铁律）**：先 `ls /input`、`ls /app`；读 `/input/case.json`（取 case_id、output_contract）、`/input/task.md`；定位并实际读取全部材料文件（研究描述/实验记录/论文图表/PDF/数据表）。不依据文件名标签臆测内容，不依据错误领域标签补造数据。
2. **三案例都要闭环**：预算 64 请求/900s/16384 tokens 内，优先保证**每个案例都产出可用的基础交付物**（哪怕标 partial/uncertainty），再回头增强单个案例；禁止在一个案例上耗尽预算导致其他案例空白。
3. **真实执行**：真实读入材料抽取实体/关系/数据；真实运行绘图/导出命令并记录命令/退出码/日志；真实生成可编辑源文件与渲染预览。禁止只给文字建议或示例占位。
4. **每案例交付文件清单**（全部落在 `/app/output`）：
   ① 可编辑源文件 SVG（分层、文字可编辑）
   ② 渲染预览 PNG/PDF
   ③ 实体/关系/来源映射清单（`panel_plan.md` + `source_map.md`，可回溯来源）
   ④ result.json（含 deliverables 路径列表）。
   每个实体/箭头/数值/图元必须能回到来源材料；不编造来源不存在的内容；导出检查字体/分辨率/色彩。
5. **交付前自查**：逐项勾选 `resources/execution_checklist.md`；未满足项如实写进 uncertainty/change_records，不静默。

## 异常处理
- 材料缺关键数值/实体歧义：标 uncertainty，不补造数值。
- 文字溢出/字号过小/画布超限：调整层级或分面板，不硬塞。
- 字体缺失/导出失败：换字体并记录，标 partial 保留现场。

## 最小调用示例（示例，非正式案例结果）
```text
输入：case_id="demo"，材料=一段研究描述+结果数据，任务=做单页图形摘要。
执行：解析→面板-要点→实体关系→数据编码图例→版式→SVG→PDF/PNG→自检。
示意输出：问题/方法/结果/结论四要素齐备，编码与数据一致，SVG 可编辑，PDF 字体嵌入。
```
