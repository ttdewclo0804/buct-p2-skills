# 执行自查清单（论文转学术 PPT）

## 逐项勾选自查表

读输入：
- [ ] `ls /input`、`ls /app`，读 `/input/case.json`（case_id、output_contract）与 `/input/task.md`
- [ ] 定位并实际读取论文 PDF、master/layout 模板、起始 deck、字体、听众/时长/页数约束
- [ ] 未依据文件名标签或领域标签臆测/补造内容

三案例闭环：
- [ ] 每个案例先产出基础交付物，再回头增强单个案例
- [ ] 未在单一案例耗尽预算导致其他案例空白

真实执行：
- [ ] 论文主线来自真实读入的 PDF 图/表/章节/页码，非段落顺序搬运
- [ ] pptx 真实套用 master/layout 生成（可编辑源文件）
- [ ] PDF/PNG 真实导出并检查字体替换/文字溢出/图片裁切

主结果文件（全部落在 /app/output）：
- [ ] slides.pptx（可编辑，套用模板）
- [ ] slides.pdf + slides_preview/（渲染预览）
- [ ] slide_source_map.md（页级证据映射：每页→论文图/表/章节/页码）
- [ ] speaker_notes.md（讲解备注，与页面文字不重复）

内容红线：
- [ ] 重组叙事不逐节搬运；每页一个主张
- [ ] 图表编号与正文引用对得上；不引用不存在的图、不把示意图当实验数据、不把他人的结果当本文结果
- [ ] 数字/单位/结论未改写

result.json 字段齐全：
- [ ] case_id 原样复制自输入；output_contract 逐项原样保留
- [ ] deliverables 列出本案例实际产出文件路径
- [ ] honest status / sources / uncertainty / change_records 齐全

异常如实记录：
- [ ] 图无法提取/公式为图片/PDF 加密/字体缺失/页数超限等写入 uncertainty/change_records，不静默

## 最小可交付结果片段（示例）

```json
{
  "case_id": "ppt-c7b80f0d-case1",
  "output_contract": {"<原样保留输入的全部字段>"},
  "status": "partial",
  "task_type": "paper-to-academic-slides",
  "deliverables": ["slides.pptx", "slides.pdf", "slides_preview/slide_01.png", "slide_source_map.md", "speaker_notes.md", "result.json"],
  "result": {
    "narrative": [{"section": "result", "points": ["主结论一句话"], "source": "Fig.3 / Table1 / p.7"}],
    "slides": [{"no": 4, "claim": "主结论", "evidence": "Fig.3", "source_loc": "第7页 Fig.3", "notes": "过渡+强调", "layout": "content"}],
    "deck": {"pptx": "slides.pptx", "pdf_preview": "slides.pdf", "page_count": 12, "audience": "答辩", "time_min": 15}
  },
  "sources": [{"location": "Fig.3", "quote": "图3显示……", "confidence": "high"}],
  "uncertainty": ["Fig.2 为位图，仅引用原图未重绘"],
  "change_records": [{"page": 4, "change": "拆分为两页", "reason": "单页信息过密"}],
  "checks": {"narrative_matches_contribution": true, "per_page_claim": true, "figures_cited_correctly": true, "template_applied": true, "export_intact": true}
}
```
