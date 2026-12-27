# 执行自查表（challenge-20870c35 · 按听众与时长组织学术汇报）

运行中逐项勾选；未满足的项必须写进 result.json 的 `uncertainty`/`change_records`，不静默。

## 逐项勾选
- [ ] 读输入：已 `ls /input`、`ls /app`；已读 `/input/case.json`（取 `case_id`、`output_contract`）与 `/input/task.md`
- [ ] 读材料：已定位并实际读取全部论文 PDF / 图 / 表 / 模板 / 起始 deck，未按文件名臆测内容
- [ ] 报告目标：已写出可检查目标，并据此定页数/时长/结论强度
- [ ] 听众分析：已写先验知识/关注点/质疑，背景铺垫比例与术语解释范围明确
- [ ] 叙事顺序：问题-方法-结果-结论主骨架上已安排取舍与铺垫，页数与讲述时长匹配
- [ ] 每页唯一主张：每页一句话主张 + 支撑证据 + 证据强度（strong/moderate/weak）
- [ ] 证据可回溯：每个论断在源材料有对应位置（图/表/章节/页码），数字与引用未改写
- [ ] 问答准备：机制/数据/对照/局限追问均有引用页、备用页与口径一致的要点
- [ ] 可编辑 pptx：已真实套用母版/版式，含讲解备注，可打开可编辑
- [ ] 渲染预览：已导出 PDF/PNG 并抽查与 pptx 一致，字体/图片/备注未丢失
- [ ] 页级证据映射：`slide_source_map.md` 覆盖每页→论文图/表/章节/页码
- [ ] 讲解备注：`talk_plan.md` 与 pptx notes 均存在，与页面结论对应、不重复搬运
- [ ] result.json：`case_id` 原样、`output_contract` 全保留、`deliverables` 列真实文件、`status`/`sources`/`uncertainty`/`change_records` 诚实
- [ ] 三案例闭环：三个案例均产出基础交付物，未在某案例耗尽预算导致其他空白

## 最小可交付结果片段（示例，非正式案例结果）
```json
{
  "case_id": "demo-case-000",
  "status": "partial",
  "task_type": "academic-talk-organization",
  "output_contract": { "deck": "editable pptx + pdf preview", "evidence_map": "per-slide source loc" },
  "deliverables": ["slides.pptx", "slides.pdf", "slide_source_map.md", "talk_plan.md", "result.json"],
  "result": {
    "goal": {"objective": "让评审认可方法新颖性", "page_count": 10, "time_min": 15, "conclusion_strength": "strong"},
    "audience": {"prior_knowledge": "熟悉本领域方法", "concerns": ["创新点是否成立", "对照是否充分"], "background_ratio": "1页背景"},
    "slides": [{"no": 1, "claim": "方法X相较基线Y在指标Z上显著提升", "evidence": "Fig.3 与 Table 2", "evidence_strength": "strong", "source_loc": "论文 Results 第3节 / Fig.3 / Table 2"}],
    "qa_prep": [{"question": "该提升是否受样本量影响", "answer_point": "引用 Table S2 的敏感性分析", "ref_page": 7, "backup_page": 11}],
    "deck": {"pptx": "slides.pptx", "pdf_preview": "slides.pdf"}
  },
  "sources": [{"location": "论文 Results 第3节 Fig.3", "quote": "…", "confidence": "high"}],
  "uncertainty": ["Fig.4 分辨率不足，正文以文字引用替代"],
  "change_records": [{"page": 5, "change": "删除与主张无关的讨论段", "reason": "超出时长预算"}]
}
```
> 上方片段仅作结构骨架（标注“示例”）；正式三案例必须用真实读入的材料逐页填充，不冒充正式结果。
