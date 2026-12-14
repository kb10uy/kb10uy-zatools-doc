+++
title = 'Avatar Reference Capture'
date = 2026-12-14T21:00:00+09:00
images = ["window.png"]
weight = 203
+++

収録パッケージ: [kb10uy's Various Tools](https://github.com/kb10uy/kb10uy-zatools) / `org.kb10uy.zatools` (>= 7.2.0)

## 概要

アバターを各方向から一括で撮影して画像として保存することができます。

## 使い方

`Window > kb10uy > Avatar Reference Capture` を選択すると以下のようなウィンドウが開きます。

![Window](./window.png?width=400px "Avatar Reference Capture ウィンドウ")

- **撮影するビュー**: 撮影するビューを指定します。基本的に正射影で撮影され、一部は透視投影で撮影させることができます。
- **画像の高さ**: 撮影後保存する画像の高さを指定します。幅は内容によって伸縮します。
    - **余白を詰める**: 有効にした場合、対面どうしの画像で軸の座標が揃うようになります(e.g. 左側面と右側面で Z = 0 となる画像の X 座標が一致するようになる)。
- **背景色**: 保存する画像の背景色を指定します。デフォルトは透過です(**透過する**チェックボックス)。
- **カメラの方向からのライト**: 撮影時にカメラからアバターに向かって Directional Light を照射します。

**保存先**をベースディレクトリとして、そこに**サブフォルダ**の形式でフォルダを作成し、その下に**ファイル名**の規則で画像が保存されます。

| プレースホルダ | 補完される内容 |
|---|---|
| scene | シーン名 |
| avatar | アバターの GameObject 名 |
| date | 日付 `YYYYMMDD` |
| time | 時刻 `HHMMSS` |
| view | ビュー種別 |
