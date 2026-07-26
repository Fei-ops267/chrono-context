# ClaudeChronicle 🏛️

> **终端 Claude Code 的上下文编年史** — 会话自动归档 + 日记模块 + CLAUDE.md 自动加载。  
> 每次对话结束自动存入 Obsidian，下次打开终端无缝接续。  
> *曾用名 ClaudeVault（避免 Obsidian 社区插件重名）*

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
![Maintained](https://img.shields.io/badge/Maintained%3F-yes-green.svg)

---

## 🤔 为什么需要 ClaudeChronicle？

### 痛点
**终端里的 Claude Code 没有记忆。** 每次关掉终端，对话的所有上下文就丢了。下次打开又是一个全新的会话，项目讨论过的决策、代码思路、TODO 全部归零。

### 为什么偏偏是终端 Claude Code？
| 对比 | 桌面版 | 终端版 |
|------|:------:|:------:|
| 国内直连 | ❌ 封杀 | ✅ 可配国内 API |
| Token 成本 | 💰 官方定价 | 💵 国内 API 便宜数倍 |
| 上下文持久化 | ❌ 会丢 | ⚠️ **一样会丢** |

**ClaudeChronicle 就是为了解决这一个问题而生。**

---

## 🎯 它是怎么工作的

```
┌─────────────┐     自动写入     ┌──────────────────────┐
│  终端会话结束  │ ──────────────→ │  Obsidian Vault      │
│  Claude Code  │                 │  ClaudeChronicle/     │
└─────────────┘                  └──────────────────────┘
       │                                │
       │ CLAUDE.md 自动加载               │ 浏览/搜索/日记
       │ 下次打开终端即恢复上下文          │
       └────────────────────────────────→│ 自动接续 ✨
```

### v2 升级亮点
| 特性 | 说明 |
|------|------|
| 🧠 **自动存档** | 会话结束自动生成结构化 MD，零操作 |
| 📓 **日记模块** | 说「记一下」→ 记录你的所思所想，与会话分开 |
| 🔄 **CLAUDE.md 自动加载** | 每次打开终端 Claude，自动读取最近的上下文 |
| 🔗 **双向链接** | `[[项目名]]` 点击即跳转，知识自然串联 |
| 📊 **图谱视图** | Obsidian 图谱：一眼看清所有关系 |
| 🔍 **全文搜索** | `Ctrl+Shift+F`，任何历史直达 |
| 🏷 **标签体系** | 按项目/主题分类，快速筛选 |

---

## 🚀 快速开始

### 1. 克隆到 Obsidian

```bash
# 进入你的 Obsidian 仓库
cd /你的Obsidian仓库路径

# 克隆 ClaudeChronicle
git clone git@github.com:Fei-ops267/ClaudeChronicle.git "ClaudeChronicle"
```

### 2. 配置 CLAUDE.md（自动加载）

在 `C:\Users\<你的用户名>\CLAUDE.md`（或项目根目录的 CLAUDE.md）添加：

```
每次对话开始时：
1. 读取 ClaudeChronicle 的最新索引和会话
2. 自动接续上次的进度
3. 会话结束时写入新记录
```

> 详细指令见仓库内的 `CLAUDE.md` 模板

### 3. 在 Obsidian 中查看

打开 Obsidian，`ClaudeChronicle/` 目录下所有历史都在里面。

### 4. 下次会话

ClaudeChronicle 的 CLAUDE.md 会自动加载上下文，你也可以手动说：

```text
"继续 XX 项目"    → 自动读取历史接续
"记一下，……"       → 写入日记
"看看最近的日记"   → 回顾所思所想
"看看索引"         → 浏览所有记录
```

---

## 📂 目录结构

```
ClaudeChronicle/
├── 0. 使用指南.md          ← 完整使用说明
├── 1. 索引.md              ← 所有内容的统一索引
├── 会话/                   ← 每次对话的完整记录（自动写）
├── 项目/                   ← 长期项目跟踪（自动更新）
├── 日记/                   ← 你的所思所想（手动触发）
│   ├── 索引.md
│   └── 模板.md
```

---

## 📓 日记 vs 会话

| 维度 | 会话 (`会话/`) | 日记 (`日记/`) |
|------|:-------------:|:--------------:|
| 触发方式 | 自动，每次结束写 | 手动，你说才写 |
| 记录内容 | 做了什么、代码、需求 | 想了什么、感悟、决策 |
| 记录频率 | 每次对话一次 | 你要求时才写 |
| 阅读方式 | 回溯项目进度 | 回顾心路历程 |

---

## 💡 设计哲学

### 为什么选 Obsidian？
- **本地优先**：数据在你手里，不依赖任何云服务
- **纯 Markdown**：永远不会被平台锁定，可迁移
- **图谱**：双向链接让知识自然生长
- **搜索**：全文搜索 + 标签，快速度

### 和同类项目比有什么不同？
市面上有不少 Claude ↔ Obsidian 的工具。  
**ClaudeChronicle 只做一件事：让终端 Claude Code 记住上次说了什么，同时记录你当时想了什么。**

没有花哨的插件，没有复杂的配置。一份 Markdown 模板 + CLAUDE.md 自动加载，搞定。

---

## 🤝 贡献

欢迎提 Issue 和 PR！见 [CONTRIBUTING.md](CONTRIBUTING.md)。

---

## 📄 License

[MIT License](LICENSE)

---

<p align="center">
  让终端 Claude 拥有编年史级的记忆 · Made with ❤️
</p>
