---
name: biological-mechanism-pathway-drawing
description: 生物机制与通路图绘制：先做实体命名归一（基因/蛋白/复合物/区室不混用）并消歧，把促进/抑制/磷酸化/泛素化/结合/募集/转运映射为可区分箭头与端点样式，按受体-胞内-核内层级与上下游/分支/反馈环布局，图例与数据编码一致，交付可编辑源文件。
---

# 生物机制图与通路图

## 用途与适用条件
从机制文字/材料生成或编辑**可被逐条质疑、语义准确**的生物机制图与通路图，表达实体、相互作用、通路方向与图例编码。
**不适用（边界）**：不做数值统计与显著性结论；不做实验方案设计；不做版式美化。

## 输入契约（运行时固定）
- `/input/case.json`（`case_id`、`output_contract`）、`/input/task.md`；材料为机制描述/论文/数据表。
- 组织方修订：concrete source-bound drawing workorder（biological_mechanism_pathway）；交付真实可编辑 SVG + PNG/PDF。

## 五条硬规则（违反即失败）
1. **实体命名与消歧**：基因与蛋白书写区分、物种前缀、同义名/旧名归一、复合物与家族成员不混、实体 ID 与来源标注；同名异义/异名同义必须消歧。
2. **相互作用语义可区分**：促进/抑制/磷酸化/泛素化/结合/募集/转运 → 不同箭头类型与端点样式；证据强度/不确定性标注；**不把激活画成抑制**。
3. **通路方向与拓扑正确**：上下游顺序、受体—膜—胞内—核内层级、跨膜与区室位置、分支与反馈环走向正确；跨膜受体不画在膜内。
4. **图例与数据编码三者一致**：颜色/线宽/节点大小/形状到表达量/显著性/置信度/时间点的映射，图例、图面、数据严格对应。
5. **可编辑源文件 + 追溯链**：分层 SVG（可改标签重导出）；实体清单、边清单、图例依据、版本可独立复核；不凭空连线。

## 六阶段工作流（按序执行）

### Phase 0：材料解析
读机制文字/论文/数据表，定位实体、相互作用、方向与图面约束的来源位置。

### Phase 1：实体清单与命名归一
建立 `entity_list`（基因/蛋白/复合物/细胞类型/区室，含命名依据与 ID）；消歧。

### Phase 2：相互作用与边清单
建立 `edge_list`（from/to/类型[激活|抑制|结合|磷酸化|泛素化|募集|转运]/证据强度/来源）；未知关系明确标记。

### Phase 3：拓扑布局
受体—胞内—核内层级、上下游顺序、分支与反馈环走向；区室与跨膜位置正确。

### Phase 4：图例与数据编码
颜色/线宽/大小/形状映射表达量/显著性/置信度/时间点；图例、图面、数据一致。

### Phase 5：绘制可编辑源文件
分层 SVG，命名清晰、字体可替换、箭头语义可区分。

### Phase 6：导出与交付
PDF/PNG 导出（分辨率/字体/图层可用）；输出 `entity_list.md`、`edge_list.md`、`figure.svg/pdf/png`、`result.json`。

## 输出契约（`/app/output/result.json`）
```json
{
  "case_id": "<原样复制自 /input/case.json>",
  "output_contract": { "<原样保留 /input/case.json 中 output_contract 的全部字段与值>": "" },
  "status": "success|partial|failed",
  "task_type": "biological-mechanism-pathway-drawing",
  "deliverables": ["figure.svg", "figure.png", "figure.pdf", "entity_list.md", "edge_list.md"],
  "result": {
    "entities": [{"id": "", "name": "", "category": "gene|protein|complex|cell_type|compartment", "source": ""}],
    "edges": [{"from": "", "to": "", "type": "activate|inhibit|bind|phosphorylate|ubiquitinate|recruit|transport", "evidence": "confirmed|uncertain", "source": ""}],
    "figure": {"source_file": "figure.svg", "exports": [], "legend": [], "layout_note": ""}
  },
  "sources": [{"location": "<原文段落/表/图>", "quote": "", "confidence": "high|medium|low"}],
  "uncertainty": ["<关系方向不明/实体歧义/证据不足的连接/需人工确认项>"],
  "change_records": [{"element": "", "before": "", "after": "", "reason": ""}],
  "checks": {"entities_disambiguated": true, "interaction_semantics_distinct": true, "topology_correct": true, "legend_data_consistent": true, "editable_and_traced": true}
}
```
`case_id` 与 `output_contract` 必须原样复制自输入，`output_contract` 全部字段逐条保留；`deliverables` 列出本案例实际产出的文件路径（相对 `/app/output`）；`status` 只填 `success|partial|failed`，如实反映完成度；`sources`/`uncertainty`/`change_records` 诚实记录，不静默。

## 执行优先级与交付清单
1. **先读实际输入（铁律）**：先 `ls /input`、`ls /app`；读 `/input/case.json`（取 case_id、output_contract）、`/input/task.md`；定位并实际读取全部材料文件（机制文字/论文/数据表/PDF/模板/草图）。不依据文件名标签臆测内容，不依据错误领域标签补造数据。
2. **三案例都要闭环**：预算 64 请求/900s/16384 tokens 内，优先保证**每个案例都产出可用的基础交付物**（哪怕标 partial/uncertainty），再回头增强单个案例；禁止在一个案例上耗尽预算导致其他案例空白。
3. **真实执行**：材料→真实解析实体与关系；绘图→真实生成可编辑 SVG 源文件与 PNG/PDF 渲染预览；记录脚本/命令/退出码/日志。禁止只给文字建议或示例占位。
4. **每案例交付文件清单**（全部落在 `/app/output`）：① 可编辑源文件 `figure.svg`（分层、命名清晰、文字可编辑、箭头语义可区分）② 渲染预览与导出件 `figure.png`（≥300dpi）、`figure.pdf`（字体嵌入）③ 实体/关系/数据映射清单 `entity_list.md` + `edge_list.md`（含命名依据、消歧、证据强度，可回溯来源）④ `result.json`（case_id + output_contract + deliverables + honest status/sources/uncertainty/change_records）。
5. **交付前自查**：逐项勾选 `resources/execution_checklist.md`；未满足项如实写进 `uncertainty`/`change_records`，不静默。

## 异常处理
- 输入缺方向信息/实体名称歧义：标 uncertainty 或“待确认”，不硬画。
- 数据与图示矛盾：修正图不改数据，记录。
- 图面元素过多不可读：分层/分面/省略并说明。
- 预算不足：按 Phase 顺序先交付基础图稿（实体清单 + 边清单 + SVG + 渲染 + result.json），再增量补图例/拓扑细化；已交付边界写进 change_records。

## 最小调用示例（示例，非正式案例结果）
```text
输入：case_id="demo"，材料=一段信号通路文字，任务=画机制图。
执行：解析→实体消歧→边清单（激活/抑制/磷酸化区分）→拓扑（膜/胞内/核）→图例→SVG→PDF/PNG。
示意输出：每条箭头类型与文字语义一致；跨膜受体位于膜上；图例与数据编码一致；SVG 可改标签重导出。
```
