---
name: academic-slide-template-adaptation
description: 学术 PPT 模板与格式适配：识别模板母版/版式/占位符继承关系并真实套用，在固定版心内排布处理溢出/长标题/多图/跨页一致，处理中英文字体搭配与字号层级、主题色与对比度，图表等比缩放统一编号，整册批量一致性校验与导出渲染一致。
---

# 学术 PPT 模板与格式适配

## 用途与适用条件
把源论文/图表真正套进指定模板，交付可打开、可继续编辑的 pptx 及与之一致的导出件，保证母版继承、版式约束、字体颜色、图表适配与整册一致。
**不适用（边界）**：不做论文精读、数据可视化算法、学术写作润色；不做 PPT 软件本身开发。

## 输入契约（运行时固定）
- `/input/case.json`（`case_id`、`output_contract`）、`/input/task.md`；材料为源论文/图表 + 目标模板（master/layout）。
- 组织方修订：concrete editable presentation task——真实 master/layout 模板、起始 deck、固定 audience/time/slide count。

## 五条硬规则（违反即失败）
1. **模板真实套用**：识别母版、版式与占位符继承关系，内容写入正确版式，保留主题字体与主题色；占位符缺失时用明确替代方案；**不只是换封面配色**。
2. **版式约束内排布**：固定版心内元素定位对齐；文本框溢出、标题过长、多图并排、跨页一致；不靠把字号压到不可读硬塞。
3. **字体与颜色规范**：中英文字体搭配、字号层级、主题色与强调色、对比度与印刷可读性；字体缺失回退不导致版式错乱。
4. **图表适配**：按容器等比缩放或裁切，保留坐标轴/图例可读性；统一图表编号与正文引用；矢量图与位图混排正确处理。
5. **批量一致 + 导出一致**：整册统一页脚/页码/标题位置/留白/字号层级；pptx 与导出 PDF/PNG 一致，字体替换/图片丢失/备注错位都记录。

## 六阶段工作流（按序执行）

### Phase 0：模板解析
识别母版、版式、占位符、主题字体/色；记录继承关系；列出可用版式与缺失项。

### Phase 1：内容到版式映射
源论文/图表内容写入正确版式；占位符缺失时用替代方案并记录。

### Phase 2：版式约束排布
固定版心内定位/对齐；处理溢出、长标题、多图并排、跨页一致；形成字号与间距阶梯。

### Phase 3：字体与颜色
中英文字体搭配、字号层级、主题色/强调色、对比度；处理字体缺失回退。

### Phase 4：图表适配
等比缩放/裁切、坐标轴与图例可读、编号与引用统一、矢量位图混排。

### Phase 5：批量一致性 + 导出校验
整册统一应用规则；导出 PDF/PNG，逐页核对与 pptx 一致（字体/图片/备注）。

### Phase 6：交付
输出 `/app/output/`：`slides.pptx`、`slides.pdf`、`template_map.md`（版式/占位符/继承）、`deviation_log.md`（逐页偏差）、`result.json`。

## 输出契约（`/app/output/result.json`）
```json
{
  "case_id": "<原样保留>",
  "status": "success|partial|failed",
  "task_type": "academic-slide-template-adaptation",
  "result": {
    "template_map": [{"layout": "", "placeholder": "", "inherited_from": "", "used": true}],
    "layout_rules": {"font_sizes": [], "spacing": "", "page_footer": ""},
    "figures": [{"id": "", "mode": "scale|crop", "readable": true, "ref": ""}],
    "deck": {"pptx": "slides.pptx", "pdf_preview": "slides.pdf", "pages": 0}
  },
  "sources": [{"location": "<源论文图/表/段落>", "quote": "", "confidence": "high|medium|low"}],
  "uncertainty": ["<模板缺版式/占位符缺失/字体缺失/需人工确认项>"],
  "change_records": [{"page": 0, "change": "", "reason": ""}],
  "checks": {"template_inherited": true, "layout_within_margins": true, "fonts_colors_ok": true, "figures_adapted": true, "batch_consistent_and_export_intact": true}
}
```
保留 `output_contract` 全部字段。

## 异常处理
- 模板缺版式/占位符缺失：用替代版式并记录，不覆盖母版。
- 文本框溢出/标题过长：缩写或调整层级，不压字号到不可读。
- 字体缺失/图表源失效/导出失败：换字体或引用原图并记录，标 partial 保留现场。

## 最小调用示例（示例，非正式案例结果）
```text
输入：case_id="demo"，材料=源论文+目标模板，任务=套模板并适配格式。
执行：模板解析→内容映射→版式排布→字体颜色→图表适配→批量一致+导出校验→写 template_map。
示意输出：母版/版式/占位符真实继承；整册页脚页码字号一致；图表等比不拉伸；pptx 与 PDF 逐页一致。
```
