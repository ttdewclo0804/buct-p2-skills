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
输出 `/app/output/`：`slides.pptx`、`slides.pdf`、`version_log.md`、`slide_source_map.md`、`result.json`。

## 输出契约（`/app/output/result.json`）
```json
{
  "case_id": "<原样保留>",
  "status": "success|partial|failed",
  "task_type": "academic-slide-authoring-editing",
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
保留 `output_contract` 全部字段。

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
