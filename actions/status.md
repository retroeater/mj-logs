# Actions の実行結果（retroeater/mj）

- 書き出した時刻: 2026-12-22 00:12 JST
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
| 2026-12-22 00:08 | workflow_dispatch | work/1219-srv-icon | failure | #3018（50830274223） | 0分27秒 |
| 2026-12-21 23:53 | workflow_dispatch | work/1221-aic-review | success | #3017（50827234254） | 1分33秒 |
| 2026-12-21 22:29 | workflow_dispatch | work/1221-snr-history | success | #3016（50811318254） | 1分19秒 |
| 2026-12-21 22:25 | workflow_dispatch | work/1221-snr-history | success | #3015（50810780162） | 1分07秒 |
| 2026-12-21 22:21 | workflow_dispatch | work/1221-srv-mark2 | success | #3014（50810036925） | 1分17秒 |

- #3018 failure: ジョブ「check」 ステップ「公開対象の最上位を確認」

## check-build-failure.yml

- 名前: 本番ビルド失敗の検知
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2026-12-21 23:54 | check_run | cloudflare | skipped | #4510（50827498588） | 0分01秒 |
| 2026-12-21 22:40 | check_run | cloudflare | skipped | #4509（50813468345） | 0分09秒 |
| 2026-12-21 22:40 | check_run | cloudflare | skipped | #4508（50813466186） | 0分10秒 |
| 2026-12-21 22:40 | check_run | cloudflare | skipped | #4507（50813412401） | 0分01秒 |
| 2026-12-21 22:32 | check_run | cloudflare | skipped | #4506（50811867990） | 0分00秒 |

## check-image-links.yml

- 名前: 画像リンク切れの検知
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2026-12-19 09:29 | workflow_dispatch | work/1219-wkp | success | #55（50418411191） | 9分06秒 |
| 2026-12-08 07:58 | workflow_dispatch | work/1208-pcr | success | #54（47939656088） | 8分47秒 |
| 2026-12-07 08:50 | workflow_dispatch | work/1207-pcr | success | #53（47718632906） | 8分16秒 |
| 2026-12-07 08:37 | workflow_dispatch | work/1207-pcr | success | #52（47717368248） | 9分05秒 |
| 2026-12-05 11:46 | workflow_dispatch | work/1205-wkp | success | #51（47469485044） | 8分33秒 |

## check-meibo.yml

- 名前: 名簿と「プロ」シートの不一致の検知
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2026-12-18 23:52 | workflow_dispatch | cloudflare | success | #33（50320123798） | 2分28秒 |
| 2026-12-09 18:55 | workflow_dispatch | work/1209-aic-tidy | success | #32（48275755294） | 1分44秒 |
| 2026-12-09 18:18 | workflow_dispatch | work/1209-aic-tidy | success | #31（48269460452） | 1分30秒 |
| 2026-12-09 16:22 | workflow_dispatch | work/1209-aic-dupname | success | #30（48251420944） | 1分18秒 |
| 2026-12-08 07:58 | workflow_dispatch | work/1208-pcr | success | #29（47939660259） | 1分44秒 |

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
| 2026-12-19 18:38 | workflow_dispatch | work/1219-wkp | success | #33（50471761844） | 3分29秒 |
| 2026-12-19 09:29 | workflow_dispatch | work/1219-wkp | failure | #32（50418415534） | 8分43秒 |
| 2026-12-17 07:30 | workflow_dispatch | work/1217-itj-nits | success | #31（49921429402） | 2分18秒 |
| 2026-12-17 05:04 | workflow_dispatch | work/1216-itj | success | #30（49892391270） | 1分46秒 |
| 2026-12-17 05:02 | workflow_dispatch | work/1216-itj | success | #29（49891867501） | 2分12秒 |

- #32 failure: ジョブ「check」 ステップ「実行」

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

- 名前: 国家サイバー統括室の X と Claude 公式（X・changelog・ブログ）の取得
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2026-12-19 08:42 | workflow_dispatch | work/1219-cbl | success | #9（50412333344） | 0分29秒 |
| 2026-12-17 09:03 | workflow_dispatch | work/1217-cbl | success | #8（49937586061） | 0分16秒 |
| 2026-12-17 07:36 | workflow_dispatch | work/1217-cbl | success | #7（49922533117） | 0分18秒 |
| 2026-12-17 07:35 | workflow_dispatch | work/1217-cbl | success | #6（49922437294） | 0分17秒 |
| 2026-12-17 07:35 | workflow_dispatch | work/1217-cbl | success | #5（49922290778） | 0分29秒 |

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

## fetch-hit-counts.yml

- 名前: 自ドメインの計測の集計
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2026-12-20 14:00 | workflow_dispatch | cloudflare | success | #1（50583643043） | 1分55秒 |

## fetch-redirect-counts.yml

- 名前: 転送の件数の集計
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2026-12-21 17:38 | workflow_dispatch | work/1221-bts | success | #40（50761933747） | 1分57秒 |
| 2026-12-21 17:33 | workflow_dispatch | work/1221-bts | success | #39（50761118137） | 3分21秒 |
| 2026-12-18 02:12 | workflow_dispatch | work/1217-rdr | success | #38（50110678624） | 4分16秒 |
| 2026-12-18 02:12 | workflow_dispatch | work/1217-rdr | success | #37（50110665287） | 2分20秒 |
| 2026-12-18 02:07 | workflow_dispatch | cloudflare | success | #36（50109728950） | 3分46秒 |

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
| 2026-12-18 13:46 | workflow_dispatch | cloudflare | success | #10（50227133560） | 8分25秒 |
| 2026-12-03 03:20 | workflow_dispatch | work/1203-prp-yt | failure | #9（46938800379） | 2分34秒 |
| 2026-12-01 08:59 | workflow_dispatch | cloudflare | success | #8（46541405752） | 3分48秒 |
| 2026-11-16 10:42 | workflow_dispatch | cloudflare | failure | #7（43787848850） | 3分49秒 |
| 2026-11-04 02:20 | workflow_dispatch | cloudflare | failure | #6（41683310617） | 23分52秒 |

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
| 2026-12-21 22:25 | issues | cloudflare | success | #32（50810716428） | 0分32秒 |
| 2026-12-21 11:10 | issues | cloudflare | success | #31（50712337007） | 0分24秒 |
| 2026-12-21 07:32 | issues | cloudflare | success | #30（50689118916） | 0分54秒 |
| 2026-12-21 07:26 | issues | cloudflare | success | #29（50688394318） | 0分29秒 |
| 2026-12-19 22:49 | issues | cloudflare | success | #28（50495139727） | 0分28秒 |

## regenerate-page.yml

- 名前: ページの再生成
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2026-12-21 23:59 | workflow_dispatch | cloudflare | success | #1567（50828283463） | 9分17秒 |
| 2026-12-21 23:53 | workflow_dispatch | work/1219-srv-icon | success | #1566（50827235302） | 4分24秒 |
| 2026-12-21 22:30 | push | cloudflare | success | #1565（50811667964） | 4分15秒 |
| 2026-12-21 22:16 | workflow_dispatch | work/1221-snr-history | success | #1564（50809126798） | 6分54秒 |
| 2026-12-21 21:53 | workflow_dispatch | work/1221-snr-history | success | #1563（50804978316） | 5分46秒 |

## regenerate-saikyo.yml

- 名前: 最強戦の再生成
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2026-12-18 16:01 | workflow_dispatch | cloudflare | success | #55（50244608991） | 2分05秒 |
| 2026-12-13 20:57 | workflow_dispatch | cloudflare | success | #54（49106576991） | 2分01秒 |
| 2026-12-13 20:16 | workflow_dispatch | cloudflare | success | #53（49102864176） | 2分07秒 |
| 2026-12-13 10:29 | workflow_dispatch | cloudflare | success | #52（49051344133） | 1分50秒 |
| 2026-12-13 08:57 | workflow_dispatch | cloudflare | success | #51（49042978674） | 1分53秒 |

## regenerate-sitemap.yml

- 名前: サイトマップの lastmod の同期
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2026-12-21 11:09 | push | cloudflare | success | #223（50712319374） | 0分48秒 |
| 2026-12-21 00:35 | push | cloudflare | success | #222（50644696190） | 0分41秒 |
| 2026-12-20 09:12 | push | cloudflare | success | #221（50557934340） | 0分50秒 |
| 2026-12-19 22:52 | push | cloudflare | success | #220（50495427338） | 0分43秒 |
| 2026-12-19 10:24 | push | cloudflare | success | #219（50424979504） | 0分46秒 |

## research-candidates.yml

- 名前: 候補の調べもの
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2026-12-20 11:58 | workflow_dispatch | work/1220-wkp | success | #262（50573064663） | 0分44秒 |
| 2026-12-20 09:43 | workflow_dispatch | work/1220-wkp | success | #261（50560877845） | 0分45秒 |
| 2026-12-19 00:58 | workflow_dispatch | work/1219-rsc-79 | success | #260（50332466129） | 0分57秒 |
| 2026-12-19 00:57 | workflow_dispatch | work/1219-rsc-79 | success | #259（50332296726） | 0分39秒 |
| 2026-12-19 00:54 | workflow_dispatch | work/1219-rsc-79 | success | #258（50331791437） | 0分40秒 |

## run-daily.yml

- 名前: 毎朝の運行
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2026-12-21 04:00 | workflow_dispatch | cloudflare | success | #90（50666648885） | 21分12秒 |
| 2026-12-20 04:00 | workflow_dispatch | cloudflare | success | #89（50526978246） | 17分56秒 |
| 2026-12-19 04:00 | workflow_dispatch | cloudflare | success | #88（50366576478） | 17分37秒 |
| 2026-12-18 04:00 | workflow_dispatch | cloudflare | success | #87（50132789019） | 16分54秒 |
| 2026-12-17 04:00 | workflow_dispatch | cloudflare | failure | #86（49878866081） | 15分07秒 |

- #86 failure: ジョブ「live / regenerate / regenerate」 ステップ「飛ばしたページを報告」
- #86 failure: ジョブ「sns / regenerate / regenerate」 ステップ「飛ばしたページを報告」

## run-monthly.yml

- 名前: 月次の運行
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2026-12-21 11:01 | workflow_dispatch | work/1221-snr | success | #15（50711312064） | 4分11秒 |
| 2026-12-21 10:50 | workflow_dispatch | work/1221-snr | success | #14（50710082788） | 4分34秒 |
| 2026-12-21 10:03 | workflow_dispatch | work/1221-snr | success | #13（50704917399） | 3分51秒 |
| 2026-12-18 23:27 | workflow_dispatch | work/1215-anl | success | #12（50315461760） | 3分17秒 |
| 2026-12-01 02:00 | workflow_dispatch | cloudflare | success | #11（46468363464） | 6分34秒 |

## run-weekly.yml

- 名前: 週次の運行
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2026-12-21 12:24 | workflow_dispatch | work/1221-wac | success | #28（50720993798） | 2分17秒 |
| 2026-12-21 11:02 | workflow_dispatch | work/1221-wac | success | #27（50711514051） | 0分37秒 |
| 2026-12-21 11:01 | workflow_dispatch | cloudflare | success | #26（50711329263） | 2分12秒 |
| 2026-12-21 03:00 | workflow_dispatch | cloudflare | failure | #25（50660191347） | 12分01秒 |
| 2026-12-14 03:00 | workflow_dispatch | cloudflare | success | #24（49144005653） | 10分14秒 |

- #25 failure: ジョブ「youtube / regenerate / regenerate」 ステップ「飛ばしたページを報告」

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
| 2026-12-19 09:29 | workflow_dispatch | work/1219-wkp | success | #6（50418408696） | 1分08秒 |
| 2026-12-08 07:58 | workflow_dispatch | work/1208-pcr | success | #5（47939708790） | 3分11秒 |
| 2026-12-07 08:51 | workflow_dispatch | work/1207-pcr | success | #4（47718649897） | 1分07秒 |
| 2026-12-07 08:38 | workflow_dispatch | work/1207-pcr | success | #3（47717385209） | 2分52秒 |
| 2026-11-09 11:53 | workflow_dispatch | work/1109-pyv | success | #2（42553402487） | 2分24秒 |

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
| 2026-12-21 16:38 | workflow_dispatch | work/1221-lvp | success | #139（50753010462） | 5分13秒 |
| 2026-12-19 09:29 | workflow_dispatch | work/1219-wkp | success | #138（50418406115） | 6分09秒 |
| 2026-12-08 07:58 | workflow_dispatch | work/1208-pcr | success | #137（47939712118） | 6分22秒 |
| 2026-12-07 08:51 | workflow_dispatch | work/1207-pcr | success | #136（47718651966） | 3分33秒 |
| 2026-12-07 08:38 | workflow_dispatch | work/1207-pcr | success | #135（47717387183） | 5分09秒 |

## update-sns-book.yml

- 名前: SNS ブックの更新
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2026-12-21 22:37 | workflow_dispatch | cloudflare | success | #111（50812842318） | 0分34秒 |
| 2026-12-21 22:35 | workflow_dispatch | cloudflare | success | #110（50812532284） | 0分37秒 |
| 2026-12-21 22:09 | workflow_dispatch | work/1221-snr-history | success | #109（50807718146） | 0分40秒 |
| 2026-12-21 21:51 | workflow_dispatch | work/1221-snr-history | success | #108（50804637698） | 1分01秒 |
| 2026-12-21 21:51 | workflow_dispatch | work/1221-snr-history | success | #107（50804613743） | 0分38秒 |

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
| 2026-09-07 06:47 | dynamic | gh-pages | success | #472（34062103490） | 152042分37秒 |
| 2026-09-07 06:31 | dynamic | gh-pages | success | #471（34061305750） | 152055分38秒 |
| 2026-09-07 06:02 | dynamic | gh-pages | success | #470（34059796634） | 152079分03秒 |
| 2026-09-03 12:38 | dynamic | gh-pages | success | #469（33712062711） | 156287分14秒 |
| 2026-08-22 19:30 | dynamic | gh-pages | success | #468（32567785982） | 169905分28秒 |
