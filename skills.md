# Agent Skills

`farfarfun-ui` 的仓库级 Skills 位于 `.agents/skills/*/SKILL.md`，Antigravity / Codex 等工具会自动按 `name` 与 `description` 发现并按需加载。

## Available Repo Skills

- `package-standard`: 新建 `funui-*` 子包、迁移上游/业务仓组件进入 `farfarfun-ui`、统一目录布局与 `package.json` / CI / 测试规范时使用。
- `release-workflow`: 执行 `funui-dev` 全量门禁检查、通过 `funbuild` 发版至阿里云 `funnpm` 以及下游业务仓联调升级时使用。

## Authoring Notes

- 新增可复用流程时，创建 `.agents/skills/<skill-name>/SKILL.md`，并在本索引与 `README.md` 同步登记。
- `description` 应聚焦触发场景，清晰说明何时启用（如 `Use when...`）。
- 详细的长期参考资料放在 `.agents/*.md`，Skill 正文通过链接引用而非整段复制，保持精简。
- 能用脚本机械校验的规则优先沉淀到 `scripts/check-standard.mjs`，避免仅靠文字约束。
