# CHAT-1201-WKP-20

- 着手日時: 2026-12-01
- 対象issue: #564
- ブランチ: work/1201-wkp
- 着手時HEAD: f1bc2892b

## 指示

【Claude作成】Claude Code 向け指示：朝の報告の「所要時間の異常」で、run-monthly だけ固定の上限で判定する（#564） Chat-Ref: CHAT-1201-WKP-20 マージ: 承認済み（チャットで。2026-12-01、平野さん。条件は「止まる条件」のとおり。1つでも満たさなければマージせず止まる） 貼る時機: いつでも（CHAT-1201-WKP-19 の完了の後） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1201-wkp の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1201-wkp を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1201-wkp origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1201-WKP-19 で run-monthly に URL 検査を組み込み、所要が約7分から約3.5時間に延びる（2027-01-01 から）。朝の報告の3節「所要時間の異常」（scripts/morning_report.py。直近20回の中央値と比べる）は、月1回の run-monthly では延びた所要が基準になるまで約1年かかり、その間は毎月誤って知らせる。run-monthly だけ、中央値でなく固定の上限で判定するように直す（WKP-19 が #564 に残した論点）。
決定（平野さん、2026-12-01）

* 朝の報告の3節の判定を直す。run-monthly（予約の起動の回）は、直近20回の中央値と比べず、固定の上限で判定する（案「組み込んだ日より前の回を基準から外す」「run-monthly を判定から外す」は採らない）
* この指示の cloudflare へのマージは、「止まる条件」を1つも満たさなければ承認する

前提（チャット側。平野さんの決定ではない）

* 上限の値の案: 270分（4時間30分）。12/1 の手動の URL 検査は 198分、WKP-19 で URL 検査の手順は 330分で打ち切る形にした。ふだんの約3.5時間では出ず、打ち切りに近い回（遅い・詰まった回）では出る値にする。実物（12/1 の run 46559361625 の所要、run-monthly のほかのジョブの所要）を見て、理由を書いたうえで変えてよい
* 上限は定数として morning_report.py の既存の定数（`MEDIAN_RUNS`・`SLOW_SECONDS` など）のそばに置き、ワークフロー名で対象を決める。ほかのワークフローの判定（中央値の3倍以上かつ中央値＋5分以上、または10分以上）は変えない
* 手動の実行（workflow_dispatch のうち予約でないもの）の run-monthly は今の判定のままでよいか、実物の「同じ種類」の分け方を見て決め、ログに書く
* mj-logs の actions/morning.md の3節の見出しの文（基準の説明）は morning_report.py が書く。run-monthly の例外が読み手に分かるよう、見出しか注記を直す
* 既知の無関係な失敗（止まる理由にしない）: 2026-12-01 04:00 の run-daily の job「live / update」（#699）、作業ブランチの check-assets.yml の失敗（mj-logs の actions/morning.md の1節）

手順

1. 前提を確かめる。(a) scripts/morning_report.py の3節の判定（基準の回の選び方・定数・見出し）とそのテストを読む (b) 同じ論点の open issue（クローズ済みを含めて確かめる）と、#564 の他のセッションの着手中コメントを探す。#564 に着手中のコメントを書く（本文・状態・ラベルは変えない） (c) 未マージの work/ ブランチが morning_report.py とそのテストを変えていないか確かめる
2. run-monthly の固定の上限を足し、見出しか注記を直す。テストを足す（run-monthly が上限未満では出ない・以上で出る、ほかのワークフローの判定が変わらない）。修正前のコードで新しいテストが落ちることも確かめる。docs/notes/ の朝の報告の説明（3節の基準を書いた箇所があれば）と docs/decisions/automation.md の今日の節を直す・足す
3. テストを通し、マージの前に origin/cloudflare をマージしてテストをもう一度通してから、cloudflare へマージする。マージの後、#564 に結果のコメントを書く（上限の値と理由、効くのは 2027-01-02 の朝の報告から。#564 は閉じない）

止まる条件

* 手順1の (a)〜(c) のどれかが前提と食い違う、または同じ論点の issue・他のセッションの着手中コメントがある
* run-monthly のほかのワークフローの3節の判定結果が変わる（今の morning.md と同じ入力で、run-monthly 以外の行の出方が変わる）
* 未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare` の一覧から確かめる）が、変えるファイルの同じ行・関数・節を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く）。取り込みで生成物でない文書が衝突したとき、両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる
* テスト（作業ブランチ、および origin/cloudflare をマージした後）が1件でも失敗する
* 差分が、scripts/morning_report.py とそのテスト、docs/notes/ の朝の報告の説明、docs/decisions/automation.md の今日の節、docs/logs/ のこのログのほかに及ぶ（mj-logs 側・ワークフロー・Worker は変えない）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1201-WKP-20.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 0: 「指示」欄の末尾は指示文の最後の行と一致
- 同じ Chat-Ref のコミット 0件。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）の欠けなし
- 作業ブランチ: ローカル・リモートとも origin/cloudflare に入っている → `git merge --ff-only origin/cloudflare`（f1bc2892b）
- #564: open。最後のコメントはこのセッションの WKP-19 の結果で、他セッションの着手中なし。着手中コメント https://github.com/retroeater/mj/issues/564#issuecomment-7306795533
- issue の検索（「所要時間の異常」「morning_report run-monthly」）: 同じ論点の open issue は無し

### 手順1

- (a) 3節の判定（scripts/morning_report.py の `render`）: 開始が直近26時間（`WINDOW`）で cloudflare の実行ごとに、`same_kind`（同じ head_branch で `is_scheduled` がそろった直近 `MEDIAN_RUNS`=20 回）の中央値を基準にし、「中央値の `SLOW_RATIO`=3 倍以上かつ中央値＋`SLOW_MARGIN`=300秒以上」か「`SLOW_SECONDS`=600秒以上（ほかの回の中央値が 600秒未満のときだけ）」で出す。実行中（status が completed でない）と skipped は所要 None で出ない。見出しは `render` の sections の3番目。テストは scripts/tests/test_morning_report.py の `SlowTest`
- 手動の run-monthly: `is_scheduled` が偽の回は予約の回と別の種類として基準を取る。手動の run-monthly は gsc・inspect を飛ばして短い（数分）ので、今の判定のままにした
- (c) 未マージの work/ ブランチで scripts/morning_report.py・test_morning_report.py を変えているものは無い。docs/notes/github-actions.md は work/1101-prp-pub（26行）・work/1103-ryo5（36行）、docs/decisions/automation.md は work/1115-rsc-autowrite（908行の後）で、どれも別の箇所

### 手順2

- 定数 `FIXED_SLOW_FILE = 'run-monthly.yml'`・`FIXED_SLOW_SECONDS = 270 * 60` を `SLOW_SECONDS` の後に置いた。判定は `fixed = file == FIXED_SLOW_FILE and is_scheduled(r)` が真なら `secs >= FIXED_SLOW_SECONDS` で出し（注記「所要 X（上限 270分）」）、偽なら今までの条件（`elif not fixed and …`）。見出しに「run-monthly.yml の予約の実行だけは中央値と比べず270分以上。」を足した
- 上限の値: 案の 270分のまま。根拠: 12/1 の手動の URL 検査（run 46559361625）は 02:12:59→05:31:17 の 198分、run-monthly のほかの部分は 11/30 の回で全体 6分34秒（gsc はその一部）で、組み込んだ後のふだんは約205分。270分はその約1.3倍で、1件の応答が 3割遅い回で出る。URL 検査の手順の打ち切り 330分まで走った回は必ず出る
- テスト（SlowTest に4件）: run-monthly の予約の回が 270分−1秒で出ず 270分で出る（修正前のコードではこれが落ちる: `FAILED (failures=1)`）、実行中の予約の回は出ない、手動の run-monthly は 600秒で出て 599秒で出ない、ほかのワークフローの予約の回（3,700秒、中央値 1,200秒）は今までどおり出る
- 同じ入力で run-monthly 以外の出方が変わらないことの確かめ: 修正前（HEAD の morning_report.py）と修正後の `render` を、run-daily.yml・sync-dojo-calendar.yml・手動だけの run-monthly.yml に、ランダムな所要・予約か手動か・ブランチの実行 1〜25 件の組で 9,000 回回し、3節の行がすべて同じ（`same 9000`。スクリプトは scratchpad の equiv.py）。mj-logs の今の morning.md そのものは入力（API の応答）が残らないので使っていない
- 文書: docs/notes/github-actions.md の「3. 所要時間の異常」の項に例外と理由・載る時機を足した。docs/decisions/automation.md に今日の節
- `python3 -m unittest discover -s scripts/tests` → OK

### 「効く時期」の前提との違い

指示文の手順3は「効くのは 2027-01-02 の朝の報告から」としているが、実物では違う。3節（と1節）に入るのは開始が直近26時間の実行で、run-monthly は 1日 02:00 に始まるので、2日の朝（run-daily の後、04:00 より後）の書き出しでは窓の外になる。載るのは、run-monthly が終わった後（1日 05:30 ごろ）から2日 04:00 ごろまでに書かれた morning.md だけ（mj への push のたびに同期が書き直すので、1日の日中の書き出しに載る）。文書と #564 のコメントは実物のとおり「2027-01-01 の回が終わった後の1日の書き出しから」と書いた。翌朝の報告に載らない穴は1節（失敗）も同じで、今回の差分が作ったものではない（所要が延びて表に出る）。直すかどうかは #564 に論点として残した

### 自己レビュー（サブエージェント、2回）

1回目:

| 指摘 | 扱い |
|---|---|
| 「2027-01-02 の朝の報告から効く」が26時間の窓と合わない。届かない穴（要修正） | 記述を直した（47465baef）。穴は元からあるもので #564 に論点として残した |
| 「330分に近い回で出る」の言い方がずれる（提案） | 直した（コード・github-actions.md・automation.md） |
| テストの `before` が古い順で NOW より後の日付を含む（提案） | 直した（新しい順、NOW より前） |
| 実行中の予約の回が出ないテストが無い（提案） | 足した |
| テストの題とファイルが合わない（提案） | 直した（題を「道場部」に） |

2回目（47465baef の差分だけ）:

| 指摘 | 扱い |
|---|---|
| 「終わった後の1日のうち」は狭い。窓は2日 04:00 ごろまで（提案） | 直した（8d37d97c4、docs のみ） |

確かめ: 新しいテストのうち修正前に落ちるのは固定の上限の1本だけ（ほかは回帰の見張り）、日付・比（270÷205≒1.32）・窓の記述は実物と合う

### マージ

- push 直前に再 fetch（cloudflare に新しいコミット無し、取り込みは不要）、テスト `OK`、`git merge-base --is-ancestor origin/cloudflare HEAD` 真
- `git push origin work/1201-wkp:cloudflare` → `f1bc2892b..6b033e88c`
- #564 に結果のコメント https://github.com/retroeater/mj/issues/564#issuecomment-7306941851 （閉じていない。翌朝の報告に載らない穴を論点として残した）

## 報告

- 状態: 完了
- ブランチ: work/1201-wkp
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1201-WKP-20.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1201-wkp
- 確認用URL: なし（scripts/ と docs の変更で、サイトのページは変えていない）
- マージ: 済（6b033e88c）
- issue: #564（着手・結果のコメント。run-monthly の異常が翌朝の報告に載らない〈開始で数える26時間の窓〉論点を残した）
- 判断が必要なこと: なし（#564 に移した）
- 未確認の項目: 2027-01-01 の run-monthly（初回の URL 検査込み）が終わった後の morning.md で、270分未満なら3節に出ず、超えれば「所要 X（上限 270分）」で出ること。指示文の「効くのは 2027-01-02 の朝の報告から」は実物と違い、載るのは 1日の回が終わった後から2日 04:00 ごろまでの書き出し（経過の「効く時期の前提との違い」）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 450712ad）: https://github.com/retroeater/mj-logs/tree/main/guide/450712ad

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/450712ad/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/450712ad/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/450712ad/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/450712ad/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/450712ad/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/450712ad/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/e7c6131e.md
