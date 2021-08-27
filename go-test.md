goの自動テストについて

## 現在のpackageのテストを実行
```
$ go test
PASS
ok      uzume_backend/api       0.161s
```
`-v`で詳細が表示される
```
$ go test -v
=== RUN   TestGetWorkspaces
--- PASS: TestGetWorkspaces (0.00s)
=== RUN   TestPostWorkspaces_Success
--- PASS: TestPostWorkspaces_Success (0.00s)
=== RUN   TestPostWorkspaces_FailOnWorkspaceAlreadyExists_disk
--- PASS: TestPostWorkspaces_FailOnWorkspaceAlreadyExists_disk (0.00s)
=== RUN   TestPostWorkspacesAdd
--- PASS: TestPostWorkspacesAdd (0.00s)
PASS
ok      uzume_backend/api       0.162s
```

## 下にある全てのpackageのテストを実行
```
$ go test -v ./...
```