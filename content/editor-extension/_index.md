+++
title = "エディタ拡張"
date = 2024-08-27T21:36:28+09:00
weight = 20
+++

アバタービルドとは関係なく利用できるエディタ拡張はここにカテゴライズされます。

## こまごまとしたもの

別ページを立てるほどではない機能たち。


### PlayMode 終了時に Undo スタックを削除する (上級者向け)

収録パッケージ: [kb10uy's Various Tools](https://github.com/kb10uy/kb10uy-zatools) / `org.kb10uy.zatools` (>= 7.1.0)

`Tools > Zatools: kb10uy's Various Tools > Advanced > Clear undo history on exiting play mode` にチェックを入れると有効になります。

Unity 6 で PlayMode 終了時に Undo スタックが処理されるようになったことで、それまでにスタックに詰まれている操作の数によって終了処理が長引くことがある問題にたいするワークアラウンド。
単純に終了時のタイミングで `Undo.ClearAll()` を呼ぶだけです。別に PlayMode 中の Undo スタックが終了時に失われても大して困らないと思いますが、入る前のスタックがどうなっているかは未検証なので注意して使用してください。
