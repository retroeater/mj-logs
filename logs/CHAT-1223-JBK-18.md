# CHAT-1223-JBK-18

- 着手日時: 2026-12-23
- 対象issue: #576
- ブランチ: work/1223-jbk
- 着手時HEAD: 101d3a110e

## 指示

【Claude作成】Claude Code 向け指示：女流勉強会 /study/ に part74・part75 を入れて作り直し、cloudflare へマージして公開する（#576。CHAT-1223-JBK-17 の続き）
Chat-Ref: CHAT-1223-JBK-18
マージ: 承認済み（チャットで）
貼る時機: いつでも（CHAT-1223-JBK-17 と同じセッションの続きでよい）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-jbk の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。未マージの work/1223-jbk を続けて使う（CHAT-1223-JBK-17 の成果物をマージするため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1223-JBK-17 で用意した公開の変更に、タブに無かった part74・part75 を加えて作り直し、cloudflare へマージして /study/ を公開する。本番を確かめ、#576 を閉じる。
決定（2026-12-23、平野さん）

* タブ「女流勉強会」に part74・part75 の2行を入れて作り直したうえで、cloudflare へマージ（公開）してよい

前提（チャット側。平野さんの決定ではない）

* 平野さんには、part74（k1qvNP4p-Kg）・part75（WwQaITGAbaI）の2行をタブの末尾に貼ってから返事をするよう頼んだ。貼ったことは未確認（手順1で確かめる）
* チャット側は CHAT-1223-JBK-17 のプレビューを Chrome（PC の幅）で見て、一覧・part73 の各話・≡ のメニューに崩れが無いことを確かめた。その時の「最新話」は part73 だった
* CHAT-1223-JBK-17 の「判断が必要なこと」への答え（チャット側の判断）: 一覧の自分自身の canonical はそのまま（docs/notes/cloudflare.md の基準のとおり）。work/1221-top・work/1223-abt と重なる2か所（`scripts/tests/test_navbar.py` の href の数、`docs/notes/static-generation.md` のページの一覧の行）は、後から入るほうが解く
* 生徒の名前は、ログ・issue に書かない（件数だけ）

手順

1. CHAT-1223-JBK-17 のログの状態が「判断待ち」・マージが未であることを確かめ、状態の末尾に `/ 続き: CHAT-1223-JBK-18` を足す。#576 に着手中のコメントを書く。`origin/cloudflare` を取り込む。`regenerate-page.yml` を作業ブランチの ref で本実行し（`study study_episodes`）、一覧が42回・最新話が part75 になり、part74・part75 の各話ができ、`sitemap-study.xml` にも入ったことを確かめる。
2. テスト・検査をやり直し、プレビューで一覧と part74・part75 の各話（スマホと PC の幅。講師・MC の写真、前後のエピソード）を確かめる。通ったら cloudflare へマージする。
3. マージの後、docs/new-page-checklist.md の段2「公開後の確かめ」のうち Code でできるもの（check-run、本番の HTML・`x-robots-tag`・`navbar.js`・サイトマップ・`llms.txt`・`/study` の転送）を確かめる。すべて通ったら、残る作業「生徒の名前をタブに入れる（平野さんの手作業。入れた回から順に出る）」を、同じ主題の issue が無いことを確かめて起票し、#575・#576 に公開の日とマージの SHA をコメントして #576 を閉じる（completed。「状況:」のラベルがあれば外す）。通らないものがあれば閉じずに報告する。

止まる条件

* CHAT-1223-JBK-17 のログの状態・マージが前提と違う、#576 が閉じている、他セッションの着手中コメントがある
* タブに part74・part75 のどちらかが無い（マージせずに止まり、無い回を報告する）、生成が止まった
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する（`test_navbar.py` の href の数は、取り込んだ後の実際の件数に合わせてよい）。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* CHAT-1223-JBK-17 からの差分が、cloudflare の取り込み・part74・part75 の追加で変わる生成物・タブとシートの更新の反映・ログと決定のほかに及ぶ
* テスト・検査・プレビューの確かめのどれかが通らない（マージせずに止まる）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（マージの SHA と、本番で確かめた結果を入れる）
* CHAT-1223-JBK-17 のログの「判断が必要なこと」に、上の決定と前提の答えを書く
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-JBK-18.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 0章: 指示欄の末尾が指示文の最後の行と一致することを確かめた。Chat-Ref の重複なし。冒頭の雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は揃っている
- 作業ブランチ: work/1223-jbk はリモートにあり未マージ（ローカルと同じ 101d3a110e）。続きの指示なので続けて使う

## 報告

- 状態: 対応中

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 548232be）: https://github.com/retroeater/mj-logs/tree/main/guide/548232be

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/548232be/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/548232be/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/548232be/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/548232be/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/548232be.md
