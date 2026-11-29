# CHAT-1130-LVP-64

- 着手日時: 2026-11-30
- 対象issue: #362
- ブランチ: work/1129-lvp-promo
- 着手時HEAD: 49dede026

## 指示

【Claude作成】Claude Code 向け指示：LVP-63 の続き（告知動画の第2版。検索の前に結果が絞られている絵を直し、場面6・7のテロップを替えて、王位戦の決勝を取り込んだ後の本番から撮り直す） Chat-Ref: CHAT-1130-LVP-64 マージ: 判断待ちで止まる 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1129-lvp-promo への push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。CHAT-1129-LVP-63 の続きなので、リモートの work/1129-lvp-promo を使う（LVP-63 のログと `scripts/promo_video/live/` がある。マージ済みでないことを `git merge-base --is-ancestor origin/work/1129-lvp-promo origin/cloudflare` が偽であることで確かめる。真なら止まる）。origin/cloudflare を取り込んでから始める（手順は docs/notes/cloud-sessions.md「作業ブランチの用意」） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
平野さんが LVP-63 の初版（`live-promo-b.mp4`）を見て、直す点を決めた。直して本番から撮り直し、第2版を送る。告知の期間中（LVP-63 の着手から投稿まで）なので、live/ の生成・assets/live.js・style.css は変えない。
決定（2026-11-29〜30、平野さん）

* 場面3: 「清水香織」を入れる前から結果が絞られて見えるのを直す。入れる前は、絞られていないトップ（または入れる前の状態）が映り、入れてから絞られるように見せる
* 場面6のテロップから数を外す（例「タイトル戦を選んで期ごとに」。文言は Code が画面に合わせて決めてよい）
* 場面7のテロップを、期のページで言える文に替える（例「期・ステージごとに整理」）。本数は投稿文の「3600本以上」で伝える
* 撮る前に、その時点の YouTube の動画の一覧を取り込む（王位戦の決勝を入れるため）。→ チャット側が 2026-11-30 00:01 JST に取り込みを起動し済み（下の前提）
* ほかは LVP-63 の初版のまま（見本の選手は清水香織、場面6は十段戦）

前提（チャット側。平野さんの決定ではない）

* 取り込み（update-live-channel、apply=true）は run 46276059684 で 2026-11-30 00:01 JST に起動し、update・yotei・regenerate がすべて成功した。再生成 a27ab3715 で live/oui/51/f.html（第51期王位戦 決勝）ができ、トップの説明文は「放送対局動画3684本（965対局）」になった（チャット側が cloudflare の生成物で確かめた。本番に出ているかは Code が確かめる）
* 場面3で結果が先に絞られて見える原因（撮る側が `?q=` で開いている・入力を一度に入れている・前の場面の状態が残っているなど）は、チャット側は確かめていない。Code が初版のコマと制作のスクリプトで確かめ、原因と直し方をログに書く
* 王位戦の決勝が入ったことで、トップの「決勝」「動画」の段の先頭が変わる。場面2で段の見出し「ライブ」「動画」「決勝」が映ることは、撮った後に確かめ直す
* テロップの数を変えたので、page-announcement.md の「撮る前に、変えた文言・数が映る場面を全部探す」に従う
* 本番の読み取りは間を空ける（UA に `mj-internal`、続けて送ると 429）

手順

1. 本番に a27ab3715 の版（トップの説明文「3684本（965対局）」と live/oui/51/f.html）が出ていることを確かめる。初版のコマと制作のスクリプトから、場面3で結果が先に絞られて見える原因を確かめ、ログに書く
2. 制作のスクリプトを直し（場面3の入力の見せ方、場面6・7のテロップ）、本番から撮り直して第2版を作る。LVP-63 の手順2と同じ確かめ（テロップごとに名指すものが映るか・白いコマ・下の端から10%・最初のコマ・締め）を行い、表にする。場面3は、入力の前のコマに絞られていない状態が映り、入力の後に「清水香織」の行だけになることをコマで確かめる
3. mp4 を `SendUserFile` で送る。作業ブランチに制作のスクリプトと README を push し、#362 に第2版を送ったことをコメントする

止まる条件

* 他セッションの着手中コメントが #362 にあり、まだ終わっていない
* 本番に a27ab3715 の版が出ていない（Workers Builds が終わっていないなら、待って確かめ直す。15分待っても出なければ止まる）
* 場面3を直すために live/ の生成・assets/live.js・style.css を変える必要が出た（告知の期間中なので、変えずに止まる）
* 「清水香織」の検索で第1期鳳匠戦 決勝の行が出ない、または件数が20未満か60を超える
* 動画の長さが 40秒を超える

完了条件

* mp4 を送ったら、判断待ちで止まる（マージしない）。平野さんが見て、直すか確定かを決める
* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1130-LVP-64.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 作業中

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 358efe77）: https://github.com/retroeater/mj-logs/tree/main/guide/358efe77

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/358efe77/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/358efe77/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/358efe77/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/358efe77/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/358efe77/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/358efe77/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/a27ab371.md
