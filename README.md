# stats-homework

大连理工大学（DUT）数理统计方法课程作业自动化 Claude Code Skill。

## 功能

自动完成统计学课程作业的完整流程：

1. **读取** 作业题目（作业.md / 题目.md）
2. **编写** 每道题的 R 代码（概念题证明 + 应用题数据分析）
3. **运行** 代码并验证结果正确性
4. **注释** 将输出表格/数值以注释形式写回 R 代码
5. **生成** Markdown 报告（含 LaTeX 公式）
6. **转换** 为 Word 文档（pandoc，公式变为 Word 原生公式）
7. **排版** 学术报告格式（python-docx）

## 安装

### 前置条件

- [R](https://cran.r-project.org/)（安装 ISLR、MASS、class 包）
- [Python](https://www.python.org/)（安装 python-docx：`pip install python-docx`）
- [pandoc](https://pandoc.org/installing.html)
- [Claude Code](https://docs.anthropic.com/en/docs/claude-code)

### 安装 Skill

```bash
git clone https://github.com/lzhpang/stats-homework.git ~/.claude/skills/stats-homework
```

Windows 路径：
```bash
git clone https://github.com/lzhpang/stats-homework.git %USERPROFILE%\.claude\skills\stats-homework
```

## 使用方法

在作业目录下打开 Claude Code，直接说：

```
帮我做第五次作业
```

或者：

```
读取作业.md，编写第10题及以后的应用题R代码，运行验证后生成Word报告
```

Skill 会自动：
- 读取 `作业.md` 中的题目
- 每道应用题编写独立的 R 文件
- 运行代码并验证结果
- 生成带公式的 Word 报告

## 目录结构

```
第N次/
├── 作业.md                   # 题目（你提供）
├── 代码/
│   ├── 第X题_描述性名称.R     # R 代码（含运行结果注释）
│   └── 调整排版.py            # Word 排版脚本
└── 输出/
    ├── 第X题_图片名.png       # 生成的图表
    ├── 报告.md               # Markdown 源文件
    └── 高统第N次作业.docx     # 最终 Word 报告
```

## Word 排版规范

参照大连理工大学统计学课程作业格式：

| 项目 | 设置 |
|------|------|
| 页面 | Letter (21.6×27.9cm) |
| 页边距 | 2.00cm 四边 |
| 正文 | 宋体 10.5pt，行距 1.15 |
| 一级标题 | 黑体 16pt 加粗 |
| 二级标题 | 黑体 13pt 加粗 |
| 三级标题 | 黑体 11.5pt 加粗 |
| 代码块 | Cascadia Code 8.5pt，灰底 + 边框 |
| 表格 | 居中，有边框，表头加粗 |
| 公式 | Word 原生公式（MathML） |

## R 代码规范

- 每道题一个独立 `.R` 文件
- 文件头注释说明题目和方法
- 关键步骤加精简注释
- 图片输出到 `输出/` 目录
- `set.seed()` 保证可复现
- 运行结果以注释形式写回代码对应位置

示例：

```r
# 第10题 Weekly数据集 逻辑斯谛回归
library(ISLR)
set.seed(1)

glm_d <- glm(Direction ~ Lag2, data = Weekly[train, ], family = binomial)
summary(glm_d)
# Coefficients:
#             Estimate Std. Error z value Pr(>|z|)
# (Intercept)  0.20326    0.06428   3.162  0.00157 **
# Lag2         0.05810    0.02870   2.024  0.04298 *

table(pred, actual)
#       actual
# pred   Down Up
#  Down    9  5
#  Up     34 56
# 准确率: 62.5%
```

## 适用范围

- 大连理工大学《数理统计方法》课程
- 使用 ISLR（统计学习导论）教材的作业
- 涵盖：逻辑斯谛回归、LDA/QDA、KNN、线性回归、共线性等

## License

MIT
