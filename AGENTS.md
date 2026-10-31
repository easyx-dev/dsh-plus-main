# AGENTS.md — dsh-super 工作区规则

本文件是**伞仓库**的规则本体，唯一被自动加载。子仓库各有自己的 `AGENTS.md`，其规则在对应目录下**优先**。

## 1. 这是什么

`dsh-super` 是组装仓库：把 **DSH 公网访问** 这件事拆成两个可独立发布、独立验证的子仓库。

| 目录 | 角色 | 语言/栈 | 子仓库规则 |
|---|---|---|---|
| `dsh-plus-plugin/` | 目标机侧 DSH 插件（出站隧道客户端）+ 方案文档 + 测试（Vitest/Playwright） | TS / Node ≥ 24 | [`dsh-plus-plugin/README.md`](./dsh-plus-plugin/README.md)（该仓库暂无 AGENTS.md，约定散在 `docs/05-工程约定.md`） |
| `dsh-plus-relay/` | 公网侧 relay（隧道服务端 + fsdx 管理端） | TanStack Start + Nitro 3 | [`dsh-plus-relay/AGENTS.md`](./dsh-plus-relay/AGENTS.md) |

**根仓库自身不含可运行代码**，因此不要在这里加构建脚本、包管理文件或 CI。改动只应发生在两个子仓库内，根仓库只承载跨仓库文档。

## 2. 硬规则

- **以代码为准。** 文档与代码冲突时，改文档。子仓库历史文档里有多处已被代码推翻的断言，**不要**据此推理（清单见 [`docs/04-文档漂移与修正.md`](./docs/04-文档漂移与修正.md)）。
- **子仓库是独立 git 仓库**（git submodule）。在子仓库内的提交要在子仓库里做，根仓库只记录指针。根仓库的 `git status` 显示 `m` 表示子仓库有未提交改动或指针已前移。
- **不要跨仓库共享代码。** 两侧唯一的共享物是**线协议**：`dsh-plus-plugin/packages/remote/src/protocol.ts` 与 `dsh-plus-relay/app/src/tunnel/protocol.ts` 是同一协议的两次实现。**任何一侧改动都必须同步另一侧**，并用 `npm --prefix dsh-plus-plugin run test:integration` 验证（`test/integration/protocol-sync.test.ts` 做 token 级归一化比较，忽略格式差异）。
- **前缀已归零：relay 自己占根，设备只占 `/d/<deviceId>/`。** 不再有管理端 basepath / `RELAY_ADMIN_BASE`：`app/vite.config.ts` 不设 router `basepath`，运行时分流只认 `/d/<id>`（`app/src/tunnel/host.ts` 的 `parseDevicePath`）；`app/server/middleware/tunnel.ts` 对 `/dsh_relay/**` 只做 301/308 兼容跳转。**Vite 的 `base` 必须保持为 `/`**（资源始终从根提供）。
- **设备用 `/d/<deviceId>/` 区分，不用域名。** 设备 ID 是 `tunnel_device.id`（UUID）；relay 剥掉该前缀后按 origin-root 转发给 DSH。**不要**再引入「每设备一个 authority」的模型：它会让同一域名下同时只能有一台设备在线。
- **不得削弱三层认证。** 设备绑定码一次性（用户用客户端账号在 relay 网页登录并授权）、设备密钥可吊销、浏览器访问必须过 relay 登录。任何「为调试方便」而放开的认证豁免都必须可关闭，且默认关闭。
- **不要提交密钥、`.env`、临时产物。** relay 的临时文件放 `.tmp/`，SQLite 数据库文件在 `app/data/`（已 gitignore）；插件的构建产物 `dist/` 与 `node_modules/` 已被 gitignore。
- **禁止私自提交。** 必须用户明确要求「提交」才执行 `git commit`（在正确的子仓库里）。
- 语言：**代码注释、文档、提交信息一律简体中文**（插件包的 TS 源码注释是英文，保持原样，不要为统一而重写）。

## 3. 任务 → 入口

| 要做的事 | 先读 / 改哪里 |
|---|---|
| 理解整体架构与请求链路 | [`docs/01-架构与数据流.md`](./docs/01-架构与数据流.md) |
| 确认「代码到底是怎么实现的」 | [`docs/02-代码现状核对.md`](./docs/02-代码现状核对.md)，再读代码本身 |
| 修已知缺陷 / 接续未完成项 | [`docs/03-已知缺陷与待办.md`](./docs/03-已知缺陷与待办.md) |
| 跑验证 / 本地起服务 | [`docs/05-验证与运行.md`](./docs/05-验证与运行.md) |
| 改插件（协议、转发、重连、凭据） | `dsh-plus-plugin/packages/remote/src/`，约定见 `dsh-plus-plugin/docs/05-工程约定.md` |
| 桌面端看不到插件 / 该用哪个 profile | `dsh-plus-plugin/docs/08-部署与生产配置.md` §3.0。`desktop` 是 Electron 保留 profile（CLI 拒绝启动/管插件，但**读**它的 patch 层）；插件写进 `~/.dsh/profiles/desktop/cordis.patch.yml`，或直接用 `web` |
| 改 relay（隧道、管理端、路由分流、安全头、WebSocket 分发） | `dsh-plus-relay/app/src/tunnel/`、`app/server/`（仅中间件/插件，无路由），约定见 `dsh-plus-relay/AGENTS.md` |
| 改 relay 管理端页面 | `dsh-plus-relay/app/src/routes/admin/`，按该仓库的 admin-design 规范 |
| 部署上线 | [`dsh-plus-plugin/docs/08-部署与生产配置.md`](./dsh-plus-plugin/docs/08-部署与生产配置.md)（其域名/环境变量章节已按单域名模型修正；relay 侧自身的文档仍待补，见 `docs/03` 丙） |

## 4. 验证要求

改动的**最低验证**：

```bash
# 插件侧：类型检查（源码 + 测试）
npm --prefix dsh-plus-plugin run typecheck

# 插件侧测试（Vitest）：unit 快，integration 会构建并起真实 DSH/relay
npm --prefix dsh-plus-plugin test

# relay 侧（类型 + lint；D7 已修复，现在可用）
cd dsh-plus-relay && pnpm check

# relay 侧单测（改动 tunnel/auth/db 相关时跑）
cd dsh-plus-relay && pnpm --filter @fsdx/web test

# 动过数据库方言 / schema 时：零「必改」残留（relay 的库是 SQLite 单文件）
cd dsh-plus-relay && pnpm --filter @fsdx/web exec tsx ../.agents/skills/db-sqlite/scripts/db-migration.ts verify
```

涉及隧道主链路的改动，跑 `npm --prefix dsh-plus-plugin test`；测试分层与依赖见 `docs/05-验证与运行.md`。relay 未构建时，跨仓集成测试会跳过，不会误报通过。浏览器半边的冒烟（可选，需 Chrome）是 `npm --prefix dsh-plus-plugin run test:e2e`。

> relay 的 `app/e2e/` 是 fsdx 基座自带的前台/管理端 e2e，**不是隧道链路的验证手段**（路径与用例状态见 `docs/03`）。隧道链路以 `dsh-plus-plugin/test/` 的 Vitest 套件为准。

## 5. 文档纪律

- 事实（端口、路径、环境变量名、文件清单）**只有一处**可以写：`docs/02-代码现状核对.md` 及其指向的代码。其它文档引用它，不复述。
- 新增/删除对外可观察的事实（路由、端点、配置项、权限码、表）时，同步更新 `docs/02`。
- 已知缺陷修复后，从 `docs/03` 删除该条，并在此处或子仓库 CHANGELOG 留痕。
- 修改子仓库文档以纠正与代码不符之处时，在 `docs/04` 记录「改了什么、依据是什么」。
