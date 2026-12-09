# sci-diagram 使用与方法说明

## 这是什么

一个可被 Agent 调用的科研绘图 Skill：把论文方法段落、装置清单、工艺描述、
数据表等科研材料，转成**可追溯、可编辑、可复核**的装置图/流程图/技术路线
图/数据图。核心思路是「材料 → 结构化 IR → 确定性渲染 → 独立自检」，图面
不是模型「画」出来的，而是从 IR 确定性生成的，因此：

- 图上的每个实体、每条连线、每个编号都能回溯到材料原文（evidence +
  source_loc）；
- 图稿是可编辑的分层 SVG 源文件（含内嵌 IR），同时交付 PNG（≥200 dpi）与
  PDF（矢量、字体嵌入）；
- 交付物可由他人用脚本复跑出同一张图（render.py 纯确定性，无随机）。

## 调用方式

1. 将本目录作为 Skill 安装（平台会安装到 `/skills/weekly-skill/`）。
2. Agent 读取 `/input/case.json` 与材料后，执行 `SKILL.md` 的
   阶段 0–4 流程：
   - 提取材料文本：PDF 用 `scripts/pdf_extract.py`；
   - 构建 IR：按 `docs/SCHEMA.md`，写 `/app/work/<case_id>/ir.json`；
   - 渲染：
     `python3 /skills/weekly-skill/scripts/render.py --ir <ir> --out-dir /app/output/<case_id>/`
   - 自检：
     `python3 /skills/weekly-skill/scripts/verify.py --ir <ir> --sources <材料目录> --artifacts /app/output/<case_id>/`
   - 汇总 `result.json`（字段见 SKILL.md 阶段 4）。

## 输出约定

| 文件 | 说明 |
|---|---|
| `diagram.svg` | 分层可编辑源文件：layer-frame / layer-relations / layer-entities / layer-labels / layer-legend / layer-annotations，`<metadata>` 内嵌完整 IR |
| `diagram.png` | ≥200 dpi 栅格预览（转换链：cairosvg → chromium → inkscape → rsvg-convert → matplotlib） |
| `diagram.pdf` | 矢量导出（同上转换链，另含 libreoffice） |
| `render_report.json` | 渲染记录：文件、尺寸、转换器、字体、告警 |
| `verify_report.json/.md` | 自检结论：溯源、端点、编号、图例、数据、导出件 |
| `ir.json` | 中间表示，与 SVG metadata 一致 |
| `change_log.md` | 修改记录（修了什么、为什么、依据） |

## 关键方法

- **结构化中间表示（IR）**：实体/关系/步骤/流向/数据五要素 + 证据定位，
  是布图、自检与重绘的单一事实源。创新点：图面正确性在渲染前即可机械检查
  （端点存在性、方向、编号、图例双向一致），而不是渲染后靠人看。
- **确定性渲染**：布局算法固定（装置链 Kahn 拓扑序、流程主序列+支路行、
  路线泳道、图表网格），同一 IR 复跑必得同一 SVG。
- **独立自检**：verify.py 与 render.py 相互独立，逐项核对溯源与导出。
- **来源保留式编辑**：对既有图稿先提取全部元素为 IR，仅做任务要求的改动，
  每项改动进 edit_log，未要求内容一律保留。

## 适用场景与限制

适用：实验装置/装配图、工艺步骤流程图（含并行支路与循环回流）、技术路线
（阶段/里程碑）、机制示意图、数据图表、已有图稿的改标注/重绘。

限制：不做数据分析与拟合；不判断实验方案科学性；不负责期刊排版与投稿
格式适配。材料缺失的信息不补造（图上标「?」+ uncertainty）。图面美观度
不是本 Skill 的优化目标，正确性与可复核性才是。

## 失败处理与自查

- 运行失败：按真实状态写 result.json（`failed`/`partial`），写明失败点，
  已产出的中间件照常保留。
- 自检失败：优先修 IR（最多 2 轮），每轮记 change_log；修不动就按真实
  状态交付。
- 自查清单见 `docs/CHECKLIST.md`。

## 版本与依赖

- 需要 Python 3.8+，`render.py`/`verify.py` 纯标准库；
  仅当 SVG 转换器全部缺失时使用 matplotlib 兜底（平台 scientific-python
  预装）。
- 中文字体：运行时自动发现（fc-list / 常见路径）；找不到时 SVG 仍可交付
  并在 render_report 中记录告警。
- 本作品版本：1.0.0（2026-12）。
