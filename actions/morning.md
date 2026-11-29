# 朝の報告用の異常（retroeater/mj）

- 書き出した時刻: 2026-11-29 21:32 JST（見た範囲: 2026-11-28 19:32 JST から）
- 書き出した実行の契機: workflow_dispatch（main）
- 異常だけを書く。全体は actions/status.md。判定は mj の scripts/morning_report.py（各ワークフローの直近 100 回まで）

## 1. 失敗など（結論が success・skipped 以外。実行中を含む）

- 2026-11-29 21:31 check-assets.yml in_progress（push・work/1129-cfx） https://github.com/retroeater/mj/actions/runs/46262680210
- 2026-11-29 21:31 check-assets.yml in_progress（push・work/1129-cfx） https://github.com/retroeater/mj/actions/runs/46262698050
- 2026-11-29 21:31 check-assets.yml in_progress（push・work/1129-lvp-promo） https://github.com/retroeater/mj/actions/runs/46262710274

## 2. 予約実行の未実行（予定から3時間以内は「遅れの可能性」。3時間を超えて始まった実行は「遅れて実行」）

- 遅れて実行: 2026-11-29 10:43 fetch-gsc.yml success（schedule・cloudflare）予定 2026-11-29 06:00 → 開始 2026-11-29 10:43（＋4:43） https://github.com/retroeater/mj/actions/runs/46212456158
- 遅れて実行: 2026-11-29 11:27 fetch-redirect-counts.yml success（schedule・cloudflare）予定 2026-11-29 06:30 → 開始 2026-11-29 11:27（＋4:57） https://github.com/retroeater/mj/actions/runs/46215863274

## 3. 所要時間の異常（cloudflare の実行だけ。基準は同じ種類〈cloudflare・予約の実行か手動か〉の直近20回。その中央値の3倍以上かつ中央値＋5分以上、または10分以上。skipped は除く）

なし

## 4. 初回成功（cloudflare の実行だけ。それ以前の cloudflare の実行に success が無いもの）

なし

## 5. 未報告のログ（`## 報告` の節が無い）

なし

## 6. Actions の使用量（mj。ジョブごとに1分へ切り上げた見積もり、日付は JST。前日が240分以上か、月の累計が含まれる3,000分の50%・75%を超えたとき）

- 前日（11/28）: 73分
- 11月の累計（11/1〜11/28）: 5,617分（含まれる 3,000分の 187%。75% を超えた）

## 7. 国家サイバー統括室の投稿（@cyber_forecast、直近36時間。取得は run-daily.yml のジョブ xcyber。「なし」は投稿なし、「取得できず」は取れなかった日）

なし
