# 朝の報告用の異常（retroeater/mj）

- 書き出した時刻: 2026-12-05 08:46 JST（見た範囲: 2026-12-04 06:46 JST から。1・3・4節は開始か終了がこの後の実行）
- 書き出した実行の契機: workflow_dispatch（main）
- 異常だけを書く。全体は actions/status.md。判定は mj の scripts/morning_report.py（各ワークフローの直近 100 回まで）

## 1. 失敗など（結論が success・skipped 以外。実行中を含む。run-monthly.yml の予約の実行は開始から270分未満の実行中を除く）

- 2026-12-04 12:29 check-assets.yml failure（push・work/1204-pcr）ジョブ「check」 https://github.com/retroeater/mj/actions/runs/47259537285
- 2026-12-04 12:35 check-assets.yml failure（push・work/1204-pcr）ジョブ「check」 https://github.com/retroeater/mj/actions/runs/47260364716
- 2026-12-04 18:40 regenerate-page.yml cancelled（workflow_dispatch・work/1204-prp）ジョブ「regenerate」 https://github.com/retroeater/mj/actions/runs/47308788278
- 2026-12-04 18:41 regenerate-page.yml failure（workflow_dispatch・work/1204-prp）ジョブ「regenerate」 https://github.com/retroeater/mj/actions/runs/47308846367
- 2026-12-05 08:44 check-assets.yml in_progress（push・work/1205-pcr） https://github.com/retroeater/mj/actions/runs/47449142544
- 2026-12-05 08:45 check-assets.yml in_progress（push・work/1205-pcr） https://github.com/retroeater/mj/actions/runs/47449198601
- 2026-12-05 08:45 check-image-links.yml in_progress（workflow_dispatch・work/1205-pcr） https://github.com/retroeater/mj/actions/runs/47449244771
- 2026-12-05 08:45 cleanup-logs.yml in_progress（workflow_dispatch・work/1205-pcr） https://github.com/retroeater/mj/actions/runs/47449248088
- 2026-12-05 08:45 fetch-redirect-counts.yml in_progress（workflow_dispatch・work/1205-pcr） https://github.com/retroeater/mj/actions/runs/47449252126
- 2026-12-05 08:45 security-check.yml in_progress（workflow_dispatch・work/1205-pcr） https://github.com/retroeater/mj/actions/runs/47449258442
- 2026-12-05 08:45 security-check.yml in_progress（workflow_dispatch・cloudflare） https://github.com/retroeater/mj/actions/runs/47449261329
- 2026-12-05 08:45 check-assets.yml in_progress（push・work/1205-prp） https://github.com/retroeater/mj/actions/runs/47449265967

## 2. 予約実行の未実行（予定から3時間以内は「遅れの可能性」。3時間を超えて始まった実行は「遅れて実行」）

なし

## 3. 所要時間の異常（cloudflare の実行だけ。基準は同じ種類〈cloudflare・予約の実行か手動か〉の直近20回。その中央値の3倍以上かつ中央値＋5分以上、または10分以上。run-monthly.yml の予約の実行だけは中央値と比べず270分以上。skipped は除く）

なし

## 4. 初回成功（cloudflare の実行だけ。それ以前の cloudflare の実行に success が無いもの）

- 2026-12-04 17:49 check-build-failure.yml success（check_run・cloudflare）それ以前の cloudflare の実行 36 件に success なし https://github.com/retroeater/mj/actions/runs/47300834084

## 5. 未報告のログ（`## 報告` の節が無い）

- CHAT-1205-PCR-06.md（着手 2026-12-05） https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1205-PCR-06.md

## 6. Actions の使用量（mj。ジョブごとに1分へ切り上げた見積もり、日付は JST。前日が240分以上か、月の累計が含まれる3,000分の50%・75%を超えたとき）

- 前日（12/4）: 398分（240分以上）
- 12月の累計（12/1〜12/4）: 1,175分（含まれる 3,000分の 39%）

## 7. 国家サイバー統括室の投稿（@cyber_forecast、直近36時間。取得は run-daily.yml のジョブ xcyber。「なし」は投稿なし、「取得できず」は取れなかった日）

- 2026-12-04 10:53 JST https://x.com/cyber_forecast/status/2128668990436417966
  > 【更新情報】
  > 米国時間2026年12月3日、Microsoft Edgeの更新プログラムが公開されました。
  > 本件更新（158.0.4370.61）にはセキュリティ修正が含まれています。更新が配信されましたら忘れずにアップデートしてください。
  > https://t.co/rnSFlgax8X
  - リンク: https://learn.microsoft.com/en-us/deployedge/microsoft-edge-relnotes-security
- 2026-12-04 10:53 JST https://x.com/cyber_forecast/status/2128669043892916706
  > 【注意喚起】
  > 2026年12月2日、スマホのアカウント（Appleアカウント、Googleアカウント等）を狙ったフィッシングサイトを確認しているとして、JC3（日本サイバー犯罪対策センター）が注意喚起しています。ご確認ください。
  > https://t.co/SsJHaX5Yre
  - リンク: https://www.jc3.or.jp/threats/topics/article-723.html

## 8. mj-logs へ写さなかったファイル（鍵の形を含む。値は出さない。判定は mj の scripts/sync_guides.py の secret_kinds）

なし
