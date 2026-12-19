**English** | [中文](#chinese)

<a id="top"></a>

# WebRTC Signaling

A production-style WebRTC signaling service written in Go. It focuses on the backend pieces that a minimal demo usually skips: JWT authentication, room roles, Redis horizontal scaling, metrics, structured logs, and deployment. It is still a practice project, not a hosted product.

It pairs with [webrtc-call](https://github.com/holtwood-projects/webrtc-call), a browser-side calling client.

![Demo room with two peers](docs/screenshot-demo-browser.png)

## What it does

- WebSocket signaling for rooms, SDP negotiation, ICE candidates, chat, mute control, and leave events
- JWT join tokens with viewer / speaker / moderator roles
- Room capacity limits and automatic cleanup of empty rooms
- Local-first message routing with Redis Pub/Sub fallback for multi-node deployments
- Prometheus metrics, zap JSON logs, request IDs, rate limiting, CORS checks, and security headers
- `/healthz`, `/readyz`, graceful shutdown, and a non-root Docker image

The boundaries matter:

- It is signaling only. Media is peer-to-peer and never passes through this service.
- STUN is provided, but there is no built-in TURN relay.
- There is no user system. Join tokens are issued manually through the admin API.
- `web/` is only a single-file demo UI.
- The Redis path is tested, but the service has not been load-tested as a real large cluster.

## Run locally

Requires Go 1.22 or newer.

```bash
export SIGNAL_JWT_SECRET="change-me-to-a-long-random-secret"
export SIGNAL_ADMIN_KEY="$(openssl rand -hex 16)"
make run
```

Open <http://localhost:8080/demo>. Enter a room name, nickname, and the same admin key; the demo uses that key to request a join token. Without `SIGNAL_ADMIN_KEY`, token issuing is disabled and the demo cannot connect.

For a Redis-backed multi-instance setup:

```bash
export SIGNAL_JWT_SECRET="change-me-to-a-long-random-secret"
cd docker && docker compose up --build
```

## Deploy

The compose file starts the service and Redis:

```bash
cd docker
SIGNAL_JWT_SECRET="$(openssl rand -hex 32)" \
SIGNAL_ADMIN_KEY="$(openssl rand -hex 16)" \
docker compose up -d --build
```

The container listens on port 8080 internally; `SIGNAL_PORT` controls the host port. Put HTTPS in front of it and make sure the proxy forwards WebSocket upgrades. With Caddy:

```caddy
rtc.example.com {
    reverse_proxy 127.0.0.1:8080
}
```

Also set `SIGNAL_ALLOWED_ORIGINS` to the real frontend origin. Keep `SIGNAL_ADMIN_KEY` private: whoever has it can issue join tokens.

Example room and token creation:

```bash
curl -X POST https://rtc.example.com/api/v1/rooms \
  -H "Content-Type: application/json" \
  -d '{"id":"standup","maxParticipants":8}'

curl -X POST https://rtc.example.com/api/v1/rooms/standup/join-token \
  -H "X-Admin-Key: $SIGNAL_ADMIN_KEY" \
  -H "Content-Type: application/json" \
  -d '{"userId":"alice","displayName":"Alice","role":"speaker","ttlSeconds":3600}'
```

## Configuration

| Variable | Default | Meaning |
| --- | --- | --- |
| `SIGNAL_JWT_SECRET` | — | JWT signing secret, required |
| `SIGNAL_ADDR` | `:8080` | listen address inside the process |
| `SIGNAL_LOG_LEVEL` | `info` | log level |
| `SIGNAL_ADMIN_KEY` | — | admin key used to issue join tokens |
| `SIGNAL_ALLOWED_ORIGINS` | — | comma-separated Origin allowlist |
| `SIGNAL_REDIS_ADDR` | — | Redis address; enables multi-node routing when set |
| `SIGNAL_STUN` | `stun:stun.l.google.com:19302` | STUN server list |

## API

Room and ICE endpoints are under `/api/v1`; probes and metrics are exposed at the server root:

| Method | Path | Purpose |
| --- | --- | --- |
| `POST` | `/rooms` | create a room |
| `GET` | `/rooms/{id}` | query a room |
| `POST` | `/rooms/{id}/join-token` | issue a join token; requires `X-Admin-Key` |
| `GET` | `/ice-servers` | ICE server configuration |
| `GET` | `/healthz` | liveness probe |
| `GET` | `/readyz` | readiness probe, including Redis |
| `GET` | `/metrics` | Prometheus metrics |

WebSocket clients connect to `/ws/v1?token=<JWT>` and send `join` first. Messages use a common envelope:

```json
{ "id": "uuid", "version": "v1", "type": "offer", "roomId": "standup", "to": "peer-b", "from": "peer-a", "ts": 1707800000000, "payload": {} }
```

Client message types are `join`, `offer`, `answer`, `trickle`, `chat`, `mute`, `unmute`, and `leave`. The server sends `joined` after a successful join, broadcasts `participant-joined` / `participant-left`, forwards signaling and chat messages, and reports failures as `error`. The role inside the JWT is authoritative; a join payload cannot grant itself more permission. Missing or invalid WebSocket tokens are rejected with HTTP 401 before the upgrade; once connected, protocol failures are returned as `error` envelopes. Across REST and WebSocket errors, the codes are:

| Error code | Meaning |
| --- | --- |
| 2001 | invalid message format |
| 2002 | admin authentication failed, or token issuance is disabled |
| 2003 | insufficient permission |
| 2004 | room does not exist |
| 2006 | unsupported message type |
| 2007 | rate limit exceeded |
| 2010 | invalid state or room is full |
| 3000 | internal server error |

## Development

```bash
make run
make build
make test    # includes -race
make vet
make fmt
```

The main implementation is under `internal/httpapi/`, with authentication in `internal/auth/`, room lifecycle in `internal/room/`, and metrics in `internal/observability/`.

## License

[MIT](LICENSE)

---

<a id="chinese"></a>
[English](#top) | **中文**

# WebRTC Signaling

一个用 Go 写的生产风格 WebRTC 信令服务。它重点练习极简 Demo 通常没有的后端部分：JWT 认证、房间角色、Redis 水平扩展、指标、结构化日志和部署。它仍是个人练习项目，不是现成的云产品。

姊妹项目是浏览器端通话客户端 [webrtc-call](https://github.com/holtwood-projects/webrtc-call)。

![双端加入房间的演示界面](docs/screenshot-demo-browser.png)

## 能做什么

- 用 WebSocket 处理房间、SDP 协商、ICE candidate、聊天、静音控制和离开事件
- 使用 JWT join token，支持 viewer / speaker / moderator 三种角色
- 房间人数上限和空房自动清理
- 本地优先的消息路由；配置 Redis Pub/Sub 后可跨节点转发
- Prometheus 指标、zap JSON 日志、Request-ID、限流、CORS 检查和安全响应头
- `/healthz`、`/readyz`、优雅关闭和非 root Docker 镜像

边界需要说清楚：

- 只做信令。媒体流在浏览器间 P2P 直连，不经过这个服务。
- 提供 STUN，但没有内置 TURN 中继。
- 没有用户系统，join token 需要通过管理 API 手动签发。
- `web/` 只是单文件演示界面，不是生产 UI。
- Redis 路径有测试，但没有作为真实大集群做过负载验证。

## 本地运行

需要 Go 1.22 或更高版本。

```bash
export SIGNAL_JWT_SECRET="change-me-to-a-long-random-secret"
export SIGNAL_ADMIN_KEY="$(openssl rand -hex 16)"
make run
```

打开 <http://localhost:8080/demo>，输入房间名、昵称和同一个 admin key；Demo 会用它申请 join token。没有设置 `SIGNAL_ADMIN_KEY` 时，服务端不会签发 token，Demo 也无法连接。

Redis 多实例方式：

```bash
export SIGNAL_JWT_SECRET="change-me-to-a-long-random-secret"
cd docker && docker compose up --build
```

## 部署

compose 文件会启动服务和 Redis：

```bash
cd docker
SIGNAL_JWT_SECRET="$(openssl rand -hex 32)" \
SIGNAL_ADMIN_KEY="$(openssl rand -hex 16)" \
docker compose up -d --build
```

容器内部监听 8080，`SIGNAL_PORT` 控制宿主机映射端口。对外使用时请在前面加 HTTPS，并确认代理会转发 WebSocket Upgrade。Caddy 示例：

```caddy
rtc.example.com {
    reverse_proxy 127.0.0.1:8080
}
```

同时把 `SIGNAL_ALLOWED_ORIGINS` 设置为真实前端来源。`SIGNAL_ADMIN_KEY` 必须保密，因为拿到它就能签发 join token。

创建房间并签发 token 的示例：

```bash
curl -X POST https://rtc.example.com/api/v1/rooms \
  -H "Content-Type: application/json" \
  -d '{"id":"standup","maxParticipants":8}'

curl -X POST https://rtc.example.com/api/v1/rooms/standup/join-token \
  -H "X-Admin-Key: $SIGNAL_ADMIN_KEY" \
  -H "Content-Type: application/json" \
  -d '{"userId":"alice","displayName":"Alice","role":"speaker","ttlSeconds":3600}'
```

## 配置

| 变量 | 默认值 | 含义 |
| --- | --- | --- |
| `SIGNAL_JWT_SECRET` | — | JWT 签名密钥，必填 |
| `SIGNAL_ADDR` | `:8080` | 进程监听地址 |
| `SIGNAL_LOG_LEVEL` | `info` | 日志级别 |
| `SIGNAL_ADMIN_KEY` | — | 签发 join token 的管理密钥 |
| `SIGNAL_ALLOWED_ORIGINS` | — | 逗号分隔的 Origin 白名单 |
| `SIGNAL_REDIS_ADDR` | — | Redis 地址；设置后启用多节点路由 |
| `SIGNAL_STUN` | `stun:stun.l.google.com:19302` | STUN 服务器列表 |

## API

房间和 ICE 接口在 `/api/v1` 下；探针和指标暴露在服务根路径：

| 方法 | 路径 | 用途 |
| --- | --- | --- |
| `POST` | `/rooms` | 创建房间 |
| `GET` | `/rooms/{id}` | 查询房间 |
| `POST` | `/rooms/{id}/join-token` | 签发 join token，需要 `X-Admin-Key` |
| `GET` | `/ice-servers` | ICE 服务器配置 |
| `GET` | `/healthz` | 存活探针 |
| `GET` | `/readyz` | 就绪探针，包括 Redis |
| `GET` | `/metrics` | Prometheus 指标 |

WebSocket 客户端连接 `/ws/v1?token=<JWT>`，连接后先发送 `join`。消息使用统一信封：

```json
{ "id": "uuid", "version": "v1", "type": "offer", "roomId": "standup", "to": "peer-b", "from": "peer-a", "ts": 1707800000000, "payload": {} }
```

客户端消息类型包括 `join`、`offer`、`answer`、`trickle`、`chat`、`mute`、`unmute` 和 `leave`。加入成功后服务端返回 `joined`，并向房间广播 `participant-joined` / `participant-left`；信令和聊天消息会被转发，失败时返回 `error`。权限以 JWT 里的角色为准，join payload 不能自行提权。WebSocket token 缺失或无效时，连接会在升级前直接返回 HTTP 401；连接建立后的协议失败会以 `error` 信封返回。REST 和 WebSocket 错误码含义如下：

| 错误码 | 含义 |
| --- | --- |
| 2001 | 消息格式错误 |
| 2002 | 管理认证失败，或 token 签发未启用 |
| 2003 | 权限不足 |
| 2004 | 房间不存在 |
| 2006 | 不支持的消息类型 |
| 2007 | 触发限流 |
| 2010 | 状态异常或房间已满 |
| 3000 | 服务端内部错误 |

## 开发

```bash
make run
make build
make test    # 带 -race
make vet
make fmt
```

主要实现位于 `internal/httpapi/`；认证在 `internal/auth/`，房间生命周期在 `internal/room/`，指标在 `internal/observability/`。

## 许可证

[MIT](LICENSE)
