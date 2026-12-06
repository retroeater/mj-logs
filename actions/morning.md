# 朝の報告用の異常（retroeater/mj）

- 書き出した時刻: 2026-12-06 13:29 JST（見た範囲: 2026-12-05 11:29 JST から。1・3・4節は開始か終了がこの後の実行）
- 書き出した実行の契機: workflow_dispatch（main）
- 異常だけを書く。全体は actions/status.md。判定は mj の scripts/morning_report.py（各ワークフローの直近 100 回まで）

## 1. 失敗など（結論が success・skipped 以外。実行中を含む。run-monthly.yml の予約の実行は開始から270分未満の実行中を除く）

- 2026-12-05 17:18 regenerate-page.yml failure（workflow_dispatch・work/1205-prp-retire）ジョブ「regenerate」 https://github.com/retroeater/mj/actions/runs/47498375794
- 2026-12-06 08:20 check-assets.yml failure（push・work/1206-lvp）ジョブ「check」 https://github.com/retroeater/mj/actions/runs/47581899666
- 2026-12-06 08:21 check-assets.yml failure（push・work/1206-lvp）ジョブ「check」 https://github.com/retroeater/mj/actions/runs/47581964756
- 2026-12-06 09:12 check-assets.yml failure（push・work/1206-lvp）ジョブ「check」 https://github.com/retroeater/mj/actions/runs/47586487812
- 2026-12-06 13:10 check-assets.yml failure（push・work/1206-lvp）ジョブ「check」 https://github.com/retroeater/mj/actions/runs/47606868306
- 2026-12-06 13:28 check-assets.yml in_progress（push・work/1206-lvp） https://github.com/retroeater/mj/actions/runs/47608399189
- 2026-12-06 13:28 check-assets.yml in_progress（push・work/1206-pcr） https://github.com/retroeater/mj/actions/runs/47608398745
- 2026-12-06 13:28 regenerate-page.yml in_progress（push・cloudflare） https://github.com/retroeater/mj/actions/runs/47608418711

## 2. 予約実行の未実行（予定から1時間以内は「遅れの可能性」。1時間を超えて始まった実行は「遅れて実行」）

なし

## 3. 所要時間の異常（cloudflare の実行だけ。基準は同じ種類〈cloudflare・予約の実行か手動か〉の直近20回。その中央値の3倍以上かつ中央値＋5分以上、または10分以上。run-monthly.yml の予約の実行だけは中央値と比べず270分以上。skipped は除く）

なし

## 4. 初回成功（cloudflare の実行だけ。それ以前の cloudflare の実行に success が無いもの）

- 2026-12-05 23:36 check-build-failure.yml success（check_run・cloudflare）それ以前の cloudflare の実行 30 件に success なし https://github.com/retroeater/mj/actions/runs/47531478367

## 5. 未報告のログ（`## 報告` の節が無い）

- CHAT-1206-PCR-08.md（着手 2026-12-06） https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1206-PCR-08.md

## 6. Actions の使用量（mj。ジョブごとに1分へ切り上げた見積もり、日付は JST。前日が240分以上か、月の累計が含まれる3,000分の50%・75%を超えたとき）

- 前日（12/5）: 611分（240分以上）
- 12月の累計（12/1〜12/5）: 1,786分（含まれる 3,000分の 59%。50% を超えた）

## 7. 国家サイバー統括室の投稿（@cyber_forecast、直近36時間。取得は run-daily.yml のジョブ xcyber。「なし」は投稿なし、「取得できず」は取れなかった日）

なし

## 8. mj-logs へ写さなかったファイル（鍵の形を含む。値は出さない。判定は mj の scripts/sync_guides.py の secret_kinds）

なし
