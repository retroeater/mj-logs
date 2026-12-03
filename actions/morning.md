# 朝の報告用の異常（retroeater/mj）

- 書き出した時刻: 2026-12-03 13:30 JST（見た範囲: 2026-12-02 11:30 JST から。1・3・4節は開始か終了がこの後の実行）
- 書き出した実行の契機: workflow_dispatch（main）
- 異常だけを書く。全体は actions/status.md。判定は mj の scripts/morning_report.py（各ワークフローの直近 100 回まで）

## 1. 失敗など（結論が success・skipped 以外。実行中を含む。run-monthly.yml の予約の実行は開始から270分未満の実行中を除く）

- 2026-12-02 12:40 check-assets.yml failure（push・work/1101-prp-pub）ジョブ「check」 https://github.com/retroeater/mj/actions/runs/46804301373
- 2026-12-03 03:20 fetch-youtube.yml failure（workflow_dispatch・work/1203-prp-yt）ジョブ「report」 https://github.com/retroeater/mj/actions/runs/46938800379
- 2026-12-03 04:15 regenerate-page.yml cancelled（workflow_dispatch・work/1101-prp-pub）ジョブ「regenerate」 https://github.com/retroeater/mj/actions/runs/46949618590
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
- 2026-12-03 13:29 check-assets.yml in_progress（push・work/1203-lvp） https://github.com/retroeater/mj/actions/runs/47035606535
- 2026-12-03 13:29 regenerate-page.yml in_progress（workflow_dispatch・work/1203-lvp） https://github.com/retroeater/mj/actions/runs/47035615444

## 2. 予約実行の未実行（予定から3時間以内は「遅れの可能性」。3時間を超えて始まった実行は「遅れて実行」）

なし

## 3. 所要時間の異常（cloudflare の実行だけ。基準は同じ種類〈cloudflare・予約の実行か手動か〉の直近20回。その中央値の3倍以上かつ中央値＋5分以上、または10分以上。run-monthly.yml の予約の実行だけは中央値と比べず270分以上。skipped は除く）

なし

## 4. 初回成功（cloudflare の実行だけ。それ以前の cloudflare の実行に success が無いもの）

- 2026-12-03 03:22 check-build-failure.yml success（check_run・cloudflare）それ以前の cloudflare の実行 70 件に success なし https://github.com/retroeater/mj/actions/runs/46939221846

## 5. 未報告のログ（`## 報告` の節が無い）

なし

## 6. Actions の使用量（mj。ジョブごとに1分へ切り上げた見積もり、日付は JST。前日が240分以上か、月の累計が含まれる3,000分の50%・75%を超えたとき）

なし

## 7. 国家サイバー統括室の投稿（@cyber_forecast、直近36時間。取得は run-daily.yml のジョブ xcyber。「なし」は投稿なし、「取得できず」は取れなかった日）

- 2026-12-02 10:59 JST https://x.com/cyber_forecast/status/2127945692966707544
  > 【更新情報】
  > 米国時間2026年12月1日、デスクトップ向けChromeの更新情報が公開されました。
  > 本件更新(Windows/Mac:158.0.8127.107/.108、Linux:158.0.8127.107)にはセキュリティ修正が含まれています。配信されましたら忘れずにアップデートしてください。
  > https://t.co/TimdqBb7lQ
  - リンク: https://chromereleases.googleblog.com/2026/12/stable-channel-update-for-desktop.html
- 2026-12-02 10:59 JST https://x.com/cyber_forecast/status/2127945764970406108
  > 【更新情報】
  > 米国時間2026年12月1日、Android向けChromeの更新プログラムが公開されました。
  > 本件更新(158.0.8127.107)には、セキュリティ修正が含まれています。更新が配信されましたら忘れずにアップデートしてください。
  > https://t.co/8XGFRCheRt
  - リンク: https://chromereleases.googleblog.com/2026/12/chrome-for-android-update.html

## 8. mj-logs へ写さなかったファイル（鍵の形を含む。値は出さない。判定は mj の scripts/sync_guides.py の secret_kinds）

なし
