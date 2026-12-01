# CHAT-1201-WKP-19

- 着手日時: 2026-12-01
- 対象issue: #458・#564
- ブランチ: work/1201-wkp
- 着手時HEAD: a96c35ea1

## 指示

【Claude作成】Claude Code 向け指示：月次の URL 検査（fetch-gsc の task=inspect-monthly）を run-monthly.yml に組み込む（#458・#564） Chat-Ref: CHAT-1201-WKP-19 マージ: 承認済み（チャットで。2026-12-01、平野さん。条件は「止まる条件」のとおり。1つでも満たさなければマージせず止まる） 貼る時機: いつでも（CHAT-1201-WKP-18 の完了の後。前提は手順1で確かめる） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1201-wkp の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1201-wkp を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1201-wkp origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
Search Console の月次の URL 検査（#458。fetch-gsc.yml の `task=inspect-monthly`、scripts/inspect_gsc_urls.py）を run-monthly.yml に組み込む。2027-01-01 02:00 JST の run-monthly（Worker からの起動）から、毎月自動で動くようにする。SEO/AIO（SEO）の系列からの依頼で、run-monthly.yml は WKP の系列が持つ。
決定（平野さん、2026-12-01）

* 月次の URL 検査を run-monthly.yml に組み込む。1回の上限は今のまま 1,900件（1,000件に下げる案、組み込まずに SEO の系列が毎月手動で起動する案は採らない）
* 組み込みの作業は WKP の系列が行う
* 作業ブランチで URL 検査を試しに起動しない（URL 検査の1日の上限と Actions の分数のため）。本番の初回は 2027-01-01 02:00 JST の run-monthly
* この指示の cloudflare へのマージは、「止まる条件」を1つも満たさなければ承認する

前提（チャット側。平野さんの決定ではない。SEO の系列の伝言から）

* 12/1 の手動の1回目（CHAT-1201-SEO-26・42）: fetch-gsc の run 46559361625（ref cloudflare・`task=inspect-monthly`・`commit=true`）で 1,900件・198.3分（1件 6.23秒、再試行0）。結果は docs/gsc/inspect/2026-12-01.csv。リポジトリは private なので、Actions の分数が毎月約200分増える（#298 には SEO の系列がコメントする）
* 呼び方の案: 今の `gsc` ジョブ（export）の後に、別のジョブで fetch-gsc.yml を `workflow_call` の入力 `task: inspect-monthly`・`commit: true` で呼ぶ。入力の名前と既定値、`workflow_call` が task を受け付けるかは実物で確かめる（受け付けなければ、受け付けるように直すのは範囲内）
* 見てほしい点（実物に合わせて決めてよい）:
   1. export と URL 検査が同じ concurrency group なら、待ち合わせ・取り消しが起きない形にする
   2. 所要は約3.3時間。ジョブの timeout（既定 360分）の内に収まるか、`timeout-minutes` を明示するか。run-monthly の全体の終わりは 02:00 開始で 05:30 ごろになる見込み
   3. URL 検査が失敗しても、`redirects`・`closed` など他のジョブの成否に響かないこと（今の `!cancelled()` などの形に合わせる）。1日の上限（429）で止まったときに自動で再実行しない
   4. push の競合: URL 検査の CSV の push は最後に1回。同じ時間帯には run-monthly の他のジョブの push と、04:00 JST の run-daily の push がある。commit-push の `retry: rebase`（`pull --rebase`、最大3回）で通るか確かめ、足りなければ理由をログに書く
   5. URL 検査の1日の上限は 2,000件（docs/gsc/README.md「上限の数え方」）。月1回の自動の回と、手動の起動が同じ日に重ならないこと（SEO の系列は、組み込んだ後は手動で起動しない）
   6. 文書: docs/notes/github-actions.md の run-monthly と fetch-gsc の項、docs/gsc/README.md の月次の取得の説明を、組み込んだ形に直す。docs/decisions/automation.md に今日の節を足す
* run-monthly の所要が約3.5時間になるので、mj-logs の actions/morning.md の3節（所要時間の異常）と、Worker の朝の確かめ（#506、06:00 JST）に出るかもしれない。どう出る見込みかをログに書く（morning_report.py・Worker は変えない。直す必要があれば #564 に書く）
* 既知の無関係な失敗（止まる理由にしない）: 2026-12-01 04:00 の run-daily の job「live / update」（#699）、作業ブランチの check-assets.yml の失敗（mj-logs の actions/morning.md の1節）

手順

1. 前提を確かめる。(a) run-monthly.yml の今のジョブ（gsc・redirects・closed ほか）と依存・条件・concurrency、fetch-gsc.yml の `workflow_call` の入力と concurrency・timeout・commit の仕組みを読む (b) 同じ論点の open issue（クローズ済みを含めて確かめる）と、#458・#564 の他のセッションの着手中コメントを探す。#564 と #458 に着手中のコメントを書く（本文・状態・ラベルは変えない） (c) 未マージの work/ ブランチ（特に SEO の系列）が run-monthly.yml・fetch-gsc.yml・scripts/inspect_gsc_urls.py を変えていないか確かめる
2. run-monthly.yml に URL 検査のジョブを足し、必要なら fetch-gsc.yml を直す（上の見てほしい点 1〜5 の扱いを、それぞれログに書く）。テスト（run-monthly・fetch-gsc を見るものがあれば）を合わせて直すか足す。ワークフローは `yaml.safe_load` で読めることを確かめる。手動の dry-run を起動しない（URL 検査を呼ぶ形になるため）。文書（見てほしい点の6）を直す
3. テストを通し、マージの前に origin/cloudflare をマージしてテストをもう一度通してから、cloudflare へマージする。マージの後、#458 と #564 に結果のコメントを書く（組み込みの形、初回が 2027-01-01 02:00 JST の run-monthly であること、手動で起動しないこと。どちらも閉じない）

止まる条件

* 手順1の (a)〜(c) のどれかが前提と食い違う（例: fetch-gsc.yml の `workflow_call` が無い、inspect-monthly の task が無い）、または同じ論点の issue・他のセッションの着手中コメントがある
* URL 検査を組み込むと、run-monthly の今のジョブ（gsc・redirects ほか）の動き（順序・条件・push）が変わる。変えずに組み込めないときは、組み込まずに理由と案を書いて止まる
* 未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare` の一覧から確かめる）が、変えるファイルの同じ行・ジョブ・節を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く）。取り込みで生成物でない文書が衝突したとき、両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる
* テスト（作業ブランチ、および origin/cloudflare をマージした後）が1件でも失敗する
* 差分が、run-monthly.yml・fetch-gsc.yml、それを見るテスト、docs/notes/github-actions.md・docs/gsc/README.md、docs/decisions/automation.md の今日の節、docs/logs/ のこのログのほかに及ぶ
* workers/scheduler/ や scripts/inspect_gsc_urls.py を変える必要が出た（この指示では変えない）
* 作業ブランチで URL 検査（fetch-gsc の inspect・inspect-monthly、または run-monthly）を起動しないと確かめられないことがある（起動せずに止まり、何を確かめたいかを書く）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1201-WKP-19.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 0: 「指示」欄の末尾は指示文の最後の行と一致
- 同じ Chat-Ref のコミット 0件。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）の欠けなし
- 作業ブランチ: ローカルの work/1201-wkp は origin/cloudflare の祖先、`origin/work/1201-wkp` もマージ済み → `git merge --ff-only origin/cloudflare`（a96c35ea1。12/1 の手動の URL 検査の結果 docs/gsc/inspect/2026-12-01.csv を含む）
- #458・#564: どちらも open。他セッションの着手中コメントなし（#458 の最後は 12/1 の SEO の系列の比べと決定、#564 の最後はこのセッションの WKP-18 の結果）。着手中コメント https://github.com/retroeater/mj/issues/564#issuecomment-7304947556 ・ https://github.com/retroeater/mj/issues/458#issuecomment-7304947838
- issue の検索（「inspect-monthly」「URL 検査 run-monthly」「URL 検査 月次 自動」）: 同じ論点の issue は無し（#555 は #304 の月次チェック全体の自動化で、URL 検査は #458 を指す）

### 手順1

- (a) run-monthly.yml: jobs は gsc（`if: inputs.scheduled`、fetch-gsc を `commit: true`・`scheduled`）→ redirects（`needs: gsc`・`!cancelled()`）、並行に closed → closed-issue。concurrency は組 `run-monthly`（cancel-in-progress: false）。fetch-gsc.yml: `workflow_call` の入力は commit・scheduled・task（string、既定 export）で、task=inspect-monthly を受け付ける（「URL 検査」の case が inspect|inspect-monthly）。`inspect_*` の入力は workflow_call に無く、スクリプトの既定（`DEFAULT_LIMIT = 1900`）。concurrency は組 `fetch-gsc`（cancel-in-progress: false）。timeout-minutes の指定は無し（既定 360分）。COMMIT は `inputs.scheduled || inputs.commit`、コミットの手順は `!cancelled() && COMMIT && (success() || TASK != 'export')`（inspect は途中で止まっても取れた行をコミット）、push は3回の `pull --rebase`
- (c) 未マージの work/ ブランチ: run-monthly.yml・fetch-gsc.yml・scripts/inspect_gsc_urls.py を変えているものは無い。docs/notes/github-actions.md は work/1101-prp-pub（26行）・work/1103-ryo5（36行）、docs/decisions/automation.md は work/1115-rsc-autowrite（908行の後）で、どれも別の箇所

### 手順2（組み込み）

run-monthly.yml にジョブ `inspect` を足した（`needs: gsc`、`if: ${{ !cancelled() && inputs.scheduled }}`、permissions contents: write・issues: write、`uses: ./.github/workflows/fetch-gsc.yml`、with task: inspect-monthly・commit: true・scheduled、Secret GSC_SERVICE_ACCOUNT_JSON）。gsc・redirects・closed・closed-issue は変えていない。fetch-gsc.yml は手順「URL 検査」に `timeout-minutes: 330` を足した（レビューの提案3）。

見てほしい点の扱い:

1. concurrency: fetch-gsc の組 `fetch-gsc` に export と URL 検査が同時に入らないよう、inspect を `needs: gsc` にした（gsc の終わった後に始まる）。待つのは最大1本なので取り消しは起きない。gsc は失敗・スキップでも `!cancelled()` で inspect は動く。同じ時刻に別の手動の fetch-gsc があれば inspect はその終わりを待つ（取り消しにはならない）
2. timeout: 198分（12/1 の回）に対してジョブの既定 360分。ジョブの上限で取り消されるとコミットの手順（`!cancelled()`）が動かず取れた行を失うので、手順「URL 検査」を 330分で打ち切って失敗にし、取れた行をコミットするようにした。手順の時間切れは run の取り消しではないので `cancelled()` は偽のまま（レビューの確かめ。スクリプトは1行ごとに flush する）。呼ぶ側の job（`uses:`）には `timeout-minutes` を書けない。run-monthly の終わりは 02:00 開始で 05:25〜05:30 ごろの見込み
3. 他のジョブへの影響: inspect を `needs` に持つジョブは無い（テストで確かめる）。inspect が失敗すると run-monthly 全体の結果は failure になるが、redirects・closed・closed-issue の成否は変わらない。429 で止まったときは取れた行をコミットして失敗で終わる。自動の取り直しは無い（ワークフローに再実行は無く、Worker の埋め合わせは `[scheduled]` の実行が「無い」ときだけ起動する。失敗した実行があれば起動しない）
4. push: 書くのは `docs/gsc/inspect/<取得の開始日>.csv`（新しいファイル）だけ。checkout は 02:0x の SHA なので、05:2x の最初の push は run-daily（04:00）などの後で拒否されるが、3回の `pull --rebase` で衝突せずに通る見込み（パスが重ならない）。3回とも競り負けたときは失敗で終わり、その回の結果はコミットされない（今までの手動の回と同じ形。足すのは見送った）
5. 1日の上限: 上限は直近24時間の幅で 2,000件（docs/gsc/README.md の実測）。月次の回は 1,900件なので、月末日の 02:00 JST ごろから2日の 06:00 JST ごろまでは手動で URL 検査を起動しない、と docs/gsc/README.md と docs/notes/github-actions.md に書いた。run-monthly の手動実行では inspect を飛ばす（`inputs.scheduled` が偽）
6. 文書: docs/notes/github-actions.md の表の fetch-gsc・run-monthly の行、「run-weekly.yml・run-monthly.yml」の run-monthly の項、fetch-gsc の項。docs/gsc/README.md の月次の取得の行。docs/decisions/automation.md に今日の節

### 朝の報告と Worker の朝の確かめへの出方（見込み。morning_report.py・Worker は変えていない）

- mj-logs の actions/morning.md の3節（所要時間の異常）: run-monthly の予約の実行の所要は今まで約7分（11/30 17:00Z の回は 6分34秒）。判定は直近20回（`MEDIAN_RUNS`）の中央値で、ほかの回の中央値が 600秒未満なら 600秒以上で出る（`SLOW_SECONDS`）。月1回なので、2027-01 から当分のあいだ（長い回が20回中の過半になるまで、約1年）毎月の翌朝に「所要 3時間台」の行が出る見込み。読み方: URL 検査の組み込みによるもので異常ではない。基準を変えるかは #564 に書いた
- Worker の朝の確かめ（06:00 JST、#506）: 当日の run-monthly の実行が success でなければ #506 にコメントする。終わりの見込みは 05:25〜05:30 で余裕は約35分。URL 検査の応答が遅い・起動が埋め合わせで遅れた日は「実行中」として知らせる。06:15・06:30 の回は 06:00 のコメントがあれば書き直さないので、その日の inspect の成否は実行の画面か mj-logs の morning.md で見る（github-actions.md に書いた）

### テスト

- 足した scripts/tests/test_run_monthly.py（3件。標準ライブラリと `actions_dashboard.parse_workflow`）: inspect が `needs: gsc`・fetch-gsc を呼ぶ・`!cancelled() && inputs.scheduled`・task inspect-monthly・commit true・contents/issues: write、ほかのジョブが inspect を待たない、fetch-gsc の workflow_call が task を受け付ける。修正前の run-monthly.yml では1本目が落ちる（`FAILED (errors=1)`）
- `yaml.safe_load` で run-monthly.yml・fetch-gsc.yml を読めた。`python3 -m unittest discover -s scripts/tests` → OK
- 作業ブランチで URL 検査・run-monthly は起動していない（決定のとおり）

### 自己レビュー（サブエージェント、2回）

1回目:

| 指摘 | 扱い |
|---|---|
| 手動で起動しない期間「1日の前後24時間」が、終わり（05:30）基準の24時間と合わない（要修正、文書） | 直した（44136c944） |
| Worker の朝の確かめ（#506）に「実行中」と出る見込みの記述が無い（提案） | 直した（github-actions.md とこのログ） |
| ジョブの 360分で取り消されると取れた行を失う。手順に timeout-minutes を（提案） | 直した（fetch-gsc.yml の手順「URL 検査」に 330分） |
| テストで permissions を確かめていない（提案） | 直した（assert 2行） |
| run-monthly.yml のコメント「書かない道筋が無い」は workflow_call に限る（提案） | 直した |
| 表の run-monthly の行の手動実行に inspect が無い（提案） | 直した |

2回目（44136c944 の差分だけ）:

| 指摘 | 扱い |
|---|---|
| 「05:30 の24時間後（2日 06:00 ごろ）」の計算が合わない（提案） | 直した（2994fb7d5。「24時間後〈2日 05:30 ごろ〉より余裕を見て2日 06:00 JST まで」。docs のみ） |

確かめ: 手順の時間切れでも `cancelled()` は偽でコミットの手順が動く、export は影響なし、手動の inspect は修正前より取れた行を残せる、文書の4点は実物と合う

### マージ

- `git merge --no-edit origin/cloudflare`（68a5f8ebf まで、衝突なし）の後にテスト `OK`。push 直前に再 fetch して `git merge-base --is-ancestor origin/cloudflare HEAD` 真
- `git push origin work/1201-wkp:cloudflare` → `68a5f8ebf..41c4fa1e2`。差分は docs/ と .github/ と scripts/tests/ だけなので、cloudflare への push で起動する `on: push` のワークフロー（regenerate-page・regenerate-sitemap）の paths には当たらない
- 結果のコメント: https://github.com/retroeater/mj/issues/458#issuecomment-7305106521 ・ https://github.com/retroeater/mj/issues/564#issuecomment-7305106789 （どちらも閉じていない。#564 には朝の報告の3節の基準の論点を残した）

## 報告

- 状態: 完了
- ブランチ: work/1201-wkp
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1201-WKP-19.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1201-wkp
- 確認用URL: なし（ワークフロー・テスト・docs の変更で、サイトのページは変えていない）
- マージ: 済（41c4fa1e2）
- issue: #458・#564（着手・結果のコメント。#564 に朝の報告の3節〈所要時間の異常〉の基準の論点を残した）
- 判断が必要なこと: なし（#564 に移した）
- 未確認の項目: 初回の予約実行は 2027-01-01 02:00 JST の run-monthly（ジョブ inspect が 1,900件をコミットし、05:30 JST ごろに終わること。06:00 JST の #506 に「実行中」が出ないこと。push が通ること）。手順の時間切れ（330分）でコミットの手順が動くことは起動して確かめていない（公式の動きとスクリプトの flush からの見込み）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 4ebe46c0）: https://github.com/retroeater/mj-logs/tree/main/guide/4ebe46c0

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/4ebe46c0/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/4ebe46c0/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/4ebe46c0/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/4ebe46c0/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/4ebe46c0/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/4ebe46c0/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/e7c6131e.md
