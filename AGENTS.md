# Codex 项目指引

开始任务时阅读仓库根目录的 `CLAUDE.md`，遵循其中的项目结构、命令、分工和精简汇报规则。Claude 专用的 `/cost`、`/context` 和会话切换操作不适用于 Codex。

## 子代理

在计划模式下，主代理委派 `explore-agent` 调研，待用户确认方案后实施，再委派 `verify-agent` 校验。涉及图片、截图或 PDF 页面分析时使用 `vision-agent`。子代理只执行分配的任务，不递归委派。若当前环境不支持子代理，按对应角色的说明在主会话完成任务。

## 共享配置

- 新增技能时，在 `.claude/skills/<name>/SKILL.md` 的 YAML 头中填写 `name` 和 `description`。Codex 通过相对软链接 `.agents/skills` 读取同一目录，检出仓库时需保留软链接。
- 子代理的职责与输出格式维护在 `.claude/agents/<name>.md`。新增或重命名角色时，同步更新 `.codex/agents/<name>.toml` 中的名称、用途和指令路径。
