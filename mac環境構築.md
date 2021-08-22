# ソースを取得
```
$ https://github.com/Saigo1997/uzume.git
```
# homebrewインストール
http://brew.sh/index_ja.html にあるスクリプトを実行する。

# ■backend
## goをインストール
```
$ brew install --HEAD goenv　# こうしないと古いgoenvが入る
$ goenv --version # これで2.x系が入っていれば成功
$ goenv install 1.16.6
$ goenv global 1.16.6
$ goenv rehash
$ go version
```
## glideをインストール
Goのパッケージ管理ツールであるglideをインストール
```
$ brew install glide
$ brew install direnv
```

## 環境変数を設定
`example.envrc`を`.envrc`にrenameして、環境変数を自分の環境に合わせる。

~/.bashrcなどに以下を追記する(エディタやシェルは各自変更)
```
export EDITOR=vim
eval "$(direnv hook bash)"
```
```
$ direnv allow　　　　　　#　.envrcをロード
```

## webフレームワークechoをインストール
```
$ cd ./backend
$ go mod download
$ air
```
これでサーバーが起動します。
airを使うとホットリロードができます。ホットリロードはありませんが`go run main.go`でも起動できます。

## API仕様書関連をインストール
```
$ npm install -g aglio
```

## backend参考サイト
https://qiita.com/yamatmoo/items/6133595fec3687c89ca0
https://deeeet.com/writing/2014/05/19/gox/
https://qiita.com/Syoitu/items/f221b52231703cebe8ff
https://qiita.com/hidetoshi-tsubaki/items/a4dc67181c7b5f8555a1

# ■frontend
## npm(node.js)をインストール
```
$ brew install nodebrew
$ nodebrew setup
$ nodebrew install-binary v16.5.0
$ nodebrew use v16.5.0
```

## Electron, Typescript, Reactなどをインストール
```
$ cd frontend
$ npm ci
```

## 実行テスト
```
$ npm start
```

## ビルドする
```
$ node ./scripts/build.js
```
