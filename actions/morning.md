# 朝の報告用の異常（retroeater/mj）

- 書き出した時刻: 2026-12-09 14:11 JST（見た範囲: 2026-12-08 12:11 JST から。1・3・4節は開始か終了がこの後の実行）
- 書き出した実行の契機: workflow_dispatch（main）
- 異常だけを書く。全体は actions/status.md。判定は mj の scripts/morning_report.py（各ワークフローの直近 100 回まで）

## 1. 失敗など（結論が success・skipped 以外。実行中を含む。run-monthly.yml の予約の実行は開始から270分未満の実行中を除く）

- 2026-12-08 13:36 regenerate-page.yml failure（workflow_dispatch・work/1208-lvp）ジョブ「regenerate」 https://github.com/retroeater/mj/actions/runs/47987815091
- 2026-12-08 19:17 update-sns-book.yml failure（workflow_dispatch・work/1208-snb）ジョブ「update」 https://github.com/retroeater/mj/actions/runs/48037311919
- 2026-12-08 19:17 check-wayhome.yml failure（workflow_dispatch・work/1208-snb）ジョブ「check」 https://github.com/retroeater/mj/actions/runs/48037316014
- 2026-12-09 02:43 regenerate-page.yml cancelled（workflow_dispatch・work/1208-prp-note）ジョブ「regenerate」「wayhome_notice」 https://github.com/retroeater/mj/actions/runs/48121720825
- 2026-12-09 09:58 research-candidates.yml failure（workflow_dispatch・work/1209-rsc）ジョブ「research」 https://github.com/retroeater/mj/actions/runs/48200712809
- 2026-12-09 09:59 check-assets.yml failure（workflow_dispatch・work/1209-aic-reach）ジョブ「check」 https://github.com/retroeater/mj/actions/runs/48200893215
- 2026-12-09 10:00 research-candidates.yml failure（workflow_dispatch・work/1209-rsc）ジョブ「research」 https://github.com/retroeater/mj/actions/runs/48201072495
- 2026-12-09 10:46 check-assets.yml failure（push・work/1209-top）ジョブ「check」 https://github.com/retroeater/mj/actions/runs/48207686985
- 2026-12-09 14:09 check-assets.yml in_progress（push・work/1209-prp） https://github.com/retroeater/mj/actions/runs/48233847114
- 2026-12-09 14:09 regenerate-page.yml in_progress（workflow_dispatch・work/1209-prp） https://github.com/retroeater/mj/actions/runs/48233855248

## 2. 予約実行の未実行（予定から1時間以内は「遅れの可能性」。1時間を超えて始まった実行は「遅れて実行」）

なし

## 3. 所要時間の異常（cloudflare の実行だけ。基準は同じ種類〈cloudflare・予約の実行か手動か〉の直近20回。その中央値の3倍以上かつ中央値＋5分以上、または10分以上。run-monthly.yml の予約の実行だけは中央値と比べず270分以上。skipped は除く）

- 2026-12-09 12:00 regenerate-page.yml success（workflow_dispatch・cloudflare）所要 6分25秒（直近20回の中央値 1分17秒） https://github.com/retroeater/mj/actions/runs/48217572253
- 2026-12-09 13:50 regenerate-page.yml success（workflow_dispatch・cloudflare）所要 6分28秒（直近20回の中央値 1分17秒） https://github.com/retroeater/mj/actions/runs/48231526144

## 4. 初回成功（cloudflare の実行だけ。それ以前の cloudflare の実行に success が無いもの）

なし

## 5. 未報告のログ（`## 報告` の節が無い）

- CHAT-1209-AIC-110.md（着手 2026-12-09 14:08 JST） https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1209-AIC-110.md
- CHAT-1209-PRP-151.md（着手 2026-12-09） https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1209-PRP-151.md
- CHAT-1209-RYO-19.md（着手 2026-12-09） https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1209-RYO-19.md
- CHAT-1209-SRV-03.md（着手 2026-12-09） https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1209-SRV-03.md

## 6. Actions の使用量（mj。ジョブごとに1分へ切り上げた見積もり、日付は JST。前日が240分以上か、月の累計が含まれる3,000分の50%・75%を超えたとき）

- 前日（12/8）: 集計中
- 12月の累計（12/1〜12/8）: 集計中（7/8日）

## 7. 国家サイバー統括室の投稿（@cyber_forecast、直近36時間。取得は run-daily.yml のジョブ xcyber。「なし」は投稿なし、「取得できず」は取れなかった日）

- 2026-12-08 10:56 JST https://x.com/cyber_forecast/status/2130119272391405740
  > 【更新情報】
  > 米国時間2026年12月7日、Microsoft Edgeの更新プログラムが公開されました。
  > 本件更新（158.0.4370.61）にはセキュリティ修正が含まれています。更新が配信されましたら忘れずにアップデートしてください。
  > https://t.co/rnSFlgax8X
  - リンク: https://learn.microsoft.com/en-us/deployedge/microsoft-edge-relnotes-security

## 8. mj-logs へ写さなかったファイル（鍵の形を含む。値は出さない。判定は mj の scripts/sync_guides.py の secret_kinds）

なし

## 9. 開いている常設 issue（ラベル「種類: 常設」。行頭の【新】は見た範囲に開いた・開き直した・コメントが付いたもの。最終更新は issue の更新日〈JST〉）

- #713 Worker のテストの失敗（毎朝の運行）（最終更新 2026-12-05） https://github.com/retroeater/mj/issues/713
- #679 ログ: 毎日確かめる投稿（最終更新 2026-12-09） https://github.com/retroeater/mj/issues/679
- #572 ABEMA の新しい回の知らせ（毎週土曜）（最終更新 2026-12-05） https://github.com/retroeater/mj/issues/572
- 【新】#568 転送（リダイレクト）の四半期の棚卸し（最終更新 2026-12-09） https://github.com/retroeater/mj/issues/568
- #545 帰り道の新しい回（最終更新 2026-12-01） https://github.com/retroeater/mj/issues/545
- #506 予約実行の起動（最終更新 2026-12-01） https://github.com/retroeater/mj/issues/506
- #481 予定表の変化（最終更新 2026-11-03） https://github.com/retroeater/mj/issues/481
- #475 /live の未登録の名前（最終更新 2026-11-26） https://github.com/retroeater/mj/issues/475
- #426 道場部ゲストの取り込み（最終更新 2026-11-30） https://github.com/retroeater/mj/issues/426
- #357 作業ログ: 自動削除の条件外のログ（最終更新 2026-12-07） https://github.com/retroeater/mj/issues/357
