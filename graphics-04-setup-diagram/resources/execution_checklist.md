# 执行自查清单（实验装置图与技术路线图）

> 交付前逐项勾选；未满足项如实写进 result.json 的 uncertainty/change_records，不静默。

## 逐项勾选
- [ ] 读输入：已 `ls /input`、`ls /app`；已读 case.json（case_id、output_contract）、task.md 及全部材料文件（装置清单/装配说明/工艺描述/论文方法段/PDF）。
- [ ] 三案例闭环：三个 case_id 均产出基础交付物；未在单个案例耗尽预算导致其他案例空白。
- [ ] 真实执行：绘图/导出命令真实运行，记录命令/退出码/日志（写入 run.log 或 checks）。
- [ ] 主结果文件：figure.svg 已生成，分层、文字可编辑。
- [ ] 渲染预览：figure.png + figure.pdf 已生成；字体嵌入、分辨率、画布尺寸已检查。
- [ ] 实体/关系/来源映射：structure_step_flow.md + source_map.md 已写；每个部件/接口/步骤/箭头可回溯来源。
- [ ] 方向与顺序：箭头方向正确；分流/合流/回流/废料出口无误、无断头箭头；步骤编号与正文逐条对照；技术路线分阶段推进（阶段目标/方法/输入输出/依赖）。
- [ ] result.json 字段齐全：case_id 原样、output_contract 保留、honest status/sources/uncertainty/change_records、deliverables 路径列表。
- [ ] 异常如实记录：参数缺失/歧义/接口冲突/导出失败/字体缺失均写进 uncertainty 或 change_records，未静默。

## 最小可交付结果片段（示例）
```json
{
  "case_id": "demo-0001",
  "output_contract": {"<key>": "<原样>", "...": "..."},
  "status": "partial",
  "task_type": "apparatus-and-technical-route-drawing",
  "deliverables": ["/app/output/figure.svg", "/app/output/figure.png", "/app/output/figure.pdf", "/app/output/structure_step_flow.md", "/app/output/source_map.md"],
  "result": {
    "components": [{"id": "C1", "name": "反应器", "source": "材料第2段"}],
    "steps": [{"no": 1, "name": "加料", "type": "main", "source": "步骤3"}],
    "flows": [{"from": "C1", "to": "C2", "type": "material", "direction": "C1→C2", "source": "工艺段第5行"}],
    "figure": {"source_file": "figure.svg", "exports": ["figure.png", "figure.pdf"], "legend": [{"label": "物料", "style": "实线箭头"}]}
  },
  "sources": [{"location": "材料第2段", "quote": "反应器与冷凝器相连", "confidence": "high"}],
  "uncertainty": ["部件X参数未给出，已标为待确认"],
  "change_records": [{"element": "箭头P1", "before": "A→B", "after": "B→A", "reason": "按原文流向纠正"}],
  "checks": {"components_traced": true, "order_correct": true, "flow_direction_correct": true, "route_phases_clear": true, "editable_and_exported": true}
}
```
> 以上为**示例**骨架，正式案例结果以实际输入为准，不冒充正式答案。
