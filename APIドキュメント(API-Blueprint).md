## API Blueprint
APIの仕様を記述できる`markdown拡張記法`

概要はこちらなど
https://qiita.com/oskamathis/items/c374138635eb0012b119

## aglio
`API Blueprint`を`html`に変換するツール

## 変換方法
```
$ ./backend/blueprint/bin/converter.sh
```

## ローカルで確認する方法
下記のコマンドでwebサーバーが立ち上がる
```
$ aglio -i xxxxxxx.md -s
```