# CHAT-1201-WKP-18

- 着手日時: 2026-12-01
- 対象issue: #564
- ブランチ: work/1201-wkp
- 着手時HEAD: 9b6cbd724

## 指示

【Claude作成】Claude Code 向け指示：働かない `github.event_name == 'schedule'` の分岐と、docs/gsc/README.md の古い時刻を片付ける（#564 段④の後始末） Chat-Ref: CHAT-1201-WKP-18 マージ: 承認済み（チャットで。2026-12-01、平野さん。条件は「止まる条件」のとおり。1つでも満たさなければマージせず止まる） 貼る時機: CHAT-1201-WKP-17 のマージ（cloudflare の 11ddb5826）の後。0章で `git merge-base --is-ancestor 11ddb5826 origin/cloudflare` が真であることを確かめ、偽なら何もせず止まる 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1201-wkp の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1201-wkp を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1201-wkp origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
GitHub の `schedule` を持つワークフローは 2026-12-01 に無くなった（CHAT-1201-WKP-17）。CHAT-1201-WKP-17 が範囲外として #564 に移した残り2点を片付け、コードと文書を今の事実にそろえる。(1) `github.event_name == 'schedule'` の分岐が、どの契機でも真にならないまま残っている（.github/actions/resolve-mode/action.yml、sync-yotei.yml・sync-dojo-calendar.yml・update-live-channel.yml・check-image-links.yml・regenerate-page.yml ほか）。それを説明する文書も残っている (2) docs/gsc/README.md に「fetch-gsc.yml が毎月1日 06:00 JST に実行」が残っている。
決定（平野さん）

* CHAT-1201-WKP-17 が #564 に移した残り（上の2点）を片付ける（2026-12-01）
* この指示の cloudflare へのマージは、「止まる条件」を1つも満たさなければ承認する（2026-12-01）

前提（チャット側。平野さんの決定ではない）

* 対象の一覧は、CHAT-1201-WKP-17 のログ（docs/logs/CHAT-1201-WKP-17.md）の「洗い出し」の表で「#564 に移した」とした行と、#564 の結果のコメント。今の位置と件数は `git grep` で取り直す（行番号は古いことがある）
* 分岐を外すときは、`schedule` の契機でだけ意味を持つ部分だけを外す。`workflow_dispatch`・`workflow_call`・`push` など、今もある契機の動き（入力の既定値・モード・COMMIT などの値）は変えない。外すと動きが変わる分岐を見つけたら、外さずにログに書く
* 文書のうち、2026-11-01 や 2026-12-01 に外したことを書いた記録の節・決定の過去の節・作業ログ（docs/logs/）は、その時点の記録なので直さない（CHAT-1201-WKP-17 と同じ扱い）。直すのは、今の仕組みとして読まれる記述（docs/notes/birthday-calendar.md・yotei-sheet.md・saikyo-page-design.md などの該当箇所）
* 変えるワークフローの中には、スプレッドシートを読み書きするもの（regenerate-page・update-live-channel・sync-yotei など）がある。この指示では手動で起動しない。cloudflare へのマージの push で自動で起動するワークフローがあれば（`on: push` の paths）、その見込みをログに書く
* 既知の無関係な失敗（止まる理由にしない）: 2026-12-01 04:00 の run-daily の job「live / update」（#699）、作業ブランチの check-assets.yml の失敗、work/1201-mck-wa の run-weekly の job「probe」の失敗（mj-logs の actions/morning.md の1節）

手順

1. 前提を確かめる。(a) `.github/workflows/` に `on:` の `schedule` を持つワークフローが無いことを確かめる（あれば止まる） (b) `git grep -n "event_name == 'schedule'"` と `git grep -n -E "schedule"`（.github/・scripts/・docs/notes/・docs/gsc/README.md）で対象を全部挙げる (c) 同じ論点の open issue（クローズ済みを含めて確かめる）と、#564 の他のセッションの着手中コメントを探す。#564 に着手中のコメントを書く（本文・状態・ラベルは変えない）
2. 分岐を外し、対応するテストを直す。docs/gsc/README.md の時刻を今の事実に直す（run-monthly から呼ばれ、毎月1日 02:00 JST に Worker から起動する。実物の workers/scheduler/schedule.json と run-monthly.yml で確かめる）。今の仕組みとして読まれる文書の記述を直し、docs/decisions/automation.md に今日の節を足す（CHAT-1201-WKP-17 の節があれば、その後ろに足す）。洗い出した箇所は、直したもの・直さなかったもの（と理由）を全件、表でログに書く
3. テストを通す（scripts/tests のほか、変えたワークフローの構文の確かめが既存のテストや仕組みにあればそれも）。マージの前に origin/cloudflare をマージしてテストをもう一度通し、cloudflare へマージする。マージの後、#564 に結果のコメントを書く（外した分岐の一覧、直した文書、残りの有無。#564 は閉じない）

止まる条件

* 手順1の (a)・(c) が前提と食い違う、または同じ論点の issue・他のセッションの着手中コメントがある
* 分岐を外すと、今もある契機（workflow_dispatch・workflow_call・push など）での動きが変わる箇所が、半分以上ある（その箇所は外さず、外せる分だけ進める。半分以上なら全部止める）
* 未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare` の一覧から確かめる）が、変えるファイルの同じ行・関数・節を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く。対象が複数なら重なる対象だけ外して進め〈外したものと理由を報告に書く〉、全部が重なるときだけ止まる）。取り込みで生成物でない文書が衝突したとき、両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる
* テスト（作業ブランチ、および origin/cloudflare をマージした後）が1件でも失敗する
* 差分が、.github/workflows/・.github/actions/ の分岐と説明、そのテスト、docs/gsc/README.md、docs/notes/ の該当箇所、docs/decisions/automation.md の今日の節、docs/logs/ のこのログのほかに及ぶ
* workers/scheduler/ を変える必要が出た（この指示では変えない）
* 既知の無関係な失敗（前提の最後の項目）のほかに、cloudflare の run-daily・run-weekly・run-monthly の最新の実行が失敗している
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1201-WKP-18.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 0: 「指示」欄の末尾は指示文の最後の行と一致。`git merge-base --is-ancestor 11ddb5826 origin/cloudflare` 真
- 同じ Chat-Ref のコミット 0件。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）の欠けなし
- 作業ブランチ: ローカルの work/1201-wkp は origin/cloudflare の祖先、`origin/work/1201-wkp` もマージ済み → `git merge --ff-only origin/cloudflare`（Already up to date、9b6cbd724）
- #564: open。最後のコメントはこのセッションの WKP-17 の結果で、他セッションの着手中なし。着手中コメント https://github.com/retroeater/mj/issues/564#issuecomment-7298987713
- issue の検索（`is:issue` と「event_name schedule」「死んだ分岐」「resolve-mode schedule」「docs/gsc README」）: 同じ論点の issue は無し
- 最新の実行（cloudflare）: run-daily 46490460542 failure（job「live / update」だけ、既知 #699）、run-weekly 46292734790 success、run-monthly 46468363464 success

### 手順1

- (a) `grep -l -E '^\s*schedule:' .github/workflows/*.yml` → 0件（`.github/dependabot.yml` の `schedule:` は Dependabot の設定でワークフローではない）
- (b) `git grep -n -E "event_name|EVENT_NAME" -- .github` と `git grep -n schedule -- .github scripts docs/notes docs/gsc/README.md` で洗い出した（下の表）

### 手順2（分岐）

外した式（5ファイル・11式。どれも `github.event_name == 'schedule'` が常に偽なので、今ある契機での値は変わらない）:

| 場所 | 前 | 後 |
|---|---|---|
| .github/actions/resolve-mode/action.yml | `[ "$EVENT_NAME" = "schedule" ] \|\| [ "$SCHEDULED" = "true" ]` | `[ "$SCHEDULED" = "true" ]`（`EVENT_NAME` はサマリの1行に使うので env は残す） |
| check-image-links.yml ジョブ sns_book の if | `!cancelled() && github.event_name != 'schedule' && inputs.saikyo_resolve_test == ''` | `!cancelled() && inputs.saikyo_resolve_test == ''` |
| sync-dojo-calendar.yml `SCHEDULED` | `github.event_name == 'schedule' \|\| inputs.scheduled == true` | `inputs.scheduled == true` |
| sync-yotei.yml `SCHEDULED`・`CALENDAR_APPLY` | `(event_name == 'schedule' \|\| inputs.scheduled == true)` を含む | `inputs.scheduled == true` |
| update-live-channel.yml `SCHEDULED`・`APPLY` | 同上 | `inputs.scheduled == true` |
| update-live-channel.yml `ALLOW_SHRINK`・`ALLOW_MANY`・`ALLOW_MANY_CHANGES`・`UNUSED_REPORT` | `!(event_name == 'schedule' \|\| inputs.scheduled == true) && X` | `inputs.scheduled != true && X`（inputs が null でも同じ値） |

外さなかった分岐: check-image-links.yml のジョブ saikyo の `if: ${{ github.event_name != 'schedule' }}`（下の「未マージの work/ ブランチとの重なり」）。外すと動きが変わる分岐は無かった。

テスト: `.github` を検査するテストは無い（`grep -rl "resolve-mode\|event_name" scripts/tests` は test_live_calendar.py の無関係な一致だけ）。全ワークフローと resolve-mode を `yaml.safe_load` で読めることを確かめた（`yaml ok`）。actionlint は入っていない。`python3 -m unittest discover -s scripts/tests` → OK

### 洗い出し

| 場所 | 扱い |
|---|---|
| resolve-mode/action.yml 冒頭・38行 | 直した |
| check-image-links.yml 69（schedule は既定ブランチ）・72（schedule・scheduled）・199（sns_book の if） | 直した |
| check-image-links.yml 127（saikyo の if） | 直さない（work/1101-prp-pub が同じジョブ saikyo のコメント〈124行〉を変えている。重なる対象だけ外した） |
| check-saikyo-unregistered.yml 55・58、check-meibo.yml 61、sync-birthday-calendar.yml 67、cleanup-logs.yml 53・58、cleanup-branches.yml 50・58 | 直した（コメント） |
| regenerate-page.yml 101（schedule は既定ブランチ） | 直した（コメント） |
| regenerate-page.yml 33（「schedule・workflow_dispatch と実行ブランチ」） | 直さない（work/1101-prp-pub が直前の行に1行足しており、取り込みで衝突する） |
| regenerate-page.yml 161・178（`EVENT_NAME` と push の判定） | 直さない（push の分岐で、今もある契機） |
| sync-dojo-calendar.yml 8・75〜76・137 | 直した |
| sync-yotei.yml 9（event_name は呼ぶ側のもの）・81・83・84〜85 | 直した（9 は event_name を見なくなったので削除） |
| update-live-channel.yml 30・134・137〜144・429 | 直した |
| ask-weekly.yml 4・check-sheets-reader.yml 5・convert-x-posts.yml 5・fetch-x-posts.yml 5・fetch-cyber-forecast.yml 4（schedule を持たない） | 直さない（今も正しい） |
| check-build-failure.yml・cleanup-branches.yml 59・regenerate-saikyo.yml 144・regenerate-sitemap.yml 55 の event_name | 直さない（workflow_dispatch・push・check_run の判定で、今もある契機） |
| .github/dependabot.yml 12 | 直さない（Dependabot の設定） |
| docs/gsc/README.md 9 | 直した（毎月1日 02:00 JST、run-monthly から。schedule.json の run-monthly.yml 02:00・monthdays [1]、run-monthly.yml の `uses: ./.github/workflows/fetch-gsc.yml` で確かめた） |
| docs/notes/birthday-calendar.md 119・120 | 直した |
| docs/notes/birthday-calendar.md 114・116 | 直さない（2026-11-01 に外した schedule の記録・置いた理由の記録） |
| docs/notes/yotei-sheet.md 22・123・125〜126・135・153〜154・156 | 直した（表の列名「schedule」→「予約の起動」） |
| docs/notes/saikyo-page-design.md 768 | 直した |
| docs/notes/saikyo-page-design.md 684・764 | 直さない（2026-11-01 に外した記録） |
| docs/notes/github-actions.md 117（resolve-mode の説明）・205（手動実行の項、レビューの指摘） | 直した |
| docs/notes/github-actions.md 39〜42・104・231・275 | 直さない（今も正しい・記録・手順の一般論） |
| docs/notes/glossary.md 17・18・24、cloudflare.md 895、scheduler-worker.md | 直さない（WKP-17 で今の事実に直した記述・語の定義） |
| docs/notes/ask-worker.md・research-candidates.md の schedule | 直さない（別の意味〈質問欄の型・連盟サイトの URL〉） |
| docs/notes/chat-routines.md 121（`SCHEDULE_ENABLED` など） | 直さない（変数名の例で、範囲外のチャット側の規則） |
| scripts/sync_live_calendar.py 31・80・82・141（`SCHEDULE_EVENT`）とそのテスト | 直さない（指示の差分の範囲外〈scripts/〉。働かない分岐として残る。#564 に書く） |
| scripts/morning_report.py 28・199〜200・411、actions_status.py 121、actions_dashboard.py 29・167 | 直さない（GitHub の契機を汎用に扱う部分。mj-logs の sync-from-mj.yml は今も schedule で動き、actions_status は契機を表示する） |
| docs/decisions/automation.md | 今日の節を足した（WKP-17 の節の後ろ） |

### 未マージの work/ ブランチとの重なり

`git branch -r --no-merged origin/cloudflare` の各 work/ ブランチと `git diff -U0 origin/cloudflare...<branch> -- <変えるファイル>`:

- origin/work/1101-prp-pub（最終 2026-12-01 02:20 UTC、CHAT-1201-PRP-38 の判断待ち）: check-image-links.yml の 2・124行（ジョブ saikyo のコメント）、regenerate-page.yml の 33行の前に1行追加・233〜276行、github-actions.md 26行。→ saikyo の if（127行）と regenerate-page.yml 33行のコメントは外した。そのほかは別の箇所
- origin/work/1103-ryo5: github-actions.md 36行。別の箇所
- origin/work/1115-rsc-autowrite: automation.md 908行の後への追記。こちらは末尾。別の箇所
- 止まる条件には当たらない（重なる対象だけ外して進めた）

### cloudflare への push で起動するワークフロー

`on: push` を持つのは check-assets.yml（`work/**` だけ）・regenerate-page.yml（cloudflare、`scripts/generate_*.py`・`scripts/lib/**`・`*.js`）・regenerate-sitemap.yml（cloudflare、`**.html`）。この差分はどれの paths にも当たらないので、cloudflare への push では動かない見込み。作業ブランチへの push では check-assets.yml が動く（既知の失敗）

### 自己レビュー（サブエージェント、1回）

| 指摘 | 扱い |
|---|---|
| github-actions.md 205行の「schedule・Worker の起動は既定ブランチ」が残る（提案） | 直した（2f3da4573） |

レビューの確かめ: 外した各式は今ある契機で値が変わらない（`!(A)` と `!= true` の同値性、inputs が null のときを含む）、コメント・文書の事実は実物と合う、権限・Secret の後退なし、無関係な変更なし

### マージ

- push 直前に `git fetch origin`（cloudflare に新しいコミット無し、取り込みは不要）、テスト `OK`、`git merge-base --is-ancestor origin/cloudflare HEAD` 真
- `git push origin work/1201-wkp:cloudflare` → `9b6cbd724..1de8d3f89`
- #564 に結果のコメント https://github.com/retroeater/mj/issues/564#issuecomment-7299066742 （閉じていない）

## 報告

- 状態: 完了
- ブランチ: work/1201-wkp
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1201-WKP-18.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1201-wkp
- 確認用URL: なし（ワークフロー・部品のコメントと式、docs の変更で、サイトのページは変えていない）
- マージ: 済（1de8d3f89）
- issue: #564（着手・結果のコメント。残り〈check-image-links のジョブ saikyo の if と regenerate-page.yml 33行のコメントは work/1101-prp-pub と重なるので外した、scripts/sync_live_calendar.py の SCHEDULE_EVENT は範囲外〉を書いた）
- 判断が必要なこと: なし（#564 に移した）
- 未確認の項目: 変えた式が次の予約の起動で今までどおりに動くこと（2026-12-02 04:00 JST の run-daily〈update-live-channel・sync-yotei・sync-dojo-calendar・check-image-links・resolve-mode を使う本〉で、書く道筋に入ること。mj-logs の actions/morning.md で見られる）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 46469d59）: https://github.com/retroeater/mj-logs/tree/main/guide/46469d59

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/46469d59/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/46469d59/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/46469d59/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/46469d59/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/46469d59/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/46469d59/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/e7c6131e.md
