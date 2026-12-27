---
name: paper-to-academic-slides
description: 论文转学术 PPT：先提取研究问题/方法/结果/限制形成主线，再设计页级主张、图表引用与讲解顺序，按模板占位符约束生成可编辑演示文件与讲解备注，每页内容回溯到论文图/表/章节，导出渲染保持一致。
---

# 论文转学术 PPT

## 用途与适用条件
把一篇论文或研究材料组织成**主线成立、页序可讲、证据可追溯、可编辑并符合模板**的学术演示（pptx + 导出件）。
**不适用（边界）**：不做论文精读结论生成、科研绘图本身的设计美化、学术写作润色；只对“论文内容如何变成可讲可核验可编辑 PPT”负责。

## 输入契约（运行时固定）
- `/input/case.json`（`case_id`、`output_contract`）、`/input/task.md`；材料为论文 PDF + 模板（master/layout）+ 固定听众/时长/页数约束。
- 组织方修订：concrete editable presentation task——真实 master/layout 可编辑模板、起始 deck、固定 audience/time/slide count、full-source/uncertainty 规则。

## 五条硬规则（违反即失败）
1. **重组叙事，不逐节搬运**：提取问题/方法/结果/限制形成主线，页序服务于主线，而非按摘要/Results 段落顺序粘贴。
2. **每页一个主张 + 证据挂载**：每页主张背后挂论文的某张图/表/段落；图表编号与正文引用对得上；不引用不存在的图、不把示意图当实验数据、不把他人结果当本文结果。
3. **数字/单位/结论不改写**：页面数字、单位、方法名、结论表述与论文一致；不抄错、不按印象取整。
4. **模板约束真实套用**：在模板占位符/字号层级/配色/页脚规则内排布；处理长标题、多图并列、大表格；不覆盖母版。
5. **讲解备注分离 + 导出可编辑**：备注与页面内容不重复，含过渡/强调/被问补充证据；导出 PDF 或换机后字体/图形/符号不崩坏，源文件可逐页编辑。

## 六阶段工作流（按序执行）

### Phase 0：论文主线提取
识别问题、核心做法、关键证据、结论与限制；区分主结论与支撑性细节；形成可讲叙事骨架。

### Phase 1：页结构与信息分层
确定每页主张、要点数量与层级；长段落改写为可讲短语；控制单页信息密度与页数上限。

### Phase 2：图表引用与证据保留
为每页定位论文图/表/公式/数据来源，保留编号、单位、图注、必要条件说明；防止张冠李戴。

### Phase 3：讲解逻辑与备注
生成与页面对应但不重复的备注：过渡、强调点、被问时的补充证据。

### Phase 4：模板约束与版面适配
按 master/layout 占位符、字号层级、配色、页脚规则排布；处理长标题/多图/大表格。

### Phase 5：生成可编辑演示 + 导出渲染
生成可编辑 pptx；导出 PDF/PNG 预览检查字体、图形、项目符号、溢出；记录页级证据映射。

### Phase 6：交付
输出 `/app/output/`：`slides.pptx`（可编辑源文件）、`slides.pdf`（渲染预览）、`slides_preview/`（逐页 PNG 预览）、`slide_source_map.md`（页级证据映射：每页→论文图/表/章节/页码）、`speaker_notes.md`（讲解备注：过渡/强调/被问补充证据，与页面文字不重复）、`result.json`。

## 输出契约（`/app/output/result.json`）
```json
{
  "case_id": "<原样复制自 /input/case.json>",
  "output_contract": {"<逐项原样保留 /input/case.json 的 output_contract 全部字段>"},
  "status": "success|partial|failed",
  "task_type": "paper-to-academic-slides",
  "deliverables": [
    "slides.pptx",
    "slides.pdf",
    "slides_preview/slide_01.png",
    "slide_source_map.md",
    "speaker_notes.md",
    "result.json"
  ],
  "result": {
    "narrative": [{"section": "question|method|result|limitation", "points": [], "source": ""}],
    "slides": [{"no": 0, "claim": "", "evidence": "", "source_loc": "", "notes": "", "layout": ""}],
    "deck": {"pptx": "slides.pptx", "pdf_preview": "slides.pdf", "page_count": 0, "audience": "", "time_min": 0}
  },
  "sources": [{"location": "<论文图/表/章节/页码>", "quote": "", "confidence": "high|medium|low"}],
  "uncertainty": ["<图无法提取/公式为图片/限制未覆盖/需人工确认项>"],
  "change_records": [{"page": 0, "change": "", "reason": ""}],
  "checks": {"narrative_matches_contribution": true, "per_page_claim": true, "figures_cited_correctly": true, "template_applied": true, "export_intact": true}
}
```
- `case_id` 必须原样复制自输入；`output_contract` 字段逐项原样保留；`deliverables` 列出本案例实际产出的文件路径（完整性可被直接核对）。

## 执行优先级与交付清单
1. **先读实际输入（铁律）**：先 `ls /input`、`ls /app`；读 `/input/case.json`（取 case_id、output_contract）、`/input/task.md`；定位并实际读取全部材料文件（论文 PDF、master/layout 模板、起始 deck、字体、听众/时长/页数约束）。不依据文件名标签臆测内容，不依据错误领域标签补造数据。
2. **三案例都要闭环**：预算 64 请求/900s/16384 tokens 内，优先保证每个案例都产出可用的基础交付物（哪怕标 partial/uncertainty），再回头增强单个案例；禁止在一个案例上耗尽预算导致其他案例空白。
3. **真实执行**：论文→真实读入 PDF 并定位图/表/章节/页码；pptx→真实套用 master/layout 生成可编辑源文件；渲染→真实导出 PDF/PNG 并检查字体/溢出/裁切。禁止只给文字建议或示例占位。
4. **每案例交付文件清单**（全部落在 `/app/output`）：① 可编辑 `slides.pptx`（真实套用母版/版式）② 渲染预览 `slides.pdf` + `slides_preview/`（逐页 PNG）③ 页级证据映射 `slide_source_map.md`（每页→论文图/表/章节/页码）④ 讲解备注 `speaker_notes.md`（过渡/强调/被问补充证据，与页面文字不重复）⑤ `result.json`。核心红线：重组叙事不逐节搬运；每页一个主张+证据挂载；图表编号与引用对得上；数字/单位/结论不改写；模板约束真实套用；备注与页面分离；导出不崩版。
5. **交付前自查**：逐项勾选 `resources/execution_checklist.md`；未满足项如实写进 uncertainty/change_records，不静默。

## 异常处理
- 图表无法提取/公式为图片/PDF 加密：标 uncertainty，保留原文引用，不伪造。
- 模板占位符不足/页数超限：压缩要点/合并页并记录。
- 字体缺失/导出崩版：换字体并记录，标 partial 保留现场。

## 最小调用示例（示例，非正式案例结果）
```text
输入：case_id="demo"，材料=论文 PDF + 模板 + 15 分钟 12 页约束，任务=做答辩 PPT。
执行：主线提取→页结构→图表引用→备注→模板排布→pptx+PDF→写 slide_source_map。
示意输出：页序服务主线；每页主张可回到论文图/表；pptx 可编辑，PDF 无字体替换/溢出；备注与页面不重复。
```
