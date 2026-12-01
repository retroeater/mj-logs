# CHAT-1201-WKP-21

- 着手日時: 2026-12-01
- 対象issue: #564
- ブランチ: work/1201-wkp
- 着手時HEAD: 450712ad8

## 指示

【Claude作成】Claude Code 向け指示：朝の報告で、日をまたいで終わった実行も見るようにし、上限内の実行中の run-monthly を載せない（#564）
Chat-Ref: CHAT-1201-WKP-21
マージ: 承認済み（チャットで。2026-12-01、平野さん。条件は「止まる条件」のとおり。1つでも満たさなければマージせず止まる）
貼る時機: いつでも（CHAT-1201-WKP-20 の完了の後）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1201-wkp の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1201-wkp を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1201-wkp origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1201-WKP-20 が #564 に残した穴を塞ぐ。朝の報告（scripts/morning_report.py）は開始が直近26時間（`WINDOW`）の実行だけを見るので、毎月1日 02:00 に始まり 05:30 ごろに終わる run-monthly の最終結果（失敗・所要の上限超え）は、1日の朝の書き出しでは実行中、2日の朝の書き出しでは窓の外になり、どちらにも載らない。

### 決定（平野さん、2026-12-01）
- 窓を「開始か終了のどちらかが直近26時間」に広げる（案A。run-monthly だけ窓を広げる案・Worker の朝の確かめで追う案は採らない）
- 実行中の run-monthly（予約の回）は、開始から上限（WKP-20 の `FIXED_SLOW_SECONDS`、270分）未満なら載せず、上限を超えていれば載せる。最終結果は翌日（2日）の朝の報告に載る
- この指示の cloudflare へのマージは、「止まる条件」を1つも満たさなければ承認する

### 前提（チャット側。平野さんの決定ではない）
- 窓を広げる対象は、1節（失敗など）と3節（所要時間の異常）。ほかの節（2節の未実行・4節の初回成功など）も同じ窓を使っているなら、広げるのが筋か、変えないのが筋かを実物で決め、理由をログに書く
- 同じ実行が2日続けて載ることは無い見込み（終了も26時間を過ぎれば外れる）。実物で確かめる
- 実行中を載せない例外は run-monthly の予約の回だけ。ほかのワークフローの実行中の扱いは変えない
- morning.md の冒頭の「見た範囲」の行と、各節の見出しの文（基準の説明）が新しい窓と例外に合うよう直す
- 既知の無関係な失敗（止まる理由にしない）: 2026-12-01 04:00 の run-daily の job「live / update」（#699）、作業ブランチの check-assets.yml の失敗（mj-logs の actions/morning.md の1節）

## 手順
1. 前提を確かめる。(a) scripts/morning_report.py の `WINDOW` を使う箇所（節ごと）と、実行中の扱い、取得の範囲（API で取る実行の数・期間で、終了が窓に入る古い開始の実行が取れるか）を読む (b) 同じ論点の open issue（クローズ済みを含めて確かめる）と、#564 の他のセッションの着手中コメントを探す。#564 に着手中のコメントを書く（本文・状態・ラベルは変えない） (c) 未マージの work/ ブランチが morning_report.py とそのテストを変えていないか確かめる
2. 窓の判定と、実行中の run-monthly の例外を直す。見出し・「見た範囲」の行を直す。テストを足す（1日 02:00 開始・05:30 終了の run-monthly が、2日 04:30 の書き出しで1節・3節の対象になる／1日 04:30 の書き出しで実行中・開始から150分なら載らない／開始から280分の実行中なら載る／開始も終了も26時間より前の実行は載らない／同じ実行が2日続けて載らない）。修正前のコードで新しいテストが落ちることも確かめる。修正前と後で、開始が直近26時間の実行だけの入力では、run-monthly の実行中のほかの出方が変わらないことを確かめる（WKP-20 と同じ乱数での比べでよい）。docs/notes/github-actions.md の朝の報告の説明と docs/decisions/automation.md の今日の節を直す・足す
3. テストを通し、マージの前に origin/cloudflare をマージしてテストをもう一度通してから、cloudflare へマージする。マージの後、#564 に結果のコメントを書く（窓の変え方、実行中の例外、ほかの節の扱い。#564 は閉じない）

## 止まる条件
- 手順1の (a)〜(c) のどれかが前提と食い違う（例: 取得の範囲が狭く、終了が窓に入る実行を取れない。取れるようにするのに API の呼び方を大きく変える必要がある）、または同じ論点の issue・他のセッションの着手中コメントがある
- 開始が直近26時間の実行だけの入力で、run-monthly の実行中の例外のほかに、出方が変わる
- 未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare` の一覧から確かめる）が、変えるファイルの同じ行・関数・節を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く）。取り込みで生成物でない文書が衝突したとき、両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる
- テスト（作業ブランチ、および origin/cloudflare をマージした後）が1件でも失敗する
- 差分が、scripts/morning_report.py とそのテスト、docs/notes/github-actions.md の朝の報告の説明、docs/decisions/automation.md の今日の節、docs/logs/ のこのログのほかに及ぶ（mj-logs 側・ワークフロー・Worker は変えない）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1201-WKP-21.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 0: 「指示」欄の末尾は指示文の最後の行と一致。指示文は「## 目的」などの見出しを含むが、`## 経過`・`## 報告` は含まないので、そのまま写した
- 同じ Chat-Ref のコミット 0件。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）の欠けなし
- 作業ブランチ: ローカル・リモートとも origin/cloudflare に入っている → `git merge --ff-only origin/cloudflare`（Already up to date、450712ad8）
- #564: open。最後のコメントはこのセッションの WKP-20 の結果で、他セッションの着手中なし。着手中コメント https://github.com/retroeater/mj/issues/564#issuecomment-7308996654
- issue の検索（「朝の報告 窓」「morning.md 26時間」）: 同じ論点の open issue は無し（#563 は closed の自動実行の検討）

### 手順1

- (a) `WINDOW`（26時間）を使う箇所: `render` の `since`（1・3・4節の `recent`〈開始が since 以降〉、2節の「遅れて実行」の `started(r) >= since`、冒頭の「見た範囲」）、`write` の `since`（1節に出る失敗の実行のジョブを引く `listed`）。7節は `CYBER_SHOW`（36時間）で別。実行中: 1節は結論が success・skipped 以外として実行中も載せる。3節は `seconds()` が None で出ない。4節は success だけ
- 取得の範囲: `actions_status.py` が各ワークフローの直近100回（`RUNS_FETCHED`、作成の新しい順）を取る。終了だけが窓に入るのは数時間かかる実行（run-monthly・run-daily）で、その間に同じワークフローで100回を超えないので取れる。API の呼び方は変えない
- (c) 未マージの work/ ブランチで scripts/morning_report.py・test_morning_report.py を変えているものは無い。docs/notes/github-actions.md は work/1101-prp-pub（26行）・work/1103-ryo5（36行）、docs/decisions/automation.md は work/1115-rsc-autowrite（908行の後）で、どれも別の箇所

### 手順2

- `ended(run)`（completed の `updated_at`、実行中は None）と `in_window(run, since)`（開始か終了が since 以降）を足し、1・3・4節の `recent` と `write` の `listed` を `in_window` にした
- `monthly_running(file, run, now)`（run-monthly の予約の実行で、completed でなく、開始から 270分〈`FIXED_SLOW_SECONDS`〉未満）を足し、`recent` と `listed` から外した。270分以上の実行中は今までどおり1節に「in_progress」で載る
- 節ごとの扱い: 1・3・4節は同じ `recent` で判定するので一緒に広げた（4節の初回成功も、日をまたいで終わった成功を拾うのが筋）。2節の「遅れて実行」は開始の遅れを知らせるもので、開始が26時間の内のものだけのまま（終了で窓に入れても遅れの情報は変わらず、同じ遅れを2日書くことになる）。7節は別の窓で対象外
- 見出し: 冒頭の「見た範囲」に「1・3・4節は開始か終了がこの後の実行」、1節に「run-monthly.yml の予約の実行は開始から270分未満の実行中を除く」を足した
- 2日続けて載るか: 1つの実行が窓に入る期間は「26時間＋所要」になる。1日 02:00 開始・05:30 終了の run-monthly は、2日 04:30 の書き出しに載り、3日 04:30 の書き出しには載らない（テスト）。1日の 05:30 より後に書き出した morning.md と、2日の朝（07:30 ごろまで）の書き出しには重ねて載る（26時間の窓はもともと2時間重なる作り。docs に書いた）

テスト（`WindowTest`、8件）: 2日 04:30 の書き出しで1日 02:00 開始・06:40 終了（失敗）の run-monthly が1節・3節に載る／1日 04:30 の書き出しで実行中・開始から150分は載らない／開始から 280分（06:40）の実行中は載る／ちょうど 270分（06:30）で載り 06:29 で載らない／手動の run-monthly の実行中は載る／ほかのワークフローの実行中は載る／開始も終了も26時間より前は載らない／2日 04:30 に載り3日 04:30 に載らない。修正前のコードでは3件が落ちる（`ended_in_window_is_listed_next_morning`・`running_within_limit_not_listed`・`not_listed_two_days_in_a_row`。ほかは今までどおりの動きを押さえる回帰の見張り）

修正前後の比べ（scratchpad の equiv2.py）: 開始が直近26時間の実行だけ（実行中・失敗・skipped・予約か手動か・ブランチをランダム、1〜25件）を run-daily.yml・sync-dojo-calendar.yml・run-monthly.yml（予約の実行中を除く）で 9,000 通り回し、1〜4節の行がすべて同じ（`same 9000`。見出しは意図して変えたので比べから外した）

`python3 -m unittest discover -s scripts/tests` → OK

文書: docs/notes/github-actions.md の「3. 所要時間の異常」の項（窓・例外・2節・重ねて載る場合）。docs/decisions/automation.md に今日の節

### 自己レビュー（サブエージェント、2回）

1回目（要修正なし）:

| 指摘 | 扱い |
|---|---|
| 1つの実行が載る期間が「26時間＋所要」になり、2日続けて載る場合がある（提案） | docs に書いた（もともと2時間重なる作り） |
| updated_at を終了とする前提（提案） | `簡略化:` のコメントを置いた（seconds() と同じ前提） |
| write() の listed に例外が掛かっていない（提案） | 直した（`monthly_running` を render と write で使う） |
| `recent` の条件が読みにくい（提案） | 直した（同上） |
| 270分ちょうどと手動の run-monthly の実行中の検査が無い（提案） | テストを2本足した |
| 見出しの「270分まで」は「未満」が正確（提案） | 直した |

2回目（56b89914f の差分だけ）: 指摘なし（listed を workflows で回しても、`all_runs_by_id` のキーは workflows の id と一致するので漏れない。境界は 3節の `>=` とそろう）

### マージ

- push 直前に再 fetch（cloudflare に新しいコミット無し、取り込みは不要）、テスト `OK`、`git merge-base --is-ancestor origin/cloudflare HEAD` 真
- `git push origin work/1201-wkp:cloudflare` → `450712ad8..c83af7d7d`
- #564 に結果のコメント https://github.com/retroeater/mj/issues/564#issuecomment-7309147050 （閉じていない）

## 報告

- 状態: 完了
- ブランチ: work/1201-wkp
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1201-WKP-21.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1201-wkp
- 確認用URL: なし（scripts/ と docs の変更で、サイトのページは変えていない）
- マージ: 済（c83af7d7d）
- issue: #564（着手・結果のコメント）
- 判断が必要なこと: なし
- 未確認の項目: 2027-01-01 の run-monthly で、1日の朝（06:30 まで）の書き出しに run-monthly が載らず、2日の朝の書き出しに最終結果（失敗・270分以上なら3節）が載ること
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 21e9d872）: https://github.com/retroeater/mj-logs/tree/main/guide/21e9d872

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/21e9d872/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/21e9d872/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/21e9d872/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/21e9d872/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/21e9d872/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/21e9d872/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/e7c6131e.md
