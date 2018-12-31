Slctl 是使用 [Go](https://golang.org/) 寫的, 需要事先安裝好:

- Go 1.11+
- git - 程式碼管理
- make - For easy build (Optional)
- Docker For Sandbox testing (Optional)

## 環境建置

下載 Source:

```sh
$ git clone git@github.com:softleader/slctl.git
$ cd slctl
```

取得依賴的 Dependencies:

```sh
$ make bootstrap
```

執行專案測試, 確保一切正常:

```sh
$ make test
```

## Sandbox

Slctl 會使用 Docker 開啟 alpine 環境, 並將執行檔編譯好放入 container 中, 你可以在 container 中進行所有測試並不會干擾當前的環境

```sh
$ make sanbox
```
