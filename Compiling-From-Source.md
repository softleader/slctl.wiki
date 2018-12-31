## 環境建置

Slctl 是使用 [Go](https://golang.org/) 寫的, 需要事先安裝好:

- Go 1.11+
- git - 程式碼管理
- make - For easy build (Optional)
- Docker For clean test env (Optional)

首先先下載 Source:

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