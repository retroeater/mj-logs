# CHAT-1219-SRV-70

- 着手日時: 2026-12-19
- 対象issue: #734
- ブランチ: work/1219-srv-img（origin/cloudflare から作った）
- 着手時HEAD: 1ed6a6b699（origin/cloudflare）

## 指示

【Claude作成】Claude Code 向け指示：出どころの画像3点（125_arr_hoso.png・avatar.svg・twitter.svg）をやめて既存の部品に代え、各話の代わりの絵の取りこぼしを直す

Chat-Ref: CHAT-1219-SRV-70

マージ: 判断待ちで止まる

貼る時機: いつでも（CHAT-1219-SRV-69・71 と別のセッションに貼ってよい。作業ブランチは別）

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1219-srv-img を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
出どころがフリー素材の画像3点を使うのをやめ、サイトに既にある部品に代える。あわせて、動画の各話のページで画像がすぐ失敗したときに代わりの絵に替わらない取りこぼしを直す（#734）。

### 決定（2026-12-19、平野さん）
- `img/125_arr_hoso.png`（動画のサムネイルが読めないときの代わりの絵）: 使うのをやめる。CHAT-1219-SRV-67 の判断1 の案A: 放送対局のページと同じ透明の 1×1 の GIF（data URI）にして、枠の灰色の地を見せる。画像のファイルは消す
- `img/avatar.svg`（写真の無い人の絵）: CHAT-1219-SRV-67 の判断2 の案A: 名前の頭の1字の丸（`.is-initial`）にそろえる。X の写真が無い人（最初から avatar.svg の人）は、生成のときに丸の `<span>` を焼き込む
- `img/twitter.svg`（段位戦の成績の詳細の X へのリンク）: CHAT-1219-SRV-67 の判断3 の案A: `scripts/lib/sns_icons.py` の `SNS_ICONS["X"]`（インラインの SVG、`currentColor`）に代え、暗い配色の `invert` の規則（style.css の `img[src$="twitter.svg"]`）を消す
- 各話のページの代わりの絵の取りこぼし（CHAT-1219-SRV-67 の判断5）: この指示で一緒に直す

### 前提（チャット側。平野さんの決定ではない）
- 使っている箇所・直し方の詳細・既存の形（LVP-66・log/ の透明 GIF、各 JS の `.is-initial`）は CHAT-1219-SRV-67 のログ `## 経過` の表と判断1〜3・5 の案のとおり。今の実物と食い違えば、その箇所だけ外して報告する
- リーグの図の顔（SVG の `<image>`）は丸の部品が無いので、図の中に丸と頭の1字を描く手当てが要る（SRV-67 の判断2 の悪い点）。形は Code が決めてよい。理由をログに書く
- 作り直しのページが多い（SRV-67 の見積もりで live/ 971・saikyo/ 667 など）。生成スクリプトは他の系列の受け持ちを含む（動画の系列・LVP・最強戦の系列〈SNU〉・PRP など）。変えた受け持ちの外のファイルと差分の要点を、受け持ちごとにログに書く（チャット側が伝言で見てもらってから、マージの指示を出す。CHAT-1209-SRV-13 と同じ形）
- 暗い配色の `invert` の規則を消すと style.css の宣言が変わる。2026-12-19 の決定で、style.css 7行目の `/*!` のコメントは「次に style.css の宣言を変える指示で一緒に直す」ので、この指示で直す（CHAT-1219-SRV-68 の判断1、文面は CHAT-1216-SRV-64 の要修正の案）
- 撮り比べ: 直した箇所は 390px・1280px の明暗で前後を撮ってログに添付する。直していないページで、既知のノイズ（CHAT-1213-SRV-55 などのログのとおり）のほかの違いが出ないことを撮り比べで確かめる。代わりの絵・頭の1字が出る状態は、写真・サムネイルの要求を落として作ってよい

## 手順
1. #734 に着手のコメントを書く（本文・状態・ラベルは変えない）。`git branch -r --no-merged origin/cloudflare` で、変えるファイルの同じ関数・行を変えている未マージの work/ が無いかを確かめる（重なる対象だけ外して進め、外したものと理由を報告に書く。全部が重なるときだけ止まる）
2. 上の4件を直し、style.css 7行目のコメントを直して `style.min.css` を書き直し、テスト（Python と node）を足して流す。足したテストは、確かめる対象を外すと落ちることを確かめる。作り直しが要るページを再生成する
3. 撮り比べ・差分だけのサブエージェントのレビュー（docs/notes/self-review.md）を行い、プレビューで確かめる。受け持ちの外のファイルの差分の要点を受け持ちごとにログに書き、判断待ちで止まる

## 止まる条件
- #734 が閉じている、同じ論点の open issue・他セッションの着手中コメントがある
- 未マージの work/ ブランチが、変えるファイルの同じ関数・行を全部の対象で変えている
- 直していないページの撮り比べで、既知のノイズのほかの違いが出た
- テストが通らない
- レビューで、決定の外の変更が要る指摘が出た（直さずに報告する）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1219-SRV-70.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 1ed6a6b6）: https://github.com/retroeater/mj-logs/tree/main/guide/1ed6a6b6

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/1ed6a6b6/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/1ed6a6b6/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/1ed6a6b6/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/1ed6a6b6/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/1ed6a6b6/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/1ed6a6b6/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/7ab9338f.md
