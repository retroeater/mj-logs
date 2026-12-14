# Actions の実行結果（retroeater/mj）

- 書き出した時刻: 2026-12-14 12:14 JST
- 書き出した実行の契機: workflow_dispatch（main）
- 各ワークフローの直近 5 回。開始時刻は run_started_at（JST）。結論が空のものは status（実行中など）
- コミットの題とジョブのログの中身は書かない。書き出しは mj-logs の sync-from-mj.yml（#498・#298）

## ask-weekly.yml

- 名前: AIボットの週次書き出し
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2026-11-16 10:08 | workflow_dispatch | cloudflare | success | #2（43784485591） | 0分07秒 |
| 2026-11-16 10:08 | workflow_dispatch | cloudflare | success | #1（43784440230） | 0分10秒 |

## assets-check.yml

- 名前: 公開対象を検査する
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2026-10-16 10:35 | push | work/1016-hou2 | success | #3720（38835926575） | 0分19秒 |
| 2026-10-16 10:20 | push | work/1016-hou2 | success | #3719（38834536275） | 0分19秒 |
| 2026-10-16 10:17 | push | cloudflare | success | #3718（38834306288） | 0分20秒 |
| 2026-10-16 10:17 | push | work/1016-acf-notes | success | #3717（38834299311） | 0分22秒 |
| 2026-10-16 10:12 | push | work/1015-skr-pub | success | #3716（38833842921） | 0分19秒 |

## check-assets.yml

- 名前: 公開対象の検査
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2026-12-14 12:09 | workflow_dispatch | work/1214-aic-follow3 | success | #2757（49203291757） | 1分53秒 |
| 2026-12-14 12:06 | workflow_dispatch | work/1214-aic-follow3 | success | #2756（49203002135） | 1分43秒 |
| 2026-12-14 12:05 | workflow_dispatch | work/1214-rsc-typb | success | #2755（49202909628） | 1分19秒 |
| 2026-12-14 11:37 | workflow_dispatch | work/1214-aic-route | success | #2754（49199734898） | 1分20秒 |
| 2026-12-14 11:30 | workflow_dispatch | work/1214-itj | success | #2753（49198831168） | 1分00秒 |

## check-build-failure.yml

- 名前: 本番ビルド失敗の検知
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2026-12-14 12:12 | check_run | cloudflare | skipped | #3757（49203697207） | 0分11秒 |
| 2026-12-14 12:12 | check_run | cloudflare | skipped | #3756（49203697139） | 0分01秒 |
| 2026-12-14 12:10 | check_run | cloudflare | skipped | #3755（49203434204） | 0分01秒 |
| 2026-12-14 12:08 | check_run | cloudflare | skipped | #3754（49203228405） | 0分01秒 |
| 2026-12-14 12:08 | check_run | cloudflare | skipped | #3753（49203225625） | 0分10秒 |

## check-image-links.yml

- 名前: 画像リンク切れの検知
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2026-12-08 07:58 | workflow_dispatch | work/1208-pcr | success | #54（47939656088） | 8分47秒 |
| 2026-12-07 08:50 | workflow_dispatch | work/1207-pcr | success | #53（47718632906） | 8分16秒 |
| 2026-12-07 08:37 | workflow_dispatch | work/1207-pcr | success | #52（47717368248） | 9分05秒 |
| 2026-12-05 11:46 | workflow_dispatch | work/1205-wkp | success | #51（47469485044） | 8分33秒 |
| 2026-12-05 08:45 | workflow_dispatch | work/1205-pcr | success | #50（47449244771） | 8分32秒 |

## check-meibo.yml

- 名前: 名簿と「プロ」シートの不一致の検知
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2026-12-09 18:55 | workflow_dispatch | work/1209-aic-tidy | success | #32（48275755294） | 1分44秒 |
| 2026-12-09 18:18 | workflow_dispatch | work/1209-aic-tidy | success | #31（48269460452） | 1分30秒 |
| 2026-12-09 16:22 | workflow_dispatch | work/1209-aic-dupname | success | #30（48251420944） | 1分18秒 |
| 2026-12-08 07:58 | workflow_dispatch | work/1208-pcr | success | #29（47939660259） | 1分44秒 |
| 2026-12-07 08:50 | workflow_dispatch | work/1207-pcr | success | #28（47718635064） | 1分18秒 |

## check-saikyo-unregistered.yml

- 名前: 最強戦の出場者の登録漏れの検知
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2026-12-08 07:58 | workflow_dispatch | work/1208-pcr | success | #28（47939663938） | 0分52秒 |
| 2026-12-07 08:50 | workflow_dispatch | work/1207-pcr | success | #27（47718637363） | 0分39秒 |
| 2026-12-07 08:38 | workflow_dispatch | work/1207-pcr | success | #26（47717372527） | 0分46秒 |
| 2026-11-13 16:10 | workflow_dispatch | cloudflare | success | #25（43383891273） | 0分45秒 |
| 2026-11-13 14:07 | workflow_dispatch | cloudflare | success | #24（43369930161） | 0分47秒 |

## check-sheets-reader.yml

- 名前: sheets-reader の確かめ
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2026-12-13 22:50 | workflow_dispatch | work/1213-top2 | success | #21（49117693585） | 2分17秒 |
| 2026-12-08 07:58 | workflow_dispatch | work/1208-pcr | success | #20（47939667772） | 0分43秒 |
| 2026-12-06 11:23 | workflow_dispatch | work/1206-prp-table2 | success | #19（47597953960） | 1分48秒 |
| 2026-12-06 09:23 | workflow_dispatch | work/1206-prp-hdr | success | #18（47587527389） | 2分05秒 |
| 2026-12-06 09:18 | workflow_dispatch | work/1206-prp-hdr | success | #17（47587010996） | 2分12秒 |

## check-wayhome.yml

- 名前: 帰り道の新しい回の確かめ
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2026-12-08 20:00 | workflow_dispatch | work/1208-snb | success | #5（48045328440） | 0分55秒 |
| 2026-12-08 19:17 | workflow_dispatch | work/1208-snb | failure | #4（48037316014） | 4分03秒 |
| 2026-12-08 07:58 | workflow_dispatch | work/1208-pcr | success | #3（47939671367） | 3分02秒 |
| 2026-12-07 08:51 | workflow_dispatch | work/1207-pcr | success | #2（47718639425） | 0分46秒 |
| 2026-12-07 08:38 | workflow_dispatch | work/1207-pcr | success | #1（47717374695） | 1分45秒 |

- #4 failure: ジョブ「check」 ステップ「新しい回を調べる」

## cleanup-branches.yml

- 名前: マージ済みブランチの片付け
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2026-11-09 11:53 | workflow_dispatch | work/1109-pyv | success | #18（42553385863） | 0分22秒 |
| 2026-11-02 08:40 | workflow_dispatch | work/1102-nod | success | #17（41363283882） | 0分25秒 |
| 2026-10-31 10:52 | schedule | cloudflare | success | #16（41157417071） | 0分23秒 |
| 2026-10-30 11:10 | schedule | cloudflare | success | #15（40990161216） | 0分36秒 |
| 2026-10-29 10:57 | schedule | cloudflare | success | #14（40803492712） | 0分24秒 |

## cleanup-logs.yml

- 名前: 作業ログの片付け
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2026-12-08 08:30 | workflow_dispatch | work/1208-gdv-refs | success | #25（47944984932） | 0分41秒 |
| 2026-12-08 08:28 | workflow_dispatch | work/1208-gdv-refs | success | #24（47944634924） | 0分47秒 |
| 2026-12-07 08:10 | workflow_dispatch | work/1206-wkp | success | #23（47714636432） | 0分36秒 |
| 2026-12-06 23:16 | workflow_dispatch | work/1206-wkp | success | #22（47659868635） | 0分39秒 |
| 2026-12-05 08:45 | workflow_dispatch | work/1205-pcr | success | #21（47449248088） | 0分41秒 |

## convert-x-posts.yml

- 名前: X の投稿の変換
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2026-12-08 08:10 | workflow_dispatch | work/1208-pcr | success | #137（47941631760） | 0分33秒 |
| 2026-12-08 07:58 | workflow_dispatch | work/1208-pcr | success | #136（47939676017） | 1分40秒 |
| 2026-12-08 07:43 | workflow_dispatch | work/1208-map | success | #135（47937138292） | 0分28秒 |
| 2026-12-08 03:13 | workflow_dispatch | work/1208-map | success | #134（47888164485） | 0分33秒 |
| 2026-12-08 02:48 | workflow_dispatch | work/1208-map | success | #133（47883236371） | 0分33秒 |

## fetch-cyber-forecast.yml

- 名前: 国家サイバー統括室と Claude 公式の X の投稿の取得
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2026-12-11 12:53 | workflow_dispatch | work/1211-cbl | success | #4（48709196863） | 0分23秒 |
| 2026-12-11 12:53 | workflow_dispatch | work/1211-cbl | success | #3（48709125319） | 0分17秒 |
| 2026-12-10 12:57 | workflow_dispatch | work/1210-cbl | success | #2（48468240263） | 0分23秒 |
| 2026-12-10 12:56 | workflow_dispatch | work/1210-cbl | success | #1（48468173318） | 0分16秒 |

## fetch-gsc.yml

- 名前: Search Console のエクスポート
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2026-12-11 21:53 | workflow_dispatch | work/1211-wkp-gsc | success | #34（48786606219） | 1分35秒 |
| 2026-12-11 21:45 | workflow_dispatch | work/1211-wkp-gsc | failure | #33（48785299207） | 1分05秒 |
| 2026-12-11 21:35 | workflow_dispatch | work/1211-wkp-gsc | success | #32（48783832955） | 1分44秒 |
| 2026-12-08 07:58 | workflow_dispatch | work/1208-pcr | success | #31（47939680100） | 1分01秒 |
| 2026-12-05 00:01 | workflow_dispatch | cloudflare | success | #30（47360192596） | 1分05秒 |

- #33 failure: ジョブ「fetch」 ステップ「テスト」

## fetch-redirect-counts.yml

- 名前: 転送の件数の集計
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2026-12-08 07:58 | workflow_dispatch | work/1208-pcr | success | #25（47939683933） | 1分16秒 |
| 2026-12-07 08:51 | workflow_dispatch | work/1207-pcr | success | #24（47718642756） | 1分16秒 |
| 2026-12-07 08:38 | workflow_dispatch | work/1207-pcr | success | #23（47717376911） | 1分02秒 |
| 2026-12-07 08:27 | workflow_dispatch | work/1207-mck | success | #22（47716361566） | 1分04秒 |
| 2026-12-05 08:45 | workflow_dispatch | work/1205-pcr | success | #21（47449252126） | 1分06秒 |

## fetch-x-posts.yml

- 名前: X の投稿の試し取り
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2026-12-08 07:58 | workflow_dispatch | work/1208-pcr | success | #39（47939687443） | 1分30秒 |
| 2026-11-18 10:58 | workflow_dispatch | work/1118-lgv-sinceid | success | #38（44219763724） | 0分26秒 |
| 2026-11-18 10:54 | workflow_dispatch | work/1118-lgv-sinceid | failure | #37（44219372084） | 0分28秒 |
| 2026-11-17 21:59 | workflow_dispatch | cloudflare | success | #36（44088230251） | 0分26秒 |
| 2026-11-17 16:43 | workflow_dispatch | work/1117-lgv-thread | success | #35（44040883715） | 0分23秒 |

- #37 failure: ジョブ「fetch」 ステップ「実行」

## fetch-youtube.yml

- 名前: YouTube の情報の取得
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2026-12-03 03:20 | workflow_dispatch | work/1203-prp-yt | failure | #9（46938800379） | 2分34秒 |
| 2026-12-01 08:59 | workflow_dispatch | cloudflare | success | #8（46541405752） | 3分48秒 |
| 2026-11-16 10:42 | workflow_dispatch | cloudflare | failure | #7（43787848850） | 3分49秒 |
| 2026-11-04 02:20 | workflow_dispatch | cloudflare | failure | #6（41683310617） | 23分52秒 |
| 2026-10-27 20:49 | workflow_dispatch | cloudflare | success | #5（40499085851） | 9分40秒 |

- #9 failure: ジョブ「report」 ステップ「取得の失敗を報告」
- #7 failure: ジョブ「regenerate / regenerate」 ステップ「飛ばしたページを報告」
- #6 failure: ジョブ「regenerate / regenerate」 ステップ「飛ばしたページを報告」

## import-houou-ampai.yml

- 名前: 鳳凰戦の進行中の期の取り込み
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2026-12-13 10:12 | workflow_dispatch | work/1213-fcs-csv | success | #8（49049835896） | 4分08秒 |
| 2026-12-13 10:10 | workflow_dispatch | work/1213-fcs-csv | success | #7（49049690904） | 0分49秒 |
| 2026-12-13 09:58 | workflow_dispatch | work/1213-fcs-csv | failure | #6（49048497985） | 0分22秒 |
| 2026-12-13 09:53 | workflow_dispatch | work/1213-fcs-csv | failure | #5（49048092396） | 0分21秒 |
| 2026-12-13 09:46 | workflow_dispatch | work/1213-fcs-csv | failure | #4（49047448933） | 0分22秒 |

- #6 failure: ジョブ「import」 ステップ「取り込む」
- #5 failure: ジョブ「import」 ステップ「取り込む」
- #4 failure: ジョブ「import」 ステップ「取り込む」

## mark-issue-events-trial.yml

- 名前: 一時 issue のクローズで予定を【済】にする（書かない試し）
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2026-12-13 09:56 | push | work/1213-lvp | success | #3（49048345513） | 0分24秒 |
| 2026-12-13 09:51 | push | work/1213-lvp | success | #2（49047937936） | 0分24秒 |
| 2026-12-13 09:50 | push | work/1213-lvp | success | #1（49047816028） | 0分35秒 |

## mark-issue-events.yml

- 名前: issue のクローズで予定を【済】にする
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2026-12-14 08:34 | issues | cloudflare | success | #12（49179536139） | 0分29秒 |
| 2026-12-14 08:19 | issues | cloudflare | success | #11（49178038361） | 0分25秒 |
| 2026-12-13 20:27 | issues | cloudflare | success | #10（49103854384） | 0分24秒 |
| 2026-12-13 16:53 | issues | cloudflare | success | #9（49084122121） | 0分17秒 |
| 2026-12-13 16:53 | issues | cloudflare | success | #8（49084120903） | 0分21秒 |

## oneoff-text-audit.yml

- 名前: 文字の点検(一度きり)
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2026-12-14 12:11 | workflow_dispatch | cloudflare | success | #6（49203524893） | 3分29秒 |
| 2026-12-14 12:09 | workflow_dispatch | cloudflare | success | #5（49203344500） | 1分18秒 |
| 2026-12-14 12:08 | workflow_dispatch | cloudflare | success | #4（49203162760） | 1分07秒 |
| 2026-11-13 12:16 | workflow_dispatch | cloudflare | success | #3（43357876112） | 2分26秒 |
| 2026-11-13 12:15 | workflow_dispatch | cloudflare | success | #2（43357697072） | 1分06秒 |

## regenerate-page.yml

- 名前: ページの再生成
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2026-12-14 11:32 | push | cloudflare | success | #1431（49199079314） | 4分18秒 |
| 2026-12-14 11:08 | workflow_dispatch | work/1214-itj | success | #1430（49196313047） | 7分52秒 |
| 2026-12-14 11:03 | push | cloudflare | success | #1429（49195831691） | 3分49秒 |
| 2026-12-14 10:56 | push | cloudflare | success | #1428（49195047585） | 2分38秒 |
| 2026-12-14 10:18 | workflow_dispatch | work/1214-prp | success | #1427（49190840672） | 1分23秒 |

## regenerate-saikyo.yml

- 名前: 最強戦の再生成
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2026-12-13 20:57 | workflow_dispatch | cloudflare | success | #54（49106576991） | 2分01秒 |
| 2026-12-13 20:16 | workflow_dispatch | cloudflare | success | #53（49102864176） | 2分07秒 |
| 2026-12-13 10:29 | workflow_dispatch | cloudflare | success | #52（49051344133） | 1分50秒 |
| 2026-12-13 08:57 | workflow_dispatch | cloudflare | success | #51（49042978674） | 1分53秒 |
| 2026-12-12 12:43 | workflow_dispatch | work/1212-wkp-saikyo | success | #50（48926712994） | 1分56秒 |

## regenerate-sitemap.yml

- 名前: サイトマップの lastmod の同期
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2026-12-14 11:32 | push | cloudflare | success | #194（49199079332） | 0分30秒 |
| 2026-12-14 10:56 | push | cloudflare | success | #193（49195047574） | 0分43秒 |
| 2026-12-14 08:48 | push | cloudflare | success | #192（49180915243） | 0分33秒 |
| 2026-12-13 21:21 | push | cloudflare | success | #191（49108931296） | 0分41秒 |
| 2026-12-13 11:08 | push | cloudflare | success | #190（49054801920） | 0分38秒 |

## research-candidates.yml

- 名前: 候補の調べもの
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2026-12-14 09:24 | workflow_dispatch | work/1214-rsc-o | success | #189（49184748546） | 0分54秒 |
| 2026-12-14 09:19 | workflow_dispatch | work/1214-rsc-o | success | #188（49184191027） | 4分39秒 |
| 2026-12-14 09:15 | workflow_dispatch | work/1214-rsc-o | success | #187（49183835889） | 3分01秒 |
| 2026-12-14 09:09 | workflow_dispatch | work/1214-rsc-o | success | #186（49183124514） | 5分58秒 |
| 2026-12-14 09:04 | workflow_dispatch | work/1214-rsc-o | success | #185（49182533188） | 5分04秒 |

## run-daily.yml

- 名前: 毎朝の運行
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2026-12-14 04:00 | workflow_dispatch | cloudflare | success | #83（49150374550） | 22分17秒 |
| 2026-12-13 04:00 | workflow_dispatch | cloudflare | success | #82（49013425858） | 12分26秒 |
| 2026-12-12 10:28 | workflow_dispatch | work/1212-wkp-cycle | success | #81（48913005478） | 14分11秒 |
| 2026-12-12 04:00 | workflow_dispatch | cloudflare | success | #80（48853494488） | 21分59秒 |
| 2026-12-11 04:00 | workflow_dispatch | cloudflare | success | #79（48622955150） | 19分07秒 |

## run-monthly.yml

- 名前: 月次の運行
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2026-12-01 02:00 | workflow_dispatch | cloudflare | success | #11（46468363464） | 6分34秒 |
| 2026-11-13 12:12 | workflow_dispatch | work/1113-lgv-daily | success | #10（43357435157） | 0分58秒 |
| 2026-11-10 10:12 | workflow_dispatch | work/1110-lgv-tidy | success | #9（42734087152） | 0分54秒 |
| 2026-11-07 12:10 | workflow_dispatch | work/1107-lgv-repost | success | #8（42332753458） | 0分54秒 |
| 2026-11-07 08:37 | workflow_dispatch | work/1107-lgv-notify | success | #7（42313135911） | 1分23秒 |

## run-weekly.yml

- 名前: 週次の運行
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2026-12-14 03:00 | workflow_dispatch | cloudflare | success | #24（49144005653） | 10分14秒 |
| 2026-12-12 10:28 | workflow_dispatch | work/1212-wkp-cycle | success | #23（48913008669） | 2分04秒 |
| 2026-12-07 03:00 | workflow_dispatch | cloudflare | success | #22（47682527571） | 6分50秒 |
| 2026-12-01 11:29 | workflow_dispatch | work/1201-mck-wa | success | #21（46561418545） | 0分34秒 |
| 2026-12-01 11:26 | workflow_dispatch | work/1201-mck-wa | success | #20（46561045822） | 0分39秒 |

## security-check.yml

- 名前: セキュリティ検査
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2026-12-08 09:13 | workflow_dispatch | cloudflare | success | #23（47951713503） | 1分21秒 |
| 2026-12-08 09:13 | workflow_dispatch | work/1208-pcr | success | #22（47951709581） | 1分24秒 |
| 2026-12-08 07:58 | workflow_dispatch | cloudflare | success | #21（47939719324） | 1分16秒 |
| 2026-12-08 07:58 | workflow_dispatch | work/1208-pcr | success | #20（47939698960） | 1分12秒 |
| 2026-12-07 08:51 | workflow_dispatch | work/1207-pcr | success | #19（47718654289） | 1分20秒 |

## sync-birthday-calendar.yml

- 名前: 誕生日カレンダーの同期
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2026-12-08 07:58 | workflow_dispatch | work/1208-pcr | success | #19（47939702555） | 1分37秒 |
| 2026-11-09 11:53 | workflow_dispatch | work/1109-pyv | success | #18（42553399833） | 1分23秒 |
| 2026-11-02 08:41 | workflow_dispatch | work/1102-nod | success | #17（41363298414） | 2分48秒 |
| 2026-10-26 07:34 | schedule | cloudflare | success | #16（40240863402） | 0分42秒 |
| 2026-10-21 11:34 | workflow_dispatch | work/1021-wkp | success | #15（39533793678） | 0分37秒 |

## sync-books-calendar.yml

- 名前: 書籍カレンダーの同期
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2026-12-12 10:39 | workflow_dispatch | work/1212-wkp-cycle | success | #17（48914225426） | 0分25秒 |
| 2026-12-10 08:39 | workflow_dispatch | work/1210-bks | success | #16（48432481690） | 0分59秒 |
| 2026-12-09 12:17 | workflow_dispatch | work/1209-bks | success | #15（48219708184） | 1分11秒 |
| 2026-12-09 12:01 | workflow_dispatch | work/1209-bks | success | #14（48217616473） | 1分18秒 |
| 2026-12-09 10:46 | workflow_dispatch | cloudflare | success | #13（48207672764） | 1分10秒 |

## sync-dojo-calendar.yml

- 名前: 道場部ゲストのカレンダーの同期
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2026-12-08 07:58 | workflow_dispatch | work/1208-pcr | success | #72（47939705826） | 1分13秒 |
| 2026-12-07 08:51 | workflow_dispatch | work/1207-pcr | success | #71（47718647338） | 1分13秒 |
| 2026-12-07 08:38 | workflow_dispatch | work/1207-pcr | success | #70（47717383228） | 0分58秒 |
| 2026-11-30 00:50 | workflow_dispatch | cloudflare | success | #69（46280682542） | 1分22秒 |
| 2026-11-10 13:16 | workflow_dispatch | work/1110-mdl | success | #68（42754850894） | 1分01秒 |

## sync-yotei.yml

- 名前: 予定表の取り込み
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2026-12-08 07:58 | workflow_dispatch | work/1208-pcr | success | #5（47939708790） | 3分11秒 |
| 2026-12-07 08:51 | workflow_dispatch | work/1207-pcr | success | #4（47718649897） | 1分07秒 |
| 2026-12-07 08:38 | workflow_dispatch | work/1207-pcr | success | #3（47717385209） | 2分52秒 |
| 2026-11-09 11:53 | workflow_dispatch | work/1109-pyv | success | #2（42553402487） | 2分24秒 |
| 2026-11-02 08:41 | workflow_dispatch | work/1102-nod | success | #1（41363300785） | 1分47秒 |

## tmp-verify-paginate.yml

- 名前: tmp-verify-paginate
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2026-10-31 08:26 | push | work/1031-pgv | success | #1（41144495551） | 0分57秒 |

## update-live-channel.yml

- 名前: 「連盟ch」の取り込み
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2026-12-08 07:58 | workflow_dispatch | work/1208-pcr | success | #137（47939712118） | 6分22秒 |
| 2026-12-07 08:51 | workflow_dispatch | work/1207-pcr | success | #136（47718651966） | 3分33秒 |
| 2026-12-07 08:38 | workflow_dispatch | work/1207-pcr | success | #135（47717387183） | 5分09秒 |
| 2026-12-04 16:22 | workflow_dispatch | work/1204-pcr | success | #134（47288669116） | 3分39秒 |
| 2026-12-04 13:33 | workflow_dispatch | work/1204-pcr | success | #133（47267391094） | 3分21秒 |

## update-sns-book.yml

- 名前: SNS ブックの更新
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2026-12-14 10:56 | workflow_dispatch | work/1214-top | success | #79（49195048108） | 1分14秒 |
| 2026-12-14 10:55 | workflow_dispatch | work/1214-top | success | #78（49194962823） | 0分29秒 |
| 2026-12-13 23:12 | workflow_dispatch | work/1213-top2 | success | #77（49119957926） | 0分49秒 |
| 2026-12-13 23:00 | workflow_dispatch | work/1213-top2 | success | #76（49118708516） | 0分45秒 |
| 2026-12-13 22:59 | workflow_dispatch | work/1213-top2 | success | #75（49118596531） | 0分48秒 |

## dependabot-updates

- 名前: Dependabot Updates
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2026-12-08 09:15 | dynamic | cloudflare | failure | #6（47952118519） | 1分26秒 |
| 2026-12-08 09:15 | dynamic | cloudflare | success | #5（47952118063） | 0分49秒 |
| 2026-12-02 07:44 | dynamic | cloudflare | success | #4（46762917566） | 0分49秒 |
| 2026-11-02 07:27 | dynamic | cloudflare | success | #3（41357221104） | 0分51秒 |
| 2026-10-18 22:25 | dynamic | cloudflare | success | #2（39131446560） | 0分37秒 |

- #6 failure: ジョブ「Dependabot」 ステップ「Run Dependabot」

## update-graph

- 名前: Dependency Graph
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2026-12-11 13:55 | dynamic | cloudflare | success | #6（48716896035） | 1分15秒 |
| 2026-12-08 09:15 | dynamic | cloudflare | success | #5（47952118186） | 1分22秒 |
| 2026-11-09 12:22 | dynamic | cloudflare | success | #4（42556054774） | 1分02秒 |
| 2026-11-04 00:55 | dynamic | cloudflare | success | #3（41668888976） | 0分58秒 |
| 2026-10-31 21:40 | dynamic | cloudflare | success | #2（41202124095） | 1分03秒 |

## pages-build-deployment

- 名前: pages-build-deployment
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2026-09-07 06:47 | dynamic | gh-pages | success | #472（34062103490） | 0分38秒 |
| 2026-09-07 06:31 | dynamic | gh-pages | success | #471（34061305750） | 0分42秒 |
| 2026-09-07 06:02 | dynamic | gh-pages | success | #470（34059796634） | 0分42秒 |
| 2026-09-03 12:38 | dynamic | gh-pages | success | #469（33712062711） | 0分41秒 |
| 2026-08-22 19:30 | dynamic | gh-pages | success | #468（32567785982） | 0分45秒 |
