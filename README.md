# Map Map - A Game About Maps Demo 非公式日本語パッチ

## 概要

Pipapo Games 制作の地図作りゲーム、『Map Map - A Game About Maps Demo』の非公式日本語パッチです。

* [Steam](https://store.steampowered.com/app/2702260/Map_Map/)

### 公式PV

[![Demo](https://img.youtube.com/vi/0Q2uy0oaExU/maxresdefault.jpg)](https://www.youtube.com/watch?v=0Q2uy0oaExU)

### 注意事項

* パッチにはゲームのデータは含まれていません。
* ご利用には正規に入手されたゲーム本体が必要です。
* 本パッチの翻訳は AI による翻訳支援を利用して作成しています。

## 設定方法

1. [Releases ページ](../../releases) から最新版の `MapMap_JaPatch_vX.X.X.zip` ファイルをダウンロードしてください。

2. ZIP ファイルを右クリック →「すべて展開」で解凍してください。

   ※ ZIP ファイルはダブルクリックで中身を閲覧できますが、それだけでは解凍されません。必ず「すべて展開」で解凍してください。

3. 解凍したファイルをすべて、ゲームのインストールフォルダに上書きコピーしてください。

   **ゲームフォルダの場所（Steam の場合）:**
   Steam ライブラリ → Map Map - A Game About Maps Demo を右クリック → 管理 → ローカルファイルを閲覧こうしｎ

   `Map Map.exe` があるフォルダが展開先です。

   **確認:** `Map Map.exe` と同じ場所に `winhttp.dll` と `BepInEx` フォルダが存在していれば正しく配置できています。

4. ゲームを起動します。以降は通常通りプレイできます。

## 更新方法

最新版の ZIP をゲームフォルダに上書き展開してください。導入時と同じ手順です。

## 言語について

この翻訳パッチを導入すると、デフォルトの言語が英語から日本語に切り替わります。

英語でプレイしたい場合は、ゲームを終了し翻訳パッチをアンインストールしてください。

## アンインストール方法

ゲームフォルダから以下を削除してください:

- `BepInEx` フォルダ
- `doorstop_config.ini`
- `OFL.txt`
- `winhttp.dll`
- `zenmarugothic_sdf`

> ゲーム本体のファイル（`.exe` や `_Data` フォルダ等）は削除しないでください。
>
> Steam の「ゲームファイルの整合性を確認」を実行すると、ゲームを完全に元の状態に戻すこともできます。

## 補足事項

- このパッチは BepInEx 5.4.23.5 と XUnity.AutoTranslator 5.6.1 を同梱しています。
- 翻訳に誤りや改善点を見つけた場合は、お知らせください。

## 同梱ソフトウェアのライセンス

本パッチには以下のオープンソースソフトウェアが含まれています:

- [BepInEx](https://github.com/BepInEx/BepInEx) (LGPL-2.1)
- [XUnity.AutoTranslator](https://github.com/bbepis/XUnity.AutoTranslator) (MIT License)
- [Unity Doorstop](https://github.com/NeighTools/UnityDoorstop) (LGPL-2.1)

## Font License

This product includes Zen Maru Gothic Regular.  
Licensed under the SIL Open Font License, Version 1.1.  
See OFL.txt for details.
