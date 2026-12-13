# CHAT-1213-CAV-04

- 着手日時: 2026-12-13
- 対象issue: なし（#727・#728 は経緯の参照。どちらも closed）
- ブランチ: work/1213-cav-furuhashi
- 着手時HEAD: 2fd1556a6f

## 指示

【Claude作成】Claude Code 向け指示：/calendar/ の告知動画の見本の選手を古橋崇志に替えた第3版を作って確定し、制作のスクリプトと文書をマージする Chat-Ref: CHAT-1213-CAV-04 マージ: 承認済み（チャットで。下の「止まる条件」をすべて満たすときだけ。告知の期間中だが、変わるのは scripts/promo_video/calendar/ と文書だけで、/calendar/ とそれが読むファイルは変えない） 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1213-cav-furuhashi を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
/calendar/ の告知動画（CHAT-1213-CAV-03 で第2版を確定・マージ済み）の見本の選手を、白鳥翔から古橋崇志に替えた第3版を作って平野さんへ送る。平野さんは、2026-12-14 18:00 に予約した X の投稿の動画を、この第3版に差し替える。第3版を確定版として、制作のスクリプトと文書を cloudflare へマージする。
決定（2026-12-13、平野さん）

* 告知動画の見本の選手を古橋崇志にする（CHAT-1213-CAV-02 の「見本の選手は白鳥翔」を置き換える。docs/decisions/page-release.md の「2026-12-13（CHAT-1213-CAV-02）」の節）
* 予約済みの投稿（2026-12-14 18:00）の動画を、古橋崇志の版に差し替える（白鳥翔の版は投稿に使わない）
* 古橋崇志と、検索の途中で候補に並ぶほかの選手の写真・名前・「（所属・入会期）」は、そのまま映してよい
* 構成・秒・テロップ・題は第2版のまま（題の2行目「推しの予定を、自分のカレンダーに」、最後のテロップ「カレンダーに追加して、自動で更新」）。変わるのは選手にかかわる所（入力する名前・候補・写真・シートの見出し）だけ
* 下の止まる条件を満たせば、第3版を平野さんが見る前でも確定として扱い、マージしてよい（見て直したくなったら、別の指示で直す）

前提（チャット側。平野さんの決定ではない）

* チャット側が 2026-12-13 にその時点の origin/cloudflare の実物で確かめたこと: 見本の選手は scripts/promo_video/calendar/capture.mjs の定数 `PLAYER`（'白鳥翔'）と `SLUG`（'sho.shiratori.23'）。README.md の撮り方・止まる条件の行と、docs/notes/page-announcement.md「実例」の表の /calendar/ の行（「カレンダー /calendar/（動画の確定 2026-12-13）」で始まる行）に白鳥翔の名前がある
* チャット側が同じ時に確かめたこと: 古橋崇志の予定のファイルは pro/takashi.furuhashi.21/plans.ics。2026-12-13 以降の予定は1件（2026-12-15 の放送）。2026-12-16 以降に撮ると0件になり、capture.mjs の止まる条件に当たる
* （要確認）入力の途中（「古」「古橋」「古橋崇」）で候補に並ぶ選手と件数、古橋崇志のシートの見出し。撮る前に本番で確かめ、報告に書く
* チャット側の判断: 選手を切り替えられる仕組み（引数・環境変数）は作らず、定数を古橋崇志に置き換える（見本の選手は1人で、白鳥翔の版は投稿に使わないため）
* チャット側の判断: 名前が3字から4字になるので、場面「選手」（13〜19秒）の中の打つ時機は動いてよい。場面の境目の秒（2.5・6・9.5・13・19・23.5・27）は第2版と同じにする
* チャット側の判断: docs/notes/page-announcement.md「実例」の表の /calendar/ の行は、古い記述を消して第3版の内容に置き換える（選手の名前・第3版で確定・「投稿は平野さん（未）」のまま）。規則の行は変えない。投稿の日時・URL・投稿文の実例は、投稿の後の指示で足す

手順

1. 本番の /calendar/ を capture.mjs と同じ条件（iPhone 13 の幅・空の localStorage・UA に mj-internal）で開き、古橋崇志の名前を1字ずつ入れたときの候補（名前と件数）・古橋崇志のシートの見出しと選択肢・plans.ics の撮る日以降の予定の件数を確かめる。古橋崇志が候補に出ない・シートが開かない・予定が0件なら止まる。
2. capture.mjs の見本の選手を古橋崇志に置き換え、コメント・README.md の記述も合わせる。第3版を撮って合成し、合成後の mp4 から題・候補・古橋崇志のシート・最後のテロップのコマを抜いて目で確かめる（写真が白いままでない、古橋崇志の名前が映る、白鳥翔のシートが映らない）。長さ・解像度・音量・場面の境目の秒・撮った日時・候補に並んだ選手を報告に書く。
3. 自己レビュー（docs/notes/self-review.md）を行う。動画の画面・秒を変えない要修正は直して上限内で再レビューし、変えるものと上限超えは止まる。通ったら mp4（calendar-promo-v3.mp4）を SendUserFile で平野さんへ送り、docs/notes/page-announcement.md「実例」の表の /calendar/ の行を置き換え、「マージ:」の行のとおりマージする。動画はリポジトリに入れない。

止まる条件

* 古橋崇志が候補に出ない、古橋崇志のシートが開かない、シートの選択肢が3つでない
* 撮る時点で、古橋崇志の予定（plans.ics の当日以降）が0件（別の選手に替えず、止まって報告する）
* 本番の /calendar/ の形が capture.mjs の止まる条件（見出しと行・placeholder・Mリーグのシート）に当たった
* 場面の境目の秒・題・テロップが第2版から変わる、または選手にかかわる所のほかの画面が第2版から変わる（本番の表示が変わっていたときを含む。変わった点を報告に書いて止まる）
* 長さが型の 15〜30秒から外れる、またはテロップが 2秒未満になる
* cloudflare との差分が scripts/promo_video/calendar/・docs/notes/page-announcement.md・docs/logs/・docs/decisions/ の外に及ぶ（/calendar/ のページ・assets・生成のスクリプトは変えない）
* docs/notes/page-announcement.md「実例」の表に、前提の /calendar/ の行が無い、または別の指示で既に書き換えられている
* 未マージの work/ ブランチが scripts/promo_video/calendar/ の同じ行（見本の選手の定数とその記述）を変えている
* 自己レビューの要修正が、動画の画面・秒を変える直しを求める、または上限を超える
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1213-CAV-04.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 2fd1556a）: https://github.com/retroeater/mj-logs/tree/main/guide/2fd1556a

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/2fd1556a/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/2fd1556a/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/2fd1556a/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/2fd1556a/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/2fd1556a/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/2fd1556a/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/f41e2de5.md
