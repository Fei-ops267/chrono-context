# Contributing to Chrono Context 🧠⏳

首先感谢你愿意为 Chrono Context 添砖加瓦！🎉

以下是一份简单的指南，帮助你快速上手参与贡献。

---

## 🌟 贡献方式

### 🐛 报告 Bug
1. 确认该 Bug 尚未被[报告](https://github.com/Fei-ops267/chrono-context/issues)
2. 创建 Issue 时请包含：
   - 你的 Obsidian 版本
   - 重现步骤
   - 期望行为 vs 实际行为
   - 截图（如适用）

### 💡 功能建议
欢迎提出任何能改进 Chrono Context 的想法！请在 Issue 中描述：
- 你想解决什么问题
- 你设想的解决方案
- 是否有类似项目参考

### 📝 文档改进
文档和代码同样重要。如果你发现错别字、翻译问题或可以改进的地方，直接提 PR！

### 💻 代码贡献

#### 1. Fork 本仓库
```bash
git clone https://github.com/你的用户名/chrono-context.git
cd chrono-context
```

#### 2. 创建特性分支
```bash
git checkout -b feature/你的特性名称
# 或
git checkout -b fix/你要修复的内容
```

#### 3. 提交你的改动
```bash
git add .
git commit -m "简要描述你的改动"
```

提交信息建议使用以下前缀：
| 前缀 | 场景 |
|------|------|
| `feat:` | 新功能 |
| `fix:` | Bug 修复 |
| `docs:` | 文档更新 |
| `style:` | 格式调整（不影响功能） |
| `refactor:` | 重构 |
| `chore:` | 构建/工具链变更 |

#### 4. 推送并创建 Pull Request
```bash
git push origin feature/你的特性名称
```
然后在 GitHub 上创建 Pull Request → **目标分支：master**

---

## ✅ PR 合并标准

- [ ] 描述清晰：说明改动内容和原因
- [ ] 保持简洁：一个 PR 专注解决一个问题
- [ ] 向后兼容：不破坏现有功能
- [ ] 文档同步：如有必要，更新相关文档

---

## 🧪 本地测试

本项目的核心资产是 Markdown 模板，你可以在本地 Obsidian 中直接打开测试：

```bash
# 将模板复制到你的 Obsidian Vault
cp -r template/* /你的ObsidianVault路径/Claude 会话记录/
```

---

## 📋 行为准则

请保持友善和尊重。我们遵循 [Contributor Covenant](https://www.contributor-covenant.org/) 行为准则。

---

## ❓ 有问题？

在 [Discussions](https://github.com/Fei-ops267/chrono-context/discussions) 发起讨论，或直接在 Issue 中提问。

---

再次感谢你的贡献！✨
