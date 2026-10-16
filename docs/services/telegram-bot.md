# Telegram Bot 服务介绍

> 更新时间：2026-10-16

Telegram Bot 是 Dujiao-Next 的独立扩展功能，用于把站点能力延伸到 Telegram 场景，适合需要私域触达、消息通知、快捷入口和运营群发的站点。

> 注意：这里介绍的是独立的 Telegram Bot 功能，不是系统设置中的 Telegram 登录配置。

## 1. 售价与服务周期

- 售价：`288USDT` / 一次性授权
- 服务周期：一次性授权
- 更新支持：一次性授权，支持持续更新、功能迭代与版本升级

## 2. 适合什么场景

- 希望把用户触达从网页扩展到 Telegram
- 希望用户直接在 Telegram 内完成浏览、下单、支付和收货
- 需要用 Bot 承接欢迎消息、快捷菜单和常用入口
- 需要面向 Telegram 用户做活动通知、营销消息和运营群发
- 需要独立查看 Bot 服务连接状态、授权状态和配置同步情况

## 3. 用户端功能（Telegram 内）

### 3.1 主页、帮助与语言

- 发送 `/start` 打开商店主页，展示封面图、简介、欢迎语，以及钱包余额、已完成订单数和累计消费
- 发送 `/help` 打开帮助中心，包含购物、订单、钱包和联系客服说明
- 支持简体中文、繁体中文、English，首次进入时选择语言并自动记住，之后可随时在菜单中切换

### 3.2 商品浏览与下单

- 按分类（含子分类）分页浏览商品，查看规格、价格和库存
- 开通会员等级的用户可直接看到会员价
- 库存展示与网页一致，支持精确数量或模糊区间（如 `10-50`、`100+`）
- 遵循商品最小购买数量限制，库存不足起购数量时不可下单
- 人工交付商品支持在 Bot 内逐项填写交付资料（自定义表单），可跳过选填项、预览后提交，填写内容按规则校验（手机号、邮箱、数字等）

### 3.3 支付

- 支付方式与网页端一致：钱包余额支付，或后台允许的支付渠道；商品限定仅余额支付时只显示余额支付
- 二维码类支付（如易支付、USDT）直接在聊天中发送二维码，USDT 额外展示收款地址和链上应付金额
- 跳转类支付提供支付按钮，支持查询支付状态和取消订单
- 支付成功后自动清理支付消息

### 3.4 订单与交付

- 我的订单：按全部、待支付、已完成筛选，查看订单详情与交付内容
- 自动交付订单支付后自动推送交付内容；内容较多（如大量卡密）时以 txt 文件发送
- 支持展示商品的交付使用说明
- 人工交付订单处理完成后推送处理结果

### 3.5 钱包

- 查看钱包余额与流水
- 钱包充值：选择预设金额或自定义金额，支持限定可用支付渠道，到账后推送通知
- 礼品卡兑换：发送兑换码直接充入余额

### 3.6 推广返利

- 在 Bot 内开通推广返利，获取专属邀请链接并一键分享
- 好友通过邀请链接进入 Bot 后下单，订单自动归因到推广人
- 查看点击数、有效订单、转化率，以及待确认、可提现、已提现佣金
- 查看佣金记录、提现记录，并直接申请提现

### 3.7 邀请码注册

- 商城开启邀请码注册后，新用户首次使用 Bot 需发送邀请码完成注册，发送 `/cancel` 可取消
- 已有网站账号的用户，可在网站「个人中心 → 账号安全」绑定 Telegram，无需邀请码即可使用
- 邀请模式下通过推广链接进入的用户，推广归因同样会保留

### 3.8 深链接

- 推广链接：`https://t.me/<Bot用户名>?start=aff_<推广码>`
- 邀请码链接：`https://t.me/<Bot用户名>?start=inv_<邀请码>`，打开即自动带入邀请码完成注册

## 4. 后台管理功能

### 4.1 Bot 基础设置

- 启用或停用 Telegram Bot
- 配置 Bot 展示名称、描述、封面图和支持链接
- 配置默认语言

### 4.2 欢迎消息

- 支持为新用户配置欢迎消息
- 支持按语言维护欢迎文案

### 4.3 自定义菜单

- 支持配置 Bot 菜单项
- 可设置菜单文案、排序、动作类型和动作值
- 动作支持打开网址、打开 Telegram Mini App 或执行 Bot 内命令
- 适合放置首页、帮助页、客服页、活动页等快捷入口

### 4.4 连接状态与运行信息

- 查看 Telegram Bot 服务连接状态
- 查看 webhook 状态、Bot 版本、配置版本、最近在线时间
- 查看授权状态、授权到期时间和告警信息

### 4.5 渠道客户端管理

- 支持创建和管理 Telegram Bot 渠道客户端
- 支持维护 Bot Token、回调地址、状态开关和密钥重置

### 4.6 消息群发

- 支持查看历史群发记录
- 支持新建群发任务
- 接收人支持：
  - 全部 Telegram Bot 用户
  - 指定用户
- 指定用户支持按以下条件筛选：
  - 昵称
  - Telegram 用户名
  - Telegram User ID
  - 时间范围
- 消息内容支持 Telegram HTML 格式
- 支持上传附件并随群发任务一起发送
- 支持统计发送成功数、失败数、完成时间和错误信息

## 5. 购买后包含什么

- Telegram Bot 功能一次性授权
- 持续更新
- 新版本迭代升级
- 与当前主线版本的兼容性更新

## 6. 演示体验

- 演示 Bot：<https://telegram.me/Dujiao_NextBot>
- 可直接体验 Telegram Bot 的基础交互能力与展示效果

## 7. 说明

- 本服务按一次性授权，适合长期运营型站点
- 如需在现有 Bot 基础上继续定制业务流程，可结合二次开发服务评估

## 8. 部署与对接

### 8.1 准备工作

1. 在后台「渠道客户端」创建 Telegram Bot 渠道客户端，记下 Channel Key 和 Channel Secret，并填写 Bot Token
2. 准备授权 Key（见文末联系方式）

### 8.2 config.yml 关键配置

```yaml
mall:
  base_url: "http://dujiao-next:8080" # 商城地址，必须是 Bot 能访问到的地址
  channel_key: ""                     # 后台渠道客户端的 Channel Key
  channel_secret: ""                  # 后台渠道客户端的 Channel Secret

server:
  listen: ":8444"          # 内部回调服务，接收商城推送的支付、交付、充值通知

telegram:
  bot_token: ""            # 可选，留空则从后台渠道客户端拉取
  webhook:
    enabled: false         # false 为长轮询，true 为 webhook（推荐）
    url: ""                # webhook 公网 HTTPS 地址，如 https://bot.example.com/webhook
    listen: ":8443"        # webhook 监听地址
    secret_token: ""       # Telegram secret token 校验，可选

redis:
  host: ""                 # 留空则为内存模式，Bot 重启后用户会话丢失

license:
  license_key: ""          # 授权 Key
```

- `mall.base_url`、`mall.channel_key`、`mall.channel_secret`：必填，Key 和 Secret 来自后台渠道客户端
- 后台渠道客户端的「回调地址」填写 Bot 内部回调服务地址（只需协议、主机和端口），如 `http://dujiao-next-telegram-bot:8444`；商城访问不到它时，支付、交付和充值通知无法推送到用户
- 长轮询无需公网地址，适合快速上手；webhook 需要把 HTTPS 域名反向代理到 `8443` 端口，开启后 `url` 必填
- `bot.poll_interval`：心跳与配置同步间隔，默认 30 秒，不能小于 5
- `redis`：可选，建议生产环境配置，避免重启后用户需要重新操作

### 8.3 Docker 部署注意：网络互通

Bot 与商城部署在同一台机器的 Docker 中时，`mall.base_url` **不能**写 `localhost`，要写商城的容器名或服务名，并且两者必须在同一个 Docker 网络中：

- 官方 Compose 中商城容器名为 `dujiao-next`，即 `http://dujiao-next:8080`
- v1.4.0 起商城是单容器交付，已没有独立的 `-api` 容器；旧配置里的 `dujiaonext-api` 之类地址需要改掉

Bot 自带的 `docker-compose.yml` 没有声明网络，需要手动加入商城所在网络：

```yaml
services:
  telegram-bot:
    # ...其余配置保持不变
    networks:
      - dujiao-net

networks:
  dujiao-net:
    external: true
    name: dujiao-next_dujiao-net # 商城实际所在的网络名，用下方命令查看
```

查看商城容器所在网络：

```bash
docker inspect dujiao-next -f '{{range $k,$v := .NetworkSettings.Networks}}{{$k}} {{end}}'
```

不方便共用网络时，也可以把 `mall.base_url` 直接写成站点公网地址（如 `https://shop.example.com`）。

### 8.4 常见启动问题

| 日志 | 原因与处理 |
| --- | --- |
| `initial config fetch failed ... lookup xxx ... no such host`，随后 `[FATAL] bot token not available` | Bot 访问不到商城（主机名错误或不在同一网络），**不是** Token 没配置。按 8.3 检查 `mall.base_url` 和网络，修复后日志中不再出现 `initial config fetch failed` 即为成功 |
| `[FATAL] bot token not available`（无上一条报错） | 后台渠道客户端未填写 Bot Token，且 `telegram.bot_token` 为空，任选一处填写 |
| `[FATAL] validate config: mall.base_url is required` | 未填写 `mall.base_url`；`channel_key`、`channel_secret` 同理 |
| `[FATAL] validate config: license.license_key is required` | 未填写授权 Key |
| `[FATAL] validate config: telegram.webhook.url is required when webhook is enabled` | 开启了 webhook 但没填 `url`，补全或改回长轮询 |
| `[FATAL] validate config: bot.poll_interval must be >= 5 seconds` | `bot.poll_interval` 改为 5 及以上 |
| `[FATAL] load config: ...` | 找不到或无法解析 `config.yml`，检查挂载路径和 YAML 格式 |
| `[FATAL] prepare license: ...` | 授权校验失败：Key 错误、已过期，或无法连接授权服务器，核对 Key 或联系客服 |
| `[FATAL] license renew fatal: ...` | 运行中授权续期被拒或租约过期，联系客服处理 |
| `[FATAL] create bot: ...` | Bot Token 无效，或无法连接 Telegram API，检查 Token 和服务器网络 |
| `[FATAL] webhook mode: ...` | 设置 webhook 失败，检查 `url` 是否为可公网访问的 HTTPS 地址 |
| `[WARN] redis connect failed (fallback to memory)` | Redis 连不上，已降级为内存模式，检查 `redis` 配置 |

## 联系方式

- Telegram：<https://telegram.me/assimon_bot>
