# shion-broadcast

SHION 個人の X（@ShionTabata）横断発信プロジェクト。AI Atelier・RVSS/NoBorder・個人活動を横串で運用する発信専用環境。

## 概要

- **対象アカウント**：@ShionTabata（個人）
- **担当スキル**：`shion-broadcaster`（`.claude/skills/shion-broadcaster/`）
- **投稿経路**：Typefully API 経由で予約
- **管理 Notion**：📡 X 発信ログ（ID: 365d929c-53aa-81d9-8f73-cb50b29b7184）

## 4 モード

| モード | トリガー | 担当 |
|---|---|---|
| A. 朝の自動投稿 | クラウドルーチン 朝7:50 JST | AI 自動（AI トレンド活用事例のみ） |
| B. SHION 手動指示 | 「これ投稿して」 | AI が文面整形、SHION 承認 |
| C. 投稿後30分返信 | クラウドルーチン 8:30 JST | AI 自動 |
| D. 厳選引用RP | SHION 指示時のみ | AI が文面整形 |

## 捏造防止ルール

AI 自動投稿（モード A）は **AI トレンド活用事例の提案・考察**に限定。SHION 個人の体験談・実績・数字は手動投稿（モード B）で対応。詳細は `CLAUDE.md` と `.claude/skills/shion-broadcaster/SKILL.md` 参照。

## 関連

- AI Atelier プロジェクト：`C:\Users\shion\ai-atelier`（@shion_aiatelier 公式アカウント担当）
- NoBorder プロジェクト：`C:\Users\shion\nobordernews`（記事生成・YT分析・3ch運営）

両プロジェクトのフォルダ・スキルには干渉しない。本プロジェクトは独立して動く。
