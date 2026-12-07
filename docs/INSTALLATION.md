# 安装与验证

## OpenCode

将本仓库 `opencode/skills/` 的内容放到以下任一位置：

1. 当前项目：`<项目目录>/.opencode/skills/`
2. 当前用户全局目录：`~/.config/opencode/skills/`
3. 兼容目录：`<项目目录>/.agents/skills/` 或 `~/.agents/skills/`

本仓库未在 OpenCode 中实测。安装后启动 OpenCode，技能应以目录名和 `SKILL.md` 的 `description` 被发现。请在一个无敏感文件的测试项目中询问：`请使用 business-presentation 技能规划一个 5 页销售汇报`。能看到并加载相应技能，才算安装完成。

若技能没有出现，请依次检查：目录名与 `name` 一致、文件名严格为 `SKILL.md`、YAML 中有 `name` 和 `description`、没有重名技能覆盖、OpenCode 的技能权限未设为 deny。

## Codex / ChatGPT

把文件推送到 GitHub **不会**自动把它安装成 Codex 或 ChatGPT 可调用的技能。当前 Codex 环境已经提供 PPT、Word、PDF、表格等能力；要让这套自定义技能成为该产品的长期可调用能力，需要通过该产品支持的技能/插件安装流程另行安装并验证。

## 卸载

从上述 OpenCode 技能目录移除对应技能文件夹，然后重新启动或刷新会话。不要删除 GitHub 仓库中的审核记录。

