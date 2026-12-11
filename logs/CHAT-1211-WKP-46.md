# CHAT-1211-WKP-46

- 着手日時: 2026-12-10（コンテナの日付。指示文の日付は 2026-12-11）
- 対象issue: #564、#298
- ブランチ: work/1211-wkp
- 着手時HEAD: 2de19b2157

## 指示

【Claude作成】Claude Code 向け指示：mj の Actions の使用量の内訳を取り直し、減らす余地を見込みの分数つきで洗い出す（調査だけ、#564・#298）
Chat-Ref: CHAT-1211-WKP-46
マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい
貼る時機: いつでも（急ぎ。12月の分が含まれる分を超えており、予算に届くと mj の Actions が月末まで止まる）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1211-wkp の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1211-wkp を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
mj の Actions の使用量を減らすため、ワークフロー・ジョブ・起動のきっかけごとの内訳を取り直し、減らす余地を見込みの分数つきで洗い出して、平野さんが選べる形で報告する。コード・ワークフローは変えない（直しは平野さんが選んだ後の別の指示）。

### 決定（2026-12-11、平野さん）
- Actions の使用量を減らすために、処理を public のリポジトリへ移す案は採らない（SRV のチャットで決めた。GitHub の Actions の追加規約〈そのリポジトリのソフトウェアと関係の無い活動の禁止〉に当たると読まれる余地、public の実行ログでシートの中身・ID・エラーの文面が公開になること、mj に書き込める鍵を public 側に置くことが理由。mj-logs の sync-from-mj は mj-logs 自身の中身を作る仕事なので今の形のままでよい）
- 代わりに、使用量を減らす余地を洗い出す調査を WKP の系列で進める

### 前提（チャット側。平野さんの決定ではない）
- 2026-12-11 朝の mj-logs の actions/morning.md の6節: 12月の累計（12/1〜12/10）は 4,639分で、含まれる 3,000分の 154%。日ごとは 12/1 455・12/2 78・12/3 244・12/4 398・12/5 611・12/6 454・12/7 368・12/8 1,017・12/9 843・12/10 171分（actions/usage.json、JST の日）。11月の月計は 5,901分（同じ数え方）
- 予算は Actions・アカウント単位で $30、「Stop usage when budget limit is reached」がオン（docs/notes/github-actions.md の予算の項。2026-12-02 の申告値）。予算に届くと月末まで mj の Actions が止まる。12月の請求額の実額は、チャット側から平野さんに Billing の画面で確かめてもらう（この指示では Billing の API を使えるなら使い、使えなければ分数×単価の見込みでよい。単価は公式の料金表を出典つきで書く）
- 数え方は actions/usage.json と同じ（scripts/actions_usage.py。全ブランチ・全イベントの実行のジョブを `filter=all` で引き、skipped と所要0以下を除き、ジョブごとに1分へ切り上げ）。既存の関数を使えるなら使う
- 調べてほしいこと（SRV のチャットの案に、チャット側が12月の分を足したもの）:
  1. 内訳: 12/1〜12/10 と、直近30日のそれぞれで、ワークフロー × ジョブ × きっかけ（cloudflare の定期実行〈Worker からの dispatch を含む〉・cloudflare への push・作業ブランチへの push・作業ブランチでの手動実行・そのほか）の分数。上位を表にし、12/5・12/8・12/9（多かった日）は何が押し上げたかを書く
  2. 減らす余地を見込みの分数（月あたり）つきで:
     - ① リポジトリへのコミットが要らず API を呼ぶだけの軽いジョブ（X の取得・サイバー情報の取得など）を Cloudflare Workers の予約実行（`mj-scheduler`）へ移せるか。Workers の CPU 時間・費用（今のプラン）・Secret の置き場所の違い、朝の報告（7節・10節がジョブ `xcyber / fetch` のログを読んでいる）への影響も書く
     - ② 1分の切り上げで損しているジョブ（11月の実測では run-daily の22ジョブのうち13ジョブが実際には1分未満、docs/notes/github-actions.md「Actions の使用量」）をまとめた場合の減り。2026-12-02 の「run-daily のジョブはまとめない」（docs/decisions/automation.md の CHAT-1202-BIL-14 の節）を見直す材料として、まとめたときに失うもの（失敗の切り分け・再実行の単位・朝の報告の判定〈ジョブ名を見ている箇所〉）も書く
     - ③ 作業ブランチでの全ページの再生成（regenerate-page.yml の手動実行・dry_run の比べ）と check-assets.yml を減らす余地（docs だけの push で動かさない・concurrency で古い実行を取り消す・比べの対象を絞る、など）。2026-12-02 に「やらない」と決めた B1・B4（docs/decisions/automation.md の CHAT-1130-MIN-02 の節）との関係も書く
     - ④ そのほか、内訳から見つかった大きいもの
  3. 今の使い方のままだと、予算 $30 に届く見込みの日（12月）
- 報告は、平野さんに選んでもらう形（選択肢ごとに減る分数・メリットとデメリット・推奨）で、`## 報告` の「判断が必要なこと」に1案1行で並べ、詳細は `## 経過` に書く
- REST の呼び出しが多くなる。API の残りが 1,000回を切りそうなら、12/1〜12/10 の内訳と 2 の見込みを先に仕上げ、30日の内訳は取れた範囲で書く

## 手順
1. 内訳を取る（調べてほしいことの 1）。作業ファイルは docs/notes/cloud-sessions.md「作業ファイルの置き場所」のとおり置き、表は `## 経過` に書く
2. 減らす余地を洗い出し（2）、予算に届く見込みの日を出す（3）
3. ログを仕上げて cloudflare へ入れる（ログだけ）。#564 と #298 に要約をコメントする（#298 は閉じたまま。本文・状態・ラベルは変えない）

## 止まる条件
- コード・ワークフロー・docs/notes を変える必要が出た（変えずに `## 報告` に書いて止まる）
- 差分が docs/logs/CHAT-1211-WKP-46.md の外に出る
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1211-WKP-46.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認（2026-12-10 22:5x UTC = 12-11 07:5x JST）

- 0章: ログの「指示」欄の末尾は指示文の最後の行（「不明な点があれば、…この行が指示文の最後の行です。」）と一致
- Chat-Ref: `git log --all --grep CHAT-1211-WKP-46` は0件。WKP は同じ系列の続き番号（WKP-45 の次）で、識別子の重複の確認は系列の最初の指示ではないので対象外
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし
- issue の state: #564 は open、#298 は closed。この指示は記録だけ（docs/logs と issue へのコメントだけ）なので、閉じた #298 でも進めてよい（docs/notes/branch-operations.md「指示文の issue の state」の例外）
- 続きの指示の本数: 新しい調査の指示で、前の Chat-Ref の判断待ちへの回答・続きではないので数えない
- 作業ブランチ: work/1211-wkp はローカル・リモートとも無く、`git checkout -b work/1211-wkp origin/cloudflare`（着手時 HEAD 2de19b2157）
- #564 に着手中のコメントを書いた（https://github.com/retroeater/mj/issues/564#issuecomment-7603339561 ）。#298 は閉じているので着手中は書かず、最後に要約だけをコメントする

### 取得の手段

- Billing の API（`/users/retroeater/settings/billing/usage`・`.../usage/summary`）は 403（「sessions are bound to their configured repositories」）。セッションのトークンはリポジトリの範囲だけで、請求額の実額は取れない。分数×単価の見込みで書く
- 単価の公式の料金表（docs.github.com）はこのセッションの網から引けなかった（DNS の失敗）。単価は docs/notes/github-actions.md の「1分 $0.006」（2026-11-09 に平野さんの Billing の画面〈含まれる枠 $18 = 3,000分〉で直した値。11月の見積もり 2,901分×$0.006 = $17.41 が請求の申告値 $17.38 とほぼ一致）を使う
- 実行とジョブ: JST の 2026-11-11〜12-10（30日）の実行を日ごとに `actions/runs?created=` で引き、各実行のジョブを `filter=all` で引いた（`scripts/actions_usage.py` の `day_range`・`run_jobs`・`job_minutes` と同じ数え方を使い、`actions_status.get` で呼ぶ）。取得と集計のスクリプトは使い捨て（scratchpad の `wkp/fetch.py`・`wkp/analyze.py`。コミットしない）

- 突き合わせ: 30日すべての日で、日ごとの分数と実行数が mj-logs の `actions/usage.json` と一致した（12/1〜12/10 は 4,639分、30日は 7,205分）。API の呼び出しは約4,500回（このトークンの上限は1時間 15,000回で、残りは 1,000回を切らず、30日の内訳まで取れた）
- きっかけの分け方: 実行ブランチと event と題で分けた。cloudflare の `workflow_dispatch` で題が `[scheduled]` で始まるもの＝定期実行（Worker からの dispatch）、cloudflare の `push`、cloudflare のそのほかの `workflow_dispatch`＝cloudflare での手動実行（セッション・チャットから起動した一括の実行など）、`work/*` の `push`・`workflow_dispatch`、残り＝そのほか（`check_run`・dependabot など）。起動した人は全件 retroeater（Worker も同じアカウントのトークン）なので、人では分けられない
- `uses:` で呼ぶ本は親の実行のジョブ（`live / update` の形）として数えた（usage.json と同じ）

### 1. 内訳

#### きっかけ別

| きっかけ | 12/1〜12/10 | 割合 | 30日（11/11〜12/10） | 割合 |
|---|---|---|---|---|
| 作業ブランチへの push | 1,708分（940ジョブ） | 37% | 2,157分 | 30% |
| 作業ブランチでの手動実行 | 1,499分（539ジョブ） | 32% | 2,061分 | 29% |
| cloudflare での手動実行 | 622分（74ジョブ） | 13% | 1,227分 | 17% |
| cloudflare の定期実行 | 511分（295ジョブ） | 11% | 1,324分 | 18% |
| cloudflare への push | 273分（150ジョブ） | 6% | 405分 | 6% |
| そのほか（check_run・dependabot・GitHub の schedule） | 26分 | 1% | 31分 | 0% |
| 計 | 4,639分 | | 7,205分 | |

- 作業ブランチへの push は全部 check-assets.yml。作業ブランチでの手動実行の 12月の内訳: regenerate-page 966・check-image-links 88・run-daily 82・research-candidates 73・update-live-channel 48・update-sns-book 34・check-assets 32
- cloudflare での手動実行の 12月の内訳: research-candidates 339（12/8 の SNS ブックの種別 G の区分2）・fetch-gsc 201（12/1 の URL 検査、手動の起動）・regenerate-page 33・update-live-channel 17
- 定期実行の 12月の内訳: run-daily 492・run-monthly 10・run-weekly 9。cloudflare への push: regenerate-page 211・regenerate-sitemap 62

#### ワークフロー × ジョブ × きっかけの上位（12/1〜12/10）

| ワークフロー | ジョブ | きっかけ | 分 | ジョブ数 | 実際の所要（分） |
|---|---|---|---|---|---|
| check-assets.yml | check | 作業ブランチへの push | 1,708 | 940 | 1,283 |
| regenerate-page.yml | regenerate | 作業ブランチでの手動実行 | 938 | 222 | 827 |
| research-candidates.yml | research | cloudflare での手動実行 | 339 | 35 | 321 |
| regenerate-page.yml | regenerate | cloudflare への push | 205 | 83 | 168 |
| fetch-gsc.yml | fetch | cloudflare での手動実行 | 201 | 3 | 200 |
| research-candidates.yml | research | 作業ブランチでの手動実行 | 73 | 10 | 67 |
| regenerate-sitemap.yml | sync | cloudflare への push | 62 | 61 | 30 |
| run-daily.yml | images / sns_book | 定期実行 | 55 | 10 | 50 |
| run-daily.yml | live / update | 定期実行 | 47 | 10 | 43 |
| run-daily.yml | images / check | 定期実行 | 40 | 10 | 34 |
| check-image-links.yml | sns_book | 作業ブランチでの手動実行 | 38 | 7 | 35 |
| check-assets.yml | check | 作業ブランチでの手動実行 | 32 | 14 | 24 |
| regenerate-page.yml | regenerate | cloudflare での手動実行 | 30 | 9 | 25 |
| run-daily.yml | （ジョブの計） | 定期実行 | 492 | 287 | 336 |

#### ワークフロー × ジョブ × きっかけの上位（30日）

| ワークフロー | ジョブ | きっかけ | 分 | ジョブ数 | 実際の所要（分） |
|---|---|---|---|---|---|
| check-assets.yml | check | 作業ブランチへの push | 2,157 | 1,387 | 1,514 |
| run-daily.yml | （ジョブの計） | 定期実行 | 1,287 | 724 | 922 |
| regenerate-page.yml | regenerate | 作業ブランチでの手動実行 | 1,191 | 325 | 1,035 |
| fetch-gsc.yml | fetch | cloudflare での手動実行 | 457 | 7 | 454 |
| research-candidates.yml | research | cloudflare での手動実行 | 422 | 81 | 382 |
| regenerate-page.yml | regenerate | cloudflare への push | 332 | 126 | 272 |
| run-daily.yml | （ジョブの計） | 作業ブランチでの手動実行 | 215 | 134 | 146 |
| regenerate-page.yml | regenerate | cloudflare での手動実行 | 92 | 42 | 67 |
| research-candidates.yml | research | 作業ブランチでの手動実行 | 88 | 24 | 75 |
| check-image-links.yml | （ジョブの計） | 作業ブランチでの手動実行 | 88 | 30 | 71 |
| convert-x-posts.yml | convert | 作業ブランチでの手動実行 | 72 | 52 | 47 |
| regenerate-sitemap.yml | sync | cloudflare への push | 67 | 66 | 32 |
| oneoff-news-read.yml | read | cloudflare・作業ブランチでの手動実行 | 122 | 20 | 113 |

#### 12月の日ごと（きっかけ別、分）

| 日（JST） | 定期 | cf push | 作業 push | 作業 手動 | cf 手動 | そのほか | 計 |
|---|---|---|---|---|---|---|---|
| 12/1 | 41 | 23 | 87 | 78 | 226 | 0 | 455 |
| 12/2 | 49 | 3 | 20 | 5 | 0 | 1 | 78 |
| 12/3 | 43 | 11 | 97 | 78 | 0 | 15 | 244 |
| 12/4 | 45 | 40 | 167 | 132 | 11 | 3 | 398 |
| 12/5 | 51 | 49 | 186 | 317 | 6 | 2 | 611 |
| 12/6 | 45 | 41 | 187 | 181 | 0 | 0 | 454 |
| 12/7 | 56 | 19 | 162 | 127 | 4 | 0 | 368 |
| 12/8 | 56 | 28 | 334 | 245 | 349 | 5 | 1,017 |
| 12/9 | 61 | 57 | 408 | 291 | 26 | 0 | 843 |
| 12/10 | 64 | 2 | 60 | 45 | 0 | 0 | 171 |

#### 多かった日の押し上げ

- 12/5（611分）: 作業ブランチでの regenerate-page の手動実行 317分（all に近い長さ〈4分以上〉の実行 23回。ブランチは work/1204-top 69・1205-top 47・1205-top-nav 32・1205-prp 24・1205-wkp 20 など）と、check-assets 186分（1205-prp 68・1205-wkp 46 など）。作業ブランチでの run-daily の手動実行 45分（1205-wkp）
- 12/8（1,017分）: cloudflare での research-candidates の手動実行 339分（SNS ブックの種別 G の区分2〈663人〉を cloudflare で 35回に分けて回した。CHAT-1208-SNB-02・03 の決定）。check-assets 334分（1208-top 66・1208-snb 59・1208-map 30 など）、作業ブランチの regenerate-page 245分のうち all 13回
- 12/9（843分）: check-assets 408分（202回。1日で最多）と、作業ブランチの regenerate-page の all 20回（1209-prp 44・1208-prp-note 39・1209-bks 36 など）。research-candidates の作業ブランチでの手動実行 61分（1209-rsc）
- 12/1（455分）: fetch-gsc の URL 検査を cloudflare で手動で起動した 200分（2026-12-01 の回だけ手動。2027-01 からは run-monthly の中で毎月 約200分）

#### 12月に増えた理由（11月との比べ）

- 11/21〜11/30 は 886分（1日 約89分）、12/1〜12/10 は 4,639分（1日 約464分）で約5倍
- check-assets.yml: (1) 回数が 1日 約22回（11/11〜30、106ブランチ）から 約94回（12/1〜10、172ブランチ）に増えた。(2) 1回の所要が 11/27 まで 約26秒（切り上げで1分）だったのが、11/28 から伸びて 12/10 は中央値 約110秒（切り上げで2分）。12/9 の実行の段の内訳はチェックアウト（fetch-depth: 0）29秒・共通の部品のテスト（node）19秒・Python の依存 4秒・Python のテスト 52秒。Python のテストは 2026-11-27 の決定（docs/decisions/operations.md、docs だけの変更で落ちるテストを cloudflare に入る前に見つける）で足したもので、テストが増えるほど伸びている
- regenerate-page.yml の作業ブランチでの all: 1回が 12/4 まで 約5分だったのが 12/5 から 約7.5分（中央値 433〜467秒）。手動の all（dry_run を含む）で楽天の書影の取得（約3分、2026-12-03〜05 の PRP-49・PRP-91）と note の見出し画像の取得（CHAT-1209-PRP-137）が動くようになったため（regenerate-page.yml の該当の段の `if:` は dry_run でも動く）。回数も 12/5・12/6・12/9 に1日 約20回
- run-daily（定期）: 1日 41〜51分（12/1〜7）から 56〜64分（12/8〜10）。12/8 ごろから、依存を入れない issue を書く本（`*_issue`・`notice`・`prev` のジョブ、各1分）と books（毎日、2026-12-08 から）のジョブが出ている

### 2. 減らす余地（見込みの分数は 12/1〜12/10 の実績を3倍した月あたり。11月の使い方に戻れば小さくなる）

単価は1分 $0.006（上の「取得の手段」）。100分 ≒ $0.6。

#### ① API を呼ぶだけの軽いジョブを Worker（`mj-scheduler`）の予約実行へ移す

- 対象になりうる run-daily のジョブ（コミットしない）と12月の1日あたりの分: xcyber / fetch 1.0（実所要 約11秒）・xfetch / fetch 1.0（シートに書く）・sokuho / research 1.0（Anthropic の API とシート）・unregistered 1.3・meibo 2.9（名簿・Ampai と issue）・dojo 1.7・birthday 1.6・books 0.5〜1・wayhome 1.2・branches / delete 1.2・builds / patrol 1.0。全部で1日 約15分＝月 約450分が上限。xcyber だけなら月 約30分（約 $0.18）
- Worker の費用（Workers Paid、公式 https://developers.cloudflare.com/workers/platform/pricing/ ・ limits/ 。2026-12-10 にサブエージェントが読んだ）: CPU 時間は月 3,000万ミリ秒まで含まれ、超過は100万ミリ秒 $0.02。Cron Trigger は1回の CPU 時間が既定30秒（1時間未満の間隔は最大5分）、壁時計 15分、サブリクエスト 1回 10,000。API を数回呼ぶだけのジョブの CPU 時間は数十ミリ秒の見込みで、追加の費用はほぼ0
- 違い・失うもの:
  - Python の各スクリプト（`fetch_cyber_forecast.py` 174行・`fetch_x_posts.py` 520行・`sync_dojo_calendar.py` 577行・`sync_birthday_calendar.py` 263行など）を JS で書き直す。Google のサービスアカウントの署名（JWT）を Worker の WebCrypto で組む必要がある
  - Secret の置き場所: X のトークン・Google のサービスアカウントの鍵を Cloudflare の Worker の Secret にも置く（GitHub の Secret と2か所。fetch-x-posts などは GitHub 側に残る）。Workers の Spend limits（$20 で Block usage）に当たると移した本も止まる
  - 朝の報告: `scripts/morning_report.py` の 7節・10節はジョブ `xcyber`（`xcyber / fetch`）のログを読む（同期に X のトークンが無いため、#689・#743）。Worker へ移すと読む先が無くなり、Worker が結果をどこか（例: mj の issue のコメント。9節が `MJ_READ_TOKEN` の Issues の Read で読める）に書き、`morning_report.py` をそこから読む形に直す必要がある。3節の所要時間・1節の失敗の判定（run-daily のジョブ名を `failed_jobs_note` で出す）からも外れる
  - `mj-scheduler` は毎分の起動と朝の確かめを持つので、同じ Worker に足すと失敗が起動の本に響く。別の Worker にすると Cron Trigger が1本増える（250本まで）
- 見立て: 減るのが月 30〜450分で、書き直し・Secret の二重化・朝の報告の作り直しに見合わない

#### ② 1分の切り上げで損しているジョブをまとめる（run-daily）

- 12月の定期の run-daily は1日 49.2分（課金の見積もり）に対し、実際の所要は 33.6分。差 15.6分/日（月 約470分）が切り上げとジョブごとの準備の分で、全部を1ジョブにしたときの上限
- 12月に毎回 60秒未満のジョブは 24種（xcyber 中央値11秒・logs 5秒・xconvert-issue 18秒・各 `*_issue` 約20〜36秒など）。これらを1ジョブにまとめると1日 14.1分 → 6.0分以下（月 約250分減、約 $1.5）
- まとめたときに失うもの:
  - 失敗の切り分け: 朝の報告の1節は失敗したジョブの名前を出す（`failed_jobs_note`）。まとめると、どの本が落ちたかは段の名前でしか分からない
  - 再実行の単位: 「失敗したジョブだけ再実行」が、まとめた全部の再実行になる（issue を書く本・カレンダーを書く本が二度動く）
  - 朝の報告の判定: 7節・10節は `CYBER_JOB = 'xcyber'` の名前（`xcyber` か `xcyber / ` で始まるジョブ）でログを探す。まとめると名前と読む先を直す
  - 権限の分け方: `*_issue`・`notice`・`prev` は「依存を入れた job に issues: write を渡さない」ために分けた本（#668）。まとめるとこの分離を崩す
  - 多くの本は `uses:` で呼ぶ別のワークフロー（手動実行・作業ブランチでの確かめの単位）で、まとめるには呼ばれる側の作りを変える
- 見立て: 2026-12-02 の「run-daily のジョブはまとめない」（CHAT-1202-BIL-14）を覆すほどの量ではない（月 約250分）

#### ③ 作業ブランチでの再生成と check-assets.yml

12月の作業ブランチの分（check-assets 1,708＋regenerate-page 966＝2,674分）は 12/1〜12/10 の 58%。

- ③-a check-assets の1回を60秒未満に収める: 12月の 940回すべてが1分で済めば 1,708 → 940分（10日で 768分、月 約2,300分減）。今は 約110秒（チェックアウト29秒・node のテスト19秒・Python のテスト52秒）。手段の例: Python のテストを、作業ブランチ自身が cloudflare との merge-base から `scripts/`・`.github/`・`docs/notes/` などを変えたときだけ回す（Worker のテストと同じ判定、2026-12-05 の決定の形）。テストが読むファイルの範囲を決めきれないと、cloudflare を取り込んだ後に落ちるテストを見逃す。テストは増え続けるので効果は目減りしうる
- ③-b 新しい作業ブランチの最初の push（ログだけ）で check-assets を動かさない: 12月に 56回・104分（月 約310分）。CLAUDE.md の「ログを最初に push する」のため、どの指示でも最初の push はログだけだが、ブランチを新しく作る push では docs だけでも動いている（12月に 56回。GitHub の paths の判定の仕様はここから確かめていない）。job の `if:` で `github.event.created` を見れば飛ばせる（飛ばしたジョブは課金されない）。失うもの: ログと一緒に成果物を最初の push に入れた場合の検査が次の push まで遅れる
- ③-c concurrency で同じブランチの古い実行を取り消す: 次の push が前の実行の終わる前に来たのは 12月に 79回で、減るのは 10日で 41分（月 約120分）。2026-12-02 の「やらない」（BIL-14）の見込みのとおり小さい
- ③-d cloudflare を取り込んだ merge が先頭の push で動かさない: 12月に 147回・270分（月 約800分）。ただし cloudflare へのマージは作業ブランチの先頭の fast-forward なので、取り込んだ後の状態の検査が無くなる。推奨しない
- 参考: 先頭のコミットがログ・決定だけの push で check-assets が動いた 452回（30日）の内訳は、push の範囲に cloudflare の取り込みの merge を含む 198回・コードのコミットを含む 134回・ブランチの最初の push 82回・ほか 38回（Code の推測。push の before は API で取っておらず、前の check-assets の実行の SHA からの範囲で見た）
- ③-e 作業ブランチの手動の all（dry_run・compare_ref）で楽天の書影と note の見出し画像の取得を動かさない: 12/5 から all の1回が 約5分 → 約7.5分。12/5〜10 の all 80回で 約2.5分ずつ、10日で 約200分（月 約600分）。dry_run の all は書影の取り直しを確かめる目的でなければ `data/rakuten_books.json` の今の値で足りる。失うもの: 取得の段を変えた作業ブランチで、dry_run の all では取得を確かめられない（入力を別に設けるか、取得を変えたときだけ dry_run を外す）。regenerate-page.yml の今の条件（コメント「dry_run では動く〈作業ブランチでの確かめのため〉」）を変えることになる
- ③-f B4（作業ブランチの全ページの再生成をマージ前の1回に限る）を見直す: 12月の作業ブランチの all は 87回・693分・31ブランチで、1ブランチ1回にすると 426分減（月 約1,280分。③-e の後なら 月 約800分）。2026-11-30 に B4 を採らなかった根拠は「11/6〜11/29 で 109回・262分、減らせる月数十分」で、12月は10日でその 2.6倍。前提が変わっている。失うもの: 自律開発で途中の版を確かめる手段（CHAT-1130-MIN-02 の理由のとおり）
- B1（regenerate-page の concurrency を全ブランチで1組にする）は待ち時間が延びるだけで分は減らないので、今回の対象にしない

#### ④ そのほか

- ④-a SNS ブックの種別 G の区分1（在籍のプロ、1,060人）: 2026-12-08 の決定（CHAT-1208-SNB-03）で「12月に回す」。区分2（663人）は 339分だったので、同じ形なら 約540分（約 $3.2）。1月に回すか、ジョブの中で複数人を並行して調べれば（調べものの待ちが主なので）分は減る。並行はコードの変更
- ④-b 作業ブランチの数と push の回数: 12月は10日で 172ブランチ・check-assets 940回（11月の4倍）。check-assets と作業ブランチの再生成は回数に比例するので、並行する系列・push を減らす運用がいちばん効く（コードの変更なし）。半分にすれば月 約4,000分減の見込み
- ④-c 2027-01 から run-monthly の URL 検査が毎月 約200分（2026-12-01 の手動の回の実績）。12月には入らない
- regenerate-page の cloudflare への push（12月 211分）と regenerate-sitemap（62分）は、マージの数に比例する本で、減らす余地は ③・④-b と同じ

### 3. 予算 $30 に届く見込みの日（12月）

- 予算 $30 ＝ 超過 5,000分（$30 ÷ $0.006）。含まれる 3,000分と合わせて、12月の累計 8,000分で届く（mj-logs は public で数えない前提。2026-10 の CSV で割引100%）
- 12/10 までの累計 4,639分（超過 1,639分 ≒ $9.8）。残り 3,361分
- 12/11 からのペースごとの届く日（JST の日。Billing は UTC の日で数え、停止の反映に時間差がある）:
  - 12/1〜10 の平均（1日 464分）: 12/18
  - 一度きりの2本（12/1 の URL 検査 200分・12/8 の区分2 339分）を除いた平均（1日 410分）: 12/19
  - 開発の多かった 12/4〜9 の平均（区分2を除き 1日 559分）: 12/17
  - 410分/日に区分1（約540分）を足す: 12/17
- 月末（12/31）まで届かないのは、12/11〜31 の平均が1日 160分以下のとき（11/21〜30 の 89分/日なら届かない）
- 今のペースのまま月末まで使うと、12月の超過は 約 $61〜68（予算の約2倍）。③-a・③-b・③-e・③-f・② をすべて入れても1日 約140分減で、1日 約270分（410分のペースから）。それでも 12/23 前後に届く見込みで、コードの直しだけでは12月は予算に収まらない
- 予算に届くと月末まで mj の Actions が止まり、run-daily（取り込み・SNS ブック・最強戦・カレンダー）・regenerate-page などが動かなくなる見込み。mj-logs の同期（mj-logs の `sync-from-mj.yml`、public）は数えられない分なので止まらない見込み（推論。停止のときに Worker の dispatch がどう扱われるかはここから確かめていない）

### 4. 決定の記録

- 指示文の「決定（2026-12-11、平野さん）」の2行は平野さんの判断と読める。CLAUDE.md「作業ログ」は完了時に docs/decisions/<分野>.md へ足すとしているが、この指示の止まる条件「差分が docs/logs/CHAT-1211-WKP-46.md の外に出る」に当たるため書いていない（「判断が必要なこと」に挙げた）


### 5. cloudflare へ入れた・コメント

- 送る分は docs/logs/CHAT-1211-WKP-46.md だけ（`git diff --no-renames --name-only origin/cloudflare...HEAD`）。check-assets は走らない差なので手元で `python3 -m unittest discover -s scripts/tests` を流し、2,996件 OK
- 祖先の確かめが偽だったので `git merge origin/cloudflare` で取り込み（衝突なし、ほかのセッションのログ1件）、作業ブランチへ push してから確かめ直して `git push origin work/1211-wkp:cloudflare`（b8085a85cb..c51a436dd4）
- #564 と #298 に要約をコメントした（https://github.com/retroeater/mj/issues/564#issuecomment-7603639717 ・ https://github.com/retroeater/mj/issues/298#issuecomment-7603640174 ）。#298 は閉じたまま（本文・状態・ラベルは変えていない）

### 6. 回答と訂正（CHAT-1211-WKP-47 で追記）

- 回答（2026-12-11、平野さん。CHAT-1211-WKP-47 の指示文の決定）: 案A は12月だけ予算を $70 に上げた（2027-01-01 に $30 に戻す）。案B は行わない。案C・D・F を採る。案E・G は未回答。案H〜K は採らない前提（決定ではない）。指示文の決定の記録は CHAT-1211-WKP-47 で docs/decisions/automation.md に足す
- 訂正（③-b・案F）: 「新しい作業ブランチの最初の push（ログだけ）で check-assets が動いている（12月 56回・104分、月 約310分）」は誤り。CHAT-1211-WKP-47 で work/1211-wkp-ci を cloudflare から作り、ログだけのコミット 2b8d883932 を最初に push したところ、check-assets は起動しなかった（2分待って実行0件）。今の paths の絞りは新しいブランチの最初の push にも効いている。56回は「そのブランチで最初に check-assets が動いた実行」を最初の push と取り違えたもので、実際は後の push（docs/notes を変えたコミットや、別の未マージのブランチから作ったブランチのコミットを含む push）だった（先頭の3コミットの件名を見て確かめた）。案F で減る分は 0分

## 報告

- 状態: 判断待ち / 続き: CHAT-1211-WKP-47
- ブランチ: work/1211-wkp
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1211-WKP-46.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1211-wkp
- 確認用URL: なし
- マージ: ログと決定のみ（このログだけを cloudflare へ入れた。b8085a85cb..c51a436dd4 と、この最終ログの追いの push）
- issue: #564、#298（要約をコメント。#298 は閉じたまま）
- 判断が必要なこと:
  - 結論: 12/1〜10 は 4,639分（1日 464分、11月下旬の約5倍）。58% が作業ブランチ（check-assets 1,708分・作業ブランチの再生成 966分）。このペースでは 12/17〜19 に予算 $30 に届く。下の直しをすべて入れても12月は収まらない見込み（`## 経過`「3.」）
  - 案A 予算: 12月だけ予算を上げる（今のペースなら超過 約 $61〜68）か、$30 のまま 12/17〜19 ごろの停止を受け入れるか。推奨: 止まると run-daily と mj-logs の同期が月末まで止まるので、12/16 までに決める（予算の変更は平野さんの Billing の操作）
  - 案B 運用（④-b）: 並行する系列と作業ブランチへの push を減らす。回数に比例して減る（半分で月 約4,000分減）。コード変更なし。推奨（すぐ効くのはこれだけ）
  - 案C ③-a check-assets の1回を60秒未満にする（Python のテストを workers と同じ merge-base の判定で絞るなど）: 月 最大 約2,300分減。テストの見逃しの余地が出る。推奨（中身は別の指示で詰める）
  - 案D ③-e 作業ブランチの手動の all（dry_run）で楽天・note の取得を動かさない: 月 約600分減。取得の段の確かめ方が変わる。推奨（変更が小さい）
  - 案E ③-f B4 の見直し（作業ブランチの all をマージ前の1回に限る）: 月 約1,280分減（案D の後なら 約800分）。途中の版を確かめる手段が減る。2026-11-30 に採らなかった前提（月数十分）が崩れているので、見直すかを決めてほしい
  - 案F ③-b 新しいブランチの最初の push（ログだけ）で check-assets を動かさない: 月 約310分減。最初の push に成果物を入れた場合の検査が次の push まで遅れる。推奨（訂正: 最初の push では今も動いておらず、減る分は0分。`## 経過`「6.」）
  - 案G ④-a SNS ブックの区分1（約540分）を12月に回すか、1月に回すか（2026-12-08 の「12月に回す、1月には回さない」の見直し）
  - 案H ③-c concurrency の取り消し: 月 約120分減。推奨しない（BIL-14 のとおり小さい）
  - 案I ③-d cloudflare の取り込みの merge で check-assets を動かさない: 月 約800分減。マージ前の検査が無くなる。推奨しない
  - 案J ② run-daily の1分未満のジョブをまとめる: 月 約250分減（上限 約470分）。失敗の切り分け・再実行の単位・朝の報告のジョブ名・#668 の権限の分離を失う。推奨しない（BIL-14 のまま）
  - 案K ① API だけのジョブを Worker へ移す: xcyber だけなら月 約30分、全部で 約450分。書き直し・Secret の二重化・朝の報告の7節・10節の作り直しが要る。推奨しない
  - 指示文の「決定（2026-12-11）」の2行を docs/decisions/automation.md に足していない（止まる条件「差分がこのログの外に出る」に当たるため）。次の指示で足すか
  - 回答（2026-12-11、平野さん。CHAT-1211-WKP-47）: 案A は予算 $70（12月だけ）、案B は行わない、案C・D・F は採る、案E・G は未回答、案H〜K は採らない前提、決定の記録は WKP-47 で足す
- 未確認の項目:
  - 12月の請求額の実額: Billing の API はセッションから 403。平野さんが Billing の画面で 12/1〜の Billed amount を見る（見込みは 12/10 までで 約 $9.8）
  - 単価 $0.006 の公式の料金表での確かめ: docs.github.com にこのセッションから届かない。2026-11-09 の Billing の画面の申告値と11月の請求の一致で代えた
  - 予算 $30 に分数のほか（Actions の storage など）が数えられるか: 数えられるなら届く日は早まる。平野さんが Billing の画面で 12月の Actions の内訳（SKU）を見る
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 19392a3c）: https://github.com/retroeater/mj-logs/tree/main/guide/19392a3c

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/19392a3c/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/19392a3c/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/19392a3c/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/19392a3c/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/19392a3c/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/19392a3c/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/5188da3f.md
