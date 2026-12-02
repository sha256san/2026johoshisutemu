# Cloudflare大規模障害 調査報告 | Twitterスライドスレッド

2025年11月18日に発生した **Cloudflare大規模障害** の技術的原因・被害範囲・応急対策・恒久対策・教訓を、Twitter（X）風のタイムライン＆全14スライドのインタラクティブなスレッド形式で解説する Web プレゼンテーションです。

## 公開サイト（GitHub Pages）

👉 **https://sha256san.github.io/2026johoshisutemu/**

- リポジトリ: https://github.com/sha256san/2026johoshisutemu
- Pages 設定: https://github.com/sha256san/2026johoshisutemu/settings/pages

---

## 主な機能

- **Twitter風スレッド展開**: 1テーマ1スライド（全14スライド）を、返信を投稿する感覚で順番に展開して閲覧できます。
- **全画面スライド表示（モーダル）**: スライドカードをクリック、または左メニューの「スライド」から全画面拡大ビューでプレゼン表示できます。
- **詳細解説・資料モーダル**: スライド内の項目をクリックすると、HTTP 5xx エラー発生メカニズム（`http_5xx_diagram.gif`）や Downdetector 障害推移図（`shiryou1.png`）などの補足資料を確認できます。
- **目次ジャンプ・一括展開・リセット**: 左メニューの「もっと見る」から目次ジャンプ、全スレッドの一括展開、タイムラインのリセットが可能です。
- **キーワード検索 & Markdown 読込**: 右サイドバーからのスライド検索や、`plan.md` ベースの再読込に対応しています。

## キーボードショートカット

| キー | 動作 |
| :--- | :--- |
| `Space` / `N` | 次のスライドを返信として表示 |
| `←` / `→` | 全画面スライド表示時の前後のスライド移動 |
| `Esc` | 開いているモーダルを閉じる |

---

## ファイル構成

```text
.
├── index.html            # メインページ（HTML 構造）
├── style.css             # スタイルシート（Twitter風レイアウト・スライドデザイン）
├── parser.js             # スライドデータ・資料データ・Markdown パーサー
├── app.js                # タイムライン制御・モーダル・検索・キーボード操作
├── plan.md               # 調査報告の元となる Markdown 原稿
├── http_5xx_diagram.gif  # HTTP 5xx エラー発生メカニズム図（アニメーション GIF）
├── make_5xx_gif.py       # http_5xx_diagram.gif 生成用 Python スクリプト
├── shiryou1.png          # Downdetector 障害推移図
├── logos/                # 影響を受けた主要サービスの SVG ロゴ一式
└── .nojekyll             # GitHub Pages での Jekyll 処理無効化設定
```

---

## ローカルでの確認方法

静的ファイルのみで構成されているため、ビルド不要でローカルサーバから確認できます。

```bash
python -m http.server 8000
```

ブラウザで `http://localhost:8000` を開いてください。
