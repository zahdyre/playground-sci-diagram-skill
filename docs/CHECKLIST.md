# 交付前自查清单（每案例执行）

## A. 内容正确性（最重要）

- [ ] 每个实体名称、数量、数值都能在输入材料中找到原文依据（evidence 逐字）
- [ ] 没有凭空补造的部件、管路、参数；缺料处已标「?」并进 uncertainty
- [ ] 每条连线方向与材料表述一致（物料/能量/信息流向不反）
- [ ] 回流/循环箭头指向编号更小的步骤
- [ ] 步骤编号与正文顺序逐条对应；并行支路关系正确
- [ ] 废料出口、分流/合流与材料一致
- [ ] 编辑类任务：原图元素全部保留，仅做任务要求的改动，edit_log 齐全

## B. 图面规范

- [ ] 图例每种线型/颜色都在图内被使用；图内每种样式都能对上图例
- [ ] 图例颜色、线型与图形实际绘制一致
- [ ] 同类部件用编号/数量区分，不合并成模糊的「泵」
- [ ] 关键参数（温度、时间、浓度、流量等）标注值与材料一致
- [ ] 图题与材料/任务一致

## C. 交付物

- [ ] `diagram.svg`：分层（layer-* 组齐全）、`<metadata>` 含完整 IR、
      可被 Inkscape/浏览器打开、文字为真文字
- [ ] `diagram.png`：≥200 dpi、尺寸合理（A4 约 2480×3508 或按画布比例）、
      中文无方框
- [ ] `diagram.pdf`：矢量、字体嵌入、文件头 %PDF 正常
- [ ] `ir.json` 与 SVG metadata 一致
- [ ] `render_report.json`、`verify_report.json/.md`、`change_log.md` 齐全
- [ ] verify.py 全部 PASS（或失败项已在 result.json 说明）

## D. 溯源与记录

- [ ] 每个实体/关系/步骤都有 source_loc（文件:页码/段落）
- [ ] result.json 六要素 coverage 齐全：scientific_entities /
      spatial_relations / data_encoding / legend_annotations /
      editable_sources / export_files
- [ ] 运行状态诚实：success / partial / failed 与实际情况一致
- [ ] uncertainty 与 limits 完整

## E. 复跑验证

- [ ] 用同一 ir.json 重跑 render.py，输出逐字节一致（SHA-256 相同）
- [ ] 他人可按 USAGE.md 从材料走到导出成图，无需作者手工介入
