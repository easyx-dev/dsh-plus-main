# 08 · frp 数据面方案（终态 · 无历史兼容）

> 定位：架构决策与落地规格 · 人类阅读
> 前提：**本项目处于开发探索阶段，不保留历史兼容**（旧自研隧道协议整体作废，不留过渡期）
> 依据：**全部关键假设已在本地实测**（frp v0.71.1，macOS arm64，临时端口，见 §12 证据表）
> 关联：[01-架构与数据流](./01-架构与数据流.md)、[07-重新设计方案](./07-重新设计方案.md)、[03-已知缺陷与待办](./03-已知缺陷与待办.md)

---

## 1. 目标与不变量

**目标**：把「公网隧道（传输面）」交给 frp，「认证与业务（应用面）」留在 relay。

**三个不变量**（任何实现细节都不得破坏）：

| # | 不变量 | 说明 |
|---|---|---|
| I1 | **对外只有一个域名 / 只暴露 443** | frpc 走同一域名的固定路径 `/~!frp`（精确匹配、仅 WS 升级）；frps 的 vhost 永远只绑 loopback |
| I2 | **浏览器访问必须过 relay 登录** | 第③层 `admin_token` 在 relay 域名下无任何页面例外 |
| I3 | **DSH 凭据永不下发浏览器，且 relay 不持有** | 凭据由**目标机侧**持有并注入；relay 转发前丢弃 `Cookie`，响应侧不透出 `set-cookie` |

**明确不做**：P2P / 打洞（`xtcp`、`stcp`、`sudp`）、frps 自带 dashboard、OIDC、每设备一个 authority / 子域名。

---

## 2. 分层与职责

| 层 | 内容 | 归属 |
|---|---|---|
| L1 传输 | 长连接、多路复用、帧编解码、心跳、重连、背压、TLS | **frp** |
| L2 接入编排 | 设备表、绑定、密钥、在线状态、策略判定、管理端 | **relay**（通过 frp 的 server plugin 钩子介入 L1） |
| L3 DSH 适配 | 剥前缀、`Host` 保持、注入 DSH cookie、剥 `set-cookie`、WS 转发 | **relay**（~200 行，frp 无法替代） |

> **为什么 L2 仍归 relay**：frps 的 `Login` / `NewProxy` 钩子会把「谁在接入」「要建什么代理」原样交给 relay 判定。认证没有外包，只是换了一个调用点。

---

## 3. 拓扑

```
公网 443 —— 唯一域名 relay.example.com，唯一证书
  │
  ├─ WS 升级 + path == "/~!frp"（精确匹配）→ 整条透传 → frps:7443
  └─ 其余一切                              → relay 应用:3000
        ├─ /            落地页
        ├─ /admin/**    管理端（admin_token）
        ├─ /bind        设备授权页
        └─ /d/<deviceId>/**   → 第③层认证 → relay 适配器 → frps vhost(127.0.0.1:8080)
                                                              ↓
                                                        frpc → 目标机本地代理
                                                              ↓
                                                        127.0.0.1:<DSH 端口>

compose 网络内（两个独立 service；frps **无 ports 映射**，公网与宿主都碰不到）
  app:3000 ──HTTP/WS──▶ frps:8080        （vhost，Host = <uuid>.relay-internal）
  frps ──钩子回调──▶ app:3000/api/frp/hooks/<secret>
  frps(:7443) ◀──TLS+token── frpc（目标机，出站）
```

`<uuid>.relay-internal` 是**容器内路由键**（relay→frps 的 Host），不参与公网 DNS；设备维度始终是纯路径 `/d/<uuid>/`。

> ⚠️ **两个 service 而不是 sidecar**：早期文档假设 frps 与应用同容器（loopback 互通），
> 实际 compose 采用独立 service。差异不在代码而在**网络与服务名**，见 §10.6 的五条实测缺陷。

### 3.1 端口表

| 端口 | 监听 | 谁连 | 认证 |
|---|---|---|---|
| 443 | 公网 | 浏览器 / frpc | 路径分流：`/~!frp`（仅 WS 升级）→ frps；其余 → app，走 `admin_token` |
| 3000（app） | compose 网络 | 边缘反代 / frps 钩子 | 页面按 `admin_token`；钩子按路径密钥 |
| 7443（frps） | compose 网络 | frpc | TLS（`force`）+ `auth.token` + `Login` 钩子 |
| 8080（frps） | compose 网络 | app 适配器 | 无（**只在 compose 网络内可达**，宿主与公网均不通——已实测） |

> `frps` 建议作为**独立 compose service**（而非 relay sidecar）：relay 容器保持单进程单端口，frp 可独立升级。

---

## 4. 请求链路

### 4.1 HTTP

```
浏览器 → relay:443 /d/<id>/api/...        （只带 admin_token）
  → parseDevicePath            { deviceId, rest }
  → 第③层 admin_token          未登录 → 302 /admin/login?redirect=…
  → 设备状态                   不存在 → 404；最近心跳 >90s → 503
  → relay 适配器               剥 /d/<id>；**丢弃 Cookie**；Host := <id>.relay-internal
  → frps:8080（loopback）
  → frpc                        hostHeaderRewrite → relay 域名
  → 目标机本地代理              **注入 dsh-auth-\***（凭据只在目标机）
  → DSH 127.0.0.1:<port>
  ← 逐块回传；本地代理剥 set-cookie，relay 剥逐跳头
```

**流式**：两端都必须先交出响应头再边到边推 body（SSE、终端输出依赖这一点）。

### 4.2 WebSocket（`/api/remote.mux`）

两端都是真正的 WS：relay 只做**消息对拷**，不再做掩码帧重编与分片重组（旧 `ws-frame.ts` 整份消失）。升级请求同样受第③层保护。

---

## 5. relay 配置

### 5.1 frps（容器内，`frps.toml`）

```toml
bindAddr = "0.0.0.0"          # 由边缘（nginx，同容器网络）转发进来；不直接对公网发布
bindPort = 7443
proxyBindAddr = "127.0.0.1"   # ★ vhost 永不对外
vhostHTTPPort = 8080

transport.tls.force = true    # ★ 拒绝明文接入（实测：明文客户端得到 EOF）
transport.tls.certFile = "/run/secrets/frp-server.crt"
transport.tls.keyFile  = "/run/secrets/frp-server.key"

auth.method = "token"
auth.token  = "<启动时生成，仅注入容器，不落镜像>"   # ★ 禁用示例值

allowPorts = []               # ★ 封死 tcp/udp 端口代理（实测：不设可注册任意端口）
maxPortsPerClient = 1         # ★ 一台设备只许建一个代理

# 管理面只绑 loopback，且默认关闭 dashboard 页面
webServer.addr = "127.0.0.1"
webServer.port = 7500
metricsServer.addr = "127.0.0.1"
metricsServer.port = 7501
enablePrometheus = true

[[httpPlugins]]
name = "relay-auth"
addr = "127.0.0.1:3000"
path = "/api/frp/hooks"
ops  = ["Login", "NewProxy", "CloseProxy", "Ping"]
```

### 5.2 frpc（relay 下发，`frpc.toml`）

```toml
serverAddr = "relay.example.com"      # ★ 对外唯一域名
serverPort = 443
transport.protocol = "websocket"      # ★ 走 443 + TLS，避免企业网封端口
transport.tls.enable = true
transport.tls.serverName = "relay.example.com"
transport.tls.useSystemCa = true      # ★ 真实校验服务端身份（不要用默认的自签随机证书）
transport.heartbeatInterval = 10
transport.heartbeatTimeout = 30

loginFailExit = false                 # ★ 见 §6.1：relay 短暂不可用时不自杀退出
auth.token = "<设备独立 token>"
metadatas.deviceId  = "<uuid>"
metadatas.deviceKey = "<设备密钥明文>"

[[proxies]]
name = "d-<uuid>"                     # 固定命名，便于 CloseProxy 定位
type = "http"
localIP = "127.0.0.1"
localPort = <DSH 端口>
customDomains = ["<uuid>.relay-internal"]
hostHeaderRewrite = "relay.example.com"   # ★ 实测对 HTTP 与 WS 升级都生效
```

### 5.3 反代（单域名 + 精确路径）

```nginx
map $http_upgrade $connection_upgrade { default upgrade; '' close; }

server {
  listen 443 ssl;
  server_name relay.example.com;          # ★ 对外唯一域名

  # ── frpc 接入：只放行「精确路径 + WS 升级」，其余一律不匹配 ──
  location = /~!frp {
    if ($http_upgrade = "") { return 404; }   # 非升级请求直接 404，收窄免认证面
    proxy_pass http://frps:7443;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection $connection_upgrade;
    proxy_set_header Host $host;
    proxy_buffering off;
    proxy_read_timeout 3600s;
  }

  # ── 其余一切：relay 应用（含 /d/<id>/ 的第③层） ──
  location / {
    proxy_pass http://127.0.0.1:3000;
    proxy_http_version 1.1;
    proxy_set_header Host $host;                      # DSH 的 cookie 绑定 authority
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection $connection_upgrade;
    proxy_buffering off;                              # SSE / 大文件流式
    proxy_read_timeout 3600s;
  }
}
```

> **实测**（§12 V17）：edge 只对 `/~!frp` 的 WS 升级转发到 frps，frpc 登录成功、代理可用；浏览器路径 `/d/aaaa/` 落到 relay 应用并返回它自己的响应。

**这条路的三个代价（写进验收清单）**：

| # | 代价 | 缓解 |
|---|---|---|
| C1 | `/~!frp` 是 frp 源码写死的路径，无法改名 | 只放行 **WS 升级 + 精确匹配**，其他 method/path 返回 404；这是唯一免 relay 认证的入口 |
| C2 | TLS 在边缘终结，frpc→frps 段在容器内明文 | frpc 用 `useSystemCa=true` 校验边缘证书；容器内走 loopback/私网 + `auth.token` |
| C3 | 将来加 CDN/WAF 必须为 `/~!frp` 单独放行 | 写入部署 checklist，避免「上线后突然连不上」 |

---

## 6. 钩子端点规格（`/api/frp/hooks`）

**协议**：frps POST JSON，`?op=<Login|NewProxy|CloseProxy|Ping>&version=0.1.0`，头部 `X-Frp-Reqid`。
**响应**：`{reject:true, reject_reason}` / `{reject:false, unchange:true}`。
**鉴权（必做）**：frps 每次都直接连到 `127.0.0.1:3000`，但该端点**不得**因此免认证——它必须校验 `X-Frp-Reqid` 之外的来源约束（只允许 loopback 来源）并拒绝公网来源，否则会变成一个「匿名可调的策略端点」。

| op | 判定 | 失败后果 |
|---|---|---|
| `Login` | `metas.deviceId` 存在、`metas.deviceKey` 哈希匹配、`status=active` | 拒绝接入；frpc 行为取决于 `loginFailExit`（见 §6.1） |
| `NewProxy` | `proxy_name == "d-<deviceId>"`、`type == "http"`、`custom_domains == ["<deviceId>.relay-internal"]` | 代理不建立（实测：被拒后 vhost 返回 404） |
| `Ping` | 刷新内存中的 `last_seen` | 不阻塞 |
| `CloseProxy` | 标记离线 | 不阻塞 |

**注意事项**：

- `auth.token` 校验**发生在钩子之前**（实测：错误 token 不会触发 `Login` 钩子，frps 直接断开）。
- 钩子只在**登录与建代理**时调用（实测：各 1 次）；`Ping` 按心跳频率（默认 10s/设备）。
- 钩子端点必须**幂等且快速返回**；耗时操作放异步。

### 6.1 钩子异常行为（fail-closed）与 `loginFailExit` 陷阱

**实测四种异常，frps 一律拒绝接入（fail-closed）**：

| 钩子返回 | frpc 收到 | 代理 | frps 等待 |
|---|---|---|---|
| HTTP 500 | `send Login request to plugin error` | ❌ 404 | 立即失败 |
| 非 JSON（200 + 垃圾） | 同上 | ❌ 404 | 立即失败 |
| 永不响应 | `i/o deadline reached` | ❌ 404 | 约 **10s** |
| 30s 后才回 | 同上（第 10s 即判失败） | ❌ 404 | 约 **10s** |

> **fail-closed 方向正确**：relay 宕机时隧道全断，但**不会有未授权流量借道**。

**但 `loginFailExit` 默认 `true` 会放大伤害**：被拒即退出进程、不再重试。后果是 **relay 每次滚动重启都会让目标机隧道僵死到人工重启**。

**对策（已选定）**：frpc 配置 **`loginFailExit = false`**，让 frpc 持续重试。实测：

```
阶段 1（钩子 500）：frpc 进程存活 ✅，每 ~4.4s 重试，vhost 404
阶段 2（钩子恢复）：自动 login success + start proxy success，vhost 200 ✅
```

**代价与补偿**：设备被吊销后 frpc 也会一直重试。因此吊销必须靠**两件事共同生效**：① `Login` 钩子持续拒绝（策略源在 relay）；② 管理端「立即断开」显式踢掉当前连接。不能依赖 frpc 自杀来完成吊销。

---

## 7. 凭据归属：目标机侧持有（已确定）

**决策**：DSH 会话凭据由**目标机侧**（插件启动的本地代理）持有，relay **不持有任何 DSH 凭据**。

### 7.1 为什么这么选

| 维度 | relay 持有（旧） | **目标机侧持有（选定）** |
|---|---|---|
| relay 被攻破 | 攻击者拿到**所有设备**的 DSH 控制权 | 只能转发流量，拿不到任何凭据 |
| 凭据隔离 | 一个进程里放 N 份 cookie | 每台机器自己管，天然隔离 |
| launch token 上报 | 必须经隧道/HTTPS 送进 relay（等价控制权外流） | **不出目标机**，无需上报 |
| 换 frp 后的成本 | 必须保留 `dsh-session.server.ts` 与 token 通道 | **relay 侧可整份删除** |

### 7.2 职责重新划分

| 组件 | 职责 |
|---|---|
| **relay（公网侧）** | 第③层 `admin_token` 校验 · 设备存在/在线判定 · 剥 `/d/<id>` 前缀 · **丢弃浏览器 cookie** · 转发 · 流式回传 |
| **目标机侧本地代理**（插件内新增） | 用 launch token 换取 `dsh-auth-*` · 缓存 · 401 重换 · **注入上游、剥 `set-cookie`** |
| **frp** | 纯传输 |

> 关键转变：**relay 从「凭据持有者」退回「纯转发 + 认证」**，`injectSession` / `fromWireHeaders` 整组移出 relay，`dsh-session.server.ts`（269 行）与 token 上报通道一并删除。

### 7.3 relay 侧剩下的适配器（更薄）

| 能力 | 实现要点 |
|---|---|
| 剥前缀 | `/d/<id>` → `rest`，保持查询串（复用 `host.ts`） |
| 丢弃浏览器 cookie | 转发前删除 `Cookie` 头——**`admin_token` 绝不进目标机** |
| 路由键 | 发往 frps 时 `Host = <id>.relay-internal`，由 frpc `hostHeaderRewrite` 改回 relay 域名 |
| 流式 | 先回头，再边到边推 body；剥逐跳头 |
| WS 转发 | 两端 WS 消息对拷（~80 行） |
| **不做** | 不注入 cookie、不剥 `set-cookie`、不换 token |

### 7.4 目标机侧本地代理

| 能力 | 实现要点 |
|---|---|
| 换取 | `GET /?token=<launchToken>`，**必须显式设置 `Host` = relay 域名**（见 §12 V19 的踩坑） |
| 缓存 | 按 authority 缓存；DSH 重启使 token 变更 → 作废重换 |
| 注入 | 转发前写入 `Cookie`，此后浏览器带来的 cookie 一概忽略 |
| 剥除 | 上游 `set-cookie` **一律不透出**（含清空指令，否则会把本地缓存的凭据在浏览器侧「显示」出来） |
| 401 重换 | 上游 401 → 重换一次 + 冷却窗口，绝不循环 |
| 多实例 | 按「本机 DSH 端口」区分实例，**互不干扰**（修掉 §13 的 A1 缺陷） |

### 7.5 实测（§12 V17–V19）

```
浏览器只带 admin_token → relay（丢弃 cookie）→ 目标机代理（注入 dsh-auth）→ DSH
  req1/req2/req3 全部 200
  DSH 看到 host=relay.example.com cookie=dsh-auth-…=SESS   ← 注入生效
  浏览器 set-cookie: (none)                                 ← 凭据未外泄
```

---

## 8. 数据模型

```sql
-- tunnel_device 增列（一次迁移到位，不保留旧列）
ALTER TABLE tunnel_device ADD COLUMN frp_user  TEXT NOT NULL UNIQUE;  -- = device.id
ALTER TABLE tunnel_device ADD COLUMN frp_proxy TEXT NOT NULL;         -- = "d-<id>"
-- last_seen_at / last_seen_ip 已存在，改由钩子维护
```

**在线状态语义（重要）**：不再有「注册表里有一条连接」这种假在线。改为：

| 来源 | 动作 |
|---|---|
| `Login` / `Ping` 钩子 | 写**内存** `last_seen`（不写库，避免每 10s 一次 SQLite 写） |
| 定时任务（30s） | 内存 → 批量落库 |
| 定时任务（5min） | 兜底：`last_seen` 超 90s 的设备标记离线 |
| 展示语义 | 管理端「在线」= **最近 90s 内有心跳**，不是「表里有记录」 |

---

## 9. 插件侧改造（目标机）

| 处置 | 文件 | 行数 | 说明 |
|---|---|---|---|
| 删 | `src/tunnel.ts` | 396 | 握手/重连交给 frpc |
| 删 | `src/upstream.ts` | 425 | 帧播放器不再需要 |
| 删 | `src/websocket.ts` | 149 | 不再自建 WS |
| 删 | `src/protocol.ts` | 503 | 协议副本消失 |
| 留 | `src/bind.ts` | 195 | 设备码授权不变 |
| **增** | `local-dsh-proxy` | ~250 | **目标机侧凭据持有者**：换 token、缓存、注入、剥 set-cookie、401 重换 |
| 增 | `frpc-supervisor` | ~400 | 写配置、守护进程、解析日志、`reload` |
| **删** | launch token 上报通道 | — | **不再需要**——token 不出目标机 |

> 与旧方案的关键差异：token 不再需要任何「上报」动作。既然凭据留在本机，就没有理由把等价于控制权的 token 送出去。

### 9.1 二进制分发（已实施）

**打包时获取、随包分发**，不提交进仓库：

| 项 | 实现 |
|---|---|
| 获取 | `dsh-plus/scripts/fetch-frpc.mjs`：从 frp 官方 release 下载 + **校验 `frp_sha256_checksums.txt`**，版本由脚本内 `FRP_VERSION` 单点固定（与 frps 必须一致） |
| 打包 | `build.mjs` 检测缺失即自动调用获取脚本；`files` 含 `assets/frpc/`；`prepack` 走 build，因此发不出「装完却起不了隧道」的包 |
| 内置平台 | darwin-arm64 / darwin-x64 / linux-x64 / linux-arm64（覆盖 DSH 的真实安装面） |
| 未内置平台 | 回退 `PATH`，并支持 `frpcPath` 指定；消息里给出可操作指引 |
| 仓库卫生 | `dsh-plus/assets/frpc/` 已 gitignore（约 61 MB） |

**查找顺序**（`resolveFrpcBinary`）：显式 `frpcPath` → 包内 `assets/frpc/<os>-<arch>/frpc` → `PATH`。

**实测**（§12 V40–V42）：`npm pack` 产出 24 MB 的包且含 4 个平台二进制；装入干净项目后路径解析正确、二进制可执行（`--version` 返回 0.71.1）；`DSH_PLUS_FRPC_DIR` 可覆盖。

---

## 10. 实施顺序（每步独立可验收）

### 进度：全部完成

| # | 动作 | 状态 | 验收标准 |
|---|---|---|---|
| 1 | frps 作为独立 service 进 compose；证书与 token 由部署注入 | ✅ **完成** | `docker compose config` 校验通过；`FRP_AUTH_TOKEN`/`FRP_HOOK_SECRET` 用 `:?` 强制非空；frps 不发布端口 |
| 2 | `/api/frp/hooks/<secret>` + 单测 | ✅ **完成（17 单测）** | 真实 frps + frpc 接入通过；错误设备密钥被拒；钩子异常 fail-closed |
| 3 | relay 侧 frp 适配器（剥前缀 / 丢 cookie / 流式 / WS 升级） | ✅ **完成（12 单测）** | HTTP 端到端 200；**WS 端到端 101 + 消息往返**（本地与真实 compose 双环境）；`Host` 改写；目标机收到 `cookie: null` |
| 4 | 插件侧 `frpc-supervisor` + `local-dsh-proxy` + 配置下发 | ✅ **完成（18 单测）** | 真实 frpc 被 supervisor 拉起并服务流量；**凭据代理注入 cookie、剥 set-cookie**；relay 下发配置可用 |
| 5 | 删除旧协议与注册表；relay/插件两侧收敛为 frp 唯一数据面 | ✅ **完成** | 删除 4013 行；两端 `check`/`test` 全绿；WS 与 HTTP 全链路复验通过 |

### 10.0 验收矩阵（最终）

| 验证环境 | HTTP | WS | 凭据不外泄 | 端口边界 |
|---|---|---|---|---|
| 本地直跑（frps + relay + 目标机） | ✅ 200 | ✅ 101 + 消息 | ✅ `cookie: null` | — |
| **真实 docker compose**（双容器） | ✅ 200 | ✅ `OPEN ok` + 消息 | ✅ 代理 `authed=true` | ✅ 宿主只见 app 端口 |
| **真实 DSH**（非替身） | ✅ 200 | ✅ mux `OPEN ok` | ✅ 无 `set-cookie` | — |

> **数据面只有 frp**：旧的 `FRP_DATA_PLANE` 开关已移除，自研隧道协议（`protocol`/`session`/`ws-frame`/`registry`/`dsh-session`）与插件侧对应实现全部删除。

### 10.1 已落地的文件

| 文件 | 作用 |
|---|---|
| `app/src/tunnel/frp-hooks.server.ts` | 钩子判定核心：来源/密钥校验、设备身份、命名空间策略、在线状态内存态 |
| `app/src/routes/api/frp/hooks.$secret.tsx` | 钩子端点（`Login`/`NewProxy`/`Ping`/`CloseProxy`） |
| `app/src/tunnel/frp-proxy.server.ts` | frp 转发适配器：剥前缀、`Host` 改写、丢 cookie、流式、**WS 升级桥接** |
| `app/src/tunnel/frp-config.server.ts` | frpc 配置生成（代理名/虚拟域名与钩子策略**同源**）与 TOML 序列化 |
| `app/src/tunnel/frp-bind.server.ts` | 绑定响应里的 frp 段（参数缺失时给原因，不阻断绑定） |
| `app/src/routes/api/tunnel/frp/config.tsx` | 按需下发 frp 配置（设备密钥认证） |
| `app/src/routes/api/tunnel/bind/poll.tsx` | 绑定成功时附带 frp 接入描述 |
| `app/server/middleware/tunnel.ts` | `FRP_DATA_PLANE=on` 时把 `/d/<id>/` 走 frp，否则回退旧隧道 |
| `app/server/routes/d/[id]/[...rest].ts` | WS 升级在 frp 数据面下走 frps（裸套接字桥接） |
| `app/src/services/tasks/tasks.server.ts` | 「隧道心跳落库」任务（每 30s 批量写） |
| `app/src/db/schema/tunnel-device.ts` | 新增 `frp_user` / `frp_proxy` 两列（迁移已生成） |
| `deploy/frps.toml` / `deploy/gen-frp-tls.sh` | frps 配置 + 自签证书生成脚本 |
| `docker-compose.yml` | frps 独立 service，不发布任何端口 |
| 插件 `frpc-supervisor.ts` | 写配置（0600/0700、原子替换）、拉起并守护 frpc、崩溃退避、保留 stderr 尾部 |
| 插件 `local-dsh-proxy.ts` | **凭据持有者**：换 token、缓存、注入 cookie、剥 set-cookie、401 重换、WS 升级转发 |

### 10.2 实现期修正的两处设计

| 原设计 | 实际问题 | 修正 |
|---|---|---|
| 钩子密钥走 `x-frp-hook-secret` 请求头 | **frps 的 `httpPlugins` 不支持自定义请求头**（配置结构只有 name/addr/path/ops，实测只发 host/user-agent/content-type/x-frp-reqid） | 改为**路径段**：`/api/frp/hooks/<secret>` |
| 密钥放在 `path` 的查询串里 | frps 暴力字符串拼接，`/x?s=1` 变成 `/x?s=1?op=Login`（畸形） | 同上，放路径段（实测原样保留） |

### 10.3 实现期踩到的第三个 `Host` 坑

转发用 `fetch` 时**undici 忽略自定义 `Host`**，frps 因选不到代理而回它自己的 404 页。已改用 `node:http` 的 `request`。这与 §12 V19（目标机侧换取 cookie）是同一根因，**在两条链路上各踩了一次**。

### 10.4 升级握手头必须先剥后补

relay 桥接 WS 时，若把 `connection` / `upgrade` 当逐跳头一并丢弃且**不主动补写**，出站请求退化成普通 GET——frps 回 200/426 而不是 101。

**症状极难定位**：relay 日志无异常（认证通过、转发成功），只有浏览器侧「一直连不上」。因此这两个头必须显式写出，且已加单测断言（见 §12 V35）。

### 10.5 排查中的教训：残留进程会伪装成实现缺陷

本轮 WS 验证曾反复出现 200/426，一度被误判为实现问题。真因是**上一个测试进程仍占用 8901/8902 端口**，新起的替身绑定失败（`EADDRINUSE`）而代理连到了旧进程。

**结论**：这类跨进程链路验证前必须显式清理端口并断言监听成功，否则失败现象与代码无关。

### 10.6 真实 docker compose 部署暴露的五处配置缺陷

**只有真正 `up -d` 才会暴露** —— 此前所有验证都基于「frps 与 app 在同一台机器 / 同一网络命名空间」的假设。

| # | 现象 | 根因 | 修正 |
|---|---|---|---|
| 1 | frps 容器**无限重启** | `frps.toml` 抄了 frp dev 分支示例里的 `metricsServer.*`，**v0.71.1 不存在**该字段 → `json: unknown field` → 退出 → `restart: unless-stopped` 让它循环 | 删掉；该版本指标由 `enablePrometheus` 挂在 webServer 上。**教训：别照抄 dev 分支示例** |
| 2 | 设备页全部 502 | app 的 `FRP_VHOST_HOST` 默认 `127.0.0.1`，但 frps 是**独立容器**，两者不共享 loopback | compose 显式传 `FRP_VHOST_HOST: frps` |
| 3 | app 仍连不上 frps:8080 | frps 的 `proxyBindAddr = "127.0.0.1"` 只监听**容器自己的** loopback | 改为 `0.0.0.0`；「永不对外」改由 compose 的 `expose`（无 `ports` 映射）保证 —— **已实测宿主 curl 不通** |
| 4 | frpc 反复报 `send Login request to plugin error` | 两个问题叠加：① compose **没给 frps 传** `FRP_HOOK_SECRET`，模板渲染成空密钥；② 钩子地址写死 `127.0.0.1:3000`，跨容器不可达 | ① frps 也传该变量；② `addr` 改为 `app:3000` |
| 5 | 钩子来源校验拒绝容器网段 | 原实现要求来源**必须是 loopback**，依据是「frps 与 relay 同容器」这个错误假设 | 放宽为「loopback 或私有网段」，安全由**路径密钥**承担（见 §11 R3） |

**共性**：`docs/08` 早期假设「frps 与应用同容器」（sidecar 形态），而 compose 用的是**独立 service**。差异不在代码而在**网络与配置**，因此单测与本地直跑都测不出来。

**以上五条已全部修复并复验**（真实 compose，见 §12 V44–V49）：两容器均健康、宿主只暴露 app 端口、完整链路 200。

**净变化**：relay −2.5k / plugin −1.4k / 新增 ~600，**净减约 2.8k 行**，并消失「两份协议必须 token 级同步」的跨仓约束。

---

## 11. 风险与对策

| # | 风险 | 对策 |
|---|---|---|
| R1 | `allowPorts` 未设 → 任意 frpc 可注册 tcp 代理占服务器端口（**实测成立**） | 固定为 `[]`；`NewProxy` 钩子再校验 `type=="http"` |
| R2 | `transport.tls.force=false`（默认）→ 明文接入 | 显式 `true`；frpc 侧 `useSystemCa=true` |
| R3 | 钩子端点成为匿名策略端点 | 只接受 loopback 来源 + 内部共享密钥头 |
| R4 | `locations` 不能做设备间强隔离（任何 host 都能命中） | 用 `customDomains: <id>.relay-internal` + 钩子校验域名归属 |
| R5 | frpc 二进制分发（体积 / 国内下载） | 主流两平台内置；其余下载 + sha256 校验；支持预装路径 |
| R6 | 配置热更 | 设备表变更后写新 `frpc.toml` + `frpc reload`，不重启 |
| R7 | 7443 在部分网络被封 | 默认走 `websocket` 承载 + 443，不依赖新端口 |
| R8 | frps 单点 | 与 relay 同生命周期；`restart: unless-stopped` + 健康检查 |
| R9 | ~~钩子失败时的行为未验证~~ → **已实测：fail-closed**（500 / 非 JSON / 永不响应 一律拒绝接入，等待约 10s） | 方向正确，无需改动；见 §6.1 |
| R9b | **`loginFailExit` 默认 `true`** → relay 每次重启都让隧道僵死到人工重启（**实测**） | frpc 显式设 `loginFailExit = false`；吊销改由「钩子持续拒绝 + 管理端显式断开」承担（见 §6.1） |
| R10 | `/~!frp` 路径固定（frp 源码写死），是唯一免 relay 认证的入口 | 仅放行 WS 升级 + 精确匹配；其他请求 404（见 §5.3 C1） |
| R11 | 边缘终结 TLS，frpc→frps 段容器内明文 | frpc `useSystemCa=true` 校验边缘；容器内私网 + `auth.token`（§5.3 C2） |
| R12 | 加 CDN/WAF 后忘记给 `/~!frp` 放行 | 写入部署 checklist 与 §5.3 C3 |
| R13 | 目标机本地代理换取 cookie 时 **`fetch` 忽略自定义 `Host`** → authority 不一致 → 全量 401 | 换取必须用 `http.request` 显式设 `Host`（**实测踩过**，见 §12 V19） |
| R14 | 目标机本地代理若把 `set-cookie` 透出，会把凭据暴露给浏览器 | 上游 `set-cookie` 一律剥除（含清空指令） |

---

## 12. 实测证据（frp v0.71.1，本地）

| # | 验证项 | 结果 |
|---|---|---|
| V1 | `locations=["/d/<id>/"]` 前缀路由，路径**不剥** | ✅ |
| V2 | 两台设备共用同一域名、不同 locations | ✅ 各自 200，互不干扰 |
| V3 | 未知前缀 | ✅ frp 404 |
| V4 | WS 升级走 `http` 代理 | ✅ 101 + 消息往返 |
| V5 | `Host` 默认行为 | ✅ 原样透传 |
| V6 | `hostHeaderRewrite` | ✅ HTTP 与 WS 都生效 |
| V7 | 域名+location 重复注册 | ✅ `router config conflict`，拒绝启动 |
| V8 | 错误 `auth.token` | ✅ 拒绝登录，**且不触发 Login 钩子** |
| V9 | `Login` 钩子收到 `metas.deviceId/deviceKey` | ✅ |
| V10 | 钩子 reject 的效果 | ✅ frpc 收到原因并停止重连 |
| V11 | `allowPorts=[]` + tcp 代理 | ✅ `proxy type not allowed by relay policy` |
| V12 | `NewProxy` 拒绝后代理确实不存在 | ✅ vhost 404 |
| V13 | 端口分离绑定 | ✅ `*:7443` / `127.0.0.1:8080` |
| V14 | `transport.protocol="websocket"` 承载 | ✅ 正常登录并建代理 |
| V15 | TLS + `trustedCaFile` 固定，经 TCP 透传 | ✅ 登录成功、代理可用 |
| V16 | `tls.force=true` 下明文客户端 | ✅ `EOF` 被拒 |

| V17 | 单域名 + 精确 `/~!frp` 分流 | ✅ frpc 登录成功、代理可用；浏览器路径 404 走 relay |
| V18 | 目标机侧持有凭据，relay 全程无凭据 | ✅ req1–3 全 200；浏览器 `set-cookie` 为 none |
| V19 | **`fetch` 会忽略自定义 `Host` 头** | ⚠️ 首次实测 401：undici 用 `127.0.0.1:8910` 计算 authority，与转发的 `relay.example.com` 哈希不一致。**换取必须用 `http.request` 并显式设 `Host`** |
| V20 | SNI 路由分流（子域变体，已放弃） | ✅ TLS 端到端；错误 SNI 被丢弃 |
| V21 | 钩子返回 500 / 非 JSON | ✅ fail-closed：`send Login request to plugin error`，代理 404 |
| V22 | 钩子永不响应 / 30s 慢响应 | ✅ fail-closed：约 **10s** 后 `i/o deadline reached` |
| V23 | `loginFailExit=true`（默认）被拒后行为 | ⚠️ **frpc 进程退出、不再重试** → relay 重启即造成隧道僵死 |
| V24 | `loginFailExit=false` 恢复能力 | ✅ 钩子 500 期间进程存活、每 ~4.4s 重试；钩子恢复后自动 `login success` + 代理 200 |
| V25 | 钩子调用次数 | ✅ 仅 `Login`/`NewProxy` 各 1 次（非高频）；`Ping` 按心跳频率 |
| V26 | frps `httpPlugins` 是否支持自定义请求头 | ❌ **不支持**（结构只有 name/addr/path/ops；实发头仅 host/user-agent/content-type/x-frp-reqid）→ 密钥只能走 path |
| V27 | 钩子 path 的查询串行为 | ⚠️ frps 暴力拼接：`/x?s=1` → `/x?s=1?op=Login`；**路径段原样保留** |
| V28 | 真实 frps + frpc 经 relay 钩子接入 | ✅ `login to server success` + `start proxy success` |
| V29 | 错误设备密钥 | ✅ frpc 收到 `device credential rejected` 并持续重试（`loginFailExit=false`）；代理不存在（404） |
| V30 | relay → frps 转发（`fetch` vs `node:http`） | ⚠️ `fetch` 忽略 `Host` → frps 404；**改 `node:http` 后 200** |
| V31 | 端到端断言的三个属性 | ✅ 200 + `host=relay.example.com` + **`cookie: null`**（admin_token 未到目标机）|
| V32 | frpc 是否保留 `connection: Upgrade` / `upgrade: websocket` | ✅ **完整保留**，目标机侧确实收到升级请求 |
| V33 | 凭据代理的 WS 升级 | ✅ 101 + cookie 注入（DSH 侧 `authed=true`）；`set-cookie` 不外泄 |
| V34 | relay WS 桥接全链路 | ✅ `OPEN ok` + `MSG {"hello":"from-dsh","host":"relay.example.com"}` |
| V35 | 桥接缺少握手头时的行为 | ⚠️ 退化成普通 GET → frps 回 200/426；**必须显式补写两个头**（已加单测断言） |
| V36 | frpc supervisor 真实进程 | ✅ 拉起真实 frpc 并服务流量（`start proxy success` + 探针 200）；配置 0600/目录 0700 |
| V37 | relay 下发配置可直接使用 | ✅ 取回的 TOML 仅替换端口即可启动并接入 |
| V38 | 同一 deviceId 多实例并发接入（A1） | ✅ 第二个实例被 frps 以 `proxy already exists` 拒绝；**第一个实例继续在线**（旧实现是静默互抢、随机 401） |
| V39 | 钩子密钥放在路径段而非查询串 | ✅ 路径段原样保留；查询串会被 frps 拼成 `/x?s=1?op=Login` |
| V40 | `npm pack` 是否含 frpc | ✅ 24 MB 包内含 4 个平台二进制 + 校验通过 |
| V41 | 装入干净项目后的路径解析 | ✅ `assets/frpc/<os>-<arch>/frpc` 解析正确，二进制可执行（`0.71.1`） |
| V42 | 缺少二进制时的行为 | ✅ 插件报出可操作指引（不崩溃）；`DSH_PLUS_FRPC_DIR` 可覆盖 |
| V43 | **真实 DSH** 经凭据代理 | ✅ 换取 cookie → 首页 200（无 `dsh-auth` 外泄）→ `/api/remote.mux` **OPEN ok** |
| V44 | 真实 `docker compose up -d` 两容器健康 | ✅ app healthy、frps 稳定运行（修完 §10.6 #1 后） |
| V45 | 端口暴露面 | ✅ 宿主只见 app 的 3300；frps 的 7443/8080 **无 ports 映射**，宿主 curl 不通 |
| V46 | frps 容器内监听 | ✅ `:::7443`（frpc 接入）、`:::8080`（vhost，仅 compose 网络内可达） |
| V47 | compose 强制非空 | ✅ 缺 `FRP_HOOK_SECRET`/`FRP_AUTH_TOKEN` 时 `docker compose config` 直接失败 |
| V48 | 容器内真实 frpc 接入 | ✅ `login to server success` + `start proxy success`（TLS + CA 固定 + 钩子授权） |
| V49 | **部署形态全链路（HTTP）** | ✅ 带 `admin_token` 访问 `/d/<id>/api/probe` → **200** + `{"host":"relay.example.com"}`；未登录 **302** |
| V50 | **部署形态全链路（WS）** | ✅ `OPEN ok` + `MSG {"hello":"deploy-ws","host":"relay.example.com"}`；凭据代理 `exchanged cookie` + `WS-UPGRADE authed=true` |
| V51 | 凭据代理的绑定地址 | ⚠️ 硬编码 `127.0.0.1`（**设计约束**，非缺陷）：代理只为「与 DSH 同机」而存在，因此必须同进程空间/同容器。跨容器部署时它应与目标机同容器，而 frpc 的 `localIP` 指向 `127.0.0.1` |
| V52 | **tcpMux 默认值陷阱（本轮根因）** | ⚠️ `transport.tcpMux` 默认 **true** 时，frp 把 `heartbeatInterval`/`heartbeatTimeout` 设为 **-1**，frpc **永不发 `msg.Ping`** → `Ping` 钩子零到达 → 设备在 90s 窗口后一律判离线（页面 503、界面一直「重新连接中」）。探针抓 70s 实测：`Login` ✓ `NewProxy` ✓ `Ping` ✗ |
| V53 | 两端都关 tcpMux | ✅ `Ping` 每 30s 准时到达（连续 3 次间隔 30s），心跳年龄在 6–31s 间规律重置 |
| V54 | 只关一端 | ❌ TLS/多路复用协商阶段直接 `EOF` —— **两端必须一起关** |

**二进制体积**：`frpc` 15.1 MB（darwin-arm64）/ 16.9 MB（linux-amd64），gzip 后 5.8 / 6.4 MB；`frps` 18.8 / 20.7 MB（gzip 7.0 / 7.7 MB）。

---

## 13. 改造前的缺陷：现状与处置

### A1 · 同一 deviceId 多实例互抢 —— ✅ 已随架构解决（实测）

**改造前的症状**：`rememberToken` 假设「一个 deviceId = 一个 DSH 进程」，而插件配置是
进程级的；同一台机器开两个 DSH 实例会用同一把 deviceKey 各连一条隧道，relay 侧按
deviceId 覆盖 token 并 `sessions.delete()`，导致两个实例的页面**随机 401**，且无日志可查。

**现在为什么消失**：两处根因都不在了——

1. **凭据不再按 deviceId 集中存放**：每台机器自己的 `local-dsh-proxy` 持有本进程凭据，
   relay 不再参与，因此不存在「互相覆盖 cookie」。
2. **代理名冲突由 frps 显式拒绝**：两个实例推导出同一个代理名 `d-<deviceId>`，
   第二个实例被 frps 以 `proxy already exists` 拒绝，**第一个实例不受影响**。

**实测（§12 V38）**：

```
A 接入 → login to server success + start proxy success
B 接入（同身份、不同实例）→ login success，但 start error: proxy [...] already exists
A 之后 → 仍持有代理、继续服务（未被踢掉）
```

**残余语义**：同一台机器同时开启多个 DSH 实例时，只有**先接入的那个**能通过 relay 被访问；
后接入的会持续重试（`loginFailExit=false`）并在日志里看到明确原因。这是显式且可解释的行为，
比改造前的随机 401 好得多。真正「一台设备多个入口」需要让每个实例占用独立代理名，
那属于产品决策，当前不做。

### A2 · token 写进 frpc 配置的约束 —— ✅ 已消除

launch token 等价于目标机控制权。凭据改由目标机侧持有后**不再需要上报**，
它既不出现在 HTTP 传输里，也不进 `metadatas`；`frpc.toml` 里只有设备密钥（它本来就必须
存在目标机上，且 relay 侧只存哈希）。

---

## 14. 已知限制（记录，非缺陷）

> 编号用 **K**，避免与 §2 的分层编号 L1/L2/L3 混淆。

| # | 限制 | 原因与现状 |
|---|---|---|
| K1 | 管理端「立即断开」是**清空在线状态**，不是物理断连 | 查过 frps 管理 API：`DELETE /api/proxies` **只清理离线代理**（`status=offline`），没有「按名字断开在线客户端」的端点。当前效果是「立即切断访问」（下次请求 503）；要真正阻止重连应走**吊销设备**（`Login` 钩子会持续拒绝） |
| K2 | 同一台机器多 DSH 实例只有先接入的可被访问 | 代理名固定为 `d-<deviceId>`，第二个实例被 frps 拒绝（见 §13 A1）。要支持多入口需让每实例占独立代理名，属产品决策 |
| K3 | 未内置的平台需自带 frpc | 只打包 darwin/linux 的 arm64+x64（覆盖 DSH 真实安装面）；其他平台回退 `PATH` 或 `frpcPath`，消息里给出指引 |
| K5 | 在线状态依赖应用层心跳 | `Ping` 钩子是 relay 唯一的心跳来源，而它要求两端都关 `transport.tcpMux`（默认开）。这是个**必须显式配置才能工作**的隐式依赖，已在 `frps.toml` / `dev.toml` / 配置生成器三处固化，并加测试守护 |
| K4 | 凭据代理只监听 `127.0.0.1` | 它代表「本机 DSH 的凭据持有者」，与 DSH 同进程空间才有意义；部署时须与目标机同容器，frpc 的 `localIP` 用 `127.0.0.1`（见 §12 V51） |
