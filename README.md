# slides (hub)

`slides.schktjm.com` を保有するハブ。ルートに登壇スライド一覧（`index.html`）を置き、各デッキは `vercel.json` の `rewrites` で個別デプロイ（`*.vercel.app`）へプロキシする。

## 構成

```
slides.schktjm.com/                              → index.html（一覧）
slides.schktjm.com/<slug>/*  → rewrite → https://<slug>.vercel.app/<slug>/*
```

- 各デッキは別リポ・別Vercelプロジェクトで、`--base /<slug>/` でビルドしたまま独立して動く
- ハブは静的（ビルド不要）。`index.html` と `vercel.json` だけ

## デッキを追加する手順

1. デッキを独立してVercelにデプロイ（`<slug>.vercel.app` が生きる状態にする）
2. `vercel.json` に redirect と rewrite を1組ずつ追加する
   ```json
   { "source": "/<slug>", "destination": "/<slug>/", "permanent": false }
   { "source": "/<slug>/:path*", "destination": "https://<slug>.vercel.app/<slug>/:path*" }
   ```
3. `index.html` の一覧にリンクを追加する
4. push すると Vercel が自動反映

## 注意

- rewrite先の `https://<slug>.vercel.app` は各デッキのVercel **本番ドメイン**に合わせること（プロジェクト名によって末尾サフィックスが付く場合がある）
- デッキ側の `--base /<slug>/` を消すとアセットパスがずれて404になる
