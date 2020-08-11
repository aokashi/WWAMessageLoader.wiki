# 簡単な始め方

まずはじめに [WWA Wing](https://wwawing.com) から WWA Wing のセットが必要です。

1. [Releases](https://github.com/aokashi/WWAMessageLoader/releases/) から最新の WWAMessageLoader を入手します
2. `1.` で入手した zip ファイルを展開します
3. 制作に使用している WWA のフォルダーの中で、 `wwa-server.exe` が配置されているフォルダーを用意します
4. `2.` のファイルを `3.` のフォルダーに移動します
5. `wwa-server.exe` を起動し `localhost:3000/wwa_message_loader.html` にアクセスします

## マップデータを読むこむ
読み込みたいマップデータを指定します。 `wwa-server.exe` のあるフォルダーを起点とした相対パスで記述します。例えば下図のフォルダー構成にある `island02.dat` を読み込む場合は `mapdata/island02.dat` とテキストボックスに入力します。

```
WWA Wing
|- wwa-server.exe
`- mapdata
   |- caves01.dat
   |- caves02.dat
   |- island02.dat
   `- wwamap.dat
```

「送信」ボタンを押すと WWA Message Loader がマップデータ内にあるすべてのメッセージを調べます。大きなマップデータ程時間がかかります。

## メッセージを検索する
「検索」ボックスより一覧にあるメッセージを絞り込むことができます。

- **テキストボックス**: 検索したいキーワード
- **指定なし** **物体パーツ** **背景パーツ**: パーツの種類 (指定なし でパーツの種類の絞り込みを解除)
- **パーツのメッセージのみ**: パーツに紐付いていないメッセージを除外 ([詳細](https://github.com/aokashi/WWAMessageLoader/wiki/DummyMessage))

「検索」ボタンでメッセージが絞り込みされます。