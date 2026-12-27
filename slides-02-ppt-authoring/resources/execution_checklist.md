# 执行自查清单（学术 PPT 生成与编辑）

## 逐项勾选自查表

读输入：
- [ ] `ls /input`、`ls /app`，读 `/input/case.json`（case_id、output_contract）与 `/input/task.md`
- [ ] 定位并实际读取论文/结果段落/提纲、master/layout 模板、起始 deck、编辑指令、字体、听众/时长/页数约束
- [ ] 未依据文件名标签或领域标签臆测/补造内容

三案例闭环：
- [ ] 每个案例先产出基础交付物，再回头增强单个案例
- [ ] 未在单一案例耗尽预算导致其他案例空白

真实执行：
- [ ] 建页/编辑真实读写 pptx，未整段塞段落进文本框
- [ ] 插图真实区分可重绘（标数据来源）与只能引用原图（保留编号）
- [ ] 版本真实保存 diff 与回退路径；改一页不破坏母版与后续页
- [ ] PDF/PNG 真实导出并检查字体替换/文字溢出/图片裁切

主结果文件（全部落在 /app/output）：
- [ ] slides.pptx（可编辑，套用模板）
- [ ] slides.pdf + slides_preview/（渲染预览）
- [ ] slide_source_map.md（页级证据映射：每页→论文图/表/段落/页码）
- [ ] speaker_notes.md（讲解备注，与页面文字不重复）
- [ ] version_log.md（逐轮 diff + 回退路径）

内容红线：
- [ ] 内容取舍与页序正确；每页有叙事角色
- [ ] 数字/术语/符号与论文一致；图注与图上标注对得上
- [ ] 不凭空生成曲线、不按印象取整

result.json 字段齐全：
- [ ] case_id 原样复制自输入；output_contract 逐项原样保留
- [ ] deliverables 列出本案例实际产出文件路径
- [ ] honest status / sources / uncertainty / change_records 齐全

异常如实记录：
- [ ] 论文缺图/位图无法取数/模板槽位不足/字体缺失/页数超限/导出失败等写入 uncertainty/change_records，不静默

## 最小可交付结果片段（示例）

```json
{
  "case_id": "ppt-6ad93034-case1",
  "output_contract": {"<原样保留输入的全部字段>"},
  "status": "partial",
  "task_type": "academic-slide-authoring-editing",
  "deliverables": ["slides.pptx", "slides.pdf", "slides_preview/slide_01.png", "version_log.md", "slide_source_map.md", "speaker_notes.md", "result.json"],
  "result": {
    "slide_plan": [{"no": 3, "role": "result", "claim": "主结果", "evidence": "Fig.2", "source_loc": "第5页 Fig.2"}],
    "edits": [{"round": 1, "page": 3, "change": "面向评审压缩到 2 条要点", "reason": "受众改为评审"}],
    "figures": [{"id": "Fig.2", "mode": "referenced", "source": "论文第5页", "caption": "原图 Fig.2"}],
    "deck": {"pptx": "slides.pptx", "pdf_preview": "slides.pdf", "version": "v2"}
  },
  "sources": [{"location": "Fig.2", "quote": "图2显示……", "confidence": "high"}],
  "uncertainty": ["Fig.3 为位图，仅引用原图未取数"],
  "change_records": [{"page": 3, "before": "5 条要点", "after": "2 条要点", "reason": "面向评审压缩"}],
  "checks": {"page_roles_clear": true, "numbers_consistent": true, "figure_mode_correct": true, "versions_recoverable": true, "template_and_export_intact": true}
}
```
