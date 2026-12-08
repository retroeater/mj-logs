# 朝の報告用の異常（retroeater/mj）

- 書き出した時刻: 2026-12-09 04:03 JST（見た範囲: 2026-12-08 02:03 JST から。1・3・4節は開始か終了がこの後の実行）
- 書き出した実行の契機: workflow_dispatch（main）
- 異常だけを書く。全体は actions/status.md。判定は mj の scripts/morning_report.py（各ワークフローの直近 100 回まで）

## 1. 失敗など（結論が success・skipped 以外。実行中を含む。run-monthly.yml の予約の実行は開始から270分未満の実行中を除く）

- 2026-12-08 04:13 research-candidates.yml queued（workflow_dispatch・cloudflare） https://github.com/retroeater/mj/actions/runs/47899610594
- 2026-12-08 09:15 dependabot-updates failure（dynamic・cloudflare）ジョブ「Dependabot」 https://github.com/retroeater/mj/actions/runs/47952118519
- 2026-12-08 13:36 regenerate-page.yml failure（workflow_dispatch・work/1208-lvp）ジョブ「regenerate」 https://github.com/retroeater/mj/actions/runs/47987815091
- 2026-12-08 19:17 update-sns-book.yml failure（workflow_dispatch・work/1208-snb）ジョブ「update」 https://github.com/retroeater/mj/actions/runs/48037311919
- 2026-12-08 19:17 check-wayhome.yml failure（workflow_dispatch・work/1208-snb）ジョブ「check」 https://github.com/retroeater/mj/actions/runs/48037316014
- 2026-12-09 02:26 check-assets.yml failure（push・work/1208-prp-note）ジョブ「check」 https://github.com/retroeater/mj/actions/runs/48118323481
- 2026-12-09 02:43 regenerate-page.yml cancelled（workflow_dispatch・work/1208-prp-note）ジョブ「regenerate」「wayhome_notice」 https://github.com/retroeater/mj/actions/runs/48121720825
- 2026-12-09 02:44 check-assets.yml failure（push・work/1208-prp-note）ジョブ「check」 https://github.com/retroeater/mj/actions/runs/48121894437
- 2026-12-09 04:00 regenerate-page.yml in_progress（workflow_dispatch・work/1208-prp-note） https://github.com/retroeater/mj/actions/runs/48136884284
- 2026-12-09 04:00 run-daily.yml in_progress（workflow_dispatch・cloudflare） https://github.com/retroeater/mj/actions/runs/48136908545

## 2. 予約実行の未実行（予定から1時間以内は「遅れの可能性」。1時間を超えて始まった実行は「遅れて実行」）

なし

## 3. 所要時間の異常（cloudflare の実行だけ。基準は同じ種類〈cloudflare・予約の実行か手動か〉の直近20回。その中央値の3倍以上かつ中央値＋5分以上、または10分以上。run-monthly.yml の予約の実行だけは中央値と比べず270分以上。skipped は除く）

- 2026-12-08 01:58 research-candidates.yml success（workflow_dispatch・cloudflare）所要 13分59秒（直近20回の中央値 8分37秒） https://github.com/retroeater/mj/actions/runs/47872921657
- 2026-12-08 02:13 research-candidates.yml success（workflow_dispatch・cloudflare）所要 11分44秒（直近20回の中央値 8分37秒） https://github.com/retroeater/mj/actions/runs/47876032720
- 2026-12-08 02:25 research-candidates.yml success（workflow_dispatch・cloudflare）所要 11分05秒（直近20回の中央値 8分37秒） https://github.com/retroeater/mj/actions/runs/47878560062
- 2026-12-08 02:36 research-candidates.yml success（workflow_dispatch・cloudflare）所要 11分46秒（直近20回の中央値 8分37秒） https://github.com/retroeater/mj/actions/runs/47880874474
- 2026-12-08 02:48 research-candidates.yml success（workflow_dispatch・cloudflare）所要 12分01秒（直近20回の中央値 8分37秒） https://github.com/retroeater/mj/actions/runs/47883265813
- 2026-12-08 03:01 research-candidates.yml success（workflow_dispatch・cloudflare）所要 12分30秒（直近20回の中央値 8分37秒） https://github.com/retroeater/mj/actions/runs/47885630675
- 2026-12-08 03:13 research-candidates.yml success（workflow_dispatch・cloudflare）所要 10分15秒（直近20回の中央値 8分37秒） https://github.com/retroeater/mj/actions/runs/47888171249
- 2026-12-08 03:34 research-candidates.yml success（workflow_dispatch・cloudflare）所要 10分17秒（直近20回の中央値 8分37秒） https://github.com/retroeater/mj/actions/runs/47892243024
- 2026-12-08 03:53 research-candidates.yml success（workflow_dispatch・cloudflare）所要 10分05秒（直近20回の中央値 8分37秒） https://github.com/retroeater/mj/actions/runs/47895976537

## 4. 初回成功（cloudflare の実行だけ。それ以前の cloudflare の実行に success が無いもの）

なし

## 5. 未報告のログ（`## 報告` の節が無い）

- CHAT-1209-PRP-131.md（着手 2026-12-09） https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1209-PRP-131.md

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
