# CHAT-1213-CAV-03

- 着手日時: 2026-12-13
- 対象issue: なし（#727・#728 は経緯の参照。どちらも closed）
- ブランチ: work/1213-cav-video
- 着手時HEAD: b2fc3241ca（7a47b3c2a4 に origin/cloudflare を取り込んだマージ）

## 指示

【Claude作成】Claude Code 向け指示：/calendar/ の告知動画の文言2か所を直して第2版で確定し、制作のスクリプトと文書をマージする Chat-Ref: CHAT-1213-CAV-03 マージ: 承認済み（チャットで。下の「止まる条件」をすべて満たすときだけ。告知の期間中だが、変わるのは scripts/promo_video/calendar/ と文書だけで、/calendar/ とそれが読むファイルは変えない） 貼る時機: CHAT-1213-CAV-02 の完了または判断待ちの後 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。未マージの work/1213-cav-video を続けて使う（CHAT-1213-CAV-02 の制作のスクリプトを直してマージするため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1213-CAV-02 の判断待ち（初版を見て、直すか確定か）への回答。/calendar/ の告知動画の文言を2か所直した第2版を作って平野さんへ送り、それを確定版として、制作のスクリプトと文書を cloudflare へマージする（docs/notes/page-announcement.md「進め方」の4・5）。X への投稿と後片付けは、この指示に含めない。
決定（2026-12-13、平野さん）

* 題の2行目を「大会と選手の予定を、自分のカレンダーに」から「推しの予定を、自分のカレンダーに」に替える
* 19〜23.5秒（白鳥翔のシートで止める場面）のテロップを「追加した予定は自動で更新」から「カレンダーに追加して、自動で更新」に替える（CHAT-1213-CAV-02 の「判断が必要なこと」の2つ目への回答。画面に予定そのものが映らないため、文を画面に合わせる）
* ほかの場面・秒・テロップは初版のままで確定
* 直しの2か所が入っていれば、第2版を平野さんが見る前でも確定として扱い、制作のスクリプトと文書をマージしてよい（マージされるのは公開されないフォルダと文書だけのため。第2版を見て直したくなったら、別の指示で直す）

前提（チャット側。平野さんの決定ではない）

* チャット側が 2026-12-13 に作業ブランチ work/1213-cav-video の実物で確かめたこと: 題の2行目は scripts/promo_video/calendar/composition/index.html の `#t2`（`.tagline`、font-size 50px）、テロップは scripts/promo_video/calendar/compose.py の `CAPTIONS` の5つ目（"player" から "end"）
* チャット側の判断: 題の2行目は 15字になるので、幅に収まるなら字の大きさを pro/ と同じ 56px に戻してよい（収まらなければ 50px のまま。選んだ値を報告に書く）
* チャット側の判断: 撮り直すか、撮ったコマを使い回して合成だけやり直すか（`REUSE_CAPTURE=1`）は、作業フォルダのコマが残っているかで決めてよい。撮り直すときは capture.mjs の止まる条件（本番の形・白鳥翔の予定が0件でない）にそのまま従う
* チャット側の判断: CHAT-1213-CAV-02 の自己レビュー2回目の提案（capture.mjs の `advance(page, 800)` に理由のコメントが無い）は、この指示で直す（要るなら理由のコメントを足し、要らないなら縮めるか消す。消す・縮めるときは撮り直して、場面の秒が変わらないことを確かめる）
* チャット側の判断: 文書の記録先は docs/notes/page-announcement.md「実例」の表（動画の行を1行足す。/calendar/ には専用の docs/notes の資料が無いため、「告知動画」の節は作らず、作り直しの手順は scripts/promo_video/calendar/README.md を指す）。投稿の日時・URL・投稿文の実例は、投稿の後の指示で足すので、この指示では書かない（「投稿は平野さん（未）」の形にする）。docs/notes/page-announcement.md の規則の行は変えない

手順

1. CHAT-1213-CAV-02 のログの `## 報告` を読み、状態が判断待ちであることを確かめる（違えば止まる）。そのログの状態の末尾に `/ 続き: CHAT-1213-CAV-03` を足す。
2. 決定の2か所を直し、README.md の場面・テロップの記述も合わせる。前提の提案（`advance(page, 800)`）を直す。第2版を作り、合成後の mp4 から題のコマ（0秒付近）と 19〜23.5秒のコマを抜いて、新しい文言が映っていること・古い文言が残っていないこと・題の2行目が幅からはみ出していないことを目で確かめる。長さ・解像度・音量を初版と同じ形で報告に書く。
3. 自己レビュー（docs/notes/self-review.md）を行う。動画の画面・秒を変えない要修正は直して上限内で再レビューし、変えるものと上限超えは止まる。通ったら mp4（calendar-promo-v2.mp4）を SendUserFile で平野さんへ送り、docs/notes/page-announcement.md「実例」の表に /calendar/ の行を足し、「マージ:」の行のとおりマージする。動画はリポジトリに入れない。

止まる条件

* CHAT-1213-CAV-02 のログの状態が判断待ちでない、または work/1213-cav-video がリモートに無い
* 合成後のコマで、新しい文言2か所のどちらかが映っていない、古い文言が残っている、題の2行目が幅からはみ出している
* 長さが型の 15〜30秒から外れる、またはテロップが 2秒未満になる
* 直しの2か所と前提の提案のほかに、場面・秒・ほかのテロップが初版から変わる（撮り直しで本番の表示が変わっていたときを含む。変わった点を報告に書いて止まる）
* 撮り直しのときに、capture.mjs の止まる条件（本番の /calendar/ の形・白鳥翔の候補とシート・白鳥翔の予定が0件）に当たった
* cloudflare との差分が scripts/promo_video/calendar/・docs/notes/page-announcement.md・docs/logs/・docs/decisions/ の外に及ぶ（/calendar/ のページ・assets・生成のスクリプトは変えない）
* docs/notes/page-announcement.md「実例」の表の今の内容が、足す行と矛盾する（同じ趣旨の行があるだけなら止めず、置き換え・拡張して報告に書く）
* 自己レビューの要修正が、動画の画面・秒を変える直しを求める、または上限を超える
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1213-CAV-03.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj f980e949）: https://github.com/retroeater/mj-logs/tree/main/guide/f980e949

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/f980e949/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/f980e949/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/f980e949/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/f980e949/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/f980e949/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/f980e949/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/f41e2de5.md
