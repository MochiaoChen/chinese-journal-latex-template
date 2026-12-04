# 中文期刊论文 LaTeX 模板

从 main.tex 编译。本项目的正文是一份十页中文使用手册，可逐章对照源码学习。

[阅读十页使用手册（PDF）](docs/template-guide.pdf)

## 编译

在项目目录运行 `latexmk main.tex`、`tectonic main.tex` 或两遍 `xelatex main.tex`。使用 Overleaf 时，将主文档设为 main.tex，编译器设为 XeLaTeX。输出为 main.pdf。

## 改成自己的论文

1. 在 frontmatter/chinese.tex 填写题名、作者、摘要、关键词和作者简介。
2. 用自己的章节替换 sections/ 中的内容，同步修改 main.tex 的输入顺序。删掉手册专用的章间 clearpage 命令即可自然分页。
3. 在 references/references.tex 填写文献，在 frontmatter/english.tex 填写英文摘要。
4. 若希望调整版式，在 journal-layout.sty 修改。三线表的完整示例在 sections/07-tables.tex。
5. 交稿前按手册第九节检查 PDF。正文脚注每页从 ① 重新开始，题名项目说明单独使用星号。

macOS 可优先使用本机 Word 自带的中文字体与系统简体魏碑。其他环境缺少这些字库时会回退到 Fandol，可能导致换行和分页变化。工程不附带字体文件。

## 许可证

模板源码和使用手册采用 [MIT 许可证](LICENSE)。
