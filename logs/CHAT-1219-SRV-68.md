# CHAT-1219-SRV-68

- 着手日時: 2026-12-19
- 対象issue: #734
- ブランチ: work/1219-srv-notes（origin/cloudflare から作った）
- 着手時HEAD: 9b74503e59（origin/cloudflare）

## 指示

【Claude作成】Claude Code 向け指示：#734 に移したレビューの小さな提案（コメントとテストだけ）をまとめて直す
Chat-Ref: CHAT-1219-SRV-68
マージ: 承認済み（条件つき。差分が scripts/tests/ の下とコメントの行だけのとき。docs/notes/chat-side-operations.md「平野さんの判断とマージの許可」の 2026-12-08 の例外）
貼る時機: いつでも（CHAT-1218-SRV-66・CHAT-1219-SRV-67 と別のセッションに貼ってよい。作業ブランチは別）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1219-srv-notes を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
これまでのレビューで見送って #734 に移した、コメントとテストだけの小さな提案をまとめて直し、#734 に散らばった持ち越しを減らす。見た目・動き・宣言は変えない。
決定（2026-12-19、平野さん）

* #734 に移した小さな提案（コメントとテストだけ）は、1本の指示でまとめて直す（案A。直さずに記録のまま閉じる案B・次にそのファイルに触るときに直す案C は採らない）

前提（チャット側。平野さんの決定ではない）

* 対象（出どころのログの `## 経過` の表の行。今の実物と食い違えば、その行だけ外してログに書く）:
   1. CHAT-1213-SRV-45: `assets/calendar.js` のコメント「描き直しは refresh() に任せる」を「描き直すかは refresh() が決める」の趣旨に
   2. CHAT-1213-SRV-47: theme-color のテストの `rule()` は行頭の同じセレクタの規則1つだけを見るので、詳細度の高い別セレクタや `@media` の中の上書きは見逃す。`簡略化:` の1行をテストに足す
   3. CHAT-1213-SRV-54: `style.css` の名前の欄の上のコメント「今は効いていない」を、計算上の高さが auto で見た目が変わらない、の意味が分かる言い方に
   4. CHAT-1213-SRV-54: houou/ の節の頭の「字は --mj-n-text」を、候補の行で後の節が --mj-n-text にするのは行の中の灰色の字だけ、に合わせる
   5. CHAT-1216-SRV-64: `style.css` 7行目の「同じ表の「怪しい」も1件ずつ確かめて消した」を「同じ表の「怪しい」も1件ずつ確かめ、効かないものを消した(2026-12-15〜16、CHAT-1215-SRV-55〜61・CHAT-1216-SRV-64)」に
   6. CHAT-1216-SRV-64: `html:has(.mj-video-list, .mj-live) { scrollbar-gutter: stable }` に残す理由のコメントを足す（理由は git log・決定から取る。見つからなければ「（理由は未確認）」と書かず、この行を外して報告する）
   7. CHAT-1212-SRV-41: `wayhome.py` の `簡略化:` の「pro/ だけを作り直したとき」の「だけ」を、update-live-channel.yml が pro/ のほかに5ページも作ることに合わせる
   8. CHAT-1213-SRV-55 で #734 に移したコメントの指摘（3811 の「期の行の区画…は箱を作らない」、3644 の「地の色」を「面の色」に）。宣言の削除・変更が要るもの（使われない変数・効かない宣言）は対象外
* `style.css` を変えたら `style.min.css` を書き直す（コメントは配信物から落ちるので `style.min.css` は変わらない見込み。変われば止まる）
* calendar.js・wayhome.py は他の系列の受け持ち（LVP・動画の系列）だが、コメントの言い方だけなので、SRV で直す（チャット側の判断）
* 受け持ちの外のファイルで、受け持ちの未マージのブランチが同じ行を変えていれば、その行だけ外して報告する

手順

1. #734 に着手のコメントを書く（本文・状態・ラベルは変えない）。`git branch -r --no-merged origin/cloudflare` で、変えるファイルの同じ行を変えている未マージの work/ が無いかを確かめる
2. 上の対象を直す。テストをすべて流す（Python と node）。2 で足すのは `簡略化:` の1行（テストの判定は変えない）。`style.min.css` を書き直し、差が無いことを確かめる
3. 差分だけをサブエージェントに1回レビューさせる（docs/notes/self-review.md）。要修正がコメントの食い違いだけなら直して「収束」の上限の内で再レビューしてよい。止まる条件に当たらなければ cloudflare へマージし、#734 に直した一覧と外した一覧をコメントする

止まる条件

* 差分に、`scripts/tests/` の下とコメントの行のほか（宣言・コード・生成物・`style.min.css` の中身）が入る
* テストが1件でも通らない
* レビューで、宣言・コードの変更が要る指摘が出た
* 範囲の外を変える必要が出た（マージせずに止まる）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり（止まる条件に当たったらマージしない）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1219-SRV-68.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 9b74503e）: https://github.com/retroeater/mj-logs/tree/main/guide/9b74503e

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/9b74503e/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/9b74503e/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/9b74503e/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/9b74503e/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/9b74503e/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/9b74503e/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/0b2fe638.md
