# stats-homework

A Claude Code skill for automating statistics homework (统计学作业自动化).

## What it does

Automates the full pipeline for statistics course assignments:

1. **Read** assignment markdown (作业.md / 题目.md)
2. **Write** R code for each question (concept proofs + data analysis)
3. **Run** code and capture results
4. **Annotate** output tables/values back into R code as comments
5. **Generate** Markdown report with LaTeX formulas
6. **Convert** to Word via pandoc (native math equations)
7. **Format** with python-docx (Chinese academic style)

## Install

```bash
# Clone to your skills directory
git clone https://github.com/YOUR_USERNAME/stats-homework.git ~/.claude/skills/stats-homework
```

## Usage

Just ask Claude Code:

```
帮我做第五次作业
```

The skill will automatically:
- Read your `作业.md`
- Write separate R files per question
- Run and verify all code
- Generate a formatted Word report

## Requirements

- R with `ISLR`, `MASS`, `class` packages
- Python with `python-docx`
- pandoc

## Output Structure

```
第N次/
├── 代码/
│   ├── 第X题_描述.R        # R code with results in comments
│   └── 调整排版.py          # Formatting script
└── 输出/
    ├── 第X题_图片.png       # Generated plots
    ├── 报告.md              # Markdown source
    └── 高统第N次作业.docx    # Final Word report
```

## Word Formatting

Follows Chinese academic report style:
- Page: Letter (21.6×27.9cm), margins 2.00cm
- Body: 宋体 10.5pt, line spacing 1.15
- Headings: 黑体 bold (16pt/13pt/11.5pt)
- Code blocks: Cascadia Code 8.5pt with gray border + background
- Tables: centered, bordered, bold headers
- Formulas: native Word equations (MathML via pandoc)

## License

MIT
