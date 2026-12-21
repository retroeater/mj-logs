# CHAT-1222-SRV-83

- 着手日時: 2026-12-22
- 対象issue: #734
- ブランチ: work/1219-srv-icon（CHAT-1221-SRV-82 の続き）
- 着手時HEAD: 7d79512d4b

## 指示

【Claude作成】Claude Code 向け指示：check-assets の許可リストに favicon.svg を足し、work/1219-srv-icon（サイトのアイコン）を cloudflare にマージする
Chat-Ref: CHAT-1222-SRV-83
マージ: 承認済み（チャットで）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。未マージの work/1219-srv-icon を続けて使う（CHAT-1221-SRV-82 の判断待ちの作業をマージするため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1221-SRV-82 は、check-assets が新しい `favicon.svg` を「許可リストに無い配信対象」として落としたので止まった。許可リストに1語足して check-assets を通し、サイトのアイコン（CHAT-1219-SRV-71・74）を本番に入れる。
決定（2026-12-22、平野さん）

* `.github/workflows/check-assets.yml` の最上位の許可リストに `favicon.svg` を足す（全ページが宣言して配る公開のファイルなので、`.assetsignore` ではなく許可リスト）
* 作業ブランチで check-assets を流して通ったら、work/1219-srv-icon を cloudflare にマージする（2026-12-21 のマージの承認〈CHAT-1221-SRV-82〉のまま）

前提（チャット側。平野さんの決定ではない）

* SRV-82 の報告: 取り込み（衝突は decisions とサイトマップの lastmod だけ）・全ページの再生成・HTML の差分（4,432 枚がすべて宣言の2行だけ）・テストは済んでいる。check-assets の失敗は run 50830274223 で、許可リストに無いのは `favicon.svg` だけ
* 許可リストの行は `favicon.ico` を含む1行（SRV-82 の経過の「原因」）。`favicon.ico` の後に `favicon.svg` を足す形を想定（要確認）
* ワークフローの変更なので、`.claude/rules/workflows.md` のとおり、マージ前に作業ブランチで check-assets を手動実行して確かめる
* 取り込みのたびに cloudflare 側の生成物が進むので、取り込みで生成物が衝突したら SRV-82 と同じく cloudflare 側を採って作り直す。作り直した後も、HTML の差分が宣言の2行だけであることを確かめる

手順

1. #734 に着手のコメントを書く（本文・状態・ラベルは変えない）。CHAT-1221-SRV-82 のログの `## 報告` の状態の末尾に `/ 続き: CHAT-1222-SRV-83` を足す。work/1219-srv-icon の SRV-82 の報告の後のコミットがログだけかを確かめる。`git branch -r --no-merged origin/cloudflare` で、`.github/workflows/check-assets.yml` の許可リストの行を変えている未マージの work/ が無いかを確かめる
2. 許可リストに `favicon.svg` を足し、足した行の前後をログに引用する。origin/cloudflare を取り込み（必要なら）、テスト（Python・JS）を流し、作業ブランチで check-assets を手動実行して通ることを確かめる（run の番号を書く）。上の「決定」を docs/decisions/site-review.md の SRV-71・74 の節の後に記録する
3. cloudflare へマージする（docs/notes/branch-operations.md「マージするとき」）。本番のトップの head の2行、`/favicon.svg`（200・image/svg+xml）、`/favicon.ico` の差し替えを確かめる。#734 に結果をコメントする（閉じない）

止まる条件

* #734 が閉じている、他セッションの着手中コメントがある
* work/1219-srv-icon に、SRV-82 の報告の後にログのほかのコミットがある
* 未マージの work/ ブランチが、check-assets.yml の許可リストの同じ行を変えている
* check-assets が、`favicon.svg` のほかの理由で落ちる
* 取り込みで衝突した: 生成されたページの衝突は上の前提のとおり作り直して解く。両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* 取り込んだ後の差分に、SRV-82 の報告の範囲（宣言の2行・`favicon.*`・`page.py` の `HEAD_TEMPLATE`・`test_site_icon.py`・docs・サイトマップの lastmod）と、この指示の許可リストの1語のほかの変更がある
* テストが通らない
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）
* マージの後の再生成の失敗は、mtsuku などの「生成に失敗したページを飛ばしました」だけなら止まらない（関係しない失敗として報告に書く）
* 本番の反映が 15 分たっても古いままなら、判断待ちにせず「未確認の項目」に書いて完了にする

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1222-SRV-83.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 同じ Chat-Ref のコミットなし。#734 は open、他セッションの着手中コメントなし（最後は SRV-82 の判断待ち）。指示欄の末尾は指示文の最後の行と一致。雛形の行は揃っている。work/1219-srv-icon の SRV-82 の報告の後のコミットはログだけ（7d79512d4b、報告の確認用URL の行の直し）。check-assets.yml を変えている未マージの work/ は無い

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj d30565ad）: https://github.com/retroeater/mj-logs/tree/main/guide/d30565ad

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/d30565ad/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/d30565ad/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/d30565ad/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/d30565ad/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/d30565ad/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/d30565ad/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/d30565ad.md
