---
description: "SHION 個人の X（@ShionTabata）横断発信スキル。AI Atelier・RVSS/NoBorder・個人活動を横串で運用する発信専用スキル。SHION が「これ投稿して」と一言指示した時、または朝のクラウドルーチン起動時に動く。2026/5/15 の X 新アルゴ（Phoenix Transformer・Replies > 引用 > RP > いいね、Author Diversity Scorer、1日3アクション以内、メディア必須）に最適化済み。捏造防止のため AI 自動投稿は「AI トレンド活用事例の提案・考察」に限定し、SHION 個人の体験談・実績は手動投稿（モード B）で対応する。投稿は Typefully API 経由で @ShionTabata に予約。@shion_aiatelier は AI Atelier 配下の x-creator が担当（このスキルはタッチしない）。"
---

# shion-broadcaster スキル

## §0 起動モード

| モード | トリガー | 内容 |
|--------|----------|------|
| A：朝の自動投稿 | 朝のルーチン自動実行 | WebSearch で AI トレンド取得 → 提案・考察生成 → 08:00 JST 予約 |
| B：SHION 手動指示 | 「これ投稿して」「下書きして」 | SHION 提供テキストを整形 → SHION 確認 → 承認後予約 |
| C：投稿後 30 分返信 | 投稿 30 分後の自動実行 | 返信コメントへの応答フォロー |
| D：厳選引用 RP | SHION 指示 or AI 判断 | 反骨×体験談ニュアンスの引用 RP（1日1本以内） |

1日の総アクション上限：**3アクション以内**（2026/5/15 新アルゴ対応）

## §0.5 2026/5/15 X 新アルゴ攻略

詳細は `references/x_algo_2026_05_15.md` 参照。要点：

- **スコア優先度**：Replies > 引用ポスト > リポスト > いいね・滞在時間
- **Author Diversity Scorer**：同一作者の連続露出は自動減衰。連投は逆効果
- **メディア（画像・動画）必須**：テキストのみは露出が大幅減
- **1日3アクション以内**：朝オリジナル1本 + 返信/引用 RP 最大2本
- **ベイト禁止**：「いいねしてね」等のエンゲージメント誘導は減衰対象

## §1 対象アカウント

- **@ShionTabata のみ**（このスキルが担当）
- @shion_aiatelier は AI Atelier 配下の x-creator スキルが担当。このスキルは一切タッチしない
- 投稿は Typefully API 経由で @ShionTabata のソーシャルセットに予約

## §2 コンテンツピラー

| ピラー | 比率 | 担当モード | 内容 |
|--------|------|------------|------|
| AI トレンド・活用事例 | 50% | A（自動）可 | 最新 AI ニュース＋活用提案（仮定形） |
| RVSS / NoBorder 実績 | 30% | B（手動）のみ | LP・記事・YouTube 実績（スクショ・数字必須） |
| AI Atelier 集客 | 20% | B（手動）のみ | 受講生変化・カリキュラム告知・マンツーマン中身 |

詳細は `references/content_pillars.md` 参照。

## §3 捏造防止ルール（最重要）

### ❌ AI が絶対やってはいけないこと

- SHION 個人の体験談・失敗談・数字・実績を AI が創作・捏造
- 「SHION がこう言っていた」「受講生がこうなった」等の事実を AI が生成
- 具体的な金額・受講生人数・成果数値を AI が作ること
- RVSS / NoBorder の実績数値を AI が推測で書くこと

### ✅ AI 自動投稿（モード A）で扱えること

- WebSearch で取得した AI トレンド・最新ニュースの紹介
- 「〜できそう」「〜してみたい」「〜って使えそう」等の仮定形での提案・考察
- 一般的な AI 活用アイデアの提案

### SHION 体験談の扱い

- SHION が直接テキストを渡した場合のみ、事実として扱える
- AI は渡されたテキストを整形するのみ。事実の補完・推測・創作は禁止
- 体験談が混ざりそうな場合は必ず SHION に確認を取る

## §4 投稿テンプレ

基本構造（140字以内）：

```
[Hook：数字 or 対比 or 宣言 or 疑問]
[本文：AI トレンド事実 or SHION 提供事実]
[提案・考察：仮定形で書く]
[クローズ：質問で終わる]
```

例（モード A：AI トレンド）：
```
Claude の新機能、Hermes AI 連携で X 検索できるようになった。
これ、Claude Code から X の反応をリアルタイムで見ながら投稿調整→修正→予約までいけそう。
こういうワークフロー組んでる人いる？
```

詳細テンプレは `references/post_templates.md` 参照。

## §5 Typefully API 仕様

**⚠️ v2 移行済み（2026-05-20 更新）**：v1 は 2026/6/15 サンセット。v1 キーは v2 で使用不可。

**環境変数**：
- `TYPEFULLY_API_KEY`：Typefully v2 API キー
- `SHIONTABATA_SOCIAL_SET_ID`：@ShionTabata のソーシャルセット ID（307196）

**エンドポイント**：`POST https://api.typefully.com/v2/social-sets/{SHIONTABATA_SOCIAL_SET_ID}/drafts`

**リクエスト例**：
```json
{
  "platforms": {
    "x": {
      "enabled": true,
      "posts": [{"text": "投稿テキスト（140字以内）"}]
    }
  },
  "publish_at": "2026-05-20T23:00:00Z"
}
```

**時刻変換**：JST 08:00 → UTC 前日 23:00（`publish_at` に前日日付の `T23:00:00Z` を指定）

**ヘッダー**：
```
Authorization: Bearer <TYPEFULLY_API_KEY>
Content-Type: application/json
```

## §6 NG リスト

以下に該当する投稿は生成・予約禁止：

- 1日4回以上の投稿（Author Diversity Scorer 減衰）
- 返信・DM を放置して反応が途切れる運用
- AI スロップ・テンプレ丸出しの文章（「〜について解説します」等）
- 「いいねしてね」「RTお願いします」等のエンゲージメントベイト
- 外部リンクの多用（1投稿1リンクまで、なければなし推奨）
- 連続スレッド（長文は Premium 長文単一ポストで）
- SHION の体験談・数字を AI が創作した投稿

## §7 references 参照

| ファイル | 内容 |
|----------|------|
| `references/x_algo_2026_05_15.md` | 2026/5/15 X 新アルゴリズム詳細 |
| `references/post_templates.md` | 投稿テンプレート集 |
| `references/content_pillars.md` | 3ピラーの定義と例 |
| `references/voice_guide.md` | @ShionTabata のトーン・口調ガイド |

## §8 ワークフロー（モード A：朝の自動投稿）

1. WebSearch で当日の AI トレンドを 3〜5 件取得
2. 発信価値の高い 1〜3 トピックを選択
3. 各トピックで「提案・考察」を仮定形で生成（捏造なし）
4. `references/post_templates.md` のテンプレに当て込み
5. 140字以内に圧縮（半角=0.5字、URL=23字換算）
6. §10 の自己採点を実施（5項目）
7. Typefully API で `publish_at = 当日 08:00 JST（= 前日 23:00 UTC）` に予約
8. Notion「📡 X 発信ログ」に追記（日時・本文・モード A）

## §9 ワークフロー（モード B：SHION 手動指示）

1. SHION から指示・テキスト・スクショを受領
2. 事実情報を整理（AI は補完・創作しない）
3. `references/post_templates.md` のテンプレに当て込み
4. 140字圧縮 → §10 自己採点
5. SHION に投稿文を提示して確認
6. SHION の承認後に Typefully 予約（投稿時刻は SHION 指定 or デフォルト 08:00 JST）
7. Notion「📡 X 発信ログ」に追記（日時・本文・モード B）

## §10 自己採点（投稿前チェック）

投稿文が完成したら、以下 5 項目を必ず確認：

1. **捏造なし**：SHION 体験談・数字を AI が創作していないか
2. **140字以内**：文字数は収まっているか（半角 0.5 字換算）
3. **メディア確認**：添付予定の画像・スクショがあるか（モード B）、または明示的になしと判断したか
4. **NG 非該当**：§6 の NG リストに該当しないか
5. **質問クローズ**：最後が問いかけ・質問で終わっているか

5 項目すべて OK で初めて Typefully に投稿を進める。

## §11 Notion 連携

- **📡 X 発信ログ**：ID `365d929c-53aa-81d9-8f73-cb50b29b7184`
  URL: https://www.notion.so/365d929c53aa81d98f73cb50b29b7184
- 毎回の投稿予約後に追記（日時・本文・モード・メディア有無）

## §12 スキル更新ルール

以下の変化があった時はスキルを更新する：

- X アルゴリズムの変更 → §0.5 と `references/x_algo_2026_05_15.md` を更新
- Typefully API 仕様変更 → §5 を更新
- ピラー比率・トーン方針の変更 → §2 と `references/content_pillars.md` / `voice_guide.md` を更新
- 捏造防止ルールの追加・変更 → §3 と CLAUDE.md を更新
