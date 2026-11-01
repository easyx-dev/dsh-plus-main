# dsh-super

把**不在身边那台机器**上的 [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)（DSH）通过自建 relay 暴露到公网，从任意浏览器远程操控它。

本仓库是**伞仓库（umbrella）**：只承载两个子仓库的组装关系与跨仓库文档，自身不含可运行代码。

## 两个子仓库

| 目录 | 仓库 | 角色 | 技术栈 |
|---|---|---|---|
| [`dsh-plus-plugin/`](./dsh-plus-plugin/) | [lvyueyang/dsh-plus-plugin](https://github.com/lvyueyang/dsh-plus-plugin) | **目标机侧**：DSH Host 插件（出站隧道客户端）+ 方案文档 + 验证探针 | TypeScript / Node ≥ 24 / 零运行时依赖 |
| [`dsh-plus-relay/`](./dsh-plus-relay/) | [lvyueyang/dsh-plus-relay](https://github.com/lvyueyang/dsh-plus-relay) | **公网侧**：自建 relay（隧道服务端 + 管理端），基于 [easyx-dev/fsdx](https://github.com/easyx-dev/fsdx) 剪裁 | TanStack Start + Nitro 3 + React 19 + SQLite/Drizzle + antd 6 |

```bash
git clone --recurse-submodules <this-repo> dsh-super
```

## 一句话架构

```
远端浏览器 ──HTTPS──> relay（公网服务器）
                        │  ① 浏览器认证（relay 管理端登录）
                        │  ② 纯字节转发，不懂 DSH 协议
                        ▼
                  出站 WSS 隧道  ▲ 目标机主动发起（无需公网入站、无需改网络拓扑）
                        │
目标机 DSH 插件 ────────┘──HTTP──> 127.0.0.1:<DSH 端口>
```

**核心主张：隧道只搬字节，认证完全复用 DSH 原生链。** 只要「公网域名写进 `trustedHosts` + 原样透传 `Host` 头」这两条成立，DSH 的 token → cookie → `/api` 认证就整条自动工作，插件里没有一行认证代码。

> ⚠️ **先读这条**：隧道打通 = 目标机上的任意命令执行权。DSH 当前只有 `owner` 一种 principal，「只读/受限档」不是配置项而是需要自建平行通路，本方案明确**不做**。这不是缺陷，是既定前提。

## 关键设计（均已实测，依据见各子仓库文档）

| 决策 | 结论 | 依据 |
|---|---|---|
| **单域名 + 路径分流** | relay 自己占根（`/`、`/admin/*`），DSH 只占 `/d/<设备ID>/`；不设管理端 basepath | DSH 的页面 / 资源 / mux 全在 `/d/<id>/` 内；relay 用路径前缀区分设备，所以同一域名下可同时在线多台，无需每设备一个域名 |
| **三层认证** | ① 管理端账号登录 + 一次性设备码绑定（单人部署下设备归属即该账号）② 设备密钥认证隧道（长期、可吊销）③ 浏览器访问认证（relay 登录） | 见 [`06-隧道协议`](./dsh-plus-plugin/docs/06-隧道协议.md) |
| **混合帧协议** | 控制帧走 JSON 文本（可读），数据帧走二进制（省约 33% 开销），可切 `json` 模式排查 | 见 [`06-隧道协议`](./dsh-plus-plugin/docs/06-隧道协议.md) |
| **必须强制 HTTPS** | DSH 铸出的 owner cookie **没有 `Secure`** 属性，明文下也会被发送 | 见 [`02-验证记录`](./dsh-plus-plugin/docs/02-验证记录.md) V6b |
| **单域名 + 多台同时在线** | 设备按 `/d/<id>/` 路径前缀区分（不是每设备一个域名），因此同一域名下可同时在线任意多台 | 实测，见 [`docs/02`](./docs/02-代码现状核对.md) §6 |
| **出站隧道** | 目标机在 NAT 后，出站 WSS 是唯一不改网络拓扑的方案 | — |

## 文档地图

本仓库文档只讲**跨仓库**的关系与现状；单个仓库的实现细节以各自文档为准。

| 文档 | 内容 |
|---|---|
| [`docs/01-架构与数据流.md`](./docs/01-架构与数据流.md) | 两仓库的分工、请求全链路、认证三层、协议帧 |
| [`docs/02-代码现状核对.md`](./docs/02-代码现状核对.md) | **以代码为准**的实况清点（文件、接口、配置、环境变量），含运行时实测 |
| [`docs/03-已知缺陷与待办.md`](./docs/03-已知缺陷与待办.md) | 实测发现的真实缺陷与未完成项 |
| [`docs/04-文档漂移与修正.md`](./docs/04-文档漂移与修正.md) | 子仓库文档与代码不一致之处的清单与处置 |
| [`docs/05-验证与运行.md`](./docs/05-验证与运行.md) | 各验证脚本的作用与运行顺序、本地起 relay 的步骤 |
| [`AGENTS.md`](./AGENTS.md) | 工作区级规则：改哪里、边界、验证命令、文档纪律 |

## 快速开始

```bash
# ---- relay（公网侧）----
cd dsh-plus-relay
pnpm install
cp app/.env.example app/.env      # 填 DATABASE_URL（SQLite 文件路径）/ JWT_SECRET
pnpm db:migrate
pnpm dev                          # http://127.0.0.1:7788/
pnpm build && node app/.output/server/index.mjs   # 生产形态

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
- DSH 的 owner cookie **没有吊销机制**。唯一即时止损手段是 relay 管理页的**「立即断开」**或停止插件。
- 插件在宿主机进程内运行、**无沙箱**，安装即完全信任。「私人专属」靠**分发控制**实现，不靠代码——发布使用 `@easyx/dsh-plus` scope，不要改成公共无 scope 名称（`dsh-plus` 已被他人占用）。
