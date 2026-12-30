# marginalgains.github.io

マージナルゲイン株式会社のアプリ・サービスの利用規約とプライバシーポリシーを公開するリポジトリです。`main` にマージすると、`docs/` の中身が GitHub Pages で https://legal.marginalgains.jp/ に公開されます。

- 文書: `docs/privacy-policy.md`、`docs/<アプリ>/term-of-services.md`。英語版は同じ場所の `*.en.md`(ファイル名の `.en.` で英語の見た目に切り替わります)。簡体字版は `*.zh-Hans.md`(枠の案内は英語のまま、ページの言語だけ簡体字になります)。
- 一覧ページ: `docs/index.md`。文書を足したら、ここにもリンクを足します。
- 見た目: `docs/_layouts/default.html` と `docs/assets/css/legal.css`。
- **公開済みの文書のファイル名と場所は変えないでください。** 公開中のアプリとストアの掲載情報が、その URL を直接開きます。
- 以前の `https://marginalgains.github.io/…` の URL は、同じパスの `https://legal.marginalgains.jp/…` へ転送されます。公開中のアプリは以前の URL を開くので、このリポジトリの名前と公開設定も変えないでください。
- `docs/CNAME` は独自ドメインの設定です。消さないでください。DNS(xdomain)の `legal` の CNAME と、ドメイン確認用の TXT も残します。
- `docs/app-ads.txt` は AdMob の確認に使われます。消さないでください。

## 手元での確認

```bash
bundle install
bundle exec jekyll serve -s docs
```
