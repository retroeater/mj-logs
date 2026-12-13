# CHAT-1213-RSC-58

- 着手日時: 2026-12-13
- 対象issue: #388
- ブランチ: work/1213-rsc-b（調べのコード。RSC-57 から続けて使う。マージしない）・work/1213-rsc-log（ログと決定）
- 着手時HEAD: e550c6e3ea（work/1213-rsc-log を origin/cloudflare へ早送りしたもの）

## 指示

【Claude作成】Claude Code 向け指示：CHAT-1213-RSC-57 の続き。11件以上の31人の本（表E の1229件）を全件、楽天ブックスで引き直して表にする（一度きり、シートは読むだけ、Claude API は使わない） Chat-Ref: CHAT-1213-RSC-58 マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい〈調査だけの指示〉（このログ・決定の記録・CHAT-1213-RSC-57 のログの直しだけを work/1213-rsc-log から入れる。work/1213-rsc-b のコードはマージしない） 作業ブランチ: クラウドセッションで実行する。未マージの work/1213-rsc-b を続けて使う（RSC-57 のコードがあるため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。ログと決定は work/1213-rsc-log を使う（マージ済みなら origin/cloudflare へ早送り） 作業ブランチの片付け: work/1213-rsc-log は削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）。work/1213-rsc-b はマージせず、削除もしない（終わったら平野さんが画面で消す） 貼る時機: いつでも（RSC-57 と同じセッションに貼る） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1213-rsc-b と work/1213-rsc-log の push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1213-RSC-57 で件数だけにした、11件以上の31人の本（表E、1229件）を全件表にする。チャット側が目を通し、本人の本を拾う。
決定（2026-12-13、平野さん）

* 表E の31人の本を全件出す（20:58 ごろ。20:23 の「麻雀の本に関わらず検索する」の追記は RSC-57 に反映されなかったので、この指示で行う）
* 本の発売日・正式な書名は、平野さんが丸善ジュンク堂の画面で確かめる（20:25 ごろ。12/12 の「外のサイトのページをスクリプトでまとめて読まない」の決定のまま。チャット側は、採る本に丸善ジュンク堂の検索リンクを付けた表を作る）
* RSC-57 の判断待ちへの回答: 1 表C・表D は、チャット側が沖ヒカル（パチスロの本4冊）・杉浦幸（写真集3冊）の7冊を選び、平野さんへ「書籍」シートの形の行を渡した。ほかは同姓同名の別人と見た。2 表E は全件を見る（この指示）

前提（チャット側。平野さんの決定ではない）

* 対象の31人は RSC-57 のログの「表E」の登録名。引き方・除き方は RSC-57 と同じ（楽天を引き直してよい）
* 出し方: 31人とも全件を、RSC-57 の表C と同じ形（`登録名｜タイトル｜著者表記｜出版社｜発売日（楽天の表記）｜ISBN13｜共著｜麻雀らしい`）で、表F としてこのログに書く（ソートキー順・人の中は発売日の新しい順）。表D に出た13件も表F に含める
* 1回の run は待機の上限15分に収まるように分ける

手順

1. CHAT-1213-RSC-57 のログの `## 報告` の「判断が必要なこと」を「なし（回答: CHAT-1213-RSC-58 の決定の3点目。CHAT-1213-RSC-58 で記録した）」に直す（手順3で入れる）
2. 31人を引き、表F をこのログの `## 経過` に書く。run の番号・人数・要求の数・エラーの数・所要時間、人ごとの件数が RSC-57 と同じかも書く。分岐: 楽天が届かない・認証や上限のエラー → 応答を書いて止まる
3. work/1213-rsc-log でこのログと RSC-57 のログの直しを入れ、上の「決定」を docs/decisions/pros.md の末尾に「## 2026-12-13（CHAT-1213-RSC-58、…、#388）」の節で書き、cloudflare へマージする（今の内容を読み、矛盾して判断が要るときだけ止まる）。issue へのコメントはしない

止まる条件

* 手順2の分岐で止まるとき
* どのシートにも書く処理が動いた・Claude API を呼んだ
* work/1213-rsc-log の差分が、このログ・CHAT-1213-RSC-57 のログ・docs/decisions/pros.md の外に出る
* docs/decisions の今の内容が上の決定と矛盾していて、どちらが正か判断が要る
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり（work/1213-rsc-log だけ）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1213-RSC-58.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 48fad100）: https://github.com/retroeater/mj-logs/tree/main/guide/48fad100

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/48fad100/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/48fad100/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/48fad100/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/48fad100/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/48fad100/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/48fad100/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/f41e2de5.md
