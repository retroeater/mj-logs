# CHAT-1223-GDI-08

- 着手日時: 2026-12-23
- 対象issue: #492
- ブランチ: work/1223-gdi-tidy
- 着手時HEAD: 47ba236c

## 指示

【Claude作成】Claude Code 向け指示：許可ドメインを表にし、文書に埋めたスクリプトを scripts/ へ移し、退役した文書への参照を片付ける（#492 の案16・17・18）
Chat-Ref: CHAT-1223-GDI-08
マージ: 条件つき承認
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-gdi-tidy を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-gdi-tidy の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1223-gdi-tidy を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
ガイド文書の棚卸しの改善案（#492）のうち、規則を変えない片付け3つ。文書を読む量を減らし、今の状態と過去の経緯を見分けやすくする。
決定（2026-12-22、平野さん）

* 案16・17・18を行う（20案をすべて採用。docs/decisions/operations.md「2026-12-22（CHAT-1223-GDI-01、#492）」）

前提（チャット側。平野さんの決定ではない）

* 実物は 2026-12-23 14:10 ごろの origin/cloudflare で読んだ。案ごとに分けた作業で、CHAT-1223-GDI-07（案9、完了）の続きではない。同じ論点の往復は起きていない
* 3つとも、規則・手順の中身・環境の設定は変えない。文書の形、スクリプトの置き場所、参照の文だけを変える
* 案16: docs/notes/cloud-sessions.md「ネットワーク」の「環境に追加した許可ドメイン」は、今許可しているホストと、外したホストの経緯が同じ箇条書きに混ざっている。ホストの一覧ではない行（PC のローカルのセッションの行）も1つ混ざっている
* 案17: 埋め込みは2か所。docs/notes/perf-baseline.md「スクリプトの全文」と、docs/notes/cloud-sessions.md「WebKit（Safari 相当）で撮る」の wk390.py。どちらも「写して使う」と書かれ、今も使う手順（#734 は open で、直した後に同じ測り方で比べる）
* 案18: docs/new-site-design.md は退役済みで、有効な決まりは移し終えている（docs/decisions/site-review.md）。直すのは、退役した文書を今の正のように指している文だけ。「退役した〜から移した」のような由来の記述と、docs/decisions/・docs/lighthouse-baseline.md・docs/astro-migration-study.md・handover-archive-2026.md の記録、文書そのものは変えない

手順

1. 案16: 許可ドメインの一覧を「今許可しているホスト」の表（ホスト・足した日・使い道・記録の場所）と「外したホスト」の表（ホスト・外した日・理由）に分ける。日付・用途・未確認の注記・気をつけること（足したときに既存の一覧が置き換わった件、Wayback の読めなかった件など）は落とさず、表に入らない長い経緯は表の下に短くまとめる。ホストの一覧ではない行は合う節へ文面のまま移す。get_environment で実物を読めるなら照らし、違いがあれば環境は変えずに、文書を直せる分は直して報告に書く。
2. 案17: 埋め込みのスクリプトを scripts/ の下のファイルにする（置き場所と名前は Code が決める。perf-baseline の一式は1つのディレクトリにまとめる）。中身は変えない（置き場所が変わって動かなくなる所だけ直してよく、直した行をログに書く）。文書からは全文を消し、ファイルの場所と動かし方を書く。`.assetsignore` で公開の対象外になっていること、文書から取り出した元の文とファイルが一致すること、perf-baseline の手元で動くもの（本番へ要求を送るものを除く）と wk390.py（WebKitGTK を入れられれば）が動くことを確かめる。scripts/ の説明の一覧に載せる決まりがあれば従う。
3. 案18: docs/new-site-design.md を指す文を全部探し、上の前提のとおり直す所と残す所に分けて、一覧をログに書く。直す所は、有効な内容が今ある場所を指す文に替える。移し先が無い・今も有効か決められない決まりが見つかったら、直さずに報告に書く。 3つが済んだら、docs/decisions/operations.md の CHAT-1223-GDI-01 の節の案16・17・18に「→ 済」（この指示）の注記を付ける。マージの後、#492 に結果をコメントする（閉じない）。

止まる条件

* 前提が食い違う、#492 に作業中の着手中コメントがある（CHAT-1223-GDI-01〜07 のものを除く）
* 規則・手順の中身を変える必要が出た、または環境の設定を変える必要が出た（その案だけ外して残りを進め、報告に書く）
* origin/cloudflare との差分が次の範囲を出る: docs/notes/cloud-sessions.md、docs/notes/perf-baseline.md、scripts/（新しく置くファイルと、要るならそのテスト）、docs/notes/static-generation.md（スクリプトの説明）、案18で直す docs/notes/ の行、docs/handover.md（関連文書の表と、この3つを指す行）、`.claude/rules/webkit.md`（手順を指す文が変わるとき）、docs/decisions/operations.md、docs/logs/。範囲の外の食い違いは直さずに報告か issue に書き、範囲の内の直しは「マージ:」の行のとおり進める
* 新しい依存を足す必要が出た
* 未マージの work/ ブランチが、変える文書の同じ節を変えている（重なる案だけ外して進め、外したものと理由を報告に書く。全部が重なるときだけ止まる）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-GDI-08.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 97f19706）: https://github.com/retroeater/mj-logs/tree/main/guide/97f19706

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/97f19706/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/97f19706/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/97f19706/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/97f19706/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/97f19706.md
