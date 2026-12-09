# sci-diagram — 实验装置图与技术路线图 Skill（Playground 挑战作品）

围绕「实验装置与技术路线图」制作的、可被 Agent 调用的科研绘图 Skill：
把论文方法段落、装置清单、工艺描述、数据表等科研材料，转成**可追溯、
可编辑、可复核**的装置图 / 流程图 / 技术路线图 / 数据图。

## 核心思路

材料 → 结构化中间表示（IR，JSON）→ 确定性渲染（分层 SVG + PNG + PDF）
→ 独立自检（verify.py）。图面不是模型直接「画」的，而是从 IR 确定性
生成的，因此：

- 每个实体/连接/步骤都有 evidence（材料原文）与 source_loc，可逐项溯源；
- 箭头方向、步骤编号、图例映射在渲染前即可机械检查；
- 同一 IR 复跑渲染输出逐字节一致（SHA-256 可复核）；
- SVG 为分层可编辑源文件，`<metadata>` 内嵌完整 IR，PNG ≥200 dpi，
  PDF 矢量导出，中文经字体发现自动嵌入。

## 目录

| 路径 | 内容 |
|---|---|
| `SKILL.md` | Skill 本体（用途、调用流程、硬性规则、异常处理） |
| `scripts/render.py` | IR → SVG/PNG/PDF 确定性渲染器（纯标准库；转换链 cairosvg→chromium→inkscape→rsvg→libreoffice→matplotlib 兜底） |
| `scripts/verify.py` | 独立自检：溯源、端点/方向、编号、图例、数据、导出件 |
| `scripts/pdf_extract.py` | PDF 文本/页面位图提取辅助 |
| `docs/SCHEMA.md` | IR JSON 规范 v1.0 |
| `docs/USAGE.md` | 使用与方法说明、适用场景与限制、失败处理 |
| `docs/CHECKLIST.md` | 交付前自查清单 |
| `example/` | 最小调用示例（装置图、流程图含并行支路与循环、数据图；**均为示例，非正式案例答案**） |

## 快速自测（本地复现）

```bash
python3 scripts/render.py --ir example/example_flow_ir.json --out-dir /tmp/out \
  --title "图2 溶剂热合成工艺流程（示例）"
python3 scripts/verify.py --ir example/example_flow_ir.json \
  --sources example --artifacts /tmp/out
# 输出 diagram.svg/png/pdf + render_report.json + verify_report.json/.md，全部 PASS
```

## 版本

1.0.0（2026-12）。Python 3.8+，渲染/自检纯标准库，matplotlib 仅作导出兜底。
