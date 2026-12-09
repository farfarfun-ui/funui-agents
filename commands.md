# Commands

所有工作区级命令在 `funui-dev` 根目录执行；单包命令在对应 `apps/funui-<name>` 目录下执行。

## 工作区全量检查与发版

```bash
# 仅执行目录/工程规范门禁
node scripts/check-standard.mjs

# 规范门禁 + 全部子包 build + typecheck + test（不发版）
bash scripts/build.sh --check-only

# 全部检查通过后按构建顺序发版（funbuild build）
bash scripts/build.sh
```

## 单包开发与验证

```bash
cd apps/funui-<name>

# 安装依赖（CI 与常规检查保持冻结锁文件）
pnpm install --frozen-lockfile

# 构建产物与类型声明
pnpm run build

# 类型检查
pnpm run typecheck

# 运行 Vitest 单测（统一读取 test/vitest.config.ts）
pnpm run test
```

## 下游联调（刷新阿里云 funnpm 缓存）

刚发布新版本后，下游业务仓（如 `funfluid-web`、`funtrack-web`）升级 `@farfarfun-ui/*` 前先清本地 pnpm 元数据缓存，避免命旧版本或超时：

```bash
rm -rf ~/Library/Caches/pnpm/metadata-v1.3/farfarfun-cn-hangzhou.devops.aliyuncs.com/
pnpm install --no-frozen-lockfile
```
