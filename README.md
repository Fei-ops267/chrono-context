# Chrono Context 🧠⏳

> **跨时间上下文追踪系统** — 将 Claude Code 会话历史结构化同步到 Obsidian，每次对话自动记录，下次无缝接续。

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
![Maintained](https://img.shields.io/badge/Maintained%3F-yes-green.svg)

---

## 📸 效果预览

```
┌──────────────────────────────────────────────────────┐
│  Obsidian Vault                                      │
│  ┌──────────────────────────────────────────────────┐ │
│  │ Claude 会话记录/                                  │ │
│  │ ├── 0. 使用指南.md       ← 操作说明              │ │
│  │ ├── 1. 索引.md           ← 所有会话索引          │ │
│  │ ├── 会话/                ← 每次对话的完整记录      │ │
│  │ └── 项目/                ← 长期项目跟踪            │ │
│  └──────────────────────────────────────────────────┘ │
│                                                        │
│  🔗 双向链接 · 📊 图谱视图 · 🔍 全文搜索              │
└──────────────────────────────────────────────────────┘
```

---

## ✨ 特性

| 特性 | 说明 |
|------|------|
| 🧠 **自动存档** | Claude Code 会话结束自动生成结构化 MD 文件 |
| 🔗 **双向链接** | 使用 Obsidian `[[wikilink]]`，点击即跳转关联内容 |
| 📊 **图谱视图** | Obsidian Graph View 查看所有会话/项目的关联关系 |
| 🔍 **全文搜索** | Obsidian 原生搜索，Ctrl+Shift+F 直达历史 |
| 🏷 **标签体系** | YAML frontmatter + 标签，按项目/主题快速分类 |
| 🔄 **无缝接续** | 下次会话读取 MD 文件，接着上次继续讨论 |
| 🚫 **零依赖** | 纯 Markdown 文件，不依赖任何插件或服务 |

---

## 🚀 快速开始

### 1. 克隆本仓库到 Obsidian Vault

```bash
# 进入你的 Obsidian Vault 目录
cd /path/to/your/obsidian/vault

# 克隆
git clone https://github.com/Fei-ops267/chrono-context.git "Claude 会话记录"
```

### 2. 配置 Claude Code 自动写入

在你的 `CLAUDE.md` 或 Claude Code 项目配置中添加：

```markdown
# 会话结束前执行
1. 生成当前会话的结构化记录 → `Claude 会话记录/会话/YYYY-MM-DD HH-mm 主题.md`
2. 更新 `Claude 会话记录/1. 索引.md`
3. 更新相关 `Claude 会话记录/项目/项目名称.md`
```

### 3. 在 Obsidian 中打开

打开 Obsidian，你的 Vault 下会出现 `Claude 会话记录/` 目录，即可浏览所有历史。

### 4. 下次会话

直接对 Claude 说：

> "继续 通知汇总助手 项目"
> "回溯关于 XX 的讨论"
> "看看最近的会话记录"

Claude 会自动读取对应的 MD 文件，无缝接续。

---

## 📂 目录结构

```
Claude 会话记录/                  # 仓库根目录
├── 0. 使用指南.md                # 使用说明
├── 1. 索引.md                    # 所有会话的索引目录
├── 会话/                         # 每次会话的完整记录
│   └── YYYY-MM-DD HH-mm 主题.md  # 单次会话文件
├── 项目/                         # 长期项目跟踪页
│   └── 项目名称.md               # 项目状态跟踪
└── template/                     # 模板文件（供参考）
    ├── 会话模板.md
    └── 项目模板.md
```

### 会话文件结构

每份会话记录包含标准化的 YAML frontmatter：

```yaml
---
date: 2026-07-23 18:30
theme: 搭建跨时间上下文追踪系统
tags: [obsidian, 系统搭建]
---
```

---

## ⚙️ 配置说明

本项目无需任何配置文件，纯 Markdown 即用。建议配合以下 Obsidian 设置获得最佳体验：

- **设置 → 文件与链接 → 自动更新内部链接** → 开启
- **设置 → 核心插件 → 图谱视图** → 开启
- **设置 → 核心插件 → 反向链接** → 开启

---

## 📝 文件规范

| 字段 | 说明 | 示例 |
|------|------|------|
| `date` | 会话日期时间 | `2026-07-23 18:30` |
| `theme` | 会话主题 | `搭建跨时间上下文追踪系统` |
| `tags` | 分类标签 | `[obsidian, 系统搭建]` |
| 正文 | 讨论摘要 + 产出 + 下一步 | 自由 Markdown |

---

## 🤝 参与贡献

欢迎提交 Issue 和 PR！

1. Fork 本仓库
2. 创建特性分支：`git checkout -b feature/amazing-feature`
3. 提交改动：`git commit -m 'Add amazing feature'`
4. 推送分支：`git push origin feature/amazing-feature`
5. 提交 Pull Request

---

## 📄 License

本项目采用 [MIT License](LICENSE) 开源。

---

## 💡 设计思路

### 为什么选 Obsidian？

- **本地优先**：数据完全由你掌控，无需云端依赖
- **纯 Markdown**：未来可迁移，不被任何平台锁定
- **图谱关联**：双向链接让知识自然生长
- **可搜索**：全文搜索 + 标签过滤，快速度

### 为什么需要跨时间上下文？

AI 对话天然是"一次性的"——关掉就没了。这套系统让每次对话的产出沉淀为**可积累的知识**：

- 前后会话建立关联，而非孤立存在
- 项目进度跨时间追踪，不丢失上下文
- 知识在对话间累积、迭代、进化

---

<p align="center">
  Made with ❤️ for a better AI workflow
</p>
