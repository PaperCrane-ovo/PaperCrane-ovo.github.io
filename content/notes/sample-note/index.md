+++
title = "示例笔记：资源共置、KaTeX 与内部链接"
date = 2026-12-17
# 权重越小越靠前，便于按知识结构编排笔记顺序
weight = 10
description = "演示 Zola Page Bundle（文件夹资源共置）、KaTeX 数学公式以及内部跨文章链接写法。"

[taxonomies]
tags = ["笔记", "Zola", "KaTeX"]

[extra]
toc = true
katex = true
+++

本篇笔记用于演示在 Zola `notes` 分区中常用的几种写法。

## 文件夹资源共置（Page Bundle）

将笔记写作 `文件夹/index.md` 的形式时，可以把图片、图表或其他附件直接放在同一个文件夹中（例如同目录下的 `architecture.svg`），并在 Markdown 中使用相对路径直接引用，无需把所有图片堆放在全局 `static/` 目录里：

```markdown
![站点结构示意图](architecture.svg)
```

渲染效果如下：

![站点结构示意图](architecture.svg)

## KaTeX 数学公式示例

在 `notes/_index.md` 或单篇笔记的 `[extra]` 中开启 `katex = true` 后，即可直接使用本地托管的 KaTeX 渲染公式。

### 行内公式

欧拉恒等式 $ e^{i\pi} + 1 = 0 $ 将五个最基本的数学常数联系在了一起；也可以使用 `\\(` 与 `\\)` 包裹行内公式，例如正态分布密度函数核心项 \\( e^{-x^2 / 2} \\)。

### 块级公式

高斯积分公式可以写作：

$$
\int_{-\infty}^{+\infty} e^{-x^2}\\,\mathrm{d}x = \sqrt{\pi}
$$

以及线性回归最小二乘法的闭式解：

\\[
\hat{\beta} = (X^\top X)^{-1} X^\top y
\\]

## 内部跨文章链接

Zola 提供了 `@/` 语法来引用站内任意 Markdown 源文件，在执行 `zola check` 与 `zola build` 时会自动校验目标是否存在，避免重构路径后出现死链：

- 返回查看第一篇博客文章：[Hello World：个人 Blog 与 Notes 站点启用](@/blog/hello-world.md)
- 也可以直接锚点跳转到文章中的指定小节：[站点分区规划](@/blog/hello-world.md#zhan-dian-fen-qu-gui-hua)
