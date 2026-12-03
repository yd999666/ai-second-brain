---
date: 2026-12-03
agent: WorkBuddy
topic: 搭建 GitHub 第二大脑
tags: [GitHub, 第二大脑, 知识管理, 跨Agent复用]
---

# 搭建 GitHub 第二大脑

## 我的问题

用户希望在 GitHub 上建立一个"第二大脑"，把每次与 AI Agent 沟通的内容上传，从而在更换 Agent 之后仍然可以重复使用已有知识。用户随后要求 Agent 直接执行本地搭建，并由用户逐步确认。

## Agent 回答

### 可验证事实

1. GitHub 免费个人账户提供无限公共仓库与无限私有仓库，私有仓库的功能集受限；免费方案中 GitHub Pages 仅对公共仓库可用（GitHub Docs, "GitHub's Plans"）。
2. 创建仓库可以通过网页界面，也可以通过 GitHub CLI 的 `gh repo create` 命令；`gh repo create my-brain --private --clone` 会创建并克隆一个私有仓库（GitHub, "gh repo create"）。
3. Git 的记录流程为 `git status`、`git add`、`git commit`、`git push`（Chacon and Straub）。
4. 超过 50 MiB 的文件会触发 Git 警告，超过 100 MiB 的文件会被 GitHub 阻止，通过浏览器上传的文件上限为 25 MiB（GitHub Docs, "About Large Files on GitHub"）。
5. GitHub 自 2021 年 8 月 13 日起不再接受账户密码用于 Git 操作，HTTPS 方式需要使用个人访问令牌或 SSH 密钥（GitHub Blog, "Securing Your GitHub Account"）。
6. AGENTS.md 是一种面向 AI 编码代理的开放指引格式，已有多个工具支持（AGENTS.md）。

### 方案建议

- 采用私有仓库，目录划分为 `AGENTS.md`、`README.md`、`index.md` 与 `conversations/`。
- 每篇对话使用统一模板：日期、所用 Agent、主题、标签，正文分为"我的问题""Agent 回答""我采纳的结论"。
- 更换 Agent 时，要求新 Agent 先读取 `AGENTS.md` 与 `index.md`。

## 我采纳的结论

1. 用户确认采用"GitHub 私有仓库 + Markdown 对话文件"的方案。
2. 用户要求 Agent 直接执行本地搭建，用户本人负责确认关键动作。
3. 用户要求回答区分可验证事实与个人推测，并使用 MLA 引用格式。

## 待确认

1. 用户尚未提供 GitHub 用户名与提交邮箱，本地 Git 提交身份尚未配置。
2. GitHub 端私有仓库尚未创建，首次推送尚未执行。
3. 用户尚未确定后续使用的具体 Agent，因此无法确认每个 Agent 是否具备 GitHub 读写能力。
