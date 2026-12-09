---
name: release-workflow
description: Use when running full checks, releasing @farfarfun-ui/* packages to Aliyun funnpm via funbuild, or upgrading downstream repos (such as funfluid-web or funtrack-web) to newly published @farfarfun-ui/* versions.
---

# farfarfun-ui Release & Downstream Upgrade Workflow

## When To Use

- 对 `farfarfun-ui` 子包执行发版前全量检查或正式发布到阿里云 `funnpm`。
- 在下游业务项目（`funfluid-web`、`funtrack-web` 等）接入新版本 `@farfarfun-ui/*` 并做端到端类型与构建验证。

参考文档：[.agents/commands.md](../../commands.md)、[.agents/rules.md](../../rules.md)。

## 1. Pre-Release Verification

在 `funui-dev` 根目录执行：

```bash
bash scripts/build.sh --check-only
```

确认以下全部通过：
- `node scripts/check-standard.mjs`（所有 `apps/funui-*` 均符合目录与 `package.json` 规范）
- 每个子包的 `pnpm run build`、`pnpm run typecheck`、`pnpm run test`
- 子包与根仓库工作区干净、变更已通过 SSH 推送至 `github.com:farfarfun-ui/*`

## 2. Publish via `funbuild`

按依赖顺序统一发版（`funui-utils` -> `funui-storage` -> `funui-table` -> `funui-dialog`）：

```bash
bash scripts/build.sh
```

注意：
- 确认 `~/.npmrc` 已配置 `@farfarfun-ui:registry=https://farfarfun-cn-hangzhou.devops.aliyuncs.com/packages/api/protocol/npm/funnpm/`，但严禁在日志、提交或回复中打印任何鉴权 Token。
- 发版后确保各子包 Git tag 与 `funui-dev` 子模块指针均已推送。

## 3. Downstream Upgrade & Verification

在下游仓库（如 `funfluid-web`）升级 `@farfarfun-ui/*` 版本时：

1. 先清理阿里云私仓的 pnpm 元数据缓存，避免安装到旧元数据或遭遇 `http://` tarball 超时：

```bash
rm -rf ~/Library/Caches/pnpm/metadata-v1.3/farfarfun-cn-hangzhou.devops.aliyuncs.com/
```

2. 确认下游 `pnpm-workspace.yaml` 包含 `minimumReleaseAgeExclude` 白名单（`@farfarfun/*`、`@farfarfun-ui/*`）。
3. 执行安装与全量验证（以 `funfluid-web` 为例）：

```bash
pnpm install --no-frozen-lockfile && pnpm run typecheck && pnpm run build
```

4. 若属于替换原本地组件（如移除 `src/components/ReDialog`），使用 `git grep` 确认无残留旧路径引用，再提交并推送下游仓与父编排仓指针。
