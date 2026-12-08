# プロバイダーアイコンの出典

## ローカル保存した公式素材

- `openai.svg`: https://openai.com/favicon.svg
  - 既存素材。OpenAI公式ドメインからSVG本文を取得。パス・色・配色切替は変更せず、空白を整理し、比例縮小用に `viewBox="0 0 180 180"` を追加。
- `openrouter.svg`: https://openrouter.ai/brand/logos/transparent/glyph/svg/glyph-grape.svg
  - 既存素材。公式ブランド配布ページ https://openrouter.ai/brand で参照されるGlyph / Grape。取得したSVG本文を保存。
- `deepseek.svg`: https://raw.githubusercontent.com/deepseek-ai/DeepSeek-V2/main/figures/logo.svg
  - 公式リポジトリ: https://github.com/deepseek-ai/DeepSeek-V2/blob/main/figures/logo.svg
  - GitHub APIで確認した元ファイルのblob SHA: `425494404f7e63f4909667003097511217664579`。
  - 取得した公式SVGの最後のpath（鯨マーク）をそのまま抽出。pathの座標・塗り色 `#4D6BFE`・fill-ruleは無変更。ワードマーク部分は含めず、外側SVGを `viewBox="0 0 57 42"` にして小型表示用に保存。模写・パス再生成ではありません。
- `groq.svg`: https://groq.com/favicon.svg
  - Groq公式サイトのfavicon。取得した `image/svg+xml` 本文を変更せず保存（末尾改行のみ追加）。

商標・ロゴの権利は各権利者に帰属します。このファイルは再配布ライセンスや商標利用許諾の付与を意味しません。

## 第三者配布のブランドSVG（Lobe Icons）

以下は各ブランドの公式配布ではなく、第三者プロジェクト **LobeHub / Lobe Icons** が配布する既存SVGです。ブランド図形を表示するため採用し、取得したSVG本文をそのまま保存しています（末尾改行のみ追加）。独自の模写やパス再生成はしていません。公式による承認や最新ブランドガイドへの適合を保証するものではありません。

| 保存ファイル | 配布元SVG |
| --- | --- |
| `gemini.svg` | https://raw.githubusercontent.com/lobehub/lobe-icons/master/packages/static-svg/icons/gemini-color.svg |
| `anthropic.svg` | https://raw.githubusercontent.com/lobehub/lobe-icons/master/packages/static-svg/icons/anthropic.svg |
| `xai.svg` | https://raw.githubusercontent.com/lobehub/lobe-icons/master/packages/static-svg/icons/xai.svg |
| `mistral.svg` | https://raw.githubusercontent.com/lobehub/lobe-icons/master/packages/static-svg/icons/mistral-color.svg |
| `cerebras.svg` | https://raw.githubusercontent.com/lobehub/lobe-icons/master/packages/static-svg/icons/cerebras-color.svg |
| `together.svg` | https://raw.githubusercontent.com/lobehub/lobe-icons/master/packages/static-svg/icons/together-color.svg |
| `fireworks.svg` | https://raw.githubusercontent.com/lobehub/lobe-icons/master/packages/static-svg/icons/fireworks-color.svg |
| `perplexity.svg` | https://raw.githubusercontent.com/lobehub/lobe-icons/master/packages/static-svg/icons/perplexity-color.svg |

- リポジトリ: https://github.com/lobehub/lobe-icons
- 確認したライセンス: https://raw.githubusercontent.com/lobehub/lobe-icons/master/LICENSE — MIT License / Copyright (c) 2023 LobeHub。
- 著作権表示と許諾文の保持条件に従い、取得した全文を `LICENSE-lobe-icons.txt` に同梱しています。商標権やブランドの使用許諾とは別です。
- `xai.svg` の元ファイル内のtitleは `Grok` です。ファイル名 `xai.svg` で配布されている素材を改変せず使用しています。

## 公式配布元の調査履歴（直接取得できなかった候補）

以下は確認した候補であり、「公式素材が存在しない」という意味ではありません。Gemini、Anthropic、xAI、Mistralには、上記の第三者配布SVGを採用しました。

- Gemini:
  - https://www.gstatic.com/lamda/images/gemini_sparkle_v002_d4735304ff6292a690345.svg は取得ツールでCORS/Network error。
  - `gemini_sparkle_v002_advanced.svg` など他の候補は404。
  - https://geminicli.com/favicon.svg はCORS/Network error。
  - 公式リポジトリ `google-gemini/gemini-cli` の `docs/assets` と `packages/vscode-ide-companion/assets` も調査。後者には製品用PNGがあるが、今回Geminiの公式SVG/faviconとしては採用していません。
- Anthropic:
  - https://www.anthropic.com/favicon.svg は404ページ、https://www.anthropic.com/favicon.ico はCORS/Network error。
  - https://docs.anthropic.com/favicon.svg は `platform.claude.com/docs/favicon.svg` へ転送され、Page not found。
- xAI:
  - https://x.ai/favicon.svg は `spacexsi.com/favicon.svg` へ転送され404。
  - https://console.x.ai/favicon.svg はログインページに転送。公式SVG本文を取得できませんでした。
- Mistral:
  - https://mistral.ai/favicon.svg と https://mistral.ai/favicon.ico はCORS/Network error。
  - https://docs.mistral.ai/img/favicon.svg はPage not found。
  - https://mistral.ai/brand/ で公式ブランドキットとPNGアイコン https://cms.mistral.ai/api/documents/file/Mistral-Icon-Gradient-RGB.png の配布を確認。使用可能なSVG/favicon本文は今回取得できず、ローカル保存はしていません。

## 文字フォールバック

未登録のカスタム接続などは、前後の空白を除いた表示名の先頭最大2文字（Unicodeコードポイント単位）を表示します。名前が空の場合だけ `C` を表示します。登録済みブランド素材の読み込みに失敗した場合も文字になります。フォールバックを公式ロゴとして表示・説明しないでください。

`ProviderIcon` は名前の完全一致で素材を選択し、既存CSSの `object-fit: contain` で縦横比を保持します。
