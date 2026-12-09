# CHAT-1209-UHB-02

- 着手日時: 2026-12-09
- 対象issue: なし
- ブランチ: work/1209-uhb
- 着手時HEAD: f65fc55f45

## 指示

【Claude作成】Claude Code 向け指示：UHB-01 の点検の採否を記録し、費用のかからない確かめ（打ち切りの件数・`gh` の実測）を行う（変更はログと決定だけ） Chat-Ref: CHAT-1209-UHB-02 マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい 作業ブランチ: クラウドセッションで実行する。work/1209-uhb を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1209-uhb を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1209-uhb の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1209-UHB-01 の点検（A 1件・B 7件・C 24件）について、平野さんが選んだ進め方を記録し、そのうち費用のかからない確かめを行う。この指示ではコード・ガイド文書・設定を変えない（変わるのはログと docs/decisions/ だけ）。CHAT-1209-UHB-01 の判断待ちへの回答の続き。
決定（2026-12-09、平野さん）

* UHB-01 の候補は案A で進める:
   * A1（「`gh` の代わりに GitHub MCP」の記述）は直す（直す指示は別に出す。この指示では直さない）
   * B3（質問欄の effort・`max_tokens`・待ちの上限）と B6（写真の判定の `max_tokens`）は、既存の記録から打ち切りの件数を数えるところまで行う（API を呼ぶ比較はしない）
   * B7（`/code-review` の試し直し）は、次にコードを変える指示で1回試す
   * B1（太字と「必ず」）・B2（「1本の指示は3項目程度まで」）・B4（調べもののプロンプトの手順）・B5（調べものの effort・上限）は見送る

前提（チャット側。平野さんの決定ではない）

* 候補の番号（A1・B1〜B7）と中身は、CHAT-1209-UHB-01 のログの `## 経過`「3. 点検の結果（全件）」と `## 報告`「判断が必要なこと」に従う
* B3 の記録（質問欄の答えの記録と失敗の理由）をクラウドセッションから読む手段があるかは未確認（要確認）。読み方は docs/notes/ask-worker.md で確かめる
* B6 の記録は、毎朝の xconvert の実行サマリと常設の issue（UHB-01 の報告の測り方のとおり。要確認）
* A1 の実測は UHB-01 の1セッションだけ（`gh` は入っており `gh api`〈REST〉は動く、GraphQL を使う `gh issue list` は HTTP 403、GitHub MCP の道具は無い）。直す指示の前に、別のセッションでも同じかを見たい
* 質問欄の記録には利用者が書いた質問文が入っている。ログ（公開の mj-logs に写る）には質問文・答えの本文を写さず、件数と失敗の理由の種類だけを書く

手順

1. CHAT-1209-UHB-01 のログ（docs/logs/CHAT-1209-UHB-01.md）の `## 報告` の状態の末尾に `/ 続き: CHAT-1209-UHB-02` を足す。上の「決定」を docs/decisions/ の分野のファイルに記録する（CLAUDE.md「作業ログ」節のとおり。UHB-01 の記録と同じファイル）。B7 を忘れないための置き場所（次にコードを変える指示で試す）が既存の文書・issue にあるかを確かめ、無ければ「判断が必要なこと」に「置き場所の案」を1行で書く（文書・issue は変えない）。
2. 打ち切りの件数を数える（読むだけ。API は呼ばない）。
   * B3: 質問欄の記録を読める手段を docs/notes/ask-worker.md で確かめ、読めれば直近4週の、全件数・`max_tokens` で切れた件数・待ちの上限（25秒）で止まった件数・そのほかの失敗の件数を数える。読めなければ、読めなかったことと試した手段を書き、平野さんが画面で数えるための手順（開くページへの直接リンクつき。パスは実物で確かめ、推測で組み立てない）を「判断が必要なこと」に書く
   * B6: 直近2週の xconvert の実行と常設の issue から、写真の判定が `max_tokens` で切れた件数と、判定した全件数（分かれば）を数える
   * 数えた期間・数えた場所（ファイル・表・ワークフローの名前）・件数を `## 経過` の表に書く。件数が 0 か 1件以上かで、上限を変える案（変えない・上げる値）を1行ずつ添える（変えるのは別の指示）
3. このセッションで、`gh` が入っているか、`gh api`（REST。例: 自分のリポジトリの issue の検索）が動くか、GraphQL を使うコマンド（`gh issue list`）が動くか、GitHub MCP の道具があるかを実測し、UHB-01 の実測（上の前提）と同じか違うかをログに書く（読むだけのコマンドに限り、issue・ブランチを変えるコマンドは試さない）。あわせて、ガイド文書（CLAUDE.md・docs/handover.md・docs/notes/・docs/instruction-template.md・docs/logs/_template.md・`.claude/rules/`）で「`gh`」「GitHub MCP」に触れる箇所を洗い出し、ファイル・節・今の文を表にする（直す指示の範囲にするため。全件、略さない）。

止まる条件

* ログと docs/decisions/ のほかを変える必要が出た
* UHB-01 のログの候補の番号・中身が、上の「決定」の括弧書きと食い違う（記録せずに止まる）
* 記録を読むのに、新しい依存・新しい Secret・設定の変更が要る（足さずに、読めないものとして手順2のとおり書く）
* 未マージの work/ ブランチとの重なりでは止まらない（この指示はログと決定しか変えない）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1209-UHB-02.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj f65fc55f）: https://github.com/retroeater/mj-logs/tree/main/guide/f65fc55f

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/f65fc55f/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/f65fc55f/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/f65fc55f/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/f65fc55f/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/f65fc55f/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/f65fc55f/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/f65fc55f.md
