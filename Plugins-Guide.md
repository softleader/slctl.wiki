Slctl 有完整的 plugin 系統以延伸開發更多的功能, 包含許多優點:

1. 支援多種[安裝來源](#installing-a-plugin)
2. 不限制撰寫的語言
3. 取得 slctl 本身的[使用者設定](#environment-variables), 如 GitHub Access Token

## Stateless Plugins

Slctl 建議將 Plugin 設計為 Stateless, 也就本身無狀態的. 若需要儲存資料或狀態, 則必須考慮到日後升級 Plugin 時的資料轉移.

## Installing a Plugin

Plugin 可以透過指令 `$ slctl plugin install <SOURCE>` 來安裝, *SOURCE* 支援以下幾種:

### Local

Plugin 可以是已存在本機上的任何目錄中, 透過給予絕對或相對路徑來安裝

```sh
$ slctl plugin install /path/to/plugin/dir
```

### Http Archive 

Plugin 的壓縮檔在網路上, 透過網址來安裝, 壓縮檔支援: *.zip*, *.tar*, *.tar.gz*, *.tgz*, *.tar.bz2*, *.tbz2*, *.tar.xz*, *.txz*, *.tar.lz4*, *.tlz4*, *.tar.sz*, *.tsz*, *.rar*, *.bz2*, *.gz*, *.lz4*, *.sz*, *.xz*

```sh
$ slctl plugin install http://some-host/some-plugin-archive.zip
```

### GitHub Repo

透過指定 `github.com/<GITHUB_USER>/<GITHUB_REPO>`, slctl 會自動收尋最後一版的 Release, 並找出符合當前 OS 的壓縮檔, 也可以傳入 `--tag` 來指定 release 版本, 當找不到符合當前 OS 的壓縮檔時, 會下載第一個壓縮檔

```sh
# fetching the latest published release 
$ slctl plugin install github.com/softleader/slctl-whereis

# fetching the release with the specified tag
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
ignoreGlobalFlags: false
```

- *name* - 從 `slctl` 執行的 subcommand, 如 `foo` 即代表將使用 `slctl foo` 來執行, *name* 不可跟 `slctl` 第一層 command 或任何其他 plugin name 重複, *name* 也必須符正規式驗證: `^[\w\d_-]+$`
- *version* - 版本
- *usage* - 顯示在 `slctl --help` 的說明, 應以一句話簡短說明
- *description* - 顯示在 `slctl plugin list` 的說明
- *command* - `slctl` 執行 plugin 的時使用到的指令
- *ignoreGlobalFlags* - 忽略[Global Flags](#global-flags)

### Plugin Templates

Plugin 本身沒有撰寫的語言限制, slctl 推薦並預設產生 golang 的範本, 選擇不同撰寫語言時, 需注意該語言本身的限制: 如執行 java plugin 的 runtime 必須有 JVM

slctl 已內含了幾種語言的範本, 使用 `--lang` 來指定產生語言範本

```sh
$ slctl plugin create foo --lang java
```

使用 `plugin create langs` 列出所有內含的範本語言

```sh
$ slctl plugin create langs
```

## Environment Variables

TODO

## Global Flags

TODO