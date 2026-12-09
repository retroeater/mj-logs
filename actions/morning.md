# 朝の報告用の異常（retroeater/mj）

- 書き出した時刻: 2026-12-10 04:03 JST（見た範囲: 2026-12-09 02:03 JST から。1・3・4節は開始か終了がこの後の実行）
- 書き出した実行の契機: workflow_dispatch（main）
- 異常だけを書く。全体は actions/status.md。判定は mj の scripts/morning_report.py（各ワークフローの直近 100 回まで）

## 1. 失敗など（結論が success・skipped 以外。実行中を含む。run-monthly.yml の予約の実行は開始から270分未満の実行中を除く）

- 2026-12-09 02:43 regenerate-page.yml cancelled（workflow_dispatch・work/1208-prp-note）ジョブ「regenerate」「wayhome_notice」 https://github.com/retroeater/mj/actions/runs/48121720825
- 2026-12-09 09:58 research-candidates.yml failure（workflow_dispatch・work/1209-rsc）ジョブ「research」 https://github.com/retroeater/mj/actions/runs/48200712809
- 2026-12-09 10:00 research-candidates.yml failure（workflow_dispatch・work/1209-rsc）ジョブ「research」 https://github.com/retroeater/mj/actions/runs/48201072495
- 2026-12-10 04:00 run-daily.yml in_progress（workflow_dispatch・cloudflare） https://github.com/retroeater/mj/actions/runs/48380662715

## 2. 予約実行の未実行（予定から1時間以内は「遅れの可能性」。1時間を超えて始まった実行は「遅れて実行」）

なし

## 3. 所要時間の異常（cloudflare の実行だけ。基準は同じ種類〈cloudflare・予約の実行か手動か〉の直近20回。その中央値の3倍以上かつ中央値＋5分以上、または10分以上。run-monthly.yml の予約の実行だけは中央値と比べず270分以上。skipped は除く）

- 2026-12-09 13:50 regenerate-page.yml success（workflow_dispatch・cloudflare）所要 6分28秒（直近20回の中央値 1分28秒） https://github.com/retroeater/mj/actions/runs/48231526144

## 4. 初回成功（cloudflare の実行だけ。それ以前の cloudflare の実行に success が無いもの）

なし

## 5. 未報告のログ（`## 報告` の節が無い）

- CHAT-1209-SRV-03.md（着手 2026-12-09） https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1209-SRV-03.md

## 6. Actions の使用量（mj。ジョブごとに1分へ切り上げた見積もり、日付は JST。前日が240分以上か、月の累計が含まれる3,000分の50%・75%を超えたとき）

- 前日（12/9）: 集計中
- 12月の累計（12/1〜12/9）: 集計中（7/9日）

## 7. 国家サイバー統括室の投稿（@cyber_forecast、直近36時間。取得は run-daily.yml のジョブ xcyber。「なし」は投稿なし、「取得できず」は取れなかった日）

- 2026-12-09 11:20 JST https://x.com/cyber_forecast/status/2130487762344370637
  > 【更新情報】
  > 米国時間2026年12月8日、マイクロソフトの月例更新プログラム（2026年12月）が公開されました。Windows Updateから、忘れずにアップデートしてください。
  > https://t.co/7xOcn4lURO
  - リンク: https://www.microsoft.com/en-us/msrc/blog/2026/12/202612-security-update
- 2026-12-09 11:20 JST https://x.com/cyber_forecast/status/2130487796238626874
  > 【更新情報】
  > 米国時間2026年12月8日、Firefoxの更新プログラムが公開されました。
  > 本件更新（162.0）には、セキュリティ修正が含まれています。忘れずにアップデートしてください。
  > https://t.co/aYSmKXmwq5
  - リンク: https://www.firefox.com/en-US/firefox/162.0/releasenotes/
- 2026-12-09 11:20 JST https://x.com/cyber_forecast/status/2130487830757666902
  > 【更新情報】
  > 米国時間2026年12月8日、デスクトップ向けChromeの更新情報が公開されました。
  > 本件更新(Windows/Mac:159.0.8154.58/.59、Linux:159.0.8154.58)にはセキュリティ修正が含まれています。配信されましたら忘れずにアップデートしてください。
  > https://t.co/gsBP3KJeVR
  - リンク: https://chromereleases.googleblog.com/2026/12/stable-channel-update-for-desktop_01009249016.html
- 2026-12-09 11:21 JST https://x.com/cyber_forecast/status/2130487863229948350
  > 【更新情報】
  > 米国時間2026年12月8日、Android向けChromeの更新プログラムが公開されました。
  > 本件更新(159.0.8154.58)には、セキュリティ修正が含まれています。更新が配信されましたら忘れずにアップデートしてください。
  > https://t.co/5huA6ro2c4
  - リンク: https://chromereleases.googleblog.com/2026/12/chrome-for-android-update_01806572868.html
- 2026-12-09 16:57 JST https://x.com/cyber_forecast/status/2130572564833730972
  > 【更新情報】
  > 米国時間2026年12月8日、Adobe Acrobat/Readerのセキュリティアップデートが公開されました。
  > 忘れずにアップデートしてください。
  > https://t.co/gOsxEkxIie
  - リンク: https://www.adobe.com/trust/security/products/acrobat/apsb26-204.html

## 8. mj-logs へ写さなかったファイル（鍵の形を含む。値は出さない。判定は mj の scripts/sync_guides.py の secret_kinds）

なし

## 9. 開いている常設 issue（ラベル「種類: 常設」。行頭の【新】は見た範囲に開いた・開き直した・コメントが付いたもの。最終更新は issue の更新日〈JST〉）

- 【新】#741 note の新着記事（最終更新 2026-12-09） https://github.com/retroeater/mj/issues/741
- #713 Worker のテストの失敗（毎朝の運行）（最終更新 2026-12-05） https://github.com/retroeater/mj/issues/713
- #679 ログ: 毎日確かめる投稿（最終更新 2026-12-10） https://github.com/retroeater/mj/issues/679
- #572 ABEMA の新しい回の知らせ（毎週土曜）（最終更新 2026-12-05） https://github.com/retroeater/mj/issues/572
- 【新】#568 転送（リダイレクト）の四半期の棚卸し（最終更新 2026-12-09） https://github.com/retroeater/mj/issues/568
- #545 帰り道の新しい回（最終更新 2026-12-01） https://github.com/retroeater/mj/issues/545
- #506 予約実行の起動（最終更新 2026-12-01） https://github.com/retroeater/mj/issues/506
- #481 予定表の変化（最終更新 2026-11-03） https://github.com/retroeater/mj/issues/481
- #475 /live の未登録の名前（最終更新 2026-11-26） https://github.com/retroeater/mj/issues/475
- #426 道場部ゲストの取り込み（最終更新 2026-11-30） https://github.com/retroeater/mj/issues/426
- #357 作業ログ: 自動削除の条件外のログ（最終更新 2026-12-07） https://github.com/retroeater/mj/issues/357
