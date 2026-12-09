---
name: sci-diagram
description: >-
  Extract entities, relations, steps, material/energy flows and data from
  scientific materials (method text, apparatus lists, process descriptions,
  PDFs, figures, data tables) into a structured JSON intermediate
  representation (IR), then render a layered, editable SVG diagram plus PNG
  and PDF exports, and verify entity traceability, connection direction,
  step ordering, legend mapping, font and export integrity. Use for
  apparatus/setup diagrams, experimental flowcharts, technical-route
  (research workflow) figures, mechanism diagrams, data charts, and
  source-preserving re-draws/edits of existing figures. Use whenever the
  task asks for a scientific figure and requires editable source files plus
  rendered previews, or when an existing figure must be edited without
  losing its original content.
---

# sci-diagram — 科研装置图 / 流程图 / 技术路线图 Skill

本 Skill 把科研材料变成**可追溯、可编辑、可复核**的图稿：先从输入材料中提取
「实体—连接—步骤—流向—数据」的结构化中间表示（IR，JSON），再由确定性脚本
渲染成分层 SVG 源文件并导出 PNG/PDF，最后用独立脚本自检图面正确性。判断图
是否正确不看美观，而看三件事：图上每个实体能否追溯到输入材料；连接方向与
先后顺序是否成立；交付物能否被别人打开、修改并复跑出同一张图。

## 适用条件

- 输入任务要求装置图、流程图、技术路线图、机制图、示意图，或对已有图稿的
  编辑/重绘，并要求交付「可编辑源文件 + 导出件」。
- 输入材料可能是：论文方法段落/正文、装置清单、工艺描述、PDF（含图）、
  数据表（CSV/XLSX/TXT）。**不适用**：纯数据分析与拟合、实验方案合理性评审、
  期刊排版。

## 硬性规则（每一条都必须遵守）

1. **不凭空造内容**。实体名称、数量、数值必须来自输入材料；材料未给出的
   连接、部件、参数一律不得补造。无法确定的内容写入 `uncertainty`，图上用
   「?」或虚线框标出，并在 result.json 中说明。
2. **逐项溯源**。IR 中每个实体、每条连接、每个步骤都要有 `evidence`（材料
   原文片段，逐字引用）和 `source_loc`（文件:页码/章节/行号或表格行列）。
3. **方向与顺序**。箭头方向必须与材料表述的物料/能量/信息流向一致；步骤
   编号必须与正文顺序逐条对应；循环回流画回**编号更小**的步骤。
4. **图例一致**。图例中每种线型/颜色/形状必须在图内被使用，图内每种样式
   必须能对应到图例条目；实体样式与图例必须一致。
5. **源文件优先**。主交付物是分层可编辑的 SVG（含 `<metadata>` 内嵌完整
   IR），随后导出 PNG（≥200 dpi）和 PDF（矢量、字体嵌入）。三者内容一致。
6. **重绘/编辑保留原图内容**。若任务是对既有图稿做修改或重绘，先完整提取
   原图全部实体与连接，只做任务要求的改动，每一项改动记入 `edit_log`
   （改动前/后/理由/依据），任何未要求的内容不得删除。
7. **诚实报告**。运行状态、失败、缺料、不确定、字体/导出告警全部如实写入
   result.json；部分完成就是 `partial`，绝不伪装成 `success`。

## 执行流程（按序执行；预算控制：每案例模型请求 ≤10 次，优先跑脚本）

### 阶段 0 — 读取输入（不用模型，全部用工具/脚本）

- 读 `/input/case.json` 与 `/input/task.md`：确认 `case_id`、任务类型、材料
  文件列表、输出契约（output_contract）字段。
- 读全部材料文件：`.txt/.md/.json/.csv` 直接读；`.pdf` 先用
  `scripts/pdf_extract.py`（内部调用 pdftotext/pdftoppm）提取文本，**只有
  纯扫描件无文本层时**才对页面位图做 OCR；图表类任务必须读实际数据文件，
  不得凭文件名猜内容。
- 若任务是编辑既有图：先用 pdf-render/ocr 工具把原图转成可见位图逐区查看，
  记下原图全部元素（名称、连接、标注、图例），作为重绘基准。

### 阶段 1 — 构建 IR（1 次模型调用产出 JSON；不许省略 evidence）

按 `docs/SCHEMA.md` 的 schema 把材料转成 IR JSON，写到
`/app/work/<case_id>/ir.json`。要点：

- 实体 `label` 用材料原文用词（可缩写但必须在 evidence 中给出原文）；同类
  部件区分（如「1#泵 / 2#泵」）用不同实体 + 数量属性。
- 关系 `kind` ∈ {material_flow, energy_flow, signal_flow, sequence,
  dependency, loop_back, containment}；每条要有方向与依据。
- 步骤按正文顺序编号；并行支路用 `parallel_with` 指同层步骤；循环用
  `loop_to` 指回更小步骤号；终止条件单独标出。
- 图例 `legend` 的键必须与实体/关系样式实际取值一致。
- 图表任务：数值全部来自数据文件，写清来源行列；缺误差棒就不画误差棒。

### 阶段 2 — 渲染（脚本，确定性，可复跑）

```bash
python3 /skills/weekly-skill/scripts/render.py \
  --ir /app/work/<case_id>/ir.json \
  --out-dir /app/output/<case_id>/ \
  --title "<图题>" --font auto
```

脚本自动完成：中文字体发现（fc-list 或常见路径）、布局（装置链/流程主序列+
支路/路线泳道/柱线散点图）、分层 SVG（layer-frame/entities/relations/labels/
legend/annotations）、`<metadata>` 内嵌 IR、PNG(≥200dpi) 与 PDF 导出
（转换链：cairosvg → chromium → inkscape → rsvg-convert → libreoffice →
matplotlib 兜底）。输出 `render_report.json`（文件清单、尺寸、转换器、字体、
告警）。

### 阶段 3 — 自检（脚本，独立于渲染器）

```bash
python3 /skills/weekly-skill/scripts/verify.py \
  --ir /app/work/<case_id>/ir.json \
  --sources <材料目录> --artifacts /app/output/<case_id>/
```

检查项：实体标签逐字/模糊溯源、连接端点存在与方向一致、步骤编号 1..N 顺序、
循环指回更小号、图例双向一致、数据长度一致、SVG 可解析且含分层与 metadata、
PNG 尺寸、PDF 头、导出件齐全。输出 `verify_report.json` 与 `verify_report.md`。

- 任一 FAIL → 修 IR 后重跑阶段 2–3（最多 2 轮修复，每轮把改动记入
  change_log.md：改了什么、为什么、依据）；仍失败 → 按真实状态交付并写明
  限制。
- PASS 才算 PASS，禁止伪造通过记录。

### 阶段 4 — 汇总交付

- 把 `ir.json`、`diagram.svg/png/pdf`、`render_report.json`、
  `verify_report.json/md`、`change_log.md` 放在 `/app/output/<case_id>/`。
- 同时在 `/app/output/` 根下放一份带 `<case_id>_` 前缀的同名副本
  （如 `c1_diagram.svg`、`c1_diagram.png`、`c1_diagram.pdf`），便于评审直接
  找到每个案例的主图。
- 写 `/app/output/result.json`，字段必须包含：
  `case_id`、`status`（success/partial/failed）、`task_summary`、
  `figure_kind`、`outputs`（文件路径清单）、`coverage`（六要素：
  scientific_entities / spatial_relations / data_encoding /
  legend_annotations / editable_sources / export_files，各列文件或说明）、
  `evidence`（实体/关系/步骤→evidence 的对照表路径）、`sources`
  （输入材料清单与版本）、`uncertainty`、`change_records`、
  `verification`（自检结论摘要）、`limits`。
  若 case.json/task.md 的 output_contract 另有字段，必须全部带上。
- 每个案例都要返回 result.json；多案例时根 result.json 含 `cases` 汇总。

## 异常处理速查

| 情况 | 处置 |
|---|---|
| PDF 无文本层 | pdftoppm 转页图 + OCR；OCR 不确定处标 uncertainty |
| 中文字体缺失 | render.py 自动扫描常见字体路径；全部失败时 SVG 仍可交付，PNG/PDF 用兜底渲染并在 result.json 记告警（禁止出现方框而不说明） |
| 无 SVG→PNG/PDF 转换器 | 用 matplotlib 兜底重绘；再失败则只交付 SVG 并记 limits |
| 材料缺部件参数/接口信息 | 不补造；图上标「?」+ uncertainty 条目 |
| 描述歧义（流向/顺序不明确） | 采用最直接读法，写入 uncertainty 与 change_log |
| 数据文件与正文数值冲突 | 以数据文件为准，冲突写入 uncertainty |
| 画布溢出 | render.py 自动增宽/换行；仍溢出则缩小字号（≥7pt）或分栏 |

## 输入 / 输出约定

- 输入：`/input/case.json`（case_id、任务、材料路径、output_contract）。
- 工作区：`/app/work/<case_id>/`（IR、提取笔记、中间件）。
- 输出：`/app/output/` 根（result.json + 前缀副本）与 `/app/output/<case_id>/`
  （完整交付集）。
- 关键脚本（提交包内）：`scripts/render.py`、`scripts/verify.py`、
  `scripts/pdf_extract.py`。在案例容器中脚本位于
  `/skills/weekly-skill/scripts/`。
