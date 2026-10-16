# Telegram Bot 服務介紹

> 更新時間：2026-10-16

Telegram Bot 是 Dujiao-Next 的獨立擴充功能，用於把站點能力延伸到 Telegram 場景，適合需要私域觸達、訊息通知、快捷入口和營運群發的站點。

> 注意：這裡介紹的是獨立的 Telegram Bot 功能，不是系統設定中的 Telegram 登錄配置。

## 1. 售價與服務週期

- 售價：`288USDT` / 一次性授權
- 服務週期：一次性授權
- 更新支援：一次性授權，支援持續更新、功能迭代與版本升級

## 2. 適合什麼場景

- 希望把使用者觸達從網頁延伸到 Telegram
- 希望使用者直接在 Telegram 內完成瀏覽、下單、付款和收貨
- 需要用 Bot 承接歡迎訊息、快捷選單和常用入口
- 需要面向 Telegram 使用者做活動通知、行銷訊息和營運群發
- 需要獨立查看 Bot 服務連接狀態、授權狀態和配置同步情況

## 3. 使用者端功能（Telegram 內）

### 3.1 首頁、幫助與語言

- 傳送 `/start` 開啟商店首頁，展示封面圖、簡介、歡迎語，以及錢包餘額、已完成訂單數和累計消費
- 傳送 `/help` 開啟幫助中心，包含購物、訂單、錢包和聯絡客服說明
- 支援簡體中文、繁體中文、English，首次進入時選擇語言並自動記住，之後可隨時在選單中切換

### 3.2 商品瀏覽與下單

- 按分類（含子分類）分頁瀏覽商品，查看規格、價格和庫存
- 開通會員等級的使用者可直接看到會員價
- 庫存展示與網頁一致，支援精確數量或模糊區間（如 `10-50`、`100+`）
- 遵循商品最小購買數量限制，庫存不足起購數量時不可下單
- 人工交付商品支援在 Bot 內逐項填寫交付資料（自訂表單），可跳過選填項、預覽後提交，填寫內容按規則校驗（手機號、信箱、數字等）

### 3.3 付款

- 付款方式與網頁端一致：錢包餘額付款，或後台允許的付款渠道；商品限定僅餘額付款時只顯示餘額付款
- 二維碼類付款（如易支付、USDT）直接在聊天中傳送二維碼，USDT 額外展示收款地址和鏈上應付金額
- 跳轉類付款提供付款按鈕，支援查詢付款狀態和取消訂單
- 付款成功後自動清理付款訊息

### 3.4 訂單與交付

- 我的訂單：按全部、待付款、已完成篩選，查看訂單詳情與交付內容
- 自動交付訂單付款後自動推送交付內容；內容較多（如大量卡密）時以 txt 檔案傳送
- 支援展示商品的交付使用說明
- 人工交付訂單處理完成後推送處理結果

### 3.5 錢包

- 查看錢包餘額與流水
- 錢包儲值：選擇預設金額或自訂金額，支援限定可用付款渠道，到帳後推送通知
- 禮品卡兌換：傳送兌換碼直接存入餘額

### 3.6 推廣返利

- 在 Bot 內開通推廣返利，取得專屬邀請連結並一鍵分享
- 好友透過邀請連結進入 Bot 後下單，訂單自動歸因到推廣人
- 查看點擊數、有效訂單、轉換率，以及待確認、可提現、已提現佣金
- 查看佣金記錄、提現記錄，並直接申請提現

### 3.7 邀請碼註冊

- 商城開啟邀請碼註冊後，新使用者首次使用 Bot 需傳送邀請碼完成註冊，傳送 `/cancel` 可取消
- 已有網站帳號的使用者，可在網站「個人中心 → 帳號安全」綁定 Telegram，無需邀請碼即可使用
- 邀請模式下透過推廣連結進入的使用者，推廣歸因同樣會保留

### 3.8 深層連結

- 推廣連結：`https://t.me/<Bot使用者名稱>?start=aff_<推廣碼>`
- 邀請碼連結：`https://t.me/<Bot使用者名稱>?start=inv_<邀請碼>`，開啟即自動帶入邀請碼完成註冊

## 4. 後台管理功能

### 4.1 Bot 基礎設定

- 啟用或停用 Telegram Bot
- 配置 Bot 顯示名稱、描述、封面圖和支援連結
- 配置預設語言

### 4.2 歡迎訊息

- 支援為新使用者配置歡迎訊息
- 支援按語言維護歡迎文案

### 4.3 自訂選單

- 支援配置 Bot 選單項
- 可設定選單文案、排序、動作類型和動作值
- 動作支援開啟網址、開啟 Telegram Mini App 或執行 Bot 內指令
- 適合放置首頁、幫助頁、客服頁、活動頁等快捷入口

### 4.4 連接狀態與執行資訊

- 查看 Telegram Bot 服務連接狀態
- 查看 webhook 狀態、Bot 版本、配置版本、最近在線時間
- 查看授權狀態、授權到期時間和告警資訊

### 4.5 渠道客戶端管理

- 支援建立和管理 Telegram Bot 渠道客戶端
- 支援維護 Bot Token、回呼地址、狀態開關和密鑰重置

### 4.6 訊息群發

- 支援查看歷史群發記錄
- 支援新建群發任務
- 接收人支援：
  - 全部 Telegram Bot 使用者
  - 指定使用者
- 指定使用者支援按以下條件篩選：
  - 暱稱
  - Telegram 使用者名稱
  - Telegram User ID
  - 時間範圍
- 訊息內容支援 Telegram HTML 格式
- 支援上傳附件並隨群發任務一起發送
- 支援統計發送成功數、失敗數、完成時間和錯誤資訊

## 5. 購買後包含什麼

- Telegram Bot 功能一次性授權
- 持續更新
- 新版本迭代升級
- 與目前主線版本的相容性更新

## 6. 演示體驗

- 演示 Bot：<https://telegram.me/Dujiao_NextBot>
- 可直接體驗 Telegram Bot 的基礎互動能力與展示效果

## 7. 說明

- 本服務按一次性授權，適合長期營運型站點
- 如需在現有 Bot 基礎上繼續客製業務流程，可結合二次開發服務評估

## 8. 部署與對接

### 8.1 準備工作

1. 在後台「渠道客戶端」建立 Telegram Bot 渠道客戶端，記下 Channel Key 和 Channel Secret，並填寫 Bot Token
2. 準備授權 Key（見文末聯繫方式）

### 8.2 config.yml 關鍵配置

```yaml
mall:
  base_url: "http://dujiao-next:8080" # 商城地址，必須是 Bot 能存取到的地址
  channel_key: ""                     # 後台渠道客戶端的 Channel Key
  channel_secret: ""                  # 後台渠道客戶端的 Channel Secret

server:
  listen: ":8444"          # 內部回呼服務，接收商城推送的付款、交付、儲值通知

telegram:
  bot_token: ""            # 可選，留空則從後台渠道客戶端拉取
  webhook:
    enabled: false         # false 為長輪詢，true 為 webhook（推薦）
    url: ""                # webhook 公網 HTTPS 地址，如 https://bot.example.com/webhook
    listen: ":8443"        # webhook 監聽地址
    secret_token: ""       # Telegram secret token 校驗，可選

redis:
  host: ""                 # 留空則為記憶體模式，Bot 重啟後使用者工作階段遺失

license:
  license_key: ""          # 授權 Key
```

- `mall.base_url`、`mall.channel_key`、`mall.channel_secret`：必填，Key 和 Secret 來自後台渠道客戶端
- 後台渠道客戶端的「回呼地址」填寫 Bot 內部回呼服務地址（只需協定、主機和連接埠），如 `http://dujiao-next-telegram-bot:8444`；商城存取不到它時，付款、交付和儲值通知無法推送給使用者
- 長輪詢無需公網地址，適合快速上手；webhook 需要把 HTTPS 網域反向代理到 `8443` 連接埠，開啟後 `url` 必填
- `bot.poll_interval`：心跳與配置同步間隔，預設 30 秒，不能小於 5
- `redis`：可選，建議正式環境配置，避免重啟後使用者需要重新操作

### 8.3 Docker 部署注意：網路互通

Bot 與商城部署在同一台機器的 Docker 中時，`mall.base_url` **不能**寫 `localhost`，要寫商城的容器名或服務名，並且兩者必須在同一個 Docker 網路中：

- 官方 Compose 中商城容器名為 `dujiao-next`，即 `http://dujiao-next:8080`
- v1.4.0 起商城是單容器交付，已沒有獨立的 `-api` 容器；舊配置裡的 `dujiaonext-api` 之類地址需要改掉

Bot 自帶的 `docker-compose.yml` 沒有宣告網路，需要手動加入商城所在網路：

```yaml
services:
  telegram-bot:
    # ...其餘配置保持不變
    networks:
      - dujiao-net

networks:
  dujiao-net:
    external: true
    name: dujiao-next_dujiao-net # 商城實際所在的網路名，用下方指令查看
```

查看商城容器所在網路：

```bash
docker inspect dujiao-next -f '{{range $k,$v := .NetworkSettings.Networks}}{{$k}} {{end}}'
```

不方便共用網路時，也可以把 `mall.base_url` 直接寫成站點公網地址（如 `https://shop.example.com`）。

### 8.4 常見啟動問題

| 日誌 | 原因與處理 |
| --- | --- |
| `initial config fetch failed ... lookup xxx ... no such host`，隨後 `[FATAL] bot token not available` | Bot 存取不到商城（主機名錯誤或不在同一網路），**不是** Token 沒配置。按 8.3 檢查 `mall.base_url` 和網路，修復後日誌中不再出現 `initial config fetch failed` 即為成功 |
| `[FATAL] bot token not available`（無上一條報錯） | 後台渠道客戶端未填寫 Bot Token，且 `telegram.bot_token` 為空，任選一處填寫 |
| `[FATAL] validate config: mall.base_url is required` | 未填寫 `mall.base_url`；`channel_key`、`channel_secret` 同理 |
| `[FATAL] validate config: license.license_key is required` | 未填寫授權 Key |
| `[FATAL] validate config: telegram.webhook.url is required when webhook is enabled` | 開啟了 webhook 但沒填 `url`，補全或改回長輪詢 |
| `[FATAL] validate config: bot.poll_interval must be >= 5 seconds` | `bot.poll_interval` 改為 5 以上 |
| `[FATAL] load config: ...` | 找不到或無法解析 `config.yml`，檢查掛載路徑和 YAML 格式 |
| `[FATAL] prepare license: ...` | 授權校驗失敗：Key 錯誤、已過期，或無法連線授權伺服器，核對 Key 或聯繫客服 |
| `[FATAL] license renew fatal: ...` | 執行中授權續期被拒或租約過期，聯繫客服處理 |
| `[FATAL] create bot: ...` | Bot Token 無效，或無法連線 Telegram API，檢查 Token 和伺服器網路 |
| `[FATAL] webhook mode: ...` | 設定 webhook 失敗，檢查 `url` 是否為可公網存取的 HTTPS 地址 |
| `[WARN] redis connect failed (fallback to memory)` | Redis 連不上，已降級為記憶體模式，檢查 `redis` 配置 |

## 聯繫方式

- Telegram：<https://telegram.me/assimon_bot>
