---
name: package-standard
description: Use when creating a new funui-* package in farfarfun-ui, migrating components or utilities from business repos or upstream packages into funui-dev, refactoring package directory layouts, or fixing package standard check failures.
---

# farfarfun-ui Package Standard

## When To Use

- 在 `farfarfun-ui` 组织下新增 `funui-<name>` 子包（`@farfarfun-ui/<name>`）。
- 将业务项目（如 `funfluid-web`、`funtrack-web`）或开源上游代码下沉到 `farfarfun-ui`。
- 调整现有 `funui-*` 子包的目录结构、构建配置、测试布局、`package.json` 或 CI。
- 修复 `node scripts/check-standard.mjs` 报错。

参考文档：[.agents/project.md](../../project.md)、[.agents/rules.md](../../rules.md)、[.agents/commands.md](../../commands.md)。

## 1. Naming & Repository Setup

- GitHub 组织：`farfarfun-ui`
- 仓库名：`farfarfun-ui/funui-<name>`（公开 MIT 仓库，使用 SSH 地址 `git@github.com:farfarfun-ui/funui-<name>.git`）
- 挂载路径：`funui-dev/apps/funui-<name>`（作为 `funui-dev` 的 Git submodule）
- npm 包名：`@farfarfun-ui/<name>`

## 2. Standard Directory Layout

每个子包必须严格遵守以下目录布局（零例外）：

```text
funui-<name>/
├── .github/workflows/ci.yml        # pnpm install --frozen-lockfile + build + typecheck + test
├── .editorconfig                   # UTF-8 / LF / 2 spaces
├── .gitignore                      # 忽略 node_modules / dist / coverage / logs / .DS_Store
├── LICENSE                         # MIT（承接上游时保留原版权声明）
├── README.md
├── package.json
├── pnpm-lock.yaml                  # 唯一锁文件（禁止 package-lock.json / yarn.lock）
├── pnpm-workspace.yaml             # allowBuilds + minimumReleaseAgeExclude
├── tsconfig.json                   # IDE 与测试类型检查配置
├── tsconfig.build.json             # Vue/Vite 库专用：仅 emitDeclarationOnly 输出 dist/*.d.ts
├── tsup.config.ts | vite.config.ts # 纯 TS 库用 tsup；Vue SFC/TSX 组件库用 vite
├── src/                            # 唯一源码目录，入口固定为 src/index.ts（禁止 packages/）
│   └── index.ts
└── test/                           # 唯一测试目录（禁止 __tests__/ 与根目录 vitest.config.ts）
    ├── vitest.config.ts
    ├── setup.ts                    # 可选
    └── *.test.{ts,tsx}
```

## 3. Bundler Selection

- **纯 TypeScript 工具/状态库**（无 `.vue` SFC / CSS 产物）：使用 `tsup`（`tsup.config.ts`），输出 ESM（及按需 CJS）与 `.d.ts`；`typecheck` 用 `tsc --noEmit`。
- **Vue 3 SFC / TSX 组件库**：使用 `vite`（`vite.config.ts`）+ `vue-tsc -p tsconfig.build.json`（`emitDeclarationOnly` 生成类型声明）；`typecheck` 用 `vue-tsc --noEmit -p tsconfig.build.json`。

## 4. Mandatory `package.json` Contract

- `"name": "@farfarfun-ui/<name>"`
- `"type": "module"`, `"private": false`, `"license": "MIT"`
- `"packageManager": "pnpm@12.26.0"`, `"engines": { "node": ">=20", "pnpm": ">=12" }`
- `"scripts"` 必须包含：
  - `build`: 构建产物（Vue 库含 `vue-tsc -p tsconfig.build.json`）
  - `typecheck`: 类型检查（不产出文件）
  - `test`: `vitest run -c test/vitest.config.ts`
  - `prepack`: `pnpm run build`
- `"files"`: 仅包含 `dist`、`LICENSE`、`README.md`（及必要的 `volar.d.ts`），不发布 `src/` 和 `test/`。
- `"exports"`: 必须同时暴露 `"."`（带 `types` / `import`）和 `"./package.json": "./package.json"`（或 `"./*": "./*"`）。
- `"publishConfig": { "registry": "https://farfarfun-cn-hangzhou.devops.aliyuncs.com/packages/api/protocol/npm/funnpm/" }`。
- `"peerDependencies"`: 将 `vue`、`element-plus` 等宿主框架声明为 peer，不要打进 bundle。

## 5. Decoupling Checklist (When Extracting Components)

下沉业务组件前逐项剥离宿主耦合：

1. **移除 `vue-i18n` 强依赖**：文案提供合理默认 props，仅在实例存在 `$t` 时可选调用。
2. **移除构建期图标插件依赖（如 `~icons/*`）**：内置小图标改为内联 SVG，或暴露插槽/组件 prop。
3. **收敛测试到 `test/`**：使用 `vitest` + `jsdom` + `@vue/test-utils` 编写最小可验证的核心契约单测；Node 26 jsdom 下若依赖 `localStorage`，在测试里提供内存 `Storage` 替身。
4. **显式标注导出响应式类型**：对导出的 `ref` / `store` 显式写 `Ref<T>`，避免 `vue-tsc` 报 `TS2742`。

## 6. README Documentation Standard

每个子包的 `README.md` 面向使用者编写，必须包含：
1. 包定位（1~2 句话说明解决什么问题、无业务耦合范围）。
2. 安装命令（含必要/可选 peer 依赖与样式 CSS 引入方式）。
3. **核心功能一览**（清晰列出主要组件、Hooks、指令或工具模块）。
4. **可直接复制的使用示例**（覆盖主流场景与关键 Props/Events/API）。
5. 开发校验命令（`build` / `typecheck` / `test`）与 License 声明。

## 7. Registration & Verification Workflow

可通过脚手架一键生成符合组织标准的子包骨架：

```bash
node scripts/create-package.mjs <short-name> --type=vue   # 或 --type=ts
```

新增或重构子包后，按顺序完成：

1. 在 `funui-dev` 注册子模块：`git submodule add -b main git@github.com:farfarfun-ui/funui-<name>.git apps/funui-<name>`。
2. 将新包按依赖顺序加入 `funui-dev/scripts/funbuild.toml` 的 `build-order`（`scripts/build.sh` 与 `scripts/check-standard.mjs` 会自动读取此清单），并更新 `funui-dev/README.md`、根 `AGENTS.md` 与 `.agents/project.md`。
3. 在 `funui-dev` 根目录执行门禁：

```bash
bash scripts/build.sh --check-only
```

必须看到 `farfarfun-ui standard check PASSED` 且所有子包的 `build`、`typecheck`、`test` 全部通过后，方可提交推送。
