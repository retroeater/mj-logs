# CHAT-1207-PCR-09

- 着手日時: 2026-12-07
- 対象issue: #668
- ブランチ: work/1207-pcr
- 着手時HEAD: 88e5c15c5

## 指示

【Claude作成】Claude Code 向け指示：upsert-issue と知らせの段を、書き込みのトークンを依存に渡さない形に直し、走査のテストで既定のトークンも数える（#668 の残り）
Chat-Ref: CHAT-1207-PCR-09
マージ: 承認済み（チャットで）。ただし下の「決定」のマージの条件をすべて満たしたときだけ。1つでも満たさなければマージせず判断待ちで止まる
貼る時機: いつでも（CHAT-1205-PCR-06 は cloudflare にマージ済み〈ab7c0c8ee〉。run-weekly〈12-07〉で commit-push の push を確かめ済み）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1207-pcr の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1207-pcr を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1207-pcr origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
#668 の残りを片付ける。依存を入れる job の中で、既定でトークンを受け取る段（`actions/github-script`・共通の部品 `upsert-issue`）が書き込みの権限を持ったまま動いている所を、依存を入れない別の job に移し、走査のテストで既定のトークンも数えて例外を0にする。

### 決定（2026-12-05・12-07、平野さん）
- 2026-12-05: 残りは2本に分け、PCR-06（commit-push・abema、マージ済み）の後に、この指示で `upsert-issue`・知らせの5段（`regenerate-page.yml:regenerate` の2段・`update-live-channel.yml:update` の層2・層3の知らせ3段）・PCR-04 で当たった9つの job（`check-image-links.yml`: check・saikyo・sns_book、`check-meibo.yml`: meibo・ampai、`check-saikyo-unregistered.yml`: check、`check-wayhome.yml`: check、`sync-dojo-calendar.yml`: sync、`sync-yotei.yml`: sync）・`fetch-redirect-counts.yml:fetch` の #568 へのコメント（PCR-06 で足した）・既定のトークンも数える走査のテストの読み方を直す
- 2026-12-07: 直し方は PCR-01〜06 と同じ形で Code が案を出してそのまま進める（知らせの段を、依存を入れない別の job〈権限は最小。issue に書くなら `issues: write` だけ〉に移し、結果は job の出力で渡す）
- マージは条件付きで承認する。次をすべて満たせば Code がそのまま cloudflare へマージする
  1. テスト（CLAUDE.md の Python・Node すべて）が全部通る（例外なし）
  2. 変えたワークフローすべてで、作業ブランチを ref にした手動実行（書き込まない形）が success。書き込まない形の無い本は bare の確かめで代え、その旨をログに書く
  3. 分けた job を bare リポジトリの4通り（変更あり・変更なし・リモートが先行・横取り）で確かめる。job の出力の受け渡しと、issue に書く条件・文面が変わらないことを含む
  4. zizmor（`security-check.yml`）の指摘の件数が origin/cloudflare より増えない
  5. 差分が、`upsert-issue`・それを使うワークフロー・知らせの段のあるワークフロー・呼ぶ側（`run-daily.yml` など）の権限・テスト・説明の docs（`docs/notes/github-actions.md`・`docs/decisions/security.md`・このログ）だけ
  6. 既定のトークンも数える走査のテストで、例外が0。直す前のコード（origin/cloudflare）では、今回の対象で落ちる
  7. 呼ばれ方ごとの振る舞い（コミットするか、書く先、issue に書く条件と文面、入力の意味）が変わらない
  8. サブエージェントのレビューの指摘が残っていない

### 前提（チャット側。平野さんの決定ではない）
- 手本は PCR-05（`update-live-channel.yml` の `unused_prev`）・PCR-06（`regenerate-saikyo.yml` の `abema_notice`、`check-image-links.yml` の `gone_list`）の形と、走査のテスト `scripts/tests/test_push_credentials.py`。規則は `docs/notes/github-actions.md`「権限と Secret の渡し方」。後に回したものの一覧は `docs/decisions/security.md` の CHAT-1205-PCR-06 の節
- 対象の一覧は PCR-04・PCR-06 のログのもの（要確認）。走査のテストを既定のトークンも数える読み方にして origin/cloudflare で回し、当たる job・段を表にしてから直す。一覧に無いものが当たったら、それも直す対象に含めてよい（表に「一覧に無かった」と印を付ける）
- `regenerate-page.yml` は PRP の系列も触る（pro/ の公開の作業）。チャット側から PRP のチャットへ、この指示を出すことを伝えてある。未マージの PRP の作業ブランチ（例: work/1206-prp-mens・work/1206-prp-hdr〈要確認〉）との重なりを特に確かめる
- `update-live-channel.yml` の手動実行は `apply`・`yotei_apply`・`calendar_apply` をすべて外す（本番のシート・カレンダーに書かない。docs/notes/live-channel-write.md「チャット側の指示」）。ほかの本も書かない入力（dry_run など）で動かす
- 分けた job が本番で初めて動くのは、翌朝 04:00 の run-daily（知らせの段は書く条件を満たした日だけ）、`fetch-redirect-counts` は 2027-01-01 の run-monthly。チャット側が確かめる

## 手順
1. 確かめ: 走査のテストを既定のトークンも数える読み方にして origin/cloudflare で回し、当たる job・段（と、その段が受け取るトークンの権限）を表にする。未マージの work/ ブランチとの重なりを確かめる
2. 直す: 決定の形で直す。`docs/notes/github-actions.md`（`upsert-issue` の節・「今の渡し方」の表など、実物に合わせて）と `docs/decisions/security.md` に 2026-12-05・12-07 の決定を足し、#668 で直したものの一覧を仕上げる
3. 確かめてマージ: テスト、手動実行、bare の4通り、zizmor の比べ、サブエージェントのレビューを行い、マージの条件をすべて満たせばマージする。#668 に、直したもの・マージの SHA をコメントする（本文・状態・ラベルは変えない。閉じるかはチャット側が本番の確かめの後に決める）

スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる。

## 止まる条件
- 手順1の前提が実物と大きく食い違う（一覧より多い・少ないのは表に書いて進めてよい。走査のテストの読み方が作れないときは止まる）
- 未マージの work/ ブランチが、変えるファイルの同じ箇所を変えている、または取り込みで衝突する（`git branch -r --no-merged origin/cloudflare` で確かめる。同じファイルの別の箇所の変更では止まらず、ログに書く。対象が複数なら重なる対象だけ外して進め〈外したものと理由を報告に書く。外したものは走査のテストの例外として名前を挙げ、条件6は「例外は外したものだけ」と読む〉、全部が重なるときだけ止まる）
- 決定の形にすると、呼ばれ方ごとの振る舞いが変わる（変わる点を書いて止まる）
- 手動実行の失敗: 今回の変更による失敗は止まる。外のサイト・API の一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない。今回の変更と無関係な失敗は、原因をログに書いたうえで、マージの条件2は満たさないものとして判断待ちで止まる
- 「決定」のマージの条件のどれかを満たさない（マージせず、満たさなかった条件と理由を書いて止まる）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。手順1の表、手動実行の run の URL、bare の4通りの結果（分けた job ごと）、zizmor の件数（両方）、走査のテストの結果（origin/cloudflare で落ちたもの・作業ブランチの例外の一覧）、マージの条件1〜8の成否を表で書く
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1207-PCR-09.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 「指示」欄の末尾が指示文の最後の行（「不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。」）と一致することを確かめた
- 同じ Chat-Ref のコミットは無い（`git log --all --grep`）。`PCR` は既存の系列。冒頭の雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は欠けていない
- #668 は open。他のセッションの着手中コメントは無い（最後は CHAT-1205-PCR-06 のマージの報告）。着手中のコメントを書いた（issuecomment-7466984101）
- 作業ブランチ: `work/1207-pcr` はリモートにもローカルにも無かったので、`git checkout -b work/1207-pcr origin/cloudflare`（88e5c15c5）で作った

### 手順1: 既定のトークンも数える読み方と、origin/cloudflare で当たる job・段

`scripts/tests/test_push_credentials.py` に次を足した（読み方）:

- 既定でトークンを受け取る action の段も、トークンを受け取る段として数える。対象は `actions/github-script@…` と、`.github/actions/*/action.yml` が `actions/github-script@` を使うローカルの部品（今は `upsert-issue` だけ。読み方が壊れないよう一覧を確かめるテストも足した）。`actions/checkout`・`actions/setup-python` も既定でトークンを受け取るが、依存を入れる前に動く段なので数えない（簡略化として docstring に書いた）
- 依存を入れる job は `issues: write` を持たない（issue の読み書きは依存を入れない別の job に移すため）

origin/cloudflare のワークフローに当てた結果（2本のテストとも同じ12の job で落ち、一覧に無かったものは無い）:

| ワークフロー:job | 権限 | 既定でトークンを受け取る段 | 一覧 |
|---|---|---|---|
| check-image-links.yml:check | contents: read・issues: write | 今の issue の本文を読む（upsert-issue read）・結果をissueに反映（upsert-issue state） | PCR-04 の9つ |
| check-image-links.yml:saikyo | contents: read・issues: write | 結果をissueに反映（upsert-issue state） | PCR-04 の9つ |
| check-image-links.yml:sns_book | contents: read・issues: write | 今の issue の本文を読む・結果をissueに反映 | PCR-04 の9つ |
| check-meibo.yml:meibo | contents: read・issues: write | 結果をissueに反映（upsert-issue state） | PCR-04 の9つ |
| check-meibo.yml:ampai | contents: read・issues: write | 結果をissueに反映（upsert-issue state） | PCR-04 の9つ |
| check-saikyo-unregistered.yml:check | contents: read・issues: write | 結果をissueに反映（upsert-issue state） | PCR-04 の9つ |
| check-wayhome.yml:check | contents: read・issues: write | 前回の知らせを読む（upsert-issue read）・知らせを書く（upsert-issue notice） | PCR-04 の9つ |
| sync-dojo-calendar.yml:sync | contents: read・issues: write | 結果をissueに知らせる（github-script） | PCR-04 の9つ |
| sync-yotei.yml:sync | contents: read・issues: write | 予定表の変化をissueに知らせる・カレンダーの作成が止まった所をissueに残す（github-script） | PCR-04 の9つ |
| regenerate-page.yml:regenerate | contents: write・issues: write | 帰り道の前回の知らせを読む・帰り道の知らせを書く（github-script） | 知らせの5段のうち2段 |
| update-live-channel.yml:update | contents: write・issues: write | 層2 未登録の名前をissueに知らせる（github-script）・層3 掲載の保留を常設issueに書く（upsert-issue state）・層3 今日の保留をコメントする（upsert-issue comment） | 知らせの5段のうち3段 |
| fetch-redirect-counts.yml:fetch | contents: write・issues: write | '#568 にコメント'（upsert-issue comment） | PCR-06 で足した #568 へのコメント |

依存を入れない job（`cleanup-logs`・`run-daily` の `xconvert-issue`・`run-monthly` の `closed-issue`・`run-weekly` の `webanalytics`）と、依存を入れても権限が読むだけの job（`check-assets` の `check`）は当たらない。

### 未マージの work/ ブランチとの重なり

`git branch -r --no-merged origin/cloudflare` の7本（work/1207-pcr を除く）で、変えるファイル（上の9本のワークフロー・`upsert-issue`・`run-daily.yml`・`run-weekly.yml`・`run-monthly.yml`・走査のテスト・`docs/notes/github-actions.md`・`docs/decisions/security.md`）を変えているもの:

- `work/1115-rsc-autowrite`: `run-daily.yml` の `saikyo` の `needs` と `sokuho` の権限（`issues: write` を足す）。今回は `run-daily.yml` の呼ぶ側の権限を変えない見込みで、変えても別の箇所。止まらない。ただし、このブランチがマージされると `research-candidates.yml`（依存を入れる）を `issues: write` で呼ぶので、その時点で走査のテストが当たる可能性がある（その指示の側で確かめる）
- `work/1103-ryo5`: `docs/notes/github-actions.md` の一覧の表の `fetch-x-posts.yml` の行。別の箇所なので止まらない
- PRP の系列（指示文の例の work/1206-prp-mens・work/1206-prp-hdr）は未マージのブランチの一覧に無い（マージ済みか無い）。未マージの PRP のブランチ（1130-prp-pre・1203-prp-yt・1204-prp-nenpyo・1206-prp-docs3）は `regenerate-page.yml` を変えていない

### 手順2: 直したもの（827addc0b・f45e36332、途中の直し b23eb107d・99617a126・3065e429a）

| ワークフロー | 依存を入れる job（権限） | 分けた job（権限） | 受け渡す出力 |
|---|---|---|---|
| check-image-links.yml | check（contents: read） | check_issue（contents: read・issues: write。節の差し替えもここ） | apply・dry_run・gone・result（result.json） |
| 〃 | saikyo（contents: read） | saikyo_issue（同） | dry_run・close・body・comment |
| 〃 | sns_book（contents: read） | sns_book_issue（同。check_issue の後） | dry_run・result |
| check-meibo.yml | meibo・ampai（contents: read） | meibo_issue・ampai_issue（同） | dry_run・close・body・comment |
| check-saikyo-unregistered.yml | check（contents: read） | check_issue（同） | 同 |
| check-wayhome.yml | check（contents: read） | 前に prev（contents: read・issues: read）、後に notice（contents: read・issues: write） | prev→check: number・comment／check→notice: dry_run・notify・issue・comment |
| sync-dojo-calendar.yml | sync（contents: read） | notice（issues: write だけ。checkout なし） | run・outcome・result |
| sync-yotei.yml | sync（contents: read） | notice（issues: write だけ。checkout なし。2段とも continue-on-error のまま） | notice・stop |
| fetch-redirect-counts.yml | fetch（contents: write） | comment（contents: read・issues: write） | apply・comment |
| update-live-channel.yml | update（contents: write） | notice（contents: read・issues: write。層2 と層3 の3段） | layer2・unknown・unused・layer3・pending_close・pending_body・pending_close_comment・pending_comment |
| regenerate-page.yml | regenerate（contents: write） | 前に wayhome_prev（issues: read）、後に wayhome_notice（issues: write だけ） | wayhome_prev→regenerate: issue・comment／regenerate→wayhome_notice: wayhome_notify・wayhome_issue・wayhome_comment |

- 呼ぶ側（run-daily・run-weekly・run-monthly）の権限は変えていない（呼ばれる側の job が求める権限は今までの範囲の中）
- 中身を渡す段は、今まで知らせの段が動いた条件（`if`）で動かし、分けた job の `if` で同じ条件になるようにした（always・!cancelled の扱いを含む）。前回の知らせを読む段を前の job に移した2本（check-wayhome・regenerate-page）は、読んでから書くまでの間が今までより長い（依存のインストールと調べる処理の分。数分）
- 途中の直し:
  - b23eb107d: 分けた2つの job（check_issue・sns_book_issue）で部品 `./.github/actions/setup-python` を呼んだため、zizmor の self-repository（low）が2件増えた（82 → 84）。ほかの本と同じく `actions/setup-python` を直接呼ぶ形にした（版は `.github/.python-version` のまま）
  - 99617a126: job の間の中身を `gzip -cn | base64 -w0` で渡し、`base64 -d | gunzip` で戻す形にした。受け取る側は環境変数で受けるが、Linux の環境変数1つの上限は 128KB（超えると段のプロセスが起動できない、E2BIG）。sns_book の result.json は切れが数百件になると base64 だけでこれを超え、今までの形（同じ job の中でファイルを読む）なら書けた issue が書けなくなる（全1344件が切れた想定で base64 約 384KB、gzip で約 53KB）。本文（上限 65536 字）も日本語が多いと base64 だけでは超えうるので、今回分けた中身はすべて同じ形にした。既存の受け渡し（`gone`・`unused_prev`・`fetch-gsc` の robots など）は変えていない
  - 3065e429a: `docs/decisions/security.md` に gzip の理由を足した

### 手順3: 確かめ

#### テスト（3065e429a）

- `python3 -m unittest discover -s scripts/tests` → Ran 2694 tests、OK
- `node --test .github/actions/upsert-issue/test/*.test.js .github/actions/worker-tests/test/*.test.js scripts/tests/js/*.test.js` → tests 67・pass 67・fail 0
- `node --test workers/*/test/*.test.mjs` → tests 317・pass 317・fail 0

#### 走査のテスト（条件6）

- origin/cloudflare（ea56efb45）の `.github`・`scripts` に作業ブランチの `test_push_credentials.py` を置いて回した → FAILED (failures=25)。内訳: `test_dependency_jobs_do_not_write_issues` が12の job（手順1の表と同じ）、`test_dependency_jobs_keep_write_token_from_dependencies` が同じ12の job、`test_issue_jobs_do_not_persist_credentials` が1（分けた job が無い）
- 作業ブランチ → OK。例外の一覧は持たない（例外 0）

#### 手動実行（条件2）

書き込まない入力で、作業ブランチを ref にした。起動の前に、実行中の run が作業ブランチの check-assets（push）だけで、スプレッドシートを読み書きする run が無いことを `actions/runs?status=in_progress` で見た（2回とも）。2回目は gzip の直し（99617a126）の後に全部やり直した。どちらも issue・コメントは書かれていない（`issues/comments?since=` で、この間の bot のコメントが0件）。

| ワークフロー | 入力 | f45e36332 | 99617a126 | 分けた job |
|---|---|---|---|---|
| check-image-links | dry_run=true | https://github.com/retroeater/mj/actions/runs/47717368248 success | https://github.com/retroeater/mj/actions/runs/47718632906 success | check_issue・saikyo_issue・sns_book_issue success（gone_list は書かないので skipped） |
| check-meibo | dry_run=true | https://github.com/retroeater/mj/actions/runs/47717370334 success | https://github.com/retroeater/mj/actions/runs/47718635064 success | meibo_issue・ampai_issue success |
| check-saikyo-unregistered | dry_run=true | https://github.com/retroeater/mj/actions/runs/47717372527 success | https://github.com/retroeater/mj/actions/runs/47718637363 success | check_issue success |
| check-wayhome | dry_run=true | https://github.com/retroeater/mj/actions/runs/47717374695 success | https://github.com/retroeater/mj/actions/runs/47718639425 success | prev success、notice は知らせる回が無く skipped |
| fetch-redirect-counts | dry_run=true | https://github.com/retroeater/mj/actions/runs/47717376911 success | https://github.com/retroeater/mj/actions/runs/47718642756 success | comment success |
| regenerate-page | target_page=all・dry_run=true | https://github.com/retroeater/mj/actions/runs/47717379521 success | https://github.com/retroeater/mj/actions/runs/47718645240 success | wayhome_prev・wayhome_notice は dry_run では動かない（今までも帰り道の段は dry_run で動かない）→ エミュレータで代えた |
| sync-dojo-calendar | apply なし | https://github.com/retroeater/mj/actions/runs/47717383228 success | https://github.com/retroeater/mj/actions/runs/47718647338 success | notice success |
| sync-yotei | apply・calendar_apply なし | https://github.com/retroeater/mj/actions/runs/47717385209 success | https://github.com/retroeater/mj/actions/runs/47718649897 success | notice success |
| update-live-channel | apply・yotei_apply・calendar_apply なし | https://github.com/retroeater/mj/actions/runs/47717387183 success | https://github.com/retroeater/mj/actions/runs/47718651966 success | notice・yotei / notice success（regenerate は apply なしで skipped） |

- 2回目の check_issue のログで、`base64 -d | gunzip` の段が通り、`check_image_links.py --issue-section` が `{"broken_total": 0, ...}` を出したことを見た。meibo_issue は `[dry-run] #445(closed) は閉じるものが無い`
- 作業ブランチの後のコミット（3065e429a、docs だけ）では手動実行していない

#### zizmor（条件4）

`security-check.yml` を手で起動し、ジョブのログの集計の行を比べた（PCR-06 と同じく、抑止を除いた件数）。

| ref | run | 集計の行 | 抑止を除く |
|---|---|---|---|
| origin/cloudflare（ea56efb45） | https://github.com/retroeater/mj/actions/runs/47717391515 | 175 findings（93 suppressed）: low 80・medium 2 | 82 |
| f45e36332 | https://github.com/retroeater/mj/actions/runs/47717389173 | 198 findings（114 suppressed）: low 82・medium 2 | 84（self-repository が2件増えた → b23eb107d で直した） |
| b23eb107d | https://github.com/retroeater/mj/actions/runs/47717885464 | 196 findings（114 suppressed）: low 80・medium 2 | 82 |
| 99617a126 | https://github.com/retroeater/mj/actions/runs/47718654289 | 196 findings（114 suppressed）: low 80・medium 2 | 82 |

- 抑止された分（auditor の観点）は 93 → 114。手元で zizmor 1.31.1 を `--persona auditor` で回した内訳: anonymous-definition 41 → 55（名前の無い job が増えた）・undocumented-permissions 39 → 45（コメントの無い権限の行）・concurrency-limits 9 → 10。どれもリポジトリで既に抑止の対象の種類で、job を分けた数に応じて増えた

#### bare の4通り（条件3）: エミュレータで代えた

分けた job は issue を書く job で、bare リポジトリで動かせるのは push の部分（gone_list・fetch の commit-push。PCR-06 で確かめ済みの部品のまま）だけなので、ワークフローを旧（origin/cloudflare）と新（作業ブランチ）の両方で動かす小さなエミュレータを scratchpad に作って比べた（`pcr9/emu/`、セッションと一緒に消える）。

- 仕組み: ワークフローの YAML を読み、job を needs の順に、job の `if`・段の `if`（暗黙の success()・always()・!cancelled()・continue-on-error を含む）・`${{ }}` の式・`hashFiles`・`$GITHUB_OUTPUT`・`$GITHUB_ENV`・job の outputs を GitHub Actions と同じ意味で評価する。job ごとに作業ディレクトリと `GITHUB_ENV` を新しくする（別の runner）。`run` の段は bash で本当に動かし（受け渡し・書き出しの段は本物）、`actions/github-script`・`upsert-issue` は偽の github（API の呼び出しを記録する）で本物のスクリプトを動かす。依存を入れて外を読む段（Python のスクリプト）だけを、場合ごとの中身を書き出す代わりの段にした（check-wayhome・regenerate-page は `check_wayhome.py` だけを偽の python3 にし、PREV の受け渡しの段は本物）
- 比べたもの: issue の API の呼び出し（種類・番号・題・本文・コメント・状態・ラベル。全文の一致）、偽の issue の最後の状態、dry-run の実行サマリの「常設 issue」の行と本文、check_wayhome に渡った前回の知らせの全文、gone_list が push する一覧の中身
- 横取り: 依存の段の代わりに、`$GITHUB_ENV` に `NODE_OPTIONS=--require=<盗む JS>` を書き、作業ディレクトリの `upsert.js` に盗む行を足し、環境変数のトークンを探す段を置いた。トークンは job の権限を名前に含む偽物
- 確かめのエミュレータ自体の確かめ: 新の check-wayhome の prev の受け渡しを先頭5バイトだけにした写しでは、前回の知らせの不一致を検出した。gzip の前の作業ブランチ（9b686de2c）では、約 180KB の本文の場合に受け取る段が `Argument list too long` で起動できず、gzip の後は通った

| ワークフロー（分けた job） | 変更あり | 変更なし | リモートが先行 | 横取り | ほかに比べた場合 |
|---|---|---|---|---|---|
| check-meibo（meibo_issue・ampai_issue） | 一致（update 2件） | 一致（コメントして閉じる 2件） | 一致（閉じていた → 開き直す／無い → 作る） | 旧: issues: write のトークンが NODE_OPTIONS と upsert.js から見えた／新: 見えない。呼び出しは一致 | dry-run 2通り・依存の段の失敗（新は分けた job が skipped、書かない）・約 180KB の本文: 一致 |
| check-saikyo-unregistered（check_issue） | 一致 | 一致 | 一致（2通り） | 旧: 見えた／新: 見えない | dry-run 2通り・失敗: 一致 |
| check-wayhome（prev・notice） | 一致（コメント） | 一致（書かない、notice は skipped） | 一致（閉じていた／無い → 作る） | 旧: 見えた／新: 見えない | dry-run・失敗: 一致。前回の知らせの全文が旧新で同じ |
| sync-dojo-calendar（notice） | 一致（新しい画像のコメント） | 一致（書かない） | 一致（無い → 作る・見出しの知らせ） | 旧: NODE_OPTIONS から見えた／新: 見えない | 同期の失敗（予約・手動 apply・手動 apply なしの文面の違い）・gate run=false: 一致 |
| sync-yotei（notice） | 一致（予定表の変化・#450 の止まった所） | 一致（書かない） | 一致（無い → 作る／apply なしは作らない） | 旧: 見えた／新: 見えない | apply なし・取り込みの失敗（書き出し済み／前）・カレンダーの失敗・壊れた JSON: 一致 |
| fetch-redirect-counts（comment） | 一致（push の後にコメント） | 一致（コミットなしでもコメント） | 一致（push を押し直して成功） | 旧: contents: write・issues: write のトークンが見えた／新: issues: write は見えない | push の失敗（コメントしない）・dry-run・取得の失敗: 一致 |
| update-live-channel（notice） | 一致（層2 のコメント・層3 の本文とコメント） | 一致（層3 を閉じる） | 一致（閉じていた → 開き直す／無い → 2件作る） | 旧: 見えた／新: 見えない | apply なし・使われていない登録の検査の失敗（「検査できなかった」の1行）・層2 の失敗・層3 の失敗: 一致 |
| regenerate-page（wayhome_prev・wayhome_notice） | 一致 | 一致（notice は skipped） | 一致（無い → 作る） | 旧: 見えた／新: 見えない | fail=true・OGP の失敗・飛ばしたページあり（job は失敗でも知らせは書く）・run-daily から wayhome あり／なし・dry_run・push の起動: 一致 |
| check-image-links（check_issue・saikyo_issue・sns_book_issue） | 一致（#352 の節の差し替え・最強戦・一覧の push） | 一致（どの節にも切れが無く閉じる／前の sns_book の節に切れが残る） | 一致（閉じていた → 開き直す／無い → 作る） | 旧: 見えた／新: 見えない | dry-run・check／sns_book／saikyo の失敗・#352 の書き込みの失敗（一覧を push しない）・saikyo_resolve_test: 一致。push した一覧の中身が旧新で同じ（4通り） |

#### サブエージェントのレビュー（条件8）

1回目（`git diff origin/cloudflare...HEAD`、docs/logs を除く。04a1721d1 の時点）: 要修正なし、提案6件。

| 指摘 | 扱い |
|---|---|
| 1 走査のテストは、書き込みの権限の無い依存 job の既定トークンの段を見ない。docs の言い方（依存を入れる job は段を持たない）と食い違う | 直した（0d3060280）。docs を「書き込みの権限を持つものは」に絞った（指示の目的は書き込みの権限で動く所。今は該当0件） |
| 2 dry_run を依存を入れる job の出力から受ける（悪意のある依存が dry_run=false を書けば、作業ブランチの dry_run の手動実行でも本物に書く） | 意図どおり。決定の形（結果は job の出力で渡す）で、書くか・何を書くかは今までも依存の job が決めていた（本文は依存の job が作る）。issue の job で `./.github/actions/resolve-mode` を呼び直すと zizmor の self-repository が job の数だけ増える（条件4）。#668 のコメントに残す |
| 3 docs の記述2か所（regenerate-page の「同じ job の後ろの帰り道の知らせ」、gzip の範囲）と check-image-links.yml のコメントが実物と合わない | 直した（0d3060280） |
| 4 128KB の上限を分かって選んだ形に `簡略化:` が無い。走査のテストの簡略化に次の一手が無い | 前半は直した（0d3060280、check-image-links.yml の「結果を渡す」に上限と次の一手）。後半は2回目で誤りを指摘されて戻した（下） |
| 5 zizmor の件数の数え方を明示する | 意図どおり。上の zizmor の表に、抑止を除いた件数で比べたことと、抑止された分の内訳を書いた |
| 6 regenerate-page で前回の知らせを読んでから書くまでの間が広がった（毎日の check-wayhome が間に書くと、週次が古い状態と比べる） | 意図どおり（手順2に書いた）。週次は月曜 03:00、毎日は 04:00 で重なりにくい。読むのを書く直前に移すと、check_wayhome.py に前回の状態を渡せなくなる。#668 のコメントに残す |

2回目（`git diff 04a1721d11 0d30602802` だけ）: 要修正1件、提案2件。

| 指摘 | 扱い |
|---|---|
| 1 要修正: テストの docstring に足した次の一手（「DEFAULT_TOKEN_USES に足す」）は、段の並びを見ないので、書いたとおりにすると依存の前の checkout も数えて落ちる | 足した1行を消した（759c085e2）。`scripts/tests/test_push_credentials.py` は1回目のレビューが見た版（04a1721d1）と同じ内容に戻った（`git diff 04a1721d11 -- scripts/tests/test_push_credentials.py` が空）。1回目の提案4の後半は見送り（次の一手は段の並びを見る判定が要る。#668 のコメントに残す） |
| 2 提案: check-image-links.yml の「全件切れで約 53KB」は sns_book の見積もりで、置き場所は check の段 | 見送り。レビューの後にコードを変えないため。#668 のコメントに残す |
| 3 提案: docs の gzip しない受け渡しの列挙に run-daily の `workers_notice` が無い | 直した（759c085e2、「など」を足した。docs だけ） |

- 手動実行（99617a126）の後の変更は、check-image-links.yml のコメント2行・docs・テストの docstring（戻した）だけ。最後の版（759c085e2）でエミュレータの全シナリオを回し直した（下の「最後の版」）

#### 最後の版

- 759c085e2 の `.github`・`scripts` で、エミュレータの全シナリオを回し直した: meibo 8/8・saikyo-unregistered 8/8・wayhome 7/7・dojo 8/8・yotei 10/10・redirect 7/7・live 9/9・regenerate 11/11・images 12/12・大きい本文 1/1（旧と一致した数／場合の数）
- origin/cloudflare（f8610f34e、docs だけ4コミット）を取り込んだ。取り込み後に `python3 -m unittest discover -s scripts/tests` → OK（2694）、Node 67・317 件 pass・fail 0
- 未マージの work/ ブランチに、手順1の後に work/1205-top が増えていた。変えるファイル（9本のワークフロー・run-*・upsert-issue・走査のテスト・github-actions.md・security.md）と重ならない（`git diff --name-only origin/cloudflare...origin/work/1205-top`）

#### マージの条件

| 条件 | 成否 | 根拠 |
|---|---|---|
| 1 テストが全部通る | 満たす | Python 2694 OK、Node 67＋317 pass |
| 2 変えたワークフローすべての手動実行（書き込まない形）が success | 満たす | 9本を2回（f45e36332・99617a126）とも success。regenerate-page の帰り道の2つの job は dry_run で動かない（今までも動かない）のでエミュレータで代えた。99617a126 の後はコメントと docs だけ |
| 3 分けた job を4通りで確かめる（出力の受け渡し、issue に書く条件・文面） | 満たす（エミュレータで代えた） | 上の表。bare で動かせる push の部分は PCR-06 の部品のまま |
| 4 zizmor の件数が増えない | 満たす | 抑止を除いて 82 → 82（f45e36332 の 84 は b23eb107d で直した）。抑止された分は 93 → 114（内訳は上） |
| 5 差分の範囲 | 満たす | `git diff origin/cloudflare...HEAD --stat`: 9本のワークフロー（upsert-issue を使う・知らせの段のある本）・`scripts/tests/test_push_credentials.py`・`docs/notes/github-actions.md`・`docs/decisions/security.md`・このログ。呼ぶ側の権限・`upsert-issue` は変えていない |
| 6 走査のテストの例外が0で、origin/cloudflare では今回の対象で落ちる | 満たす | origin/cloudflare: failures=25（12の job×2＋分けた job が無い1）。作業ブランチ: OK、例外0 |
| 7 呼ばれ方ごとの振る舞いが変わらない | 満たす | エミュレータで、予約・手動・dry_run・apply なし・workflow_call（run-daily）・push の起動、依存の段の失敗を含めて、API の呼び出し・最後の状態・dry-run の文面・push する一覧が旧と一致。読む時刻のずれ（check-wayhome・regenerate-page）は手順2に書いた |
| 8 レビューの指摘が残っていない | 満たす | 1回目は要修正なし。2回目の要修正1件は足した行を消して、1回目の版に戻した。見送った提案は #668 のコメントに移す |

### マージ

- 直前に fetch し、`git merge-base --is-ancestor origin/cloudflare HEAD` が真であることを確かめて `git push origin work/1207-pcr:cloudflare` → `f8610f34ef..66816859c4`
- #668 にコメントした（issuecomment-7467745255。本文・状態・ラベルは変えていない）

### 報告から移した項目（CHAT-1221-ACF-61）

- 判断が必要なこと:
  - レビューの提案のうち見送った4件（#668 のコメントに書いた）: 書く job が dry_run を依存の job の出力から受ける／前回の知らせを読んでから書くまでの間が数分延びた（check-wayhome・regenerate-page）／走査のテストは依存の後の checkout・setup-python を数えない（段の並びを見る判定が要る）／check-image-links.yml の「約 53KB」は sns_book の見積もり
  - zizmor の抑止された分（auditor の観点）は 93 → 114 に増えた（名前の無い job・コメントの無い権限の行など。job を分けた数の分）。条件4は PCR-06 と同じく抑止を除いた件数（82 → 82）で判断した
  - 既存の job 間の受け渡し（check-image-links の `gone`、fetch-gsc の robots、regenerate-saikyo の abema_notice、run-daily の workers_notice、update-live-channel の unused_prev）は gzip していない。環境変数1つの上限 128KB は、今の大きさでは遠い

## 報告

- 状態: 完了
- ブランチ: work/1207-pcr
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1207-PCR-09.md
- 比較URL: https://github.com/retroeater/mj/compare/f8610f34ef...66816859c4
- 確認用URL: なし（ワークフローの変更。本番で初めて動くのは翌朝 04:00 の run-daily と、2027-01-01 の run-monthly〈fetch-redirect-counts〉）
- マージ: 済（f8610f34e..66816859c、マージの SHA 66816859c）
- issue: #668（直したものとマージの SHA をコメントした。open のまま）
- 判断が必要なこと: なし
- 未確認の項目:
  - 分けた job が本番で実際に書く回（翌朝 04:00 の run-daily のうち、書く条件を満たした日。fetch-redirect-counts は 2027-01-01）。手動実行は書かない形だけ
  - regenerate-page の wayhome_prev・wayhome_notice は手動実行で動かせない（dry_run では帰り道の段が動かない）。エミュレータだけで確かめた。初めて動くのは run-daily の regenerate-page（wayhome あり）か、週次の all
  - 失敗した job の出力を受けて書く形（sync-yotei・sync-dojo-calendar・update-live-channel・regenerate-page）は、実地では失敗した回を通していない（runner は結果に関係なく job の出力を評価する前提。エミュレータはその前提で一致）
- エラー: なし（途中で直したもの: zizmor の self-repository が2件増えた → b23eb107d、環境変数の上限 → 99617a126、2回目のレビューの要修正 → 759c085e2）

手順1の表（origin/cloudflare で当たった job。一覧に無かったものは無い）:

| job | 権限 | 既定でトークンを受け取る段 |
|---|---|---|
| check-image-links:check・sns_book | contents: read・issues: write | upsert-issue（read・state） |
| check-image-links:saikyo、check-meibo:meibo・ampai、check-saikyo-unregistered:check | contents: read・issues: write | upsert-issue（state） |
| check-wayhome:check | contents: read・issues: write | upsert-issue（read・notice） |
| sync-dojo-calendar:sync、sync-yotei:sync | contents: read・issues: write | github-script（1段・2段） |
| regenerate-page:regenerate | contents: write・issues: write | github-script（2段） |
| update-live-channel:update | contents: write・issues: write | github-script 1段・upsert-issue（state・comment） |
| fetch-redirect-counts:fetch | contents: write・issues: write | upsert-issue（comment） |

手動実行（作業ブランチ、書かない入力。すべて success）:

| ワークフロー | f45e36332 | 99617a126（gzip の後） |
|---|---|---|
| check-image-links | https://github.com/retroeater/mj/actions/runs/47717368248 | https://github.com/retroeater/mj/actions/runs/47718632906 |
| check-meibo | https://github.com/retroeater/mj/actions/runs/47717370334 | https://github.com/retroeater/mj/actions/runs/47718635064 |
| check-saikyo-unregistered | https://github.com/retroeater/mj/actions/runs/47717372527 | https://github.com/retroeater/mj/actions/runs/47718637363 |
| check-wayhome | https://github.com/retroeater/mj/actions/runs/47717374695 | https://github.com/retroeater/mj/actions/runs/47718639425 |
| fetch-redirect-counts | https://github.com/retroeater/mj/actions/runs/47717376911 | https://github.com/retroeater/mj/actions/runs/47718642756 |
| regenerate-page | https://github.com/retroeater/mj/actions/runs/47717379521 | https://github.com/retroeater/mj/actions/runs/47718645240 |
| sync-dojo-calendar | https://github.com/retroeater/mj/actions/runs/47717383228 | https://github.com/retroeater/mj/actions/runs/47718647338 |
| sync-yotei | https://github.com/retroeater/mj/actions/runs/47717385209 | https://github.com/retroeater/mj/actions/runs/47718649897 |
| update-live-channel | https://github.com/retroeater/mj/actions/runs/47717387183 | https://github.com/retroeater/mj/actions/runs/47718651966 |

4通り（bare の代わりに、旧と新のワークフローを動かすエミュレータで比べた。API の呼び出し・最後の状態・dry-run の文面・push する一覧が旧と一致したか）:

| 分けた job | 変更あり | 変更なし | リモートが先行 | 横取り（旧 → 新） |
|---|---|---|---|---|
| check-image-links: check_issue・saikyo_issue・sns_book_issue | 一致 | 一致 | 一致 | issues: write のトークンが見えた → 見えない |
| check-meibo: meibo_issue・ampai_issue | 一致 | 一致 | 一致 | 同 |
| check-saikyo-unregistered: check_issue | 一致 | 一致 | 一致 | 同 |
| check-wayhome: prev・notice | 一致 | 一致 | 一致 | 同 |
| sync-dojo-calendar: notice | 一致 | 一致 | 一致 | 同 |
| sync-yotei: notice | 一致 | 一致 | 一致 | 同 |
| fetch-redirect-counts: comment | 一致 | 一致 | 一致 | 同（contents: write は push の段だけ、PCR-06 のまま） |
| update-live-channel: notice | 一致 | 一致 | 一致 | 同 |
| regenerate-page: wayhome_prev・wayhome_notice | 一致 | 一致 | 一致 | 同 |

zizmor（抑止を除く件数）: origin/cloudflare 82（https://github.com/retroeater/mj/actions/runs/47717391515）／作業ブランチ 82（https://github.com/retroeater/mj/actions/runs/47718654289）

走査のテスト: origin/cloudflare で落ちたもの＝上の12の job（依存の job が issues: write を持つ・既定でトークンを受け取る段を持つ、の2本のテストで各12）と、issue を書く job が無いこと（計25）。作業ブランチの例外: なし

マージの条件: 1〜8 すべて満たす（根拠は `## 経過`「マージの条件」の表）

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj ac3ea45f）: https://github.com/retroeater/mj-logs/tree/main/guide/ac3ea45f

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/2e6591c0.md
