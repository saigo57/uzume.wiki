## goをインストール
```
$ brew install --HEAD goenv　# こうしないと古いgoenvが入る
$ goenv --version # これで2.x系が入っていれば成功
$ goenv install 1.16.6
$ goenv global 1.16.6
$ goenv rehash
$ go version

$ brew install glide
$ brew install direnv
```

## TODO:.envrcについての記載
~/.bashrcなどに以下を追記する(エディタやシェルは各自変更)
```
export EDITOR=vim
eval "$(direnv hook bash)"
```
backend/.envrcに下記を記載
```
export GO111MODULE=on
```

```
$ cd backend
$ direnv allow
$ go mod init uzume_backend
$ go get github.com/labstack/echo/v4
```

backend/server.go
```go
package main

import (
　　　　"net/http"
　　　　"github.com/labstack/echo"
)

func main() {
　　　　e := echo.New()
　　　　e.GET("/", func(c echo.Context) error {
　　　　　　　　return c.String(http.StatusOK, "Hello World")
　　　　})
　　　　e.Logger.Fatal(e.Start(":1323"))
}
```
backend/go.mod
```
module uzume_backend

go 1.16

require (
    github.com/labstack/echo v3.3.10+incompatible
    github.com/labstack/echo/v4 v4.1.17
)
```
```
$ go get github.com/labstack/echo/v4
$ go run server.go
```

