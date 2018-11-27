Slctl 有完整的 plugin 系統以延伸開發更多的功能, 包含許多優點:

1. 支援各種安裝來源
	- 本機目錄
	- 網址下載
	- GitHub Repo 的 release 中自動安裝
2. 不限制撰寫的語言
3. 取得 slctl 本身的[使用者設定](#environment-variables), 如 GitHub Access Token

Slctl 會將 Plugin 安裝在 `$(slctl home)/plugins`

## Stateless Plugins

Slctl 建議將 Plugin 設計為 Stateless, 也就本身無狀態的. 若需要儲存資料或狀態, 則必須考慮到日後在重裝或升級 Plugin 的資料轉移.

## Installing a Plugin

TODO

## Building Plugins

TODO 

## Environment Variables

TODO

## Global Flag

TODO