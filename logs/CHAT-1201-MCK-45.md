# CHAT-1201-MCK-45

- 着手日時: 2026-12-01
- 対象issue: #653・#304
- ブランチ: work/1201-mck-wa
- 着手時HEAD: 77c0504c6

## 指示

【Claude作成】Claude Code 向け指示：#653 週次の運行で Web Analytics の直近7日の訪問数を読み、0件なら #304 にコメントする Chat-Ref: CHAT-1201-MCK-45 マージ: 承認済み（チャットで）。ただし下の「止まる条件」の①〜④をすべて満たしたときだけ（1つでも外れたらマージせず止まる） 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1201-mck-wa の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1201-mck-wa を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1201-mck-wa origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる。 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
#653 を作る。2026-10-19〜11-01 のように Web Analytics の計測が止まったことに、月次の回より前に気づけるようにする。週次の運行（run-weekly）で直近7日の訪問数を読み、0件なら #304 にコメントする。
決定（2026-12-01、平野さん）

* #653 は作る。閾値は「直近7日（1週間）の訪問が0件」
* 通知は #304 へのコメント
* マージは、止まる条件の①〜④をすべて満たしたら Code が行ってよい

前提（チャット側。平野さんの決定ではない）

* #653 は Open。本文の「案」: run-weekly で Secret `CF_ANALYTICS_TOKEN` を使い、GraphQL Analytics API の Web Analytics（RUM）のデータセットから直近7日の visits を取る。データセット名・トークンの権限で読めるかは実装の指示で調べる（#653 の本文。2026-12-01 にチャット側が REST で読んだ）
* `CF_ANALYTICS_TOKEN` は「Analytics Read」。ゾーン ryoei.pro だけのトークンかアカウントのトークンかは記録が分かれている（docs/notes/redirects.md「トークン」はゾーンだけ、docs/notes/cloudflare.md の API トークンの表は Account API Token とみる。要確認）。RUM のデータセット（例: `rumPageloadEventsAdaptiveGroups`。要確認）は `viewer.accounts(filter: {accountTag: …})` の下にあり、アカウントの ID と、アカウントの Analytics を読む権限が要る見込み（要確認）
* 既存の形: `scripts/fetch_redirect_counts.py`（同じトークンで GraphQL を呼ぶ。`GRAPHQL_URL`・`make_post`・`graphql_rows`、ゾーン ID は環境変数 `CF_ZONE_ID`）と、run-monthly の `redirects` の Secret の渡し方（docs/notes/github-actions.md「権限と Secret の渡し方」）。同じ形で書ける部分は共通にせず写してよいか、共通化するかは CLAUDE.md「コード規約」に従う
* 週次の運行 `run-weekly.yml` は `logs`（cleanup-logs）→ `youtube`（fetch-youtube）。手動実行（`scheduled` なし）は書かない道筋だけ。呼ぶ側は Worker の起動の表（`workers/scheduler/schedule.json`）の月曜 03:00 JST の1行と `workflow_dispatch`（`git grep -n 'run-weekly'` で洗って前提をログに書く）
* 置き方の案: 新しいワークフローのファイルは作らず、`run-weekly.yml` に job を1つ足す（新しいファイルは作業ブランチで手動実行できず、止まる条件④の範囲も外れるため）。手動実行（`scheduled` なし）では訪問数を実行サマリに出すだけでコメントしない。予約の起動（`scheduled`）でだけ、0件のとき #304 にコメントする。`logs`・`youtube` とは独立に動く（片方の失敗で止めない）
* コメントの文案: 「Web Analytics の直近7日（<開始>〜<終了> UTC）の訪問が0件。計測が止まっている可能性がある（#653。2026-10-19〜11-01 は CSP の connect-src が送信を止めた）。docs/notes/cloudflare.md の CSP・Web Analytics の節を見て、実際のブラウザで送信を確かめる」。末尾に run の URL
* API の失敗（権限・時間切れ）は job を失敗にする（朝の確かめ〈#506〉で気づける）。0件と失敗を混ぜない

手順

1. #653・#304 の state を確かめ、#653 に着手中のコメントを残す。`git branch -r --no-merged origin/cloudflare` の各ブランチが `.github/workflows/run-weekly.yml` の同じ job・同じ行を変えていないか、取り込みで衝突しないかを確かめる。トークンで RUM のデータセットが読めるか・アカウントの ID をどこから取るか（リポジトリの変数・トークンの API・ゾーン ID から引けるか）を、コードを書く前に作業ブランチの手動実行（下の 2 の形の最小の job か、既存の手段）で確かめる。読めない・アカウントの ID が要るのにリポジトリに無いなら、ここで止まって報告する（平野さんの手作業〈トークンの権限・変数の追加〉が要るため。ID の値はログに書かない）
2. スクリプト（`scripts/` の新しい1本）とテスト（`scripts/tests/`。0件・1件以上・API の失敗・`scheduled` の有無で、コメントするかを検査する。HTTP は模擬）を書き、`run-weekly.yml` に job を足す。docs/notes/github-actions.md「run-weekly.yml・run-monthly.yml」と「権限と Secret の渡し方」の表を直し、#304 の本文 (2) に「計測の停止は週次で検知する（#653）」の1行を足す
3. 確かめ: `python3 -m unittest discover -s scripts/tests` が通る。作業ブランチで `gh workflow run run-weekly.yml --ref work/1201-mck-wa`（`scheduled` なし）を手動実行し、足した job が直近7日の訪問数（0より大きい）を実行サマリに出し、#304 にコメントしないことを確かめる。0件のときの通知はテストの模擬で確かめ、本番の #304 には書かない。CLAUDE.md「判断・作業の原則」のとおり差分を新しい文脈のサブエージェントにレビューさせる。①〜④をすべて満たしたらマージし、#653 に結果をコメントする（#653 は閉じない。12/7 の予約の起動の結果を見てから閉じる）

止まる条件

* マージの条件（すべて満たしたときだけマージする）:
   * ① `python3 -m unittest discover -s scripts/tests` が通る（今回の変更と無関係な失敗は、原因をログに書いたうえで止まらない）
   * ② 作業ブランチの run-weekly の手動実行で、足した job が success になり、直近7日の訪問数（0より大きい）を出し、#304 にコメントしていない（`logs` の dry-run が今回の変更と無関係に落ちたときは、原因をログに書いたうえで止まらない。外の API の一時的な失敗は、足した job だけを1回再実行して success なら止まらない）
   * ③ 0件のときに #304 へコメントする道筋と、API の失敗で job が失敗する道筋を、テストの模擬で確かめた（本番の issue には書いていない）
   * ④ 変えたファイルが、新しいスクリプト・そのテスト・`.github/workflows/run-weekly.yml`・docs/notes/github-actions.md・docs/decisions/・docs/logs/ だけ（#304 の本文の1行は issue の変更でファイルではない）
* #653・#304 が Open でない、または他セッションの着手中コメントがあり、その作業が同じ論点を扱っている
* トークンで RUM が読めない、またはアカウントの ID が要るのにリポジトリに無い（手順1のとおり止まる）
* 未マージの work/ ブランチが run-weekly.yml の同じ job・同じ行を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く）
* 取り込みで docs/decisions/・docs/logs/ の末尾への追記どうしが衝突したら両方を残して解き、解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1201-MCK-45.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 0: 「指示」欄の末尾が指示文の最後の行（「不明な点があれば、…この行が指示文の最後の行です。」）と一致することを確かめた
- 同じ Chat-Ref のコミット: `git log origin/cloudflare --grep=CHAT-1201-MCK-45` は0件。`XXX` の重複は対象外（MCK 系列の続き）。0章ゲート: 新しいスクリプト・テスト・`run-weekly.yml` を触る予定。未マージの work/ ブランチで `run-weekly.yml` を変えているものは無い（`git branch -r --no-merged origin/cloudflare` の各ブランチで `git diff origin/cloudflare...<branch> -- .github/workflows/run-weekly.yml` が空）。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）の欠けなし
- #653・#304 は Open。12-01 以降のコメントは MCK-43・MCK-44 と、#304 の Bing の伝言（SEO）だけで、同じ論点の着手中は無い
- #653 の着手中のコメント: https://github.com/retroeater/mj/issues/653#issuecomment-7297756748
- 作業ブランチ: work/1201-mck-wa はローカル・リモートとも無く、`git checkout -b work/1201-mck-wa origin/cloudflare` で作った
- `run-weekly` を呼ぶもの（`git grep -n 'run-weekly'`）: `workers/scheduler/schedule.json` の1行（`"workflow": "run-weekly.yml"`、月曜 03:00 JST）と、`run-weekly.yml` 自身の `workflow_dispatch`。ほかはコメント・docs の記述だけ
- アカウントの ID はリポジトリのどこにも書かれていない（`git grep` で `ACCOUNT_ID`・`accountTag` は0件）。`check_build_failure.py` は check-run の details_url から取る形。リポジトリの変数の一覧はセッションのプロキシが拒む（403）

### 1. トークンで RUM が読めるかの確かめ（コードを書く前）

`run-weekly.yml` に一時の job `probe` と一時のスクリプト `scripts/probe_web_analytics.py` を足して作業ブランチで手動実行した（ID の値は出さず、通ったかだけ出す形）。3回実行し、確かめた後に両方を消した（コミット「chore: remove temporary Web Analytics probe」。作業ブランチの差分はログだけに戻った）。

| run | 結果 |
|---|---|
| 46555249149 | `logs / cleanup`（dry-run）は success。probe はスクリプトの不具合（`CF_ZONE_ID` が空で `/zones/` が一覧を返した）で失敗 |
| 46555399607 | `GET /accounts`: 成功・1件（アカウントの ID はトークンから引ける）。check-run（cloudflare の HEAD の「Workers Builds: mj」）からの ID: なし（HEAD に Builds の check-run が無かったため）。**`viewer.accounts(filter: {accountTag})` の `rumPageloadEventsAdaptiveGroups`: 失敗 `not authorized for that account`（code `authz`）** |
| 46555544364 | `zones?name=ryoei.pro`: 成功（ゾーンの ID は引ける）。**ゾーンの下（`viewer.zones`）には `rumPageloadEventsAdaptiveGroups` が無い（`unknown field`）** |

- 結論: **`CF_ANALYTICS_TOKEN` では Web Analytics（RUM）のデータセットを読めない。** アカウントの ID はトークン（`GET /accounts`）から引けるが、アカウントの Analytics を読む権限が無い。ゾーンの Analytics Read だけのトークンとみられる（docs/notes/redirects.md「トークン」の「ゾーン ryoei.pro だけ」と合う。docs/notes/cloudflare.md の API トークンの表の「Account API Token」は、作り方〈アカウントのトークン〉と権限の範囲〈ゾーン〉が別ということと矛盾しない。未確認）
- 止まる条件「トークンで RUM が読めない」に当たったので、ここで止まった（スクリプト・テスト・job・docs/notes の直し・#304 の本文の1行は作っていない。マージしない）
- 気づいたこと: `run-weekly.yml` の job では `vars.CF_ZONE_ID` が空だった（`fetch_redirect_counts.py` は名前から引くので困っていない）。リポジトリの変数 `CF_ZONE_ID` は無いとみられる（docs/notes/redirects.md・`fetch-redirect-counts.yml` のコメントは「変数 CF_ZONE_ID」と書いている。未確認）

### 2. 平野さんの手作業の案（判断は平野さん）

- (a) `CF_ANALYTICS_TOKEN` の元のトークン（Account API tokens の `mj Actions 転送件数の集計（読み取り専用）` とみられる）の権限に「Account Analytics Read」（アカウント ryoei のアカウント）を足す。転送の件数（ゾーンの `httpRequestsAdaptiveGroups`）は今のまま読める見込み
- (b) Web Analytics だけを読む新しいトークン（Account Analytics Read）を作り、別の Secret（例: `CF_RUM_TOKEN`）に入れる。権限を分けられるが Secret が1つ増える
- どちらでも、アカウントの ID はトークン（`GET /accounts`）から引けるので、リポジトリの変数は要らない
- 権限を足した後は、この指示を同じ形でやり直せる（手順1の確かめから）

## 報告

- 状態: 中断（止まる条件「トークンで RUM が読めない」に当たった） / 続き: CHAT-1201-MCK-47
- ブランチ: work/1201-mck-wa
- ログ: https://github.com/retroeater/mj/blob/work/1201-mck-wa/docs/logs/CHAT-1201-MCK-45.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1201-mck-wa
- 確認用URL: なし
- マージ: 未（止まる条件に当たったためマージしない。作業ブランチの差分はログだけ）
- issue: #653（着手中と中断のコメント。本文・状態は変えていない）。#304 は変えていない
- 判断が必要なこと:
  - `CF_ANALYTICS_TOKEN` では Web Analytics（RUM）を読めない（`not authorized for that account`）。(a) 今のトークンに Account Analytics Read を足すか、(b) Web Analytics だけを読む新しいトークンを別の Secret に入れるか（平野さんの手作業。経過の「2. 平野さんの手作業の案」）。権限を足した後に、この指示をやり直すか
- 未確認の項目:
  - リポジトリの変数 `CF_ZONE_ID` が無いか（run-weekly の job で空だった。転送の件数は名前から引くので困っていない）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 267606c8）: https://github.com/retroeater/mj-logs/tree/main/guide/267606c8

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/267606c8/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/267606c8/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/267606c8/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/267606c8/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/267606c8/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/267606c8/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/77c0504c.md
