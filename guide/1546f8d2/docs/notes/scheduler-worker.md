# 予約実行を起動する Worker（mj-scheduler、#504）

GitHub Actions の予約実行（`schedule`）は予定より2時間半〜5時間遅れる（#491）。そこで Cloudflare の Worker の定時実行（Cron Triggers）から、
ワークフローを `workflow_dispatch` で時刻どおりに起動する。設計・決定・段階は #504 の本文、起動時刻・依存関係の確かめは #505（2026-10-06 に済。結果は #505 のコメント）、通知先は #506。

**2026-10-05 の夜に平野さんがつなぎ、動いている。** 最初の定時の起動は 10/6 04:20 JST（delete-merged-branches の run #15、04:20:36 に作られ予定から 36 秒の遅れ、success）。設定は下の「ダッシュボードの設定（申告値）」。

## 構成

| ファイル | 中身 |
|---|---|
| `workers/scheduler/wrangler.jsonc` | Worker の名前 `mj-scheduler`・cron `* * * * *`（毎分、#298 で `*/5` から変えた）・秘密でない設定（`vars`）。`workers_dev` と `preview_urls` は `false`（fetch の入口を持たないので公開の URL は要らない） |
| `workers/scheduler/schedule.json` | 起動の表（下の「起動の表の直し方」） |
| `workers/scheduler/src/index.mjs` | 定時実行の入口（`scheduled`）。Secret が無ければ `console.error` に書いて終わる |
| `workers/scheduler/src/scheduler.mjs` | 判定（この回に起動する行・当日の行の状態・通知の文面）と GitHub API の呼び出し。時刻と `fetch` を引数で受ける |
| `workers/scheduler/test/scheduler.test.mjs` | `node --test` のテスト。GitHub の API は呼ばない（偽の `fetch`） |

- npm の依存は無い（`package.json` も無い）。`wrangler` もリポジトリに入れない。ビルドとデプロイは Workers Builds が行う（`npx wrangler deploy`）
- `workers/` は `.assetsignore` で配信の対象から外している（サイトの Worker は `assets.directory` が `./`）。外さないとコードと表が公開される
- `vars`: `GITHUB_REPOSITORY`（`retroeater/mj`）・`DISPATCH_REF`（`cloudflare`）・`NOTIFY_ISSUE`（`506`）。Secret: `GITHUB_TOKEN`（下の「トークン」）
- セッションから `wrangler deploy` はしない（CLAUDE.md「禁止事項」）。`wrangler dev` でも試さない（セッションに `wrangler` は無い）

## 動き

1. **起動**: cron の回ごとに、定時実行の予定時刻（`controller.scheduledTime`）を JST に直す。窓は「前の回の時刻より後〜この回の時刻まで」（1分）。
   その窓に予定の時刻が入る有効な行を、`POST /repos/retroeater/mj/actions/workflows/<ファイル名>/dispatches`（ref `cloudflare`、inputs `{"scheduled": "true"}`）で起動する。値は文字列で送る（真偽の入力に文字列の `"true"` が通ることを手動実行で確かめてある。REST の文書は inputs の値の型を決めていない）。
   窓は重ならないので、同じ行を二重に起動しない。
   **取りこぼした回の埋め合わせ（2026-10-14 から、CHAT-1014-ACF-18）**: Cloudflare の回は抜けたり、元の `scheduledTime` のまま遅れて届いたりする（2026-10-14 の朝、#504 の ACF-16 のコメント）。状態は持たない。
   - 時刻どおりの回（実際の時刻〈`Date.now()`〉と `scheduledTime` の差が2分以内）: 予定の行はそのまま起動する。加えて、実際の時刻の1分の窓に「予定から 5・10・20・40 分後」が入る行（チェックポイント）は、`GET …/workflows/<ファイル>/runs?event=workflow_dispatch&branch=cloudflare&created>=<予定>` を1回引き、題が `[scheduled]` の実行が無ければ起動する（Observability に `{"event":"catchup",…}`。下の「ログ（Workers Logs）」）
   - 遅れて届いた回（差が2分超）: 予定の行をそのまま起動せず、同じ一覧で確かめてから起動する。予定から60分を過ぎていれば何もしない。チェックポイントと朝の確かめは見ない（同じ時刻にまとめて届くため）
   - 起動は表の順。一覧を引けなかった行は起動しない（次のチェックポイントで確かめ直す）。REST は1行1日4回（5行で20回）増える
2. **起動の失敗**: API が 2xx 以外を返したら（つながらなかったときも）、その場で #506 にコメントする
3. **朝の確かめ（#504 の「層1」）**: 06:00 JST の回（時刻どおりの回だけ）に、当日の有効な行のうち予定が 06:00 より前のものごとに、当日（JST）に作られた実行の一覧を引く（`created>=<当日 0 時>`）。
   すべて success なら何もしない。それ以外は #506 に1件コメントする。実行の一覧は `event=workflow_dispatch` で絞る（push の実行が1日に100件を超えるワークフローでは、絞らないと1ページ目に予約の起動が載らない）。
   `head_branch` では絞らないので、作業ブランチで `scheduled` を付けた試験の成功も当日の success に数える。**直さない（2026-10-08 の決定）**: 困るのは JST 0:00〜06:00 に作業ブランチで `scheduled` を付けて試験した日だけで、日中の試験はその日の 06:00 の確かめの後になり、翌日の分にも数えない
   **06:15・06:30 の回で書き直す（2026-10-14 から）**: 06:00 の回が抜けた日のため、`GET /issues/506/comments?since=<当日 0 時>` を1回引き、「<日付> の朝の予約実行」で始まるコメント（書き手が `retroeater`〈Worker のトークンの持ち主〉か `github-actions[bot]` のもの。`TRUSTED_COMMENTERS`、CHAT-1018-SEC-04）が無ければ同じ確かめを行う（すべて success なら書かない。REST は1日 最大 2×〈1+行の数〉回）
4. **mj-logs の同期（#298）**: 毎回 `GET /repos/retroeater/mj` の `pushed_at` を読み、この回の予定時刻から6分以内なら（2026-10-21 に3分から広げた。配備し直しの後に起動しない回の取りこぼしに備える、#298）、mj-logs の `sync-from-mj.yml` を `workflow_dispatch`（ref `main`、inputs なし）で起動する（`dispatchSync()`、行き先は `scheduler.mjs` の定数 `SYNC`）。
   1回の push で後の5〜6回が起動するが、mj-logs 側は concurrency で1本ずつ動き、写すものが無ければコミットしない。失敗は `console.error` に書くだけで #506 には書かない（毎分の回で通知が増えるため）。朝の確かめの対象にも入れない。毎朝の運行の後の書き直しは、Worker ではなく run-daily.yml の最後のジョブ `logs` が同じ起動を行う（#563、`docs/notes/github-actions.md`「run-daily.yml」）。
   起動の表（`schedule.json`）の行ではない。トークンは同じ `GITHUB_TOKEN`（対象に mj-logs を足してある）

## 予約の起動の見分け方

実行の一覧の API には入力が出ない。そこで、起動するワークフローに `run-name` を足し、`scheduled` が真のときだけ題の先頭に `[scheduled]` を付ける。
Worker は「`event` が `workflow_dispatch` で、`display_title` が `[scheduled]` で始まる実行」を予約の起動とみなす。

```yaml
run-name: ${{ inputs.scheduled && '[scheduled] <ワークフローの name>' || '' }}
```

- `scheduled` が偽なら空になり、GitHub の既定の題になる（公式の文書: run-name が空なら契機ごとの既定の題）
- `inputs.scheduled` は真偽のまま、`github.event.inputs.scheduled` は文字列になる（公式の文書の `inputs` コンテキストの注記）。シェルでは `env` に `${{ inputs.scheduled }}` を渡し `"true"` と比べる
- `display_title` は mj-logs の `actions/status.md` には書かれない（`scripts/actions_status.py` は題を書かない）
- Worker から起動するワークフローを足すときは、入力 `scheduled`・`run-name`・「`scheduled` が真」の判定の3つを足す。`workflow_dispatch` の入力の上限は 25 個（公式の文書）

## 保険の予約実行のゲート（update-live-channel）

**2026-11-01 に外した（#564 の段④、CHAT-1101-WKP-05）。** update-live-channel の保険の予約実行（`schedule`、06:43 JST）と一緒に、当日の予約の起動が成功済みなら保険の実行を止めるゲート（ジョブ `update` のステップ「実行するかどうかを決める」の API の照会と、そのための `actions: read`）を消した。
毎日・週次の本の保険の `schedule` も同時に外したので、Worker からの起動が抜けた日は、埋め合わせ（上の「動き」の 1.「起動」）と朝の確かめ（同じく 3.）の #506 の通知で気づいて手で動かす。月次の2本（fetch-gsc・fetch-redirect-counts）の `schedule` と、JST で1日の回だけ動かすゲートも 2026-12-01 に外した（#564）。

Worker ごと止まったとき（Workers の Spend limits の上限に達したときなど）は、起動・埋め合わせ・朝の確かめのどれも動かず #506 にも書かれない。止まる範囲と再開の手順は `docs/notes/cloudflare.md`「Workers の Spend limits」。

## 起動の表の直し方

`workers/scheduler/schedule.json` の `rows` に1行1オブジェクトで書く。

| キー | 中身 |
|---|---|
| `workflow` | ワークフローのファイル名（例 `run-daily.yml`）。`^[a-z0-9-]+\.ya?ml$` に合わない行は捨てて Observability に書く（API のパスに入れるため。`validRows()`） |
| `time` | JST の時刻 `HH:MM`（毎分の回で、その分に起動する） |
| `weekdays` | 省略可。JST の曜日の配列（0=日曜〜6=土曜）。省略は毎日 |
| `monthdays` | 省略可。JST の日の配列（例 `[1]`）。省略は毎日 |
| `enabled` | `false` の行は起動もしないし、朝の確かめでも見ない |

今の表は3行: `run-daily.yml` 毎日 04:00（毎朝の運行。2026-10-16 から。update-live-channel・update-sns-book を順に、その後に regenerate-saikyo・check-image-links を並行に〈check-image-links は 2026-11-05〜11-10 だけ run-weekly。regenerate-saikyo の再生成は 2026-12-12 から月曜だけ〉、sync-dojo-calendar と、2026-11-03 から sync-birthday-calendar・fetch-x-posts → convert-x-posts〈run-weekly から移した〉などを並行に呼ぶ。cleanup-branches・check-meibo・check-saikyo-unregistered は 2026-12 に run-weekly へ移した〈CHAT-1212-WKP-61〉。`docs/notes/github-actions.md`「run-daily.yml」、#564）、`run-weekly.yml` 月曜 03:00（週次の運行。初回は 2026-10-26。2026-11-02 までは 02:00）、`run-monthly.yml` 1日 02:00（月次の運行。初回は 2026-11-01。2026-11-01 は 03:00。2つは `docs/notes/github-actions.md`「run-weekly.yml・run-monthly.yml」、#564 の段④）。それまでの5行（update-live-channel 04:00・update-sns-book 04:10・sync-dojo-calendar 04:15・delete-merged-branches 04:20・check-image-links 04:30）と戻し方は同じ節。`sync-logs.yml` 毎日 05:30 の行は 2026-10-07 に消した（#298）。時刻の案は #504 の本文「起動時刻の案と範囲」。

- 表を変えて `cloudflare` に入ると、Workers Builds の `mj-scheduler` がデプロイする（check-run「Workers Builds: mj-scheduler」）。cron の変更の反映は15分を超えることがある（2026-10-07 は配備〈09:56 UTC〉から約28分後の 10:24 まで mj-logs の同期が起動しなかった。チャット側の記録では古い cron が約1時間残った。リポジトリからは検証できない、#298）。`workers/scheduler/` の外だけを変える push ではビルドされない（2026-10-06 に check-run で確かめた）
- **`workers/scheduler/` を変えるマージの後は、ダッシュボード（Workers & Pages > `mj-scheduler` > Deployments）で、そのコミットを含むビルドが Ready になったことを確かめる。check-run が無いことだけで「ビルドされていない」と判断しない**（Skipped のビルドには check-run が付かない）。2026-10-15 の段③-2（#564）では、`schedule.json` を変えたマージの push（先頭 a5b7e739d）のビルドが Skipped になり（原因は不明。CHAT-1016-WFL-19 のログ）、約15分後の別の push（06dc3158 を含む）のビルドで Ready になった（チャット側がダッシュボードで見た）。Skipped のままのときは、ダッシュボードからビルドをやり直すか、`workers/scheduler/` を含む次の push を待つ
- 表に足すワークフローは、先に上の「予約の起動の見分け方」の3つを足しておく。足さないと、`scheduled` が知らない入力として 422 になる

## テスト

```
node --test 'workers/scheduler/test/*.test.mjs'
```

Node 22 で、引数にディレクトリを渡すと失敗する。パターンを引用符で囲んで渡す。定時実行の入口（`index.mjs`）は `schedule.json` を取り込むため、Node のテストでは読まない。

## 通知の読み方

#506 の本文に書いた（未起動・起動待ち・失敗・実行中・無効・確認できず、手動で成功済み）。すべて success の日は何も書かれない。
**Worker やトークンが止まると、#506 にも何も書かれない。** その日の起動があったかは mj-logs の `actions/morning.md` の2節「予約実行の未実行」でも見る（#504 の「層2」。`scripts/morning_report.py` が `schedule.json` の行と実行の一覧を突き合わせる）。

## ログ（Workers Logs）

`wrangler.jsonc` の `observability` を `{"enabled": true}` にしている（2026-10-06、#504）。`head_sampling_rate` は省略で、既定は 1（すべての起動を残す）。
見る場所はダッシュボードの Workers & Pages > `mj-scheduler` > Observability。Events の一覧に時刻（JST）・Level・Message が並ぶ。毎回の起動は Message が cron の式（2026-10-07 までは `*/5 * * * *`）・Level が info で、Worker の書いた行は Level が空・Message に本文が出る（2026-10-07 の平野さんの画面。申告値）。保存は7日。2026-11-30 までの上限は月 2,000 万件（Workers Paid。それまでの Free は3日・1日 20 万件）。2026-12-01 からは別の契約の Cloudflare Observability の有料の枠（課金の期間あたり取り込み 50GB・保存 10GB-月。超過は課金）で決まる（解約できず有料の枠のまま使う、2026-12-02 の決定。`docs/notes/cloudflare.md`「ビルド時間の見積もり（2026-10-21、#363）」）。この Worker は1日 1,440 回（月 4.5 万回ほど）の起動で、Worker の書く行は起動した回だけなので、合わせても上限より十分小さい。

Worker が書く行は1行1 JSON で、`event` の鍵で種類を分ける（2026-10-21 から。それまでは日本語の文。何もしない回は書かない。トークン・issue のコメントの本文は書かない）:

- 予定の回の起動: `{"event":"dispatch","workflow":"run-daily.yml","status":204}`
- 取りこぼしの埋め合わせの起動: `{"event":"catchup","planned":"04:00","workflow":"run-daily.yml","status":204}`（`dispatch` の行は書かない）
- mj-logs の同期の起動: `{"event":"sync","workflow":"sync-from-mj.yml","status":204}`（起動しない回は書かない）
- 朝の確かめ（06:00、抜けたら 06:15・06:30）: `{"event":"morning_check","date":"2026-10-06","planned":1,"success":1,"other":0,"notified":false}`（`notified` は #506 に書いたか）
- 起動の表から捨てた行（`console.error`）: `{"event":"invalid_row","workflow":"…"}`
- 失敗（`console.error`）: `{"event":"error","kind":"dispatch","workflow":"a.yml","status":401,"message":"…"}`。`kind` は `dispatch`（起動）・`catchup_check`（埋め合わせの一覧）・`sync_check`（同期の判定）・`sync`（同期の起動）・`morning_check`（確かめ）・`morning_retry_check`（書き直しの判定）・`comment`（issue へのコメント）・`no_secret`（Secret なし）

数えるときは Observability の Events で `event` の値を絞る（例: cron が抜けた回数は `catchup` の件数、同期の起動回数は `sync` の件数、失敗は `error` を `kind` で分ける）。保存の7日より前は数えられない。

## トークン

- fine-grained の PAT。対象は `retroeater/mj` と `retroeater/mj-logs`（mj-logs は 2026-10-07 に平野さんが足した。同期の起動のため。申告値）。権限は Actions: Read and write（起動と実行の一覧）・Issues: Read and write（通知）。Metadata: Read は自動で付く。期限は 2027-10-05（2026-10-05 の夜に発行。決定は 366 日だが、画面で選んだのは 365 日）。名前は `mj-scheduler`
- 置き場所は `mj-scheduler` の Secret `GITHUB_TOKEN` だけ。リポジトリ・ログ・チャットには書かない
- 期限が切れると、起動も通知も止まる（#506 にも書かれない）。期限の1か月前（2027-09-05）に【R#506】の予定がカレンダーに入っている（#504 を 2026-12-02 に閉じたので、予定の題を #506 に付け替える。付け替えはチャット側）
- 差し替え: GitHub で新しいトークンを同じ条件で発行 → Cloudflare の `mj-scheduler` の Settings > Variables and Secrets で `GITHUB_TOKEN` の値を差し替える → 古いトークンを GitHub で消す。発行は差し替えの直前にする（値は一度しか表示されない）

## ダッシュボードの設定（申告値）

**平野さんの画面（スクリーンショット）の申告値で、セッションからは検証できない。** 時刻は JST。

| 対象 | 値 |
|---|---|
| 作成（10/5） | Project name `mj-scheduler`、Build command 空、Deploy command `npx wrangler deploy`、Path `/workers/scheduler`、Enable Preview builds OFF、API token は既存の `mj build token`（「artifacts_read・artifacts_write が無い」の注意書きが出たが権限は変えていない） |
| 最初のビルド（10/5 22:51） | 成功、34 秒（Initializing 6 秒・Cloning 5 秒・Installing 0.1 秒・残りが Deploying）。「Manually deployed」、wrangler 4.147.0、Total Upload 10.07 KiB。ログに `Deployed mj-scheduler triggers`・`schedule: */5 * * * *` と vars の3つ |
| Settings > Build（10/6 11:20） | Build watch paths の Include は `workers/scheduler/**` の1つだけ。Exclude は `node_modules/**, .git/`。Build command None・Deploy command `npx wrangler deploy`・Root directory `/workers/scheduler`・ブランチ `cloudflare`。「Builds for Preview branches」は OFF。**10/5 23:00〜23:10 に Include の `*` を `workers/scheduler/*` に変えたつもりが保存されず、`*` が残っていた**（10/6 11:20 に直した） |
| Settings > Variables and Secrets（10/5 23:35） | Variable `DISPATCH_REF`・`GITHUB_REPOSITORY`・`NOTIFY_ISSUE`（`wrangler.jsonc` の vars と同じ値）。Secret `GITHUB_TOKEN` |
| GitHub のトークン（10/5 23:30 ごろ発行） | fine-grained、名前 `mj-scheduler`、Resource owner retroeater、Only select repositories で retroeater/mj、Actions・Issues が Read and write、Metadata が Read-only、期限 2027-10-05 |
| サイトの Worker `mj`（10/6 11:20） | Build watch paths の Exclude は `.git/`・`docs/**`・`node_modules/**`・`workers/**`（10/5 の深夜に足した `workers/*` を 10/6 11:20 に `workers/**` に置き換えた。詳しくは `docs/notes/cloudflare.md`「本番反映（デプロイ）の仕組み」） |
| Cron Triggers | つなぐ前は 0 本（アプリケーションは `mj` だけで、`mj` は静的アセットだけなので Triggers を持てない）。今は `mj-scheduler` の1本（Workers Paid でアカウントに 250 本まで。2026-10-21 までの Free は5本） |
| API トークン（10/6 00:00） | `mj build token (Workers Builds)` の1本のまま。**`mj-scheduler` の接続でトークンは増えなかった** |

## 作り直すときの手順

1. Workers & Pages >「Create application」→ リポジトリ `retroeater/mj` を選ぶ →「Set up your application」
   - Project name: **`mj-scheduler`**（`wrangler.jsonc` の `name` と同じ。違うとビルドが「The name in your Wrangler configuration file … must match the name of your Worker」で失敗する）
   - Build command は空、Deploy command は `npx wrangler deploy`。「Enable Preview builds」は OFF（`preview_urls` も `false`）
   - 「Advanced settings」の「Path」を `/workers/scheduler` にする（既定は `/`）。API token は既存の `mj build token` を選ぶ。ビルド用の変数の欄は空のまま
2. 作った Worker > Settings > Build > Build watch paths の Include を `workers/scheduler/**` の1つだけにする（既定の `*` を消し、保存されたことを画面で確かめる）
3. 上の「トークン」の条件で GitHub のトークンを発行し、Settings > Variables and Secrets に Secret **`GITHUB_TOKEN`** を足す。発行した日付をチャットに伝える（期限の予定を入れるため）
4. サイトの Worker `mj` の Exclude に `workers/**` があることを確かめる
5. 次の朝（04:20 JST）に、題が `[scheduled] …` の実行が success かを Actions の画面か mj-logs の `actions/status.md` で見る

## Build watch paths の確かめ（2026-10-06）

10/6 11:20 に直した後、cloudflare への push で次のとおりだった（push ごとの check-run は #504 の 2026-10-06 のコメント）。直す前は mj-scheduler の Include に `*` が残っていて、docs だけの push でも毎回ビルドされていた。

- `workers/scheduler/` の下（`src/`・`test/`・`wrangler.jsonc`）と docs を変える push: 「Workers Builds: mj-scheduler」success、「Workers Builds: mj」は付かない
- docs だけの push: どちらも付かない

## 未確認（2026-10-09 の時点）

- Worker の実行と保険の予約実行が重なったときに、concurrency（組 `update-live-channel`）で保険の実行が待たされる動き（2026-10-09 時点で重なった日は無い。10/9 は Worker の実行が 04:05 に終わり、保険は 10:28）。2026-11-01 に保険の予約実行を外したので、確かめない
- 取りこぼした回の埋め合わせ（「動き」の 1.）が本番で初めて動いた朝に、#506 の表の起動の時刻と結論を確かめる（2026-10-14 に入れてから 2026-12-02 まで一度も動いていない）。#504 を 2026-12-02 に閉じたときに #564 へ移した

## 作業ブランチの push でサイトの `mj` のプレビューがビルドされる件（2026-10-12 に原因が分かり、受け入れた）

作業ブランチへの `workers/` だけの push でも、サイトの `mj` のプレビューがビルドされる（「Workers Builds: mj」）。原因は、`mj` の Workers Builds の2つのトリガーのうち、非本番のトリガー（Deploy non-production branches）の Exclude に `workers/**` が無いこと（2026-10-06 に足したのは本番の側だけ）。ダッシュボードの画面からは非本番の除外を直せず、害はプレビューのビルドが1回増えることだけなので受け入れた（2026-10-12、平野さんの決定。記録は `docs/notes/cloudflare.md`「本番反映（デプロイ）の仕組み」の表）

## 動いた記録（2026-10-09 の時点）

- 06:00 の朝の確かめの回は動いている: 10/7 06:00:08 JST に「朝の確かめ: 2026-10-07 予定 1・success 1・それ以外 0・#506 に書かない」（Observability。平野さんの画面の申告値）
- 5分ごとだったときの回のログの時刻は予定から 8〜10 秒後。起動した実行が GitHub で作られた時刻は、10/6 が 04:20:36、10/7 が 04:20:10（API）
- 10/8 は毎分の起動（cron `* * * * *`、#298）になってから最初の朝。sync-dojo-calendar の run #33 が 04:15:21、delete-merged-branches の run #19 が 04:20:21 に作られた（どちらも予定から 21 秒、success。API）。道場部の同期の Worker からの起動はこの回が最初。06:00:21 JST に「朝の確かめ: 2026-10-08 予定 2・success 2・それ以外 0・#506 に書かない」。毎分の回は Message が `* * * * *` で、ログの時刻は毎分 20 秒ごろ（Observability。平野さんの画面の申告値）
- 作業ブランチで手動実行した sync-dojo-calendar が保存した前回の状態（Actions のキャッシュ）は、同じ作業ブランチの後の実行からは見えるが（10/7、run 32 が run 31 の分を復元した）、cloudflare の実行からは見えない（10/8 の run #33 は、作業ブランチの試験より前の cloudflare の run #30 の分を復元した）
- 10/9 は update-live-channel が Worker から起動した最初の朝（段階2の後の回）。作られた時刻（API）は update-live-channel の run #78 が 04:00:40（題 `[scheduled] 「連盟ch」の毎日の取り込み`、success、5分01秒。層1のコミット・シート・カレンダー・ジョブ regenerate まで書き込んだ）、sync-dojo-calendar の run #35 が 04:15:40（success、28秒）、delete-merged-branches の run #21 が 04:20:40（success、37秒）。どれも予定から 40 秒。06:00:40 JST に「朝の確かめ: 2026-10-09 予定 3・success 3・それ以外 0・#506 に書かない」。この朝の毎分の回のログの時刻は毎分 39〜40 秒ごろ（Observability。平野さんの画面の申告値）
- 同じ日の保険の予約実行: update-live-channel の run #79（schedule）が 10:28:00 に作られ（予定 06:43 から 3 時間 45 分の遅れ）、ゲートのログの行は「当日の予約の起動の成功: 78」。出力は `run` だけで、以降のステップとジョブ regenerate・yotei は skipped、success・9秒。ゲートなしの sync-dojo-calendar の run #36（11:04:31、29秒）・delete-merged-branches の run #22（11:35:50、18秒）は今までどおり動いた
