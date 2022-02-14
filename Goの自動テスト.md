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

## カバレッジを計測
```
$ go test -cover ./...
```

どこがテストできていないかを表示
```
# 中間ファイル作成
$ go test -cover ./... -coverprofile=cover.out

# 中間ファイルからhtml生成
$ go tool cover -html=cover.out -o cover.html

# cover.htmlを開く
$ open cover.html
```

# テストファイル削除
goのテストはmoduleごとに並列で走るため、1ケース終わるごとにフォルダを削除すると各moduleが作成したファイルをお互いが消してしまい、テストが通ったり通らなかったりする。  
対策として、各ケースはuuidディレクトリ下でテストを行い。別途下記shell scriptで削除する。
```
$ ./test_dir_delete.sh 
```