---
name: stats-homework
description: Use when the user asks to complete statistics homework (高统作业) in the 高统 folder. Covers R code writing, result capture, and Word report generation with LaTeX formulas.
---

# 统计学作业自动化工作流

## 总体流程

```
读取作业.md → 分析题目 → 编写R代码 → 运行并验证 → 注释结果 → 写Markdown报告 → pandoc转Word → python-docx排版
```

## 第一步：读取与分析

1. 读取作业目录下的 `作业.md` 或 `题目.md`
2. 区分**概念题**（需手写证明/推导）和**应用题**（需R代码）
3. 检查数据文件是否存在（如 Auto.csv、Carseats.csv 等）
4. 检查 ISLR 包是否可用：`rscript -e "library(ISLR)"`

## 第二步：编写R代码

**目录结构：**
```
第N次/
├── 作业.md
├── 代码/
│   ├── 第X题_描述性名称.R
│   └── run_all.R          # 可选，运行所有代码
└── 输出/
    ├── 第X题_图片名.png
    └── 高统第N次作业.docx
```

**代码规范：**
- 每道题一个独立 `.R` 文件
- 文件头注释说明题目和方法
- 代码精简，关键步骤加注释
- 图片输出到 `输出/` 目录，用 `png()` + `dev.off()`
- 设置 `set.seed()` 保证可复现
- 缺失值处理：`na.strings = "?"`

**R代码模板：**
```r
# 第X题 题目描述
# 使用的方法

library(ISLR)
library(MASS)
library(class)
set.seed(1)

OUTPUT_DIR <- "C:/Users/Lenovo/Desktop/高统/第N次/输出"

# (a) 子问题标题
# 代码...

# 【图片】第X题_图片名.png
png(file.path(OUTPUT_DIR, "第X题_图片名.png"), width = 800, height = 700)
plot(...)
dev.off()
```

## 第三步：运行与验证

1. 逐个运行 R 文件：`rscript "代码/第X题_xxx.R" 2>&1`
2. 检查输出是否有错误
3. 确认图片文件已生成
4. 核对关键数值（系数、p值、准确率等）是否合理

## 第四步：注释结果到代码

运行成功后，将输出结果以注释形式写回代码对应位置：

```r
summary(model)
# Coefficients:
#              Estimate Std. Error t value Pr(>|t|)
# (Intercept)  39.9359    0.7175   55.66   <2e-16 ***
# x1           -0.1578    0.0064  -24.49   <2e-16 ***
# Multiple R-squared: 0.6059

table(pred, actual)
#       actual
# pred    0   1
#   0    50   3
#   1    11  54
# 错误率: 11.9%
```

图片标注：
```r
# 【图片】第X题_散点图.png
png(...)
plot(...)
dev.off()
```

## 第五步：写Markdown报告

在 `输出/` 目录创建 `报告.md`，格式要求：

**YAML头：**
```yaml
---
title: "数理统计方法 第N次实验报告"
subtitle: "主题名称"
---
```

**结构：**
```
# 一、概念题
## 第X题 标题
证明/推导内容（用LaTeX公式）

# 二、应用题
## 第X题 标题
### (a) 子问题
R代码块 + 结果表格 + 分析文字 + 图片引用
```

**LaTeX公式：**
- 行内：`$...$`
- 独立行：`$$...$$`
- 示例：`$\hat{\beta}_1 = \frac{\sum(x_i - \bar{x})(y_i - \bar{y})}{\sum(x_i - \bar{x})^2}$`

**表格：**
```markdown
| 列1 | 列2 | 列3 |
|:---:|:---:|:---:|
| 值1 | 值2 | 值3 |
```

**图片引用：**
```markdown
![图：第X题_图片名](第X题_图片名.png){width=80%}
```

**代码块：**
````markdown
```r
code here
```
````

**分页：** 在主要章节之间加 `\newpage`

## 第六步：pandoc转Word

```bash
cd "输出目录"
pandoc 报告.md -o "高统第N次作业.docx" \
  --resource-path="输出目录" \
  --mathml
```

`--mathml` 让LaTeX公式变成Word原生公式。

## 第七步：python-docx排版

参照 `高统第一次作业.docx` 的排版风格：

| 项目 | 设置 |
|------|------|
| 页面 | Letter (21.6×27.9cm) |
| 页边距 | 2.00cm 四边 |
| 正文 | 宋体 10.5pt，行距1.15，段后10pt |
| 一级标题 | 黑体 16pt 加粗 |
| 二级标题 | 黑体 13pt 加粗 |
| 三级标题 | 黑体 11.5pt 加粗 |
| 代码块 | Cascadia Code 8.5pt，灰底+边框 |
| 表格 | 居中，有边框，表头加粗 |
| 封面标题 | 黑体 20pt 加粗，黑色 |

**代码块边框处理（关键）：**
```python
# 只给 Source Code 样式加边框，不给分析文字加
for para in doc.paragraphs:
    if para.style.name == 'Source Code' and para.text.strip():
        add_para_shading(para, 'F5F5F5')  # 灰底
        add_para_border(para, 'BBBBBB')    # 灰边框
        add_para_indent(para, '284', '284')  # 缩进
```

**排版脚本保存位置：** `代码/调整排版.py`（可复用）

## 注意事项

- 不看图片内容，只负责放置（非多模态）
- 数值小数点过多时用科学计数法（如 `4.67e-07`）
- 题目编号必须与作业.md完全一致
- 概念题的LaTeX公式要完整、规范
- 应用题每个子问题都要有R代码、结果、分析
- 代码注释精简但关键步骤不省略
