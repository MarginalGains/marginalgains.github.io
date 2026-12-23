# marginalgains.github.io

マージナルゲイン株式会社のアプリ・サービスの利用規約とプライバシーポリシーを公開するリポジトリです。`main` にマージすると、`docs/` の中身が GitHub Pages で公開されます。

- 文書: `docs/privacy-policy.md`、`docs/<アプリ>/term-of-services.md`。英語版は同じ場所の `*.en.md`(ファイル名の `.en.` で英語の見た目に切り替わります)。
- 一覧ページ: `docs/index.md`。文書を足したら、ここにもリンクを足します。
- 見た目: `docs/_layouts/default.html` と `docs/assets/css/legal.css`。
- **公開済みの文書のファイル名と場所は変えないでください。** 公開中のアプリとストアの掲載情報が、その URL を直接開きます。
- `docs/app-ads.txt` は AdMob の確認に使われます。消さないでください。

## 手元での確認

```bash
bundle install
bundle exec jekyll serve -s docs
```
