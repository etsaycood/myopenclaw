# OpenClaw Docker Deployment with Custom OpenAI API

這是一個專為 **OpenClaw (2026.2.26)** 撰寫的 Docker Compose 部署指南。
本專案解決了官方 Docker 部署常見的「Control UI 裝置配對死循環 (pairing required)」問題，並示範如何順利掛載你專屬的、或是自架的 (如 Colab) 相容 OpenAI 格式的大型語言模型 (LLM)，例如 `Qwen2 7B`。

## ✨ 特色與解決痛點
- **一鍵 Docker 部署**：包含 `Gateway` 與 `CLI` 服務，完全容器化運作。
- **免除網段干擾**：內建 `allowInsecureAuth` 設定，修復透過 Docker Bridge 網路連線 Control UI 時，被強制要求裝置配對而卡死的問題。
- **解決未知的 API Endpoint Crash**：正確加入 `"api": "openai-completions"` 參數，防止自訂 Endpoint（非官方內建名稱）導致 Gateway 無預警崩潰 (`Unhandled promise rejection: Error: No API provider registered`)。
- **解決 EACCES 權限報錯**：正確建立並賦予 Volume 權限 `/config` 與 `/workspace` 確保狀態持久化保存。

---

## 📂 檔案結構

```
openclaw-docker/
├── docker-compose.yml
├── .env
├── config/
│   └── openclaw.json   # 核心設定檔
└── workspace/            # OpenClaw 執行代理任務的工作區
```

---

## 🚀 快速開始指南

### 第一步：建立資料夾與權限
為了避免容器掛載 Volume 時發生 `EACCES permission denied` 權限問題，最佳實踐是讓容器以您當前的使用者身分執行 (`UID:GID`)。

我們只需要事先建立好資料夾即可：

```bash
mkdir -p openclaw-docker/config
mkdir -p openclaw-docker/workspace
cd openclaw-docker
```

### 第二步：建立 `.env`
建立包含基礎環境變數的 `.env`。
*請注意 `OPENCLAW_GATEWAY_TOKEN` 是您登入 Web Control UI 和下達 CLI 指令的關鍵密碼，請自行替換成安全的亂數。*

```env
# OpenClaw Environment Configuration
OPENCLAW_IMAGE=ghcr.io/openclaw/openclaw:latest

# Gateway UI 登入密碼
OPENCLAW_GATEWAY_TOKEN=generate-a-secure-token-here

# 綁定設定 (預設 lan，可改 0.0.0.0 允許對外)
OPENCLAW_GATEWAY_BIND=lan

# API Key 設定 (如果是自架 API 可放測試長度字串)
OPENAI_API_KEY=your_openai_api_key_here
```

### 第三步：建立 `docker-compose.yml`

```yaml
services:
  openclaw-gateway:
    image: ${OPENCLAW_IMAGE:-ghcr.io/openclaw/openclaw:latest}
    user: "${UID:-1000}:${GID:-1000}"
    environment:
      HOME: /home/node
      TERM: xterm-256color
      OPENCLAW_GATEWAY_TOKEN: ${OPENCLAW_GATEWAY_TOKEN}
      OPENAI_API_KEY: ${OPENAI_API_KEY}
    volumes:
      - ./config:/home/node/.openclaw
      - ./workspace:/home/node/.openclaw/workspace
    ports:
      - "18789:18789"
      - "18790:18790"
    init: true
    restart: unless-stopped
    command:
      [
        "node",
        "dist/index.js",
        "gateway",
        "--bind",
        "${OPENCLAW_GATEWAY_BIND:-lan}",
        "--port",
        "18789",
      ]

  openclaw-cli:
    image: ${OPENCLAW_IMAGE:-ghcr.io/openclaw/openclaw:latest}
    user: "${UID:-1000}:${GID:-1000}"
    environment:
      HOME: /home/node
      TERM: xterm-256color
      OPENCLAW_GATEWAY_TOKEN: ${OPENCLAW_GATEWAY_TOKEN}
      BROWSER: echo
      OPENAI_API_KEY: ${OPENAI_API_KEY}
    volumes:
      - ./config:/home/node/.openclaw
      - ./workspace:/home/node/.openclaw/workspace
    stdin_open: true
    tty: true
    init: true
    entrypoint: ["node", "dist/index.js"]
```

### 第四步：建立 `config/openclaw.json` (最關鍵！)
這個設定檔解決了裝置配對 (Pairing) 以及自訂 Provider 格式崩潰的 Bug。以替換成自訂的 Qwen2 端點為例：

```json
{
  "gateway": {
    "mode": "local",
    "controlUi": {
      "dangerouslyAllowHostHeaderOriginFallback": true,
      "allowInsecureAuth": true
    }
  },
  "agents": {
    "defaults": {
      "model": {
        "primary": "my-custom-llm/qwen2:7b"
      }
    }
  },
  "models": {
    "providers": {
      "my-custom-llm": {
        "api": "openai-completions",
        "baseUrl": "https://api.your-custom-llm-provider.com/v1",
        "apiKey": "${OPENAI_API_KEY}",
        "models": [
          {
            "id": "qwen2:7b",
            "name": "Qwen2 7B"
          }
        ]
      }
    }
  }
}
```
**避坑重點：**
1. `"allowInsecureAuth": true`：Docker 下必加，否則無法登入 Dashboard，永遠卡在 Device Pairing。
2. `"api": "openai-completions"`：如果您串接 `baseUrl` 自建的相容 API，請務必加上此行，否則 OpenClaw 將無法辨識 Request 格式，引發 `No API provider registered` 導致 Gateway 直接崩潰重啟。

### 第五步：啟動服務

啟動 Docker 容器：
```bash
docker compose up -d
```

### 第六步：登入 Control UI
等容器啟動完畢後，打開瀏覽器存取 Dashboard。必須帶上您的 `$OPENCLAW_GATEWAY_TOKEN` 作為 URL 的 Hash。

```text
http://localhost:18789/#token=generate-a-secure-token-here
```
*(請將 localhost 替換為您的主機 IP)*

### 其他好用語法
**若在某些設備上 Web 依舊跳出「此裝置需要閘道主機的配對批准 (Pairing Required)」：**

這需要兩步來完成核准：

1. **取得待核准的 Request ID**：
請進入終端機列出現有裝置 IDs：
```bash
docker compose exec openclaw-gateway node dist/index.js devices list --token your-gateway-token
```
**(輸出範例：找到 `Pending` 底下的 `Request` ID)**
```text
🦞 OpenClaw 2026.2.26 (unknown) — Less middlemen, more messages.
│
◇                          
Pending (1)
┌──────────────────────────────────────┬────────────────────────────────────────────────┬──────────┬────────────┬──────────┬────────┐
│ Request                              │ Device                                         │ Role     │ IP         │ Age      │ Flags  │
├──────────────────────────────────────┼────────────────────────────────────────────────┼──────────┼────────────┼──────────┼────────┤
│ 2372fa11-c9c0-46ad-8298-d56bc4ea73ef │ ce8bff9d3f32077080eee2f9331a957c2da4c733791498 │ operator │ 172.22.0.1 │ just now │        │
└──────────────────────────────────────┴────────────────────────────────────────────────┴──────────┴────────────┴──────────┴────────┘
```
*(複製上表中的 `2372fa11-c9c0-46ad-8298-d56bc4ea73ef`)*

2. **核准該裝置**：
進行核准（將下方指令的 `REQUEST-ID` 替換為剛剛複製的字串）：
```bash
docker compose exec openclaw-gateway node dist/index.js devices approve REQUEST-ID --token your-gateway-token
```

### 第七步：設定 Discord 機器人 (可選)
如果您希望將 OpenClaw 連接至 Discord 進行對話，請依照下列步驟：

1. **前往 [Discord Developer Portal](https://discord.com/developers/applications)** 建立一個新的 Application，並在左側選單進入 **Bot**。
2. 點擊 `Reset Token` 取得您的 **Bot Token**。
3. **開啟關鍵權限 (Privileged Gateway Intents)**：在同一頁往下滑，將 `PRESENCE INTENT`、`SERVER MEMBERS INTENT` 與 `MESSAGE CONTENT INTENT` 三個開關全部打開，並點擊儲存。這是機器人讀取文字訊息的必需權限！
4. **邀請機器人**：在左側選單進入 **OAuth2 -> URL Generator**，勾選 `bot`，下方的 Bot Permissions 勾選 `View Channels`, `Send Messages`, `Read Message History` 等基礎對話權限。複製最下方的網址並在瀏覽器貼上，將機器人邀請至您的伺服器。
5. **修改設定檔**：回到終端機，編輯 `/config/openclaw.json`，在最外層加入 `channels` 設定：

```json
{
  "gateway": {
    "mode": "local"
  },
  "channels": {
    "discord": {
      "enabled": true,
      "token": "在此貼上您剛剛複製的_DISCORD_BOT_TOKEN"
    }
  },
  "agents": {
    // ...
```
6. **重啟生效**：存檔後執行 `docker compose restart openclaw-gateway`，機器人便會上線並可以開始與您傳送訊息！

---
**Enjoy Your Fully-Containerized AI Agent!** 🦞
