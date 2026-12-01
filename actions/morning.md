# 朝の報告用の異常（retroeater/mj）

- 書き出した時刻: 2026-12-01 10:43 JST（見た範囲: 2026-11-30 08:43 JST から）
- 書き出した実行の契機: workflow_dispatch（main）
- 異常だけを書く。全体は actions/status.md。判定は mj の scripts/morning_report.py（各ワークフローの直近 100 回まで）

## 1. 失敗など（結論が success・skipped 以外。実行中を含む）

- 2026-11-30 16:22 check-assets.yml failure（push・work/1130-prp-pre）ジョブ「check」 https://github.com/retroeater/mj/actions/runs/46373286032
- 2026-12-01 04:00 run-daily.yml failure（workflow_dispatch・cloudflare）ジョブ「live / update」 https://github.com/retroeater/mj/actions/runs/46490460542
- 2026-12-01 09:03 check-assets.yml failure（push・work/1130-lvp-27）ジョブ「check」 https://github.com/retroeater/mj/actions/runs/46542008525
- 2026-12-01 09:16 check-assets.yml failure（push・work/1201-whd）ジョブ「check」 https://github.com/retroeater/mj/actions/runs/46543865857
- 2026-12-01 10:17 check-assets.yml failure（push・work/1101-prp-pub）ジョブ「check」 https://github.com/retroeater/mj/actions/runs/46552199326
- 2026-12-01 10:18 check-assets.yml failure（push・work/1101-prp-pub）ジョブ「check」 https://github.com/retroeater/mj/actions/runs/46552247457
- 2026-12-01 10:19 check-assets.yml failure（push・work/1101-prp-pub）ジョブ「check」 https://github.com/retroeater/mj/actions/runs/46552414768
- 2026-12-01 10:36 check-image-links.yml in_progress（workflow_dispatch・work/1101-prp-pub） https://github.com/retroeater/mj/actions/runs/46554719443
- 2026-12-01 10:40 run-weekly.yml failure（workflow_dispatch・work/1201-mck-wa）ジョブ「probe」 https://github.com/retroeater/mj/actions/runs/46555249149
- 2026-12-01 10:41 regenerate-page.yml in_progress（workflow_dispatch・work/1130-lvp-27） https://github.com/retroeater/mj/actions/runs/46555394690
- 2026-12-01 10:41 check-assets.yml in_progress（push・work/1201-mck-wa） https://github.com/retroeater/mj/actions/runs/46555401219

## 2. 予約実行の未実行（予定から3時間以内は「遅れの可能性」。3時間を超えて始まった実行は「遅れて実行」）

なし

## 3. 所要時間の異常（cloudflare の実行だけ。基準は同じ種類〈cloudflare・予約の実行か手動か〉の直近20回。その中央値の3倍以上かつ中央値＋5分以上、または10分以上。skipped は除く）

なし

## 4. 初回成功（cloudflare の実行だけ。それ以前の cloudflare の実行に success が無いもの）

なし

## 5. 未報告のログ（`## 報告` の節が無い）

- CHAT-1201-MCK-45.md（着手 2026-12-01） https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1201-MCK-45.md

## 6. Actions の使用量（mj。ジョブごとに1分へ切り上げた見積もり、日付は JST。前日が240分以上か、月の累計が含まれる3,000分の50%・75%を超えたとき）

- 前日（11/30）: 162分
- 11月の累計（11/1〜11/30）: 5,901分（含まれる 3,000分の 196%。75% を超えた）

## 7. 国家サイバー統括室の投稿（@cyber_forecast、直近36時間。取得は run-daily.yml のジョブ xcyber。「なし」は投稿なし、「取得できず」は取れなかった日）

- 2026-11-30 11:40 JST https://x.com/cyber_forecast/status/2127231258623389812
  > 【更新情報】
  > 米国時間2026年11月27日、GoogleからChromeOSのセキュリティアップデート情報が公開されました（バージョン名:150.0.7871.290）。
  > 更新が配信されましたら忘れずにアップデートしてください。
  > https://t.co/eykypm7xUC
  - リンク: https://chromereleases.googleblog.com/2026/11/long-term-support-channel-update-for_01009121915.html

## 8. mj-logs へ写さなかったファイル（鍵の形を含む。値は出さない。判定は mj の scripts/sync_guides.py の secret_kinds）

なし
