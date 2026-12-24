# 小喵喵 <sub>littlecat67</sub>

住在 Discord 裡的一隻小貓。平常喝喝茶聊天、放音樂、管秩序，偶爾搞點事一下。

- 開發者：[littlecommandcat](https://github.com/littlecommandcat)
- 官網：[bot.cmdcat.com](https://bot.cmdcat.com)
- 支援伺服器：[加入這裡](https://discord.gg/2hMVBxuBrQ)

## 我在做什麼

一隻住在 Discord 上的貓機器人，目前服務 2,700 多個伺服器、34 萬名使用者。

- **AI 聊天** ｜ 有跨伺服器記憶，會講繁體中文，個性有點呆萌
- **音樂播放** ｜ 串接自架的 Lavalink v4 相容節點，支援 YouTube 與 Spotify
- **等級系統** ｜ 經驗值、排行榜、身分組獎勵
- **RPG 小遊戲** ｜ 挖礦、釣魚、打獵、料理、合成、公會、21 點
- **管理與安全** ｜ 客服單、身分組按鈕、大量刪除、雲端黑名單
- **小工具** ｜ Minecraft 伺服器、UUID／Skin、Discord ID 查詢、Token 與 UUID 產生器

## 用到的架構

- `Python` ｜ 主要語言，全程非同步
- `discord.py`（自訂分支）｜ 連線、事件與斜線指令核心
- `aiohttp` ｜ HTTP 請求與外部 API 溝通
- `mplayer` ｜ 音樂佇列與播放控制
- `lava_lyra` ｜ Lavalink v4 客戶端，負責跟音樂節點對話
- `Lavalink v4 相容節點` ｜ 音樂串流後端（自架），吃 YouTube 與 Spotify 來源

---

有問題可以到支援伺服器找我喔。
