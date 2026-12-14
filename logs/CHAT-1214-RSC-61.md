# CHAT-1214-RSC-61

- 着手日時: 2026-12-14
- 対象issue: #682（閉じている。結果は新しい issue に書く）
- ブランチ: work/1214-rsc-typ（origin/cloudflare から作った）
- 着手時HEAD: a06857d173

## 指示

【Claude作成】Claude Code 向け指示：サイト全体の文字の点検の2回目（11/13 の一度きりのスクリプトを戻して Batch で行い、結果を新しい issue に書いて外す） Chat-Ref: CHAT-1214-RSC-61 マージ: 承認済み（チャットで）。戻すときと外すときの2回。どちらも下の「止まる条件」に1つでも当たればマージしない 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1214-rsc-typ の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。新しい作業ブランチ work/1214-rsc-typ を origin/cloudflare から作る（同じ日の RSC の work/1214-rsc とは分ける）。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
11/13 の文字の点検（#682、指摘102件・実額 $8.13）の後に公開・変更したページ（pro/ の個別ページ・カレンダーのページなど）を含め、公開ページ全体の誤字・表記ゆれ・食い違いをもう一度点検する。11月分の API クレジット（2026-12-17 9:00 JST に失効）の使い道の 5 番目。
決定（2026-12-14、平野さん）

* 11月分の残高の使い道は 1・2・3 → 5（文字の点検）→ 7 → 9 の順（docs/decisions/pros.md の CHAT-1214-RSC-60 の節に記録済み）。この指示は 5
* 11/13 に外した一度きりのスクリプト・ワークフロー・試験を戻して cloudflare にマージし、回収と起票が済んだら外して、その削除もマージすることを承認する（2回のマージ）。ページ・シート・テンプレートは直さない

前提（チャット側。平野さんの決定ではない）

* 戻し方は docs/decisions/site-review.md の CHAT-1113-TYP-02 の節のとおり: `git checkout 1a157a3 -- scripts/oneoff_text_audit.py scripts/tests/test_oneoff_text_audit.py .github/workflows/oneoff-text-audit.yml`、docs/notes/github-actions.md の一覧の行も 1a157a3 の版から戻す。（要確認）今の origin/cloudflare に同名のファイルが無いこと
* 戻した版から変えるのは次だけにする（チャット側の判断）:
   * `RUN_SINCE` を今日（2026-12-14T00:00:00Z）にする（二重送信の止め）
   * ワークフローの Secret を `ANTHROPIC_API_KEY_ONEOFF` に替える（docs/notes/github-actions.md「Claude API のキーの Secret」の決まり）
   * 1回目の Chat-Ref を書いたコメント・docstring に、この Chat-Ref を足す
   * 対象ページの選び方・観点・プロンプト・モデル（Opus 5.5、Batch、effort medium）は 11/13 のまま。新しいページの組（`GROUP_DEPTH` に無いディレクトリ。pro/・calendar/ など）は既定の扱いのまま送り、組の段数を変える必要がありそうなら変えずに報告に書く
* 費用（チャット側の判断）: plan の「見込み」が $15 以下、かつ「最大」が $28 以下なら、`max_cost` 28 で submit する。ワークスペース ryoei-pro-oneoff の今月の残りは約 $31（チャット側の見積もり。Console は見ていない（要確認））
* 前回の指摘との突き合わせ（チャット側の判断）: スクリプトは変えず、回収した指摘を Code が #682 の本文・コメントの102件（と仕分け〈TYP-03〉・回答〈TYP-04・05〉）と照らし、「前回と同じ（#682 No.n、前回の扱い）」「新しい指摘」に分ける。前回「誤った指摘」「直し不要」とした指摘と同じものは、新しい issue の表では末尾の別の節にまとめる
* 結果の置き場所（チャット側の判断）: #682 は閉じているので、新しい issue「ryoei.pro の文字の点検（2回目、2026-12）の結果」を起票し、本文で #682 にリンクする。シートごと・コードの直しの仕分け（TYP-03 のような）は、この指示では行わない（次の指示で行う）
* 待機: Batch の回収は、ワークフローの collect（`wait_minutes` 110）に待たせる。Code の待機は CLAUDE.md の上限15分まで

手順

1. 戻してマージする: 上の「前提」のとおりに戻して直し、`scripts/tests/test_oneoff_text_audit.py` を通す。1a157a3 の版との差分が「前提」に書いた3点だけであることを `git diff 1a157a3 -- <3ファイル>` で確かめてログに引用する。マージ前の作業ブランチでの手動実行は `.claude/rules/workflows.md` に従い、作業ブランチで実行できないときは、11/13（CHAT-1113-TYP-02）と同じく cloudflare へマージしてから plan を実行する（この指示ではそれを承認済みとする）。マージの前に `git branch -r --no-merged origin/cloudflare` を見て、docs/notes/github-actions.md の同じ表の行を変えている未マージの work/ があればログに書く
2. 点検する: cloudflare で mode plan を実行し、見込みと最大の表をログに写す。「前提」の費用の条件を満たせば submit（`max_cost` 28）し、続けて collect（`wait_minutes` 110）を起動する。回収できたら、件数（観点・確からしさ・置き場所ごと）、失敗した要求の数、実額（Batch の usage から）をログに書く
3. 起票して外す: 新しい issue を起票し、指摘の全件を表（番号・観点・URL・該当の文字・直す案・確からしさ・置き場所・理由・前回との対応）で書く。続けて、戻した3ファイルと docs/notes/github-actions.md の一覧の行を外してマージする。docs/decisions/site-review.md の末尾に、この指示の節（決定・結果・実額・起票した issue の番号・もう一度行うときの戻し方〈今回の外す直前のコミット〉）を足す

止まる条件

* 1a157a3 の版との差分が「前提」の3点のほかにも要る、またはテストが通らない（マージしない）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）
* plan の見込みが $15 を超える、または最大が $28 を超える（submit しない。表をログに書いて判断待ち）
* plan・submit・collect のどれかが失敗した、または RUN_SINCE の止めで submit が止まった（2回目の submit をしない）
* collect が Code の待機の上限（15分）で終わらない: run の URL・Batch の ID・状態をログに書いて止まる（回収・起票・外すことは続きの指示で行う。外していないワークフローはそのまま残してよい）
* 回収で失敗した要求が全体の1割を超える（送り直さずに件数を書いて判断待ち）
* 同じ論点の open issue（2回目の文字の点検）や、他のセッションの着手中のコメントがある
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* 外すマージの差分が、戻した3ファイル・docs/notes/github-actions.md の一覧の行・docs/decisions/site-review.md・このログのほかに及ぶ

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1214-RSC-61.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認:
  - 同じ Chat-Ref のコミットは無かった。
  - 0章ゲートは指示文の最後の行で確かめた。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）に欠けは無かった。
  - #682 は閉じている。#682 への着手中のコメントは書かなかった。閉じた issue で、結果は新しい issue に書く指示のため。
  - `search/issues` の「文字の点検」に、開いた同じ主題の issue は無かった。
  - 戻す3ファイルは origin/cloudflare に無く、1a157a3 にあった。
- ログを単独でコミットして push した（8aff87d70a）。
- 戻した: `git checkout 1a157a3 -- scripts/oneoff_text_audit.py scripts/tests/test_oneoff_text_audit.py .github/workflows/oneoff-text-audit.yml`。続けて「前提」の3点を直した。1a157a3 の版との差分（`git diff 1a157a3 -- <3ファイル>`、ステージした状態で取った）を下に引用する。差分はこの3点だけだった:

  ```
  .github/workflows/oneoff-text-audit.yml
  -# 公開ページの誤字・表記ゆれ・食い違いを Claude の Batch API で1回だけ点検する(CHAT-1113-TYP-01、scripts/oneoff_text_audit.py)。
  +# 公開ページの誤字・表記ゆれ・食い違いを Claude の Batch API で1回だけ点検する(CHAT-1113-TYP-01、CHAT-1214-RSC-61、scripts/oneoff_text_audit.py)。
  -          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
  +          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY_ONEOFF }}
  scripts/oneoff_text_audit.py
  -"""公開ページの文字の点検を Claude の Batch API で1回だけ行う、一度きりのスクリプト(CHAT-1113-TYP-01)。
  +"""公開ページの文字の点検を Claude の Batch API で1回だけ行う、一度きりのスクリプト(CHAT-1113-TYP-01、CHAT-1214-RSC-61)。
  -RUN_SINCE = "2026-11-13T00:00:00Z"  # この時刻以降に作った Batch があれば submit を止める(二重に送らない)
  +RUN_SINCE = "2026-12-14T00:00:00Z"  # この時刻以降に作った Batch があれば submit を止める(二重に送らない)
  scripts/tests/test_oneoff_text_audit.py
  -"""oneoff_text_audit.py(CHAT-1113-TYP-01、一度きり)のテスト。Claude API・シートは呼ばない。
  +"""oneoff_text_audit.py(CHAT-1113-TYP-01、CHAT-1214-RSC-61、一度きり)のテスト。Claude API・シートは呼ばない。
  ```

  - `MAX_COST_LIMIT = 100.0  # 指示の上限(CHAT-1113-TYP-01)` のコメントには RSC-61 を足していない。$100 は1回目の指示の上限で、この指示の上限は $28 のため。足すと誤りになる。
- docs/notes/github-actions.md「ワークフローの一覧」の `oneoff-text-audit.yml` の行も 1a157a3 から戻した。`research-candidates.yml` の行の後に入れた。行の中の2か所を、ワークフローに合わせて直した:
  - Secret の名前を `ANTHROPIC_API_KEY_ONEOFF` にした。
  - Chat-Ref に CHAT-1214-RSC-61 を足した。
- テストを回した: `python3 -m unittest scripts.tests.test_oneoff_text_audit scripts.tests.test_workflows_table` と全体（3319件）。**2件が失敗した**:
  1. `test_oneoff_text_audit.ResultTest.test_generator_for`: 期待値 `scripts/generate_jpml_pros.py` に対して、結果は空だった。
     - 原因: `jpml_pros.html` とその生成スクリプトが 0b2305a4bc（chore: retire jpml_pros.html and its generator）で外され、`regenerate.OUTPUT_OVERRIDES` から無くなった。
     - 前提の3点とは関係がない。1回目より後のリポジトリの変更で起きた。
  2. `test_pip_require_hashes.RepositoryTest`: ワークフローの76行目 `packages: anthropic==1.7.0 google-auth requests` が、要件のファイルの外の指定として止められた。
     - 原因: 2f712488d0（2026-12-07、pip の走査を広げた）から、pip はすべて要件のファイルとハッシュで入れる決まりになった。
     - 直すには `packages: -r scripts/requirements-anthropic.txt` などに替える必要がある（research-candidates.yml は173行目でこの形）。google-auth・requests の要件のファイルも並べる。
- どちらのテストを通すにも、1a157a3 の版から「前提」の3点のほかの差分が要る:
  - 1件目は、テストの期待値か、テストに使う URL を今あるページに替える。
  - 2件目は、ワークフローの pip の入れ方を替える。
- 止まる条件「1a157a3 の版との差分が「前提」の3点のほかにも要る、またはテストが通らない」に当たった。**マージせず、plan・submit・collect も行わず、ここで止まる。**
- 戻した3ファイルと github-actions.md の行は、コミットせず作業ツリーに置いたまま。コンテナと一緒に消える。続きの指示では、上の戻し方と3点の直しをやり直す。
- マージ前の確認の分を先に確かめた。`git branch -r --no-merged origin/cloudflare` のうち、docs/notes/github-actions.md を変えるのは origin/work/1103-ryo5 だけだった。変える行は `fetch-x-posts.yml` の行だけで、`oneoff-text-audit.yml` の行とその前後の行とは重ならない。
- 新しいページの組の段数（`GROUP_DEPTH`）は、plan まで進めなかったので見ていない。

## 報告

- 状態: 判断待ち / 続き: CHAT-1214-RSC-62
- ブランチ: work/1214-rsc-typ
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1214-RSC-61.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1214-rsc-typ
- 確認用URL: なし
- マージ: ログと決定のみ（止まる条件に当たり、戻す側のマージをしなかった）
- issue: #682（閉じたまま。コメントなし）。新しい issue は起票していない
- 判断が必要なこと:
  - 止まる条件に当たった。テストを通すには、1a157a3 の版から「前提」の3点のほかに次の2つの差分が要る。足してよいか:
    1. `test_generator_for` の期待値を、今ある生成ページの URL と生成スクリプトに替える。`jpml_pros.html` は 0b2305a4bc で外された。
    2. ワークフローの pip の入れ方を、要件のファイルとハッシュの形（`-r scripts/requirements-anthropic.txt` ほか）に替える。2f712488d0 からの決まり。
  - Secret `ANTHROPIC_API_KEY_ONEOFF` のワークスペース `ryoei-pro-oneoff` は、月の支出上限が $30 である。今月はほかの一度きりの作業（RSC-60 で $3.10）にも使っている。submit の最大 $28 を送る前に、上限を上げるかどうか。
- 未確認の項目:
  - 料金表（`PRICES`、2026-11-13 に確かめた値）が今も同じかは確かめていない。plan の前に確かめる。
  - 新しいページの組（pro/・calendar/ など）の段数が足りるかは、plan で要求の数を見るまで分からない。
- エラー: テスト2件の失敗（上の「判断が必要なこと」。原因はどちらも 1回目より後のリポジトリの変更）

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj eee45ef0）: https://github.com/retroeater/mj-logs/tree/main/guide/eee45ef0

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/eee45ef0/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/eee45ef0/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/eee45ef0/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/eee45ef0/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/eee45ef0/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/eee45ef0/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/a06857d1.md
