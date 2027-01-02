# Actions の実行結果（retroeater/mj）

- 書き出した時刻: 2027-01-02 14:30 JST
- 書き出した実行の契機: workflow_dispatch（main）
- 各ワークフローの直近 5 回。開始時刻は run_started_at（JST）。結論が空のものは status（実行中など）
- コミットの題とジョブのログの中身は書かない（カレンダーの同期の件数だけ別）。書き出しは mj-logs の sync-from-mj.yml（#498・#298）

## カレンダーの同期

- run-daily.yml の直近の終わった定期実行 #108（53184508928、1回目）で書いた件数。警告を数えない同期は —（#742）

| 同期 | 開始（JST） | 結論 | 書き込み | 追加 | 更新 | 削除 | 警告 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 本 | 2027-01-02 04:00 | success | 飛ばした（前回と同じ） | — | — | — | 0 |
| 誕生日 | 2027-01-02 04:00 | success | 差分なし | 0 | 0 | 0 | 0 |
| 道場部ゲスト | 2027-01-02 04:00 | success | 飛ばした（前回と同じ） | — | — | — | 0 |
| 放送対局 | 2027-01-02 04:05 | success | 書いた | 0 | 1 | 0 | — |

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
| 2027-01-02 14:21 | workflow_dispatch | work/0102-okk-compare2 | failure | #3945（53253577383） | 2分02秒 |
| 2027-01-02 13:56 | workflow_dispatch | work/0102-okk-publish | success | #3944（53250983332） | 2分28秒 |
| 2027-01-02 13:53 | workflow_dispatch | work/0102-okk-publish | success | #3943（53250699217） | 1分56秒 |
| 2027-01-02 13:34 | workflow_dispatch | work/0102-htk-fix | success | #3942（53248885800） | 2分31秒 |
| 2027-01-02 13:33 | workflow_dispatch | work/0102-htk-fix | failure | #3941（53248763275） | 2分07秒 |

- #3945 failure: ジョブ「check」 ステップ「Python のテスト」
- #3941 failure: ジョブ「check」 ステップ「Python のテスト」

## check-build-failure.yml

- 名前: 本番ビルド失敗の検知
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2027-01-02 14:27 | check_run | cloudflare | skipped | #6684（53254198970） | 0分01秒 |
| 2027-01-02 14:18 | check_run | cloudflare | skipped | #6683（53253281511） | 0分01秒 |
| 2027-01-02 14:04 | check_run | cloudflare | skipped | #6682（53251804753） | 0分10秒 |
| 2027-01-02 13:59 | check_run | cloudflare | skipped | #6681（53251322670） | 0分10秒 |
| 2027-01-02 13:56 | check_run | cloudflare | skipped | #6680（53251056601） | 0分01秒 |

## check-image-links.yml

- 名前: 画像リンク切れの検知
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2026-12-23 02:43 | workflow_dispatch | work/1223-wkp-timeout | success | #57（51126595387） | 10分10秒 |
| 2026-12-23 00:42 | workflow_dispatch | work/1222-slm | success | #56（51099107775） | 8分59秒 |
| 2026-12-19 09:29 | workflow_dispatch | work/1219-wkp | success | #55（50418411191） | 9分06秒 |
| 2026-12-08 07:58 | workflow_dispatch | work/1208-pcr | success | #54（47939656088） | 8分47秒 |
| 2026-12-07 08:50 | workflow_dispatch | work/1207-pcr | success | #53（47718632906） | 8分16秒 |

## check-meibo.yml

- 名前: 名簿と「プロ」シートの不一致の検知
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2026-12-23 02:43 | workflow_dispatch | work/1223-wkp-timeout | success | #34（51126501653） | 2分20秒 |
| 2026-12-18 23:52 | workflow_dispatch | cloudflare | success | #33（50320123798） | 2分28秒 |
| 2026-12-09 18:55 | workflow_dispatch | work/1209-aic-tidy | success | #32（48275755294） | 1分44秒 |
| 2026-12-09 18:18 | workflow_dispatch | work/1209-aic-tidy | success | #31（48269460452） | 1分30秒 |
| 2026-12-09 16:22 | workflow_dispatch | work/1209-aic-dupname | success | #30（48251420944） | 1分18秒 |

## check-saikyo-unregistered.yml

- 名前: 最強戦の出場者の登録漏れの検知
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2026-12-23 02:43 | workflow_dispatch | work/1223-wkp-timeout | success | #29（51126588625） | 1分01秒 |
| 2026-12-08 07:58 | workflow_dispatch | work/1208-pcr | success | #28（47939663938） | 0分52秒 |
| 2026-12-07 08:50 | workflow_dispatch | work/1207-pcr | success | #27（47718637363） | 0分39秒 |
| 2026-12-07 08:38 | workflow_dispatch | work/1207-pcr | success | #26（47717372527） | 0分46秒 |
| 2026-11-13 16:10 | workflow_dispatch | cloudflare | success | #25（43383891273） | 0分45秒 |

## check-sheets-reader.yml

- 名前: sheets-reader の確かめ
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2027-01-02 09:08 | workflow_dispatch | work/0102-pcr | success | #36（53220829570） | 2分44秒 |
| 2026-12-23 13:49 | workflow_dispatch | work/1223-ghf-close | success | #35（51250421304） | 2分12秒 |
| 2026-12-23 12:16 | workflow_dispatch | work/1223-ghf-dependabot | success | #34（51236099903） | 3分42秒 |
| 2026-12-19 18:38 | workflow_dispatch | work/1219-wkp | success | #33（50471761844） | 3分29秒 |
| 2026-12-19 09:29 | workflow_dispatch | work/1219-wkp | failure | #32（50418415534） | 8分43秒 |

- #32 failure: ジョブ「check」 ステップ「実行」

## check-site-down.yml

- 名前: 本番ページの停止の検知
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2026-12-24 10:44 | workflow_dispatch | cloudflare | failure | #7（51485081646） | 0分15秒 |
| 2026-12-23 12:20 | workflow_dispatch | cloudflare | success | #6（51236664406） | 0分12秒 |
| 2026-12-23 12:14 | workflow_dispatch | work/1223-cfu-ask | success | #5（51235655074） | 0分10秒 |
| 2026-12-23 12:14 | workflow_dispatch | work/1223-cfu-ask | success | #4（51235651466） | 0分12秒 |
| 2026-12-23 08:35 | workflow_dispatch | cloudflare | success | #3（51199125491） | 0分08秒 |

- #7 failure: ジョブ「本番のページが開けない」 ステップ「知らせる(dry_run でなければ失敗させる)」

## check-wayhome.yml

- 名前: 帰り道の新しい回の確かめ
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2026-12-23 08:58 | workflow_dispatch | work/1223-aut-notice | success | #9（51203096024） | 1分44秒 |
| 2026-12-23 08:36 | workflow_dispatch | work/1223-aut-notice | success | #8（51199333532） | 1分51秒 |
| 2026-12-23 00:39 | workflow_dispatch | work/1222-slm | success | #7（51098611936） | 1分00秒 |
| 2026-12-23 00:38 | workflow_dispatch | work/1222-slm | success | #6（51098286695） | 1分02秒 |
| 2026-12-08 20:00 | workflow_dispatch | work/1208-snb | success | #5（48045328440） | 0分55秒 |

## cleanup-branches.yml

- 名前: マージ済みブランチの片付け
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2026-12-23 02:43 | workflow_dispatch | work/1223-wkp-timeout | success | #19（51126507594） | 0分48秒 |
| 2026-11-09 11:53 | workflow_dispatch | work/1109-pyv | success | #18（42553385863） | 0分22秒 |
| 2026-11-02 08:40 | workflow_dispatch | work/1102-nod | success | #17（41363283882） | 0分25秒 |
| 2026-10-31 10:52 | schedule | cloudflare | success | #16（41157417071） | 0分23秒 |
| 2026-10-30 11:10 | schedule | cloudflare | success | #15（40990161216） | 0分36秒 |

## cleanup-logs.yml

- 名前: 作業ログの片付け
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2026-12-23 02:43 | workflow_dispatch | work/1223-wkp-timeout | success | #26（51126513197） | 1分13秒 |
| 2026-12-08 08:30 | workflow_dispatch | work/1208-gdv-refs | success | #25（47944984932） | 0分41秒 |
| 2026-12-08 08:28 | workflow_dispatch | work/1208-gdv-refs | success | #24（47944634924） | 0分47秒 |
| 2026-12-07 08:10 | workflow_dispatch | work/1206-wkp | success | #23（47714636432） | 0分36秒 |
| 2026-12-06 23:16 | workflow_dispatch | work/1206-wkp | success | #22（47659868635） | 0分39秒 |

## convert-x-posts.yml

- 名前: X の投稿の変換
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2027-01-02 09:08 | workflow_dispatch | work/0102-pcr | success | #150（53220824735） | 0分30秒 |
| 2026-12-31 21:48 | workflow_dispatch | work/1231-lgk | success | #149（52967506253） | 0分38秒 |
| 2026-12-31 21:47 | workflow_dispatch | work/1231-lgk | success | #148（52967393017） | 0分35秒 |
| 2026-12-31 19:06 | workflow_dispatch | work/1231-lgk | success | #147（52944997233） | 0分36秒 |
| 2026-12-31 19:05 | workflow_dispatch | cloudflare | success | #146（52944837882） | 0分49秒 |

## fetch-cyber-forecast.yml

- 名前: 国家サイバー統括室の X と Claude 公式（X・changelog・ブログ）の取得
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2026-12-24 08:16 | workflow_dispatch | work/1224-aut | success | #24（51461752519） | 3分33秒 |
| 2026-12-23 18:40 | workflow_dispatch | work/1223-aut-threat | success | #23（51300417478） | 2分03秒 |
| 2026-12-23 18:37 | workflow_dispatch | work/1223-aut-threat | success | #22（51299857049） | 1分56秒 |
| 2026-12-23 18:36 | workflow_dispatch | work/1223-aut-threat | success | #21（51299517003） | 1分27秒 |
| 2026-12-23 18:33 | workflow_dispatch | work/1223-aut-threat | success | #20（51299040592） | 2分07秒 |

## fetch-gsc.yml

- 名前: Search Console のエクスポート
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2027-01-02 08:24 | workflow_dispatch | cloudflare | success | #43（53215886211） | 26分55秒 |
| 2027-01-01 03:14 | workflow_dispatch | work/0101-wkp | success | #42（53015076734） | 2分08秒 |
| 2026-12-26 11:49 | workflow_dispatch | work/1225-seo | success | #41（51886297395） | 1分40秒 |
| 2026-12-26 11:46 | workflow_dispatch | work/1225-seo | success | #40（51885975632） | 1分37秒 |
| 2026-12-23 10:27 | workflow_dispatch | work/1223-gsi | success | #39（51218598344） | 1分29秒 |

## fetch-hit-counts.yml

- 名前: 自ドメインの計測の集計
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2026-12-26 22:50 | workflow_dispatch | work/1226-anl | success | #6（51956893378） | 2分11秒 |
| 2026-12-26 22:28 | workflow_dispatch | work/1226-anl | success | #5（51954435165） | 1分58秒 |
| 2026-12-26 22:26 | workflow_dispatch | work/1226-anl | failure | #4（51954225956） | 1分42秒 |
| 2026-12-26 22:15 | workflow_dispatch | cloudflare | success | #3（51953021524） | 1分54秒 |
| 2026-12-23 02:43 | workflow_dispatch | work/1223-wkp-timeout | success | #2（51126521921） | 1分46秒 |

- #4 failure: ジョブ「fetch」 ステップ「Pythonをセットアップ」

## fetch-redirect-counts.yml

- 名前: 転送の件数の集計
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2027-01-01 03:29 | workflow_dispatch | work/0101-xpi | success | #94（53017230413） | 5分58秒 |
| 2027-01-01 03:25 | workflow_dispatch | work/0101-xpi | success | #93（53016701477） | 6分52秒 |
| 2027-01-01 03:19 | workflow_dispatch | work/0101-xpi | failure | #92（53015848798） | 9分10秒 |
| 2027-01-01 03:12 | workflow_dispatch | work/0101-xpi | success | #91（53014776823） | 6分33秒 |
| 2027-01-01 03:06 | workflow_dispatch | work/0101-xpi | success | #90（53013936066） | 5分27秒 |

- #92 failure: ジョブ「fetch」 ステップ「AI からの流入を取得」

## fetch-x-posts.yml

- 名前: X の投稿の試し取り
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2026-12-31 19:02 | workflow_dispatch | work/1231-lgk | success | #45（52944468074） | 1分32秒 |
| 2026-12-31 19:01 | workflow_dispatch | work/1231-lgk | success | #44（52944289928） | 0分59秒 |
| 2026-12-31 18:59 | workflow_dispatch | cloudflare | success | #43（52944040633） | 1分07秒 |
| 2026-12-23 00:42 | workflow_dispatch | work/1222-slm | success | #42（51099106631） | 0分57秒 |
| 2026-12-22 09:02 | workflow_dispatch | work/1222-wkp | success | #41（50931098559） | 0分34秒 |

## fetch-youtube.yml

- 名前: YouTube の情報の取得
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2026-12-31 23:13 | workflow_dispatch | cloudflare | success | #13（52979571287） | 11分22秒 |
| 2026-12-30 17:25 | workflow_dispatch | cloudflare | success | #12（52711502097） | 9分31秒 |
| 2026-12-30 17:06 | workflow_dispatch | cloudflare | success | #11（52708720126） | 11分34秒 |
| 2026-12-18 13:46 | workflow_dispatch | cloudflare | success | #10（50227133560） | 8分25秒 |
| 2026-12-03 03:20 | workflow_dispatch | work/1203-prp-yt | failure | #9（46938800379） | 2分34秒 |

- #9 failure: ジョブ「report」 ステップ「取得の失敗を報告」

## import-houou-ampai.yml

- 名前: 鳳凰戦の進行中の期の取り込み
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2026-12-27 17:01 | workflow_dispatch | cloudflare | success | #11（52078585047） | 1分53秒 |
| 2026-12-27 17:00 | workflow_dispatch | cloudflare | success | #10（52078478157） | 0分31秒 |
| 2026-12-27 16:59 | workflow_dispatch | cloudflare | success | #9（52078368158） | 0分34秒 |
| 2026-12-13 10:12 | workflow_dispatch | work/1213-fcs-csv | success | #8（49049835896） | 4分08秒 |
| 2026-12-13 10:10 | workflow_dispatch | work/1213-fcs-csv | success | #7（49049690904） | 0分49秒 |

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
| 2027-01-02 14:03 | issues | cloudflare | success | #141（53251707448） | 0分48秒 |
| 2027-01-02 13:40 | issues | cloudflare | success | #140（53249490109） | 0分50秒 |
| 2027-01-02 12:05 | issues | cloudflare | success | #139（53239693228） | 0分41秒 |
| 2027-01-02 11:33 | issues | cloudflare | success | #138（53236463806） | 0分48秒 |
| 2027-01-02 11:13 | issues | cloudflare | success | #137（53234268660） | 0分58秒 |

## regenerate-page.yml

- 名前: ページの再生成
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2027-01-02 14:27 | workflow_dispatch | work/0102-okk-compare2 | success | #2163（53254118327） | 1分37秒 |
| 2027-01-02 14:18 | workflow_dispatch | work/0102-okk-compare2 | success | #2162（53253207164） | 2分57秒 |
| 2027-01-02 13:59 | push | cloudflare | success | #2161（53251253460） | 3分54秒 |
| 2027-01-02 13:56 | workflow_dispatch | work/0102-okk-publish | success | #2160（53250985521） | 1分32秒 |
| 2027-01-02 13:53 | workflow_dispatch | work/0102-okk-publish | success | #2159（53250701259） | 3分47秒 |

## regenerate-saikyo.yml

- 名前: 最強戦の再生成
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2026-12-27 21:57 | workflow_dispatch | cloudflare | success | #59（52111962261） | 2分14秒 |
| 2026-12-23 22:15 | workflow_dispatch | work/1223-snu | success | #58（51341294673） | 3分18秒 |
| 2026-12-23 22:10 | workflow_dispatch | work/1223-snu | success | #57（51340332761） | 2分31秒 |
| 2026-12-23 00:42 | workflow_dispatch | work/1222-slm | success | #56（51099106646） | 1分01秒 |
| 2026-12-18 16:01 | workflow_dispatch | cloudflare | success | #55（50244608991） | 2分05秒 |

## regenerate-sitemap.yml

- 名前: サイトマップの lastmod の同期
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2027-01-02 13:59 | push | cloudflare | success | #381（53251253445） | 0分26秒 |
| 2027-01-02 13:37 | push | cloudflare | success | #380（53249188339） | 0分23秒 |
| 2027-01-02 13:30 | push | cloudflare | success | #379（53248499467） | 0分26秒 |
| 2027-01-02 13:08 | push | cloudflare | success | #378（53246216399） | 0分28秒 |
| 2027-01-02 12:59 | push | cloudflare | success | #377（53245290959） | 0分21秒 |

## research-candidates.yml

- 名前: 候補の調べもの
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2027-01-01 11:50 | workflow_dispatch | work/0101-cap | success | #384（53078268859） | 2分25秒 |
| 2027-01-01 11:49 | workflow_dispatch | work/0101-cap | success | #383（53078257493） | 1分25秒 |
| 2027-01-01 11:49 | workflow_dispatch | work/0101-cap | success | #382（53078180600） | 0分37秒 |
| 2027-01-01 11:48 | workflow_dispatch | work/0101-cap | failure | #381（53078085223） | 0分46秒 |
| 2027-01-01 11:47 | workflow_dispatch | work/0101-cap | failure | #380（53078000215） | 0分41秒 |

- #381 failure: ジョブ「research」 ステップ「実行」
- #380 failure: ジョブ「research」 ステップ「実行」

## run-daily.yml

- 名前: 毎朝の運行
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2027-01-02 04:00 | workflow_dispatch | cloudflare | success | #108（53184508928） | 21分17秒 |
| 2027-01-01 04:00 | workflow_dispatch | cloudflare | success | #107（53021525751） | 22分19秒 |
| 2026-12-31 04:00 | workflow_dispatch | cloudflare | failure | #106（52818721586） | 22分13秒 |
| 2026-12-30 04:00 | workflow_dispatch | cloudflare | success | #105（52591611669） | 19分41秒 |
| 2026-12-29 04:00 | workflow_dispatch | cloudflare | cancelled | #104（52363826128） | 25分02秒 |

- #106 failure: ジョブ「sns / update」 ステップ「実行」
- #104 cancelled: ジョブ「sns / updates_json」 ステップ「リポジトリをチェックアウト」

## run-monthly.yml

- 名前: 月次の運行
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2027-01-01 03:14 | workflow_dispatch | work/0101-wkp | success | #27（53015082678） | 11分36秒 |
| 2027-01-01 02:00 | workflow_dispatch | cloudflare | success | #26（53004345873） | 30分55秒 |
| 2026-12-26 12:13 | workflow_dispatch | work/1225-seo | success | #25（51888832600） | 5分01秒 |
| 2026-12-25 19:36 | workflow_dispatch | work/1225-ghf-backup | success | #24（51771594309） | 3分52秒 |
| 2026-12-25 19:36 | workflow_dispatch | work/1225-ghf-backup | success | #23（51771547451） | 0分27秒 |

## run-weekly.yml

- 名前: 週次の運行
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2026-12-28 08:20 | workflow_dispatch | cloudflare | failure | #34（52148996403） | 2分02秒 |
| 2026-12-25 10:15 | workflow_dispatch | work/1224-cap-weekly | success | #33（51700264610） | 2分19秒 |
| 2026-12-24 14:12 | workflow_dispatch | work/1224-cap-weekly | success | #32（51515658783） | 1分53秒 |
| 2026-12-24 14:08 | workflow_dispatch | work/1224-cap-weekly | success | #31（51515011050） | 1分55秒 |
| 2026-12-24 13:06 | workflow_dispatch | work/1224-aiv | success | #30（51506167353） | 1分52秒 |

- #34 failure: ジョブ「a11y」 ステップ「ページを調べる」

## security-check.yml

- 名前: セキュリティ検査
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2027-01-02 09:08 | workflow_dispatch | work/0102-pcr | success | #34（53220827175） | 2分17秒 |
| 2026-12-24 15:07 | workflow_dispatch | work/1224-srv | success | #33（51523677716） | 2分49秒 |
| 2026-12-24 14:58 | workflow_dispatch | work/1224-srv | success | #32（51522246516） | 2分51秒 |
| 2026-12-23 19:05 | workflow_dispatch | work/1223-gdi-growth | success | #31（51305138133） | 2分07秒 |
| 2026-12-23 18:57 | workflow_dispatch | work/1223-gdi-growth | success | #30（51303550603） | 2分08秒 |

## sync-birthday-calendar.yml

- 名前: 誕生日カレンダーの同期
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2027-01-02 09:08 | workflow_dispatch | work/0102-pcr | success | #25（53220831780） | 2分24秒 |
| 2026-12-25 00:24 | workflow_dispatch | cloudflare | success | #24（51614190043） | 1分52秒 |
| 2026-12-25 00:21 | workflow_dispatch | work/1224-kld | success | #23（51613696375） | 2分29秒 |
| 2026-12-23 08:19 | workflow_dispatch | work/1223-wkp-sync | success | #22（51196215492） | 1分25秒 |
| 2026-12-23 02:46 | workflow_dispatch | work/1223-wkp-timeout | success | #21（51127236074） | 1分35秒 |

## sync-books-calendar.yml

- 名前: 書籍カレンダーの同期
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2026-12-23 08:19 | workflow_dispatch | work/1223-wkp-sync | success | #20（51196211183） | 2分09秒 |
| 2026-12-23 02:43 | workflow_dispatch | work/1223-wkp-timeout | success | #19（51126540384） | 4分49秒 |
| 2026-12-23 00:42 | workflow_dispatch | work/1222-slm | success | #18（51099107215） | 2分09秒 |
| 2026-12-12 10:39 | workflow_dispatch | work/1212-wkp-cycle | success | #17（48914225426） | 0分25秒 |
| 2026-12-10 08:39 | workflow_dispatch | work/1210-bks | success | #16（48432481690） | 0分59秒 |

## sync-dojo-calendar.yml

- 名前: 道場部ゲストのカレンダーの同期
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2026-12-29 18:12 | workflow_dispatch | cloudflare | success | #79（52488678523） | 2分42秒 |
| 2026-12-29 18:09 | workflow_dispatch | cloudflare | success | #78（52488193329） | 1分47秒 |
| 2026-12-25 00:21 | workflow_dispatch | work/1224-kld | success | #77（51613700035） | 1分58秒 |
| 2026-12-23 09:49 | workflow_dispatch | work/1223-ops | success | #76（51212142179） | 1分40秒 |
| 2026-12-22 15:26 | workflow_dispatch | work/1222-ops-dojo | success | #75（50990271703） | 2分18秒 |

## sync-yotei.yml

- 名前: 予定表の取り込み
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2027-01-02 09:13 | workflow_dispatch | work/0102-pcr | success | #12（53221309220） | 0分54秒 |
| 2026-12-25 00:23 | workflow_dispatch | cloudflare | success | #11（51613974150） | 0分53秒 |
| 2026-12-25 00:21 | workflow_dispatch | work/1224-kld | success | #10（51613692249） | 1分37秒 |
| 2026-12-23 08:19 | workflow_dispatch | work/1223-wkp-sync | success | #9（51196219806） | 1分25秒 |
| 2026-12-23 02:46 | workflow_dispatch | work/1223-wkp-timeout | success | #8（51127241769） | 1分57秒 |

## tmp-verify-paginate.yml

- 名前: tmp-verify-paginate
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2026-10-31 08:26 | push | work/1031-pgv | success | #1（41144495551） | 0分57秒 |

## try-ios-sim.yml

- 名前: Try iOS simulator Safari
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2027-01-02 12:04 | push | work/0102-snr-sim | success | #18（53239632529） | 4分45秒 |
| 2027-01-02 11:56 | push | work/0102-snr-sim | success | #17（53238752293） | 7分36秒 |
| 2026-12-30 22:21 | push | work/1230-uix-menu | failure | #16（52758690208） | 3分27秒 |
| 2026-12-30 22:14 | push | work/1230-uix-menu | success | #15（52757556258） | 4分26秒 |
| 2026-12-30 22:03 | push | work/1230-uix-menu | success | #14（52755691184） | 5分31秒 |

- #16 failure: ジョブ「try」 ステップ「XCUITest で ≡ のメニュー」

## update-live-channel.yml

- 名前: 「連盟ch」の取り込み
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2026-12-31 22:58 | workflow_dispatch | work/1231-whi | success | #161（52977418738） | 6分12秒 |
| 2026-12-30 08:16 | workflow_dispatch | work/1230-yta | success | #160（52635110421） | 5分31秒 |
| 2026-12-29 16:03 | workflow_dispatch | cloudflare | success | #159（52469400440） | 6分52秒 |
| 2026-12-29 15:51 | workflow_dispatch | work/1229-fcm | success | #158（52467773948） | 4分54秒 |
| 2026-12-25 18:12 | workflow_dispatch | work/1224-yta-pub | success | #157（51761014349） | 5分02秒 |

## update-sns-book.yml

- 名前: SNS ブックの更新
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2027-01-02 09:13 | workflow_dispatch | work/0102-pcr | success | #164（53221307002） | 1分21秒 |
| 2027-01-01 03:20 | workflow_dispatch | work/0101-snr | success | #163（53015996746） | 1分08秒 |
| 2027-01-01 03:20 | workflow_dispatch | work/0101-snr | success | #162（53015993853） | 0分42秒 |
| 2026-12-31 23:39 | workflow_dispatch | cloudflare | success | #161（52983393475） | 2分04秒 |
| 2026-12-31 23:25 | workflow_dispatch | cloudflare | success | #160（52981420811） | 1分14秒 |

## write-actions-report.yml

- 名前: 朝の報告・実行結果・識別子の一覧の書き出し
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2027-01-02 05:15 | workflow_dispatch | cloudflare | success | #7（53193578928） | 3分48秒 |
| 2027-01-01 05:15 | workflow_dispatch | cloudflare | success | #6（53031699615） | 3分13秒 |
| 2026-12-31 05:15 | workflow_dispatch | cloudflare | success | #5（52831546406） | 3分05秒 |
| 2026-12-30 05:15 | workflow_dispatch | cloudflare | success | #4（52604892661） | 3分24秒 |
| 2026-12-29 15:45 | workflow_dispatch | cloudflare | success | #3（52466973261） | 2分10秒 |

## dependabot-updates

- 名前: Dependabot Updates
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2027-01-02 07:28 | dynamic | cloudflare | success | #11（53209387146） | 2分05秒 |
| 2027-01-02 07:27 | dynamic | cloudflare | success | #10（53209319286） | 1分02秒 |
| 2026-12-23 12:34 | dynamic | cloudflare | success | #9（51238930963） | 2分22秒 |
| 2026-12-23 12:24 | dynamic | cloudflare | success | #8（51237306163） | 1分18秒 |
| 2026-12-23 11:47 | dynamic | cloudflare | failure | #7（51231465826） | 2分57秒 |

- #7 failure: ジョブ「Dependabot」 ステップ「Run Dependabot」

## update-graph

- 名前: Dependency Graph
- state: active

| 開始（JST） | 契機 | ブランチ | 結論 | run 番号（ID） | 所要時間 |
| --- | --- | --- | --- | --- | --- |
| 2027-01-02 09:20 | dynamic | cloudflare | success | #10（53222163918） | 1分21秒 |
| 2026-12-27 23:32 | dynamic | cloudflare | success | #9（52123321430） | 1分38秒 |
| 2026-12-23 13:53 | dynamic | cloudflare | success | #8（51251058335） | 1分29秒 |
| 2026-12-23 12:21 | dynamic | cloudflare | success | #7（51236761904） | 1分38秒 |
| 2026-12-11 13:55 | dynamic | cloudflare | success | #6（48716896035） | 1分15秒 |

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
