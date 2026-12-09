# Rules

## 1. 目录与工程红线（机械门禁覆盖）

以下规则由 `scripts/check-standard.mjs` 自动校验，提交与发版前必须通过：

- 唯一源码目录为 `src/`，入口为 `src/index.ts`；禁止使用 `packages/`。
- 唯一测试目录为 `test/`，包含 `test/vitest.config.ts`、`test/*.test.{ts,tsx}`（可选 `test/setup.ts`）；禁止 `__tests__/` 以及根目录 `vitest.config.ts` / `vitest.setup.ts`。
- 唯一锁文件为 `pnpm-lock.yaml`；禁止提交 `package-lock.json` 或 `yarn.lock`。
- 每个子包根目录必须存在：`.editorconfig`、`.gitignore`、`.github/workflows/ci.yml`、`LICENSE`、`README.md`、`package.json`、`pnpm-lock.yaml`、`pnpm-workspace.yaml`、`tsconfig.json`、`tsup.config.ts` 或 `vite.config.ts`。
- `package.json` 必须包含：`name` 为 `@farfarfun-ui/<short>`、`packageManager` 为 `pnpm@12.26.0`、`scripts.{build,typecheck,test,prepack}`（其中 `test` 必须带 `-c test/vitest.config.ts`）、`exports["."]` 与 `exports["./package.json"]`（或 `"./*"`）。

## 2. pnpm 12 配置规范

- `shamefullyHoist`、`strictPeerDependencies`、`allowBuilds`、`minimumReleaseAgeExclude`、`peerDependencyRules` 一律写在 `pnpm-workspace.yaml`（camelCase），不要再写进 `.npmrc` 或 `package.json` 的 `pnpm` 字段。
- 凡依赖 `@farfarfun/*` 或 `@farfarfun-ui/*` 的仓库，必须在 `pnpm-workspace.yaml` 配置 `minimumReleaseAgeExclude: ["@farfarfun/*", "@farfarfun-ui/*"]`，避免新发版本被 pnpm 12 默认最小发布年龄拦截。

## 3. 组件与库源码规范

- **解耦宿主依赖**：组件库不得强绑定业务项目的 `vue-i18n`、图标构建插件（如 `~icons/*`）或全局路由/Store；文案通过 props 默认值 + 可选全局 `$t` 兜底，内置图标用轻量内联 SVG 或插槽。
- **类型清晰可移植**：导出 ref/store 时显式标注 `Ref<...>` 类型，避免 `vue-tsc` 触发 `TS2742` 不可移植类型错误；对外部暴露的 API（尤其兼容上游的签名）保持与下游消费方类型兼容。
- **产物精简**：`package.json` 的 `files` 仅发布 `dist`、`LICENSE`、`README.md`（及必要的 `volar.d.ts`），绝不打包 `src/` 或 `test/`。
- **开源合规**：承接上游 MIT 项目时保留原 `LICENSE` 声明，清理无关业务品牌注释与死代码。

## 4. Git 与提交规范

- 每次变更先在子包仓库提交并推送，再回 `funui-dev` 根目录提交子模块指针更新并推送。
- 不提交 `dist/`、`node_modules/`、`coverage/`、`logs/`、`.DS_Store` 等产物或缓存。
- 不在提交信息中添加 `Co-authored-by` 代理署名。
- 不泄露 `~/.npmrc`、`~/.pypirc` 中的任何 Token 或凭据。
