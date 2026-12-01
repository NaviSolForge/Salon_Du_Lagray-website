# CLAUDE.md — Salon Du Lagray サイト制作の引き継ぎメモ

このファイルは、Claude Code がこのプロジェクトを理解するための前提メモです。
（ウェブ版Claude／Claude Codeでの制作内容を引き継ぐ目的で作成）

## プロジェクト概要
札幌・麻生の美容室「**Salon Du Lagray（サロン デュ ラグレー）**」の公式サイト。
HTML/CSS/JS だけで動く**静的サイト**（サーバー処理・CMSなし）。1ページ構成。

> ⚠️ 姉妹プロジェクトの `lagray3-website`（美容室 ラグレー3／La gray3・札幌美園）とは
> **名前が似ているだけの別の美容室・別案件**。店舗情報・デザイン・担当オーナーは異なるので混同しないこと。

## 実際の店舗情報（サイトに反映済み・正データ）
- 店名：Salon Du Lagray（サロン デュ ラグレー）
- 住所：北海道札幌市北区北40条西4丁目 モスバーガー2F
- アクセス：地下鉄南北線 麻生駅 4番／6番出口から徒歩1分
- 電話：011-717-6272（`tel:0117176272`）
- 営業時間：水・木・金 10:00〜18:00／土・日・祝 10:00〜17:00
- 定休日：月・火曜
- 完全予約制／女性スタイリストのみ在籍／5席の小さなサロン／創業35年
- 駐車場：専用駐車場なし（近隣のコインパーキング利用）
- お支払い：現金／クレジットカード（Visa・Mastercard・JCB・AMEX）／PayPay
- ネット予約：https://beauty.hotpepper.jp/slnH000051451/（24時間受付）
- 特徴：頭皮にやさしい**水素カラー・ハーブカラー**で大人の髪悩みに寄り添う
- 店頭販売の取扱商品：AXI スカルプファインチャージ（薬用育毛剤・100ml・¥3,520税込）、
  napla N.（エヌドット）シリーズ（シアミルク／シアオイル／スタイリングセラム）

## デザイントークン（`css/style.css` 冒頭の `:root`）
- コンセプト（2026-12-01〜）：「窓辺の自然光と木のサロン」。店内の色（生成りの壁・オリーブの椅子・はちみつ色の木）から配色を取る
- 色：`--color-bg:#FBF8F2`（生成り） / `--color-bg-soft:#F3EEE4` / `--color-ink:#26291C` /
  `--color-accent:#556B2F`（オリーブ。ボタン・リンク） / `--color-honey:#8A6838`（はちみつ色。英字ラベル・番号）
- 看板の明るい緑 `#2E8B00` は**ロゴ（`--color-brand-mark`）だけ**に残している
- セクションの英字ラベル（`.label`）にはCSSカウンターで「01 ——」の番号が自動で付く（HTMLの登場順）
- 文字サイズは12px未満を使わない。本文は15px基準
- フォント：見出し=Shippori Mincho、本文=Zen Kaku Gothic New、
  装飾/英字=Cormorant Garamond、ロゴマーク=Baloo 2
- コンテナ幅：`--container: 1180px`

## セクション構成（index.html）
お知らせ帯 → ヒーロー（写真2枚スライドショー） → お悩み（FOR YOU） → OUR CARE →
MENU → 初めての方へ（来店の流れ・口コミ導線） → SALON（店内ギャラリー） →
HOME CARE（取扱商品） → FAQ → ACCESS → フッター／モバイル固定予約バー

過去の変遷（git log参照）：
- 当初はスプラッシュ画面＋ヒーロー写真3枚だったが、窓際セット面と入口の2枚に整理し、スプラッシュは削除済み。
- 予約ボタンは12個→7個に削減し、メニュー欄に1つだけ集約。
- 直近（2026-11-12）で「お悩み・来店の流れ・FAQ・アクセス」を追加し、予約導線を強化した構成に作り直し済み。

## ファイル構成
サイト本体は `public/` フォルダの中（Netlifyの公開対象はここだけ。CLAUDE.md・.claude/は非公開）。
lagray3-websiteと同じ構成に揃えてある（2026-12-01、元々はリポジトリ直下がそのまま公開対象になっていたため移動した）。
- `public/index.html` … 本体（文言・店舗情報はここ）
- `public/css/style.css` … 見た目。デザイントークンは冒頭の`:root`
- `public/js/main.js` … スマホメニュー開閉・ヒーロースライドショー・営業時間表の「今日」ハイライト・
  スクロール表示(`reveal`)。GA4などの計測コードは**まだ未設置**
- `public/images/` … 写真置き場。`hero-*.jpg`／`gallery-*.jpg`／`care.jpg`／`product-*.jpg`／`og-image.jpg`が実際に使用中
  - `public/images/uploads/` は初期に受け取った**未加工のオリジナル写真**（index.htmlからは直接参照されていない。
    クロップ・選定前の素材置き場）
- `public/robots.txt` / `public/sitemap.xml` … 現在は仮の公開URL（`https://salondulagray.netlify.app/`）を指している
- SEO：HairSalon・FAQPage の構造化データ、OGP/Twitterカード、canonical を head に実装済み
- `netlify.toml` … `publish = "public"` を指定（lagray3-websiteと同じ形式）
- `.gitignore` … lagray3-websiteと同じ内容で追加済み
- `README.md` は**まだ未作成**

## 現状のTODO／未確定事項
- **独自ドメイン未取得**：現在は Netlify の仮URL（`salondulagray.netlify.app`）で運用中。
  取得後はcanonical・OGP・構造化データ・sitemap・robots.txtの全URLを置換する必要あり（lagray3-websiteで once実施済みの作業と同種）。
- **GA4などの計測が未設置**：`phone_click`・`reserve_click`相当のイベント計測はまだ入っていない。
- ブランチ `feature/real-photos-and-products` は `main` にフルマージ済み（差分なし）。削除してよいかは要確認。

## お願い（作業方針）
- 変更は小さく1つずつ。プレビュー（Live Server / `python3 -m http.server`）で確認しながら。
- 既存のデザイントークン・トーン（木・グリーン基調の落ち着いた雰囲気）を尊重して、大きく崩さない。
- 口コミ・レビュー内容など**実在しない内容を本物として書かない**。
- 料金・メニュー内容はホットペッパービューティー側が最新。サイト側の表記とズレがないか変更時に確認。
