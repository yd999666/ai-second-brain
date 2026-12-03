# 我的第二大脑

这个仓库用来沉淀我与各个 AI Agent 的对话结论。目标是在更换 Agent 之后，依然可以复用已经验证过的知识和决策。

## 目录说明

- `AGENTS.md`：给 AI Agent 的读写规则，任何新 Agent 应先读它。
- `index.md`：主题索引，记录每篇对话的日期、主题与文件位置。
- `conversations/`：按日期和主题保存的对话记录。
- `conversations/_template.md`：新对话的模板。

## 日常使用

1. 与 Agent 完成一次有价值的讨论后，让 Agent 按 `AGENTS.md` 的规则新建对话文件。
2. 检查文件内容，删除敏感信息与无用过程。
3. 执行 `git add`、`git commit`、`git push` 同步到 GitHub。
4. 更换 Agent 时，把本仓库地址交给新 Agent，并要求它先读 `AGENTS.md` 与 `index.md`。

## 注意事项

- 本仓库计划设为私有仓库，但私有不等于可以存放密钥；敏感信息仍会留在提交历史中。
- 单个文件超过 50 MiB 会收到 Git 警告，超过 100 MiB 会被 GitHub 阻止；对话记录以纯文本保存，通常不会触及该限制。
- 本仓库的搭建过程记录见 [第一篇对话](conversations/2026-12-03-github-second-brain.md)。
