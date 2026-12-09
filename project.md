# Project Overview

`farfarfun-ui` 是 `farfarfun` 生态的 Vue 3 / TypeScript 前端基础库组织，采用 `funui-dev` 编排多子模块仓库（配合 `funbuild` 发版）。

## 命名约定

- **GitHub 组织**：`farfarfun-ui`
- **编排工作区**：`farfarfun-ui/funui-dev`
- **Agent 配置与 Skills 仓**：`farfarfun-ui/funui-agents`（挂载于 `funui-dev/.agents`）
- **子包仓库名**：`farfarfun-ui/funui-<name>`（挂载于 `funui-dev/apps/funui-<name>`）
- **npm 包名**：`@farfarfun-ui/<name>`（发布至阿里云 `funnpm` 私仓）

## 子包清单与构建顺序

| 顺序 | 子模块路径 | npm 包名 | 构建工具 | 定位与职责 |
| --- | --- | --- | --- | --- |
| 1 | `apps/funui-utils` | `@farfarfun-ui/utils` | `tsup` | 通用工具函数与 Vue 3 Composables（原生 TS 模块化源码，保持 168 个运行时符号兼容） |
| 2 | `apps/funui-storage` | `@farfarfun-ui/storage` | `tsup` | Vue 3 响应式 `localStorage`/`sessionStorage` 插件 |
| 3 | `apps/funui-table` | `@farfarfun-ui/table` | `vite` + `vue-tsc` | 配置式 Element Plus 表格与工具栏（`PureTable` + `PureTableBar`） |
| 4 | `apps/funui-dialog` | `@farfarfun-ui/dialog` | `vite` + `vue-tsc` | 命令式弹窗、抽屉与消息提示（`ReDialog` / `ReDrawer` / `message`） |
| 5 | `apps/funui-directives` | `@farfarfun-ui/directives` | `vite` + `vue-tsc` | 常用 Vue 3 指令与权限包装（`copy` / `longpress` / `optimize` / `ripple` / `createAuth*`） |
| 6 | `apps/funui-icon` | `@farfarfun-ui/icon` | `vite` + `vue-tsc` | Iconify 离线/在线渲染、`FontIcon`、`useRenderIcon` 与 `IconSelect` |
| 7 | `apps/funui-crud` | `@farfarfun-ui/crud` | `vite` + `vue-tsc` | 通用 CRUD UI 原语（`ButtonOperation`、`AddOrEditForm`、`DetailData`、`usePublicHooks`） |
| 8 | `apps/funui-components` | `@farfarfun-ui/components` | `vite` + `vue-tsc` | 通用 UI 组件集（`ReSegmented` / `ReCol` / `ReText` / `ReQrcode` / `ReImageVerify` / `ReAnimateSelector` / `ReCropper`） |

## 工具链基线

- **Node.js**：`>= 20`
- **包管理器**：`pnpm@12.26.0`（唯一锁文件 `pnpm-lock.yaml`）
- **TypeScript**：`5.9.x`
- **测试框架**：`vitest`（配合 `jsdom` 与 `@vue/test-utils`）
- **Git 推送协议**：GitHub 统一使用 SSH（`git@github.com:farfarfun-ui/<repo>.git`）
- **npm Registry**：`@farfarfun-ui` scope 指向阿里云 `funnpm`（`https://farfarfun-cn-hangzhou.devops.aliyuncs.com/packages/api/protocol/npm/funnpm/`）
