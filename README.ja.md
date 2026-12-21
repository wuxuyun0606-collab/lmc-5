# LMC-5 · AI エージェントのための長期記憶

[English](README.md) · [简体中文](README.zh-CN.md) · **日本語** · [한국어](README.ko.md)

「今日は何を頼む？」と聞かれたら、最近のお気に入りのラテ。「初めて会ったときに飲んでいたのは？」と聞かれたら、アメリカーノ。同じ人のコーヒーの好みでも、いつの話かで答えは変わります。

LMC-5 は、AI エージェントが会話をまたいで記憶を引き継ぐための仕組みです。同じ `fact_key` で好みを更新すると、ラテが現在の好みになり、アメリカーノの記録は履歴に残ります。

[ブラウザで試す（英語）](https://wuxuyun0606-collab.github.io/lmc-5/#labs) · [設計の詳細](docs/CONNECTING_XYZEM.md) · [導入ガイド](docs/DEPLOYMENT.md)

デモの **Z** タブで **Write Updated Fact** を押し、**Ask Current State** と **Ask Historical Question** を切り替えてみてください。質問に応じて選ばれる記録が変わります。デモはブラウザ内で動くシミュレーションです。

## 記憶を捉える 5 つの軸

| 軸 | 記憶をどう扱うか |
| --- | --- |
| X · 時系列 | 複数の会話にまたがる出来事を、起きた順にたどります。 |
| Y · 関係 | 同じ話題や出来事を手がかりに、検索語を含まない関連記録も見つけます。 |
| Z · 有効期間 | 今も有効な事実と、以前は有効だった事実を区別します。 |
| E · 経験 | 判断に迷った理由や次回確かめたいことを、経験したエージェント自身が書き残します。 |
| M · 夜間の整理 | 繰り返し現れるログの優先度を下げ、名前などの重要な記録を保護します。 |

## SQLite で 2 ホップ検索を試す

Git と SQLite FTS5 が使える Python 3.9 以上を用意し、macOS または Linux のターミナルで次を実行します。外部のデータベースや API キーは不要です。

```sh
git clone https://github.com/wuxuyun0606-collab/lmc-5.git
cd lmc-5
PYTHONPATH=src python3 examples/two_hop_graph.py
```

成功すると `OK: two-hop typed graph expansion is working` と表示されます。`rollback` で検索すると、ロールバック手順から共通の話題をたどって確認リストへ、さらに同じ障害に関する振り返りへと進みます。最後の `Hop 2: incident retrospective` には検索語が含まれていません。

[サンプルコード](examples/two_hop_graph.py)は一時データベースを使います。実際の会話で記憶を引き継ぐには、書き込みと検索で同じ SQLite ファイルを指定してください。[PostgreSQL と pgvector を使う場合](extras/pgvector_backend/README.md)も参照できます。

[評価方法と結果](eval/README.md) · [ライセンス（AGPL-3.0-or-later）](LICENSING.md)
