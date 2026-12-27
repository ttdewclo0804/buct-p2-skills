# 执行自查清单（可编辑科研图形摘要）

> 交付前逐项勾选；未满足项如实写进 result.json 的 uncertainty/change_records，不静默。

## 逐项勾选
- [ ] 读输入：已 `ls /input`、`ls /app`；已读 case.json（case_id、output_contract）、task.md 及全部材料文件（研究描述/实验记录/论文图表/PDF/数据表）。
- [ ] 三案例闭环：三个 case_id 均产出基础交付物；未在单个案例耗尽预算导致其他案例空白。
- [ ] 真实执行：绘图/导出命令真实运行，记录命令/退出码/日志（写入 run.log 或 checks）。
- [ ] 四要素主线：问题—方法—结果—结论四要素齐备，面板—要点映射与阅读顺序（问题→方法→结果→结论）明确。
- [ ] 主结果文件：figure.svg 已生成，分层、文字可编辑。
- [ ] 渲染预览：figure.png + figure.pdf 已生成；字体嵌入、分辨率、画布尺寸已检查。
- [ ] 实体/关系/来源映射：panel_plan.md + source_map.md 已写；每个实体/关系/数值可回溯来源；因果方向未颠倒。
- [ ] 数据编码与图例：颜色/长度/面积/亮度映射与原始数据一一对应；图例、色阶、单位、比例尺、条件标签齐备；色觉友好与灰度可辨。
- [ ] result.json 字段齐全：case_id 原样、output_contract 保留、honest status/sources/uncertainty/change_records、deliverables 路径列表。
- [ ] 异常如实记录：关键数值缺失/实体歧义/文字溢出/画布超限/字体缺失/导出失败均写进 uncertainty 或 change_records，未静默。

## 最小可交付结果片段（示例）
```json
{
  "case_id": "demo-0001",
  "output_contract": {"<key>": "<原样>", "...": "..."},
  "status": "partial",
  "task_type": "editable-graphical-abstract",
  "deliverables": ["/app/output/figure.svg", "/app/output/figure.png", "/app/output/figure.pdf", "/app/output/panel_plan.md", "/app/output/source_map.md"],
  "result": {
    "panel_plan": [{"panel": "结果", "point": "处理组活性升高", "source": "结果段第2行", "on_figure": true}],
    "entities": [{"id": "E1", "name": "目标蛋白", "category": "molecule", "source": "方法段第1行"}],
    "data_encoding": [{"channel": "color", "variable": "活性", "unit": "a.u.", "legend": "低→高 蓝→红", "source": "图2"}],
    "figure": {"source_file": "figure.svg", "exports": ["figure.png", "figure.pdf"], "reading_order": "problem-method-result-conclusion"}
  },
  "sources": [{"location": "结果段第2行", "quote": "处理组活性显著升高", "confidence": "high"}],
  "uncertainty": ["对照组样本量未说明，已标注"],
  "change_records": [{"element": "通路方向P1", "before": "B→A", "after": "A→B", "reason": "按机制描述纠正因果方向"}],
  "checks": {"four_elements_present": true, "entities_relations_correct": true, "encoding_legend_consistent": true, "editable_and_stable": true, "export_compliant": true}
}
```
> 以上为**示例**骨架，正式案例结果以实际输入为准，不冒充正式答案。
