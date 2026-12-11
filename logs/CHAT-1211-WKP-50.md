# CHAT-1211-WKP-50

- 着手日時: 2026-12-11
- 対象issue: #564（#298 は経緯の参照）
- ブランチ: work/1211-wkp-search
- 着手時HEAD: 8cefcd068e

## 指示

【Claude作成】Claude Code 向け指示：test_search_match で選手ごとの検索語を1回だけ作って使い回し、check-assets の所要の余裕を広げてマージする（案2'、#564・#298） Chat-Ref: CHAT-1211-WKP-50 マージ: 承認済み（チャットで）。条件: (1) テスト（`python3 -m unittest discover -s scripts/tests` と node のテスト）が通り、テストの件数が変わらない (2) 作業ブランチで `scripts/` を変えた push を起こし、check-assets が success。所要が今（52〜53秒）より縮むことをログに書く (3) cloudflare との差分（`git diff --name-only origin/cloudflare...HEAD`）が test_search_match のテストのファイル・CHAT-1211-WKP-49 と このログ・docs/decisions だけ (4) 自己レビューで直していない要修正が残らない。1つでも満たさなければマージせずに止まる 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1211-wkp-search の作成と push、cloudflare へのマージを許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1211-wkp-search を使う（work/1211-wkp-test は CHAT-1211-WKP-49 でマージ済みのため、名前を分ける）。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1211-WKP-49 で check-assets のテストを回す回が 52〜53秒（課金1分）になったが、60秒までの余裕が7〜8秒しかない。test_search_match の `test_each_index_same_players_same_order` の重い計算を減らし、余裕を広げる。
決定（2026-12-11、平野さん）

* WKP-49 の案2'（テストの中で、選手ごとの引く語〈`league.keys(...)`・`pro.searchKeys(p)`〉を1回だけ作って使い回す。比べる結果は同じ）を入れる
* 上の「マージ:」の行の条件 (1)〜(4) をすべて満たしたら Code が cloudflare へマージしてよい（ほかの問いと分けて聞いた）

前提（チャット側。平野さんの決定ではない）

* WKP-49 の見込み: 手元で 6.4秒 → 1秒前後（内訳からの推定で、作って測っていない）、2プロセスに分けた後のジョブで約3秒の短縮。手元の前後の所要を測ってログに書く
* テストが確かめていること（5つの索引で同じ選手が同じ順に出ること）が変わらないことを、変更の前後で確かめる（意図的に索引を1つ壊すと、変更の前と後の両方で落ちることを手元で確かめる）
* WKP-49 の自己レビューの提案3件（#564 に移したもの）と、WKP-48 のマージ後の確かめ（チャット側が朝の報告で確かめる）は、この指示では扱わない

手順

1. CHAT-1211-WKP-49 のログの `## 報告` の状態の末尾に `/ 続き: CHAT-1211-WKP-50` を足し、「判断が必要なこと」に回答（案2' を採る）を書く。決定を docs/decisions/automation.md に足す
2. 案2' を入れ、手元で前後の所要と、確かめていることが変わらないこと（前提の壊し方）を確かめる
3. 自己レビュー（docs/notes/self-review.md）。往復は2回まで。作業ブランチで `scripts/` を変えた push を起こし（このテストの変更の push で足りる）、check-assets の所要を書く。origin/cloudflare を取り込んで「マージ:」の行の条件を確かめ（確かめた一覧をログに書く）、`git push origin work/1211-wkp-search:cloudflare` でマージする。#564 にコメントする（本文・状態・ラベルは変えない）

止まる条件

* 「マージ:」の行の条件のどれかを満たさない（満たさなかった条件と中身を書く）
* 使い回すとテストが確かめていることが変わる（変わる点を書いて止まる）
* 未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare` で確かめる）が同じテストのファイルを変えている、または取り込みで衝突する
* 取り込みで docs/decisions・docs/logs の末尾の追記どうし以外の衝突が出た（docs/notes/branch-operations.md が解き方を決めている衝突は除く）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。check-assets のテストを回す回の所要（前・後）と、60秒までの余裕を報告に書く
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1211-WKP-50.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 2a2b83b2）: https://github.com/retroeater/mj-logs/tree/main/guide/2a2b83b2

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/2a2b83b2/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/2a2b83b2/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/2a2b83b2/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/2a2b83b2/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/2a2b83b2/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/2a2b83b2/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/758a4759.md
