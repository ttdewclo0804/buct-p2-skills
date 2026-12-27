---
name: apparatus-and-technical-route-drawing
description: 实验装置与技术路线图绘制：从装置清单/装配说明/工艺描述抽取部件、接口、步骤与材料流向，画清主序列/并行/回流/废料出口与箭头方向，技术路线分阶段与里程碑表达推进顺序，交付分层可编辑源文件与合规导出件。
---

# 实验装置图与技术路线图

## 用途与适用条件
把“装置怎么搭、步骤怎么走、物料从哪来到哪去、技术路线分几个阶段”画成可复用的装置图、流程图或技术路线图。
**不适用（边界）**：不做数据分析与数值拟合；不判断实验方案本身是否科学合理；不做论文排版与投稿格式适配。

## 输入契约（运行时固定）
- `/input/case.json`（`case_id`、`output_contract`）、`/input/task.md`；材料为装置清单/装配说明/工艺描述/论文方法段。
- 组织方修订：concrete source-bound drawing workorder（apparatus_and_technical_route）；交付真实可编辑 SVG + PNG/PDF。

## 五条硬规则（违反即失败）
1. **实体可追溯**：部件名称与数量、接口对应来自输入材料，不凭空补部件/管路。
2. **连接与顺序成立**：上下游顺序、接口对应、步骤编号与正文/材料逐条对照；不跳过关键单元、不凭空补齐连接。
3. **材料流向正确**：箭头方向（物料/能量/信息）、分流合流、回流与废料出口方向不反；不出现断头箭头。
4. **技术路线有推进顺序**：阶段与里程碑、阶段目标/方法手段/输入输出/相互依赖表达清楚，而非并列罗列。
5. **可编辑 + 导出规范**：图层/文字/图例/配色可修改；字体嵌入、矢量导出、分辨率与画布尺寸达标。

## 六阶段工作流（按序执行）

### Phase 0：材料解析
读装置清单/装配说明/工艺描述，抽取部件、接口、步骤、流向、阶段与来源位置。

### Phase 1：结构/步骤/流向清单
建立 `structure_list`（部件/接口/来源）、`step_list`（编号/顺序/来源）、`flow_list`（from/to/类型[物料|能量|信息]/方向/来源）。

### Phase 2：布局
装置结构（同类部件区分、接口对齐、局部放大）；步骤顺序（主序列/并行/循环回流/终止条件）；流向（分流合流/回流/废料出口）。

### Phase 3：图例与编号
图例颜色与图形一致；步骤编号与正文可逐条对照。

### Phase 4：绘制可编辑源文件
分层 SVG，图层/文字/图例/配色可修改。

### Phase 5：导出与检查
PDF/SVG/PNG 导出；字体嵌入、矢量、分辨率、画布尺寸检查；预览核对箭头方向/编号/遮挡。

### Phase 6：交付
输出 `/app/output/`：`figure.svg/pdf/png`、`structure_step_flow.md`、`source_map.md`、`result.json`。

## 输出契约（`/app/output/result.json`）
```json
{
  "case_id": "<原样保留>",
  "output_contract": "<原样保留全部字段>",
  "status": "success|partial|failed",
  "task_type": "apparatus-and-technical-route-drawing",
  "deliverables": ["/app/output/figure.svg", "/app/output/figure.png", "/app/output/figure.pdf", "/app/output/structure_step_flow.md", "/app/output/source_map.md"],
  "result": {
    "components": [{"id": "", "name": "", "source": ""}],
    "steps": [{"no": 0, "name": "", "type": "main|parallel|loop|terminate", "source": ""}],
    "flows": [{"from": "", "to": "", "type": "material|energy|information", "direction": "", "source": ""}],
    "figure": {"source_file": "figure.svg", "exports": [], "legend": []}
  },
  "sources": [{"location": "<装置清单/工艺段落位置>", "quote": "", "confidence": "high|medium|low"}],
  "uncertainty": ["<部件参数缺失/工艺歧义/接口冲突/需人工确认项>"],
  "change_records": [{"element": "", "before": "", "after": "", "reason": ""}],
  "checks": {"components_traced": true, "order_correct": true, "flow_direction_correct": true, "route_phases_clear": true, "editable_and_exported": true}
}
```
保留 `output_contract` 全部字段；`deliverables` 列出本案例实际产出的文件路径，供“完整性”直接核对。

## 执行优先级与交付清单
1. **先读实际输入（铁律）**：先 `ls /input`、`ls /app`；读 `/input/case.json`（取 case_id、output_contract）、`/input/task.md`；定位并实际读取全部材料文件（装置清单/装配说明/工艺描述/论文方法段/PDF/模板/草图）。不依据文件名标签臆测内容，不依据错误领域标签补造数据。
2. **三案例都要闭环**：预算 64 请求/900s/16384 tokens 内，优先保证**每个案例都产出可用的基础交付物**（哪怕标 partial/uncertainty），再回头增强单个案例；禁止在一个案例上耗尽预算导致其他案例空白。
3. **真实执行**：真实读入材料抽取部件/接口/步骤/流向；真实运行绘图/导出命令并记录命令/退出码/日志；真实生成可编辑源文件与渲染预览。禁止只给文字建议或示例占位。
4. **每案例交付文件清单**（全部落在 `/app/output`）：
   ① 可编辑源文件 SVG（分层、文字可编辑）
   ② 渲染预览 PNG/PDF
   ③ 实体/关系/来源映射清单（`structure_step_flow.md` + `source_map.md`，可回溯来源）
   ④ result.json（含 deliverables 路径列表）。
   每个部件/接口/步骤/箭头/图元必须能回到来源材料；不编造来源不存在的内容；导出检查字体/分辨率/色彩。
5. **交付前自查**：逐项勾选 `resources/execution_checklist.md`；未满足项如实写进 uncertainty/change_records，不静默。

## 异常处理
- 部件参数缺失/工艺描述歧义/接口冲突：标 uncertainty，不凭空补齐。
- 画布溢出/元素过多：分层/局部放大/缩写并说明。
- 导出失败/字体缺失：标 partial，保留现场。

## 最小调用示例（示例，非正式案例结果）
```text
输入：case_id="demo"，材料=实验装置清单+工艺步骤，任务=画装置与技术路线图。
执行：解析→结构/步骤/流向清单→布局→编号图例→SVG→PDF/PNG 导出→预览自检。
示意输出：部件/管路与清单一致，箭头方向正确，步骤编号与正文对照；SVG 可编辑，PDF 字体嵌入。
```
