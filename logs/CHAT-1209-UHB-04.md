# CHAT-1209-UHB-04

- 着手日時: 2026-12-09
- 対象issue: 起票する1件
- ブランチ: work/1209-uhb
- 着手時HEAD: abdbf037aa

## 指示

【Claude作成】Claude Code 向け指示：UHB の点検の残りを1つの issue に起票し、UHB-03 のログを続きに付ける（変更は issue・ログ・決定だけ） Chat-Ref: CHAT-1209-UHB-04 マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい 作業ブランチ: クラウドセッションで実行する。work/1209-uhb を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1209-uhb を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1209-uhb の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
記事「Unhobbling agent harnesses」の観点の点検（CHAT-1209-UHB-01〜03）で残った作業を、1つの issue にまとめて起票する。残りはどれもほかの系列の作業のついでに片付くもので、UHB のチャットはこの指示で終える。CHAT-1209-UHB-03 の判断待ちへの回答の続き。コード・ガイド文書は変えない。
決定（2026-12-09、平野さん）

* UHB の残りは1つの issue に起票し、UHB のチャットを閉じる
* B3（質問欄の打ち切りの件数）は、2026-12-14 の週次の確認に合わせて数える

前提（チャット側。平野さんの決定ではない）

* 残りの中身は CHAT-1209-UHB-03 のログの `## 報告`「判断が必要なこと」「未確認の項目」と、CHAT-1209-UHB-02 のログの `## 報告` に従う（チャット側が mj-logs で読んだ。食い違えばログに従う）:
   1. 重なりで外した3か所の直し: docs/handover.md「6. 関連文書」の cloud-sessions.md の行の「GitHub MCP」と「最終更新」（未マージの work/1205-top が同じ節を変えている）、docs/notes/github-actions.md「regenerate-page.yml」の「GitHub MCP の `get_job_logs`」（未マージの work/1209-aic-reach が同じ節を変えている）。それぞれのブランチがマージされた後に直す
   2. 記録が無く今の文のまま残した記述の確かめ: ラベルの付け外しの手段（docs/notes/cloud-sessions.md）、実行中のジョブのログを REST で読むと HTTP 404 になるか、`.claude/rules/workflows.md` の `gh workflow run` の動き。次にその操作をする指示で、使ったコマンドの形と結果をログに書けば確かめられる
   3. B3: 質問欄の答えの「失敗: 」の件数（`max_tokens`・待ちの上限・そのほか）を数え、workers/ask/src/ask.mjs の `max_tokens` 2048・待ちの上限25秒・effort `low`（docs/notes/ask-worker.md の「仮置き」）を変えるかを決める。件数ごとの案は CHAT-1209-UHB-02 のログ「B3 の件数ごとの案」
   4. B7: 次にコードを変える指示で `/code-review` を1回試し、結果で docs/notes/self-review.md「`/code-review` を使わない理由」の行を置き換える
* 見送ったもの（issue には「見送り」として1行ずつ残す。作業にはしない）: B1（太字と「必ず」）・B2（「1本の指示は3項目程度まで」）・B4（調べもののプロンプトの手順）・B5（調べものの effort・上限）。B6（写真の判定の `max_tokens`）は直近2週で0件で、変えないと確かめて済み
* B3 は、カレンダー「ryoei.pro」の 2026-12-14 の予定「【R#654】AI 検索の週次の確認」の説明に、チャット側が数える項目を足した（2026-12-09。担当は AIC のチャット）。issue の本文には「2026-12-14 の週次の確認（#654 の予定）で数え、結果をこの issue にコメントする」と書く。#654 の state は未確認（要確認。この指示では #654 を変えない）
* UHB-01〜03 のログは、続き先の完了で自動で削除される（docs/notes/branch-operations.md「作業ログの寿命」）。issue の本文には、ログへのリンクだけに頼らず、上の1〜4の中身（ファイル・節・何を確かめるか）を書く。ログの計測値を引くときは、どのログのどの節かを添える
* 題の案: 「記事『Unhobbling agent harnesses』の点検の残り（外した3か所の直し・手段の確かめ・質問欄の上限・/code-review の試し直し）」。ラベルの案: `分野: 整理・保守`（正はラベルの一覧で確かめる）

手順

1. 同じ主題の issue を、クローズ済みも含めて検索する（検索語に「Unhobbling」「GitHub MCP」「code-review」「max_tokens」を含める）。同じ目的の issue があれば、起票せずに止まって報告する。無ければ、上の前提の1〜4を項目（チェックリスト）にした issue を1件起票する。項目ごとに「いつ・誰が（どの系列のついでに）・何を確かめるか・済んだらどうするか」を書き、見送ったものと済んだものを末尾に1行ずつ書く。本文の末尾に `Chat-Ref: CHAT-1209-UHB-04` の行を書く。
2. CHAT-1209-UHB-03 のログ（docs/logs/CHAT-1209-UHB-03.md）の `## 報告` の状態の末尾に `/ 続き: CHAT-1209-UHB-04` を足す。上の「決定」を docs/decisions/ の分野のファイルに記録し（UHB-01〜03 の記録と同じファイル）、起票した issue の番号を添える。
3. 起票した issue の番号・題・URL と、本文の項目の一覧をログに書く。`## 報告` の「issue」に番号を書く。

止まる条件

* 同じ目的の issue がある（起票しない）
* 残りの中身が、UHB-02・03 のログの `## 報告` と食い違う（ログに従って書き、食い違いを報告に書く。どちらが正か決められないときは起票せずに止まる）
* issue・ログ・docs/decisions/ のほかを変える必要が出た（#654 を含め、ほかの issue は変えない）
* issue の起票が通らない（別の手段を次々に試さず、試したコマンドの形と結果を書いて止まる）
* 未マージの work/ ブランチとの重なりでは止まらない（この指示はログと決定しか変えない）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1209-UHB-04.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj abdbf037）: https://github.com/retroeater/mj-logs/tree/main/guide/abdbf037

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/abdbf037/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/abdbf037/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/abdbf037/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/abdbf037/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/abdbf037/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/abdbf037/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/9133c11b.md
