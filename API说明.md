# API 说明

> 所有响应统一 PHP 兼容信封 `{code, msg, data}`。管理端接口需 `Authorization: Bearer <JWT>`；建单与监控端需 v2 签名；匿名收银台读取以 `publicToken` 作持有式凭据。

## 1. 健康与就绪（不需鉴权）

| 端点 | 说明 |
| :--- | :--- |
| `GET /health` | 进程存活，返回 `healthy` |
| `GET /ready` | 数据库连通，返回 `ready` |

## 2. 管理端 API（需 JWT）

**认证**
- `POST /api/auth/login` — 用户名/密码换取 Token
- `POST /api/auth/logout` — 退出

**管理员与菜单**
- `GET /api/user/info` · `GET /api/user/list` · `GET /api/menu`

**订单管理**
- `GET /api/order/list` — 分页查询
- `GET /api/order/detail/:id` — 详情
- `POST /api/order/close/:id` — 手动关闭 Pending 订单（自动释锁）
- `DELETE /api/order/:id` — 物理删除（Pending 级联释锁）
- `POST /api/order/expired` — 批量关闭超时 Pending 订单
- `DELETE /api/order/expired` — 物理删除所有超时未付/已关闭订单
- `DELETE /api/order/last` — 清理 24 小时前归档旧订单
- `POST /api/order/reissue/:id` — 人工补单（事务内强制置已支付、释锁、压入重签通知）

**系统配置**
- `GET /api/config/settings` — 读取收款配置、有效期、区分额度方式等
- `POST /api/config/settings`（别名 `POST /api/config/save`）— 保存全局配置与管理员密码
- `GET /api/config/monitor` — 读取监控心跳状态（`jkstate`/`lastheart`/`lastpay`）
- `POST /api/config/monitor` — 手动覆盖 `jkstate`（是状态非开关，会被心跳自动纠正，仅兼容旧客户端）

## 3. 公共支付网关（买家/商户侧）

| 端点 | 说明 |
| :--- | :--- |
| `POST /api/order/create` | 建单：验签→匹配二维码→占用价格锁；响应 `publicToken` 是唯一匿名收银台凭据。`isHtml=1` 时返回带 CSP nonce 的自动跳转页 |
| `GET /api/order/get/:publicToken` | 收银台展示参数；只接受 64 位令牌，不含内部订单号/回调地址/透传参数 |
| `GET /api/order/check/:publicToken` | 轮询状态；只返回状态与剩余时间，不下发回跳地址 |
| `GET /api/order/return-url/:publicToken` | 支付成功后才返回服务端签名的回跳地址 |
| `GET /api/qrcode/generate` | 收款链接极速生成 PNG（`image/png`） |

> 公开 `get`/`check`/`return-url` **不兼容旧 `orderId`**；无效格式与不存在令牌均返回一致的「订单不存在」响应，避免枚举探测。

## 4. 监控端协议（App 侧，需 v2 签名）

| 端点 | 说明 |
| :--- | :--- |
| `ANY /api/monitor/heart` | 心跳同步，更新 `lastheart` 并置 `jkstate=1` |
| `ANY /api/monitor/push` | 到账推送，核销订单、释放金额锁、压入 Outbox 异步回调商户 |

## 5. 静态资源与缓存

- `GET /`、`GET /index.html` — 嵌入式前端（hash 路由），`Cache-Control: no-cache`
- `GET /assets/*` — 带内容哈希的静态资源，`Cache-Control: public, max-age=31536000, immutable`

## 6. 限流

进程内固定窗口，按客户端 IP（`/order/get` 等还叠加按 `publicToken` 维度）。各端点额度与窗口见[安全注意事项](安全注意事项)与 `env.production.example`。置于反代后须配 `VMQ_TRUSTED_PROXY_CIDR`，否则全站共享限流桶。

完整端点契约与签名以仓库 `README.md` 为准。
