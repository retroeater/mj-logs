# CHAT-1204-WKP-25

- 着手日時: 2026-12-04
- 対象issue: #711
- ブランチ: work/1204-wkp
- 着手時HEAD: 3a03d4561

## 指示

【Claude作成】Claude Code 向け指示：#711（作り直しのコミット〈GITHUB_TOKEN の push〉の本番ビルドの失敗が知らされない）の原因を確かめ、手当ての案を比べる（調べだけ）
Chat-Ref: CHAT-1204-WKP-25
マージ: ドキュメントのみ（ログ）なので完了報告のうえ cloudflare へ入れてよい
作業ブランチ: クラウドセッションで実行する。work/1204-wkp を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1204-wkp origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1204-wkp の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確かめ、一致しなければ作業せず報告する。

## 目的

毎日の作り直しのワークフローのコミット（github-actions[bot]、GITHUB_TOKEN の push）で本番の Workers Builds が失敗しても、`check-build-failure.yml`（#561）が起動せず、通知が出ない（#711）。原因を確かめ、穴をふさぐ手当ての案を比べて、平野さんが選べる材料を作る。この指示ではコード・ワークフローを変えない。

### 決定（2026-12-04、平野さん）
- #711 は #564 の系列（WKP）が扱う。#561 は開け直さない（AIC のチャットで決定。#711 の本文）
- #711 の調べを、Worker のテストを CI で回す課題（#564 の 2026-12-04 のコメント）より先に行う（WKP のチャットで決定）

### 前提（チャット側。平野さんの決定ではない）
- 事実は #711 の本文の表（CHAT-1204-AIC-67 のログ「経過」）にある: bot のコミット d3424b3f3 の `Workers Builds: mj-ask`・`Workers Builds: mj` の failure で check-build-failure の run が無い。Claude の push の 595116a67 の failure では run 47267587051 が起動した。ほかの bot のコミット（2087d55f7・e628fbaa5・fa882bacb・71ba0bec4・26f41230e）の success にも run が無い
- `check-build-failure.yml` は `on: check_run: types: [completed]` と手動で起動し、ジョブの if で「Workers Builds:」の failure に絞る（cloudflare の .github/workflows/check-build-failure.yml の先頭のコメントと `on:`・`jobs.notify.if`。チャット側が 2026-12-04 に REST で読んだ）
- 見立て（未確認）: GITHUB_TOKEN の push から起きたイベントはワークフローを起動しない、という GitHub の決まりが、そのコミットに付いた外部の check-run（Cloudflare の GitHub App が作るもの）の check_run イベントにも及んでいる。CHAT-1204-AIC-68 は GitHub の文書の check_run の制約に当たると読んだが、試しては確かめていない（要確認）
- 手当ての案の候補（チャット側の案。実物に合わせて足し引きしてよい）:
  - (1) 作り直しのワークフロー（bot が push するもの全部）の最後に、push したコミットの「Workers Builds:」の check-run の完了を待って結論を見るジョブを足す（Actions の使用量が増える。待つ時間の見込みを添える）
  - (2) 作り直しの push を GITHUB_TOKEN 以外（既存の Secret のトークン・GitHub App）で行い、check_run が起動するようにする（権限・Secret の追加の要否、他の push 契機のワークフローも起動するようになる副作用）
  - (3) 毎朝の決まった時刻の確かめ（run-daily の最後のジョブや mj-logs の朝の報告〈scripts/morning_report.py〉）で、直近の cloudflare のコミットの「Workers Builds:」の check-run を REST で見て、failure があれば知らせる
  - (4) Cloudflare 側の通知（Workers Builds の失敗の通知の設定）を使う（ダッシュボードの設定。公式の文書で有無を確かめる）

## 手順

1. 同じ論点（ビルドの失敗の通知・#711・#561）の open の issue と、他セッションの着手中コメントを検索する（closed も含めて確かめ、関係があれば番号と題を表に書く）。#711 に着手中のコメントを書く。GitHub の公式の文書で、GITHUB_TOKEN による push の後に起きるイベント（push・check_run・check_suite・workflow_run など）でワークフローが起動しない決まりの範囲を確かめ、文書の URL と該当の文を `## 経過` に引く。見立て（外部の App の check-run の check_run にも及ぶか）が文書で決まるか、決まらないなら実物（REST で、bot のコミットと人のコミットの check-run の app・check_suite と、その時刻の check-build-failure の run の有無）でどこまで言えるかを書く
2. 前提の (1)〜(4) と、手順1で見つかったほかの案を、表（案・仕組み・変えるファイル〈ワークフロー・部品・スクリプト・文書〉・要る Secret・権限・Actions の使用量の見込み〈月の分数、#298。見込みの出し方を書く〉・失敗に気づくまでの遅れ・副作用・外す時機があるか）で比べる。bot が cloudflare に push するワークフローを全部洗い出して一覧にする（`git grep -n` で `git push` と commit-push の部品を使う箇所。名前の一覧を全件）。(4) は Cloudflare の公式の文書で、Workers Builds の失敗を通知する設定の有無と、Workers Paid・今の契約で使えるかを確かめる
3. `## 経過` に、比べた結果と、チャット側への推奨の案（理由・平野さんに決めてもらう点）を書く。#711 には着手中と完了（着手の解除）のコメントだけを書き、本文・状態・ラベルは変えない。#564 には書かない

## 止まる条件
- 他セッションの着手中コメントが #711 にある、または #711 が closed
- 手順で、ワークフロー・スクリプト・Secret・Cloudflare の設定を変える必要が出た（この指示は読むだけ。ワークフローの手動実行もしない）
- 変更がログと docs/decisions/ 以外に及ぶ

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、行が無くても完了報告のうえマージしてよい）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1204-WKP-25.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確かめ（2026-12-04）

- 0章: ログの「指示」欄の末尾が指示文の最後の行（「不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。」）と一致する
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし
- 同じ Chat-Ref のコミット: 全ブランチ（`git log --all --grep`）に無し。`WKP` は既存の系列（CHAT-1202-WKP-24 まで）で、最初の指示ではない
- 作業ブランチ: `origin/work/1204-wkp` もローカルも無し → `git checkout -b work/1204-wkp origin/cloudflare`（起点 3a03d4561）
- #711: open。コメント0件（他セッションの着手中なし）。着手中のコメントを書いた（issuecomment-7407323241）
- この指示ではコード・ワークフロー・Secret・Cloudflare の設定を変えていない。ワークフローの手動実行もしていない

### 1. 同じ論点の issue（closed を含む）

`search/issues`（`repo:retroeater/mj is:issue`、語: 「Workers Builds 通知」「check-build-failure」「GITHUB_TOKEN」「check_run」「ビルド 失敗」「Workers Builds」）で見た。他セッションの着手中コメントは、関係する open の issue（#564・#601・#170・#555）の直近のコメントに無い（#564 の 2026-12-04T09:09 の「着手中」は CHAT-1204-AIC-67 の分で、続く 09:11 のコメントで #711 の起票を知らせて終わっている）。

| issue | 状態 | 題 | 関係 |
|---|---|---|---|
| #711 | open | 作り直しのコミット（GITHUB_TOKEN の push）の本番ビルドの失敗が知らされない | この指示の対象 |
| #561 | closed | 本番の Workers Builds の失敗を知らせる | `check-build-failure.yml` を入れた。開け直さない（決定） |
| #634 | closed | 本番ビルド失敗の通知でプレビューの失敗を除く | `CF_BUILDS_TOKEN` でブランチを確かめる。どの案でも判定の部品（`scripts/check_build_failure.py`）として使える |
| #622 | closed | 本番の Workers Builds の失敗（2026-10-21、ae0f84931）の原因の確かめ | 失敗の原因の確かめ方（プレビューだった）の前例 |
| #564 | open | GitHub Actions の整理 | 担当の系列。この指示では書かない |
| #601 | open | 認証情報の一覧と棚卸し | 案 (2)・(3b) でトークンが増える・権限が変わる |
| #298 | closed | Actions の使用量の監視と削減 | 使用量の見込みの前提（docs/notes/github-actions.md の 2026-11 の集計） |
| #170 | open | 本番反映にゲートを設けるか検討する | 「検査が落ちても本番は出る」の論点。直接は関係しない |
| #506 | open | 予約実行の起動 | mj-scheduler の Worker の通知先。案 (3b)・(4) の知らせ先の候補 |

### 2. GitHub の文書（決まりの範囲）

**このセッションからは docs.github.com を直接読めなかった**（読みに出したサブエージェントの取得が `getaddrinfo ENOTFOUND docs.github.com`。ネットワークの許可の外）。代わりに WebSearch（docs.github.com に絞った）の結果で、次の文が今の公式の文書にあることを確かめた。check_run の文は #711 本文（#561 の調査 CHAT-1013-BLD-02 が文書から引いた文）と一字一句同じ。

- https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows の `check_run` の節:
  「To prevent recursive workflows, this event does not trigger workflows if the check run's check suite was created by GitHub Actions or if the check suite's head SHA is associated with GitHub Actions.」
  - 同じページの `check_suite` の節にも同じ形の文（「this event does not trigger workflows if the check suite was created by GitHub Actions or if the check suite's head SHA is associated with GitHub Actions」）がある（検索の結果の要約で確かめた。原文の一字一句は未確認）
  - `check_run` で起動したワークフローの `GITHUB_SHA` は「既定のブランチの最後のコミット」（同じページ。check-build-failure の run の `head_sha` が対象のコミットでなく cloudflare の先頭になるのはこのため）
- https://docs.github.com/en/actions/concepts/security/github_token （GITHUB_TOKEN の節）: GITHUB_TOKEN が起こしたイベントは、`workflow_dispatch` と `repository_dispatch` を除き、新しいワークフローの実行を作らない（再帰を防ぐため）。避けるには GitHub App のインストールのトークンか PAT を使う、とある（検索の結果の要約で確かめた。原文の一字一句は未確認。`regenerate-sitemap.yml` のコメントが同じ決まりを引いている）
- `workflow_run` の制約（何段まで連ねられるか・GITHUB_TOKEN の起動との関係）は、この調べでは文書を読めていない（下の案 (1b) を選ぶときに確かめる）

**文書で決まるか**: 決まる、と読む。外部の App（Cloudflare の `cloudflare-workers-and-pages`）が作った check suite でも、後半の「check suite's head SHA is associated with GitHub Actions」に当たれば `check_run` はワークフローを起動しない、と文書は書いている。bot のコミット（GITHUB_TOKEN の push で cloudflare に入ったコミット）の check suite の head SHA は、これに当たると読める。「associated with GitHub Actions」の定義（GITHUB_TOKEN で push したコミット、の意味か）は文書に書かれていないので、下の実物で補った。

### 3. 実物（REST、2026-12-04）

**check suite の作り手**（`commits/<sha>/check-suites`・`check-runs`）:

| コミット | 押した者 | Workers Builds の check suite の app | suite の head_branch | check-build-failure の run |
|---|---|---|---|---|
| d3424b3f3 | github-actions[bot] | cloudflare-workers-and-pages（app id 85455） | cloudflare | 無し |
| 2087d55f7 | github-actions[bot] | cloudflare-workers-and-pages | cloudflare | 無し |
| 595116a67 | Claude（まず work/1203-trp へ push） | cloudflare-workers-and-pages | work/1203-trp | 47267587051（failure = 知らせた） |

- どのコミットも check suite は Cloudflare の App が作ったもので、前半（「created by GitHub Actions」）には当たらない。違いは push した者（=head SHA が Actions に結び付くか）だけ
- 2087d55f7 に付いた `notify`（skipped）の check-run は、別の check-run の完了で起動した run（03:21:17）が、`GITHUB_SHA`＝その時点の cloudflare の先頭に付けたもので、2087d55f7 のビルドで起動したものではない（ビルドの完了は 03:19:17）

**時刻の突き合わせ**（2026-11-28〜12-04 の cloudflare の first-parent のコミット。スクリプトは scratchpad の match.py、消える）: 「Workers Builds:」の check-run の完了時刻の −5〜+90 秒に check-build-failure の `check_run` の run（期間の全 353 件）があるかを見た。

| 押した者 | check-run の数 | 直後に run がある | 無い |
|---|---|---|---|
| 人（Claude） | 143 | 141 | 2（6a3314656 の mj・mj-ask。同じ秒に完了した2件で、run が無い理由は未確認） |
| bot | 44 | 5 | 39 |

- 人の push の run は完了の 3〜6 秒後に作られる（例: 09:13:19 → 09:13:23、08:18:08 → 08:18:11、08:48:59 → 08:49:02）
- bot の「ある」5件の run は、完了の −1 秒・+35 秒・+53 秒・+68 秒・+89 秒で、3〜6 秒の型に合わない（同じ時刻に完了した別の check-run の分と読む）。**bot のコミットの check-run で起動した run は 0 件**と見てよい
- 結論: 見立て（GITHUB_TOKEN の push のコミットに付いた外部の App の check-run の `check_run` はワークフローを起動しない）は、文書の文（後半）と実物の両方で支持される。Claude の push（GitHub App `claude` のトークン）では起動している

### 4. bot が cloudflare に push するワークフロー（全件）

`git grep -n -E 'git push|commit-push' .github/` と、`git commit`・`uses: ./.github/workflows/` の呼び出しをたどった。push はすべて GITHUB_TOKEN（`github.token`、または checkout の資格情報）。

| push する箇所 | コミットの件名の型 | 起動の経路 |
|---|---|---|
| `.github/actions/commit-push/action.yml:83`（部品） | 呼ぶ側が決める | 下の4本が使う |
| ├ `check-image-links.yml:171` | data/broken_images.json | run-daily（images）・手動 |
| ├ `cleanup-logs.yml:94` | chore: remove completed … | run-weekly・手動 |
| ├ `fetch-redirect-counts.yml:128` | chore: fetch redirect … | run-monthly・手動 |
| └ `fetch-youtube.yml:85` | chore: fetch YouTube … | run-weekly・手動 |
| `regenerate-page.yml:303` | chore: regenerate … via GitHub Actions | 人の push（`scripts/generate_*.py`・`scripts/lib/**`・`*.js`）・手動・呼び出し（run-daily の logpage、update-live-channel・update-sns-book・regenerate-saikyo〈いずれも run-daily から〉、fetch-youtube〈run-weekly から〉） |
| `regenerate-sitemap.yml:100` | chore: sync sitemap lastmod … | 人の push（`**.html`）・手動 |
| `update-live-channel.yml:301` | chore: fetch live channel raw data | run-daily（live）・手動 |
| `fetch-gsc.yml:200` | chore: fetch Search Console …（docs/gsc/） | run-monthly・手動 |
| （対象外）`cleanup-branches.yml` | ブランチの削除の push（コミットなし） | run-daily・手動 |

- 一番上の起動の入口は run-daily・run-weekly・run-monthly（mj-scheduler の Worker が PAT で `workflow_dispatch`）、regenerate-page・regenerate-sitemap（人の push）、各本の手動実行
- 件数（`git log origin/cloudflare --first-parent`）: 2026-11-01〜12-04 で bot のコミット 160 件（約 4.7 件/日。人のコミットは 1,577 件）。2026-11-04〜12-04 の 148 件のうち 64 件が 19 時台 UTC（04 時台 JST、run-daily）で約 2.1 件/日、残りは日中に散る（人の push の後の regenerate-page など）
- 主な型: chore: regenerate live/ 41・workers/ask/data.json 37・fetch live 27・saikyo/ 12・log/ 10 …（11/1 以降）
- bot のコミットの Workers Builds の所要（check suite の作成〜最後の「Workers Builds:」の完了、2026-11-28〜12-04 の 39 件）: 中央値 52 秒・p90 86 秒・最短 31 秒（最長 35,200 秒は d3424b3f3 の mj-ask を翌日に手でやり直した分で外れ値）。d3424b3f3 の mj の failure は push から約 31 分後（19:06:42 → 19:37:57）

### 5. Cloudflare 側の通知（案 (4)）

サブエージェントが developers.cloudflare.com を読んだ（2026-12-04）:

- **Cloudflare Notifications に Workers Builds の失敗の種類は無い**（https://developers.cloudflare.com/notifications/notification-available/ 。Pages には「Project updates」〈Deployment failed など、All Cloudflare plans〉があるが Workers Builds の項は無い。ページの後半約3割は要約でしか読めていない）。docs/notes/cloudflare.md の 2026-11-02 の確かめ（Workers Builds の失敗の通知は無い）と同じ
- **Event Subscriptions（Queues）に Workers Builds のイベントがある**: https://developers.cloudflare.com/workers/ci-cd/builds/event-subscriptions/ に `build.started`・`build.failed`・`build.canceled`・`build.succeeded`（型は `cf.workersBuilds.worker.build.failed`、source は `workersBuilds.worker`）。中身に `buildTriggerMetadata`（branch・commitHash・author など）。「You can deploy a Worker that consumes build events and sends notifications to Slack, Discord, or any webhook endpoint.」（Cloudflare の templates のリポジトリに雛形）
- 届け方は自前: キューを作り、購読を作り（`wrangler queues subscription create` かダッシュボードの Queues > Subscriptions）、消費する Worker を置く。メール・PagerDuty への直接の配送は書かれていない
- プランの条件: 読んだページ（event-subscriptions・manage-event-subscriptions）に書かれていない。今の契約は Workers Paid なので Queues 自体は使える見込み（**未確認**。Queues の料金のページは読んでいない）
- 消費する Worker の候補: `mj-scheduler`（すでに #506 へ書くトークン〈Issues: Read and write〉を持つ）にキューの consumer を足す、または雛形から別の Worker を作る

### 6. 案の比べ

使用量の見込みの出し方: mj（private）は含まれる 3,000 分を毎月超えていて、超過は 1 分 $0.006（docs/notes/github-actions.md の 2026-11 の集計）。ジョブは 1 分に切り上げて数える。bot の push は約 4.7 件/日（うち run-daily 約 2.1 件/日）、ビルドの所要は中央値 52 秒・p90 86 秒（上の 4.）。待つジョブは「起動・checkout なし・API を数回」で 1 分＋待ち時間と置いた。

| 案 | 仕組み | 変えるファイル | 要る Secret | 権限 | Actions の見込み（月） | 気づくまでの遅れ | 副作用 | 外す時機 |
|---|---|---|---|---|---|---|---|---|
| (1a) push の後に待つ | push した各箇所の後に、そのコミットの Cloudflare の check suite の完了を待ち（上限 15〜20 分）、「Workers Builds:」の failure でジョブを失敗させる | push の8箇所（部品 commit-push と、regenerate-page・regenerate-sitemap・update-live-channel・fetch-gsc の内書き）か、新しい部品1つ＋その8箇所の呼び出し。判定は `check_build_failure.py` の関数を使える | なし（bot のコミットは cloudflare だけなので本番かの確かめは要らない） | 各ジョブに `checks: read` | 約 4.7 件/日 × 2 分 × 30 日 ≈ **約 280 分**（約 $1.7）。長いビルドの日は上限まで | 数分 | 作り直しのワークフローが「ビルドの失敗」でも赤くなる（同じ失敗通知メール）。fetch-gsc（docs/ だけでビルドが起きない）は待つ対象が無いので外すか、suite が出ないときの扱いが要る | (2)・(4) を入れたとき |
| (1b) workflow_run で一か所に | `check-build-failure.yml` に `workflow_run`（run-daily・run-weekly・run-monthly・regenerate-page・regenerate-sitemap の完了）を足し、その run の間に bot が cloudflare へ入れたコミットの check-run を見る（未完なら待つ） | check-build-failure.yml と判定のスクリプト | なし | `checks: read`・`contents: read`（今と同じ）。`actions: read`（run の期間を引くなら） | 起動の入口の run ごと（約 3〜4 回/日）× 1〜2 分 ≈ **約 100〜250 分** | 起動した run が終わるまで（run-daily は 1 時間前後） | 呼ばれる側（workflow_call）の完了では起きないので、入口の一覧を保つ要あり。`workflow_run` の段数・GITHUB_TOKEN との関係は文書を読めていない（要確認） | 同上 |
| (2) GITHUB_TOKEN 以外で push | push を PAT（fine-grained、Contents: write）か自前の GitHub App のトークンで行う。Claude の push（App のトークン）では起動している実物がある | push の8箇所（checkout の資格情報・`auth` の組み立て）。App なら `actions/create-github-app-token` を足す（新しい依存） | 新しい Secret（PAT か App の秘密鍵） | トークンに Contents: write（＋Workflows は不要） | check-build-failure は skipped が増えるだけ（0 分）。**regenerate-sitemap が bot の `**.html` のコミットごとに起動**（約 3〜4 回/日 × 約 1 分 ≈ 100 分）。regenerate-page の push の起動は対象のパスを bot が書かないかを要確認 | 今と同じ（数秒） | push 契機のワークフローが bot のコミットでも動く（再帰の確かめが要る）。資格情報が増え、期限・漏えいの管理（#601）。PAT なら持ち主の名前で push される。「head SHA is associated with GitHub Actions」から外れるかは実物（App のトークン）からの推論で、PAT は**試して確かめる要あり** | 戻すのは容易でない（トークンの棚卸しに残る） |
| (3a) 毎朝の運行の最後に見回る | run-daily の最後に、直近 24〜26 時間に cloudflare へ入った bot のコミットの「Workers Builds:」の check-run を REST で見る。run-daily 自身のコミットのビルドが未完なら待つ（上限つき）。failure があればジョブを失敗させる | run-daily.yml（ジョブ1つ）と小さなスクリプト（`check_build_failure.py` に足すか別ファイル）とテスト | なし | `checks: read`・`contents: read` | 1 日 1 回 × 1〜3 分 ≈ **約 30〜90 分** | run-daily の分は数分〜数十分。日中の bot のコミットは最大約 24 時間 | 後のビルドが成功していれば実害は消えている（Workers Builds は先頭を丸ごと出す）ので、「直近の失敗」と「cloudflare の先頭の結論」を分けて書く工夫が要る。run-daily が動かない日は見ない（#506 の朝の確かめで別に気づく） | (4) を入れたとき |
| (3b) Worker の朝の確かめに足す | mj-scheduler の 06:00 JST の確かめで同じことを見て #506 に書く | workers/scheduler/src（とテスト） | Secret は増えないが、PAT `mj-scheduler` に **Checks: Read を足す**（GitHub での再発行か権限の変更。mj は private） | Checks: Read | 0 分 | 06:00 JST まで（run-daily の分は約 2 時間、日中の分は最大約 24 時間） | #506 のコメントはトークンの持ち主の書き込みなので、本人宛ての通知メールにはならない見込み（要確認）。気づくのは朝の報告・チャット経由 | (4) を入れたとき |
| (3c) mj-logs の朝の報告 | `scripts/morning_report.py` の節を足し、actions/morning.md に書く | scripts/morning_report.py（mj-logs の同期で動く） | mj-logs の同期のトークンに Checks: Read があるかは未確認（無ければ権限の変更） | 同左 | ほぼ 0 分（同期のジョブの中で API を数回） | 翌朝のチャット | 知らせはチャットが morning.md を読んだとき。メールにはならない | (4) を入れたとき |
| (4) Cloudflare のイベント | Workers Builds の `build.failed` を Queue に購読し、消費する Worker が branch=cloudflare のものだけ知らせる（#506 へのコメント、メール〈Email Routing〉など） | Cloudflare の設定（キュー・購読）、Worker（mj-scheduler の consumer か新しい Worker）と wrangler.jsonc、テスト。知らせ先しだい | GitHub 側は増えない（mj-scheduler の PAT を使うなら） | Queues（Workers Paid） | 0 分（Queues の操作は1ビルド数回で含まれる量の内の見込み） | 数秒〜数分 | bot・人の両方のビルドが対象。今の check-build-failure.yml と知らせが重なる（後で置き換えれば、1日約100件の skipped の run と `CF_BUILDS_TOKEN` も要らなくなる）。Cloudflare の設定の変更（平野さんのダッシュボード作業）が要る。イベント購読の提供状況（ベータか）・プラン条件は未確認 | 置き換えの側 |

### 7. 推奨（チャット側へ）

**推奨: まず (3a)（毎朝の運行の最後に、直近の bot のコミットの Workers Builds を見回るジョブ）。そのうえで (4) を、今の check-build-failure.yml ごと置き換える候補として別に調べる。**

理由:
- 穴の大半は run-daily のコミット（bot のコミットの約 45%、04 時台 JST にまとまる。#711 の d3424b3f3 もこれ）で、(3a) は数分〜数十分で気づける。日中の bot のコミットは遅れが最大約 24 時間になるが、Workers Builds は先頭を丸ごと出すので、後の人の push のビルドが成功すれば実害は消える（遅れて困るのは、失敗のあと push が無い時間帯）
- Secret・トークンの権限・Cloudflare の設定を増やさない（#601 の棚卸しの対象が増えない）。知らせ方は今と同じ（ジョブの失敗通知メール）
- Actions は月 約 30〜90 分（約 $0.2〜0.5）で、(1a) の約 280 分、(2) の約 100 分＋資格情報より軽い
- 変えるのは run-daily.yml のジョブ1つと判定のスクリプト（`check_build_failure.py` の `is_build_failure` を使える）で、push の8箇所に手を入れない
- (2) は資格情報が増え、push 契機のワークフローが bot のコミットでも動くようになり（regenerate-sitemap が毎回起動）、効くかも試すまで分からないので勧めない
- (4) は bot・人の両方を数秒で拾える唯一の案だが、Cloudflare の設定・新しい消費側の Worker・知らせ先の決め直し（#506 のコメントは本人宛てのメールにならない見込み）が要り、提供状況・プランも未確認なので、置き換えの調べとして分ける

平野さんに決めてもらう点:
1. 案をどれにするか（推奨は (3a)、(4) は別の調べに回す）
2. (3a) なら: 日中の bot のコミットの失敗に気づくのが最大約 24 時間遅れてよいか。知らせを「直近 24 時間に失敗があった」とするか、「cloudflare の先頭のビルドがまだ失敗のまま」に絞るか（後で成功したものを知らせない）
3. (4) の調べ（Queues のイベント購読の提供状況・プラン・知らせ先）を #711 の続きで行うか、別の issue に分けるか

## 報告

- 状態: 判断待ち / 続き: CHAT-1204-WKP-26
- ブランチ: work/1204-wkp
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1204-WKP-25.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1204-wkp
- 確認用URL: なし
- マージ: 済（f32f850e9。ドキュメントのみの変更として、指示の「マージ:」の行のとおり）
- issue: #711（着手中・判断待ちのコメントだけ。本文・状態・ラベルは変えていない）
- 判断が必要なこと:
  - #711 の手当ての案を選ぶ（推奨は (3a) 毎朝の運行の最後の見回り。比べは `## 経過` の「6. 案の比べ」「7. 推奨」）
  - (3a) なら、日中の bot のコミットの失敗に気づくのが最大約 24 時間遅れてよいか、知らせを「直近の失敗」とするか「cloudflare の先頭が失敗のまま」に絞るか
  - Cloudflare の Workers Builds のイベント購読（Queues）での置き換え（案 (4)）の調べを、#711 の続きにするか別の issue に分けるか
- 未確認の項目:
  - GitHub の文書の原文（docs.github.com はこのセッションから読めず、WebSearch の結果で照合。check_run の文は #711 本文の引用と一致）。`workflow_run` の制約は未読
  - PAT での push で check_run が起動するか（案 (2)。Claude の App のトークンでは起動している）
  - Queues のイベント購読のプラン条件・提供状況（案 (4)）。Cloudflare Notifications の一覧の後半約3割は要約でしか読めていない
  - 6a3314656 の check-run 2件で run が無かった理由
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 1d31f9aa）: https://github.com/retroeater/mj-logs/tree/main/guide/1d31f9aa

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/1d31f9aa/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/1d31f9aa/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/1d31f9aa/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/1d31f9aa/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/1d31f9aa/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/1d31f9aa/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/3a03d456.md
