# CHAT-1207-FLT-15

- 着手日時: 2026-12-07
- 対象issue: #722（閉じたまま）
- ブランチ: work/1207-flt-order
- 着手時HEAD: e613c4bb1

## 指示

【Claude作成】Claude Code 向け指示：AI 検索のデータの生成（ask_data*）を、読む生成物を作るページの後に動かすよう RUN_LAST を直し、条件を満たせば cloudflare へマージする
Chat-Ref: CHAT-1207-FLT-15
マージ: 承認済み（チャットで。下の「止まる条件」をすべて満たすときだけ。2026-12-07 19:32 に平野さんが、この条件でのマージをほかの問いと分けて認めた）
貼る時機: いつでも（CHAT-1207-FLT-14 は完了。FLT-12〜14 と同じセッションでよい）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1207-flt-order の作成と push、cloudflare へのマージを許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1207-flt-order を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1207-FLT-14 の報告の「判断が必要なこと」への回答。`generate_ask_data.py` などの AI 検索のデータの生成が、読む生成物（`title/search.json` など）を作るページより先に動くことがあり、1回遅れのデータになる。`scripts/regenerate.py` の `RUN_LAST` を直して、生成物を読むページが必ずその生成物を作るページの後に動くようにする。

### 決定（2026-12-07、平野さん）
- 順のずれを直す（19:31、案 A）
- AI 検索のデータの生成（`ask_data` で始まる生成）を、読む生成物を作るページより後に動くよう `RUN_LAST` に並べ、並びの検査を足してテストが通り、差分が `scripts/regenerate.py`（と docs・テスト）だけで、作り直すページの数と種類が変わらず順番だけが変わる（前後の表で確かめる）なら、マージしてよい。見た目・生成物が変わらない変更なのでプレビューは見ない（19:32）

### 前提（チャット側。平野さんの決定ではない）
- 今の形（cloudflare の `scripts/regenerate.py`、行番号は目安）: `RUN_LAST = ("pro_pages", "ask_data_schedule", "top_page")`（128 行目付近）、`run_order()`（368 行目付近）は RUN_LAST のページを最後にその並びで動かし、ほかは渡された順のまま
- 洗い出し: 各 `ask_data*` の生成スクリプトが読む、ほかのページの生成物（`title/search.json`・`pro/search.json`・`pro/plans.json` などのファイルの読み込み）を `grep` で洗い出し、その生成物を作るページより後に動く並びにする。`ask_data*` 以外でも、ほかのページの生成物を読むのに先に動きうるページが見つかれば、同じ形で直してよい（見つけたものと根拠の行を報告に書く）
- 例外: title/ と live/ は期ページで互いの生成物を読み合う（#690、`RUN_LAST` の上のコメント）。輪なので順では解けず、今の並び（live/ が先）のまま。検査もこの組を例外として扱う
- 並びの検査の案: 「ページ X の生成スクリプトが読む生成物を作るページ Y が、`run_order()` の結果で X より前に来る」ことを、洗い出した組（表で持つ）について確かめる。表は `SHARED_GENERATORS` とは別の、生成物の読み込みの組として持つか、既存の仕組みで足りるかは Code が決める（実装が1つだけの抽象化は作らない、CLAUDE.md「コード規約」）。どちらにしたかと理由を報告に書く
- 前後の表: `all` と、各生成スクリプトだけが変わったときの `--changed` のそれぞれで、`run_order()` の結果（ページの並び）を変更の前（origin/cloudflare）と後で出し、ページの集合が同じで並びだけが変わったことをログに載せる
- マージ後の自動の作り直し（regenerate-page.yml）は、`scripts/regenerate.py` の変更で選ばれるページがあれば動く（シートを読む）。その差分は止まる条件に当てない（今回の変更による差分かどうかで見る）

## 手順
1. #722（閉じている）にこの指示の着手をコメントする（再び開かない）。未マージの work/ ブランチとの重なりを `git branch -r --no-merged origin/cloudflare` で確かめる。洗い出しと、変更の前の表を作る
2. 上の前提の形に直す（`RUN_LAST` の並び・近くのコメント・docs/notes/static-generation.md の該当の記述）。並びの検査を足す。テスト。変更の後の表を作り、前の表と比べる。CLAUDE.md の自己レビュー（docs/notes/self-review.md）を行う
3. 止まる条件に当たらなければ、スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから、CLAUDE.md「ブランチ運用」のとおり cloudflare へマージする（読み書きするかどうかは Code がワークフローとスクリプトで確かめる）。マージ後、#722 に SHA と `Chat-Ref: CHAT-1207-FLT-15` をコメントする（閉じたまま）

## 止まる条件（1つでも当たればマージせずに止まる）
- 前後の表で、作り直すページの集合が変わる（増える・減る）
- title/ と live/ の組のほかに、順では解けない読み合い（輪）が見つかった（並びを決めずに、組と選択肢を報告に書く）
- 差分に、`scripts/regenerate.py`・docs・テスト以外が入る
- 決定に無い形を選ぶ必要が出た
- テストが通らない（変更と無関係な失敗は、原因を報告に書いて止まらない）
- （未マージの work/ ブランチとの重なり）未マージの work/ ブランチが `scripts/regenerate.py` の同じ行・関数を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く）
- origin/cloudflare の取り込みで衝突した: `docs/decisions/*.md`・`docs/logs/` の末尾の追記どうしは docs/notes/branch-operations.md のとおり解く。両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる。取り込んだ後はテストと前後の表の確かめをやり直す
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1207-FLT-15.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 対応中
- ブランチ: work/1207-flt-order
- ログ: https://github.com/retroeater/mj/blob/work/1207-flt-order/docs/logs/CHAT-1207-FLT-15.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1207-flt-order
- 確認用URL: なし
- マージ: 未
- issue: #722
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj e613c4bb）: https://github.com/retroeater/mj-logs/tree/main/guide/e613c4bb

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/e613c4bb/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/e613c4bb/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/e613c4bb/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/e613c4bb/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/e613c4bb/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/e613c4bb/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/e613c4bb.md
