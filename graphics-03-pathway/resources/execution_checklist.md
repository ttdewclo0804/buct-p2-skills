# 执行自查表（生物机制与通路图绘制）

> 交付前逐项勾选；未满足的项如实写进 `result.json` 的 `uncertainty` / `change_records`，不得静默。

## 一、逐项勾选自查表
- [ ] 读输入：`ls /input`、`ls /app`；已读 `/input/case.json`（取 case_id、output_contract）与 `/input/task.md`
- [ ] 已定位并实际读取全部机制文字/论文/数据表/PDF；未按文件名臆测、未按领域标签补造数据
- [ ] 三个案例每个都产出基础交付物，未在一个案例上耗尽预算
- [ ] 真实执行：真实解析材料；真实生成可编辑 SVG + PNG/PDF；未用示例占位冒充正式结果
- [ ] 实体命名消歧：基因/蛋白/复合物/细胞类型/区室不混用；同义名/旧名已归一；实体 ID 与来源已标注
- [ ] 相互作用语义可区分：激活/抑制/磷酸化/泛素化/结合/募集/转运使用不同箭头与端点；未把激活画成抑制
- [ ] 拓扑正确：上下游顺序、受体—膜—胞内—核内层级、跨膜与区室位置、分支与反馈环走向正确；跨膜受体不画在膜内
- [ ] 图例—图面—数据三者一致：颜色/线宽/节点大小/形状与表达量/显著性/置信度/时间点的映射一致
- [ ] 可编辑源文件：`figure.svg` 分层、命名清晰、文字可编辑、字体可替换
- [ ] 渲染预览与导出：`figure.png` ≥300dpi、`figure.pdf` 字体嵌入、图层可用
- [ ] 追溯清单：`entity_list.md`（实体+命名依据+消歧）、`edge_list.md`（from/to/类型/证据强度/来源）已写
- [ ] `result.json` 字段齐全：case_id + output_contract（原样）+ status + deliverables + sources + uncertainty + change_records + checks
- [ ] 异常（方向不明/实体歧义/数据图示矛盾/字体缺失/导出失败/图面过密）已如实记录；未知关系已标“待确认”

## 二、最小可交付结果片段（示例）
> 下方为骨架示例，值为占位，仅用于照抄结构；正式运行须替换为真实路径、真实来源与真实值，不得照搬示例值。

```json
{
  "case_id": "demo",
  "output_contract": { "format": "svg+png+pdf", "target": "figure" },
  "status": "partial",
  "task_type": "biological-mechanism-pathway-drawing",
  "deliverables": ["figure.svg", "figure.png", "figure.pdf", "entity_list.md", "edge_list.md"],
  "result": {
    "entities": [{"id": "e1", "name": "EGFR", "category": "protein", "source": "para3, line2"}],
    "edges": [{"from": "e1", "to": "e2", "type": "phosphorylate", "evidence": "confirmed", "source": "para5"}],
    "figure": {"source_file": "figure.svg", "exports": ["figure.png", "figure.pdf"], "legend": ["激活=箭头实线", "抑制=T形端", "磷酸化=P标注"], "layout_note": "受体-膜-胞内-核内三层"}
  },
  "sources": [{"location": "material.md L12", "quote": "EGFR 磷酸化下游激酶", "confidence": "high"}],
  "uncertainty": ["某边原文只写“调控”未指明方向，标为待确认"],
  "change_records": [{"element": "edge e1->e2", "before": "画成激活", "after": "改为磷酸化箭头", "reason": "原文为磷酸化"}],
  "checks": {"entities_disambiguated": true, "interaction_semantics_distinct": true, "topology_correct": true, "legend_data_consistent": true, "editable_and_traced": true}
}
```
