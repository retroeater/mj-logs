# CHAT-1221-BTS-01

- 着手日時: 2026-12-21
- 対象issue: #91
- ブランチ: work/1221-bts
- 着手時HEAD: df44186e

## 指示

【Claude作成】Claude Code 向け指示：2026-12-17 の自動化された通信の急増の出どころを Cloudflare の GraphQL Analytics API で調べる（調べだけ）
Chat-Ref: CHAT-1221-BTS-01
マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1221-bts の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1221-bts を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
Cloudflare から「Unexpected increase in bot traffic for ryoei.pro」のメール（2026-12-19 着）が届いた。2026-12-17 に自動化された通信の割合が 65.0% になり、平常（直近30日）の 42.0% から 55.0% 増えたという内容。設定を変えるかどうかを決める材料にするため、12/17 の増加の出どころ（UA・ASN・パス・応答のコード）を Cloudflare の側のデータで確かめる。この指示は調べだけで、設定・コード・ワークフローは変えない。
決定（2026-12-21、平野さん）

* 12/17 の急増の中身を、Claude Code に GraphQL Analytics API で確かめさせる（調べだけ）

前提（チャット側。平野さんの決定ではない）

* 前例: 2026-10-11 に同じ種類のメールが届いたときは、設定を変えないと決めた（Super Bot Fight Mode は #91 で却下したまま。docs/decisions/cloudflare.md「2026-10-12（CHAT-1012-BOT-01）」の節。docs/notes/cloudflare.md の見送った技術の表の Super Bot Fight Mode の行）。この指示の結果を見て、同じ判断でよいかを平野さんに伺う
* 問い合わせの作りは、既存の `scripts/fetch_redirect_counts.py`（GraphQL の `httpRequestsAdaptiveGroups`、ゾーン単位、`settings` の読み、期間の詰め、`userAgent_notlike` によるボットらしい UA の除外）と CHAT-1215-ANL-04 の試し方に倣う見込み。トークンは Secret `CF_ANALYTICS_TOKEN`（読み取りだけ）。セッションからは Secret を読めないため、作業ブランチの dry-run の手動実行で動かす見込み（要確認。docs/notes/github-actions.md「チャット側」・docs/notes/cloud-sessions.md で確かめる）
* Pro プランでは bot score・Bot Analytics は使えない（docs/notes/redirects.md「流入の測り方」）。使える次元（`userAgent`・`clientASNDescription`・`clientCountryName`・`clientRequestPath`・`edgeResponseStatus`・`botManagementDecision`・`verifiedBotCategory`・`requestSource` など）のどれが `availableFields` に出るかは要確認
* メールの日付が UTC か JST かは書かれていない。比べる日は UTC の日で区切る
* 12/17 の mj-logs のログを見た範囲（チャット側）では、自分たちの作業でサイトを大量に取った痕跡は見当たらなかった。ただし CI・Claude Code の取得（UA に `mj-internal` を含むもの）は区分して数える
* ログは public の mj-logs に写る。出てきたパス・UA のうち、個人の名前・メールアドレス・トークンらしい文字列を含むものは伏せる（「伏せた1件」と書く）。IP アドレスは書かない（ASN と国までにする）

手順

1. 着手前の確かめ: 同じ論点の issue（クローズ済みを含む。検索語の例: bot・ボット・Super Bot Fight Mode・automated）を検索し、#91 の本文と直近のコメントを読む。`git branch -r --no-merged origin/cloudflare` で `scripts/fetch_redirect_counts.py`・`fetch-redirect-counts.yml` を変えているブランチを見る（あれば変えずに避けて試す）。#91 に着手中のコメントを書く（本文・状態・ラベルは変えない。クローズのまま）
2. 作業ブランチで、2026-12-10〜2026-12-20（UTC の日ごと）のリクエストを問い合わせる。日ごとの全体の件数と「ボットらしい UA を除いた件数」に加え、12/17 と、比べる日（12/10〜12/16 と 12/18〜12/20 の平均）について、次の上位20件を件数つきで出す: UA・ASN（名前）・国・パス・`edgeResponseStatus`。`mj-internal` を含む UA は別の行に分ける。403・429 の件数と、その主な送信元（ASN）も出す。Security Events の Rate limiting rules の当たりを同じ API で取れれば、12/17 の件数も出す（取れなければ「取れない」と書く）
3. 結果をログに書く（表は全件。「略」にしない）。そのうえで、12/17 の増加の主な出どころ（何が何件増えたか）、実害の兆し（Workers の要求の急増・429/403 の急増・特定のパスへの集中）の有無を「## 報告」にまとめ、10月の判断（設定を変えない）を見直す材料があるかを「判断が必要なこと」に書く。最後に、ログの「## 報告」の要約の段落を引用して #91 にコメントする（本文・状態・ラベルは変えない）

止まる条件

* `CF_ANALYTICS_TOKEN` で `httpRequestsAdaptiveGroups` が読めない（権限の不足）。足す権限を画面の名前とともに「判断が必要なこと」に書いて止まる（トークンは変えない）
* 同じ論点の open issue があり、主題が重なる
* 一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない
* 外の API の呼び出しは、この問い合わせ（と `settings` の読み・issue のコメント）だけにする。Cloudflare の設定は変えない
* 差分に入れてよいのは docs/logs だけ（試しのコードは作業ブランチに残し、cloudflare に入れない）
* （未マージの work/ ブランチとの重なり）未マージの work/ ブランチが `scripts/fetch_redirect_counts.py`・`fetch-redirect-counts.yml` の同じ行・関数を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり（ログだけを cloudflare に入れる）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1221-BTS-01.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 0. 「指示」欄の末尾の行は、指示文の最後の行（「不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。」）と一致
- 同じ Chat-Ref のコミット: なし。`BTS` の重複（`git log --all -E --grep 'CHAT-[0-9]{4}-BTS-'`・`docs/logs/CHAT-*-BTS-*.md` の追加の履歴）: なし（`git fetch --unshallow` の後に確かめた）
- 指示文の冒頭の雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし
- 作業ブランチ: `work/1221-bts` はローカル・リモートとも無く、`git checkout -b work/1221-bts origin/cloudflare` で作った（着手時の HEAD df44186e）。ログを先に push した（6f3b5445b6）
- 指示文の issue の state: #91 は closed。この指示は記録だけ（cloudflare に入れるのは docs/logs と docs/decisions、#91 へのコメント）なので、docs/notes/branch-operations.md「指示文の issue の state」の例外で進めた。試しのコードとワークフローの差し替えは作業ブランチだけに置き、cloudflare に入れない
- 0章ゲート: 実装を含まない調べなので対象外と読んだ（試しのコードは cloudflare に入れない）。未マージの work/ ブランチ（11本）で `scripts/fetch_redirect_counts.py`・`.github/workflows/fetch-redirect-counts.yml` を変えているもの: なし（`git diff --stat origin/cloudflare...<branch> -- <2ファイル>`）
- 同じ論点の issue（REST の `search/issues`、`is:issue` に「bot」「ボット」「Super Bot Fight Mode」「automated」「bot traffic」）: open は #554（AI クローラーへの 403 の原因）・#550（アクセス解析の導入の検討）・#555（月次チェックの取得の自動化）・#304（月次チェック）など。どれも「12/17 の急増の出どころ」とは主題が別（止まらない）。#554 は下の 403 の表と関係する
- #91 の本文と直近のコメント（2026-10-12 の再確認: 却下のまま。再検討する条件は「Business プランへの移行」「スクレイピングによる実害〈帯域・Workers 課金・データ転載〉」）を読んだ。#91 に着手中のコメントを書いた（https://github.com/retroeater/mj/issues/91#issuecomment-7906302600 ）

### 試し方（Code の判断）

- CHAT-1215-ANL-04 に倣い、作業ブランチに使い捨てのスクリプト `scripts/probe_bot_traffic.py` を置き（既存の `fetch_redirect_counts.py` の `SETTINGS_QUERY`・`graphql_rows`・`BOT_UA_PATTERNS`/`EMPTY_UA_FILTER`・`worker_routes`・`has_field`・`make_post` を import）、`fetch-redirect-counts.yml` の「取得」の段のコマンドだけを差し替えて、`workflow_dispatch` の `dry_run: true` で起動した（コミットも #568・#304 へのコメントもしない。comment の job も dry-run）
- 問い合わせ（`httpRequestsAdaptiveGroups`、ゾーン単位、UTC の日で区切る）:
  - 日ごと（`date`）: 全体・ボットらしい UA を除く（既存の `userAgent_notlike` の条件と空の UA の除外）・`mj-internal` を含む UA・Worker の経路（各 Worker の `wrangler.jsonc` のルート `/api/*`・`/hit`・`/jpml_pros.html*`）・403/429
  - 時間ごと（`datetimeHour`、12/16〜12/18）
  - 12/17（1日）と比べる日（12/10〜16 と 12/18〜20 の10日。1日あたりの平均＝合計 ÷ 10）について、UA・ASN（番号と名前）・国・パス・`edgeResponseStatus` と、`availableFields` にあった `verifiedBotCategory`・`requestSource`・`botManagementDecision`・`clientDeviceType`・`securityAction`・`securitySource`・`clientRequestHTTPHost` の上位20件。並びは「12/17 の多い順」「比べる日の平均の多い順」「増えた順（12/17 − 比べる日の平均）」の3つ。これらの表は `mj-internal` を含む UA を除き、`mj-internal` は別の節に分けた（日ごとの表の「全体」は `mj-internal` を含む）
  - 403・429 の ASN とパス（`mj-internal` を除く）
  - Security Events: `firewallEventsAdaptiveGroups` の日・`source`・`action` ごとの件数と、12/17 の内訳
  - Workers の起動回数: `workersInvocationsAdaptive`（アカウント単位。トークンに Account Analytics Read がある）
- 外の API の呼び出し: 上の問い合わせと2つのデータセットの `settings` の読み、`GET /zones?name=ryoei.pro`（ゾーンの ID とアカウントの ID を引く。リポジトリの変数 `CF_ZONE_ID` はセッションから読めず〈HTTP 403〉、試しのスクリプトはアカウントの ID も要るため毎回引いた）、#91 へのコメント。Cloudflare の設定は変えていない。既存のスクリプトが呼ぶ `/user/tokens/verify` は呼んでいない
- 1回目の run（50761118137、fetch・comment の job とも success、コミット 9caeb772f1）: Security Events の節だけ、`settings` の問い合わせの閉じ括弧の不足（自分の書き誤り）で GraphQL の構文エラーになった。他の節は取れた
- 2回目の run（50761933747、fetch success・comment success、コミット b3979cc808）: 括弧を直し、Security Events の節だけを取り直した（`ONLY_FIREWALL = True`）

### 権限と設定

- `CF_ANALYTICS_TOKEN` で `httpRequestsAdaptiveGroups` は読めた（止まる条件に当たらない）。`firewallEventsAdaptiveGroups`・`workersInvocationsAdaptive` も読めた
- `httpRequestsAdaptiveGroups` の `settings`: `enabled` 真、`notOlderThan` 2,764,800 秒（32日）、`maxDuration` 2,764,800 秒、`maxPageSize` 10,000
- `firewallEventsAdaptiveGroups` の `settings`: `enabled` 真、`notOlderThan` 2,678,400 秒（31日）、`maxDuration` 2,592,000 秒（30日）、`maxPageSize` 10,000
- 抜き取りの間隔の平均は 12/17 が 1.01、比べる日が 1.03（ほぼ全件）。403・429 の比べる日は 1.33
- limit 10,000 に届いたのは「パス」の比べる日（10日のパスの種類が 12,138 以上）だけ。件数の少ないパスの比べる日の平均は欠けうる（上位の行は影響しない見込み）
- **`botManagementDecision` が値を返した**（`verified_bot`・`likely_human`・`likely_automated`・`automated`・`other`）。docs/notes/redirects.md「流入の測り方」の「Pro では bot score を使えない（「likely automated」は Pro では不可…）」と食い違う（同じ節の実測の行は `dimensions_botManagementDecision` が `availableFields` にあることだけを書いている）。この指示の差分の範囲（docs/logs だけ）の外なので文書は直していない（「判断が必要なこと」に書いた）

### 伏せたもの

- 表のうち 11 か所を「伏せた1件（…）」にした: 選手の名前を含むパス（`/pro/<名前>/`・`/pro/<名前>/plans.ics`・`/houou/results/<名前>.json`）、メールアドレスを含む UA（DotBot）、個人名の ASN 名（1件。番号ごと伏せた）
- Security Events のルール ID（32桁の16進）は、トークンらしい文字列として「レート制限 R1」「カスタム C1」「マネージド M1〜M5」に置き換えた
- IP アドレスは出していない（次元に使っていない。`availableFields` の一覧に `clientIP` という次元の名前が出るだけ）
- 検索で確かめた: 置き換えの後の表に `@`・`%XX`・`/pro/<名前>.<名前>.<数字>`・32字以上の英数字は、`availableFields` の行のほかに無い

### 読み取れること

- **12/17 は自動化された通信が増えたのではなく、人の通信が減って割合が上がった。** `botManagementDecision` で数えると、12/17（`mj-internal` を除く 22,383件）のうち `verified_bot` 9,589・`likely_automated` 3,765・`automated` 1,252 で計 14,606件＝**65.3%**（メールの 65.0% とほぼ一致。UTC の日で合う）。比べる日の1日平均は 45,584件のうち 22,218件＝48.7%
  - 件数は4区分ともに減った: `likely_human` 22,981 → 7,729（−66%）、`automated` 3,599 → 1,252（−65%）、`likely_automated` 5,971 → 3,765（−37%）、`verified_bot` 12,649 → 9,589（−24%）
  - 全体の件数は 12/17 が 22,491 で期間の最少（ほかの日は 32,181〜91,800。12/15 が最多）。国は JP が 23,283 → 8,480（−64%）。ASN は KDDI −3,267・SoftBank −3,104・Google LLC（396982）−3,773・NTT DOCOMO BUSINESS −1,123・NTT DOCOMO −923。端末は mobile 22,000 → 7,998
  - 人の通信が減った理由はこのデータでは分からない（5xx・404 は増えておらず、サイトが落ちた形ではない。時間ごとの表では 12/16 17 時 UTC〈JST 12/17 2 時〉以降、12/18 1 時 UTC ごろまで低い）。比べる日には `Twitter for iPhone` の UA（1日平均 1,446）・`ShapBot`（2,356）・Andelis AI（966）・Hetzner（810）のように 12/17 に0件か少ないものがあり、比べる日の側に一時的な山が入っている
- **12/17 に増えたもの**（増えた順の表から。UA の増えた上位20件のうちボットらしい UA の分は合わせて約 +3,000件で、`likely_human` の減り −15,252 に比べ小さい）
  - AI・SNS のクローラー: OAI-SearchBot +652（884）、GPTBot +560（666）、meta-externalagent の UA 2種 +646・+540（ほか +74・+63）、MJ12bot +235、Sogou +138。`verifiedBotCategory` では AI Crawler +576・Search Engine Crawler +549（AI Search は −2,878）
  - ASN: Microsoft（8075）+1,055（12/17 は 2,000件がすべてボットらしい UA。OpenAI のクローラーの送信元と見られる）、Amazon（16509）+185
  - パス: `/saikyo/vs/` +436（951。うちボット以外 159）、`/ouka/leagues/` +191（ほぼボット）、`/ouka_leagues.html` +78
- **`mj-internal`**: 12/17 は 108件（比べる日の平均 1,055）。12/17 の自分たちの取得は少なく、増えた側には入らない
- **実害の兆し: 見当たらない**
  - 403・429: 12/17 は 403 が 34・429 が 9 で期間の最少。429（レート制限の managed_challenge）の山は 12/12（1,054）・12/15（1,108）・12/20（934）、Managed Rules の block の山は 12/18（865）で、12/17 ではない
  - 特定のパスへの集中: 12/17 の上位はふだんと同じ共通の CSS・JS とページで、増えたのは上の `/saikyo/vs/` など数百件
  - Workers: `mj-ask` は 12/17 が 17（期間の最少）、`mj-scheduler` は毎日約1,440で一定、`mj-pros-redirect` は 43〜114。エラーは全日0。`mj-hit` は 12/18 から（新しい Worker）
- 403・429 の比べる日の主な送信元: Google LLC（396982）の 403 が1日平均 234、Feo Prest SRL の 429 が 186、Andelis AI の 429 が 98、Google Ireland の 429 が 49、Oracle の 429 が 35（#554 の材料になる）

### 自己レビュー（新しい文脈のサブエージェント、1回目。対象は `git diff origin/cloudflare...HEAD -- scripts .github`）

証跡: レビュー側で偽の `post` を差して `ONLY_FIREWALL=False` で `main()` を動かし、61本の問い合わせが組み立てられて括弧が釣り合うこと、期間の境目（比べる日 7日＋3日＝10日）、`grouped()` の足し方、403・429 のキーの引き方を確かめた。`python3 -m unittest scripts/tests/test_duplicate_definitions.py` は OK。

| 指摘 | 扱い |
|---|---|
| 要修正: なし | — |
| 注意: 今の HEAD は `ONLY_FIREWALL = True`。12/17 の主な表は 1回目のコミット 9caeb772f1 の run | 意図どおり。上の「試し方」に run とコミットの対応を書いた |
| 注意: 日ごとの表は `mj-internal` を含み、次元・時間ごと・403/429 の送信元の表は除く。「ボットらしい UA（差）」には空の UA も入る | 下の表の前の「表の読み方」に書いた |
| 注意: 日ごとの表の「割合」（UA の文字列による）は Cloudflare の判定の 65%・42% を再現した値ではない | 意図どおり。メールの数字との照合は `botManagementDecision` で行った（上の「読み取れること」） |
| 注意: limit に届いた窓では、切れたキーの比べる日の平均が0になり「増えた順」が水増しされる | 届いたのは「パス」の比べる日だけ（UA・ASN などは届いていない）。「表の読み方」に、パスの「増えた順」の件数の少ない行は割り引いて読むと書いた |
| 注意: Security Events の節は `maxDuration` で窓を分けていない・try が1つ | 意図どおり（使い捨て。2回目は 11日の窓で通り、`source` の全件の表も出た） |
| 注意: Workers の数は `scriptName` ごとに見る（静的アセットは起動に数えない） | 意図どおり（表は `scriptName` ごと） |
| 注意: 出力は伏せる処理をしていない | 上の「伏せたもの」のとおり、ログに写すときに伏せた |
| 注意: 誤って cloudflare に入れると、月次の転送の集計が success のまま欠ける | 意図どおり（初めから入れない）。ログと決定は origin/cloudflare から作った別のブランチ `work/1221-bts-log` に写して入れる |
| 提案5件（使わない `import re`・`notes`・`order`、yml の使わない `args`、見出しの語、空の経路） | 見送り（使い捨てのコード。cloudflare に入れない） |

### 表の読み方

- 件数は `httpRequestsAdaptiveGroups` の推定値（抜き取りの間隔は約1）。「比べる日の平均」は 12/10〜16・12/18〜20 の10日の合計 ÷ 10
- 日ごとの表の「全体」「ボットらしい UA（差）」「割合」「403」「429」は `mj-internal` を含む。それ以外の表は `mj-internal` を除く（12/17 の次元の表の合計 22,383 ＝ 日ごとの全体 22,491 − mj-internal 108）
- 「ボットらしい UA を除く」は既存の `BOT_UA_PATTERNS` と空の UA の除外。「ボット以外」の列も同じ。Cloudflare の判定（`botManagementDecision`）とは別の物差し
- 「パス」の比べる日は limit 10,000 に届いた。パスの「増えた順」の件数の少ない行（比べる日の平均が0のもの）は割り引いて読む
- 「伏せた1件（…）」は上の「伏せたもの」のとおり

### 結果の表（全件）

ゾーン: 名前から引いた、アカウントの ID: あり
settings: {"enabled": true, "notOlderThan": 2764800, "maxDuration": 2764800, "maxPageSize": 10000}
availableFields（dimensions のみ）: ["apiGatewayMatchedEndpoint", "apiGatewayMatchedHost", "botManagementDecision", "cacheReserveUsed", "cacheStatus", "clientASNDescription", "clientAsn", "clientAsnDescription", "clientCountryName", "clientDeviceType", "clientIP", "clientIp", "clientRefererHost", "clientRequestAcceptContentTypeCategories", "clientRequestAcceptContentTypeCategory", "clientRequestAcceptContentTypeNames", "clientRequestAcceptContentTypes", "clientRequestHTTPHost", "clientRequestHTTPMethodName", "clientRequestHTTPProtocol", "clientRequestHttpHost", "clientRequestHttpMethodName", "clientRequestPath", "clientRequestProtocol", "clientRequestQuery", "clientRequestQueryParameterNames", "clientRequestReferer", "clientRequestScheme", "clientSSLProtocol", "clientSslProtocol", "clientTLSKeyExchangeGroup", "clientTlsKeyExchangeGroup", "coloCode", "contentScanHasFailed", "contentScanNumMaliciousObj", "contentScanNumObj", "contentScanObjResults", "contentScanObjSizes", "contentScanObjTypes", "date", "datetime", "datetimeFifteenMinutes", "datetimeFiveMinutes", "datetimeHour", "datetimeMinute", "edgeDnsResponseTimeMs", "edgeResponseContentType", "edgeResponseContentTypeMatched", "edgeResponseContentTypeMatchedByWildcard", "edgeResponseContentTypeName", "edgeResponseStatus", "edgeTimeToFirstByteMs", "edgeWorkerHandled", "edgeWorkerStatus", "edgeWorkerStatusAvailable", "firewallForAiAnyPiiCategory", "firewallForAiCustomTopicCategoriesScoresMin", "firewallForAiInjectionScore", "firewallForAiPiiCategories", "firewallForAiUnsafeTopicCategories", "fraudEventType", "fraudUserId", "httpApplicationVersion", "isCrossZoneSubrequest", "leakedCredentialCheckResult", "originASN", "originASNDescription", "originAsn", "originAsnDescription", "originIP", "originIp", "originResponseDurationMs", "originResponseHeaderReceiveDurationMs", "originResponseStatus", "originTcpHandshakeDurationMs", "originTlsHandshakeDurationMs", "originTlsKeyExchangeGroup", "payPerCrawlStatus", "rayName", "requestSource", "sampleInterval", "schemaValidationLearnedOutcome", "schemaValidationUploadedOutcome", "securityAction", "securitySource", "sessionIdHash", "threatIntelIpDatasets", "threatIntelIpEventIds", "upperTierColoName", "userAgent", "userAgentBrowser", "userAgentOS", "userAgentOs", "verifiedBotCategory", "webAssetsLabelsManaged", "webAssetsOperationId", "xRequestedWith", "zoneVersion"]
期間: UTC 2026-12-10T00:00:00Z 〜 2026-12-21T00:00:00Z

#### 日ごとの件数（UTC）

抜き取りの間隔の平均 1.03、limit 到達 False。Worker の経路: /api/*, /hit, /jpml_pros.html*

| 日 | 全体 | ボットらしい UA を除く | ボットらしい UA（差） | 割合 | mj-internal | Worker の経路 | 403 | 429 |
|---|---|---|---|---|---|---|---|---|
| 2026-12-10 | 45,402 | 35,800 | 9,602 | 21.1% | 19 | 147 | 329 | 158 |
| 2026-12-11 | 39,663 | 30,521 | 9,142 | 23.0% | 1,542 | 170 | 490 | 66 |
| 2026-12-12 | 49,798 | 30,369 | 19,429 | 39.0% | 1,093 | 110 | 180 | 1,054 |
| 2026-12-13 | 45,335 | 31,740 | 13,595 | 30.0% | 2,222 | 172 | 469 | 42 |
| 2026-12-14 | 39,270 | 26,716 | 12,554 | 32.0% | 208 | 119 | 21 | 313 |
| 2026-12-15 | 91,800 | 68,851 | 22,949 | 25.0% | 614 | 166 | 500 | 1,108 |
| 2026-12-16 | 43,104 | 34,317 | 8,787 | 20.4% | 1,300 | 213 | 296 | 430 |
| 2026-12-17 | 22,491 | 12,718 | 9,773 | 43.5% | 108 | 70 | 34 | 9 |
| 2026-12-18 | 45,450 | 27,964 | 17,486 | 38.5% | 1,875 | 241 | 852 | 5 |
| 2026-12-19 | 34,394 | 20,694 | 13,700 | 39.8% | 1,002 | 579 | 84 | 187 |
| 2026-12-20 | 32,181 | 19,888 | 12,293 | 38.2% | 679 | 503 | 114 | 934 |

#### 時間ごとの件数（UTC 12/16〜12/18、mj-internal を除く）

| 時（UTC） | 全体 | ボットらしい UA を除く |
|---|---|---|
| 2026-12-16T00:00:00Z | 4,024 | 3,741 |
| 2026-12-16T01:00:00Z | 2,205 | 1,837 |
| 2026-12-16T02:00:00Z | 2,274 | 2,056 |
| 2026-12-16T03:00:00Z | 2,387 | 1,727 |
| 2026-12-16T04:00:00Z | 2,338 | 1,985 |
| 2026-12-16T05:00:00Z | 1,590 | 1,314 |
| 2026-12-16T06:00:00Z | 3,192 | 2,327 |
| 2026-12-16T07:00:00Z | 1,447 | 924 |
| 2026-12-16T08:00:00Z | 1,321 | 1,066 |
| 2026-12-16T09:00:00Z | 1,178 | 1,009 |
| 2026-12-16T10:00:00Z | 1,685 | 1,508 |
| 2026-12-16T11:00:00Z | 3,523 | 3,341 |
| 2026-12-16T12:00:00Z | 1,363 | 1,216 |
| 2026-12-16T13:00:00Z | 1,303 | 1,141 |
| 2026-12-16T14:00:00Z | 1,946 | 1,779 |
| 2026-12-16T15:00:00Z | 1,829 | 1,665 |
| 2026-12-16T16:00:00Z | 2,070 | 1,912 |
| 2026-12-16T17:00:00Z | 511 | 206 |
| 2026-12-16T18:00:00Z | 885 | 542 |
| 2026-12-16T19:00:00Z | 1,765 | 1,427 |
| 2026-12-16T20:00:00Z | 674 | 357 |
| 2026-12-16T21:00:00Z | 866 | 496 |
| 2026-12-16T22:00:00Z | 803 | 410 |
| 2026-12-16T23:00:00Z | 625 | 331 |
| 2026-12-17T00:00:00Z | 606 | 263 |
| 2026-12-17T01:00:00Z | 860 | 374 |
| 2026-12-17T02:00:00Z | 1,329 | 666 |
| 2026-12-17T03:00:00Z | 1,016 | 425 |
| 2026-12-17T04:00:00Z | 1,642 | 824 |
| 2026-12-17T05:00:00Z | 914 | 536 |
| 2026-12-17T06:00:00Z | 1,273 | 748 |
| 2026-12-17T07:00:00Z | 981 | 541 |
| 2026-12-17T08:00:00Z | 780 | 386 |
| 2026-12-17T09:00:00Z | 1,243 | 953 |
| 2026-12-17T10:00:00Z | 499 | 344 |
| 2026-12-17T11:00:00Z | 865 | 324 |
| 2026-12-17T12:00:00Z | 516 | 263 |
| 2026-12-17T13:00:00Z | 1,074 | 694 |
| 2026-12-17T14:00:00Z | 1,541 | 1,298 |
| 2026-12-17T15:00:00Z | 1,033 | 373 |
| 2026-12-17T16:00:00Z | 608 | 431 |
| 2026-12-17T17:00:00Z | 522 | 283 |
| 2026-12-17T18:00:00Z | 721 | 492 |
| 2026-12-17T19:00:00Z | 487 | 221 |
| 2026-12-17T20:00:00Z | 1,116 | 811 |
| 2026-12-17T21:00:00Z | 987 | 608 |
| 2026-12-17T22:00:00Z | 774 | 423 |
| 2026-12-17T23:00:00Z | 996 | 437 |
| 2026-12-18T00:00:00Z | 894 | 521 |
| 2026-12-18T01:00:00Z | 1,830 | 1,370 |
| 2026-12-18T02:00:00Z | 8,409 | 1,091 |
| 2026-12-18T03:00:00Z | 1,005 | 776 |
| 2026-12-18T04:00:00Z | 1,681 | 1,267 |
| 2026-12-18T05:00:00Z | 3,181 | 2,745 |
| 2026-12-18T06:00:00Z | 1,506 | 1,060 |
| 2026-12-18T07:00:00Z | 940 | 456 |
| 2026-12-18T08:00:00Z | 1,209 | 809 |
| 2026-12-18T09:00:00Z | 1,396 | 883 |
| 2026-12-18T10:00:00Z | 3,109 | 2,720 |
| 2026-12-18T11:00:00Z | 2,247 | 1,995 |
| 2026-12-18T12:00:00Z | 1,541 | 1,245 |
| 2026-12-18T13:00:00Z | 1,204 | 1,023 |
| 2026-12-18T14:00:00Z | 1,189 | 1,067 |
| 2026-12-18T15:00:00Z | 1,618 | 1,409 |
| 2026-12-18T16:00:00Z | 2,702 | 2,569 |
| 2026-12-18T17:00:00Z | 1,743 | 1,327 |
| 2026-12-18T18:00:00Z | 1,093 | 709 |
| 2026-12-18T19:00:00Z | 918 | 749 |
| 2026-12-18T20:00:00Z | 540 | 315 |
| 2026-12-18T21:00:00Z | 933 | 419 |
| 2026-12-18T22:00:00Z | 1,121 | 598 |
| 2026-12-18T23:00:00Z | 1,566 | 841 |

#### mj-internal を含む UA（別の行）


##### mj-internal の UA（12/17 と比べる日の平均）

| キー | 12/17 | 比べる日の平均 |
|---|---|---|
| `Mozilla/5.0 mj-internal` | 0 | 254 |
| `Mozilla/5.0 mj-internal band-check` | 0 | 115.2 |
| `Mozilla/5.0 (iPhone) mj-internal image-survey` | 0 | 103.4 |
| `Mozilla/5.0 (iPhone; CPU iPhone OS 17_0 like Mac OS X) AppleWebKit/605.1.15 (KHTML, like Gecko) Mobile/15E148 mj-internal` | 0 | 102 |
| `Mozilla/5.0 (mj-internal screenshot)` | 0 | 73.5 |
| `Mozilla/5.0 (mj-internal; screenshot compare)` | 0 | 57.6 |
| `Mozilla/5.0 (X11; Linux x86_64) Chrome/130 Safari/537.36 mj-internal` | 0 | 51.8 |
| `mj-internal image-audit (Playwright)` | 0 | 40.9 |
| `Mozilla/5.0 (iPhone) mj-internal search-audit (Playwright)` | 0 | 31.1 |
| `Mozilla/5.0 (iPhone) mj-internal marks-check` | 0 | 28.3 |
| `Mozilla/5.0 (mj-internal preview check)` | 0 | 22.2 |
| `mj-internal check` | 0 | 21.2 |
| `Mozilla/5.0 (iPhone; CPU iPhone OS 15_0 like Mac OS X) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/26.6 Mobile/15E148 Safari/604.1 mj-internal` | 19 | 18.5 |
| `Mozilla/5.0 (X11; Linux x86_64) Chrome mj-internal search-audit (Playwright)` | 0 | 19.4 |
| `Mozilla/5.0 (Linux; Android 14; Pixel 8) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/131.0 Mobile Safari/537.36 mj-internal` | 0 | 16.2 |
| `Mozilla/5.0 (iPhone; CPU iPhone OS 18_0 like Mac OS X) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/18.0 Mobile/15E148 Safari/604.1 mj-internal search-audit (Playwright)` | 0 | 12.1 |
| `Mozilla/5.0 (iPhone; CPU iPhone OS 14_4 like Mac OS X) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/26.6 Mobile/15E148 Safari/604.1 mj-internal` | 0 | 9.8 |
| `Mozilla/5.0 mj-internal (CHAT-1219-SNU-19)` | 0 | 7.4 |
| `mj-internal playwright` | 0 | 7.3 |
| `mj-internal` | 6 | 6.4 |
| `mj-internal-check` | 28 | 3.8 |
| `mj-internal image-survey` | 0 | 6 |
| `Mozilla/5.0 (mj-internal check) HeadlessChrome` | 0 | 4.2 |
| `Mozilla/5.0 (mj-internal deploy check)` | 0 | 3.7 |
| `Mozilla/5.0 (mj-internal check)` | 6 | 2.9 |
| `Mozilla/5.0 (mj-internal top114 check)` | 0 | 2.8 |
| `Mozilla/5.0 (mj-internal; production check)` | 0 | 2.8 |
| `mj-internal prp191-check` | 0 | 2.5 |
| `Mozilla/5.0 mj-internal-check` | 0 | 2.5 |
| `mj-internal quiz-check` | 22 | 0 |
| `mj-internal ask-check` | 0 | 1.9 |
| `mj-internal prod-check` | 0 | 1.9 |
| `Mozilla/5.0 mj-internal prod-check` | 0 | 1.8 |
| `Mozilla/5.0 mj-internal (CHAT-1219-SNU-17)` | 0 | 1.8 |
| `Mozilla/5.0 (mj-internal quiz check)` | 0 | 1.8 |
| `mj-internal (CHAT-1218-SNU-16)` | 0 | 1.7 |
| `mj-internal check (CHAT-1214-ITJ-01)` | 0 | 1.4 |
| `Mozilla/5.0 mj-internal (CHAT-1213-SNU-06 check)` | 0 | 1.3 |
| `Mozilla/5.0 (iPhone; CPU iPhone OS 18_0 like Mac OS X) AppleWebKit/605.1.15 (KHTML, like Gecko) CriOS/131.0.6778.73 Mobile/15E148 Safari/604.1 mj-internal` | 12 | 0 |
| `x mj-internal` | 0 | 1.2 |
| `Twitterbot/1.0 mj-internal` | 4 | 0.7 |
| `Mozilla/5.0 mj-internal check` | 0 | 1 |
| `mj-internal (CHAT-1218-RDR-14)` | 9 | 0 |
| `Mozilla/5.0 mj-internal eks10` | 0 | 0.8 |
| `Mozilla/5.0 (iPhone; CPU iPhone OS 18_0 like Mac OS X) AppleWebKit/605.1.15 Mobile Safari/604.1 mj-internal` | 0 | 0.8 |
| `mj-internal check (CHAT-1211-WRE-01)` | 0 | 0.8 |
| `mj-internal (itj07 check)` | 0 | 0.6 |
| `mj-internal (CHAT-1218-WHN-05 check)` | 0 | 0.5 |
| `mj-internal eks` | 0 | 0.5 |
| `Mozilla/5.0 (mj-internal)` | 0 | 0.5 |
| `mj-internal (itj06 check)` | 0 | 0.5 |
| `mj-internal check (CHAT-1211-WRE-03)` | 0 | 0.4 |
| `mj-internal check (CHAT-1211-WRE-04)` | 0 | 0.4 |
| `mj-internal prp188-check` | 0 | 0.4 |
| `Mozilla/5.0 (iPhone; CPU iPhone OS 18_0 like Mac OS X) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/18.0 Mobile/15E148 Safari/604.1 mj-internal` | 0 | 0.4 |
| `mj-internal PRP-183 check` | 0 | 0.4 |
| `mj-internal srv55-check` | 0 | 0.3 |
| `Mozilla/5.0 mj-internal prp194` | 0 | 0.3 |
| `mj-internal anl07-check` | 0 | 0.3 |
| `mj-internal srv56-check` | 0 | 0.3 |
| `Mozilla/5.0 mj-internal prp196` | 0 | 0.3 |
| `mj-internal anl06-check` | 0 | 0.3 |
| `mj-internal srv54` | 0 | 0.3 |
| `mj-internal (CHAT-1217-RDR-11)` | 2 | 0 |
| `mj-internal (CHAT-1219-SNU-19)` | 0 | 0.1 |
| `mj-internal (CHAT-1211-AIC-123)` | 0 | 0.1 |
| `mj-internal probe` | 0 | 0.1 |

##### mj-internal の ASN（12/17 と比べる日の平均）

| キー | 12/17 | 比べる日の平均 |
|---|---|---|
| `396982` `Google LLC` | 108 | 1,055.4 |

#### 12/17 と比べる日（mj-internal を除く）


##### UA

12/17 の合計 22,383（種類 404、抜き取りの間隔の平均 1.01、limit 到達 False）/ 比べる日の1日平均 45,584.3（10日の種類 2250、間隔 1.03、limit 到達 False）


###### UA: 12/17 の件数の多い順（上位20件）

| 順 | キー | 12/17 | 比べる日の平均 | 差 | 12/17 ボット以外 | 比べる日 ボット以外 |
|---|---|---|---|---|---|---|
| 1 | `Mozilla/5.0 (iPhone; CPU iPhone OS 18_7 like Mac OS X) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/27.2 Mobile/15E148 Safari/604.1` | 1,305 | 3,746.5 | -2,441.5 | 1,305 | 3,746.5 |
| 2 | `Mozilla/5.0 (compatible; MJ12bot/v1.4.8; http://mj12bot.com/)` | 1,293 | 1,057.7 | 235.3 | 0 | 0 |
| 3 | `Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/159.0.0.0 Safari/537.36 (compatible; meta-externalagent/1.1 (+https://developers.facebook.com/docs/sharing/webmasters/crawler))` | 1,262 | 615.9 | 646.1 | 0 | 0 |
| 4 | `Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/159.0.0.0 Safari/537.36 (compatible; meta-externalagent/1.1 (+https://developers.facebook.com/docs/sharing/webmasters/crawler))` | 999 | 458.8 | 540.2 | 0 | 0 |
| 5 | `Mozilla/5.0 (Linux; Android 10; K) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/159.0.0.0 Mobile Safari/537.36` | 963 | 1,604.2 | -641.2 | 963 | 1,604.2 |
| 6 | `Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/131.0.0.0 Safari/537.36; compatible; OAI-SearchBot/1.4; +https://openai.com/searchbot` | 884 | 232.4 | 651.6 | 0 | 0 |
| 7 | `Mozilla/5.0 (Linux; Android 6.0.1; Nexus 5X Build/MMB29P) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/158.0.8127.107 Mobile Safari/537.36 (compatible; Googlebot/2.1; +http://www.google.com/bot.html)` | 854 | 782.7 | 71.3 | 0 | 0 |
| 8 | `Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko; compatible; GPTBot/1.4; +https://openai.com/gptbot)` | 666 | 105.7 | 560.3 | 0 | 0 |
| 9 | `Mozilla/5.0 (Linux; Android 10; K) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/158.0.0.0 Mobile Safari/537.36` | 581 | 1,746.8 | -1,165.8 | 581 | 1,746.8 |
| 10 | 伏せた1件（DotBot の UA。メールアドレスを含む） | 534 | 492.6 | 41.4 | 0 | 0 |
| 11 | `Mozilla/5.0 (iPhone; CPU iPhone OS 18_7 like Mac OS X) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/26.6.1 Mobile/15E148 Safari/604.1` | 444 | 594.8 | -150.8 | 444 | 594.8 |
| 12 | `Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/148.0.0.0 Safari/537.36 Edg/148.0.0.0` | 443 | 0 | 443 | 443 | 0 |
| 13 | `Mozilla/5.0 (compatible; SemrushBot/7~bl; +http://www.semrush.com/bot.html)` | 436 | 755.4 | -319.4 | 0 | 0 |
| 14 | `Mozilla/5.0 (Linux; Android 10; K) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/138.0.0.0 Mobile Safari/537.36 (compatible; Google-Read-Aloud; +https://support.google.com/webmasters/answer/1061943)` | 434 | 752.7 | -318.7 | 434 | 752.7 |
| 15 | `Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/159.0.0.0 Safari/537.36` | 419 | 567 | -148 | 419 | 567 |
| 16 | `Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/17.4 Safari/605.1.15 (Applebot/0.1; +http://www.apple.com/go/applebot)` | 418 | 938 | -520 | 0 | 0 |
| 17 | `Mozilla/5.0 (compatible; PerplexityBot/1.0; +https://perplexity.ai/perplexitybot)` | 394 | 516.5 | -122.5 | 0 | 0 |
| 18 | `Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko; compatible; bingbot/2.0; +http://www.bing.com/bingbot.htm) Chrome/116.0.1938.76 Safari/537.36` | 351 | 370.2 | -19.2 | 0 | 0 |
| 19 | `facebookexternalhit/1.1 (+http://www.facebook.com/externalhit_uatext.php)` | 325 | 336.5 | -11.5 | 325 | 336.5 |
| 20 | `OshiFeed/0.1 (server)` | 323 | 317.1 | 5.9 | 323 | 317.1 |

###### UA: 比べる日の平均の多い順（上位20件）

| 順 | キー | 12/17 | 比べる日の平均 | 差 | 12/17 ボット以外 | 比べる日 ボット以外 |
|---|---|---|---|---|---|---|
| 1 | `Mozilla/5.0 (iPhone; CPU iPhone OS 18_7 like Mac OS X) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/27.2 Mobile/15E148 Safari/604.1` | 1,305 | 3,746.5 | -2,441.5 | 1,305 | 3,746.5 |
| 2 | `Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko); compatible; ShapBot/0.1.0` | 0 | 2,356.2 | -2,356.2 | 0 | 0 |
| 3 | `Mozilla/5.0 (Linux; Android 10; K) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/158.0.0.0 Mobile Safari/537.36` | 581 | 1,746.8 | -1,165.8 | 581 | 1,746.8 |
| 4 | `Mozilla/5.0 (Linux; Android 10; K) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/159.0.0.0 Mobile Safari/537.36` | 963 | 1,604.2 | -641.2 | 963 | 1,604.2 |
| 5 | `Mozilla/5.0 (iPhone; CPU iPhone OS 27_2_1 like Mac OS X) AppleWebKit/605.1.15 (KHTML, like Gecko) Mobile/24B156 Twitter for iPhone/12.51` | 0 | 1,445.7 | -1,445.7 | 0 | 1,445.7 |
| 6 | `Mozilla/5.0 (compatible; MJ12bot/v1.4.8; http://mj12bot.com/)` | 1,293 | 1,057.7 | 235.3 | 0 | 0 |
| 7 | `Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36` | 0 | 1,053.3 | -1,053.3 | 0 | 1,053.3 |
| 8 | `Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/152.0.0.0 Safari/537.36` | 11 | 1,014.9 | -1,003.9 | 11 | 1,014.9 |
| 9 | `Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/17.4 Safari/605.1.15 (Applebot/0.1; +http://www.apple.com/go/applebot)` | 418 | 938 | -520 | 0 | 0 |
| 10 | `Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/158.0.0.0 Safari/537.36` | 188 | 852.1 | -664.1 | 188 | 852.1 |
| 11 | `Mozilla/5.0 (Linux; Android 6.0.1; Nexus 5X Build/MMB29P) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/158.0.8127.107 Mobile Safari/537.36 (compatible; Googlebot/2.1; +http://www.google.com/bot.html)` | 854 | 782.7 | 71.3 | 0 | 0 |
| 12 | `Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/145.0.0.0 Safari/537.36 (compatible; meta-externalagent/1.1 (+https://developers.facebook.com/docs/sharing/webmasters/crawler))` | 0 | 774.1 | -774.1 | 0 | 0 |
| 13 | `Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/131.0.0.0 Safari/537.36` | 141 | 759.5 | -618.5 | 141 | 759.5 |
| 14 | `Mozilla/5.0 (compatible; SemrushBot/7~bl; +http://www.semrush.com/bot.html)` | 436 | 755.4 | -319.4 | 0 | 0 |
| 15 | `Mozilla/5.0 (Linux; Android 10; K) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/138.0.0.0 Mobile Safari/537.36 (compatible; Google-Read-Aloud; +https://support.google.com/webmasters/answer/1061943)` | 434 | 752.7 | -318.7 | 434 | 752.7 |
| 16 | `Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/159.0.0.0 Safari/537.36 Edg/159.0.0.0` | 296 | 635.6 | -339.6 | 296 | 635.6 |
| 17 | `Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/159.0.0.0 Safari/537.36 (compatible; meta-externalagent/1.1 (+https://developers.facebook.com/docs/sharing/webmasters/crawler))` | 1,262 | 615.9 | 646.1 | 0 | 0 |
| 18 | `Mozilla/5.0 (iPhone; CPU iPhone OS 18_7 like Mac OS X) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/26.6.1 Mobile/15E148 Safari/604.1` | 444 | 594.8 | -150.8 | 444 | 594.8 |
| 19 | `Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/159.0.0.0 Safari/537.36` | 419 | 567 | -148 | 419 | 567 |
| 20 | `Mozilla/5.0 (compatible; DataForSeoBot/1.0; +https://dataforseo.com/dataforseo-bot)` | 2 | 527.1 | -525.1 | 0 | 0 |

###### UA: 増えた順（12/17 − 比べる日の平均）（上位20件）

| 順 | キー | 12/17 | 比べる日の平均 | 差 | 12/17 ボット以外 | 比べる日 ボット以外 |
|---|---|---|---|---|---|---|
| 1 | `Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/131.0.0.0 Safari/537.36; compatible; OAI-SearchBot/1.4; +https://openai.com/searchbot` | 884 | 232.4 | 651.6 | 0 | 0 |
| 2 | `Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/159.0.0.0 Safari/537.36 (compatible; meta-externalagent/1.1 (+https://developers.facebook.com/docs/sharing/webmasters/crawler))` | 1,262 | 615.9 | 646.1 | 0 | 0 |
| 3 | `Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko; compatible; GPTBot/1.4; +https://openai.com/gptbot)` | 666 | 105.7 | 560.3 | 0 | 0 |
| 4 | `Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/159.0.0.0 Safari/537.36 (compatible; meta-externalagent/1.1 (+https://developers.facebook.com/docs/sharing/webmasters/crawler))` | 999 | 458.8 | 540.2 | 0 | 0 |
| 5 | `Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/148.0.0.0 Safari/537.36 Edg/148.0.0.0` | 443 | 0 | 443 | 443 | 0 |
| 6 | `Mozilla/5.0 (compatible; MJ12bot/v1.4.8; http://mj12bot.com/)` | 1,293 | 1,057.7 | 235.3 | 0 | 0 |
| 7 | `Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/133.0.0.0 Safari/537.36` | 243 | 48.8 | 194.2 | 243 | 48.8 |
| 8 | `Mozilla/5.0 (iPhone; CPU iPhone OS 18_7_12 like Mac OS X) AppleWebKit/605.1.15 (KHTML, like Gecko) CriOS/160.0.8195.43 Mobile/15E148 Safari/604.1` | 189 | 0 | 189 | 189 | 0 |
| 9 | `Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/146.0.0.0 Safari/537.36` | 198 | 38.7 | 159.3 | 198 | 38.7 |
| 10 | `Sogou web spider/4.0(+http://www.sogou.com/docs/help/webmasters.htm#07)` | 255 | 116.8 | 138.2 | 0 | 0 |
| 11 | `Mozilla/5.0 (iPhone; CPU iPhone OS 18_7 like Mac OS X) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/27.3 Mobile/15E148 Safari/604.1` | 173 | 51.2 | 121.8 | 173 | 51.2 |
| 12 | `Mozilla/5.0 (iPhone; CPU iPhone OS 26_7_2 like Mac OS X) AppleWebKit/605.1.15 (KHTML, like Gecko) Mobile/23H128 Twitter for iPhone/12.36` | 138 | 19.4 | 118.6 | 138 | 19.4 |
| 13 | `Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/134.0.0.0 Safari/537.36` | 92 | 4.5 | 87.5 | 92 | 4.5 |
| 14 | `Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/156.0.0.0 Safari/537.36 Edg/156.0.0.0 (compatible; meta-externalagent/1.1 (+https://developers.facebook.com/docs/sharing/webmasters/crawler))` | 119 | 45.5 | 73.5 | 0 | 0 |
| 15 | `Mozilla/5.0 (Linux; Android 6.0.1; Nexus 5X Build/MMB29P) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/158.0.8127.107 Mobile Safari/537.36 (compatible; Googlebot/2.1; +http://www.google.com/bot.html)` | 854 | 782.7 | 71.3 | 0 | 0 |
| 16 | `Mozilla/5.0 (Linux; Android 10; K) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/158.0.0.0 Mobile Safari/537.36 EdgA/158.0.0.0` | 101 | 32.2 | 68.8 | 101 | 32.2 |
| 17 | `Mozilla/5.0 (Linux; U; Android 12; zh-cn; VOG-AL00 Build/HUAWEIBRA-AL00) AppleWebKit/537.36 (KHTML, like Gecko) Version/4.0 Chrome/148.0.0.0 MQQBrowser/14.6 Mobile Safari/537.36 COVC/046801` | 68 | 0 | 68 | 68 | 0 |
| 18 | `Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/156.0.0.0 Safari/537.36 Edg/156.0.0.0 (compatible; meta-externalagent/1.1 (+https://developers.facebook.com/docs/sharing/webmasters/crawler))` | 136 | 73 | 63 | 0 | 0 |
| 19 | `Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/133.0.0.0 Safari/537.36` | 84 | 21.4 | 62.6 | 84 | 21.4 |
| 20 | `Mozilla/5.0 (iPhone; CPU iPhone OS 17_6_1 like Mac OS X) AppleWebKit/605.1.15 (KHTML, like Gecko) Mobile/21G93 Twitter for iPhone/12.44` | 56 | 0 | 56 | 56 | 0 |

##### ASN

12/17 の合計 22,383（種類 644、抜き取りの間隔の平均 1.01、limit 到達 False）/ 比べる日の1日平均 45,584.3（10日の種類 3947、間隔 1.03、limit 到達 False）


###### ASN: 12/17 の件数の多い順（上位20件）

| 順 | キー | 12/17 | 比べる日の平均 | 差 | 12/17 ボット以外 | 比べる日 ボット以外 |
|---|---|---|---|---|---|---|
| 1 | `32934` `Meta Platforms, Inc.` | 2,894 | 2,919 | -25 | 325 | 336.2 |
| 2 | `8075` `Microsoft Corporation` | 2,000 | 945.3 | 1,054.7 | 0 | 122.3 |
| 3 | `15169` `Google LLC` | 1,788 | 2,059.2 | -271.2 | 731 | 1,134.5 |
| 4 | `9605` `NTT DOCOMO, INC.` | 1,727 | 2,649.9 | -922.9 | 1,724 | 2,646.5 |
| 5 | `2516` `KDDI CORPORATION` | 1,560 | 4,827.2 | -3,267.2 | 1,557 | 4,817.7 |
| 6 | `16276` `OVH SAS` | 814 | 715.5 | 98.5 | 0 | 1.5 |
| 7 | `14618` `Amazon.com, Inc.` | 752 | 813.7 | -61.7 | 182 | 132.7 |
| 8 | `17676` `SoftBank Corp.` | 731 | 3,835.1 | -3,104.1 | 690 | 3,831.2 |
| 9 | `396982` `Google LLC` | 700 | 4,473.4 | -3,773.4 | 671 | 1,879.4 |
| 10 | `16509` `Amazon.com, Inc.` | 610 | 425.2 | 184.8 | 472 | 105 |
| 11 | `4713` `NTT DOCOMO BUSINESS,Inc.` | 573 | 1,696 | -1,123 | 568 | 1,694.1 |
| 12 | `23033` `Wowrack.com` | 534 | 492.6 | 41.4 | 0 | 0 |
| 13 | `209366` `SEMrush CY LTD` | 436 | 755.4 | -319.4 | 0 | 0 |
| 14 | `714` `Apple Inc.` | 418 | 938 | -520 | 0 | 0 |
| 15 | `2527` `Sony Network Communications Inc.` | 399 | 867.6 | -468.6 | 399 | 866.4 |
| 16 | `4837` `CHINA UNICOM China169 Backbone` | 284 | 253 | 31 | 90 | 174.5 |
| 17 | `9824` `JCOM Co., Ltd.` | 278 | 744.8 | -466.8 | 278 | 744.2 |
| 18 | `2518` `BIGLOBE Inc.` | 278 | 908.2 | -630.2 | 277 | 907.2 |
| 19 | `13335` `Cloudflare, Inc.` | 229 | 506.4 | -277.4 | 225 | 479.9 |
| 20 | `132203` `Tencent Building, Kejizhongyi Avenue` | 204 | 211 | -7 | 204 | 210.9 |

###### ASN: 比べる日の平均の多い順（上位20件）

| 順 | キー | 12/17 | 比べる日の平均 | 差 | 12/17 ボット以外 | 比べる日 ボット以外 |
|---|---|---|---|---|---|---|
| 1 | `2516` `KDDI CORPORATION` | 1,560 | 4,827.2 | -3,267.2 | 1,557 | 4,817.7 |
| 2 | `396982` `Google LLC` | 700 | 4,473.4 | -3,773.4 | 671 | 1,879.4 |
| 3 | `17676` `SoftBank Corp.` | 731 | 3,835.1 | -3,104.1 | 690 | 3,831.2 |
| 4 | `32934` `Meta Platforms, Inc.` | 2,894 | 2,919 | -25 | 325 | 336.2 |
| 5 | `9605` `NTT DOCOMO, INC.` | 1,727 | 2,649.9 | -922.9 | 1,724 | 2,646.5 |
| 6 | `15169` `Google LLC` | 1,788 | 2,059.2 | -271.2 | 731 | 1,134.5 |
| 7 | `4713` `NTT DOCOMO BUSINESS,Inc.` | 573 | 1,696 | -1,123 | 568 | 1,694.1 |
| 8 | `402944` `Andelis AI` | 0 | 966.3 | -966.3 | 0 | 966.3 |
| 9 | `8075` `Microsoft Corporation` | 2,000 | 945.3 | 1,054.7 | 0 | 122.3 |
| 10 | `714` `Apple Inc.` | 418 | 938 | -520 | 0 | 0 |
| 11 | `2518` `BIGLOBE Inc.` | 278 | 908.2 | -630.2 | 277 | 907.2 |
| 12 | `2527` `Sony Network Communications Inc.` | 399 | 867.6 | -468.6 | 399 | 866.4 |
| 13 | `14618` `Amazon.com, Inc.` | 752 | 813.7 | -61.7 | 182 | 132.7 |
| 14 | `24940` `Hetzner Online GmbH` | 69 | 809.7 | -740.7 | 1 | 80.2 |
| 15 | `209366` `SEMrush CY LTD` | 436 | 755.4 | -319.4 | 0 | 0 |
| 16 | `9824` `JCOM Co., Ltd.` | 278 | 744.8 | -466.8 | 278 | 744.2 |
| 17 | `16276` `OVH SAS` | 814 | 715.5 | 98.5 | 0 | 1.5 |
| 18 | `7522` `STNet, Incorporated` | 70 | 686.9 | -616.9 | 70 | 686.8 |
| 19 | `138384` `Rakuten Mobile Network, Inc.` | 144 | 650.9 | -506.9 | 141 | 649.6 |
| 20 | `45102` `Alibaba (US) Technology Co., Ltd.` | 186 | 649.9 | -463.9 | 186 | 649.9 |

###### ASN: 増えた順（12/17 − 比べる日の平均）（上位20件）

| 順 | キー | 12/17 | 比べる日の平均 | 差 | 12/17 ボット以外 | 比べる日 ボット以外 |
|---|---|---|---|---|---|---|
| 1 | `8075` `Microsoft Corporation` | 2,000 | 945.3 | 1,054.7 | 0 | 122.3 |
| 2 | `16509` `Amazon.com, Inc.` | 610 | 425.2 | 184.8 | 472 | 105 |
| 3 | `3462` `Data Communication Business Group` | 173 | 17.5 | 155.5 | 171 | 17.3 |
| 4 | `50673` `Serverius` | 170 | 39.3 | 130.7 | 0 | 0 |
| 5 | `16276` `OVH SAS` | 814 | 715.5 | 98.5 | 0 | 1.5 |
| 6 | `199524` `G-Core Labs S.A.` | 101 | 24.4 | 76.6 | 101 | 24.4 |
| 7 | `7552` `Viettel Group` | 73 | 5.8 | 67.2 | 73 | 5.8 |
| 8 | `134756` `CHINANET Nanjing Jishan IDC network` | 106 | 41.8 | 64.2 | 28 | 10.9 |
| 9 | `15943` `wilhelm.tel GmbH` | 120 | 57.1 | 62.9 | 0 | 0.2 |
| 10 | `52468` `UFINET PANAMA S.A.` | 64 | 10.3 | 53.7 | 64 | 10.3 |
| 11 | `17621` `China Unicom Shanghai network` | 65 | 15.5 | 49.5 | 65 | 15.5 |
| 12 | `56046` `China Mobile communications corporation` | 90 | 48.5 | 41.5 | 0 | 7.7 |
| 13 | `23033` `Wowrack.com` | 534 | 492.6 | 41.4 | 0 | 0 |
| 14 | `48090` `TECHOFF SRV LIMITED` | 76 | 40.5 | 35.5 | 76 | 35.8 |
| 15 | `3320` `Deutsche Telekom AG` | 80 | 48.6 | 31.4 | 0 | 5.4 |
| 16 | `35830` `Fast Servers (Pty) Ltd` | 31 | 0 | 31 | 31 | 0 |
| 17 | `43444` `Fast Servers (Pty) Ltd` | 31 | 0 | 31 | 31 | 0 |
| 18 | `4837` `CHINA UNICOM China169 Backbone` | 284 | 253 | 31 | 90 | 174.5 |
| 19 | `4811` `China Telecom (Group)` | 46 | 16.2 | 29.8 | 44 | 12.6 |
| 20 | `9416` `KBT` | 35 | 6.7 | 28.3 | 35 | 6.7 |

##### 国

12/17 の合計 22,383（種類 94、抜き取りの間隔の平均 1.01、limit 到達 False）/ 比べる日の1日平均 45,584.3（10日の種類 161、間隔 1.03、limit 到達 False）


###### 国: 12/17 の件数の多い順（上位20件）

| 順 | キー | 12/17 | 比べる日の平均 | 差 | 12/17 ボット以外 | 比べる日 ボット以外 |
|---|---|---|---|---|---|---|
| 1 | `US` | 8,843 | 13,688.9 | -4,845.9 | 1,148 | 3,537.6 |
| 2 | `JP` | 8,480 | 23,283.3 | -14,803.3 | 8,376 | 23,211.7 |
| 3 | `FR` | 839 | 536.7 | 302.3 | 35 | 37.7 |
| 4 | `CN` | 772 | 626 | 146 | 379 | 456.6 |
| 5 | `SG` | 568 | 1,494.6 | -926.6 | 436 | 994.8 |
| 6 | `TW` | 515 | 384.4 | 130.6 | 513 | 370.2 |
| 7 | `DE` | 299 | 1,222.1 | -923.1 | 81 | 161 |
| 8 | `NL` | 295 | 497.8 | -202.8 | 125 | 431.5 |
| 9 | `CO` | 264 | 83 | 181 | 264 | 83 |
| 10 | `AR` | 183 | 118.8 | 64.2 | 183 | 118.8 |
| 11 | `EC` | 175 | 36.7 | 138.3 | 175 | 36.7 |
| 12 | `BR` | 171 | 445.5 | -274.5 | 171 | 413.7 |
| 13 | `VE` | 111 | 36.9 | 74.1 | 111 | 36.9 |
| 14 | `VN` | 83 | 46.7 | 36.3 | 83 | 46.7 |
| 15 | `HK` | 82 | 341.3 | -259.3 | 82 | 341.1 |
| 16 | `FI` | 62 | 116.6 | -54.6 | 2 | 97.9 |
| 17 | `NO` | 59 | 249.4 | -190.4 | 0 | 0.1 |
| 18 | `GB` | 55 | 116.1 | -61.1 | 50 | 114.8 |
| 19 | `MX` | 47 | 63 | -16 | 45 | 63 |
| 20 | `IN` | 35 | 99.1 | -64.1 | 35 | 85.1 |

###### 国: 比べる日の平均の多い順（上位20件）

| 順 | キー | 12/17 | 比べる日の平均 | 差 | 12/17 ボット以外 | 比べる日 ボット以外 |
|---|---|---|---|---|---|---|
| 1 | `JP` | 8,480 | 23,283.3 | -14,803.3 | 8,376 | 23,211.7 |
| 2 | `US` | 8,843 | 13,688.9 | -4,845.9 | 1,148 | 3,537.6 |
| 3 | `SG` | 568 | 1,494.6 | -926.6 | 436 | 994.8 |
| 4 | `DE` | 299 | 1,222.1 | -923.1 | 81 | 161 |
| 5 | `BE` | 5 | 843.4 | -838.4 | 4 | 842.4 |
| 6 | `CN` | 772 | 626 | 146 | 379 | 456.6 |
| 7 | `FR` | 839 | 536.7 | 302.3 | 35 | 37.7 |
| 8 | `NL` | 295 | 497.8 | -202.8 | 125 | 431.5 |
| 9 | `BR` | 171 | 445.5 | -274.5 | 171 | 413.7 |
| 10 | `TW` | 515 | 384.4 | 130.6 | 513 | 370.2 |
| 11 | `HK` | 82 | 341.3 | -259.3 | 82 | 341.1 |
| 12 | `NO` | 59 | 249.4 | -190.4 | 0 | 0.1 |
| 13 | `RO` | 0 | 162.1 | -162.1 | 0 | 162.1 |
| 14 | `AR` | 183 | 118.8 | 64.2 | 183 | 118.8 |
| 15 | `FI` | 62 | 116.6 | -54.6 | 2 | 97.9 |
| 16 | `GB` | 55 | 116.1 | -61.1 | 50 | 114.8 |
| 17 | `IN` | 35 | 99.1 | -64.1 | 35 | 85.1 |
| 18 | `CO` | 264 | 83 | 181 | 264 | 83 |
| 19 | `ID` | 21 | 79.1 | -58.1 | 21 | 78.9 |
| 20 | `PK` | 9 | 78.5 | -69.5 | 9 | 78.5 |

###### 国: 増えた順（12/17 − 比べる日の平均）（上位20件）

| 順 | キー | 12/17 | 比べる日の平均 | 差 | 12/17 ボット以外 | 比べる日 ボット以外 |
|---|---|---|---|---|---|---|
| 1 | `FR` | 839 | 536.7 | 302.3 | 35 | 37.7 |
| 2 | `CO` | 264 | 83 | 181 | 264 | 83 |
| 3 | `CN` | 772 | 626 | 146 | 379 | 456.6 |
| 4 | `EC` | 175 | 36.7 | 138.3 | 175 | 36.7 |
| 5 | `TW` | 515 | 384.4 | 130.6 | 513 | 370.2 |
| 6 | `VE` | 111 | 36.9 | 74.1 | 111 | 36.9 |
| 7 | `AR` | 183 | 118.8 | 64.2 | 183 | 118.8 |
| 8 | `VN` | 83 | 46.7 | 36.3 | 83 | 46.7 |
| 9 | `BO` | 26 | 11 | 15 | 26 | 11 |
| 10 | `DO` | 19 | 6.2 | 12.8 | 19 | 6.2 |
| 11 | `GT` | 11 | 1.9 | 9.1 | 11 | 1.9 |
| 12 | `SV` | 10 | 0.9 | 9.1 | 10 | 0.9 |
| 13 | `CH` | 7 | 2.5 | 4.5 | 7 | 2.1 |
| 14 | `LY` | 3 | 1 | 2 | 3 | 1 |
| 15 | `CW` | 2 | 0 | 2 | 2 | 0 |
| 16 | `BA` | 3 | 1 | 2 | 3 | 1 |
| 17 | `MK` | 2 | 0.3 | 1.7 | 2 | 0.3 |
| 18 | `MG` | 2 | 0.4 | 1.6 | 2 | 0.4 |
| 19 | `IE` | 11 | 9.4 | 1.6 | 8 | 7.8 |
| 20 | `JO` | 3 | 1.5 | 1.5 | 3 | 1.5 |

##### パス

12/17 の合計 22,383（種類 4008、抜き取りの間隔の平均 1.01、limit 到達 False）/ 比べる日の1日平均 45,300.5（10日の種類 12138、間隔 1.03、limit 到達 True）


###### パス: 12/17 の件数の多い順（上位20件）

| 順 | キー | 12/17 | 比べる日の平均 | 差 | 12/17 ボット以外 | 比べる日 ボット以外 |
|---|---|---|---|---|---|---|
| 1 | `/style.min.css` | 1,406 | 3,141.6 | -1,735.6 | 1,189 | 2,861.1 |
| 2 | `/navbar.js` | 1,330 | 3,215 | -1,885 | 1,111 | 2,920.5 |
| 3 | `/assets/nav.js` | 1,318 | 3,223.8 | -1,905.8 | 1,102 | 2,933.8 |
| 4 | `/saikyo/vs/` | 951 | 515.4 | 435.6 | 159 | 58.1 |
| 5 | `/assets/search_match.js` | 950 | 2,067.3 | -1,117.3 | 788 | 1,982.9 |
| 6 | `/assets/photo.js` | 795 | 1,053.6 | -258.6 | 687 | 1,018.5 |
| 7 | `/assets/league.js` | 769 | 1,909.9 | -1,140.9 | 656 | 1,845.4 |
| 8 | `/houou/players/` | 714 | 1,144.8 | -430.8 | 260 | 668.4 |
| 9 | `/assets/suggest.js` | 601 | 809.6 | -208.6 | 482 | 771.4 |
| 10 | `/` | 522 | 582.6 | -60.6 | 452 | 490.6 |
| 11 | `/live/` | 482 | 1,364 | -882 | 95 | 575.1 |
| 12 | `/assets/pro.js` | 389 | 1,016.6 | -627.6 | 333 | 974.8 |
| 13 | `/saikyo/players/` | 377 | 479.1 | -102.1 | 222 | 290.3 |
| 14 | `/favicon.ico` | 362 | 749.9 | -387.9 | 355 | 565.2 |
| 15 | `/ouka/players/` | 312 | 376.6 | -64.6 | 42 | 122.5 |
| 16 | `/assets/saikyo.js` | 299 | 644.7 | -345.7 | 251 | 613.4 |
| 17 | `/ouka/leagues/` | 289 | 98.2 | 190.8 | 1 | 0.6 |
| 18 | `/robots.txt` | 248 | 207.2 | 40.8 | 48 | 30.8 |
| 19 | `/pro/` | 241 | 851.8 | -610.8 | 178 | 624.1 |
| 20 | `/pro/search.json` | 156 | 370.9 | -214.9 | 136 | 357.2 |

###### パス: 比べる日の平均の多い順（上位20件）

| 順 | キー | 12/17 | 比べる日の平均 | 差 | 12/17 ボット以外 | 比べる日 ボット以外 |
|---|---|---|---|---|---|---|
| 1 | `/assets/nav.js` | 1,318 | 3,223.8 | -1,905.8 | 1,102 | 2,933.8 |
| 2 | `/navbar.js` | 1,330 | 3,215 | -1,885 | 1,111 | 2,920.5 |
| 3 | `/style.min.css` | 1,406 | 3,141.6 | -1,735.6 | 1,189 | 2,861.1 |
| 4 | `/assets/search_match.js` | 950 | 2,067.3 | -1,117.3 | 788 | 1,982.9 |
| 5 | `/assets/league.js` | 769 | 1,909.9 | -1,140.9 | 656 | 1,845.4 |
| 6 | `/live/` | 482 | 1,364 | -882 | 95 | 575.1 |
| 7 | `/houou/players/` | 714 | 1,144.8 | -430.8 | 260 | 668.4 |
| 8 | `/assets/photo.js` | 795 | 1,053.6 | -258.6 | 687 | 1,018.5 |
| 9 | `/assets/pro.js` | 389 | 1,016.6 | -627.6 | 333 | 974.8 |
| 10 | `/pro/` | 241 | 851.8 | -610.8 | 178 | 624.1 |
| 11 | `/assets/suggest.js` | 601 | 809.6 | -208.6 | 482 | 771.4 |
| 12 | `/favicon.ico` | 362 | 749.9 | -387.9 | 355 | 565.2 |
| 13 | `/assets/saikyo.js` | 299 | 644.7 | -345.7 | 251 | 613.4 |
| 14 | `/` | 522 | 582.6 | -60.6 | 452 | 490.6 |
| 15 | `/saikyo/vs/` | 951 | 515.4 | 435.6 | 159 | 58.1 |
| 16 | `/saikyo/players/` | 377 | 479.1 | -102.1 | 222 | 290.3 |
| 17 | `/style.css` | 3 | 459.7 | -456.7 | 3 | 451.9 |
| 18 | `/pro/marks.json` | 0 | 446.4 | -446.4 | 0 | 288.9 |
| 19 | `/ouka/players/` | 312 | 376.6 | -64.6 | 42 | 122.5 |
| 20 | `/pro/search.json` | 156 | 370.9 | -214.9 | 136 | 357.2 |

###### パス: 増えた順（12/17 − 比べる日の平均）（上位20件）

| 順 | キー | 12/17 | 比べる日の平均 | 差 | 12/17 ボット以外 | 比べる日 ボット以外 |
|---|---|---|---|---|---|---|
| 1 | `/saikyo/vs/` | 951 | 515.4 | 435.6 | 159 | 58.1 |
| 2 | `/ouka/leagues/` | 289 | 98.2 | 190.8 | 1 | 0.6 |
| 3 | `/ouka_leagues.html` | 137 | 58.9 | 78.1 | 0 | 0.1 |
| 4 | `/robots.txt` | 248 | 207.2 | 40.8 | 48 | 30.8 |
| 5 | `/top/updates.json` | 46 | 28.7 | 17.3 | 40 | 27.8 |
| 6 | 伏せた1件（/pro/ の選手のページ） | 22 | 5.5 | 16.5 | 16 | 3.8 |
| 7 | `/title/jwrc/` | 16 | 3.2 | 12.8 | 9 | 1.5 |
| 8 | `/live/ouka/` | 15 | 2.2 | 12.8 | 9 | 0.8 |
| 9 | `/saikyo/2021/20211023-s2.html` | 14 | 1.5 | 12.5 | 1 | 0.2 |
| 10 | `/title/judan/40.html` | 13 | 2.5 | 10.5 | 13 | 1.2 |
| 11 | 伏せた1件（/houou/results/ の選手の JSON） | 11 | 1 | 10 | 11 | 0.6 |
| 12 | `/title/years.json` | 19 | 9.6 | 9.4 | 0 | 2.1 |
| 13 | `/saikyo/2025/20251213-s1-a.html` | 11 | 1.8 | 9.2 | 1 | 0.4 |
| 14 | 伏せた1件（/pro/ の選手のページ） | 15 | 6.6 | 8.4 | 12 | 4.8 |
| 15 | `/.well-known/assetlinks.json` | 14 | 5.6 | 8.4 | 14 | 5.6 |
| 16 | 伏せた1件（/pro/ の選手の plans.ics） | 18 | 10 | 8 | 18 | 10 |
| 17 | `/wayhome/bD_I1lc9uZE.html` | 13 | 5.4 | 7.6 | 2 | 3.6 |
| 18 | 伏せた1件（/pro/ の選手の plans.ics） | 87 | 79.5 | 7.5 | 87 | 79.5 |
| 19 | `/wrcr/ranking/pass-rate/` | 15 | 8 | 7 | 0 | 2.1 |
| 20 | `/sitemap-pages.xml` | 15 | 8.7 | 6.3 | 2 | 2.5 |

##### edgeResponseStatus

12/17 の合計 22,383（種類 8、抜き取りの間隔の平均 1.01、limit 到達 False）/ 比べる日の1日平均 45,584.3（10日の種類 12、間隔 1.03、limit 到達 False）


###### edgeResponseStatus: 12/17 の件数の多い順（上位20件）

| 順 | キー | 12/17 | 比べる日の平均 | 差 | 12/17 ボット以外 | 比べる日 ボット以外 |
|---|---|---|---|---|---|---|
| 1 | `200` | 16,995 | 26,923.9 | -9,928.9 | 7,946 | 15,969.9 |
| 2 | `304` | 4,209 | 13,365.3 | -9,156.3 | 4,143 | 13,264 |
| 3 | `301` | 791 | 2,286.2 | -1,495.2 | 352 | 1,057.3 |
| 4 | `404` | 281 | 1,731.9 | -1,450.9 | 182 | 1,196.8 |
| 5 | `308` | 46 | 382.9 | -336.9 | 41 | 373.6 |
| 6 | `403` | 34 | 333.2 | -299.2 | 34 | 322.8 |
| 7 | `307` | 18 | 31.1 | -13.1 | 18 | 30.7 |
| 8 | `429` | 9 | 429.7 | -420.7 | 2 | 371.9 |

###### edgeResponseStatus: 比べる日の平均の多い順（上位20件）

| 順 | キー | 12/17 | 比べる日の平均 | 差 | 12/17 ボット以外 | 比べる日 ボット以外 |
|---|---|---|---|---|---|---|
| 1 | `200` | 16,995 | 26,923.9 | -9,928.9 | 7,946 | 15,969.9 |
| 2 | `304` | 4,209 | 13,365.3 | -9,156.3 | 4,143 | 13,264 |
| 3 | `301` | 791 | 2,286.2 | -1,495.2 | 352 | 1,057.3 |
| 4 | `404` | 281 | 1,731.9 | -1,450.9 | 182 | 1,196.8 |
| 5 | `429` | 9 | 429.7 | -420.7 | 2 | 371.9 |
| 6 | `308` | 46 | 382.9 | -336.9 | 41 | 373.6 |
| 7 | `403` | 34 | 333.2 | -299.2 | 34 | 322.8 |
| 8 | `204` | 0 | 89.5 | -89.5 | 0 | 89.5 |
| 9 | `307` | 18 | 31.1 | -13.1 | 18 | 30.7 |
| 10 | `499` | 0 | 9.1 | -9.1 | 0 | 8.1 |
| 11 | `405` | 0 | 1.4 | -1.4 | 0 | 1.4 |
| 12 | `500` | 0 | 0.1 | -0.1 | 0 | 0 |

###### edgeResponseStatus: 増えた順（12/17 − 比べる日の平均）（上位20件）

| 順 | キー | 12/17 | 比べる日の平均 | 差 | 12/17 ボット以外 | 比べる日 ボット以外 |
|---|---|---|---|---|---|---|
| 1 | `500` | 0 | 0.1 | -0.1 | 0 | 0 |
| 2 | `405` | 0 | 1.4 | -1.4 | 0 | 1.4 |
| 3 | `499` | 0 | 9.1 | -9.1 | 0 | 8.1 |
| 4 | `307` | 18 | 31.1 | -13.1 | 18 | 30.7 |
| 5 | `204` | 0 | 89.5 | -89.5 | 0 | 89.5 |
| 6 | `403` | 34 | 333.2 | -299.2 | 34 | 322.8 |
| 7 | `308` | 46 | 382.9 | -336.9 | 41 | 373.6 |
| 8 | `429` | 9 | 429.7 | -420.7 | 2 | 371.9 |
| 9 | `404` | 281 | 1,731.9 | -1,450.9 | 182 | 1,196.8 |
| 10 | `301` | 791 | 2,286.2 | -1,495.2 | 352 | 1,057.3 |
| 11 | `304` | 4,209 | 13,365.3 | -9,156.3 | 4,143 | 13,264 |
| 12 | `200` | 16,995 | 26,923.9 | -9,928.9 | 7,946 | 15,969.9 |

##### verifiedBotCategory

12/17 の合計 22,383（種類 12、抜き取りの間隔の平均 1.01、limit 到達 False）/ 比べる日の1日平均 45,584.3（10日の種類 13、間隔 1.03、limit 到達 False）


###### verifiedBotCategory: 12/17 の件数の多い順（上位20件）

| 順 | キー | 12/17 | 比べる日の平均 | 差 | 12/17 ボット以外 | 比べる日 ボット以外 |
|---|---|---|---|---|---|---|
| 1 | `` | 12,764 | 32,776.6 | -20,012.6 | 11,743 | 31,278.6 |
| 2 | `AI Crawler` | 3,385 | 2,809.2 | 575.8 | 0 | 0.3 |
| 3 | `Search Engine Crawler` | 2,442 | 1,892.9 | 549.1 | 0 | 1.5 |
| 4 | `Search Engine Optimization` | 2,295 | 3,057.5 | -762.5 | 14 | 4.8 |
| 5 | `Accessibility` | 434 | 752.7 | -318.7 | 434 | 752.7 |
| 6 | `AI Search` | 418 | 3,296.3 | -2,878.3 | 0 | 0 |
| 7 | `Page Preview` | 360 | 621.5 | -261.5 | 325 | 336.2 |
| 8 | `Feed Fetcher` | 175 | 151.2 | 23.8 | 175 | 151.2 |
| 9 | `AI Assistant` | 65 | 51.8 | 13.2 | 0 | 2.6 |
| 10 | `Security` | 25 | 155.4 | -130.4 | 25 | 155.4 |
| 11 | `Advertising & Marketing` | 18 | 14.1 | 3.9 | 0 | 1.4 |
| 12 | `Social Media Marketing` | 2 | 1.3 | 0.7 | 2 | 1.3 |

###### verifiedBotCategory: 比べる日の平均の多い順（上位20件）

| 順 | キー | 12/17 | 比べる日の平均 | 差 | 12/17 ボット以外 | 比べる日 ボット以外 |
|---|---|---|---|---|---|---|
| 1 | `` | 12,764 | 32,776.6 | -20,012.6 | 11,743 | 31,278.6 |
| 2 | `AI Search` | 418 | 3,296.3 | -2,878.3 | 0 | 0 |
| 3 | `Search Engine Optimization` | 2,295 | 3,057.5 | -762.5 | 14 | 4.8 |
| 4 | `AI Crawler` | 3,385 | 2,809.2 | 575.8 | 0 | 0.3 |
| 5 | `Search Engine Crawler` | 2,442 | 1,892.9 | 549.1 | 0 | 1.5 |
| 6 | `Accessibility` | 434 | 752.7 | -318.7 | 434 | 752.7 |
| 7 | `Page Preview` | 360 | 621.5 | -261.5 | 325 | 336.2 |
| 8 | `Security` | 25 | 155.4 | -130.4 | 25 | 155.4 |
| 9 | `Feed Fetcher` | 175 | 151.2 | 23.8 | 175 | 151.2 |
| 10 | `AI Assistant` | 65 | 51.8 | 13.2 | 0 | 2.6 |
| 11 | `Advertising & Marketing` | 18 | 14.1 | 3.9 | 0 | 1.4 |
| 12 | `Monitoring & Analytics` | 0 | 3.8 | -3.8 | 0 | 0 |
| 13 | `Social Media Marketing` | 2 | 1.3 | 0.7 | 2 | 1.3 |

###### verifiedBotCategory: 増えた順（12/17 − 比べる日の平均）（上位20件）

| 順 | キー | 12/17 | 比べる日の平均 | 差 | 12/17 ボット以外 | 比べる日 ボット以外 |
|---|---|---|---|---|---|---|
| 1 | `AI Crawler` | 3,385 | 2,809.2 | 575.8 | 0 | 0.3 |
| 2 | `Search Engine Crawler` | 2,442 | 1,892.9 | 549.1 | 0 | 1.5 |
| 3 | `Feed Fetcher` | 175 | 151.2 | 23.8 | 175 | 151.2 |
| 4 | `AI Assistant` | 65 | 51.8 | 13.2 | 0 | 2.6 |
| 5 | `Advertising & Marketing` | 18 | 14.1 | 3.9 | 0 | 1.4 |
| 6 | `Social Media Marketing` | 2 | 1.3 | 0.7 | 2 | 1.3 |
| 7 | `Monitoring & Analytics` | 0 | 3.8 | -3.8 | 0 | 0 |
| 8 | `Security` | 25 | 155.4 | -130.4 | 25 | 155.4 |
| 9 | `Page Preview` | 360 | 621.5 | -261.5 | 325 | 336.2 |
| 10 | `Accessibility` | 434 | 752.7 | -318.7 | 434 | 752.7 |
| 11 | `Search Engine Optimization` | 2,295 | 3,057.5 | -762.5 | 14 | 4.8 |
| 12 | `AI Search` | 418 | 3,296.3 | -2,878.3 | 0 | 0 |
| 13 | `` | 12,764 | 32,776.6 | -20,012.6 | 11,743 | 31,278.6 |

##### requestSource

12/17 の合計 22,383（種類 2、抜き取りの間隔の平均 1.01、limit 到達 False）/ 比べる日の1日平均 45,584.3（10日の種類 2、間隔 1.03、limit 到達 False）


###### requestSource: 12/17 の件数の多い順（上位20件）

| 順 | キー | 12/17 | 比べる日の平均 | 差 | 12/17 ボット以外 | 比べる日 ボット以外 |
|---|---|---|---|---|---|---|
| 1 | `eyeball` | 22,381 | 45,582.9 | -23,201.9 | 12,716 | 32,685.1 |
| 2 | `edgeWorkerFetch` | 2 | 1.4 | 0.6 | 2 | 0.9 |

###### requestSource: 比べる日の平均の多い順（上位20件）

| 順 | キー | 12/17 | 比べる日の平均 | 差 | 12/17 ボット以外 | 比べる日 ボット以外 |
|---|---|---|---|---|---|---|
| 1 | `eyeball` | 22,381 | 45,582.9 | -23,201.9 | 12,716 | 32,685.1 |
| 2 | `edgeWorkerFetch` | 2 | 1.4 | 0.6 | 2 | 0.9 |

###### requestSource: 増えた順（12/17 − 比べる日の平均）（上位20件）

| 順 | キー | 12/17 | 比べる日の平均 | 差 | 12/17 ボット以外 | 比べる日 ボット以外 |
|---|---|---|---|---|---|---|
| 1 | `edgeWorkerFetch` | 2 | 1.4 | 0.6 | 2 | 0.9 |
| 2 | `eyeball` | 22,381 | 45,582.9 | -23,201.9 | 12,716 | 32,685.1 |

##### botManagementDecision

12/17 の合計 22,383（種類 5、抜き取りの間隔の平均 1.01、limit 到達 False）/ 比べる日の1日平均 45,584.3（10日の種類 5、間隔 1.03、limit 到達 False）


###### botManagementDecision: 12/17 の件数の多い順（上位20件）

| 順 | キー | 12/17 | 比べる日の平均 | 差 | 12/17 ボット以外 | 比べる日 ボット以外 |
|---|---|---|---|---|---|---|
| 1 | `verified_bot` | 9,589 | 12,649 | -3,060 | 949 | 1,254.8 |
| 2 | `likely_human` | 7,729 | 22,981.1 | -15,252.1 | 7,693 | 22,949 |
| 3 | `likely_automated` | 3,765 | 5,970.8 | -2,205.8 | 3,378 | 5,713 |
| 4 | `automated` | 1,252 | 3,598.5 | -2,346.5 | 655 | 2,393.9 |
| 5 | `other` | 48 | 384.9 | -336.9 | 43 | 375.3 |

###### botManagementDecision: 比べる日の平均の多い順（上位20件）

| 順 | キー | 12/17 | 比べる日の平均 | 差 | 12/17 ボット以外 | 比べる日 ボット以外 |
|---|---|---|---|---|---|---|
| 1 | `likely_human` | 7,729 | 22,981.1 | -15,252.1 | 7,693 | 22,949 |
| 2 | `verified_bot` | 9,589 | 12,649 | -3,060 | 949 | 1,254.8 |
| 3 | `likely_automated` | 3,765 | 5,970.8 | -2,205.8 | 3,378 | 5,713 |
| 4 | `automated` | 1,252 | 3,598.5 | -2,346.5 | 655 | 2,393.9 |
| 5 | `other` | 48 | 384.9 | -336.9 | 43 | 375.3 |

###### botManagementDecision: 増えた順（12/17 − 比べる日の平均）（上位20件）

| 順 | キー | 12/17 | 比べる日の平均 | 差 | 12/17 ボット以外 | 比べる日 ボット以外 |
|---|---|---|---|---|---|---|
| 1 | `other` | 48 | 384.9 | -336.9 | 43 | 375.3 |
| 2 | `likely_automated` | 3,765 | 5,970.8 | -2,205.8 | 3,378 | 5,713 |
| 3 | `automated` | 1,252 | 3,598.5 | -2,346.5 | 655 | 2,393.9 |
| 4 | `verified_bot` | 9,589 | 12,649 | -3,060 | 949 | 1,254.8 |
| 5 | `likely_human` | 7,729 | 22,981.1 | -15,252.1 | 7,693 | 22,949 |

##### clientDeviceType

12/17 の合計 22,383（種類 3、抜き取りの間隔の平均 1.01、limit 到達 False）/ 比べる日の1日平均 45,584.3（10日の種類 3、間隔 1.03、limit 到達 False）


###### clientDeviceType: 12/17 の件数の多い順（上位20件）

| 順 | キー | 12/17 | 比べる日の平均 | 差 | 12/17 ボット以外 | 比べる日 ボット以外 |
|---|---|---|---|---|---|---|
| 1 | `desktop` | 14,326 | 23,274.1 | -8,948.1 | 5,566 | 11,189.5 |
| 2 | `mobile` | 7,998 | 22,000.3 | -14,002.3 | 7,093 | 21,187.4 |
| 3 | `tablet` | 59 | 309.9 | -250.9 | 59 | 309.1 |

###### clientDeviceType: 比べる日の平均の多い順（上位20件）

| 順 | キー | 12/17 | 比べる日の平均 | 差 | 12/17 ボット以外 | 比べる日 ボット以外 |
|---|---|---|---|---|---|---|
| 1 | `desktop` | 14,326 | 23,274.1 | -8,948.1 | 5,566 | 11,189.5 |
| 2 | `mobile` | 7,998 | 22,000.3 | -14,002.3 | 7,093 | 21,187.4 |
| 3 | `tablet` | 59 | 309.9 | -250.9 | 59 | 309.1 |

###### clientDeviceType: 増えた順（12/17 − 比べる日の平均）（上位20件）

| 順 | キー | 12/17 | 比べる日の平均 | 差 | 12/17 ボット以外 | 比べる日 ボット以外 |
|---|---|---|---|---|---|---|
| 1 | `tablet` | 59 | 309.9 | -250.9 | 59 | 309.1 |
| 2 | `desktop` | 14,326 | 23,274.1 | -8,948.1 | 5,566 | 11,189.5 |
| 3 | `mobile` | 7,998 | 22,000.3 | -14,002.3 | 7,093 | 21,187.4 |

##### securityAction

12/17 の合計 22,383（種類 3、抜き取りの間隔の平均 1.01、limit 到達 False）/ 比べる日の1日平均 45,584.3（10日の種類 4、間隔 1.03、limit 到達 False）


###### securityAction: 12/17 の件数の多い順（上位20件）

| 順 | キー | 12/17 | 比べる日の平均 | 差 | 12/17 ボット以外 | 比べる日 ボット以外 |
|---|---|---|---|---|---|---|
| 1 | `unknown` | 22,340 | 44,820.9 | -22,480.9 | 12,682 | 31,990.8 |
| 2 | `block` | 34 | 333.2 | -299.2 | 34 | 322.8 |
| 3 | `managed_challenge` | 9 | 429.7 | -420.7 | 2 | 371.9 |

###### securityAction: 比べる日の平均の多い順（上位20件）

| 順 | キー | 12/17 | 比べる日の平均 | 差 | 12/17 ボット以外 | 比べる日 ボット以外 |
|---|---|---|---|---|---|---|
| 1 | `unknown` | 22,340 | 44,820.9 | -22,480.9 | 12,682 | 31,990.8 |
| 2 | `managed_challenge` | 9 | 429.7 | -420.7 | 2 | 371.9 |
| 3 | `block` | 34 | 333.2 | -299.2 | 34 | 322.8 |
| 4 | `log` | 0 | 0.5 | -0.5 | 0 | 0.5 |

###### securityAction: 増えた順（12/17 − 比べる日の平均）（上位20件）

| 順 | キー | 12/17 | 比べる日の平均 | 差 | 12/17 ボット以外 | 比べる日 ボット以外 |
|---|---|---|---|---|---|---|
| 1 | `log` | 0 | 0.5 | -0.5 | 0 | 0.5 |
| 2 | `block` | 34 | 333.2 | -299.2 | 34 | 322.8 |
| 3 | `managed_challenge` | 9 | 429.7 | -420.7 | 2 | 371.9 |
| 4 | `unknown` | 22,340 | 44,820.9 | -22,480.9 | 12,682 | 31,990.8 |

##### securitySource

12/17 の合計 22,383（種類 4、抜き取りの間隔の平均 1.01、limit 到達 False）/ 比べる日の1日平均 45,584.3（10日の種類 5、間隔 1.03、limit 到達 False）


###### securitySource: 12/17 の件数の多い順（上位20件）

| 順 | キー | 12/17 | 比べる日の平均 | 差 | 12/17 ボット以外 | 比べる日 ボット以外 |
|---|---|---|---|---|---|---|
| 1 | `unknown` | 22,340 | 44,820.9 | -22,480.9 | 12,682 | 31,990.8 |
| 2 | `firewallManaged` | 26 | 310.9 | -284.9 | 26 | 305.8 |
| 3 | `ratelimit` | 9 | 429.7 | -420.7 | 2 | 371.9 |
| 4 | `firewallCustom` | 8 | 17.8 | -9.8 | 8 | 17.5 |

###### securitySource: 比べる日の平均の多い順（上位20件）

| 順 | キー | 12/17 | 比べる日の平均 | 差 | 12/17 ボット以外 | 比べる日 ボット以外 |
|---|---|---|---|---|---|---|
| 1 | `unknown` | 22,340 | 44,820.9 | -22,480.9 | 12,682 | 31,990.8 |
| 2 | `ratelimit` | 9 | 429.7 | -420.7 | 2 | 371.9 |
| 3 | `firewallManaged` | 26 | 310.9 | -284.9 | 26 | 305.8 |
| 4 | `firewallCustom` | 8 | 17.8 | -9.8 | 8 | 17.5 |
| 5 | `bic` | 0 | 5 | -5 | 0 | 0 |

###### securitySource: 増えた順（12/17 − 比べる日の平均）（上位20件）

| 順 | キー | 12/17 | 比べる日の平均 | 差 | 12/17 ボット以外 | 比べる日 ボット以外 |
|---|---|---|---|---|---|---|
| 1 | `bic` | 0 | 5 | -5 | 0 | 0 |
| 2 | `firewallCustom` | 8 | 17.8 | -9.8 | 8 | 17.5 |
| 3 | `firewallManaged` | 26 | 310.9 | -284.9 | 26 | 305.8 |
| 4 | `ratelimit` | 9 | 429.7 | -420.7 | 2 | 371.9 |
| 5 | `unknown` | 22,340 | 44,820.9 | -22,480.9 | 12,682 | 31,990.8 |

##### clientRequestHTTPHost

12/17 の合計 22,383（種類 2、抜き取りの間隔の平均 1.01、limit 到達 False）/ 比べる日の1日平均 45,584.3（10日の種類 9、間隔 1.03、limit 到達 False）


###### clientRequestHTTPHost: 12/17 の件数の多い順（上位20件）

| 順 | キー | 12/17 | 比べる日の平均 | 差 | 12/17 ボット以外 | 比べる日 ボット以外 |
|---|---|---|---|---|---|---|
| 1 | `ryoei.pro` | 22,288 | 45,181.5 | -22,893.5 | 12,628 | 32,294.7 |
| 2 | `www.ryoei.pro` | 95 | 400.6 | -305.6 | 90 | 390.1 |

###### clientRequestHTTPHost: 比べる日の平均の多い順（上位20件）

| 順 | キー | 12/17 | 比べる日の平均 | 差 | 12/17 ボット以外 | 比べる日 ボット以外 |
|---|---|---|---|---|---|---|
| 1 | `ryoei.pro` | 22,288 | 45,181.5 | -22,893.5 | 12,628 | 32,294.7 |
| 2 | `www.ryoei.pro` | 95 | 400.6 | -305.6 | 90 | 390.1 |
| 3 | `ryoei.pro:80` | 0 | 0.6 | -0.6 | 0 | 0 |
| 4 | `ryoei.pro:443` | 0 | 0.6 | -0.6 | 0 | 0.6 |
| 5 | `ryoei.pro:8443` | 0 | 0.5 | -0.5 | 0 | 0.4 |
| 6 | `ryoei.pro:8080` | 0 | 0.2 | -0.2 | 0 | 0.2 |
| 7 | `ryoei.pro:2083` | 0 | 0.1 | -0.1 | 0 | 0 |
| 8 | `www.ryoei.pro:2083` | 0 | 0.1 | -0.1 | 0 | 0 |
| 9 | `www.ryoei.pro:8443` | 0 | 0.1 | -0.1 | 0 | 0 |

###### clientRequestHTTPHost: 増えた順（12/17 − 比べる日の平均）（上位20件）

| 順 | キー | 12/17 | 比べる日の平均 | 差 | 12/17 ボット以外 | 比べる日 ボット以外 |
|---|---|---|---|---|---|---|
| 1 | `www.ryoei.pro:8443` | 0 | 0.1 | -0.1 | 0 | 0 |
| 2 | `www.ryoei.pro:2083` | 0 | 0.1 | -0.1 | 0 | 0 |
| 3 | `ryoei.pro:2083` | 0 | 0.1 | -0.1 | 0 | 0 |
| 4 | `ryoei.pro:8080` | 0 | 0.2 | -0.2 | 0 | 0.2 |
| 5 | `ryoei.pro:8443` | 0 | 0.5 | -0.5 | 0 | 0.4 |
| 6 | `ryoei.pro:80` | 0 | 0.6 | -0.6 | 0 | 0 |
| 7 | `ryoei.pro:443` | 0 | 0.6 | -0.6 | 0 | 0.6 |
| 8 | `www.ryoei.pro` | 95 | 400.6 | -305.6 | 90 | 390.1 |
| 9 | `ryoei.pro` | 22,288 | 45,181.5 | -22,893.5 | 12,628 | 32,294.7 |

#### 403・429 の送信元（mj-internal を除く）


##### 403・429 の ASN と状態コード

12/17 の合計 43（種類 9、抜き取りの間隔の平均 1.0、limit 到達 False）/ 比べる日の1日平均 762.9（10日の種類 65、間隔 1.33、limit 到達 False）


###### 403・429 の ASN と状態コード: 12/17 の件数の多い順（上位20件）

| 順 | キー | 12/17 | 比べる日の平均 | 差 |
|---|---|---|---|---|
| 1 | `48090` `TECHOFF SRV LIMITED` `403` | 15 | 7.8 | 7.2 |
| 2 | `197170` `TechTies Inc.` `403` | 10 | 6.3 | 3.7 |
| 3 | `14618` `Amazon.com, Inc.` `429` | 7 | 10.2 | -3.2 |
| 4 | `403005` `Blatant Technologies, LLC` `403` | 6 | 0.6 | 5.4 |
| 5 | `24186` `RailTel Corporation of India Ltd` `403` | 1 | 0.4 | 0.6 |
| 6 | `21769` `Colocation America Corporation` `403` | 1 | 0 | 1 |
| 7 | `35830` `Fast Servers (Pty) Ltd` `429` | 1 | 0 | 1 |
| 8 | `149829` `Wide Communications` `403` | 1 | 0 | 1 |
| 9 | `43444` `Fast Servers (Pty) Ltd` `429` | 1 | 0 | 1 |

###### 403・429 の ASN と状態コード: 比べる日の平均の多い順（上位20件）

| 順 | キー | 12/17 | 比べる日の平均 | 差 |
|---|---|---|---|---|
| 1 | `396982` `Google LLC` `403` | 0 | 234 | -234 |
| 2 | `208137` `Feo Prest SRL` `429` | 0 | 185.7 | -185.7 |
| 3 | `402944` `Andelis AI` `429` | 0 | 98.2 | -98.2 |
| 4 | `43515` `Google Ireland Limited` `429` | 0 | 48.7 | -48.7 |
| 5 | `31898` `Oracle Corporation` `429` | 0 | 35.2 | -35.2 |
| 6 | `132203` `Tencent Building, Kejizhongyi Avenue` `403` | 0 | 26 | -26 |
| 7 | `14061` `DigitalOcean, LLC` `429` | 0 | 16.1 | -16.1 |
| 8 | `16509` `Amazon.com, Inc.` `403` | 0 | 13.9 | -13.9 |
| 9 | `14618` `Amazon.com, Inc.` `429` | 7 | 10.2 | -3.2 |
| 10 | `47890` `UNMANAGED LTD` `403` | 0 | 10.1 | -10.1 |
| 11 | `25369` `Hydra Communications Ltd` `429` | 0 | 8.7 | -8.7 |
| 12 | `48090` `TECHOFF SRV LIMITED` `403` | 15 | 7.8 | 7.2 |
| 13 | `212238` `Datacamp Limited` `429` | 0 | 7 | -7 |
| 14 | `197170` `TechTies Inc.` `403` | 10 | 6.3 | 3.7 |
| 15 | `16509` `Amazon.com, Inc.` `429` | 0 | 5.3 | -5.3 |
| 16 | `47890` `UNMANAGED LTD` `429` | 0 | 4.6 | -4.6 |
| 17 | 伏せた1件（個人名の ASN） `403` | 0 | 4.1 | -4.1 |
| 18 | `14061` `DigitalOcean, LLC` `403` | 0 | 3.9 | -3.9 |
| 19 | `13335` `Cloudflare, Inc.` `403` | 0 | 3.7 | -3.7 |
| 20 | `2516` `KDDI CORPORATION` `403` | 0 | 3.3 | -3.3 |

###### 403・429 の ASN と状態コード: 増えた順（12/17 − 比べる日の平均）（上位20件）

| 順 | キー | 12/17 | 比べる日の平均 | 差 |
|---|---|---|---|---|
| 1 | `48090` `TECHOFF SRV LIMITED` `403` | 15 | 7.8 | 7.2 |
| 2 | `403005` `Blatant Technologies, LLC` `403` | 6 | 0.6 | 5.4 |
| 3 | `197170` `TechTies Inc.` `403` | 10 | 6.3 | 3.7 |
| 4 | `35830` `Fast Servers (Pty) Ltd` `429` | 1 | 0 | 1 |
| 5 | `149829` `Wide Communications` `403` | 1 | 0 | 1 |
| 6 | `21769` `Colocation America Corporation` `403` | 1 | 0 | 1 |
| 7 | `43444` `Fast Servers (Pty) Ltd` `429` | 1 | 0 | 1 |
| 8 | `24186` `RailTel Corporation of India Ltd` `403` | 1 | 0.4 | 0.6 |
| 9 | `9299` `Philippine Long Distance Telephone Company` `403` | 0 | 0.1 | -0.1 |
| 10 | `138296` `Juweriyah Networks Private Limited` `403` | 0 | 0.1 | -0.1 |
| 11 | `133007` `UCN CABLE NETWORK PVT. LTD` `403` | 0 | 0.1 | -0.1 |
| 12 | `213388` `IIC RAIL LIMITED` `403` | 0 | 0.1 | -0.1 |
| 13 | `62240` `Clouvider Limited` `403` | 0 | 0.1 | -0.1 |
| 14 | `38136` `Akari Networks` `403` | 0 | 0.1 | -0.1 |
| 15 | `24309` `Atria Convergence Technologies Pvt. Ltd. Broadband Internet Service Provider INDIA` `403` | 0 | 0.1 | -0.1 |
| 16 | `17882` `Univision LLC` `403` | 0 | 0.1 | -0.1 |
| 17 | `211680` `NSEC - Sistemas Informaticos, S.A.` `403` | 0 | 0.1 | -0.1 |
| 18 | `52398` `Digicel Suriname NV` `403` | 0 | 0.1 | -0.1 |
| 19 | `21859` `Zenlayer Inc` `403` | 0 | 0.1 | -0.1 |
| 20 | `17451` `BIZNET NETWORKS` `403` | 0 | 0.1 | -0.1 |

##### 403・429 のパス

12/17 の合計 43（種類 28、抜き取りの間隔の平均 1.0、limit 到達 False）/ 比べる日の1日平均 762.9（10日の種類 1848、間隔 1.33、limit 到達 False）


###### 403・429 のパス: 12/17 の件数の多い順（上位20件）

| 順 | キー | 12/17 | 比べる日の平均 | 差 |
|---|---|---|---|---|
| 1 | `/houou/players/` `429` | 7 | 18 | -11 |
| 2 | `/wp-content/themes/seotheme/db.php` `403` | 4 | 3.8 | 0.2 |
| 3 | `/xmlrpc.php` `403` | 2 | 2.9 | -0.9 |
| 4 | `/ALFA_DATA/alfacgiapi/perl.alfa` `403` | 2 | 1.9 | 0.1 |
| 5 | `/wp-plain.php` `403` | 2 | 1.9 | 0.1 |
| 6 | `/sftp-config.json` `403` | 2 | 0.9 | 1.1 |
| 7 | `/` `403` | 2 | 7.4 | -5.4 |
| 8 | `/alfacgiapi/perl.alfa` `403` | 2 | 2 | 0 |
| 9 | `/.git/config` `403` | 1 | 6.2 | -5.2 |
| 10 | 伏せた1件（/pro/ の選手のページ） `429` | 1 | 0.3 | 0.7 |
| 11 | `/.env.old` `403` | 1 | 2.2 | -1.2 |
| 12 | `/wp-config.php.bak` `403` | 1 | 1.2 | -0.2 |
| 13 | `/moddofuns.php` `403` | 1 | 0.3 | 0.7 |
| 14 | `/wp-config.php.old` `403` | 1 | 1.2 | -0.2 |
| 15 | `/wp-config.php.save` `403` | 1 | 2.3 | -1.3 |
| 16 | `/.env` `403` | 1 | 5.1 | -4.1 |
| 17 | `/wp-content/uploads/greenshift/settings_backup.json.bak` `403` | 1 | 0 | 1 |
| 18 | `/wp-config.php.swp` `403` | 1 | 2.8 | -1.8 |
| 19 | `/.env.bak` `403` | 1 | 3 | -2 |
| 20 | 伏せた1件（/pro/ の選手のページ） `429` | 1 | 0.1 | 0.9 |

###### 403・429 のパス: 比べる日の平均の多い順（上位20件）

| 順 | キー | 12/17 | 比べる日の平均 | 差 |
|---|---|---|---|---|
| 1 | `/live/` `429` | 0 | 61.9 | -61.9 |
| 2 | `/pro/` `429` | 0 | 34 | -34 |
| 3 | `/houou/players/` `429` | 7 | 18 | -11 |
| 4 | `/jwrc/players/` `429` | 0 | 10.3 | -10.3 |
| 5 | `/title/` `429` | 0 | 8.2 | -8.2 |
| 6 | `/saikyo/players/` `429` | 0 | 8.1 | -8.1 |
| 7 | `/` `403` | 2 | 7.4 | -5.4 |
| 8 | `/.git/config` `403` | 1 | 6.2 | -5.2 |
| 9 | `/ouka/players/` `429` | 0 | 5.6 | -5.6 |
| 10 | `/wrcr/players/` `429` | 0 | 5.5 | -5.5 |
| 11 | `/qa/.env` `403` | 0 | 5.2 | -5.2 |
| 12 | `/.env` `403` | 1 | 5.1 | -4.1 |
| 13 | `/wp-content/themes/seotheme/db.php` `403` | 4 | 3.8 | 0.2 |
| 14 | `/.git/HEAD` `403` | 0 | 3.8 | -3.8 |
| 15 | `/tmp/.env` `403` | 0 | 3.6 | -3.6 |
| 16 | `/erp/.env` `403` | 0 | 3.5 | -3.5 |
| 17 | `/laravel/.env` `403` | 0 | 3.3 | -3.3 |
| 18 | `/crm/.env` `403` | 0 | 3.3 | -3.3 |
| 19 | `/server/.env` `403` | 0 | 3.2 | -3.2 |
| 20 | `/.env.swp` `403` | 0 | 3.1 | -3.1 |

###### 403・429 のパス: 増えた順（12/17 − 比べる日の平均）（上位20件）

| 順 | キー | 12/17 | 比べる日の平均 | 差 |
|---|---|---|---|---|
| 1 | `/sftp-config.json` `403` | 2 | 0.9 | 1.1 |
| 2 | `/wp-config.php.disabled` `403` | 1 | 0 | 1 |
| 3 | `/wp-content/uploads/GreenShift/settings_backup.json.bak` `403` | 1 | 0 | 1 |
| 4 | `/wp-content/uploads/greenshift/settings_backup.json.bak` `403` | 1 | 0 | 1 |
| 5 | `/wp-content/moddofuns.php` `403` | 1 | 0.1 | 0.9 |
| 6 | `/wp-content/filefuns.php` `403` | 1 | 0.1 | 0.9 |
| 7 | 伏せた1件（/pro/ の選手のページ） `429` | 1 | 0.1 | 0.9 |
| 8 | `/filefuns.php` `403` | 1 | 0.3 | 0.7 |
| 9 | `/moddofuns.php` `403` | 1 | 0.3 | 0.7 |
| 10 | 伏せた1件（/pro/ の選手のページ） `429` | 1 | 0.3 | 0.7 |
| 11 | `/wp-content/plugins/trinity-audio/admin/inc/phpinfo.php` `403` | 1 | 0.6 | 0.4 |
| 12 | `/wp-config.php~` `403` | 1 | 0.7 | 0.3 |
| 13 | `/wp-content/themes/seotheme/db.php` `403` | 4 | 3.8 | 0.2 |
| 14 | `/ALFA_DATA/alfacgiapi/perl.alfa` `403` | 2 | 1.9 | 0.1 |
| 15 | `/wp-plain.php` `403` | 2 | 1.9 | 0.1 |
| 16 | `/alfacgiapi/perl.alfa` `403` | 2 | 2 | 0 |
| 17 | `/saikyo/2021/20210710-s1-b.html` `429` | 0 | 0.1 | -0.1 |
| 18 | `/live/gpmax/15/q2-b.html` `429` | 0 | 0.1 | -0.1 |
| 19 | `/saikyo/2020/20200627-s2.html` `429` | 0 | 0.1 | -0.1 |
| 20 | `/title/ranwa/4.html` `429` | 0 | 0.1 | -0.1 |

#### Security Events（firewallEventsAdaptiveGroups）

取れない: GraphQL のエラー: [{"message": "Syntax Error GraphQL (1:178) Expected Name, found EOF\n\n1: query($zone: String!) { viewer { zones(filter: {zoneTag: $zone}) { settings { firewallEventsAdaptiveGroups { enabled notOlderThan maxDuration maxPageSize availableFields } } } }\n                                                                                                                                                                                    ^\n", "path": null, "extensions": {"timestamp": "2026-12-21T08:36:11.147420903Z", "ray_id": "a6d58ebfabe40595-SEA"}}]

#### Workers の起動回数（workersInvocationsAdaptive）

| 日 | scriptName | requests | errors | subrequests |
|---|---|---|---|---|
| 2026-12-10 | mj-ask | 60 | 0 | 66 |
| 2026-12-10 | mj-pros-redirect | 85 | 0 | 0 |
| 2026-12-10 | mj-scheduler | 1,434 | 0 | 1,793 |
| 2026-12-11 | mj-ask | 54 | 0 | 51 |
| 2026-12-11 | mj-pros-redirect | 96 | 0 | 0 |
| 2026-12-11 | mj-scheduler | 1,428 | 0 | 2,121 |
| 2026-12-12 | mj-ask | 43 | 0 | 0 |
| 2026-12-12 | mj-pros-redirect | 63 | 0 | 0 |
| 2026-12-12 | mj-scheduler | 1,421 | 0 | 1,905 |
| 2026-12-13 | mj-ask | 85 | 0 | 14 |
| 2026-12-13 | mj-pros-redirect | 77 | 0 | 0 |
| 2026-12-13 | mj-scheduler | 1,463 | 0 | 2,006 |
| 2026-12-14 | mj-ask | 64 | 0 | 22 |
| 2026-12-14 | mj-pros-redirect | 52 | 0 | 0 |
| 2026-12-14 | mj-scheduler | 1,444 | 0 | 2,048 |
| 2026-12-15 | mj-ask | 112 | 0 | 66 |
| 2026-12-15 | mj-pros-redirect | 47 | 0 | 0 |
| 2026-12-15 | mj-scheduler | 1,434 | 0 | 1,838 |
| 2026-12-16 | mj-ask | 184 | 0 | 5 |
| 2026-12-16 | mj-pros-redirect | 43 | 0 | 0 |
| 2026-12-16 | mj-scheduler | 1,429 | 0 | 1,772 |
| 2026-12-17 | mj-ask | 17 | 0 | 2 |
| 2026-12-17 | mj-pros-redirect | 52 | 0 | 0 |
| 2026-12-17 | mj-scheduler | 1,440 | 0 | 1,685 |
| 2026-12-18 | mj-ask | 57 | 0 | 21 |
| 2026-12-18 | mj-hit | 115 | 0 | 0 |
| 2026-12-18 | mj-pros-redirect | 51 | 0 | 0 |
| 2026-12-18 | mj-scheduler | 1,459 | 0 | 2,014 |
| 2026-12-19 | mj-ask | 35 | 0 | 29 |
| 2026-12-19 | mj-hit | 419 | 0 | 0 |
| 2026-12-19 | mj-pros-redirect | 114 | 0 | 0 |
| 2026-12-19 | mj-scheduler | 1,441 | 0 | 1,737 |
| 2026-12-20 | mj-ask | 29 | 0 | 15 |
| 2026-12-20 | mj-hit | 368 | 0 | 0 |
| 2026-12-20 | mj-pros-redirect | 86 | 0 | 0 |
| 2026-12-20 | mj-scheduler | 1,454 | 0 | 1,789 |
[36;1mif [ -s "$RUNNER_TEMP/comment.md" ]; then echo "comment=$(gzip -cn "$RUNNER_TEMP/comment.md" | base64 -w0)" >> "$GITHUB_OUTPUT"; fi[0m
[36;1mif [ -s "$RUNNER_TEMP/feed-comment.md" ]; then echo "feed-comment=$(gzip -cn "$RUNNER_TEMP/feed-comment.md" | base64 -w0)" >> "$GITHUB_OUTPUT"; fi[0m
shell: /usr/bin/bash -e {0}
env:
  ENABLED: true
  REDIRECT_ISSUE: 568
  FEED_ISSUE: 304
  pythonLocation: /opt/hostedtoolcache/Python/3.14.11/x64
  PKG_CONFIG_PATH: /opt/hostedtoolcache/Python/3.14.11/x64/lib/pkgconfig
  Python_ROOT_DIR: /opt/hostedtoolcache/Python/3.14.11/x64
  Python2_ROOT_DIR: /opt/hostedtoolcache/Python/3.14.11/x64
  Python3_ROOT_DIR: /opt/hostedtoolcache/Python/3.14.11/x64
  LD_LIBRARY_PATH: /opt/hostedtoolcache/Python/3.14.11/x64/lib
[36;1m{[0m
[36;1m  echo '# 転送の件数の集計'[0m
[36;1m  echo[0m
[36;1m  echo "apply: $APPLY"[0m
[36;1m  echo[0m
[36;1m  cat "$RUNNER_TEMP/summary.md" 2>/dev/null || echo '（出力なし。ログを見てください）'[0m
[36;1m} >> "$GITHUB_STEP_SUMMARY"[0m
shell: /usr/bin/bash -e {0}
env:
  ENABLED: true
  REDIRECT_ISSUE: 568
  FEED_ISSUE: 304
  pythonLocation: /opt/hostedtoolcache/Python/3.14.11/x64
  PKG_CONFIG_PATH: /opt/hostedtoolcache/Python/3.14.11/x64/lib/pkgconfig
  Python_ROOT_DIR: /opt/hostedtoolcache/Python/3.14.11/x64
  Python2_ROOT_DIR: /opt/hostedtoolcache/Python/3.14.11/x64
  Python3_ROOT_DIR: /opt/hostedtoolcache/Python/3.14.11/x64
  LD_LIBRARY_PATH: /opt/hostedtoolcache/Python/3.14.11/x64/lib
  APPLY: false
Post job cleanup.
#### Security Events（firewallEventsAdaptiveGroups）

settings: {"enabled": true, "notOlderThan": 2678400, "maxDuration": 2592000, "maxPageSize": 10000}
availableFields: ["avg_sampleInterval", "count", "dimensions_action", "dimensions_apiGatewayMatchedEndpoint", "dimensions_apiGatewayMatchedHost", "dimensions_clientASNDescription", "dimensions_clientAsn", "dimensions_clientAsnDescription", "dimensions_clientCountryName", "dimensions_clientIP", "dimensions_clientIPClass", "dimensions_clientIp", "dimensions_clientIpClass", "dimensions_clientRefererHost", "dimensions_clientRefererPath", "dimensions_clientRefererQuery", "dimensions_clientRefererScheme", "dimensions_clientRequestHTTPHost", "dimensions_clientRequestHTTPMethodName", "dimensions_clientRequestHTTPProtocol", "dimensions_clientRequestHttpHost", "dimensions_clientRequestHttpMethodName", "dimensions_clientRequestPath", "dimensions_clientRequestProtocol", "dimensions_clientRequestQuery", "dimensions_clientRequestScheme", "dimensions_contentScanHasFailed", "dimensions_contentScanNumMaliciousObj", "dimensions_contentScanNumObj", "dimensions_contentScanObjResults", "dimensions_contentScanObjSizes", "dimensions_contentScanObjTypes", "dimensions_date", "dimensions_datetime", "dimensions_datetimeFifteenMinutes", "dimensions_datetimeFiveMinutes", "dimensions_datetimeHour", "dimensions_datetimeMinute", "dimensions_description", "dimensions_edgeColoName", "dimensions_edgeResponseStatus", "dimensions_firewallForAiAnyPiiCategory", "dimensions_firewallForAiCustomTopicCategoriesScoresMin", "dimensions_firewallForAiInjectionScore", "dimensions_firewallForAiPiiCategories", "dimensions_firewallForAiUnsafeTopicCategories", "dimensions_fraudEventType", "dimensions_fraudUserId", "dimensions_httpApplicationVersion", "dimensions_kind", "dimensions_matchIndex", "dimensions_originResponseStatus", "dimensions_originatorRayName", "dimensions_rayName", "dimensions_ref", "dimensions_ruleId", "dimensions_rulesetId", "dimensions_sampleInterval", "dimensions_source", "dimensions_userAgent", "dimensions_verifiedBotCategory", "dimensions_zoneVersion"]

日・source・action ごと（limit 到達 False）

| 日 | source | action | 件数 |
|---|---|---|---|
| 2026-12-10 | firewallCustom | block | 17 |
| 2026-12-10 | firewallManaged | block | 315 |
| 2026-12-10 | ratelimit | managed_challenge | 151 |
| 2026-12-11 | bic | block | 1 |
| 2026-12-11 | firewallCustom | block | 15 |
| 2026-12-11 | firewallManaged | block | 471 |
| 2026-12-11 | ratelimit | managed_challenge | 65 |
| 2026-12-12 | bic | block | 2 |
| 2026-12-12 | firewallCustom | block | 20 |
| 2026-12-12 | firewallManaged | block | 151 |
| 2026-12-12 | ratelimit | managed_challenge | 1,033 |
| 2026-12-13 | bic | block | 1 |
| 2026-12-13 | firewallCustom | block | 25 |
| 2026-12-13 | firewallManaged | block | 449 |
| 2026-12-13 | ratelimit | managed_challenge | 42 |
| 2026-12-14 | firewallCustom | block | 5 |
| 2026-12-14 | firewallManaged | block | 10 |
| 2026-12-14 | ratelimit | managed_challenge | 297 |
| 2026-12-15 | bic | block | 33 |
| 2026-12-15 | firewallCustom | block | 32 |
| 2026-12-15 | firewallManaged | block | 437 |
| 2026-12-15 | ratelimit | managed_challenge | 1,132 |
| 2026-12-16 | bic | block | 12 |
| 2026-12-16 | firewallCustom | block | 13 |
| 2026-12-16 | firewallManaged | block | 260 |
| 2026-12-16 | ratelimit | managed_challenge | 426 |
| 2026-12-17 | firewallCustom | block | 8 |
| 2026-12-17 | firewallManaged | block | 25 |
| 2026-12-17 | ratelimit | managed_challenge | 9 |
| 2026-12-18 | firewallCustom | block | 26 |
| 2026-12-18 | firewallManaged | block | 865 |
| 2026-12-18 | ratelimit | managed_challenge | 5 |
| 2026-12-19 | firewallCustom | block | 8 |
| 2026-12-19 | firewallManaged | block | 68 |
| 2026-12-19 | ratelimit | managed_challenge | 211 |
| 2026-12-20 | bic | block | 1 |
| 2026-12-20 | firewallCustom | block | 12 |
| 2026-12-20 | firewallManaged | block | 102 |
| 2026-12-20 | ratelimit | managed_challenge | 933 |

12/17 の ratelimit の内訳（source・action・ASN・ruleId）

| source | action | ASN | ruleId | 件数 |
|---|---|---|---|---|
| ratelimit | managed_challenge | `14618` `Amazon.com, Inc.` | レート制限 R1 | 7 |
| ratelimit | managed_challenge | `35830` `Fast Servers (Pty) Ltd` | レート制限 R1 | 1 |
| ratelimit | managed_challenge | `43444` `Fast Servers (Pty) Ltd` | レート制限 R1 | 1 |

12/17 の 全 source の内訳（source・action・ASN・ruleId）

| source | action | ASN | ruleId | 件数 |
|---|---|---|---|---|
| firewallManaged | block | `48090` `TECHOFF SRV LIMITED` | マネージド M1 | 7 |
| firewallManaged | block | `197170` `TechTies Inc.` | マネージド M2 | 7 |
| ratelimit | managed_challenge | `14618` `Amazon.com, Inc.` | レート制限 R1 | 7 |
| firewallManaged | block | `48090` `TECHOFF SRV LIMITED` | マネージド M3 | 4 |
| firewallCustom | block | `197170` `TechTies Inc.` | カスタム C1 | 3 |
| firewallCustom | block | `403005` `Blatant Technologies, LLC` | カスタム C1 | 3 |
| firewallManaged | block | `403005` `Blatant Technologies, LLC` | マネージド M2 | 2 |
| firewallManaged | block | `48090` `TECHOFF SRV LIMITED` | マネージド M4 | 2 |
| firewallManaged | block | `48090` `TECHOFF SRV LIMITED` | マネージド M5 | 2 |
| ratelimit | managed_challenge | `35830` `Fast Servers (Pty) Ltd` | レート制限 R1 | 1 |
| firewallCustom | block | `149829` `Wide Communications` | カスタム C1 | 1 |
| firewallManaged | block | `21769` `Colocation America Corporation` | マネージド M5 | 1 |
| ratelimit | managed_challenge | `43444` `Fast Servers (Pty) Ltd` | レート制限 R1 | 1 |
| firewallCustom | block | `24186` `RailTel Corporation of India Ltd` | カスタム C1 | 1 |


### ログと決定を cloudflare へ入れる

- 試しのコード（`scripts/probe_bot_traffic.py`）とワークフローの差し替えは work/1221-bts にだけ残し、docs/notes/branch-operations.md「マージしない指示のログ」の「コードごと取り下げる指示」の手順（CHAT-1215-ANL-04 と同じ）で入れた: origin/cloudflare から `work/1221-bts-log` を作り、ログは `git show work/1221-bts:docs/logs/CHAT-1221-BTS-01.md` で写し、docs/decisions/cloudflare.md はこの指示の節だけを cloudflare の版の末尾に足した（`git diff origin/cloudflare -- docs/decisions/` に削除の行は0）
- push の直前に再 fetch し、`git merge-base --is-ancestor origin/cloudflare HEAD` が真、`git diff --no-renames --name-only origin/cloudflare...HEAD` が `docs/decisions/cloudflare.md`・`docs/logs/CHAT-1221-BTS-01.md` だけであることを確かめた
- push の範囲: `23f38eb3fd..b179dd8e9d  work/1221-bts-log -> cloudflare`
- #91 に結果のコメント（「## 報告」の要約の段落を引用）を書いた: https://github.com/retroeater/mj/issues/91#issuecomment-7906662477 （本文・状態〈closed〉・ラベルは変えていない）
- 元の作業ブランチ work/1221-bts は試しのコードを持つため cloudflare にマージされず、`git branch -r --no-merged origin/cloudflare` に残る（Code は消さない。消すかは平野さんの判断）
## 報告

要約: 2026-12-17（UTC）の「自動化された通信 65%」は、自動化された通信が増えたのではなく、人の通信が減って割合が上がったもの。Cloudflare の判定（`botManagementDecision`、Pro でも GraphQL で値が返った）で数えると、12/17 は 22,383件のうち `verified_bot`・`likely_automated`・`automated` が計 14,606件（65.3%、メールの 65.0% と一致）で、比べる日（12/10〜16・12/18〜20）の1日平均は 48.7%。件数は4区分とも減り、`likely_human` が 22,981 → 7,729（−66%）と最も減った（国内のモバイル・固定の ISP、JP 23,283 → 8,480）。12/17 に増えたのは AI・SNS のクローラー（OAI-SearchBot +652・GPTBot +560・meta-externalagent 計 +1,300 前後・MJ12bot +235 など。ASN は Microsoft +1,055）で、合わせて約 +3,000件。自分たちの取得（UA に `mj-internal`）は 12/17 が 108件で平常（1日平均 1,055）より少ない。実害の兆しは見当たらない: 403 は 34・429 は 9 で期間の最少（429 の山は 12/12・12/15・12/20、Managed Rules の block の山は 12/18）、Workers の起動は `mj-ask` 17・`mj-scheduler` 約1,440（毎日一定）でエラー0、特定のパスへの集中は `/saikyo/vs/` +436 など数百件。人の通信が 12/17 に減った理由はこのデータでは分からない（5xx・404 は増えておらず、サイトが落ちた形ではない）。

- 状態: 判断待ち / 続き: CHAT-1221-BTS-02
- ブランチ: work/1221-bts（試しのコードとワークフローの差し替えはこのブランチだけ）。ログと決定は origin/cloudflare から作った work/1221-bts-log に写して cloudflare へ入れた
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1221-BTS-01.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1221-bts
- 確認用URL: なし
- マージ: ログと決定のみ（試しのコードは cloudflare に入れない。work/1221-bts-log 経由）
- issue: #91（着手中・結果のコメント。本文・状態・ラベルは変えていない）。関係: #554（403 の比べる日の送信元は材料になる）
- 判断が必要なこと:
  - 10月の判断（設定を変えない、Super Bot Fight Mode は #91 の却下のまま）を続けるか。Code の見立て: 見直す材料は見当たらない（割合の上昇は人の通信の減りによるもので、#91 の「再検討する条件」の実害〈帯域・Workers 課金・データ転載〉に当たる数字は出ていない）
  - docs/notes/redirects.md「流入の測り方」の「Pro では bot score を使えない（「likely automated」は Pro では不可…）」が実測（`botManagementDecision` が `likely_human`・`likely_automated`・`automated` などを返す）と食い違う。直す指示を出すか、issue に移すか（この指示の差分は docs/logs だけなので直していない）
- 未確認の項目:
  - 12/17 に人の通信が減った理由（12/16〜17 に、ふだんの山を作る大会・放送・X の投稿などが無かったか）。Code からは確かめられない。チャット側が平野さんに伺う
  - メールの「平常（直近30日）42.0%」は再現していない（この指示の比べる日は10日で 48.7%）。30日で数える問い合わせはしていない
  - リポジトリの変数 `CF_ZONE_ID` はセッションから読めない（HTTP 403）。試しのスクリプトはゾーンの ID を名前から引いた
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj b179dd8e）: https://github.com/retroeater/mj-logs/tree/main/guide/b179dd8e

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/b179dd8e/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/b179dd8e/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/b179dd8e/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/b179dd8e/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/b179dd8e/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/b179dd8e/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/559e40eb.md
