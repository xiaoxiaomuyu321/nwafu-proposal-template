# 西北农林科技大学研究生开题报告 LaTeX 模板

这是从完整工程中整理的**可编译模板**：保留封面、排版设置与章节骨架，并加入与具体课题无关的示例文献、示例图片和示例表格，方便使用者照例替换。

## 模板内容约定

- `settings/info.tex`：仅保留空白字段与填写提示；封面中英文题目、姓名、学号、导师、小组成员及日期均需自行填写。
- `nwafuthesis.cls`、`settings/format.tex`、`settings/packages.tex`、`settings/degree.tex`、`settings/standard2024.tex`：封面与正文排版逻辑，原样保留。
- `contents/*.tex`：保留一级（章）与通用二级（节）标题；原报告中具体课题相关的二级标题已统一改为“研究方案一”至“研究方案四”，三级标题统一为“示例三级标题 N”，章节框架保持不变。
- `references.bib`：含 5 条**与任何具体课题无关**的示例文献（Knuth、Lamport、概率论与数理统计、高等数学等），仅用于演示 GB/T 7714—2025 著录与引文写法；正式使用时请删除并替换为自己的文献。
- `figs/example-bar-chart.png`、`figs/example-workflow.png`：与任何具体课题无关的示例图片，用于演示插图与双语图题写法。
- `contents/07-schedule.tex`、`contents/08-budget.tex`：含可直接替换的示例表格。
- `examples/figure-table-snippets.tex.txt`：空白图表骨架，不被 `main.tex` 引用。
- 原报告的正文论证、方法、数据、统计图、参考文献及个人信息均未包含在本模板中。

## 编译

从工程根目录执行：

```bash
xelatex -interaction=nonstopmode -halt-on-error main.tex
biber main
xelatex -interaction=nonstopmode -halt-on-error main.tex
xelatex -interaction=nonstopmode -halt-on-error main.tex
```

也可直接运行 `bash compile.sh`（Windows 下为 `compile.bat`）。使用 XeLaTeX，不要使用 pdfLaTeX。

## 填写位置

- `settings/info.tex`：封面中英文题目、个人信息和日期。
- `settings/degree.tex`：学位层次（`doctor` / `master`）。
- `contents/01-basis.tex`：选题依据；含示例引文与示例图片。
- `contents/02-content.tex`：研究内容及拟解决的关键问题。
- `contents/03-scheme.tex`：研究方案及可行性分析；含示例流程图。
- `contents/04-outcomes.tex` ～ `08-budget.tex`：预期成果、创新、社会效益、工作进度、经费预算；后两章含示例表格。
- `references.bib`：参考文献示例。
- `figs/`：图片文件；`settings/format.tex` 已设置 `\graphicspath{{figs/}}`，正文引用时无需写路径前缀。

## 示例用法速查

- 引文：`\textcite{knuth1997art}`（著者作主语）或 `\parencite{lamport1994latex}`（括号式）。
- 图片：`\includegraphics[width=0.88\textwidth]{example-bar-chart}`，配合 `\ReportBiCaption{中文图题}{English caption}` 与 `\label{}`。
- 表格：`booktabs` 的 `\toprule / \midrule / \bottomrule`，配合 `\ReportBiCaption{}` 与 `\label{}`。
- 交叉引用：如图~\ref{fig:example-bar} 所示、见表~\ref{tab:example-budget}。

模板编译出的 PDF 仅用于检查封面、目录、图表与章节排版，示例内容不代表任何实际研究结论。
