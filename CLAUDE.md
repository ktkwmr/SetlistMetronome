# Setlist Metronome

曲ごとにテンポ・拍子・ビート・音色を保存して切り替えられるメトロノームの Web アプリ。公開 URL: https://ktkwmr.com/setlistmetronome/ （日本語: /setlistmetronome/ja/）
構成・開発・デプロイの詳細は README.md を参照。

## 共通ベースライン
- 独自機能以外の共通項目は ktkwmr/webapp-baseline（非公開）の WEBAPP_BASELINE.md に従う。
  セッションに無ければ add_repo（read。更新するときは push）で追加して読む。
- 各項目の状態は docs/baseline-status.md に記録する。
- どのアプリにも当てはまる新しい作業・設定・落とし穴が出てきたら、作業の最後に
  ベースラインへの追記案を出す（ユーザーが了承したらベースラインのリポジトリに PR）。
- 共通部分のファイル（`wrangler.jsonc`、`public/_headers`、`sw.js`、workflows など）を直したら、`webapp-baseline/templates/` の同じファイルも直す案を出す。
- 独自機能（セットリスト・テンポ・拍子・ビート・音・スケジューラ）の変更だけなら追記は不要。

## このアプリの値
- スラッグ: `setlistmetronome` / ドメイン: `ktkwmr.com` / 言語: en（既定）+ ja（`/ja/`）
- 運営者: ktkwmr / 問い合わせ: GitHub Issues
- Cloudflare Web Analytics token: `5c53079cb9a64d819d1ca53e8533ca63`（ChordTransposer・GuitarChordFinder と同じサイト）
- ホスティング: Cloudflare Workers 静的アセット。ドメインの 3 つ目のアプリなので、別 Worker に Route `ktkwmr.com/setlistmetronome*` だけを割り当てる（ベースライン §0 の A）。
  ドメイン直下（`/` のトップページ＝アプリ一覧、`robots.txt`、ルートの `sitemap.xml`、`_redirects`、ルートの 404）は別リポジトリ `ktkwmr/ktkwmr.com`（Worker `ktkwmr-home`、ルート `ktkwmr.com/*`）にある。ほかのアプリには依存しない。このアプリの sitemap は `/setlistmetronome/sitemap.xml`。

## ルール
- 手で編集するのはアプリ本体 `public/setlistmetronome/index.html`（と `timer.js`）と `scripts/`。生成ファイル（`public/setlistmetronome/ja/index.html`、記事・情報ページ `<slug>/` とその `ja/`、`public/setlistmetronome/sitemap.xml`）は編集せず、`node scripts/build-ja.mjs` と `node scripts/build-pages.mjs` で作り直す（`--check` で確認）。
- 画面の文言は `index.html` の `I18N`（en / ja）に書き、要素には `data-i18n` / `data-i18n-html` / `data-i18n-attr` を付ける（`build-ja.mjs` が日本語ページの本文を置き換える）。JS で作る文言は `t()` を使う。子要素を持つ要素に `data-i18n` は付けない（`build-ja.mjs` が止まる）。
- セットリストは `localStorage` の `setlistmetronome-state` に保存する。読み込んだ値は `sanitize()` で検証してから使う。保存形式を変えるときは古い形式も読めるようにする。
- 記事の表は手で書かず `scripts/pages/metronome.mjs` で計算する。ここのテンポ記号・拍子・ビートの規則はアプリ（`index.html` の `tempoTerm`・`isCompound`・`defaultAccents`・`SUBS`）と同じでなければならず、`scripts/check-metronome.mjs`（`build-pages.mjs` が読み込む）が違いを見つけるとビルドが止まる。アプリ側を変えたら `metronome.mjs` と記事の本文も直す。
- アプリの下のフッター（`index.html` の `foot.guides`、英日）に記事の一覧を手で書いている（このアプリはアプリの下の説明に記事の一覧がないため。ベースライン §9-14）。記事を追加・改名・削除したら、ここも直す。
- 記事を追加・変更したら、PR のプレビューで人間が内容を確認してからマージする（ベースライン §10-7）。確認してほしい点を `docs/article-review.md` に書き、PR 本文にも載せる。見た目を変えたら `node scripts/render-guide-images.mjs` で画面写真を撮り直す。
- 利用状況の計測（Cloudflare Zaraz → GA4、同意バナーで同意した人だけ。ベースライン §17）: `usage-events.js`（ベースラインの雛形のコピー。タップ `slm_tap`・設定の変更 `slm_change`・滞在時間 `slm_engaged`）と、主な機能の `track()`（`index.html` の `start()`・`stop()`。チップには `data-track`（`sub:<id>`・`sound:<id>`））。曲名（`nameInput`）は送らない（文字の入力欄は usage-events.js が送らない）。イベントを足したら `docs/analytics.md` の表と GA4 のカスタム定義、送る内容を変えたらプライバシーの説明も直す。
- 外部ホストを足したら `public/_headers` の CSP と、プライバシーの説明（アプリ内の `privacy.body`、README）を同じ PR で直し、`ktkwmr/ktkwmr.com` の `scripts/pages/app-notes.mjs`（ポリシーの元データ）を直す PR も出す。
- トップページ（https://ktkwmr.com/）のアプリ一覧に、このアプリの名前・説明・特徴・ガイド記事の一覧を載せている（`ktkwmr/ktkwmr.com` の `scripts/pages/home.mjs` の `APPS`。アイコンは `ICON`。`public/robots.txt` の `Sitemap:` 行も）。ガイド記事を追加・改名・削除したとき、アプリ名・説明・アイコンを変えたときは、`ktkwmr/ktkwmr.com` に `home.mjs` を直す PR を別に出す（ベースライン §2-16）。
- 作業はブランチ → PR → Cloudflare のプレビュービルド確認 → squash マージ。
- 本番サイト・Cloudflare 管理画面・外部 CDN にはこの環境から届かないことが多い。確かめられなかったことは「未確認」と書き、ユーザーに確認手順を伝える。
- 運営者情報とプライバシーポリシーは全アプリ共通の 1 ページ（`ktkwmr/ktkwmr.com` の `/about/`・`/privacy/`。2026-12-26 に統合）。このアプリの分は `/privacy/#setlistmetronome` に出る。`/setlistmetronome/about/`・`/setlistmetronome/privacy/` は `public/_redirects` で転送する。
- 記事の内容を変えたら、そのページの `modified`（`scripts/pages/<slug>.mjs`）も直す。見出しの下の更新日、JSON-LD、sitemap の `lastmod` に出る。
