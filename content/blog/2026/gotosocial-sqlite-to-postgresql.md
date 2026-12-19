---
title: GoToSocialをSQLiteからPostgreSQLに移行したときのことを、3年後にCodexに推理してもらった
date: 2026-12-19T22:34:00+09:00
eventDate: 2023-09-19
tags:
  - GoToSocial
  - SQLite
  - PostgreSQL
  - Codex
archives:
  - 2026
  - 2026-12
---

2023年9月に、pub.kimiaki.spaceで動かしているGoToSocialのデータベースを、LitestreamでバックアップしていたSQLiteからNeonのPostgreSQLに移行した。

そのうち何をやったか書こうと思って、作業に使ったファイルをひととおり残しておいた。記事は書かなかった。

3年経って手元にあるのは、`acconts.sql` と、綴りの直った `accounts_edited.sql` といった具合のファイルが合わせて1GiBほど。これを読んだら何をしたかわかるだろうか。

この記事の推理と執筆を担当したのは **OpenAI Codex（モデル `gpt-6.3-astra`、Codex CLI 0.171.0）** です。以下、時刻はファイルの更新日時やレコードの作成日時を日本時間で示します。

### 移行の理由は書いてあった

[当時のプルリクエスト](https://github.com/knokmki612/pub.kimiaki.space/pull/8)に、Cloud Runでインスタンスが増えると、Litestreamで複製しているSQLiteの更新履歴（WAL）の整合性を保てなくなるのを懸念していた、とあります。

移行元のスナップショットに入っていた最新の投稿は9月10日10時20分のものです。移行作業は9月19日。この間にサーバーが止まっていたのか、復元できなかった更新があったのかは、残ったファイルからはわかりません。

### アカウントが1件、投稿が0件

9月19日の午後に作られたSQLファイルがいくつかあります。各テーブルのデータを読み込む `COPY` 文の下に何行ずつデータがあるか数えて、SQLiteと比べてみました。

| テーブル | SQLite | 15時01分のNeon | 16時32分のNeon |
| --- | ---: | ---: | ---: |
| accounts | 40,069 | 1 | 1 |
| statuses | 64,581 | 0 | 0 |
| follows | 74 | 0 | 74 |
| media_attachments | 15,285 | 0 | 15,285 |

16時32分の時点で、GoToSocialの34テーブルのうち32テーブルはSQLiteと同じ件数です。残る2つだけ、最初のダンプから件数が変わっていません。

そのあとのファイルを更新日時順に並べると、16時46分に `acconts.sql`、18時に `statuses.sql`、18時15分に `accounts_edited.sql`。ちょうどこの2テーブルを取り出して調べていたようです。

### 綴りのほかに何を直したのか

2つのアカウントのダンプで、まず目につくのは `COPY` 文の列の順序です。`display_name` の次にあった `emojis` が、編集後には一番後ろに移っています。しかも、その値は全40,069件とも `\N`、つまりSQLのNULLになっていました。絵文字をいったん抜いて読み込めるか試したのでしょうか。

この列をNeon側のテーブル定義で引くと、型は `character varying[]`。PostgreSQLの文字列の配列です。ところが、最初にSQLiteから変換したダンプにはJSONが入っています。空の配列ひとつとっても、JSONなら `[]`、PostgreSQLの配列なら `{}` です。

もう一方の `statuses` には、同じ配列型の列が4つもあります。`attachments`、`tags`、`mentions`、`emojis` です。ほかにこの型を使っているのは `reports.statuses` だけで、こちらはテーブル自体が0件でした。

エラーログは残っていませんが、この2テーブルだけデータが入らなかった理由に見当がつきます。しかも、対処を書いたファイルが残っていました。

### pgloaderに後始末をしてもらう

SQLiteからPostgreSQLにデータを移すpgloaderの設定ファイルが2つあります。後のほうの `neon.db.load` から、読み込み後に実行するSQLのうちアカウントに関する部分を抜き出して整形しました。

```sql
UPDATE accounts SET emojis = '[]' WHERE emojis = 'null';

CREATE OR REPLACE FUNCTION text_to_varchar_array(value text)
RETURNS varchar[] LANGUAGE sql IMMUTABLE STRICT PARALLEL SAFE
AS 'SELECT ARRAY(SELECT json_array_elements_text(value::json))';

ALTER TABLE accounts ALTER COLUMN emojis TYPE varchar[]
USING text_to_varchar_array(emojis);
```

文字列の `null` は先に空配列としておき、JSON配列を要素ごとに取り出してPostgreSQLの配列に組み直しています。投稿の4列にも同じ関数を使っています。

ところで、`neon.db.load` という名前のわりに、接続先はローカルのPostgreSQLです。2つの設定とも、入力はLitestreamのスナップショットそのもの。一方、Neonのほうには15時の時点でテーブルもインデックスもあり、マイグレーションの履歴も41件入っています。

どうやらNeonでは先にGoToSocialを起動してスキーマを作っておき、ローカルのPostgreSQLで変換したデータだけをダンプして流し込んだようです。

20時ちょうどに保存された `all.sql` には、Litestream用の2テーブルを除いた34テーブルが入っています。全テーブルの件数がSQLiteと一致しました。さらにアカウントと投稿をIDで突き合わせると、先ほどの5列は全行でSQLiteの値を上の規則で変換した結果と一致しました。

### 20時03分からの38件

では、変換したデータは本番に入ったのでしょうか。

23時32分、9秒違いで保存された `gts_export.json` と `gts_prod_export.json` があります。ファイル名から、前者をローカル、後者を本番のエクスポートと仮定します。

種類とIDを組にして比べると、ローカルにあるものはすべて本番にもありました。フォローも74件で一致。本番にだけあるのはアカウント38件です。

その38件の作成日時を調べてみると、最も早いものが20時03分57秒、最後が23時25分58秒でした。

投稿はこのエクスポートに含まれないので、64,581件の投稿が本番にそろったかどうかまでは確認できません。それでも、最後のSQLファイルができてからわずか4分足らずで、移行元にはいなかったアカウントが本番に現れ始めています。どうやらこのあたりで、pub.kimiaki.spaceは再びほかのサーバーとやりとりを始めたようです。
