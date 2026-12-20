# CHAT-1219-WKP-71

- 着手日時: 2026-12-19
- 対象issue: #564
- ブランチ: work/1219-wkp
- 着手時HEAD: a0595dcc05

## 指示

【Claude作成】Claude Code 向け指示：1月の Actions を月 $30 に収めるために、さらに減らせる所を洗い出す（調査だけ）

Chat-Ref: CHAT-1219-WKP-71

マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1219-wkp を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1219-wkp の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1219-wkp を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
1月から Actions の予算を $30 に戻す（Stop usage はオン）。今のペースのままだと1月下旬に上限に届き、毎朝の運行が止まるおそれがある（チャット側の推計）。止まらずに月 $30 に収めるため、12/12〜18 の使い方の内訳を出し、さらに減らせる所を、減る分の見込みつきで洗い出す。この指示ではコード・ワークフロー・文書は変えない。

### 決定（2026-12-19、平野さん）
- 使用量の目標額は月 $30。1/1 に予算を $70 から $30 に戻す（2026-12-11 の決定どおり。Stop usage はオンのまま）
- 1月に上限に届かないよう、さらに減らす調査を今入れる（月 $50 に上げる案・1月上旬に実測を見てから決める案は採らなかった）
- 作業ブランチの「2回目の all を止める仕組み」は足さない（12/12〜18 の作業ブランチの再生成は1日 約44分で、12/1〜10 の約94分から約半分に減ったため。12/11 の決定の「減っていなければ足す」に当たらない）
- 2026-12-11 の「SNS ブックの区分1 を回すと決めたときに、調べもの（種別 G）の並行化を伺う」は、区分1 が 12/08〜09（SNB の系列）に既に回し終えていたので、伺うことが無くなった（チャット側の確かめ。平野さんに報告済み）

### 前提（チャット側。平野さんの決定ではない）
- 2026-12-19 にチャット側が mj-logs の actions/usage.json と REST で見た値（数え直すこと）:
  - 1日の分数: 12/1〜10 は平均 464分、12/12〜18 は平均 322分。12月の累計は 7,369分（12/18 まで）
  - 12/12〜18 の check-assets.yml: 277回（workflow_dispatch 265回・push 12回）、ジョブごとに1分へ切り上げて計 455分
  - 12/12〜18 の regenerate-page.yml: 作業ブランチ 91回・307分、cloudflare 56回
  - 作業ブランチの all: 7日で18回、同じブランチで2回以上は3件
- 平野さんの Billing の画面の値（スクリーンショット）: 2026-12-11 08:10 JST に $9.97 / $50、2026-12-19 22:50 JST に $27.34 / $70（Actions の予算）。この間は1日 約$2。分を金額に直すときは、この2点と usage.json の同じ期間の分数から、1分あたりの請求額を出して使う（単価を記憶から書かない）。1月は月初に無料分があるので、その分数は docs/notes/github-actions.md など mj の文書に書かれた値を使い、無ければ「未確認」と書いて、12月に無料分を使い切った日（usage.json の累計と請求の増え始め）から推し量る
- 残る大きな使い方の候補（12/11 の申送りの値。12/1〜10）: 作業ブランチでの再生成 938分、cloudflare での手動実行 540分、毎朝の運行 492分。12/12〜18 は check-assets の手動実行が1日 約38回あり、今は大きな項目の一つ
- 採らないと決まっている案（蒸し返さない）: public のリポジトリへ移す、並行するセッションを減らす運用、check-assets の concurrency、毎朝の運行専用の public リポジトリ、最強戦の再生成を月曜の予約からも外す、X の投稿 → log/ と道場部ゲスト・誕生日・帰り道・速報の周期を変える。URL 検査を Worker へ移す案は保留（優先度低）。docs/decisions/automation.md の 12/11〜12/12 の WKP の節と、メモリーに無いものは実物の docs で確かめる

## 手順
1. #564 に着手中のコメントを書く（本文・状態・ラベルは変えない）。docs/decisions/automation.md の WKP の節（2026-12-11 以降）を読み、採らない案・保留の案を確かめる。
2. REST で 2026-12-11T15:00Z〜2026-12-18T15:00Z の全ワークフローの run を集め、ジョブごとに1分へ切り上げた分を、ワークフロー × イベント（schedule・workflow_dispatch・push・workflow_call など）× ブランチ（cloudflare・work/*）で集計する。check-assets の手動実行は、ブランチごとの回数（1ブランチで2回以上の件数）と、差分が docs だけだったのに回した回数（分かる範囲で）も出す。毎朝・毎週・毎月の運行は、本（ジョブ）ごとの分数の上位10を出す。集計のスクリプトと結果は docs/notes/cloud-sessions.md「作業ファイルの置き場所」に置く。
3. 集計から、12月の 1分あたりの請求額と、1月の見込み（今のペースのまま・無料分を引いた後）を出し、月 $30 に収めるのに要る1日の分数を出す。そのうえで減らす案を、1件ずつ「何を・どう変える・減る分（1日の分・1月の金額）・損（遅れる・見えなくなるもの）・手間（指示の大きさ）」で表にする（採らない・保留の案は入れない）。案を全部入れても月 $30 に収まらないときは、その差と、届く日の見込みを書く。#564 に要約（1月の見込み・要る1日の分数・案の件数と減る分の合計）とログの URL をコメントする。

## 止まる条件
- #564 に他セッションの着手中コメントがある
- 差分に docs/logs/・docs/decisions/ 以外が入った（直しは、すぐできそうでも行わず、表の案に書く）
- 調べのためにワークフローを手動実行しようとした（実行しない。過去の run を REST で読む）
- REST の取得が1時間に5,000件の上限に近づいた（それまでの分で集計し、取れなかった範囲を書いて進める。止まらない）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる。hook が検査の無いことを理由に止めたときは、理由の文のとおりに検査を1回実行してやり直してよい）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。1月の見込み・月 $30 に要る1日の分数・案の表の要約と、#564 のコメントの URL を書く。平野さんに1件ずつ伺うことは「判断が必要なこと」に、減る分の大きい順に書く
- 決定は docs/decisions/automation.md に足す（上の「決定」の4点）
- マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1219-WKP-71.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 同じ Chat-Ref のコミット: なし（`git log --all --grep=CHAT-1219-WKP-71`）。`WKP` は既存の系列（最初の指示ではない）
- 0章: 指示欄の末尾が指示文の最後の行と一致
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし
- #564: open。最後のコメントは 2026-12-13 の申送りで、他セッションの着手中コメントなし。着手中のコメント https://github.com/retroeater/mj/issues/564#issuecomment-7868332681
- 作業ブランチ: work/1219-wkp を origin/cloudflare（a0595dcc05）まで進めてから着手。ログだけを先に push（36a9e4bb3c）
- docs/decisions/automation.md の 2026-12-11〜12-13 の WKP の節を読んだ。採らない・保留の案は指示文の「前提」のとおり。加えて、CHAT-1212-WKP-61 で「毎日のまま」と決めた本のうち、指示文の「採らない案」に名前の無い **画像の検知の check・saikyo** も毎日のままの決定として扱い、案に入れなかった。CHAT-1211-WKP-52 の「平野さんが手で更新するシートを読む再生成」の検討は、その後 最強戦（週1）・書籍（変更の検知）で入っており、残る live: regenerate は層1（毎日変わる）を読むので案にしていない

### 集め方

- REST（`actions/runs?created=…`・`runs/{id}/jobs?filter=all`、UA は `mj-internal-usage-survey`）で、2026-12-10T23:00Z〜2026-12-19T14:00Z に作られた run 2,111件と全ジョブを取った（呼び出し 約2,250回。残りは 14,183/15,000 で、上限に近づいていない）。ワークフローは1つも手動実行していない
- 数え方は scripts/actions_usage.py の `job_minutes` と同じ（skipped・時刻なし・0秒以下を除き、ジョブごとに1分へ切り上げ）。JST の日ごとの和は mj-logs の actions/usage.json と全日一致（12/12 248・12/13 557・12/14 305・12/15 389・12/16 318・12/17 107・12/18 333）
- スクリプト（fetch.py・agg.py）と取得した JSON は scratchpad に置いた使い捨て（指示の止まる条件で scripts/ にコミットできないため。docs/notes/cloud-sessions.md「作業ファイルの置き場所」の「使い捨てであることをログに書く」の側）。後の指示で数え直すときは、同じ API と上の数え方で足りる
- 「差分が docs だけ」の判定は .claude/hooks/mj-git-guard.py の `check_triggering` と同じ（docs/ の下で、.html・docs/notes/・docs/handover.md・docs/instruction-template.md でないもの）。比べる相手は、run を作った時刻の origin/cloudflare（`rev-list -1 --first-parent --before=<作成時刻>`）との merge-base

### 前提の数え直し（12/12〜18 JST = 2026-12-11T15:00Z〜12-18T15:00Z）

| 前提の値（チャット側） | 数え直し | 一致 |
|---|---|---|
| 12/1〜10 平均 464分/日 | 4,639分 / 10日 = 463.9 | 一致 |
| 12/12〜18 平均 322分/日 | 2,257分 / 7日 = 322.4 | 一致 |
| 12月の累計 7,369分（12/18 まで） | 4,639 + 473 + 2,257 = 7,369 | 一致 |
| check-assets 277回（手動 265・push 12）、455分 | 手動 265回 440分（work/* 264・cloudflare 1）＋ push 12回 15分 = 455分 | 一致 |
| regenerate-page 作業ブランチ 91回・307分、cloudflare 56回 | 作業ブランチ 91回・307分、cloudflare 56回（push 51回 165分・手動 5回 18分） | 一致 |
| 作業ブランチの all 7日で18回、同じブランチで2回以上は3件 | 18回（dry_run 8回を含む）。2回以上は **4件**（work/1213-top 5回・work/1215-anl 3回・work/1213-sug 2回・work/1214-sug 2回） | 件数が1件違う（数え方の違いとみる。決定3の根拠〈1日の分〉は変わらない） |
| check-assets の手動実行 1日 約38回 | 265 / 7 = 37.9 | 一致 |

### 内訳: ワークフロー × イベント × ブランチ（12/12〜18、計 2,257分）

| 分 | 回 | ワークフロー | イベント | ブランチ |
|---|---|---|---|---|
| 650 | 115 | research-candidates | workflow_dispatch | work/* |
| 438 | 264 | check-assets | workflow_dispatch | work/* |
| 346 | 7 | run-daily | workflow_dispatch（Worker からの起動） | cloudflare |
| 307 | 91 | regenerate-page | workflow_dispatch | work/* |
| 165 | 51 | regenerate-page | push | cloudflare |
| 44 | 1 | run-daily | workflow_dispatch | work/* |
| 39 | 38 | regenerate-sitemap | push | cloudflare |
| 34 | 12 | fetch-redirect-counts | workflow_dispatch | work/* |
| 27 | 25 | mark-issue-events | issues | cloudflare |
| 26 | 11 | update-sns-book | workflow_dispatch | work/* |
| 24 | 1 | run-weekly | workflow_dispatch（Worker） | cloudflare |
| 20 | 8 | check-sheets-reader | workflow_dispatch | work/* |
| 18 | 5 | regenerate-page | workflow_dispatch | cloudflare |
| 15 | 12 | check-assets | push | work/* |
| 15 | 5 | regenerate-saikyo | workflow_dispatch | cloudflare |
| 13 | 8 | import-houou-ampai | workflow_dispatch | work/* |
| 12 | 3 | mark-issue-events-trial | push | work/* |
| 11 | 1 | run-weekly | workflow_dispatch | work/* |
| 11 | 1 | fetch-youtube | workflow_dispatch | cloudflare |
| 8 | 3 | oneoff-text-audit | workflow_dispatch | cloudflare |
| 8 | 3 | check-sheets-reader | workflow_dispatch | cloudflare |
| 8 | 1 | run-monthly | workflow_dispatch | work/* |
| 5 | 1 | check-meibo | workflow_dispatch | cloudflare |
| 4 | 4 | fetch-cyber-forecast | workflow_dispatch | work/* |
| 3 | 1 | regenerate-saikyo | workflow_dispatch | work/* |
| 3 | 1 | fetch-redirect-counts | workflow_dispatch | cloudflare |
| 2 | 1 | check-assets | workflow_dispatch | cloudflare |
| 1 | 1 | sync-books-calendar | workflow_dispatch | work/* |
| 0 | 812 | check-build-failure | check_run | cloudflare（ジョブはすべて skipped か0秒） |

- 毎朝・毎週・毎月の運行は Worker（mj-scheduler）が workflow_dispatch で起動するので、イベントは schedule でなく workflow_dispatch に出る。schedule のイベントの run は期間内に0件
- 指示文の「残る大きな使い方」に無かった **research-candidates の手動実行（RSC の系列の作業ブランチ）が 650分（1日 約93分）で最大**。日ごとは 12/13 242分（work/1213-rsc 34回 234分ほか）・12/15 173分（work/1214-rsc-prof 17回 164分ほか）・12/16 192分（work/1216-rsc-74 25回 147分ほか）・ほかの日 3〜41分。所要の 558分が段「実行」（Claude の API の Web 検索の待ちが主体。CHAT-1211-WKP-52 の C-3）で、research_candidates.py は1人ずつ順に呼ぶ（並行なし）
- cloudflare での手動実行（運行を除く）は 70分（1日 約10分）。12/1〜10 の 540分（1日 54分）から大きく減った
- 作業ブランチの再生成 307分の内訳: 対象ページ指定 73回 162分（コミットする 38回 73分・dry_run 27回 72分・check 8回 17分）、all 18回 145分（コミットする 10回 94分・dry_run 8回 51分）。コミットする all 9回で段「楽天の書影を取得」が 237〜263秒ずつ動いた（dry_run の all では動かない。CHAT-1211-WKP-47 の案D）

### check-assets の手動実行（12/12〜18）

- 265回・440分。ブランチ 110本、2回以上のブランチ 59本（その回数の計 214回。各ブランチの2回目以降は 155回）。同じコミットで2回以上は0回。結果は success 260・failure 5
- 1回の課金: 1分 103回・2分 149回・3分 13回。ジョブの所要の中央値 62秒・90パーセンタイル 79秒（1分の境の直上に固まっている）。段ごとの中央値: 「Python のテスト」38秒・「リポジトリをチェックアウト」10秒（`fetch-depth: 0`）・「共通の部品のテスト」4秒・「Python の依存をインストール」4秒・「Worker のテスト」0秒（平均 4.5秒）
- **差分が検査の要らないパスだけだったのに回した回: 76回・131分**（その時点の cloudflare との差。hook はこの差なら success を求めずに通す〈mj-git-guard の `check_assets_problem` の (c)〉）。ほかに、同じブランチの前回の手動実行から検査の要らないパスだけが変わった回が 21回・31分（cloudflare との差には検査の要るパスがある回）
- 検査の要るパスを含む 189回（309分）の所要: 60秒以下 75回・60〜70秒 80回・70〜80秒 19回・80秒超 15回
- 手順の文書（docs/notes/branch-operations.md「マージするとき」）は「cloudflare へ push する前に、作業ブランチで検査を1回手動実行し、success を待つ」で、差が検査の要らないパスだけのときに回さなくてよいとは書いていない（hook は通す）。76回はこれに従った回とみる

### 毎朝・毎週・毎月の運行（本ごと、12/12〜18）

- run-daily: cloudflare 7回 346分（1日 49.4分）＋作業ブランチ 1回 44分。ジョブ 45種。上位10（課金の分・回・所要の平均）:

| 本 | 分 | 回 | 平均（秒） |
|---|---|---|---|
| live / update | 32 | 8 | 216 |
| images / check | 32 | 8 | 193 |
| sns / regenerate / regenerate | 20 | 5 | 211 |
| live / regenerate / regenerate | 18 | 7 | 124 |
| dojo / sync | 16 | 8 | 77 |
| birthday / sync | 15 | 8 | 74 |
| images / sns_book | 15 | 3 | 292 |
| builds / patrol | 14 | 8 | 66 |
| sns / update | 13 | 8 | 66 |
| images / saikyo | 13 | 8 | 71 |

- run-weekly: cloudflare 1回 24分（12/14）＋作業ブランチ 1回 11分。上位: youtube / regenerate / regenerate 9分（485秒）・logs / cleanup 4分・meibo / meibo 4分・branches / delete 3分・webanalytics 2分・unregistered / check 2分・meibo / ampai 2分・meibo / ampai_issue 2分・unregistered / check_issue 2分・meibo / meibo_issue 2分
- run-monthly: 期間内に予約の回なし（作業ブランチ work/1215-anl の手動 1回 8分: redirects / fetch 2分・hits / fetch 2分・closed / convert 1分・closed-issue 1分・redirects / comment 1分・hits / comment 1分）
- 運行の3本の全ジョブ 287件: 課金 433分に対し実所要 259分。1分の課金のジョブ（60秒以下）が 203件。run-daily の30秒以下の知らせ・前回の値のジョブ（live / unused_prev・live / notice・live / yotei / notice・dojo / notice・wayhome / prev・images / check_issue・images / saikyo_issue・xconvert-issue・logs）は1日 9件・9分
- regenerate-page の houou_seat_issue（知らせのジョブ）は cloudflare の push 28回・run-daily 4回で計 32分（1日 約4.6分）

### 単価・1月の見込み

- 1分あたりの請求額: Billing の2点（2026-12-11 08:10 JST $9.97、2026-12-19 22:50 JST $27.34）の差 $17.37 を、同じ間（2026-12-10T23:10Z〜12-19T13:50Z）に作られた run の分 2,887分で割って **約 $0.0060/分**（$0.006017）。docs/notes/github-actions.md の 11月の実績の $0.006 と合う。請求の反映の遅れと、間をまたぐ run の分はならしていない
  - 1点目の確かめ: 12月の累計（usage.json）は 12/08 に 3,000分を超え（12/07 まで 2,608・12/08 1,017）、12/11 08:10 までの超過は 約1,650分 × $0.006 ≒ $9.9 で、$9.97 と合う
- 含まれる分: 月 3,000分（docs/notes/github-actions.md「Actions の使用量（実測、#298）」・scripts/actions_usage.py の `INCLUDED_MINUTES`。mj-logs〈public〉の分は数えられていない）
- **1月の見込み（12/12〜18 のペースのまま）: 322.4分/日 × 31日 ＋ 毎月の運行 約45分 ≒ 10,040分。含まれる 3,000分を引いて 7,040分 × $0.0060 ≒ $42**。月 $30 には **1/25 ごろ**に届く（45 ＋ 322.4 × d が 3,000 ＋ 30 ÷ 0.006017 = 7,986分に届く d ≒ 24.6）
  - 毎月の運行の 約45分は見込み（URL 検査の並行の見込み 約30分〈github-actions.md の run-monthly の行〉＋ほかの本 約10〜15分。2027-01-01 が初めての予約の並行の回で、未実測）。毎週の運行は期間に1回（月曜）入っているので、ペースに含まれる
- **月 $30 に収めるのに要る1日の分: (7,986 − 45) ÷ 31 ≒ 256分**（今のペースから 1日 約66分〈約20%〉減らす）
- 調べもの（research-candidates の手動実行、1日 約93分）が1月に無ければ: 229.6分/日 → 1月 約7,160分 → $25 で収まる。逆に、同じペースで続けば下の案の1〜6をすべて入れて収まる。**1月の見込みは、RSC の調べものを1月にどれだけ回すかで決まる**

### 減らす案（採らない・保留の案は入れない）

金額は 1日の分 × 31日 × $0.006017。減る分は 12/12〜18 の実績からの見込み。

| # | 何を | どう変える | 減る分（1日・1月） | 損（遅れる・見えなくなるもの） | 手間 |
|---|---|---|---|---|---|
| 1 | research-candidates（scripts/research_candidates.py） | 1人ずつ順に呼んでいる調べものを、4本の並行にする（CHAT-1211-WKP-52 の C-3 の種別 G の案を、種別を問わない形で。Anthropic の上限は組織単位で、Start tier の Haiku 5.5 で 4,000 RPM・2,000,000 ITPM〈WKP-52 で確かめた値〉） | 約55〜60分・約 $10〜11（12/12〜18 と同じペースで調べものを回す場合。段「実行」558分の約4分の3。回さなければ0） | 速くなる側で遅れは無い。ログの行が人ごとに混ざって読みにくくなる。429 のときの待ちの作りが要る。並行で API の請求の速さが上がる（総額は同じ） | 中（スクリプト・検査、1指示。URL 検査の並行化〈WKP-56〜59〉と同じ型） |
| 2 | check-assets の手動実行の手順 | 差（その時点の origin/cloudflare との差）が検査の要らないパスだけなら手動実行しない、と docs/notes/branch-operations.md「マージするとき」に書く（hook はすでに通す。判定は変えない） | 約19分・約 $3.5 | なし（hook が求めない検査で、検査の要るパスを含まない） | 小（文書1か所。ガイド文に規則を足すので「知見 → 選んだ層 → 理由」の表が要る） |
| 3 | check-assets.yml の1回 | 中央値 62秒・60〜70秒に 80回あるので、10〜20秒縮めて 60秒以下にそろえる（候補: チェックアウトの `fetch-depth: 0` を要る深さにする〈10秒〉、Python のテストの遅いものを測って直す〈38秒。CHAT-1211-WKP-48〜50 と同じ進め方〉） | 約11〜17分・約 $2〜3（2 を入れた後の残り 189回で数えた） | なし（検査の中身は同じ）。CI の所要は回ごとに 約15秒ぶれる（WKP-51）ので、効きは境の近くの回だけ | 中（測ってから直す。1〜2指示） |
| 4 | 知らせ・前回の値の短いジョブ | run-daily の30秒以下のジョブ9件と regenerate-page の houou_seat_issue を、前のジョブの段にまとめる | 約9〜13分・約 $1.7〜2.4（まとめた先が1分の境を超える分だけ減りが小さい） | issues: write などの権限を、外のデータを読んで鍵を持つジョブに持たせることになる（知らせを分けたジョブにしているのは、権限をそのジョブに絞るため。github-actions.md の run-monthly の closed-issue の記述と同じ考え）。どのジョブが落ちたかが見えにくくなる | 中〜大（ワークフロー 6〜7本、手動実行で確かめる。1〜2指示） |
| 5 | 作業ブランチの all（コミットする回） | 段「楽天の書影を取得」を作業ブランチでは動かさない（cloudflare の all〈月曜の運行〉では今のまま。dry_run は CHAT-1211-WKP-47 の案D で既に動かない） | 約5〜6分・約 $1.0 | 作業ブランチの all で書影の新しい取得が無い（cloudflare の月曜の all で取る）。書影が変わった本は最大7日、古い書影か無いまま | 小（`if:` の1条件・文書1行、手動実行で確かめる） |
| 6 | run-daily の小さな本 | live / update の段「テスト」（約48秒、マージ前の check-assets と同じテスト）を外す・workers（Worker のテスト、#713）を毎週にする | 約2〜3分・約 $0.4〜0.6 | live / update のテストが落ちる日の気付き（マージ前に回るので実害は小さい）。Worker のテストの失敗（依存の変化など）の気付きが最大7日遅れる（#713 で毎朝にした決定を覆す） | 小〜中（1指示） |

- 合計: 1〜6 をすべて入れて 約101〜118分/日・約 $19〜22/月。12/12〜18 のペース（322分/日）から引くと 約204〜221分/日 → 1月 約 $20〜23 で、月 $30 に収まる
- 1 を入れずに調べものを同じペースで回す場合: 2〜6 で 約46〜58分/日・約 $9〜11/月 → 264〜276分/日 → 1月 約 $31〜34 で、**月 $30 に 約 $1〜4 届かない**（上限に届くのは 1/29〜1/31 ごろ）。調べものを回さなければ、案が無くても $25 で収まる
- 案にしなかったもの: cloudflare の push の再生成（165分。コードのマージで要る）・regenerate-sitemap（39分、.html の push で要る）・mark-issue-events（27分、closed・reopened だけで既に絞ってある）・live / regenerate（層1 が毎日変わる）・sns / regenerate（すでに変更の検知あり）

### 決定・コメント・cloudflare

- 決定の4点を docs/decisions/automation.md の「2026-12-19（CHAT-1219-WKP-71、#564）」の節に足した
- #564 に要約のコメント: https://github.com/retroeater/mj/issues/564#issuecomment-7868698138
- 差分は docs/logs/CHAT-1219-WKP-71.md と docs/decisions/automation.md だけ（ドキュメントのみなので cloudflare へ入れる）
- push の前に origin/cloudflare が進んでいた（他セッションの docs のコミット）ので取り込んだ（衝突なし）。再 fetch して `git merge-base --is-ancestor origin/cloudflare HEAD` が真を確かめ、`git push origin work/1219-wkp:cloudflare` で `9f16961f47..09dc3a0e32`。この範囲を書いたログは docs/logs だけの追いの push で入れる

## 報告

- 状態: 判断待ち / 続き: CHAT-1220-WKP-72
- ブランチ: work/1219-wkp
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1219-WKP-71.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1219-wkp
- 確認用URL: なし（docs のみ）
- マージ: ログと決定のみ（ドキュメントのみの変更。cloudflare 9f16961f47..09dc3a0e32 と、このログの追いの push）
- issue: #564（着手中 https://github.com/retroeater/mj/issues/564#issuecomment-7868332681 ・要約 https://github.com/retroeater/mj/issues/564#issuecomment-7868698138 ）
- 1月の見込み: 12/12〜18 のペース（322分/日）のままなら 約10,040分・約 $42（1分 約 $0.0060、含まれる 3,000分を引いた後）。月 $30 には 1/25 ごろに届く。最大の項目は research-candidates の手動実行（RSC の系列、1日 約93分）で、これが無ければ約 $25 で収まる
- 月 $30 に要る1日の分: 約256分（今から 1日 約66分減らす）
- 案の表の要約: 6件・合計 約101〜118分/日（約 $19〜22/月）。全部入れて 1月 約 $20〜23。1（調べものの並行化）を入れずに調べものを同じペースで回すと 約 $31〜34 で 約 $1〜4 届かない（1/29〜1/31 ごろに上限）
- 判断が必要なこと（減る分の大きい順）:
  - 1月に RSC の調べもの（research-candidates の手動実行）を 12/12〜18 と同じくらい回すか。回すなら、案1（research_candidates.py を4本の並行にする。約55〜60分/日・約 $10〜11/月）を入れるか
  - 案2: 差が検査の要らないパスだけのときは check-assets を手動実行しない、と docs/notes/branch-operations.md に書くか（約19分/日・約 $3.5/月。hook の判定は変えない）
  - 案3: check-assets の1回を60秒以下にそろえる調べと直しを入れるか（約11〜17分/日・約 $2〜3/月）
  - 案4: run-daily の短い知らせのジョブ9件と regenerate-page の houou_seat_issue を前のジョブにまとめるか（約9〜13分/日・約 $1.7〜2.4/月。issues: write を鍵を持つジョブに持たせることになる）
  - 案5: 作業ブランチの all（コミットする回）で楽天の書影を取らないようにするか（約5〜6分/日・約 $1.0/月）
  - 案6: run-daily の live / update の段「テスト」を外し、workers を毎週にするか（約2〜3分/日・約 $0.4〜0.6/月。#713 の毎朝の決定を覆す）
  - 指示文の前提の「同じブランチで2回以上の all は3件」は、数え直すと4件（work/1213-top・work/1215-anl・work/1213-sug・work/1214-sug）。決定3（1日の分を根拠にした判断）は変わらないので、そのまま記録した
- 未確認の項目: 毎月の運行の 約45分は見込み（URL 検査の並行の初めての予約の回が 2027-01-01。その日の run-monthly の分を mj-logs の actions/usage.json で見れば確かめられる）。1分あたりの請求額は Billing の2点と run の作成時刻で割った値で、請求の反映の遅れはならしていない
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj e198a000）: https://github.com/retroeater/mj-logs/tree/main/guide/e198a000

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/e198a000/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/e198a000/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/e198a000/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/e198a000/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/e198a000/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/e198a000/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/e198a000.md
