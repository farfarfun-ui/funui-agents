# funui-agents

面向 AI Agent（Antigravity / Codex / Claude Code 等）的 [farfarfun-ui](https://github.com/farfarfun-ui) 生态 `.agents` 配置、参考文档与多 Skill 仓库。仓库根目录直接对应项目的 `.agents/` 目录布局，既作为 [funui-dev](https://github.com/farfarfun-ui/funui-dev) 的 Git 子模块使用，也可直接 `git clone` 为目标项目的 `.agents` 目录开箱即用。

## Skills

| Skill | 适用场景 | 入口 |
| --- | --- | --- |
| `package-standard` | 新建 `funui-*` 子包、迁移旧组件/工具包、重构目录结构、校验或修复组织工程标准 | [skills/package-standard/SKILL.md](skills/package-standard/SKILL.md) |
| `release-workflow` | 全量构建、门禁检查、通过 `funbuild` 发版到阿里云 `funnpm` 以及下游联调升级 | [skills/release-workflow/SKILL.md](skills/release-workflow/SKILL.md) |

## 参考文档

| 文件 | 说明 |
| --- | --- |
| [project.md](project.md) | `farfarfun-ui` 组织架构、子包清单、依赖关系与工具链版本 |
| [commands.md](commands.md) | 构建、类型检查、单测、标准校验与发版命令 |
| [rules.md](rules.md) | 编码、测试、打包、`pnpm 12` 配置与 Git 提交规范 |
| [skills.md](skills.md) | 仓库内 Skills 索引与编写规范 |

## 安装与使用

### 方式一：通过 `funui-dev` 子模块（推荐）

```bash
git clone --recurse-submodules git@github.com:farfarfun-ui/funui-dev.git
```

### 方式二：直接克隆为项目的 `.agents` 目录

```bash
git clone git@github.com:farfarfun-ui/funui-agents.git .agents
```

### 方式三：使用 `skills` CLI

```bash
npx skills add farfarfun-ui/funui-agents
```

---

## 关于 farfarfun-ui

[farfarfun-ui](https://github.com/farfarfun-ui) 是 `farfarfun` 生态的前端基础库与 Vue 3 组件库组织，基于 MIT 协议长期维护。

本项目基于 [MIT](LICENSE) 协议开源。
