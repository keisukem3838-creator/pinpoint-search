# ピンポイント検索

みんなが必要とするアプリとして作った、「今すぐ使える近くの場所」を1タップで探すWebアプリです。

- 🚻 今すぐ使える近くのトイレ
- 🅿️ 近くの駐車場（空き状況はリアルタイム情報が取れない場所が多いため「空き：不明」と表示）
- 📶 フリーWi-Fiスポット

## 使い方

1. 上の3つのボタンのどれかを押す
2. 現在地の近くを、近い順に表示（距離・方向・徒歩目安・無料/車椅子対応/24時間など）
3. 「ここへ行く」で経路案内へ

駅名・地名検索、範囲切替（500m〜3km）、フィルター、お気に入り（localStorage保存）付き。

## 技術

- 静的HTML/CSS/JavaScript（`index.html` 1ファイル、ビルド不要）
- 場所データ：OpenStreetMap の公開API（Overpass / Nominatim）をブラウザから直接利用
- 公開：GitHub + Cloudflare Pages

## Cloudflare Pages への公開

Cloudflare ダッシュボード → Workers & Pages → Create → Pages → Connect to Git で
このリポジトリを選び、ビルド設定は以下でOKです。

- Framework preset: None
- Build command: （空欄）
- Build output directory: `/`

以降は GitHub に push するたびに自動で公開されます。
