---
name: academic-slide-authoring-editing
description: 学术 PPT 生成与编辑：从论文/结果段落做内容取舍与页序规划生成页面骨架，按指令压缩/扩写/换受众换语言且术语符号与论文一致，图表插入区分可重绘与只能引用原图，多轮迭代保留版本 diff 可回退，母版/字号/配色约束下成稿并校验导出。
---

# 学术 PPT 生成与编辑

## 用途与适用条件
把研究材料生成或编辑成**可打开、可继续编辑、可逐轮迭代**的学术演示稿（pptx + 导出件），支持内容取舍、改写、插图与版本回退。
**不适用（边界）**：不做论文精读与文献综述、数据可视化算法本身、学术写作润色、PPT 软件开发。

## 输入契约（运行时固定）
- `/input/case.json`（`case_id`、`output_contract`）、`/input/task.md`；材料为论文/结果段落/提纲 + 模板 + 编辑指令。
- 组织方修订：concrete editable presentation task——真实 master/layout 模板、起始 deck、固定 audience/time/slide count、full-source/uncertainty 规则。

## 五条硬规则（违反即失败）
1. **内容取舍与页序规划**：明确每页叙事角色；关键结果单独成页、方法压缩、图表先后有序；不整段塞进文本框。
2. **数字/术语/符号与论文一致**：不按印象取整、不编造数字；图注与图上标注对得上。
3. **图表插入区分可重绘/只能引用**：能重绘的还原并标数据来源；只能引用的保留原图与编号；不放置凭空生成的曲线。
4. **版本可比对可回退**：多轮修改记录“改了什么/为什么/改坏如何回退”；改一页不破坏母版与后续页。
5. **模板约束 + 导出不塌**：既定母版/字号层级/配色/页脚规范下成稿；导出后版式不塌、字体不丢、图片不裁。

## 六阶段工作流（按序执行）

### Phase 0：内容取舍与页序
从论文/提纲确定每页叙事角色（背景/问题/方法/结果/讨论/结论），规划页序与页数。

### Phase 1：学术页面生成
生成单页或整稿骨架：每页一个主张、要点层级、图表引用。

### Phase 2：内容编辑
按指令压缩/扩写/换受众（导师/评审/同行）/换语言改写；术语、符号与论文一致。

### Phase 3：图表插入
区分可重绘图（标数据来源）与只能引用原图（保留编号）；图注、单位、引用对齐。

### Phase 4：版本迭代
保存版本 diff（每轮改了什么/为什么）；支持回退到上一版；明确交付版。

### Phase 5：模板约束 + 导出
按母版/字号/配色/页脚成稿；导出 PDF/PNG 校验字体、溢出、裁切。

### Phase 6：交付
输出 `/app/output/`：`slides.pptx`（可编辑源文件）、`slides.pdf`（渲染预览）、`slides_preview/`（逐页 PNG 预览）、`version_log.md`（每轮改动 diff + 回退路径）、`slide_source_map.md`（页级证据映射：每页→论文图/表/段落/页码）、`speaker_notes.md`（讲解备注：与页面文字不重复）、`result.json`。

## 输出契约（`/app/output/result.json`）
```json
{
  "case_id": "<原样复制自 /input/case.json>",
  "output_contract": {"<逐项原样保留 /input/case.json 的 output_contract 全部字段>"},
  "status": "success|partial|failed",
  "task_type": "academic-slide-authoring-editing",
  "deliverables": [
    "slides.pptx",
    "slides.pdf",
    "slides_preview/slide_01.png",
    "version_log.md",
    "slide_source_map.md",
    "speaker_notes.md",
    "result.json"
  ],
  "result": {
    "slide_plan": [{"no": 0, "role": "", "claim": "", "evidence": "", "source_loc": ""}],
    "edits": [{"round": 0, "page": 0, "change": "", "reason": ""}],
    "figures": [{"id": "", "mode": "redrawn|referenced", "source": "", "caption": ""}],
    "deck": {"pptx": "slides.pptx", "pdf_preview": "slides.pdf", "version": ""}
  },
  "sources": [{"location": "<论文图/表/段落>", "quote": "", "confidence": "high|medium|low"}],
  "uncertainty": ["<论文缺图/位图无法取数/术语歧义/需人工确认项>"],
  "change_records": [{"page": 0, "before": "", "after": "", "reason": ""}],
  "checks": {"page_roles_clear": true, "numbers_consistent": true, "figure_mode_correct": true, "versions_recoverable": true, "template_and_export_intact": true}
}
```
- `case_id` 必须原样复制自输入；`output_contract` 字段逐项原样保留；`deliverables` 列出本案例实际产出的文件路径（完整性可被直接核对）。

## 执行优先级与交付清单
1. **先读实际输入（铁律）**：先 `ls /input`、`ls /app`；读 `/input/case.json`（取 case_id、output_contract）、`/input/task.md`；定位并实际读取全部材料文件（论文/结果段落/提纲、master/layout 模板、起始 deck、编辑指令、字体、听众/时长/页数约束）。不依据文件名标签臆测内容，不依据错误领域标签补造数据。
2. **三案例都要闭环**：预算 64 请求/900s/16384 tokens 内，优先保证每个案例都产出可用的基础交付物（哪怕标 partial/uncertainty），再回头增强单个案例；禁止在一个案例上耗尽预算导致其他案例空白。
3. **真实执行**：建页/编辑→真实读写 pptx；插图→真实区分可重绘与只能引用原图；版本→真实保存 diff 与可回退路径；渲染→真实导出 PDF/PNG 并检查字体/溢出/裁切。禁止只给文字建议或示例占位。
4. **每案例交付文件清单**（全部落在 `/app/output`）：① 可编辑 `slides.pptx`（真实套用母版/版式）② 渲染预览 `slides.pdf` + `slides_preview/`（逐页 PNG）③ 页级证据映射 `slide_source_map.md`（每页→论文图/表/段落/页码）④ 讲解备注 `speaker_notes.md`（与页面文字不重复）⑤ `version_log.md`（逐轮 diff + 回退路径）⑥ `result.json`。核心红线：内容取舍与页序正确；数字/术语/符号与论文一致；区分可重绘与只能引用图；版本可比对可回退；模板约束+导出不塌。
5. **交付前自查**：逐项勾选 `resources/execution_checklist.md`；未满足项如实写进 uncertainty/change_records，不静默。

## 异常处理
- 论文缺图/图片为位图无法取数：引用原图并标来源，不编造数据。
- 模板槽位不足/页数超限：压缩要点或合并页并记录。
- 字体缺失/导出失败：换字体并记录，标 partial 保留现场。

## 最小调用示例（示例，非正式案例结果）
```text
输入：case_id="demo"，材料=论文 + 模板 + 指令“面向评审、压缩到 10 页”，任务=生成并编辑 PPT。
执行：页序规划→建页→改写→插图→版本记录→模板成稿→pptx+PDF→写版本日志。
示意输出：每页一个主张；数字术语与论文一致；可重绘/引用图区分；多轮版本可回退；导出不塌版。
```
