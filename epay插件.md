# epay 商户插件对接

> V免签 Fox 提供 epay（易支付）商户插件 `vmqfox_plugin.php`，使用 **v2 HMAC-SHA-256** 签名。插件同时提供异步 `notify` 与同步 `return` 回调。

## 一、安装插件

1. 在 epay 站点 `plugins/` 目录下新建 `vmqfox/` 文件夹，放入 `vmqfox_plugin.php`（目录名必须与插件名 `vmqfox` 一致）。
2. 登录 epay 管理后台 → 支付通道 → 刷新插件列表，即可看到「V免签Fox」。
3. 新建/编辑通道，支持类型：**支付宝（alipay）** 与 **微信（wxpay）**（后端仅支持这两类，type 分别为 2 与 1）。

## 二、通道参数填写

| 字段 | 对应插件输入 | 填写要求 |
| :--- | :--- | :--- |
| 接口地址 | `appurl` | 买家浏览器可达的 vmqfox 公网地址，**必须以 `http://` 或 `https://` 开头、以 `/` 结尾**，例如 `https://pay.example.com/`。填 `127.0.0.1` 买家必然打不开。 |
| 商户ID | `appid` | 后端不校验具体值，随便填即可（占位）。 |
| 通讯密钥 | `appkey` | **必须与 vmqfox 后台「系统设置 → 通讯密钥」完全一致**，是 v2 HMAC 的密钥。用强随机值。 |

## 三、签名机制（v2）

- 通讯密钥作为 HMAC-SHA-256 密钥，**不再拼入明文**；结果取 64 位小写 hex，服务端常量时间比较。
- **建单**签名域覆盖 `notifyUrl` 与 `returnUrl`，使回调/回跳地址无法在传输途中被改写。
- 建单通过 **POST 表单**提交，签名、金额、回调地址不进入浏览器地址栏与访问日志。
- 异步与同步回调共用一套校验逻辑（`payId&param&type&price&reallyPrice`）。

canonical 串细节见[签名协议 v2](签名协议v2)。

## 四、回调地址与常见坑

epay 后台「网站 URL / 本地 URL」务必填**最终 https 地址**：

> ⚠️ 回调客户端**不跟随 3xx**。若本地 URL 是 http 而站点 301 跳 https，通知会被判定失败并反复重试，订单卡在未支付。

| 症状 | 根因 | 处理 |
| :--- | :--- | :--- |
| 买家卡在「正在跳转到支付页面...」 | `VMQ_FRONTEND_URL` 残留占位符或非法地址 | 改为买家可达公网地址，见[Docker 部署](docker一键部署)警告 |
| 订单永远停在未支付、后台无到账 | epay 与 vmqfox 同机/内网，回调被 SSRF 防护拦截 | 把 epay 内网地址加入 `VMQ_NOTIFY_ALLOW_CIDR` |
| 通知反复重试 | 本地 URL 为 http，站点 301 跳 https | epay 本地 URL 直接填 https |
| 建单报「检测到已废弃的 v1 签名」 | 用了旧版插件/SDK | 升级到 v2 插件（本仓库配套版本） |
| 回调报 `error_sign` / 签名校验失败 | 两端通讯密钥不一致 | 核对 epay `appkey` 与 vmqfox「通讯密钥」 |

## 五、安全加固（epay 侧）

- 确认 epay 的 nginx 对 `location ^~ /plugins` 与 `/includes` 生效 `deny all`，防止插件源码与密钥被直接下载。
- 把 `plugins/` 目录下的 `*.bak` 备份文件移出 web 根目录（备份里同样含明文密钥配置逻辑）。
- 若自建反代，搬运 access log 脱敏 map，避免 `publicToken` 明文落盘，见[反向代理与 HTTPS](反向代理与HTTPS)。

## 六、其它发卡系统插件

历史 zfaka / 独角数卡 / 异次元发卡插件页仍保留在侧栏，但**当前后端仅保证 epay 插件为 v2 签名**；其余插件若仍使用 v1 MD5 签名将无法建单，需按 v2 协议自行改造后再启用。
