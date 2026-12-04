# 朝の報告用の異常（retroeater/mj）

- 書き出した時刻: 2026-12-04 13:27 JST（見た範囲: 2026-12-03 11:27 JST から。1・3・4節は開始か終了がこの後の実行）
- 書き出した実行の契機: workflow_dispatch（main）
- 異常だけを書く。全体は actions/status.md。判定は mj の scripts/morning_report.py（各ワークフローの直近 100 回まで）

## 1. 失敗など（結論が success・skipped 以外。実行中を含む。run-monthly.yml の予約の実行は開始から270分未満の実行中を除く）

- 2026-12-03 12:18 check-assets.yml failure（push・work/1101-prp-pub）ジョブ「check」 https://github.com/retroeater/mj/actions/runs/47026623561
- 2026-12-03 12:20 check-assets.yml failure（push・work/1101-prp-pub）ジョブ「check」 https://github.com/retroeater/mj/actions/runs/47026896398
- 2026-12-03 12:22 check-assets.yml failure（push・work/1101-prp-pub）ジョブ「check」 https://github.com/retroeater/mj/actions/runs/47027174373
- 2026-12-03 12:22 regenerate-page.yml failure（workflow_dispatch・work/1203-trp）ジョブ「regenerate」 https://github.com/retroeater/mj/actions/runs/47027175193
- 2026-12-03 12:23 check-assets.yml failure（push・work/1101-prp-pub）ジョブ「check」 https://github.com/retroeater/mj/actions/runs/47027314932
- 2026-12-03 12:30 check-assets.yml failure（push・work/1101-prp-pub）ジョブ「check」 https://github.com/retroeater/mj/actions/runs/47028129726
- 2026-12-03 12:31 check-assets.yml failure（push・work/1101-prp-pub）ジョブ「check」 https://github.com/retroeater/mj/actions/runs/47028312426
- 2026-12-03 12:35 check-assets.yml failure（push・work/1101-prp-pub）ジョブ「check」 https://github.com/retroeater/mj/actions/runs/47028844617
- 2026-12-03 12:35 regenerate-page.yml failure（workflow_dispatch・work/1101-prp-pub）ジョブ「regenerate」 https://github.com/retroeater/mj/actions/runs/47028857454
- 2026-12-03 12:42 check-assets.yml failure（push・work/1101-prp-pub）ジョブ「check」 https://github.com/retroeater/mj/actions/runs/47029665426
- 2026-12-03 12:43 check-assets.yml failure（push・work/1101-prp-pub）ジョブ「check」 https://github.com/retroeater/mj/actions/runs/47029823625
- 2026-12-03 12:43 regenerate-page.yml failure（workflow_dispatch・work/1101-prp-pub）ジョブ「regenerate」 https://github.com/retroeater/mj/actions/runs/47029839509
- 2026-12-03 12:48 check-assets.yml failure（push・work/1101-prp-pub）ジョブ「check」 https://github.com/retroeater/mj/actions/runs/47030465262
- 2026-12-03 13:25 regenerate-page.yml failure（workflow_dispatch・work/1203-lvp）ジョブ「regenerate」 https://github.com/retroeater/mj/actions/runs/47035180367
- 2026-12-03 15:31 regenerate-page.yml failure（workflow_dispatch・work/1203-prp-s1）ジョブ「regenerate」：生成に失敗したページを飛ばしました: ask_data, ask_data_jwrc, ask_data_ouka, ask_data_wrcr（理由はジョブのサマリ、#533） https://github.com/retroeater/mj/actions/runs/47050709571
- 2026-12-04 02:24 check-assets.yml failure（push・work/1204-prp）ジョブ「check」 https://github.com/retroeater/mj/actions/runs/47162016690
- 2026-12-04 12:29 check-assets.yml failure（push・work/1204-pcr）ジョブ「check」 https://github.com/retroeater/mj/actions/runs/47259537285
- 2026-12-04 12:35 check-assets.yml failure（push・work/1204-pcr）ジョブ「check」 https://github.com/retroeater/mj/actions/runs/47260364716
- 2026-12-04 13:26 check-assets.yml in_progress（push・work/1204-pcr） https://github.com/retroeater/mj/actions/runs/47266548759
- 2026-12-04 13:26 fetch-gsc.yml in_progress（workflow_dispatch・work/1204-pcr） https://github.com/retroeater/mj/actions/runs/47266563062
- 2026-12-04 13:26 update-live-channel.yml in_progress（workflow_dispatch・work/1204-pcr） https://github.com/retroeater/mj/actions/runs/47266565405
- 2026-12-04 13:26 security-check.yml in_progress（workflow_dispatch・work/1204-pcr） https://github.com/retroeater/mj/actions/runs/47266568235
- 2026-12-04 13:26 security-check.yml in_progress（workflow_dispatch・cloudflare） https://github.com/retroeater/mj/actions/runs/47266570860

## 2. 予約実行の未実行（予定から3時間以内は「遅れの可能性」。3時間を超えて始まった実行は「遅れて実行」）

なし

## 3. 所要時間の異常（cloudflare の実行だけ。基準は同じ種類〈cloudflare・予約の実行か手動か〉の直近20回。その中央値の3倍以上かつ中央値＋5分以上、または10分以上。run-monthly.yml の予約の実行だけは中央値と比べず270分以上。skipped は除く）

なし

## 4. 初回成功（cloudflare の実行だけ。それ以前の cloudflare の実行に success が無いもの）

なし

## 5. 未報告のログ（`## 報告` の節が無い）

- CHAT-1204-AIC-63.md（着手 2026-12-04） https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1204-AIC-63.md
- CHAT-1204-PCR-04.md（着手 2026-12-04） https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1204-PCR-04.md

## 6. Actions の使用量（mj。ジョブごとに1分へ切り上げた見積もり、日付は JST。前日が240分以上か、月の累計が含まれる3,000分の50%・75%を超えたとき）

- 前日（12/3）: 244分（240分以上）
- 12月の累計（12/1〜12/3）: 777分（含まれる 3,000分の 25%）

## 7. 国家サイバー統括室の投稿（@cyber_forecast、直近36時間。取得は run-daily.yml のジョブ xcyber。「なし」は投稿なし、「取得できず」は取れなかった日）

- 2026-12-03 11:12 JST https://x.com/cyber_forecast/status/2128311439337361879
  > 【更新情報】
  > 米国時間2026年12月2日、GoogleからChromeOS のセキュリティアップデート情報が公開されました（バージョン名:16868.37.0)。
  > 更新が配信されましたら忘れずにアップデートしてください。
  > https://t.co/8g3H43Eqem
  - リンク: https://chromereleases.googleblog.com/2026/12/stable-channel-update-for-chromeos.html
- 2026-12-03 17:50 JST https://x.com/cyber_forecast/status/2128411621987111288
  > 【注意喚起】
  > 2026年12月3日、不正アプリのインストールへ誘導するフィッシングメールの報告を受けているとして、フィッシング対策協議会が注意喚起をしています。ご確認ください。
  > https://t.co/QKEWK3drDC
  - リンク: https://www.antiphishing.jp/

## 8. mj-logs へ写さなかったファイル（鍵の形を含む。値は出さない。判定は mj の scripts/sync_guides.py の secret_kinds）

なし
