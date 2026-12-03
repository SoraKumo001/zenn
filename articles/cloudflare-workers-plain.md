---
title: "Cloudflare Pages はもういらない、HTML を Workers で最短デプロイ"
emoji: "📘"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["cloudflare", "cloudflareworkers", "cloudflarepages"]
published: true
---

## 未だに Pages が使われている？

静的な Web サイトを公開する際、未だに Cloudflare Pages が使われていることが多いようです。

https://x.com/yusukebe/status/2128401847438471502

## Workers のデプロイは複雑？

「HTML ベースの静的コンテンツをデプロイしたいだけなのに、Workers は設定が複雑そうで敬遠してしまう」という方も多いのではないでしょうか。

しかし、現在の Cloudflare Workers へのデプロイは非常に簡単です。設定ファイルを用意しなくても、コマンド1つで公開できます。

## 必要なもの

Cloudflare の統合 CLI である `cf` コマンドをインストールします。

```bash
npm install -g cf
```

※ 初回利用時は、あらかじめ Cloudflare アカウントへログインしておいてください。

```bash
cf auth login
```

## デプロイまでの手順

やることは以下の3ステップだけです。

1. 任意のフォルダを作成する
2. フォルダ内に HTML ファイル（`index.html` など）を配置する
3. デプロイコマンドを実行する

具体的なコマンド例は以下の通りです。

```bash
mkdir my-static-site
cd my-static-site
echo "<h1>Hello Cloudflare Workers!</h1>" > index.html

cf deploy .
```

これだけで、**フォルダ名（この例では `my-static-site`）がそのまま Worker の名前として認識され、デプロイが完了します。**

### サブディレクトリを指定する場合

`cf deploy` の後ろに指定する `.` はデプロイ対象のパスです。
例えば、`public` フォルダの中に HTML ファイルを配置した場合は、以下のようにフォルダ名を指定するだけで OK です。

```bash
cf deploy public
```

## まとめ

設定ファイルを一切書くことなく、HTML ファイルを置くだけで Workers にデプロイできます。
これから静的サイトを立ち上げる際は、ぜひ手軽な Workers でのデプロイを試してみてください。
