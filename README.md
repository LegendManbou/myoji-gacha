# 名字ガチャ

あなたの名字、何連で出る？ 自分の名字が出るまでまわすブラウザガチャです。

- 全国24,507の名字を、全国順位でN〜UR・LR・幻のレア度に分けています
- 天井はありません。まわすたびにジュエルがたまり、9,999ジュエルで100連ボタンを開放できます
- 入力した名字はどこにも送信されず、その端末の中だけに保存されます

## データについて

- 順位と人数：城岡啓二・村山忠重「日本の姓の人口順のデータ」（静岡大学学術リポジトリ http://hdl.handle.net/10297/00025667 ）をもとに作成。1997年の電話帳の登録件数を3.9倍した、ネタ用のざっくりデータです。
- 読みがな：[japanese-personal-name-dataset](https://github.com/shuheilocale/japanese-personal-name-dataset)（MIT License, Copyright (c) 2022 shuheilocale）の読み、Wikidata（CC0）の読み、JMnedict の読み、独自に補った読み。読みが複数ある名字は1つを自動で選んでいます。
- JMnedict：This project uses the JMnedict dictionary files. These files are the property of the [Electronic Dictionary Research and Development Group](https://www.edrdg.org/), and are used in conformance with the Group's [licence](https://www.edrdg.org/edrdg/licence.html) (CC BY-SA 4.0).

- 作品キャラの名字：日本語版ウィキペディアで表記と読みを確認したものだけを収録。作品名・キャラクター名は各権利者のものです。

## ライセンス

- `data.json`（名字データ）は JMnedict を含むため、[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) で提供します。

## ファイル

- `index.html` … ゲーム本体
- `data.json` … 名字データ
- `ogp.png` … Xなどで表示されるリンクカード画像
