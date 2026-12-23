# CHAT-1223-GDI-11

- 着手日時: 2026-12-23
- 対象issue: #492
- ブランチ: work/1223-gdi-growth
- 着手時HEAD: 6924a61a

## 指示

【Claude作成】Claude Code 向け指示：上限の無い文書の増え方を月次で #304 に報告し、棚卸しの残りの案の決定を記録する（#492 の案12）
Chat-Ref: CHAT-1223-GDI-11
マージ: 条件つき承認
貼る時機: 2026-12-31 まで（2027-01-01 02:00 JST の月次の定期実行に間に合わせる。過ぎていても、次の月からの分として進めてよい）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-gdi-growth を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-gdi-growth の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1223-gdi-growth を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
ガイド文書の棚卸しの改善案（#492）の案12。大きさの上限が無い文書は、増えても誰も気づかない（docs/decisions/operations.md は 2026-11-23 ごろから30日で2倍以上になっていた）。月に1回、どの文書がどれだけ増えたかを常設 issue #304 に出す。あわせて、残りの3案を見送る決定を記録する。
決定（2026-12-23、平野さん）

* 残りの4案のうち案12だけを作り、案13（朝の報告の skill の分割）・案14（今有効な決定の一覧）・案19（完了済みの記録の移動）は見送って、棚卸しを終える（4つとも作る案は採らない）

前提（チャット側。平野さんの決定ではない）

* 実物は 2026-12-23 18:50 ごろの origin/cloudflare（37d04428e0）で読んだ。案ごとに分けた作業で、CHAT-1223-GDI-10（案11、完了）の続きではない。同じ論点の往復は起きていない
* 見送りの理由（チャット側の説明）: 案13は、毎朝の判定に使う部分がほとんどで減る量が1割ほど。案14は、決定のたびに一覧も直すことになり、古い決定には既に「→ 置き換え」の印がある。案19は、退役の注記があってふだん読まれず、移すと参照の確認が多い
* 新しいワークフロー・新しい job・新しい権限・Secret は足さない。run-monthly から動く既存の job のうち、もう #304 にコメントする権限を持つもの（`fetch-hit-counts.yml`・`security-check.yml` の #304 に書く job など）に足す。どれに足すかは実物を見て Code が決める
* 増える費用は、既にある job の数秒だけの見込み。既定の承認の「止めるもの」には当たらないと見ているが、実物で違えば止まる
* 数字を出すだけにする。上限・しきい値・「増えたら何をする」の規則は作らない（ガイド文の規則は変えない）

手順

1. 増え方を出すスクリプトを scripts/ に置く（標準ライブラリと git だけ）。検査を scripts/tests/ に足す。
   * 対象は docs/ の .md と `.claude/rules/`。docs/logs/ と、check-assets が大きさの上限を見ている文書は除く
   * 出すもの: 合計の大きさと前の月からの差、増えた量の多い順の上位10件（前の大きさ・今の大きさ・増えた量）。新しくできた文書・無くなった文書も分かるようにする
   * 前の月の値は、git の履歴（約1か月前の cloudflare）か、#304 の前の回のコメントから取る。2027-01-01 の最初の回から差が出る形を選ぶ。履歴を使うなら、足した job の時間がどれだけ延びるかを測ってログに書く
2. 前提のとおり既存の job に足し、定期実行のときだけ #304 に1つのコメントを書く。手動実行では書かずに、内容を実行サマリに出す。この処理が失敗しても、元の job の仕事（計測・検査の結果とコメント）を失敗させない。 `.claude/rules/workflows.md` のとおり、マージ前に作業ブランチで手動実行して、元の job の結果が変わらないことと、出る内容を確かめ、出た内容をログに写す。手動実行で外部の有料 API を呼ばない起動の仕方を選ぶ。
3. docs/notes/github-actions.md の該当の説明と、scripts/ の説明の一覧を直す（決まりに従う）。docs/decisions/operations.md に決定を記録し、CHAT-1223-GDI-01 の節の案12に「→ 済」（この指示）、案13・14・19に「→ 見送り: 2026-12-23（CHAT-1223-GDI-11）」の注記を付ける。 マージの後、#492 に、案12の結果と、20案がすべて片付いたことをコメントする（閉じない。ほかの系列の作業が残っているかは、#492 の本文とコメントを読んで報告に書く）。

止まる条件

* 前提が食い違う、#492 に作業中の着手中コメントがある（CHAT-1223-GDI-01〜10 のものを除く）
* 新しいワークフロー・job・権限・Secret・依存が無いと作れない
* マージ前の手動実行ができない、または元の job の結果が変わる
* origin/cloudflare との差分が次の範囲を出る: scripts/（新しいスクリプト）、scripts/tests/、`.github/workflows/`（足す先の1ファイルと、要れば run-monthly.yml のコメント）、docs/notes/github-actions.md、足す先のワークフローを説明する docs/notes/ の節、docs/notes/static-generation.md（スクリプトの説明）、docs/decisions/operations.md、docs/logs/。範囲の外の食い違いは直さずに報告か issue に書き、範囲の内の直しは「マージ:」の行のとおり進める
* 未マージの work/ ブランチが、足す先のワークフローの同じ job を変えている（別の job に足せるなら替えて進め、理由を報告に書く）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-GDI-11.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 指示欄の末尾は指示文の最後の行と一致。同じ Chat-Ref のコミットは無し。#492 は open で、着手中コメントは CHAT-1223-GDI-01〜10 のものだけ。着手中コメント: https://github.com/retroeater/mj/issues/492#issuecomment-7987936319
- 未マージの work/ ブランチで `security-check.yml`・`run-monthly.yml`・docs/notes/security.md を変えているものは無い。docs/notes/github-actions.md を変えている work/1223-aly-axe は別の行・別の節

### 足す先: `security-check.yml`（run-monthly の `security`）

- job `check` が既に全履歴を取っているので、1か月前との比較に追加の取得が要らない。job `comment` が #304 に書く権限を持つ。手動実行は Secret も有料 API も使わず、#304 にも書かない
- `fetch-hit-counts.yml` は選ばなかった（浅いクローンで、Cloudflare の値を読む）
- 新しいワークフロー・job・権限・Secret・依存は無い

### スクリプト（`scripts/doc_growth.py`）

- 前の月の値は git の履歴（JST の前の月の同じ日・同じ時刻）から取る。#304 のコメントを使う形だと、最初の回に差が出ない
- 指示の食い違い: 対象に `.claude/rules/` とあり、同時に「check-assets が大きさの上限を見る文書は除く」ともある。`.claude/rules/` は合計だけに上限があり、1つずつの上限は無いので、対象に入れた
- 1か月前の cloudflare の選び方: その時刻より前のコミットのうち、新しい30件の中で祖先が最も多いもの。GitHub の push の記録と79時刻で比べ、31時刻で違うコミットを選んだ（合計のずれは大半が 0.3% 以下、最大 2.3%。まだマージされていない文書が前の側に入ることもある）。最初の回が比べる 2026-12-01 02:00 ごろは記録と一致した
- 検査: `scripts/tests/test_doc_growth.py`（6件）と、`test_run_monthly.py` に2件（失敗しても検査を変えない書き方・job の出力のつなぎ）

### 失敗したとき

- 調べる段・書く段は `continue-on-error`。調べられなければコメントに「調べられなかった」と段の結果を書き、コメントできなければ警告の注釈を出す
- 最初の版は、テスト（`test_workflow_failures.py`、continue-on-error の段の結果を必ず見る決まり）で落ちた（check-assets run 51303005101 が failure）。上の形に直した

### 手動実行（security-check、どれも success。comment は skipped で #304 には書いていない）

| run | 版 | 足した段 |
|---|---|---|
| 51303009126 | cloudflare（変更前） | 無し |
| 51303001025 | 13c467a7e8 | 3秒 |
| 51303550603 | 28c68cda88 | 2秒 |
| 51305138133 | 29a9954496（取り込みの後） | 3秒 |

- 元の job の結論（success）は変わらない。履歴の走査（当たり5件・既知5・新規0）と pip-audit（1件）は変更前と同じ
- zizmor は low が 113 → 115 件（medium 2・high 0 は同じ）。1件は足した段の `uses: ./.github/actions/upsert-issue`（self-repository。既存の段と同じ書き方で、docs/notes/security.md で残している種類）、もう1件は取り込んだ #816 の `fetch-cyber-forecast.yml`。zizmor はワークフローのファイル自体を調べるので、段を足した分が数に出た。検査の動きが変わったのではないと見て、止まる条件には当てなかった
- 延びるのは約3秒。履歴の取得は前からあるもの
- comment の段の run は、手元で「値がある」「値が無い」の2通りを動かして確かめた。#304 へ実際に書く道筋は、定期実行でしか動かない

出た内容（run 51305138133）:

~~~
## 上限の無い文書の増え方（月次）

- 比べた時点: 2026-11-23 19:07 JST ごろの cloudflare と今
- 合計: 2,948,886 → 5,380,965 バイト（+2,432,079）、107 → 128 文書
- 新しくできた文書（バイト）: `.claude/rules/guide-docs.md`（1,585）・`.claude/rules/webkit.md`（697）・`.claude/rules/workflows.md`（1,779）・`docs/decisions/operations-reviews.md`（144,577）・`docs/decisions/quiz.md`（14,065）・`docs/decisions/sns.md`（41,546）・`docs/decisions/yakuman.md`（1,255）・`docs/gsc/2026-12-01/README.md`（955）・`docs/gsc/2026-12-05/README.md`（955）・`docs/gsc/2026-12-05/search-types.md`（1,478）・`docs/gsc/inspect/2026-12-01-summary.md`（6,149）・`docs/notes/credentials.md`（22,891）・`docs/notes/hit-worker.md`（29,419）・`docs/notes/houou-forecast-eval.md`（76,366）・`docs/notes/jpml-top.md`（6,682）・`docs/notes/perf-baseline.md`（63,829）・`docs/notes/pros-redirect-worker.md`（9,648）・`docs/notes/recovery.md`（14,893）・`docs/notes/search-for-agents.md`（24,606）・`docs/notes/sheet-instructions.md`（4,023）・`docs/notes/updates-feed.md`（14,591）・`docs/notes/video-yakuman.md`（2,983）
- 無くなった文書（前のバイト）: `docs/review-followup-instructions.md`（26,594）

増えた量の多い順（上位10件、バイト）:

| 文書 | 前 | 今 | 増えた量 |
|---|--:|--:|--:|
| `docs/decisions/operations.md` | 320,777 | 692,963 | +372,186 |
| `docs/decisions/pros.md` | 40,123 | 246,754 | +206,631 |
| `docs/decisions/site-review.md` | 32,662 | 217,632 | +184,970 |
| `docs/decisions/operations-reviews.md` | 新規 | 144,577 | +144,577 |
| `docs/decisions/houou.md` | 191,570 | 318,719 | +127,149 |
| `docs/decisions/automation.md` | 113,946 | 236,069 | +122,123 |
| `docs/decisions/top.md` | 20,285 | 102,170 | +81,885 |
| `docs/notes/pro-pages.md` | 16,020 | 95,326 | +79,306 |
| `docs/notes/houou-forecast-eval.md` | 新規 | 76,366 | +76,366 |
| `docs/notes/ask-worker.md` | 108,801 | 177,741 | +68,940 |

対象は docs/ の .md（作業ログと、check-assets が上限を見る文書を除く）と `.claude/rules/`（合計にだけ上限がある）。前の値は目安で、数 % ずれることがある。名前を変えた文書は「無くなった」と「新しくできた」に出る。
~~~

### 自己レビュー（サブエージェント、2回）

1回目（28c68cda88）:

| 指摘 | 扱い |
|---|---|
| 要修正: 選び方のずれを「1% 未満」と書いたが、実測は最大 2.3% | 直した（15db18693f。出力の注記にも目安だと書いた） |
| job の出力のつなぎを検査が見ていない | 足した（行を消すと落ちることを確かめた） |
| 出力の注記だけ読むと `.claude/rules/` の扱いが矛盾して見える | 「合計にだけ上限がある」と足した |
| 環境に `GIT_DIR` があると検査が誤りになる | 直した |

2回目（28c68cda88..15db18693f）: 要修正・任意とも無し

### #492 に残る作業

- 本文の未チェックは「ワークフローのコメントに残る古い参照6か所」の1件だけ。`.github/workflows/` を検索し、挙がっている参照はもう無い（本文のチェックは変えていない）
- 着手中のままのほかの系列・#492 を挙げた未マージの作業ブランチは無い
- 棚卸しの20案は、済か見送りですべて片付いた

### マージ

- テストの全件: 4370 件 OK（取り込みの後）。check-assets: run 51305142035、29a9954496、success
- マージの push の範囲: `d27599abac..e622680ef6`
- #492 に結果をコメントした: https://github.com/retroeater/mj/issues/492#issuecomment-7988437855

## 報告

- 状態: 完了
- ブランチ: work/1223-gdi-growth
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1223-GDI-11.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1223-gdi-growth
- 確認用URL: なし
- マージ: 済（e622680ef6）
- issue: #492（コメントのみ。open のまま）
- 判断が必要なこと: なし
- 未確認の項目:
  - #304 への実際のコメントは定期実行でしか動かないので、最初の 2027-01-01 02:00 の回まで確かめられない。手動実行では、同じ内容が実行サマリに出ることまで確かめた
  - 前の月の値は目安。1か月前の版の選び方で、合計が最大 2.3% ずれる時刻がある。最初の回が比べる 2026-12-01 02:00 ごろは、push の記録と一致した
  - 仮置き: `.claude/rules/` は合計だけに上限があるが、指示の対象に名前があるので入れた／ほかの案: 外す／戻し方: `scripts/doc_growth.py` の `TARGETS` から消す
  - #304 のセキュリティ検査の件数は、zizmor の low が、足した段の分だけ1件増える（既存の段と同じ書き方で、残すと決めている種類）。#816 の分の1件と合わせ、今日の値は low 115・medium 2・high 0
  - #492 の本文に残る未チェックは1件（ワークフローのコメントの古い参照6か所）で、実物にはもう無い。ほかの系列の着手中の作業も見つからなかった。#492 は閉じられる状態と見ている
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 511a12ee）: https://github.com/retroeater/mj-logs/tree/main/guide/511a12ee

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/511a12ee/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/511a12ee/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/511a12ee/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/511a12ee/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/9e7e33f8.md
