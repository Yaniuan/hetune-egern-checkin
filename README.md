# 河图 Egern 每日签到模块

这个模块面向 `hetune.top` 会员中心的每日签到。它会在 Egern 的 HTTPS MITM 流量中保存河图的 Cookie、Bearer 访问令牌和刷新令牌，然后按 Cron 调用：

```text
POST https://hetune.top/api/v1/hetu/member/checkin
```

当前河图网页实际使用浏览器 `localStorage` 中的 `auth_token` / `refresh_token` 生成 `Authorization: Bearer ...` 请求头，因此只抓 Cookie 不足以维持登录态。本模块保留 Cookie 抓取，同时捕获和刷新 Bearer 令牌。

## 安装

在 Egern 中添加模块 URL：

```text
https://raw.githubusercontent.com/Yaniuan/hetune-egern-checkin/main/hetune-checkin.yaml
```

模块和脚本托管在公开仓库中，只有不含个人凭据的代码会公开。

## 文件

- `hetune-checkin.yaml`：Egern 模块配置。
- `hetune-checkin.js`：捕获登录态和执行签到的脚本。

## 使用

1. 确认 Egern 已配置并信任 MITM 证书。模块会声明 `hetune.top` 的 MITM 主机名。
2. 在 Egern 中启用模块。
3. 在 Egern MITM 生效时登录一次河图，模块会从登录响应和后续请求捕获访问令牌、刷新令牌及 Cookie。捕获到访问令牌和刷新令牌后，Egern 会弹出“河图登录态抓取完成”通知。请允许 Egern 发送通知。若不想退出当前登录，也可以打开会员页；访问令牌会被捕获，但刷新令牌需等到网站下一次自动刷新时才能捕获，捕获完整后同样会提示。
4. 默认每天 08:00 按设备本地时间签到。需要修改时间时，在模块参数中把 `CHECKIN_CRON` 改为标准五字段 Cron，例如 `30 9 * * *`。

模块通过 GitHub Raw 加载脚本，因此需要保持仓库公开，或自行改成本地脚本路径。

## 说明

- 模块不会执行登录、读取账号密码或绕过验证码，只复用当前设备已经建立的登录态。
- 令牌和 Cookie 只写入 Egern 的脚本持久化存储，不写入仓库。
- 每轮完整登录仅提示一次；普通令牌刷新不会重复弹出。
- 若刷新令牌失效，打开会员页重新登录一次即可重新捕获。
- 站点接口或认证方式变化时，签到可能需要同步调整。
