# ClaudeVault 🏛️

> **终端 Claude Code 的上下文持久化方案** — 每次会话结束自动存入 Obsidian，下次回来无缝接续。

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![Release](https://img.shields.io/badge/Release-v1.0.0-blue)](https://github.com/Fei-ops267/ClaudeVault/releases/tag/v1.0.0)
![Maintained](https://img.shields.io/badge/Maintained%3F-yes-green.svg)

---

## 🤔 为什么需要 ClaudeVault？

### 痛点
**终端里的 Claude Code 没有记忆。** 每次关掉终端，这次对话的所有上下文就丢了。下次打开又是一个全新的会话，项目讨论过的决策、代码思路、TODO 全部归零。

### 为什么偏偏是终端 Claude Code？
| 对比 | 桌面版 Claude Code | 终端 Claude Code |
|------|:-----------------:|:----------------:|
| 国内直连 | ❌ 封杀，没 VPN 用不了 | ✅ 终端可配国内 API |
| Token 成本 | 💰 官方定价，非常贵 | 💵 国内 API 便宜数倍 |
| 上下文持久化 | ❌ 一样会丢 | ⚠️ **一样会丢（这就是问题）** |

国内开发者选择终端版，是因为**桌面版没 VPN 连不上、Token 太贵**。通过国内 API 代理（如 API2D 等）接入，成本降到几分之一。唯一的代价是——**每次关掉终端，上下文就没了。**

**ClaudeVault 就是为了解决这一个问题而生。**

---

## 🎯 它是怎么工作的

```
┌─────────────┐     自动写入     ┌──────────────────┐
│  终端会话结束  │ ──────────────→ │  Obsidian Vault   │
│  Claude Code  │                │  ClaudeVault/ 目录  │
└─────────────┘                 └──────────────────┘
       │                               │
       │ 下次回来：                        │ 浏览/搜索/图谱
       │ "继续 XX 项目"                   │
       └───────────────────────────────→ │ 读取历史，无缝接续
```

每次你结束对话，Claude 自动把这次聊的内容写成**结构化 Markdown 文件**存到你的 Obsidian 仓库里。下次你一开口说"继续"，它就读出来，好像从未断过。

---

## ✨ 核心特性

| 特性 | 说明 |
|------|------|
| 🧠 **自动存档** | 会话结束自动生成结构化 MD 文件，零操作 |
| 🔗 **双向链接** | `[[项目名]]` 点击即跳转，知识自然串联 |
| 📊 **图谱视图** | Obsidian 图谱：一眼看清所有项目和讨论的关系 |
| 🔍 **全文搜索** | `Ctrl+Shift+F`，任何历史记录直达 |
| 🏷 **标签体系** | 按项目/主题分类，快速筛选 |
| 🔄 **无缝接续** | "继续 XX" → 自动读取历史，接上回讨论 |
| 🚫 **零依赖** | 纯 MD 文件，不需要任何插件或服务 |

---

## 🚀 快速开始

### 1. 克隆到 Obsidian

```bash
# 进入你的 Obsidian 仓库目录
cd /你的Obsidian仓库路径

# 克隆 ClaudeVault
git clone git@github.com:Fei-ops267/ClaudeVault.git "ClaudeVault"
```

### 2. 告诉 Claude 这个规则

在你的项目配置（`CLAUDE.md`）或直接对 Claude 说：

> 每次会话结束前，把本次讨论写入 `ClaudeVault/会话/` 目录下的 MD 文件，更新索引，关联项目。

### 3. 在 Obsidian 中查看

打开 Obsidian，你会看到 `ClaudeVault/` 目录，所有历史都在里面。

### 4. 下次会话

直接对 Claude：

```text
"继续 通知汇总助手"
"回溯关于 XX 的讨论"
"看看最近的会话记录"
```

它会自己读取，接续上回。

---

## 📂 目录结构

```
ClaudeVault/                       # 仓库根目录
├── 0. 使用指南.md                 # 查看完整用法
├── 1. 索引.md                     # 所有会话的目录
├── 会话/                          # 每次对话记录
│   └── YYYY-MM-DD HH-mm 主题.md
├── 项目/                          # 长期项目跟踪
│   └── 项目名称.md
└── template/                      # 模板（供参考）
    ├── 会话模板.md
    └── 项目模板.md
```

---

## 💡 设计哲学

### 为什么选 Obsidian？
- **本地优先**：数据在你手里，不依赖任何云服务
- **纯 Markdown**：永远不会被平台锁定，可迁移
- **图谱**：双向链接让知识自然生长，而非堆砌
- **搜索**：全文搜索 + 标签，快速度

### 和同类项目比有什么不同？
市面上有不少 Claude ↔ Obsidian 的工具，但大多面向"笔记整理"场景。  
**ClaudeVault 只做一件事：让终端 Claude Code 记住上次说了什么。**

没有花哨的插件，没有复杂的配置。一份 Markdown 模板 + 几行规则，搞定。

---

## 🤝 贡献

欢迎提 Issue 和 PR！见 [CONTRIBUTING.md](CONTRIBUTING.md)。

---

## 📄 License

[MIT License](LICENSE)

---

<p align="center">
  解决终端 Claude 没有记忆的问题 · Made with ❤️
</p>
