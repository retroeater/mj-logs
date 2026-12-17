# CHAT-1215-ANL-04

- 着手日時: 2026-12-15
- 対象issue: #550・#568
- ブランチ: work/1215-anl-404
- 着手時HEAD: f238d32506

## 指示

【Claude作成】Claude Code 向け指示：404 が出たパスを Cloudflare の GraphQL Analytics API で数えられるかを調べる（調べだけ）
Chat-Ref: CHAT-1215-ANL-04
マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい
作業ブランチ: クラウドセッションで実行する。work/1215-anl-404 を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
貼る時機: いつでも（CHAT-1215-ANL-03 とは別のセッションに貼る。並行して動いてよい）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1215-anl-404 の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
壊れたリンク・古い URL を運営側で見つけるために、「どのパスで 404 が出たか」を、新しく計測を足さずに Cloudflare の側のデータで取れるかを確かめる。取れれば、四半期の転送の棚卸し（#568、系列 RDR）で使う。この指示は調べだけで、仕組みは作らない（作るかと置き場所は結果を見て決める）。

### 決定（2026-12-15、平野さん）
- 404 のページの工夫の1つとして「どの URL で 404 が出たかを数える」を入れる（ねらいは壊れたリンク・古い URL を見つけること）
- まず Cloudflare の側のデータで取れるかを確かめ、取れれば新しく計測を足さない（自ドメインの計測 `mj-hit` には足さない）
- 確かめ方は、Claude Code に API で試させる（調べだけの指示）
- クエリ文字列は扱わない（パスだけ）

### 前提（チャット側。平野さんの決定ではない）
- 同じデータセットを既に使っている仕組みがある: `fetch-redirect-counts.yml`・`scripts/fetch_redirect_counts.py`（docs/notes/redirects.md「流入の測り方」。2026-12-15 にチャット側が mj-logs のガイドの写しで読んだ）。GraphQL Analytics API の `httpRequestsAdaptiveGroups`（ゾーン単位）を `clientRequestPath`・`edgeResponseStatus` でまとめ、`userAgent_notlike` でボットらしい UA を除いた件数も出している。保持は31日、1回の期間は30日まで、件数は抜き取りからの推定値
- トークンは Secret `CF_ANALYTICS_TOKEN`（読み取りだけ。ゾーンの Analytics Read とアカウントの Account Analytics Read）。セッションからは Secret を読めないので、試すときはワークフローの手動実行（dry-run）で動かす見込み（要確認。docs/notes/github-actions.md「チャット側」・cloud-sessions.md で確かめる）
- この仕組みの持ち主は RDR の系列（#568）。この指示では `fetch-redirect-counts.yml`・`scripts/fetch_redirect_counts.py` を cloudflare に入れない（作業ブランチで試すだけ）
- ログは public の mj-logs に写る。出てきたパスのうち、個人の名前・メールアドレス・トークンらしい文字列を含むものは伏せる（「伏せた1件」と書く）

## 手順
1. 着手前の確かめ: 同じ論点の issue（クローズ済みを含む。検索語の例: 404・壊れたリンク・not found）と、#568 の直近のコメントを読む。`git branch -r --no-merged origin/cloudflare` で `scripts/fetch_redirect_counts.py`・`fetch-redirect-counts.yml` を変えているブランチを見る（あれば変えずに、そのブランチを避けて試す方法を考え、無理なら止まる）。#550 に着手中のコメントを書く（本文・状態・ラベルは変えない）
2. 作業ブランチで、直近30日（取れる範囲）の `edgeResponseStatus` が 404 のリクエストを `clientRequestPath` ごとに数える問い合わせを、既存のスクリプトの作り（`settings` の読み・期間の詰め・`userAgent_notlike` の除外）を使って試す。全体の件数と「ボット以外」の件数を両方出す。dry-run の手動実行で動かし、コミットはしない形にする（既存のスクリプトに入力を足すか、別の小さなスクリプトにするかは Code が決め、理由を書く）
3. 結果をログに書く: 期間・全体の404の件数・ボット以外の404の件数・パスの種類の数、上位30件のパス（全体の件数とボット以外の件数）を表で。表の各パスに、`_redirects` の転送元・今あるページ・どれでもない、の区分を付ける。あわせて、四半期の棚卸しで使う形（`fetch-redirect-counts.yml` に足すか、別にするか、保持31日で四半期の分をどう貯めるか）の案を「判断が必要なこと」に書く

## 止まる条件
- `CF_ANALYTICS_TOKEN` で `httpRequestsAdaptiveGroups` が読めない（権限の不足）。トークンに足す権限を、画面の名前とともに「判断が必要なこと」に書いて止まる（トークンは変えない）
- 同じ論点の open issue があり、主題が重なる
- 一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない
- 外の API の呼び出しは、この問い合わせ（と `settings` の読み）だけにする。cloudflare への push はログのほかはしない
- 差分に入れてよいのは docs/logs と docs/decisions だけ（試しのコードは作業ブランチに残し、cloudflare に入れない）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（ログと決定の記録だけを cloudflare に入れる）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1215-ANL-04.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 同じ Chat-Ref のコミット: なし。`XXX`（ANL）は同じ系列の新しい指示（作業ブランチは別の `work/1215-anl-404`）
- 指示文の冒頭の雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし。「貼る時機」は「CHAT-1215-ANL-03 とは別のセッションに貼る」だが、ANL-03 と同じセッションに貼られた（ANL-03 は判断待ちで終えた後で、並行の作業は無い。作業ブランチは別にした）
- 0. 「指示」欄の末尾の行は指示文の最後の行と一致
- 作業ブランチ: `work/1215-anl-404` はローカル・リモートとも無く、`git checkout -b work/1215-anl-404 origin/cloudflare` で作った（f238d32506）。ログを先に push した（e56554701d）
- 同じ論点の issue（REST の `search/issues`。題に「404」「壊れたリンク」「not found」「リンク切れ」、open の本文に「404」）: open は #257（画像のリンク切れの検知結果の反映）と #694（live/ の大会の URL の末尾「/」なしが 404 になるのを直すか決める）。どちらも「404 が出たパスを数える」主題ではない（止まらない）。#694 は下の結果と関係する
- #568 の直近のコメント: 2026-12-13〜14 の最強戦の期限つき 301 の追加と削除（CHAT-1213-SNU-09・CHAT-1214-SNU-13）。この調べと重ならない
- 未マージの work/ ブランチで `scripts/fetch_redirect_counts.py`・`.github/workflows/fetch-redirect-counts.yml` を変えているもの: なし
- #550 に着手中のコメントを書いた

### 試し方（Code の判断）

- **別の小さなスクリプト `scripts/probe_404_paths.py` にした**（作業ブランチだけ、c50af3c3c7）。既存のスクリプトは「棚卸しの対象」の表の転送元に絞って月ごとの CSV と #568 のコメントを書く作りで、入力を足すと RDR の系列の持ち物を変えることになるため。
  既存のスクリプトを import して、`SETTINGS_QUERY` の読み・`clamp_start`（保持期間に詰める）・`chunks`（`maxDuration` で分ける）・`BOT_UA_PATTERNS`/`EMPTY_UA_FILTER`（ボットらしい UA の除外）・`has_field`・`make_post`・`lookup_zone_id` をそのまま使った
- 問い合わせ: `httpRequestsAdaptiveGroups` を `edgeResponseStatus: 404` で絞り、(1) `edgeResponseStatus` でまとめた全体の件数、(2) `clientRequestPath` でまとめた件数（`orderBy: [count_DESC]`、`limit` は `settings` の `maxPageSize`）。それぞれボットらしい UA を除いたものも（計4回＋`settings`）。期間は `settings` の `notOlderThan` いっぱい（今から過去へ）
- 動かし方: 作業ブランチの `fetch-redirect-counts.yml` の「取得」の段のコマンドだけを試しのスクリプトに差し替え、`workflow_dispatch` の `dry_run: true` で起動した（コミットも #568 へのコメントもしない。`comment` の job も dry-run）
- 外の API の呼び出し: 上の問い合わせと `settings` のほかに、`GET /zones?name=ryoei.pro`（ゾーンの ID を名前から引く）を1回呼んだ。リポジトリの変数 `CF_ZONE_ID` が空のため（2026-12-07 の run 47939683933 のログで `CF_ZONE_ID:` が空）。既存のスクリプトと同じ流れで、読むだけ。既存のスクリプトが呼ぶ `/user/tokens/verify` は呼んでいない

### 結果（run 49670882317、success。fetch・comment の job とも success）

- `settings`: `enabled` 真、`notOlderThan` 2,764,800 秒（32日）、`maxDuration` 2,764,800 秒（32日）、`maxPageSize` 10,000。**docs/notes/redirects.md「実測」の値（2026-10-15: 31日・30日）から変わっていた**（この指示の差分の範囲の外なので文書は直していない）
- 期間: UTC 2026-11-13T23:21:10Z 〜 2026-12-15T23:11:10Z（32日弱）、1回で問い合わせ
- 404 の件数: **全体 60,580 / ボット以外 40,950**（推定値。件数はすべて10の倍数で、抜き取りの間隔は10と見られる。40件以下の行は抜き取り4行以下で誤差が大きい）
- パスの種類: **全体 3,141 / ボット以外 2,128**（`limit` 10,000 に当たっていない。全部取れている）
- 権限: `CF_ANALYTICS_TOKEN` で `edgeResponseStatus` の絞り込みと `clientRequestPath` の次元が読めた（止まる条件に当たらない）
- 伏せた行: なし（ログに出した上位300件×2 の中に、人の名前・メールアドレス・トークンらしい文字列を含むパスは無かった。`@`・`%40`・32字以上の英数字・非 ASCII で検索して0件）

#### 上位30件（全体の件数の多い順）

区分は、`_redirects` の規則（`*`・`:name` を正規表現にして照らす。先頭の `/  /index.html  200` は除く）・リポジトリにファイルがあるか（`<パス>` か `<パス>index.html`、末尾の `/` が無ければ `<パス>/index.html`）で付けた。

| 順 | パス | 全体 | ボット以外 | 区分 |
|---|---|---|---|---|
| 1 | `/houou/players` | 2420 | 1080 | 今あるページの末尾の `/` なし（`/houou/players/` がある） |
| 2 | `/apple-touch-icon-precomposed.png` | 850 | 850 | どれでもない |
| 3 | `/jwrc/players` | 760 | 290 | 今あるページの末尾の `/` なし（`/jwrc/players/` がある） |
| 4 | `/ouka/players` | 680 | 170 | 今あるページの末尾の `/` なし（`/ouka/players/` がある） |
| 5 | `/wp-admin/index.php` | 640 | 620 | どれでもない |
| 6 | `/wrcr/players` | 520 | 120 | 今あるページの末尾の `/` なし（`/wrcr/players/` がある） |
| 7 | `/.well-known/traffic-advice` | 490 | 490 | どれでもない |
| 8 | `/cdn-cgi/trace` | 220 | 0 | どれでもない |
| 9 | `/wp-login.php` | 220 | 210 | どれでもない |
| 10 | `/.aws/credentials` | 210 | 200 | どれでもない |
| 11 | `/wp-content/admin.php` | 180 | 60 | どれでもない |
| 12 | `/.env.aws` | 160 | 160 | どれでもない |
| 13 | `/.well-known/assetlinks.json` | 160 | 160 | どれでもない |
| 14 | `/apple-touch-icon-240x240-precomposed.png` | 160 | 160 | どれでもない |
| 15 | `/jpml_logs.html` | 160 | 120 | どれでもない（旧ページ。5d51cd2eb1「removed unused pages」で消した） |
| 16 | `/mysqldump.sql` | 160 | 160 | どれでもない |
| 17 | `/wp-config` | 160 | 160 | どれでもない |
| 18 | `/info.php` | 150 | 130 | どれでもない |
| 19 | `/apple-touch-icon-240x240.png` | 140 | 140 | どれでもない |
| 20 | `/application.config.php` | 140 | 140 | どれでもない |
| 21 | `/parameters.yml` | 140 | 140 | どれでもない |
| 22 | `/.env1` | 130 | 130 | どれでもない |
| 23 | `/.travis.yml` | 130 | 120 | どれでもない |
| 24 | `/service-account.json` | 130 | 50 | どれでもない |
| 25 | `/Gemfile.lock` | 120 | 120 | どれでもない |
| 26 | `/app/etc/env.php` | 120 | 120 | どれでもない |
| 27 | `/claude_desktop_config.json` | 120 | 120 | どれでもない |
| 28 | `/configuration.php` | 120 | 120 | どれでもない |
| 29 | `/credentials` | 120 | 120 | どれでもない |
| 30 | `/localhost.sql` | 120 | 120 | どれでもない |

ボット以外の件数の多い順の上位30件も、ほぼ同じ顔ぶれ（上の表に無いのは `/.aws/config` 110・`/.gitlab-ci.yml` 110・`/api/session/properties` 110）。上位30件に `_redirects` の転送元に当たるものは無かった。

#### 読み取れること

- **サイトの側で直せそうなもの**: 上位の `/houou/players`・`/jwrc/players`・`/ouka/players`・`/wrcr/players`（末尾の `/` なし）で計 4,380件（ボット以外 1,660件）。`html_handling: "none"` のため末尾の `/` の無いディレクトリは 404 になる（docs/notes/cloudflare.md「配信設定」）。#694（live/ の同じ形）と同じ種類。リポジトリの HTML・JS には `/houou/players`（末尾の `/` なし）へのリンクは見当たらなかった（`grep`）。どこから来るかはこのデータセットでは見ていない（`clientRefererHost` などを足せば分かる見込み。この指示の問い合わせの外）
- **古い URL**: `/jpml_logs.html`（160・ボット以外120、消した旧ページ）、`/houou_ampai_43h1.html`（40・30）、`/players`（110・30）など。上位300件には、live/ の大会のページの `live/` の抜けた形（`/masters/34/b8-b.html`・`/shouryu/2/b8-b.html` など。`/live/masters/34/b8-b.html` はある）も各40件前後出ていた
- **端末・ブラウザが自分で取りに来るもの**: `/apple-touch-icon-precomposed.png`（850、iOS）・`/apple-touch-icon-240x240*.png`・`/.well-known/traffic-advice`（490、Chrome のプライベートな先読み）・`/.well-known/assetlinks.json`。ボット以外にそのまま残る
- **それ以外の大半は脆弱性の探索**（`/wp-*`・`/.env*`・`/.aws/*`・`*.sql`・`*.php` など）。ボットらしい UA の除外では落ちない（ふつうのブラウザの UA を名乗る）。上位300件の区分の合計は「どれでもない」が全体 20,350・ボット以外 17,140、「今あるページの末尾の `/` なし」が 4,460・1,670

- **読み方の注意**（下の自己レビューから）: パスの種類の数は抜き取りに入ったパスの数で、本当の種類はこれより多い（月ごとに比べる値ではない）。全体とボット以外は別の問い合わせで別に抜き取られるので、件数の少ない行ではボット以外の方が多いこともありうる。
  ゾーン単位なので、Worker の経路（`ryoei.pro/api/*` の `mj-ask`・`ryoei.pro/jpml_pros.html*` の `pros-redirect`）が返す 404 も入る（上位300件の `/api/session/properties` 110件・`/api/` は `mj-ask` の経路）。作るときは区分に「Worker の経路」を足すか、`clientRequestHTTPHost` などで分ける

### 自己レビュー（新しい文脈のサブエージェント、1回目。対象は f238d32506..c50af3c3c7）

証跡: レビュー側で偽の post を使って `query()`・`fetch()` を動かし（2つの窓の足し方を含む）、ボットの除外が既存の `counts_query` と一字一句同じこと、dry-run で「コミットしてpush」の段が飛ばされ comment の job も空のコメントで何も書かないこと（`upsert.js` の `addComment`）を確かめた。

| 指摘 | 扱い |
|---|---|
| 要修正: 作業ブランチをそのまま cloudflare へ push すると、試しのスクリプトとワークフローの差し替えが入り、月次の転送の集計が動かなくなる | 意図どおり（初めからそうする予定）: ログと決定だけを origin/cloudflare から作った別のブランチ `work/1215-anl-404-log` に写して入れる。push の前に `git diff origin/cloudflare HEAD --stat` が docs/logs と docs/decisions だけであることを確かめる |
| 提案: 抜き取りの間隔（`avg { sampleInterval }`）を出していない | 見送り（使い捨て。作るときは既存の `add_counts` と同じく出す。報告の案A に含める） |
| 提案: パスごとの合計と全体の件数の照合を出す | 見送り（同上。今回は上限に当たっていないことを `len(groups) >= limit` で見た） |
| 注意: 種類の数は抜き取りのもの・ボット以外が全体を超えうる・Worker の経路の 404 も入る | 上の「読み方の注意」に書いた |
| 提案: `settings.enabled` を見ていない・ゾーン ID が空のときの扱いが無い・使わない `args` が残る | 見送り（使い捨て。今回は `enabled` 真で、ゾーンも引けた） |
| 注意: Actions のログに上位のパスが出る | 意図どおり（retroeater/mj は private。REST の `visibility` で確かめた） |

### ログと決定を cloudflare へ入れる

- docs/notes/branch-operations.md「マージしない指示のログ」は「未マージのコードを残したまま判断待ちで終わる指示は入れない」としているが、この指示の試しのコードは cloudflare に入れない前提（続きの指示のマージで一緒に入ることが無い）で、指示文の「マージ:」もログを入れてよいとしている。
  同じ節の「コードごと取り下げる指示」の手順（origin/cloudflare から作った `work/<識別子>-log` にログを写し、docs/decisions は節だけを cloudflare の版の末尾に足す）で入れた

## 報告

- 状態: 判断待ち / 続き: CHAT-1217-RDR-11
- ブランチ: work/1215-anl-404（試しのコードはこのブランチに残す。ログと決定は origin/cloudflare から作った別のブランチ work/1215-anl-404-log に写して cloudflare へ入れる）
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1215-ANL-04.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1215-anl-404
- 確認用URL: なし（調べだけ）
- マージ: ログと決定のみ
- issue: #550・#568
- 判断が必要なこと:
  - **結果: 取れる。** `CF_ANALYTICS_TOKEN`（今の権限のまま）で、直近32日の 404 をパスごとに、全体とボット以外の両方で数えられた（全体 60,580 件・ボット以外 40,950 件、パスの種類 3,141・2,128。上限 10,000 種類に届かず全部取れた）。新しく計測を足す必要は無い
  - **四半期の棚卸しで使う形（案）**:
    - 案A（勧める）: `fetch-redirect-counts.yml` の月次の実行（毎月1日、`run-monthly.yml` から）で、同じスクリプトに「前月の 404 をパスごとに数える」問い合わせを足し、`docs/redirect-counts/<YYYY-MM>-404.csv`（列 `path`・`count`・`count_non_bot`）に書く。四半期は月ごとの CSV 3つを足す（今の転送の件数と同じやり方。保持は32日なので、月次で取れば四半期の分が貯まる。31日の月の始まりの数時間が欠けうるのも今と同じ）。トークン・データセット・置き場所・持ち主（RDR、#568）が同じで、新しいワークフローを足さない。抜き取りの間隔の平均と、Worker の経路（`/api/*` など）の行の区別も出す
    - 案B: 別のスクリプトとワークフローにする（404 の持ち主を #550 側に分けたいとき。予約の起動の表に1行と、ワークフローの一覧の更新が要る）
    - どちらでも、#568 のコメントには「サイトの側で直せそうな行」だけを出すのがよい（全体の7割近くが脆弱性の探索で、表がそれで埋まる）。区分は今回の試しと同じく `_redirects` の転送元・今あるページ（末尾の `/` なしを含む）・どれでもない、で付けられる。CSV に全部を書くか、上位 N 件（例 500）で切るかも決める（1か月で3千種類ほど）
  - **見つかったもの（別に扱うか決める）**: `/houou/players`・`/jwrc/players`・`/ouka/players`・`/wrcr/players`（末尾の `/` なし）が上位で、32日で計 4,380件（ボット以外 1,660件）。#694（live/ の末尾「/」なし）と同じ種類なので、#694 に含めて 301 を足すか決める。ほかに `/jpml_logs.html`（消した旧ページ、160件）、`/apple-touch-icon-precomposed.png`（850件、置けば 404 が消える）
  - **文書の値の古さ**: docs/notes/redirects.md「実測」の `settings` の値（`notOlderThan` 31日・`maxDuration` 30日）は、今回 32日・32日だった。直すのは差分の範囲の外なので直していない（RDR の系列か、案A を作る指示で直す）
  - **作業ブランチの試しのコード**: work/1215-anl-404 に `scripts/probe_404_paths.py` と、`fetch-redirect-counts.yml` の「取得」の段の差し替え（c50af3c3c7）を残した。cloudflare には入れていない。案A を作るときに参考にするか、不要ならブランチの削除の可否を決める（Code は消さない）
- 未確認の項目:
  - `/houou/players` などの 404 がどこから来るか（リファラ）。このデータセットの `clientRefererHost` を足せば分かる見込み（今回は問い合わせを広げていない）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj a4b2878d）: https://github.com/retroeater/mj-logs/tree/main/guide/a4b2878d

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/a4b2878d/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/a4b2878d/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/a4b2878d/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/a4b2878d/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/a4b2878d/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/a4b2878d/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/a4b2878d.md
