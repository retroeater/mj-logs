# CHAT-1218-WRT-05

- 着手日時: 2026-12-18
- 対象issue: #787（コメントだけ）
- ブランチ: work/1218-wrt-5
- 着手時HEAD: 0b9d0385d1

## 指示

【Claude作成】Claude Code 向け指示：落ちている AI 検索のテスト tie.test.mjs の直し（6aa821b16e）だけを cloudflare へ入れる Chat-Ref: CHAT-1218-WRT-05 マージ: 承認済み（チャットで。テストの直し1件だけ。下の「止まる条件」に当たれば止まる） 貼る時機: いつでも（2026-12-19 04:00 JST の run-daily の前が望ましい） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1218-wrt-5 を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1218-WRT-02 の WRC 第20期の反映で、`workers/ask/test/tie.test.mjs` の「問われた順位の同率」が cloudflare で落ちている。CHAT-1218-WRT-04 の作業ブランチ work/1218-wrt-4 にある直し（コミット 6aa821b16e）だけを、jpml/ の変更を含めずに cloudflare へ入れ、2026-12-19 04:00 JST の run-daily のテストが落ちないようにする。
決定（2026-12-18、平野さん）

* tie.test.mjs の直し（6aa821b16e）を、jpml/ とは別に単独で cloudflare へマージしてよい

前提（チャット側。平野さんの決定ではない）

* 直しの中身は CHAT-1218-WRT-04 のログ「今回と無関係に落ちていたテスト」の節のとおり（期待を「同率の3位〈客野直・山脇千文美の2人〉」に直す。Worker の動きは変えない）。6aa821b16e がこのファイルだけを変えているか（要確認）
* work/1218-wrt-4 は判断待ちのまま残す（このマージの後に jpml/ をマージするときは、同じ変更が既に入っている状態で取り込む）

手順

1. origin/cloudflare から work/1218-wrt-5 を作り、6aa821b16e を cherry-pick する。差分が `workers/ask/test/tie.test.mjs` だけであることをログに書く。
2. 作業ブランチで check-assets.yml を手動実行し（Worker のテストを含む）、success を確かめる。あわせて、cherry-pick の前の origin/cloudflare で同じテストが落ちることをログに書く（直しが効いている証拠）。
3. 止まる条件に当たらなければ cloudflare へ入れ（docs/notes/branch-operations.md「マージするとき」のとおり）、check-runs の success を確かめる。#787 に「テストの直しを単独で cloudflare に入れた」旨をコメントする（本文・状態・ラベルは変えない）。

止まる条件

* 6aa821b16e が `workers/ask/test/tie.test.mjs` 以外のファイルを変えている
* cherry-pick で衝突した（解かずに止まる）
* 作業ブランチの check-assets が failure（tie.test.mjs 以外のテストが落ちるときも、直さずに止まって一覧を書く）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1218-WRT-05.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 0b9d0385）: https://github.com/retroeater/mj-logs/tree/main/guide/0b9d0385

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/0b9d0385/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/0b9d0385/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/0b9d0385/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/0b9d0385/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/0b9d0385/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/0b9d0385/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/19abde6d.md
