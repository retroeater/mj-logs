# CHAT-1218-WRT-06

- 着手日時: 2026-12-18
- 対象issue: #787（作る）・#788（公開）
- ブランチ: work/1218-wrt-4（CHAT-1218-WRT-04 の続き）
- 着手時HEAD: f5a8370cd5

## 指示

【Claude作成】Claude Code 向け指示：jpml/ に平野さんの判断（通過の2部門・規定なしの見せ方・公開のときに回すもの）を反映し、決定を記録する（#787・#788） Chat-Ref: CHAT-1218-WRT-06 マージ: 判断待ちで止まる（直した後のプレビューを見てから決める） 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。未マージの work/1218-wrt-4 を続けて使う（CHAT-1218-WRT-04 の続きのため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1218-WRT-04 の「判断が必要なこと」への平野さんの答えを jpml/ に反映し、公開のとき（#788）に回すものを #788 と docs/decisions に残す。CHAT-1218-WRT-04 の続き。
決定（2026-12-18、平野さん）

* 通過回数・通過率の2部門は、第1期の間も出す。上限（50位・同点は55人まで）を超えても、通過者を全員載せてよい（同点の群れで切って0件にしない。0件で生成を止めない）。JPMLリーグだけに効かせる
* 規定なしの部門は、部門の見出しのすぐ下に「規定なし（出場5期以上の選手がいないため）」の1行を常に出す（ⓘ を開くまで分からない形はやめる。部門ごとの規定の値に合わせた文にする）。仮置きの「全員が対象です」の文言は削る（0以下・.500 未満など載せる下限は残るため不正確）
* 暫定の作り（「表示」が Y の行の数の下限0・first_term の間は空でもトップを出す）は、公開のとき（#788）に外し、ほかの大会と同じく範囲の外なら止まる形に戻す
* AI 検索の大会の文脈とデータ（`data-jpml.json`・Worker の大会・注記の検査）は、公開のとき（#788）に足す
* pro/ の個別ページの大会の欄の JPMLリーグは、公開のとき（#788）に足す（公開の指示が大きくなるなら、公開の後の別の指示に分ける）
* 仮置きの文言のうち、空のトップ「成績は第1期の終了後に載せます。」と、0件の部門「該当する選手はいません」は、このままでよい

前提（チャット側。平野さんの決定ではない）

* 判断の元は CHAT-1218-WRT-04 のログの「判断が必要なこと」。連続通過が第2期まで0件になること・個人成績の部門別が「1期」で順位なしになること・最高到達が決勝の行が入るまで「予選通過（1期）」になることは、平野さんに伝えたうえで今のままとする（チャット側の判断）
* tie.test.mjs の直し（6aa821b16e）は CHAT-1218-WRT-05 で単独で cloudflare に入った。origin/cloudflare を取り込むと同じ変更が重なる（衝突しない見込み。要確認）

手順

1. CHAT-1218-WRT-04 のログの `## 報告` の状態の末尾に `/ 続き: CHAT-1218-WRT-06` を足す。origin/cloudflare を取り込み（必要なら）、上の決定のうち今回の分（通過の2部門・規定なしの1行・文言）を実装する。ほかの大会の生成物が変わらないことを `regenerate-page.yml` の `dry_run`・`compare_ref: origin/cloudflare` で確かめる（jwrc/・wrcr/・houou/・ouka/ の差分0）。
2. 決定を docs/decisions の分野のファイルに「2026-12-18（CHAT-1218-WRT-06）」として記録し、docs/notes/jpml-top.md を直す。#788 の本文に「公開のときにすること」（暫定の作りを外す・AI 検索を足す・pro/ の欄を足す〈分けてよい〉）を足し、#787 に反映した旨をコメントする。
3. 作業ブランチのプレビューと仮のデータ（コミットしない）で、規定なしの1行と、通過者が55人を超える仮のデータで通過の2部門が全員出て止まらないことを確かめ、画面の写しと気づいた点をログに書いて止まる（マージは判断待ち）。自己レビューは docs/notes/self-review.md のとおり。

止まる条件

* 未マージの work/ ブランチが、変えるファイルの同じ行・関数・節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* `compare_ref` の比べで、ほかの大会の生成物に差分が出た（直してから再び比べる。直せなければ止まる）
* テスト（check-assets.yml）が通らない
* 本番のデータ・シートに書く必要が出た（書かずに止まる）
* 決定に無い仕様で迷ったら、仮置きして進め、仮置きの一覧を「判断が必要なこと」に書く

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり（プレビューの確認待ちで止まる）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1218-WRT-06.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 4201d655）: https://github.com/retroeater/mj-logs/tree/main/guide/4201d655

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/4201d655/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/4201d655/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/4201d655/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/4201d655/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/4201d655/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/4201d655/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/19abde6d.md
