# monthline-site

iOS アプリ「Monthline」の公開ページ（プライバシーポリシー・サポート）です。GitHub Pages で配信します。

- 公開 URL: https://kb-no.github.io/monthline-site/
- プライバシーポリシー: https://kb-no.github.io/monthline-site/privacy/ （英語: `/en/privacy/`）
- サポート・よくある質問: https://kb-no.github.io/monthline-site/support/ （英語: `/en/support/`）

## 構成

```
index.html            トップ（日本語）
privacy/index.html    プライバシーポリシー（日本語）
support/index.html    サポート・よくある質問（日本語）
en/...                英語版（同じ構成）
assets/style.css      共通のスタイル（ライト・ダーク対応）
assets/icon.svg       仮のアイコン（リリース前にアプリのアイコンに差し替え）
.nojekyll             Jekyll を通さずそのまま配信
```

静的な HTML と CSS だけで、JavaScript、アクセス解析、トラッキング、Cookie、外部フォントや CDN は使いません。ビルドは不要です。

## 公開前にやること

- サポート用のメールアドレスができたら、`SUPPORT_EMAIL` をすべて置き換える（`mailto:` のリンクと表示の両方）。

  ```sh
  grep -rl SUPPORT_EMAIL --include=*.html . | xargs sed -i '' 's/SUPPORT_EMAIL/support@example.com/g'
  ```

- `assets/icon.svg` をアプリのアイコンに差し替える。

## 内容を変えるとき

- 日本語版と英語版を必ず一緒に直す。プライバシーポリシーは日本語版が優先。
- 情報の取り扱いが変わる場合（有料機能の追加などを含む）は、変更の前にポリシーを更新し、施行日を改める。
- アプリの事実（権限、保存場所、ウィジェット、安全用コピーの期限など）はアプリのリポジトリと合わせる。
- 個人名や住所などの個人情報は書かない。

## 配信

GitHub Pages（`main` ブランチのルート）から配信しています。`main` にマージすると数分で反映されます。
