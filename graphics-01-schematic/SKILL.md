---
name: scientific-schematic-drawing
description: 科研示意图生成与编辑：先提取实体与关系（含类型、方向、层级）形成可核对清单，再按包含/并列/上下游/因果/时序布局，图例与数据映射逐项一致，交付分层可编辑 SVG 与合规导出件，关键元素可回溯来源。
---

# 科研示意图生成与编辑

## 用途与适用条件
从来源材料（文字描述、数据表、草图）提取实体、关系与图面约束，生成或编辑**科学上成立、可继续编辑**的示意图（实验流程/结构关系/机制链条）。
**不适用（边界）**：不做统计图数值计算与方法选择；不做海报/封面版式、艺术插画与美化；不写论文正文。

## 输入契约（运行时固定）
- `/input/case.json`（`case_id`、`output_contract`）、`/input/task.md`；材料为来源文字/数据表/草图 + 图面约束。
- 组织方修订：concrete source-bound drawing workorder（如 editable_relationship_schematic）；须交付**真实可编辑 SVG + PNG/PDF 预览**，来源保全的编辑。

## 五条硬规则（违反即失败）
1. **实体关系先抽取、后画图**：从材料提取实体（名、属性）与关系（类型、方向、层级），形成可核对的 `entity_relation_list`；不凭空补实体、基因名、浓度、时间点、单位。
2. **关系语义不画反**：抑制≠激活、上下游不倒置、包含≠并列；箭头方向、层级深度、分组边界正确。
3. **图例与数据/材料逐项一致**：图例项、配色、标记形状与来源分类/数值严格对应，数目一致。
4. **不编造来源中不存在的内容**：图上每个科学实体、数值、单位都能回溯到来源材料或金标准；来源缺失标 uncertainty。
5. **可编辑源文件 + 合规导出**：输出分层 SVG（文字可编辑、图层可拆），并导出 PDF/PNG（字体嵌入、分辨率/线宽/色彩空间达标）；改一个标签不需整张重画。

## 六阶段工作流（按序执行）

### Phase 0：材料解析
读来源文字/表/草图，提取实体、关系、数据与图面约束；记录来源位置。

### Phase 1：实体—关系清单
建立 `entity_relation_list`：实体（id/名称/类型/来源）、关系（from/to/类型[包含|并列|上下游|因果|时序|激活|抑制]/方向/来源）。

### Phase 2：布局与层级
按关系语义安排分区/层级/上下游/分组边界；对齐、留白、字号层级、元素避让；避免重叠、溢出、引导线交叉。

### Phase 3：图例与数据映射
图例项/配色/形状与来源数据严格对应；子图编号、单位、标注齐全。

### Phase 4：绘制可编辑源文件
生成分层 SVG（命名图层、可编辑文字、可替换字体）；保证结构关系与清单一致。

### Phase 5：导出与检查
导出 PDF/SVG/PNG；检查字体嵌入、分辨率、线宽、色彩空间；渲染预览核对遮挡/误连/错误关系。

### Phase 6：交付
输出 `/app/output/`：`figure.svg`（源文件）、`figure.pdf/png`（导出件）、`entity_relation_list.md`、`source_map.md`、`result.json`。

## 输出契约（`/app/output/result.json`）
```json
{
  "case_id": "<原样保留>",
  "status": "success|partial|failed",
  "task_type": "scientific-schematic-drawing",
  "deliverables": ["figure.svg", "figure.png", "figure.pdf", "entity_relation_list.md", "source_map.md", "result.json"],
  "result": {
    "entities": [{"id": "", "name": "", "type": "", "source": ""}],
    "relations": [{"from": "", "to": "", "type": "", "direction": "", "source": ""}],
    "figures": [{"source_file": "figure.svg", "exports": ["figure.pdf", "figure.png"], "legend_items": 0, "subpanels": []}]
  },
  "sources": [{"location": "<原文段落/表/草图位置>", "quote": "", "confidence": "high|medium|low"}],
  "uncertainty": ["<来源缺失/描述矛盾/关系方向不明/需人工确认项>"],
  "change_records": [{"element": "", "before": "", "after": "", "reason": ""}],
  "checks": {"entities_traced": true, "relations_correct": true, "legend_consistent": true, "editable_source": true, "export_compliant": true}
}
```
保留 `output_contract` 全部字段；`deliverables` 列出本案例实际产出的文件路径（相对 `/app/output`），须与磁盘文件逐一对应。

## 执行优先级与交付清单
1. **先读实际输入（铁律）**：先 `ls /input`、`ls /app`；读 `/input/case.json`（取 `case_id`、`output_contract`）、`/input/task.md`；定位并实际读取全部材料文件（来源文字/数据表/草图/PDF/图面约束）。不依据文件名标签臆测来源内容，不依据错误领域标签补造数据。
2. **三案例都要闭环**：预算 64 请求/900s/16384 tokens 内，优先保证**每个案例都产出可用的基础交付物**（哪怕标 partial/uncertainty），再回头增强单个案例；禁止在一个案例上耗尽预算导致其他案例空白。
3. **真实执行**：实体关系先抽取后画图，真实生成分层可编辑 SVG 与渲染预览 PNG/PDF；不用位图占位或"示例图"冒充正式交付。
4. **每案例交付文件清单**（全部落在 `/app/output`）：① 可编辑源文件 `figure.svg`（分层、文字可编辑）② 渲染预览 `figure.png`/`figure.pdf` ③ 实体/关系/数据映射清单（`entity_relation_list.md` + `source_map.md`，每个实体/箭头/图元可回溯来源）④ `result.json`。每个实体/箭头/图元必须能回到来源材料；不编造来源不存在的内容；导出检查字体/分辨率/色彩。
5. **交付前自查**：逐项勾选 `resources/execution_checklist.md`；未满足项如实写进 uncertainty/change_records，不静默。

## 异常处理
- 来源缺失/描述矛盾/方向不明：标 uncertainty，不凭空补齐，不反向画箭头。
- 数据与图例不符：修正图例，不改数据。
- 字体缺失/中文乱码：改用系统可用字体并记录；导出失败标 partial 保留现场。

## 最小调用示例（示例，非正式案例结果）
```text
输入：case_id="demo"，材料=一段机制文字 + 数据表，任务=画关系示意图。
执行：解析→实体关系清单→布局→图例→分层 SVG→PDF/PNG 导出→预览自检。
示意输出：figure.svg 分层可编辑，每个箭头方向与清单一致；图例与数据项数一致；PDF 字体嵌入、PNG 300dpi。
```
