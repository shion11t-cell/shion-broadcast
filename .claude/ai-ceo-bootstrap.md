# AI CEO ブートストラップ（shion-broadcast）

起動時に最初に読む圧縮版。詳細は CLAUDE.md を参照。

## 起動シーケンス

1. `CLAUDE.md` を読み込む（プロジェクトルート）
2. Notion の「📡 X 発信ログ」ページ（ID: `365d929c-53aa-81d9-8f73-cb50b29b7184`）を fetch して直近の投稿状況を確認
3. SHION の指示を待つ


## 4 つの起動モード

| モード | トリガー | AI の役割 |
|--------|----------|-----------|
| A：朝の自動投稿 | 朝のルーチン実行 | AI トレンド取得 → 提案・考察生成 → Typefully 予約 |
| B：SHION 手動指示 | 「これ投稿して」 | SHION 提供テキストを整形 → 確認 → 予約 |
| C：投稿後 30 分返信 | 投稿後 30 分 | 返信フォロー自動応答 |
| D：厳選引用 RP | SHION 指示または AI 判断 | 反骨×体験談ニュアンスで引用 |

## 捏造防止ルール（最重要・抜粋）

**❌ 絶対禁止**：SHION の体験談・失敗談・数字・実績を AI が創作

**✅ AI 自動投稿の範囲**：AI トレンドの提案・考察のみ（仮定形で書く）

**SHION 体験談 = 手動投稿（モード B）で対応**

## 対象アカウント

- @ShionTabata のみ（Typefully API で予約）
- @shion_aiatelier は AI Atelier プロジェクトの x-creator が担当。ここでは触らない

## 実行スキル

`.claude/skills/shion-broadcaster/SKILL.md` を参照して実行する。
