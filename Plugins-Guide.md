Slctl 有完整的 plugin 系統以延伸開發更多的功能, 包含許多優點:

1. 支援多種[安裝來源](#installing-a-plugin)
2. 不限制撰寫的語言
3. 取得 slctl 本身的[使用者設定](#environment-variables), 如 GitHub Access Token

Slctl 會將 Plugin 安裝在 `$(slctl home)/plugins` 中

## Stateless Plugins

Slctl 建議將 Plugin 設計為 Stateless, 也就本身無狀態的. 若需要儲存資料或狀態, 則必須考慮到日後升級 Plugin 時的資料轉移.

## Installing a Plugin

Plugin 可以透過指令 `$ slctl plugin install <source>` 來安裝, *source* 支援以下幾種:

- 本機 - 從本機上的 plugin 目錄安裝

```sh
$ slctl plugin install /path/to/local/plugin/dir
```

- 網址 - 從一個 plugin 檔案的 url 網址安裝

```sh
$ slctl plugin install http://some-url/some-plugin-archive.zip
```

- GitHub Repo - 從指定的 GitHub Repo 安裝, 會自動收尋最後 release 版本, 或指令特定 tag 安裝

```sh
$ slctl plugin install github.com/softleader/slctl-whereis --tag some-tag
```

## Building Plugins

TODO 

## Environment Variables

TODO

## Global Flag

TODO