# dsh-super

把**不在身边那台机器**上的 [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)（DSH）通过自建 relay 暴露到公网，从任意浏览器远程操控它。

本仓库是**伞仓库（umbrella）**：只承载子仓库的组装关系与跨仓库文档，自身不含可运行代码。

## 三个子仓库

| 目录 | 仓库 | 角色 | 技术栈 |
|---|---|---|---|
| [`dsh-plus-plugin/`](./dsh-plus-plugin/) | [easyx-dev/dsh-plus-plugin](https://github.com/easyx-dev/dsh-plus-plugin) | **目标机侧**：DSH Host 插件（frpc 守护 + 凭据代理 + `.agents` 命令 + 对话区 Mermaid 增强 + 工作台 Git 面板） | TypeScript / Node ≥ 24 |
| [`dsh-plus-relay/`](./dsh-plus-relay/) | [easyx-dev/dsh-plus-relay](https://github.com/easyx-dev/dsh-plus-relay) | **公网侧**：relay 应用（隧道编排 + 管理端）+ **镜像构建源**，基于 [easyx-dev/fsdx](https://github.com/easyx-dev/fsdx) 剪裁 | TanStack Start + Nitro 3 + React 19 + SQLite/Drizzle + antd 6 |
| [`dsh-plus-relay-deploy/`](./dsh-plus-relay-deploy/) | [easyx-dev/dsh-plus-relay-deploy](https://github.com/easyx-dev/dsh-plus-relay-deploy) | **部署编排**：compose + frps 配置 + 证书脚本；生产部署拉这个仓库 | Docker Compose |

## 发布管线

三个仓库各自负责一段，**触发条件统一是「打 `v*` tag」**：

| 仓库 | tag 之后发生什么 | 产物 |
|---|---|---|
| `dsh-plus-plugin` | `verify-version`（tag 必须等于 `dsh-plus/package.json` 的 version）→ typecheck/test/e2e → `npm publish` | **npm 包** `@easyx/dsh-plus`（目标机 `npm install` 就是它） |
| `dsh-plus-relay` | 校验 tag 等于 `app/package.json` 的 version → `docker build` | **Docker 镜像** `ghcr.io/easyx-dev/dsh-plus-relay:<tag>`（另打 `latest` 与 `sha-<短哈希>`） |
| `dsh-plus-relay-deploy` | 无 CI，只在服务器上手动 `docker compose up -d` | 部署编排本身（不产生产物） |

**发布三步**：改两个 `package.json` 的 version（插件 `dsh-plus/package.json`、relay `app/package.json`）→ 各仓库提交 → 打同名 tag 并推送。
上游没打 tag 时，下游不会有新产物——服务器上 `RELAY_VERSION` 也就拉不到新镜像。

```bash
git clone --recurse-submodules <this-repo> dsh-super
```

## 一句话架构

```
远端浏览器 ──HTTPS──> relay（公网服务器）
                        │  ① 浏览器认证（relay 管理端登录）
                        │  ② 设备策略判定（frps 钩子回调 relay）
                        │  ③ 剥前缀后转发给 frps，不懂 DSH 协议
                        ▼
              frpc 出站连接（TLS）  ▲ 目标机主动发起（无需公网入站）
                        │
目标机 DSH 插件 ────────┘  凭据代理注入 cookie ──> 127.0.0.1:<DSH 端口>
```

> **传输层是 frp**：多路复用、心跳、重连、TLS 都由 [frp](https://github.com/fatedier/frp) 提供；relay 只保留认证、设备策略与 DSH 适配。方案与实测证据见 [`docs/08-frp-数据面方案.md`](./docs/08-frp-数据面方案.md)。

**核心主张：隧道只搬字节，认证完全复用 DSH 原生链。** 只要「公网域名写进 `trustedHosts` + 原样透传 `Host` 头」这两条成立，DSH 的 token → cookie → `/api` 认证就整条自动工作，插件里没有一行认证代码。

> ⚠️ **先读这条**：隧道打通 = 目标机上的任意命令执行权。DSH 当前只有 `owner` 一种 principal，「只读/受限档」不是配置项而是需要自建平行通路，本方案明确**不做**。这不是缺陷，是既定前提。

## 关键设计（均已实测，依据见各子仓库文档）

| 决策 | 结论 | 依据 |
|---|---|---|
| **单域名 + 路径分流** | relay 自己占根（`/`、`/admin/*`），DSH 只占 `/d/<设备ID>/`；不设管理端 basepath | DSH 的页面 / 资源 / mux 全在 `/d/<id>/` 内；relay 用路径前缀区分设备，所以同一域名下可同时在线多台，无需每设备一个域名 |
| **三层认证** | ① 管理端账号登录 + 一次性设备码绑定 ② 设备密钥接入隧道（frps 钩子回调 relay 判定，长期可吊销） ③ 浏览器访问认证（relay 登录） | 见 [`docs/08`](./docs/08-frp-数据面方案.md) §7 |
| **传输交给 frp** | 多路复用、心跳、重连、TLS、背压都由 frp 提供；relay 只做认证、设备策略与 DSH 适配 | 见 [`docs/08`](./docs/08-frp-数据面方案.md) |
| **凭据留在目标机** | DSH 的 `dsh-auth-*` 由目标机的凭据代理换取并注入，relay 不持有，转发前丢弃浏览器 cookie | 见 [`docs/08`](./docs/08-frp-数据面方案.md) §11 |
| **必须强制 HTTPS** | DSH 铸出的 owner cookie **没有 `Secure`** 属性，明文下也会被发送 | 见 [`02-验证记录`](./dsh-plus-plugin/docs/02-验证记录.md) V6b |
| **单域名 + 多台同时在线** | 设备按 `/d/<id>/` 路径前缀区分（不是每设备一个域名），因此同一域名下可同时在线任意多台 | 实测，见 [`docs/02`](./docs/02-代码现状核对.md) §6 |
| **出站隧道** | 目标机在 NAT 后，出站 WSS 是唯一不改网络拓扑的方案 | — |

## 文档地图

本仓库文档只讲**跨仓库**的关系与现状；单个仓库的实现细节以各自文档为准。

| 文档 | 内容 |
|---|---|
| [`docs/01-架构与数据流.md`](./docs/01-架构与数据流.md) | 三仓库的分工、请求全链路、认证三层、两侧契约 |
| [`docs/02-代码现状核对.md`](./docs/02-代码现状核对.md) | **以代码为准**的实况清点（文件、接口、配置、环境变量），含运行时实测 |
| [`docs/03-已知缺陷与待办.md`](./docs/03-已知缺陷与待办.md) | 实测发现的真实缺陷与未完成项 |
| [`docs/04-文档漂移与修正.md`](./docs/04-文档漂移与修正.md) | 子仓库文档与代码不一致之处的清单与处置 |
| [`docs/05-验证与运行.md`](./docs/05-验证与运行.md) | 各验证脚本的作用与运行顺序、本地起 relay 的步骤 |
| [`docs/08-frp-数据面方案.md`](./docs/08-frp-数据面方案.md) | **数据面方案**：frp 分层、钩子协议、部署形态与 51 条实测证据、已知限制 |
| [`AGENTS.md`](./AGENTS.md) | 工作区级规则：改哪里、边界、验证命令、文档纪律 |

## 启动开发环境

开发时三个仓库各起各的。**只调 relay 页面时不需要 frps**；只有要验证「隧道真的通」时才需要全套。

### 场景 A：只调 relay（管理端页面、前台落地页）

```bash
cd dsh-plus-relay
pnpm install
cp app/.env.example app/.env      # 填 DATABASE_URL 与 JWT_SECRET；其余可留空
pnpm db:migrate
pnpm dev                          # http://127.0.0.1:7788
```

首次访问 `/admin` 会引导到初始化页创建管理员。改代码由 Vite HMR 自动生效。

### 场景 B：验证完整隧道（frpc 真能接入）

三个终端，分别对应三个仓库。

**① 数据面（部署仓库）**

```bash
cd dsh-plus-relay-deploy
./scripts/dev-frps.sh
```

首次运行会自动下载 frps 二进制并生成自签证书。它监听 `127.0.0.1:7443`（frpc 接入）
与 `127.0.0.1:8080`（vhost），与生产端口一致。

脚本会**在前台运行**（日志直接打在这个终端），结束按 `Ctrl+C`。

**② relay 应用**

`app/.env` 里补上这四个值（与 `dev-frps.sh` 的默认值一致）：

```bash
FRP_AUTH_TOKEN=dev-token
FRP_HOOK_SECRET=dev-hook-secret
FRP_VHOST_HOST=127.0.0.1
FRP_VHOST_PORT=8080
# frpc 连的是 frps 的 7443，不是 relay 的 7788
FRP_SERVER_ADDR=127.0.0.1
FRP_SERVER_PORT=7443
RELAY_PUBLIC_HOST=127.0.0.1
RELAY_PUBLIC_PORT=7788
```

```bash
pnpm dev                          # http://127.0.0.1:7788
pnpm dev:seed                     # 造一台已绑定设备，打印 deviceKey
```

**③ 目标机插件**

```bash
cd dsh-plus-plugin
npm run build                     # 改完源码跑一次，然后重启桌面 app
```

插件不需要单独启动——你的 `~/.dsh/profiles/desktop/package.json` 里是
`"@easyx/dsh-plus": "link:.../dsh-plus-plugin/dsh-plus"`，包根被链接进 profile，
而包的 `exports` 指向 `dist/`。**所以 `npm run build` 之后重启桌面 app 即生效**，无需打包安装。

在桌面 app 的左侧栏底部、账户行右侧点开「Relay 中继」地球图标弹窗，填入：

| 字段 | 值 |
|---|---|
| Relay 地址 | `http://127.0.0.1:7788` |
| 设备密钥 | `pnpm dev:seed` 输出的那一串 |

绑定成功后访问 `http://127.0.0.1:7788/admin` → 设备列表 → 点进设备，即可看到被穿透的 DSH。

### 为什么 frps 跑在宿主而不是容器

relay 的 dev server 只监听 `127.0.0.1:7788`。容器访问宿主时源地址是宿主网卡而非 loopback，
会被钩子的来源校验拒掉，症状是 frpc 反复报 `send Login request to plugin error`（实测过）。
同宿主时钩子走 `127.0.0.1`，天然通过。生产环境两者都在 compose 网络里，用服务名，不受此影响。

### 停止开发环境

**两者都是在各自终端按 `Ctrl+C`**，用完即走，没有后台进程要清理。

| 进程 | 结束方式 |
|---|---|
| `pnpm dev`（relay） | 该终端按 `Ctrl+C` |
| `./scripts/dev-frps.sh`（frps） | 该终端按 `Ctrl+C` |

`dev-frps.sh` 用 `exec` 把 frps 提到前台接管终端，因此 Ctrl+C 直达 frps、它收到信号即退出，
**不会**留下后台进程或 pid 文件。开发环境不需要守护进程：你要看着日志、随时改随时重启。

**端口被占用时的排查**：

```bash
# 看是谁占着 7443 / 8080 / 7788
lsof -nP -iTCP:7443 -sTCP:LISTEN
lsof -nP -iTCP:7788 -sTCP:LISTEN
# 必要时结束它（先确认 PID 是你要停的那个）
kill <PID>
```

### 常用命令

| 命令 | 作用 |
|---|---|
| `./scripts/dev-frps.sh` | 前台启 frps，`Ctrl+C` 结束 |
| `./scripts/dev-frps.sh --download` | 只下载二进制与证书，不启动 |
| `pnpm dev:seed` | 造一台已绑定设备并打印 `deviceKey` |
| `npm run build`（插件） | 重建插件产物，重启桌面 app 生效 |

### 改了什么 → 要做什么

| 改动 | 生效方式 |
|---|---|
| relay 页面 / 服务端代码 | Vite HMR 自动 |
| 插件 `packages/*/src` 或 `dsh-plus/src` | `npm run build` + 重启桌面 app |
| `frps/dev.toml` | 重启 `./scripts/dev-frps.sh`（每次启动都会重新渲染配置） |
| `app/.env` 的 `FRP_*` | 重启 `pnpm dev` |

---

## 快速开始

```bash
# ---- relay（公网侧，改代码时用）----
cd dsh-plus-relay
pnpm install
cp app/.env.example app/.env      # 填 DATABASE_URL（SQLite 文件路径）/ JWT_SECRET / FRP_*
pnpm db:migrate
pnpm dev                          # http://127.0.0.1:7788/
pnpm build && node app/.output/server/index.mjs   # 生产形态

# ---- 部署（生产 / 自托管：只拉这一个仓库）----
git clone https://github.com/easyx-dev/dsh-plus-relay-deploy.git
cd dsh-plus-relay-deploy
cp .env.example .env              # 必填 RELAY_VERSION / JWT_SECRET / FRP_AUTH_TOKEN / FRP_HOOK_SECRET
./gen-frp-tls.sh ./.volumes/frp-tls "$RELAY_PUBLIC_HOST"
docker compose up -d              # 镜像来自 GHCR，无需源码

# ---- 插件（目标机侧）----
cd dsh-plus-plugin
npm install
npm run build                     # dsh-plus/dist/index.js + dist/client.js
npm run pack                      # dist/easyx-dsh-plus-<version>.tgz
npm test                          # Vitest：unit + 真实 DSH/relay 集成
npm run test:e2e                  # 可选：Playwright 浏览器冒烟（Chrome + dsh）
```

完整验证顺序见 [`docs/05-验证与运行.md`](./docs/05-验证与运行.md)；上线清单见 [`dsh-plus-plugin/docs/08-部署与生产配置.md`](./dsh-plus-plugin/docs/08-部署与生产配置.md)。

## 安全边界（不可回避）

- relay **终结 TLS、看得见明文**，并持有通往目标机的隧道。缓解手段是**强制 HTTPS + HSTS**，而不是把 relay 当成不可信组件。
- DSH 的 owner cookie **没有吊销机制**。即时止损手段是 relay 管理页的**「立即断开」**（清空在线状态 → 下次请求 503）；要**阻止重连**必须**吊销设备**，让 frps 的 `Login` 钩子持续拒绝。
- 插件在宿主机进程内运行、**无沙箱**，安装即完全信任。「私人专属」靠**分发控制**实现，不靠代码——发布使用 `@easyx/dsh-plus` scope，不要改成公共无 scope 名称（`dsh-plus` 已被他人占用）。