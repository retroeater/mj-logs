# 朝の報告用の異常（retroeater/mj）

- 書き出した時刻: 2026-12-07 08:52 JST（見た範囲: 2026-12-06 06:52 JST から。1・3・4節は開始か終了がこの後の実行）
- 書き出した実行の契機: workflow_dispatch（main）
- 異常だけを書く。全体は actions/status.md。判定は mj の scripts/morning_report.py（各ワークフローの直近 100 回まで）

## 1. 失敗など（結論が success・skipped 以外。実行中を含む。run-monthly.yml の予約の実行は開始から270分未満の実行中を除く）

- 2026-12-06 08:20 check-assets.yml failure（push・work/1206-lvp）ジョブ「check」 https://github.com/retroeater/mj/actions/runs/47581899666
- 2026-12-06 08:21 check-assets.yml failure（push・work/1206-lvp）ジョブ「check」 https://github.com/retroeater/mj/actions/runs/47581964756
- 2026-12-06 09:12 check-assets.yml failure（push・work/1206-lvp）ジョブ「check」 https://github.com/retroeater/mj/actions/runs/47586487812
- 2026-12-06 13:10 check-assets.yml failure（push・work/1206-lvp）ジョブ「check」 https://github.com/retroeater/mj/actions/runs/47606868306
- 2026-12-07 08:50 check-assets.yml in_progress（push・work/1207-pcr） https://github.com/retroeater/mj/actions/runs/47718616872
- 2026-12-07 08:50 check-image-links.yml in_progress（workflow_dispatch・work/1207-pcr） https://github.com/retroeater/mj/actions/runs/47718632906
- 2026-12-07 08:50 check-meibo.yml in_progress（workflow_dispatch・work/1207-pcr） https://github.com/retroeater/mj/actions/runs/47718635064
- 2026-12-07 08:50 check-saikyo-unregistered.yml in_progress（workflow_dispatch・work/1207-pcr） https://github.com/retroeater/mj/actions/runs/47718637363
- 2026-12-07 08:51 check-wayhome.yml in_progress（workflow_dispatch・work/1207-pcr） https://github.com/retroeater/mj/actions/runs/47718639425
- 2026-12-07 08:51 fetch-redirect-counts.yml in_progress（workflow_dispatch・work/1207-pcr） https://github.com/retroeater/mj/actions/runs/47718642756
- 2026-12-07 08:51 regenerate-page.yml in_progress（workflow_dispatch・work/1207-pcr） https://github.com/retroeater/mj/actions/runs/47718645240
- 2026-12-07 08:51 sync-dojo-calendar.yml in_progress（workflow_dispatch・work/1207-pcr） https://github.com/retroeater/mj/actions/runs/47718647338
- 2026-12-07 08:51 sync-yotei.yml in_progress（workflow_dispatch・work/1207-pcr） https://github.com/retroeater/mj/actions/runs/47718649897
- 2026-12-07 08:51 update-live-channel.yml in_progress（workflow_dispatch・work/1207-pcr） https://github.com/retroeater/mj/actions/runs/47718651966
- 2026-12-07 08:51 security-check.yml in_progress（workflow_dispatch・work/1207-pcr） https://github.com/retroeater/mj/actions/runs/47718654289

## 2. 予約実行の未実行（予定から1時間以内は「遅れの可能性」。1時間を超えて始まった実行は「遅れて実行」）

なし

## 3. 所要時間の異常（cloudflare の実行だけ。基準は同じ種類〈cloudflare・予約の実行か手動か〉の直近20回。その中央値の3倍以上かつ中央値＋5分以上、または10分以上。run-monthly.yml の予約の実行だけは中央値と比べず270分以上。skipped は除く）

なし

## 4. 初回成功（cloudflare の実行だけ。それ以前の cloudflare の実行に success が無いもの）

なし

## 5. 未報告のログ（`## 報告` の節が無い）

- CHAT-1207-PCR-09.md（着手 2026-12-07） https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1207-PCR-09.md

## 6. Actions の使用量（mj。ジョブごとに1分へ切り上げた見積もり、日付は JST。前日が240分以上か、月の累計が含まれる3,000分の50%・75%を超えたとき）

- 前日（12/6）: 454分（240分以上）
- 12月の累計（12/1〜12/6）: 2,240分（含まれる 3,000分の 74%。50% を超えた）

## 7. 国家サイバー統括室の投稿（@cyber_forecast、直近36時間。取得は run-daily.yml のジョブ xcyber。「なし」は投稿なし、「取得できず」は取れなかった日）

なし

## 8. mj-logs へ写さなかったファイル（鍵の形を含む。値は出さない。判定は mj の scripts/sync_guides.py の secret_kinds）

なし
