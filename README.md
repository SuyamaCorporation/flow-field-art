# 49-flow-field-art

フローフィールド・アート（簡易ノイズ場で粒子が流れる generative art）

## 機能
- 粒子数 50〜500（スライダー可変）
- 簡易ノイズ場: `sin(x*s + t*0.3) * cos(y*s*1.3 - t*0.2)` + `cos(x*s*0.7 - t*0.15) + sin(y*s*1.1 + t*0.25)` で角度算出
- フィールド倍率（粒子の動きの細かさ）スライダー: 0.001〜0.030
- 残像合成（rgba 黒 0.05 fade）で軌跡が美しい曲線群を形成
- 5 パレット（dawn / ocean / forest / sunset / neon）
- PNG エクスポート / Reset / Pause（再生切替）
- 粒子は寿命切れ・画面外で自動再配置（永続フロー）

## スコア
- F=9 N=9 V=7 FUN=10 R=1 / 総合=9.8
- カテゴリ: N:data-art（ビジュアル）

## a11y
- aria-label: 13 箇所（canvas / panel region / 5 パレット button / 2 スライダー / 3 制御ボタン）
- role="radiogroup" / aria-checked / aria-label="フローフィールドアートキャンバス"
- キーボード: Space で Play/Pause、R で Reset、S で PNG 保存

## ビジュアル
- 全画面 Canvas（黒バック）
- globalCompositeOperation='lighter'（加算合成）で粒子重なりが光彩
- 残像 fade で軌跡が消えずに美しい flow line を形成

## localStorage keys
- `flow-field-art:palette` — パレット名のみ保存

## セキュリティ
- escapeHtml() 経由で stat innerHTML 構築（particles, scale, palette 名挿入時）
- 外部依存: Tailwind CDN のみ
- ライブラリ不使用（simplex/perlin 不使用・sin/cos 合成のみで実装）
- 倫理ガード: 数学的アート生成・商標/詐欺/海賊/暴力 NG

## 通番
#49 / アプリ工場 2026-05-27 cycle3
