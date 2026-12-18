+++
title = "Hello World：个人 Blog 与 Notes 站点启用"
date = 2026-12-17
description = "基于 Zola 与 tabi 主题搭建的个人博客与知识库起步记录，展示 Front Matter、目录、代码高亮与分区架构。"

[taxonomies]
tags = ["Zola", "建站"]

[extra]
toc = true
+++

欢迎来到我的个人站点。这里使用静态站点生成器 [Zola](https://www.getzola.org/) 与 [tabi](https://github.com/welpo/tabi) 主题搭建，并托管在 GitHub Pages 上。

## 站点分区规划

为了让「按时间流更新的博客」和「按主题沉淀的笔记」互不干扰，全站采用双分区结构：

- **`/blog/` 分区**：按发布日期倒序排列，适合随笔、阶段总结与技术复盘。
- **`/notes/` 分区**：按权重（`weight`）与目录层级组织，适合结构化知识库与专题笔记。

### 目录与锚点链接

本分区开启了 `insert_anchor_links = "left"` 与 `[extra].toc = true`：文章顶部会自动生成可跳转目录，悬停各级标题左侧也会显示锚点图标，便于引用具体小节。

## 代码高亮与配置示例

Zola 0.23 内置 Giallo 语法高亮引擎，配合 `tabi` 主题的一键复制按钮，可以直接优雅展示配置与命令。

### Zola 站点配置片段

```toml,name=zola.toml
base_url = "https://PaperCrane-ovo.github.io"
default_language = "zh-Hans"
theme = "tabi"

[markdown.highlighting]
theme = "catppuccin-frappe"
style = "class"
```

### 本地调试与构建命令

```bash
# 本地实时预览（自动热重载）
zola serve

# 链接检查与正式构建
zola check
zola build
```

### 示例代码块

```rust
fn main() {
    let site = "PaperCrane-ovo";
    println!("Hello from {site}!");
}
```


