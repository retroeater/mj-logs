# CHAT-1212-TSF-02

- 着手日時: 2026-12-12
- 対象issue: #734
- ブランチ: work/1211-tsf
- 着手時HEAD: aace91431e（9ee98a5e7b に origin/cloudflare ebbb8a26da を取り込んだマージ）

## 指示

【Claude作成】Claude Code 向け指示：title/ の絞り込みの直し（TSF-01）の続き。0件の案内のボタンを読み上げ欄の外へ出し、最近見た選手の年を絞り込みの中の最後の年にする（プレビューで止まる）
Chat-Ref: CHAT-1212-TSF-02
マージ: 判断待ちで止まる
作業ブランチ: クラウドセッションで実行する。未マージの work/1211-tsf を続けて使う（CHAT-1211-TSF-01 の判断待ちの続きのため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1211-tsf を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1211-tsf の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1211-TSF-01（判断待ち）の「判断が必要なこと」のうち3件に答えをもらったので、それを入れる。マージの可否は、この版のプレビューを平野さんが iPhone で見てから決める。

### 決定（2026-12-11〜12、平野さん）
- 0件の案内は、文（「該当する選手はいません。絞り込みを外すとN人います」）とボタン「絞り込みを解除」を今のまま残し、ボタンだけを role="status" の欄の外へ出す（案A、2026-12-11 21:14）
- 絞り込み中の「最近見た選手」の右の年（出場した最後の年）は、絞り込みの中の最後の年にそろえる（案A、2026-12-11 21:21）
- 「絞り込みに当たる」の形は TSF-01 で実物に合わせた今の形でよい（期ごとに ★=選手名・年=期の年・タイトル戦=期の大会で見て、順位は見ない。年で絞ると写真カードは優勝者だけ、検索は決勝の全員。大会ページへのリンクはタイトル戦で絞っていればその大会だけ）（案A、2026-12-12 07:52）
- マージはプレビューを見てから決める（2026-12-11 の決定のまま）

### 前提（チャット側。平野さんの決定ではない）
- チャット側が PC の Chrome でプレビュー（2e1fd5a871 の版）の /title/?taikai=houou を見て、「石」で2人（決勝3回・1回）、「女流桜花」で0件の案内と「絞り込みを解除」が出ることを確かめた。0件のとき、上の絞り込みの行の「✕ 解除」と案内の下の「絞り込みを解除」が近くに2つ並ぶ。平野さんはこれを承知のうえで案A を選んだので、変えない
- ボタンを欄の外へ出したときの置き場（欄のすぐ下など）は実物に合わせてよい。見た目は今と同じに見えることを目指す
- 年で1つに絞ったときは、最近見た選手のどの行もその年になる（承知のうえでの決定）

## 手順
1. CHAT-1211-TSF-01 のログの `## 報告` を読み、状態が「判断待ち」で、判断が必要なことが上の3件とマージの可否であることを確かめる（食い違えば止まる）。前のログの状態の末尾に ` / 続き: CHAT-1212-TSF-02` を足す。
2. 直す。0件の案内のボタンを role="status" の欄の外へ出す（読み上げが「…N人います」で区切れ、ボタンは独立して読まれる）。最近見た選手の右の年を、絞り込みの中の最後の年にする（絞り込みなしは今のまま通算の最後の年）。テストを足し、確かめる対象を外すと落ちることを確かめる。docs/decisions/title.md に今日までの決定（上の3件）を足し、docs/notes/title-pages.md に該当の記述があれば直す。
3. 確かめる。プレビューで次を確かめ、撮った幅とページを報告に書く：0件の案内の見た目が直す前と同じに見えること・ボタンが欄の外にあること（アクセシビリティツリーで）・押すと絞り込みが外れること／年・タイトル戦で絞ったときの最近見た選手の年（例: 年2025で絞ったときの行）／絞り込みなしの検索結果と最近見た選手が TSF-01 の版と同じこと。iPhone で平野さんに見てもらう操作（TSF-01 の①〜⑤に、この版の直しの確かめを足したもの）を「判断が必要なこと」に書く。#734 に判断待ちのコメントを書く（本文・状態・ラベルは変えない）。

## 止まる条件
- 手順1の前提が食い違う
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- 未マージの work/ ブランチ（work/1211-tsf を除く）が title.js の同じ関数を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
- 差分が title/ の入口の動き（title.js・その CSS）・テスト・docs（docs/decisions/ を含む）の外に出る必要がある
- 絞り込みなしの検索結果・最近見た選手が TSF-01 の版と1件でも違う
- テストが通らない

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（プレビューで止まる）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1212-TSF-02.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 対応中
- ブランチ: work/1211-tsf
- ログ: https://github.com/retroeater/mj/blob/work/1211-tsf/docs/logs/CHAT-1212-TSF-02.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1211-tsf
- 確認用URL: なし
- マージ: 未
- issue: #734
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 295ab2e5）: https://github.com/retroeater/mj-logs/tree/main/guide/295ab2e5

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/295ab2e5/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/295ab2e5/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/295ab2e5/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/295ab2e5/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/295ab2e5/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/295ab2e5/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/295ab2e5.md
