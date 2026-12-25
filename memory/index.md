# 共享记忆索引

记录日期为 2026-12-25 UTC，维护者为 Codex。

## 当前目标

维护 GitHub 上的个人 AI 记忆库，让不同 Agent 能读取已有对话结论并继续工作。

## 读取顺序

1. [个人背景](../profile.md)
2. [共享记忆项目](projects/shared-ai-memory.md)
3. [初始 Codex 对话摘要](../conversations/2026-12-25-codex-github-memory.md)

维护规则见 [AGENTS.md](../AGENTS.md)。

## 已确认状态

- 仓库为 demon305991286/AI-personal-profile。
- 默认分支为 main。
- 2026-12-25 检查时可见性为公开。
- 当前记忆库提供背景、项目状态和对话摘要。
- 尚未配置其他 Agent 的连接，也未配置自动抓取或后台同步。

## 待办

- 用户确定要连接的其他 Agent。
- 在对应 Agent 中配置 GitHub 权限和读取入口，验证其实际加载记忆。
- 如需要保存更详细个人资料，考虑将仓库改为私有。
- 后续任务产生重要变化时更新项目进度与会话摘要。

## 当前窗口持续维护

- [维护约定](current-window.md)
- [初始归档后的追加日志](../conversations/2026-12-25-codex-window-log.md)
- 用户将维护范围明确为当前 Codex 窗口。按轮保存对话摘要与重要记忆，执行依赖本窗口 Agent 和 GitHub 工具可用。
- 已建立处理消息时写入的约定，后台同步仍未配置。完整逐字导出仍未实现。

## 其他 Agent 接入

接入步骤、可复制提示词、权限和验证方法见 [其他 Agent 接入说明](../docs/agent-onboarding.md)。尚未确认任何其他 Agent 已完成接入。
