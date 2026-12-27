# 执行自查表（ppt-710fbc72 · 学术 PPT 模板与格式适配）

运行中逐项勾选；未满足的项必须写进 result.json 的 `uncertainty`/`change_records`，不静默。

## 逐项勾选
- [ ] 读输入：已 `ls /input`、`ls /app`；已读 `/input/case.json`（取 `case_id`、`output_contract`）与 `/input/task.md`
- [ ] 读材料：已定位并实际读取源论文 PDF / 图表 / 目标模板 pptx / 起始 deck，未按文件名臆测内容
- [ ] 模板解析：已识别母版、版式、占位符、主题字体/色与继承关系，记录可用版式与缺失项
- [ ] 内容到版式映射：内容写入正确版式，占位符缺失用替代方案并记录
- [ ] 版式约束排布：元素在版心内，文本框溢出/长标题/多图并排/跨页一致已处理，未压字号到不可读
- [ ] 字体与颜色：中英文字体搭配、字号层级、主题色/强调色、对比度已处理，字体缺失回退不导致错乱
- [ ] 图表适配：按容器等比缩放/裁切，坐标轴/图例可读，编号与正文引用统一，矢量位图混排正确处理
- [ ] 批量一致性：整册页脚/页码/标题位置/留白/字号层级统一，非只修封面和前三页
- [ ] 导出校验：已导出 PDF/PNG 并逐页核对与 pptx 一致，字体替换/图片丢失/备注错位都记录
- [ ] 可编辑 pptx：真实继承母版/版式/占位符，可打开可继续编辑
- [ ] 页级证据映射：`slide_source_map.md` 覆盖每页→源论文图/表/章节/页码
- [ ] 讲解备注：`notes_map.md` 与 pptx notes 均存在，每页备注迁移核对完成
- [ ] result.json：`case_id` 原样、`output_contract` 全保留、`deliverables` 列真实文件、`status`/`sources`/`uncertainty`/`change_records` 诚实
- [ ] 三案例闭环：三个案例均产出基础交付物，未在某案例耗尽预算导致其他空白

## 最小可交付结果片段（示例，非正式案例结果）
```json
{
  "case_id": "demo-case-000",
  "status": "partial",
  "task_type": "academic-slide-template-adaptation",
  "output_contract": { "deck": "editable pptx + pdf preview", "template": "master/layout inheritance" },
  "deliverables": ["slides.pptx", "slides.pdf", "template_map.md", "slide_source_map.md", "notes_map.md", "deviation_log.md", "result.json"],
  "result": {
    "template_map": [{"layout": "Title and Content", "placeholder": "正文占位符", "inherited_from": "母版1", "used": true}],
    "layout_rules": {"font_sizes": [28, 20, 16], "spacing": "标题距正文 0.3cm", "page_footer": "页码右下角"},
    "figures": [{"id": "Fig.3", "mode": "scale", "readable": true, "ref": "论文 Results 第3节"}],
    "deck": {"pptx": "slides.pptx", "pdf_preview": "slides.pdf", "pages": 12}
  },
  "sources": [{"location": "论文 Fig.3", "quote": "…", "confidence": "high"}],
  "uncertainty": ["模板缺“图表”版式，以“仅标题”版式替代并记录"],
  "change_records": [{"page": 8, "change": "长标题缩写为两行", "reason": "版心内不压字号"}]
}
```
> 上方片段仅作结构骨架（标注“示例”）；正式三案例必须用真实读入的材料逐页填充，不冒充正式结果。
