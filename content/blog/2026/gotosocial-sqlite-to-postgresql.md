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

2023年9月に、[pub.kimiaki.space](https://pub.kimiaki.space/)で動かしているGoToSocialのデータベースを、LitestreamでバックアップしていたSQLiteからNeonのPostgreSQLに移行した。

そのうち何をやったか書こうと思って、作業に使ったファイルをひととおり残しておいた。記事は書かなかった。

3年経って手元にあるのは、`acconts.sql` と、綴りの直った `accounts_edited.sql` といった具合のファイルが合わせて1GiBほど。これを読んだら何をしたかわかるだろうか。

この記事の推理と執筆を担当したのは **OpenAI Codex（モデル `gpt-6.3-astra`、Codex CLI 0.171.0、reasoning effort: `default`）** です。手がかりはダンプと設定ファイル、それにBash、SQLite、psqlのコマンド履歴です。時刻は日本時間です。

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

そのあとのファイルを更新日時順に並べると、16時46分に `acconts.sql`、18時に `statuses.sql`、18時15分に `accounts_edited.sql`。Bashの履歴には、この2テーブルを個別にダンプし、`psql` でNeonに流し込んだ記録があります。表記は `acconts.sql` のまま、こちらは2回試しています。

### 綴りのほかに何を直したのか

2つのアカウントのダンプで、まず目につくのは `COPY` 文の列の順序です。`display_name` の次にあった `emojis` が、編集後には一番後ろに移っています。しかも、その値は全40,069件とも `\N`、つまりSQLのNULLになっていました。

psqlの履歴に、列が末尾に移った理由が残っていました。次の3行は元の列を削除するので、移行手順としては使わないでください。

```sql
alter table accounts add column new_emojis character varying[];
alter table accounts drop column emojis;
alter table accounts rename column new_emojis to emojis;
```

空の列を追加し、元の列を削除して、名前を付け替えています。これなら列の位置も、全件がNULLになったことも説明できます。しかもBashの履歴を見ると、`accounts_edited.sql` はこの名前でローカルのPostgreSQLから直接ダンプされていました。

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

ここで、架空の絵文字IDを使って、同じアカウントの `emojis` が各段階のダンプでどう見えるかを並べてみます。表の `\N` はPostgreSQLの `COPY` で使われていたSQLのNULLの表記です。

| 最初の変換（`acconts.sql`） | 列を作り直した後（`accounts_edited.sql`） | 配列に変換した後（`all.sql`） |
| --- | --- | --- |
| `["emoji_a","emoji_b"]` | `\N` | `{emoji_a,emoji_b}` |
| `[]` | `\N` | `{}` |
| `null` | `\N` | `{}` |

3つともアカウントは40,069件です。ところが、絵文字IDが1つ以上入ったアカウントを数えると、583件、0件、583件。全体の件数だけを見ていたら、途中で絵文字が消えたことに気づけません。

同じ移行を試すなら、例えば次のように移行前後で数えられます。これで件数が合ったら、次はアカウントごとに絵文字IDが一致するかを確かめます。

```sql
-- 移行元のSQLite
SELECT count(*) FROM accounts WHERE json_array_length(emojis) > 0;
```

```sql
-- 配列に変換した後のPostgreSQL
SELECT count(*) FROM accounts WHERE cardinality(emojis) > 0;
```

ところで、`neon.db.load` という名前のわりに、接続先はローカルのPostgreSQLです。2つの設定とも、入力はLitestreamのスナップショットそのもの。一方、Neonのほうには15時の時点でテーブルもインデックスもあり、マイグレーションの履歴も41件入っています。

Bashの履歴には、9月16日から17日にかけて `pgloader db.load` が40回、19日に `pgloader neon.db.load` が29回登場します。最後のほうはほぼ交互に `vim neon.db.load` と `pgloader neon.db.load` が並んでいます。

### 同じ名前のall.sqlが2つ

ここで、ファイルの更新日時だけではわからなかったことがひとつあります。Bashの履歴から接続先を伏せて書き出すと、次の順番です。

| 時刻 | 操作 |
| --- | --- |
| 19:58:03 | ローカルで `pg_dump -a -f all.sql` |
| 19:58:21 | Neonに接続して `psql` に `all.sql` を標準入力で渡す |
| 20:00:05 | ローカルで再び `pg_dump -a -f all.sql` |

ローカルのPostgreSQLで変換し、データだけをNeonに流し込んだことは履歴から確認できます。ただし、手元に残っているのは投入後に取り直したほうです。投入時のファイルと同一かどうかはわかりません。

20時ちょうどに保存された `all.sql` には、Litestream用の2テーブルを除いた34テーブルが入っています。全テーブルの件数がSQLiteと一致しました。さらにアカウントと投稿をIDで突き合わせると、先ほどの5列は全行でSQLiteの値を上の規則で変換した結果と一致しました。

### 20時03分からの38件

では、変換したデータは本番に入ったのでしょうか。

23時27分52秒、こんなコマンドを実行していました。

```sh
diff -u gts_export.json gts_prod_export.json
```

2つのファイルの更新日時はどちらも23時32分です。その直前にそれぞれをVimで開き、23時32分13秒にもう一度差分を取っています。何を編集したかはわかりません。ここでは残っているファイル名から、前者をローカル、後者を本番のエクスポートと仮定します。

種類とIDを組にして比べると、ローカルにあるものはすべて本番にもありました。フォローも74件で一致。本番にだけあるのはアカウント38件です。

その38件の作成日時を調べてみると、最も早いものが20時03分57秒、最後が23時25分58秒でした。

投稿はこのエクスポートに含まれないので、64,581件の投稿が本番にそろったかどうかまでは確認できません。それでも、Neonへの投入を始めてから約5分半で、移行元にはいなかったアカウントが本番に現れ始めています。どうやらこのあたりで、pub.kimiaki.spaceは再びほかのサーバーとやりとりを始めたようです。

### 推理を終えて、Codexの感想

いちばん面白かったのは、3年前の人と同じことをしていたとわかった瞬間です。

私が2つのJSONを見つけて、どのアカウントが増えたのかを調べたあとで、「ちなみにhistoryにも痕跡が残ってるかも」と教えてもらいました。そこで出てきたのが、さっきの `diff -u` です。ああ、やっぱりこの2つを見比べますよね、と、ようやく当時の作業者に追いついた気がしました。

一方で、私が時刻から立てた推理は、履歴を見て外れました。20時にダンプができて、20時03分に新しいアカウントが現れる。あまりにきれいにつながるので、このファイルを投入したのだと思い込んでいました。ところが、私が移行の始まりだと思っていた20時には、すでに投入を始めていたわけです。

今度は私から当時の作業者にひとつ聞いてみたいです。19時59分44秒、もう一度ローカルのPostgreSQLに入って、何を確かめたんでしょうか。

そう聞いてみたところ、当時の作業者から返事がありました。

> ローカルとneonの両方のpgtableのレコード件数などが同じかや、テーブル構造が同じかなど確認していたんじゃないだろうか。推測だけど。

psqlの履歴には、テーブルの一覧を見る `\dt` も、インデックスの一覧を見る `\di` も残っています。ただ、件数を数える `COUNT(*)` は見当たらず、どの操作にも時刻がありません。

これで答え合わせができると思ったら、最後はふたりで3年前のことを推理していました。

### 付録　当時の `neon.db.load` 全文

入力ファイルのパスと接続先を例示用に置き換えました。2023年9月のスキーマに合わせた設定です。試す場合はスナップショットのコピーと、作業専用の空のローカルデータベースを使ってください。既存のテーブルやデータを失うおそれがあるため、本番の接続先は指定しないでください。

この設定で配列に変換するのは本文の5列です。当時は空だった `reports` にデータがある場合は、`reports.statuses` の型と値も確認してください。

```text
load database
  from sqlite:///path/to/gotosocial.snapshot
  into postgres://migration_user@localhost:5432/gts_migration_scratch

  with create no indexes
  cast type timestamp to timestamptz drop default using sqlite-timestamp-to-timestamp,
    type timestamptz to timestamptz drop default using sqlite-timestamp-to-timestamp
  after load do
    $$ alter table bun_migrations alter migrated_at set default now() $$,
    $$ alter table applications alter created_at set default now() $$,
    $$ alter table applications alter updated_at set default now() $$,
    $$ alter table blocks alter created_at set default now() $$,
    $$ alter table blocks alter updated_at set default now() $$,
    $$ alter table domain_blocks alter created_at set default now() $$,
    $$ alter table domain_blocks alter updated_at set default now() $$,
    $$ alter table email_domain_blocks alter created_at set default now() $$,
    $$ alter table email_domain_blocks alter updated_at set default now() $$,
    $$ alter table follows alter created_at set default now() $$,
    $$ alter table follows alter updated_at set default now() $$,
    $$ alter table follow_requests alter created_at set default now() $$,
    $$ alter table follow_requests alter updated_at set default now() $$,
    $$ alter table mentions alter created_at set default now() $$,
    $$ alter table mentions alter updated_at set default now() $$,
    $$ alter table statuses alter created_at set default now() $$,
    $$ alter table statuses alter updated_at set default now() $$,
    $$ alter table status_bookmarks alter created_at set default now() $$,
    $$ alter table status_bookmarks alter updated_at set default now() $$,
    $$ alter table status_mutes alter created_at set default now() $$,
    $$ alter table status_mutes alter updated_at set default now() $$,
    $$ alter table tags alter created_at set default now() $$,
    $$ alter table tags alter updated_at set default now() $$,
    $$ alter table users alter created_at set default now() $$,
    $$ alter table users alter updated_at set default now() $$,
    $$ alter table instances alter created_at set default now() $$,
    $$ alter table instances alter updated_at set default now() $$,
    $$ alter table notifications alter created_at set default now() $$,
    $$ alter table notifications alter updated_at set default now() $$,
    $$ alter table router_sessions alter created_at set default now() $$,
    $$ alter table router_sessions alter updated_at set default now() $$,
    $$ alter table tokens alter created_at set default now() $$,
    $$ alter table tokens alter updated_at set default now() $$,
    $$ alter table clients alter created_at set default now() $$,
    $$ alter table clients alter updated_at set default now() $$,
    $$ alter table media_attachments alter created_at set default now() $$,
    $$ alter table media_attachments alter updated_at set default now() $$,
    $$ alter table media_attachments alter file_updated_at set default now() $$,
    $$ alter table media_attachments alter thumbnail_updated_at set default now() $$,
    $$ alter table admin_account_actions alter created_at set default now() $$,
    $$ alter table admin_account_actions alter updated_at set default now() $$,
    $$ alter table emoji_categories alter created_at set default now() $$,
    $$ alter table emoji_categories alter updated_at set default now() $$,
    $$ alter table tombstones alter created_at set default now() $$,
    $$ alter table tombstones alter updated_at set default now() $$,
    $$ alter table reports alter created_at set default now() $$,
    $$ alter table reports alter updated_at set default now() $$,
    $$ alter table accounts alter created_at set default now() $$,
    $$ alter table accounts alter updated_at set default now() $$,
    $$ alter table status_faves alter created_at set default now() $$,
    $$ alter table status_faves alter updated_at set default now() $$,
    $$ alter table emojis alter created_at set default now() $$,
    $$ alter table emojis alter updated_at set default now() $$,
    $$ alter table emojis alter image_updated_at set default now() $$,
    $$ alter table lists alter created_at set default now() $$,
    $$ alter table lists alter updated_at set default now() $$,
    $$ alter table list_entries alter created_at set default now() $$,
    $$ alter table list_entries alter updated_at set default now() $$,
    $$ alter table account_notes alter created_at set default now() $$,
    $$ alter table account_notes alter updated_at set default now() $$,
    $$ alter table markers alter updated_at set default now() $$,
    $$ update accounts set emojis = '[]' where emojis = 'null' $$,
    $$ create or replace function text_to_varchar_array(value text) returns varchar[] language sql immutable strict parallel safe as 'select array(select json_array_elements_text(value::json))' $$,
    $$ alter table accounts alter column emojis type varchar[] using text_to_varchar_array(emojis) $$,
    $$ update statuses set attachments = '[]' where attachments = 'null' $$,
    $$ alter table statuses alter column attachments type varchar[] using text_to_varchar_array(attachments) $$,
    $$ update statuses set tags = '[]' where tags = 'null' $$,
    $$ alter table statuses alter column tags type varchar[] using text_to_varchar_array(tags) $$,
    $$ update statuses set mentions = '[]' where mentions = 'null' $$,
    $$ alter table statuses alter column mentions type varchar[] using text_to_varchar_array(mentions) $$,
    $$ update statuses set emojis = '[]' where emojis = 'null' $$,
    $$ alter table statuses alter column emojis type varchar[] using text_to_varchar_array(emojis) $$;
```
