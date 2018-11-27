Slctl 有完整的 plugin 系統以延伸開發更多的功能, 包含許多優點:

1. 支援多種[安裝來源](#installing-a-plugin)
2. 不限制撰寫的語言
3. 取得 slctl 本身的[使用者設定](#environment-variables), 如 GitHub Access Token

## Stateless Plugins

Slctl 建議將 Plugin 設計為 Stateless, 也就本身無狀態的. 若需要儲存資料或狀態, 則必須考慮到日後升級 Plugin 時的資料轉移.

## Installing a Plugin

Plugin 可以透過指令 `$ slctl plugin install <source>` 來安裝至 `$(slctl home)/plugins` 中, *source* 支援以下幾種:

- 從本機上的目錄安裝

```sh
$ slctl plugin install /path/to/local/plugin/dir
```

- 從一個含 Plugin 檔案的網址安裝

```sh
$ slctl plugin install http://some-url/some-plugin-archive.zip
```

- 從 GitHub Repo 安裝, slctl 會自動收尋最後 release 版本, 亦可透過 `--tag` 指定特定 tag 來安裝

```sh
$ slctl plugin install github.com/softleader/slctl-whereis --tag v1.0
```

## Building Plugins

Plugin 的根目錄下必須有一份 `metadata.yaml` 檔案來描述該 Plugin 的相關資訊, 包含:

```
name: foo
version: 0.1.0
usage: foo
description: The foo plugin
command: $SL_PLUGIN_DIR/foo
```

- *name* - 從 `slctl` 執行的 subcommand, 如 `foo` 即代表將使用 `slctl foo` 來執行, *name* 不可跟 `slctl` 第一層 command 或任何其他 plugin name 重複, *name* 也必須符正規式驗證: `^[\w\d_-]+$`
- *version* - 版本
- *usage* - 顯示在 `slctl --help` 的說明, 應以一句話簡短說明
- *description* - 顯示在 `slctl plugin list` 的說明
- *command* - `slctl` 執行 plugin 的 command

## Environment Variables

TODO

## Global Flag

TODO