# CHAT-1218-RSC-78

- 着手日時: 2026-12-18
- 対象issue: なし（RSC-74 の (3) の続き）
- ブランチ: work/1218-rsc-78-log（ログと決定）、work/1218-rsc-78（書き込みのコード。マージしない）
- 着手時HEAD: b74fb7af68

## 指示

【Claude作成】Claude Code 向け指示：CHAT-1216-RSC-74 の (3) で集めた他団体のタイトル（130人・324件）を、R_候補の「候補」タブへ未照合の行として書き込む（API は呼ばない。コードはマージしない）
Chat-Ref: CHAT-1218-RSC-78
マージ: ドキュメントのみ（規則を変えない）なので cloudflare へ入れてよい〈このログと決定の記録だけ。書き込みのコードはマージしない〉
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1218-rsc-78 と work/1218-rsc-78-log の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。書き込みのコードは新しい work/1218-rsc-78 を、ログと決定は新しい work/1218-rsc-78-log を、どちらも origin/cloudflare から作る。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: work/1218-rsc-78-log は削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）。work/1218-rsc-78 はマージせず、削除もしない（終わったら平野さんが画面で消す）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1216-RSC-74 の (3)（連盟の外の団体・大会のタイトル）の結果は、今はそのログの表にしかない。採るかどうかを平野さんがシートで見られるように、候補タブへ未照合の行として移す。
決定（2026-12-18、平野さん）

* 他団体のタイトルは、R_候補の「候補」タブに置き、使い道（ページに出すか、どのシートに入れるか）は後で決める
* 新しいシートは作らない

前提（チャット側。平野さんの決定ではない）

* 元のデータは cloudflare にマージ済みの docs/logs/CHAT-1216-RSC-74.md の「(3) 連盟の外のタイトル」の表（324行、列は 名前・団体・大会・タイトル・期・年・出典URL・同名の可能性）。チャット側が mj-logs の写しで見た行の数は 324（要確認）
* RSC-74 の調べのコード（work/1216-rsc-74）は平野さんが画面で消した。書き込みはそのコードに頼らず、cloudflare にある候補タブの書き込みの部品（research_candidates.py の候補タブの定数・行の形）を使う
* 種別の文字: 候補タブの今の種別と重ならない文字を Code が選び、ログに書く。Z（RSC-74 の別名の候補）とは分ける
* 列の割り当ての案（実物の列に合わせて変えてよい）: 対象キー＝名前、候補＝「団体・大会／タイトル／期・年」、出典＝出典URL、確度＝未照合、状態＝空、備考＝「CHAT-1216-RSC-74 の (3)」と、同名の可能性が ○ なら「同名の可能性」
* 公開の記録なので、ログに名前を書いてよい。ただし表を写し直さず、件数と種別の文字だけを書く（表は RSC-74 のログにある）
* Anthropic API は呼ばない（費用 $0）。書くのは候補タブだけで、ほかのシート・タブは読むだけ

手順

1. docs/logs/CHAT-1216-RSC-74.md の表の行数と、候補タブの書き込みの部品・今の種別を確かめる。行数が 324 でなければ止まる。表の形（列）が前提と違えば止まる
2. work/1218-rsc-78 で一度きりの書き込みを作る（既にある仕組みで書けるならそれを使い、新しいコードを最小にする）。dry-run で書く行の数と列の割り当てを確かめてから本番を1回だけ回し、run の番号・書いた行の数・種別の文字をログに書く。テストを足したなら、候補タブの外に書かないことを含める
3. work/1218-rsc-78-log でこのログを入れ、上の「決定」を docs/decisions/pros.md の「## 2026-12-16（CHAT-1216-RSC-72〜74、11月分の残りの使い道）」の節に足して、cloudflare へマージする（今の内容を読み、矛盾して判断が要るときだけ止まる）

止まる条件

* 表の行数が 324 でない、または表の列が前提と違う
* 候補タブの外に書く処理が動いた、または書いた行の数が表の行数と違う（違ったら二度目は回さない）
* 候補タブに同じ備考（CHAT-1216-RSC-74 の (3)）の行が既にある（二重に書かない）
* Anthropic API を呼ぶ処理が動いた
* work/1218-rsc-78-log の差分が、このログ・docs/decisions/pros.md の外に出る
* docs/decisions の今の内容が上の決定と矛盾していて、どちらが正か判断が要る
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり（work/1218-rsc-78-log だけ。work/1218-rsc-78 はマージしない）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1218-RSC-78.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj b74fb7af）: https://github.com/retroeater/mj-logs/tree/main/guide/b74fb7af

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/b74fb7af/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/b74fb7af/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/b74fb7af/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/b74fb7af/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/b74fb7af/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/b74fb7af/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/b74fb7af.md
