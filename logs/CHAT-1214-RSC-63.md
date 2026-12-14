# CHAT-1214-RSC-63

- 着手日時: 2026-12-14
- 対象issue: #682（閉じている。結果は新しい issue に書く）
- ブランチ: work/1214-rsc-typb（RSC-62 の作業ブランチを続けて使う。origin/cloudflare を merge で取り込んだ）
- 着手時HEAD: 3434a4fbf7

## 指示

【Claude作成】Claude Code 向け指示：文字の点検の2回目の続き（CHAT-1214-RSC-62 の判断待ちへの回答。pro/ を1組にまとめ、費用の条件を替えて、点検・起票・外すまで行う） Chat-Ref: CHAT-1214-RSC-63 マージ: 承認済み（チャットで）。戻すときと外すときの2回。どちらも下の「止まる条件」に1つでも当たればマージしない 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1214-rsc-typb の push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。未マージの work/1214-rsc-typb を続けて使う（RSC-62 で戻した3ファイル・テストの直し・ログをコミット済みのため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1214-RSC-62（判断待ち）の続き。RSC-62 で止まった費用の条件を替えて進める。RSC-61・62 の目的のまま: 11/13 の文字の点検（#682、指摘102件・実額 $8.13）の後に公開・変更したページ（pro/ の個別ページ・カレンダーのページなど）を含め、公開ページ全体の誤字・表記ゆれ・食い違いをもう一度点検する。11月分の API クレジット（2026-12-17 9:00 JST に失効）の使い道の 5 番目。
決定（2026-12-14、平野さん）

* RSC-62 の判断待ちへの回答: `GROUP_DEPTH` に `"pro": 1` を足して pro/ を1組にまとめ（RSC-62 の手元の見積もりで要求 277・見込み約 $18・最大約 $74）、モデルは Opus 5.5 のまま行う。費用の条件は、1回目と同じ形の「plan の見込み $20 以下、かつ最大がスクリプトの上限 $100 以下」に替える（RSC-61・62 の「見込み $15・最大 $28」を置き換える）。ワークスペース ryoei-pro-oneoff の上限（$120、今月の残りは約 $31）に達したら、そこで止まることを受け入れる
* 11月分の残高の使い道は 1・2・3 → 5（文字の点検）→ 7 → 9 の順（docs/decisions/pros.md の CHAT-1214-RSC-60 の節に記録済み）。この指示は 5
* （RSC-62 で済み）RSC-61 の判断待ちへの回答: テストを通すための2つの差分（`test_generator_for` の期待値を今ある生成ページの URL と生成スクリプトに替える／ワークフローの pip の入れ方を要件のファイルとハッシュの形に替える）を足して、マージまで進めてよい。点検の中身（ページの選び方・観点・プロンプト・モデル）は変えない
* 11/13 に外した一度きりのスクリプト・ワークフロー・試験を戻して cloudflare にマージし、回収と起票が済んだら外して、その削除もマージすることを承認する（2回のマージ）。ページ・シート・テンプレートは直さない

前提（チャット側。平野さんの決定ではない）

* 戻し方は docs/decisions/site-review.md の CHAT-1113-TYP-02 の節のとおり: `git checkout 1a157a3 -- scripts/oneoff_text_audit.py scripts/tests/test_oneoff_text_audit.py .github/workflows/oneoff-text-audit.yml`、docs/notes/github-actions.md の一覧の行も 1a157a3 の版から戻す。（要確認）今の origin/cloudflare に同名のファイルが無いこと
* 戻した版から変えるのは次だけにする（チャット側の判断。RSC-61 で行った3点に、上の決定の2点と料金表を足した）:
   * `test_generator_for` の期待値: 今の `regenerate.OUTPUT_OVERRIDES` にあるページ1つと、その生成スクリプトに替える（どれにしたかと理由をログに書く）
   * ワークフローの pip: research-candidates.yml と同じ要件のファイルの形にする（`-r scripts/requirements-anthropic.txt` ほか。google-auth・requests も今ある要件のファイルで入れる。足りない要件のファイルを新しく作る必要が出たら止まる）
   * 料金表（`BATCH_PRICES`）: plan の前に Claude の公式の料金のページで Opus 5.5・Sonnet 5.5 の Batch の値を確かめ、違えば直す（確かめた URL と日付をコメントに書く）。確かめられなければ直さずに「未確認の項目」に書く
   * `RUN_SINCE` を今日（2026-12-14T00:00:00Z）にする（二重送信の止め）
   * ワークフローの Secret を `ANTHROPIC_API_KEY_ONEOFF` に替える（docs/notes/github-actions.md「Claude API のキーの Secret」の決まり）
   * 1回目の Chat-Ref を書いたコメント・docstring に、この Chat-Ref を足す
   * 対象ページの選び方・観点・プロンプト・モデル（Opus 5.5、Batch、effort medium）は 11/13 のまま。新しいページの組（`GROUP_DEPTH` に無いディレクトリ。pro/ は下の差分で1組にする。calendar/ など pro/ のほかは）既定の扱いのまま送り、組の段数を変える必要がありそうなら変えずに報告に書く
* 費用: 上の決定のとおり、鍵のある plan（count_tokens）の「見込み」が $20 以下、かつ「最大」が $100 以下なら、`max_cost` 100 で submit する
* 戻した版から足す差分（チャット側の判断）: `GROUP_DEPTH` に `"pro": 1` を足し、そのコメントに CHAT-1214-RSC-63 を書く。試験に pro/ の組の数え方の確かめが要れば足してよい
* ワークスペース ryoei-pro-oneoff の月の支出上限は、2026-12-13 に平野さんが $30 から $120 に上げている（docs/decisions/pros.md の CHAT-1213-RSC-52 の節。RSC-61 の判断待ち2への答え。上限を上げ直す必要はない）。docs/notes/github-actions.md の「$30」は既定の値の記述なので、この指示では直さない。今月の残りは約 $31（チャット側の見積もり。Console は見ていない（要確認））
* 前回の指摘との突き合わせ（チャット側の判断）: スクリプトは変えず、回収した指摘を Code が #682 の本文・コメントの102件（と仕分け〈TYP-03〉・回答〈TYP-04・05〉）と照らし、「前回と同じ（#682 No.n、前回の扱い）」「新しい指摘」に分ける。前回「誤った指摘」「直し不要」とした指摘と同じものは、新しい issue の表では末尾の別の節にまとめる
* 結果の置き場所（チャット側の判断）: #682 は閉じているので、新しい issue「ryoei.pro の文字の点検（2回目、2026-12）の結果」を起票し、本文で #682 にリンクする。シートごと・コードの直しの仕分け（TYP-03 のような）は、この指示では行わない（次の指示で行う）
* 待機: Batch の回収は、ワークフローの collect（`wait_minutes` 110）に待たせる。Code の待機は CLAUDE.md の上限15分まで

手順

1. 戻してマージする: RSC-62 のログの `## 報告` の状態の末尾に `/ 続き: CHAT-1214-RSC-63` を足す。RSC-62 でコミットした版に `GROUP_DEPTH` の差分を足し、`scripts/tests/test_oneoff_text_audit.py` を通す。1a157a3 の版との差分が「前提」に書いた項目だけであることを `git diff 1a157a3 -- <3ファイル>` で確かめてログに引用する。マージ前の作業ブランチでの手動実行は `.claude/rules/workflows.md` に従い、作業ブランチで実行できないときは、11/13（CHAT-1113-TYP-02）と同じく cloudflare へマージしてから plan を実行する（この指示ではそれを承認済みとする）。マージの前に `git branch -r --no-merged origin/cloudflare` を見て、docs/notes/github-actions.md の同じ表の行を変えている未マージの work/ があればログに書く
2. 点検する: cloudflare で mode plan を実行し、見込みと最大の表をログに写す。「決定」の費用の条件を満たせば submit（`max_cost` 100）し、続けて collect（`wait_minutes` 110）を起動する。回収できたら、件数（観点・確からしさ・置き場所ごと）、失敗した要求の数、実額（Batch の usage から）をログに書く
3. 起票して外す: 新しい issue を起票し、指摘の全件を表（番号・観点・URL・該当の文字・直す案・確からしさ・置き場所・理由・前回との対応）で書く。続けて、戻した3ファイルと docs/notes/github-actions.md の一覧の行を外してマージする。docs/decisions/site-review.md の末尾に、この指示の節（決定・結果・実額・起票した issue の番号・もう一度行うときの戻し方〈今回の外す直前のコミット〉）を足す

止まる条件

* 1a157a3 の版との差分が「前提」の項目のほかにも要る、またはテスト（全体）が通らない（マージしない）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）
* 鍵のある plan の見込みが $20 を超える、または最大が $100 を超える（submit しない。表をログに書いて判断待ち）
* Batch の要求がワークスペースの上限で失敗した（送り直さず、成功した分だけで起票まで進め、失敗した要求の数と custom_id をログと issue に書く）
* plan・submit・collect のどれかが失敗した、または RUN_SINCE の止めで submit が止まった（2回目の submit をしない）
* collect が Code の待機の上限（15分）で終わらない: run の URL・Batch の ID・状態をログに書いて止まる（回収・起票・外すことは続きの指示で行う。外していないワークフローはそのまま残してよい）
* 回収で失敗した要求が全体の1割を超える（上限による失敗のほかの理由で。送り直さずに件数を書いて判断待ち）
* 同じ論点の open issue（2回目の文字の点検）や、他のセッションの着手中のコメントがある
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* 外すマージの差分が、戻した3ファイル・docs/notes/github-actions.md の一覧の行・docs/decisions/site-review.md・このログと RSC-61・62 のログのほかに及ぶ（ワークフローのために新しく作ったファイルがあれば、それも外す）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1214-RSC-63.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 60901856）: https://github.com/retroeater/mj-logs/tree/main/guide/60901856

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/60901856/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/60901856/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/60901856/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/60901856/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/60901856/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/60901856/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/a06857d1.md
