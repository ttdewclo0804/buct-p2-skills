# 执行自查表（逐项勾选）· scientific-schematic-drawing

## 一、读输入
- [ ] 已 `ls /input`、`ls /app`，确认来源材料文件真实存在
- [ ] 已读 `/input/case.json`，原样复制 `case_id` 与 `output_contract` 全部字段
- [ ] 已读 `/input/task.md`，明确图型、图面约束与目标导出格式
- [ ] 已实际读取来源文字/数据表/草图/PDF，不依据文件名标签臆测内容

## 二、完成度
- [ ] 3 个案例均产出至少一份基础交付物（不空白）
- [ ] 覆盖实体、关系、图例、标注、单位、子图编号等必要图面元素；未覆盖部分已说明

## 三、真实执行
- [ ] 实体关系先抽取后画图，形成可核对的 `entity_relation_list`
- [ ] 真实生成分层可编辑 SVG（命名图层、文字可编辑、字体可替换）
- [ ] 真实导出渲染预览 PNG/PDF，非位图占位或示例图冒充

## 四、正确性
- [ ] 每个科学实体、关系、方向、层级、数值与单位可回溯来源材料或金标准
- [ ] 关系语义不画反：抑制≠激活、上下游不倒置、包含≠并列
- [ ] 图例项/配色/标记形状与来源数据逐项一致，数目一致
- [ ] 无来源材料中不存在的基因名/浓度/时间点/单位；来源缺失标 uncertainty

## 五、交付物（/app/output）
- [ ] 可编辑源文件 `figure.svg`（分层、文字可编辑）
- [ ] 渲染预览 `figure.png` / `figure.pdf`
- [ ] 实体/关系/数据映射清单（`entity_relation_list.md` + `source_map.md`）
- [ ] `result.json`（字段齐全，见下）

## 六、result.json 字段
- [ ] `case_id` 原样；`output_contract` 全部保留
- [ ] honest `status`/`sources`/`uncertainty`/`change_records`
- [ ] `deliverables` 列出实际产出文件路径（与磁盘一致）

## 七、导出检查与异常记录
- [ ] 字体嵌入、分辨率、线宽、色彩空间已检查并记录
- [ ] 渲染预览已核对遮挡/误连/错误关系
- [ ] 来源缺失/描述矛盾/方向不明/字体缺失/导出失败均有处置说明

---

## 最小可交付结果片段骨架（示例）
以下为示意结构（标注"示例"，非正式案例结果），Agent 可照抄骨架并替换占位符：

```json
{
  "case_id": "<从 /input/case.json 原样复制>",
  "status": "success",
  "task_type": "scientific-schematic-drawing",
  "deliverables": ["figure.svg", "figure.png", "figure.pdf", "entity_relation_list.md", "source_map.md", "result.json"],
  "result": {
    "entities": [{"id": "e1", "name": "基因A", "type": "entity", "source": "材料第2段"}],
    "relations": [{"from": "e1", "to": "e2", "type": "激活", "direction": "e1→e2", "source": "材料第3段"}],
    "figures": [{"source_file": "figure.svg", "exports": ["figure.pdf", "figure.png"], "legend_items": 3, "subpanels": []}]
  },
  "sources": [{"location": "来源文字第2段", "quote": "A 激活 B", "confidence": "high"}],
  "uncertainty": [],
  "change_records": [{"element": "箭头方向", "before": "e2→e1", "after": "e1→e2", "reason": "与来源语义一致"}],
  "checks": {"entities_traced": true, "relations_correct": true, "legend_consistent": true, "editable_source": true, "export_compliant": true}
}
```
