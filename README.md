# 横あるき

変なことを書き綴るサイトです。

## ローカルでのプレビュー

Git と [mise](https://mise.jdx.dev/) が使える環境で次のコマンドを実行し、[プレビュー](http://localhost:1313/)を開きます。

```sh
mise trust
mise install
mise exec -- hugo server
```

テーマは Hugo Modules が取得します。バージョンは `go.mod` で管理しています。

## ビルド

次のいずれかで `public/` にサイトを生成できます。

- mise を使う場合は `mise exec -- hugo`
- Docker を使う場合は `docker compose run --build --rm hugo --environment production`

## ライセンス

<a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/"><img alt="クリエイティブ・コモンズ・ライセンス" style="border-width:0" src="https://i.creativecommons.org/l/by-sa/4.0/88x31.png" /></a><br /><a xmlns:cc="http://creativecommons.org/ns#" href="https://blog.kimiaki.space" property="cc:attributionName" rel="cc:attributionURL">Kimiaki Kuno</a> 作『<span xmlns:dct="http://purl.org/dc/terms/" href="http://purl.org/dc/dcmitype/Text" property="dct:title" rel="dct:type">横あるき</span>』は<a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/">クリエイティブ・コモンズ 表示 - 継承 4.0 国際 ライセンス</a>で提供されています。
