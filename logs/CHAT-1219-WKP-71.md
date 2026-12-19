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

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj a0595dcc）: https://github.com/retroeater/mj-logs/tree/main/guide/a0595dcc

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/a0595dcc/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/a0595dcc/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/a0595dcc/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/a0595dcc/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/a0595dcc/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/a0595dcc/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/7ab9338f.md
