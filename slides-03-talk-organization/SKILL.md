---
name: academic-talk-organization
description: 按听众与时长组织学术汇报：先明确报告目标（让评委认可创新点/让合作者理解进度风险），识别听众先验知识与质疑，在问题-方法-结果-结论骨架上取舍铺垫，每页唯一主张+证据强度标注，预判问答并准备引用页/备用页，导出可编辑可复核。
---

# 按听众与时长组织学术汇报

## 用途与适用条件
把已有研究材料按**目标、听众、时长、页数**组织成可直接上台的汇报（页级主张 + 证据 + 讲解备注 + 问答准备）。
**不适用（边界）**：不做论文精读、学术写作成稿、科研绘图素材生产；只做从已有材料到可讲页面的组织与交付。

## 输入契约（运行时固定）
- `/input/case.json`（`case_id`、`output_contract`）、`/input/task.md`；材料为研究材料 + 固定 audience/time/slide count 约束。
- 组织方修订：concrete editable presentation task——固定 audience/time/slide count、full-source/uncertainty 规则。

## 五条硬规则（违反即失败）
1. **先定报告目标**：把“这次汇报要达成什么”转成可检查目标，据此定页数、时长与结论强度；不照论文目录逐节搬运。
2. **按听众取舍**：识别听众先验知识、关注点与质疑，决定背景铺垫比例、术语解释范围与证据展示深度。
3. **每页唯一主张 + 证据强度**：每页一句话主张、支撑证据与图形表达；结论强度与证据匹配，不夸大。
4. **证据可回溯源材料**：每个论断能在源材料找到对应位置；引用页、备用页与问答口径一致。
5. **叙事服务于听众与时长**：在“问题—方法—结果—结论”主骨架上安排取舍与铺垫，有起承转合；页数与讲述时长匹配。

## 六阶段工作流（按序执行）

### Phase 0：报告目标
明确汇报目标（如让评委认可方法新颖性、让合作者理解进度风险），确定页数/时长/结论强度。

### Phase 1：听众分析
识别听众先验知识、关注点、可能质疑；确定背景铺垫比例、术语解释范围、证据深度。

### Phase 2：叙事顺序
在问题—方法—结果—结论骨架上安排取舍与铺垫，形成讲述路径。

### Phase 3：重点信息与页级主张
每页唯一主张 + 支撑证据 + 图形表达；长文字压缩成一句可讲结论；标注证据强度。

### Phase 4：问答准备
预判机制/数据/对照/局限的追问；准备可引用页、备用页与口径一致的回答要点。

### Phase 5：生成可编辑演示 + 导出
按模板生成页级内容与备注；导出渲染检查；写页级证据映射。

### Phase 6：交付
输出 `/app/output/`：`slides.pptx`、`slides.pdf`、`talk_plan.md`（目标/听众/叙事/问答）、`slide_source_map.md`、`result.json`。

## 输出契约（`/app/output/result.json`）
```json
{
  "case_id": "<原样保留>",
  "status": "success|partial|failed",
  "task_type": "academic-talk-organization",
  "result": {
    "goal": {"objective": "", "page_count": 0, "time_min": 0, "conclusion_strength": ""},
    "audience": {"prior_knowledge": "", "concerns": [], "background_ratio": ""},
    "slides": [{"no": 0, "claim": "", "evidence": "", "evidence_strength": "strong|moderate|weak", "source_loc": ""}],
    "qa_prep": [{"question": "", "answer_point": "", "ref_page": 0, "backup_page": 0}],
    "deck": {"pptx": "slides.pptx", "pdf_preview": "slides.pdf"}
  },
  "sources": [{"location": "<源材料段落/图表>", "quote": "", "confidence": "high|medium|low"}],
  "uncertainty": ["<证据不足/结论超出材料/需人工确认项>"],
  "change_records": [{"page": 0, "change": "", "reason": ""}],
  "checks": {"goal_defined": true, "audience_adapted": true, "per_page_claim": true, "claims_traced": true, "qa_prepared": true}
}
```
保留 `output_contract` 全部字段。

## 异常处理
- 论文缺图/图表分辨率不足/公式符号丢失：标 uncertainty，引用原文或备用页，不编造。
- 模板与内容冲突/页数超限：取舍并记录。
- 字体缺失/导出失败：换字体并记录，标 partial 保留现场。

## 最小调用示例（示例，非正式案例结果）
```text
输入：case_id="demo"，材料=研究材料 + “15 分钟、面向评审”约束，任务=组织汇报。
执行：定目标→听众分析→叙事顺序→页级主张+证据强度→问答准备→pptx+PDF→写 talk_plan。
示意输出：页数与时长匹配；每页唯一主张可回溯源材料；结论强度与证据一致；问答含引用页与备用页。
```
