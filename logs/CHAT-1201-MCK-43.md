# CHAT-1201-MCK-43

- 着手日時: 2026-12-01
- 対象issue: #304
- ブランチ: work/1201-mck
- 着手時HEAD: 436b4d0

## 指示

【Claude作成】Claude Code 向け指示：#304 月次運用チェック（2026-12 の回）の項目を読み出し、Code でできる項目を実施して、画面で見る項目の手順を作る Chat-Ref: CHAT-1201-MCK-43 マージ: ドキュメントのみ（ログ・docs/decisions）なので完了報告のうえ cloudflare へ入れてよい 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1201-mck の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1201-mck を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1201-mck origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる。 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
#304（月次運用チェック）の 2026-12 の回を始める。11月の回（CHAT-1101-MCK-23）と同じ形で、Code が本文の項目と11月の記録を読み出し、Code でできる項目を実施し、残りを「チャット側が平野さんの Chrome で読む手順」にする。#304 への記録（「2026-12 実施」のコメント）は、全項目がそろってから別の指示で書く。
決定（平野さん・各系列のチャット）

* 月次チェックは MCK 系列のチャットだけが行う（2026-10-13 の申送り）
* (13) の Observability: 2026-12 の回は Subscriptions の状態と取り込み量を読むだけにし、解約の確認・手続きはしない（12/2 の【R#298】、OBS のチャットが行う。#304 の本文 (13) の行のとおり）
* (14) Bing Webmaster Tools を毎月の項目にした（2026-11-12、docs/decisions/operations.md「2026-11-12（CHAT-1112-MCK-42）」）

前提（チャット側。平野さんの決定ではない）

* #304 は Open。本文の項目は (1)〜(14)（2026-12-01 にチャット側が REST で本文の見出しを読んだ）。11/12 以降にほかの系列が本文に足した行がある（要確認。コメントで読んだもの）: (13) に Spend limits（$20・Block usage）を見る行（CHAT-1120-CFX-03）、(9) に Search for Agents を見直すきっかけの2点（CHAT-1127-SEO-40）と Zero Trust の Access のアプリケーションの対象（CHAT-1128-CFX-05）
* 11月の値（比べる元）は #304 の「2026-11 実施」のコメント https://github.com/retroeater/mj/issues/304#issuecomment-6551825397 とその追記。(14) の比べる元は 2026-11-12 のコメント https://github.com/retroeater/mj/issues/304#issuecomment-6839097845 （チャット側が読んだ申告値）
* 12月の回で追加で見ること（11/2 の MCK の引継ぎ、CHAT-1102-MCK-40 の申送り）:
   * (13) ビルド1回の所要時間: 11月の基準は約30秒（25〜38秒、1回だけ1分33秒。要確認。「2026-11 実施」のコメントにあるはず）。12月の値を控える。伸びの目安を決めるかは平野さんに聞く（チャット側が行う）
   * Web Analytics: 10/19 夜〜11/1 昼の値が欠けている（CSP の `connect-src` が送信を止めていた。CHAT-1101-MCK-33 で直した）。11月の値は 11/1 以降だけになる。(1) の AI 参照元・(2) Core Web Vitals・(3) のデバイス比率は、11/1 以降で読めるか・前月と比べられるかを書く
   * (9) の監査ログ: 2026-11-02 の変更（ログインメール・連絡先・Minimum TLS 1.2）が監査ログ（`accounts/{id}/logs/audit`）に出ているかを読み、平野さんの申告値を検証済みにする。Code が API で読めないなら、チャット側の画面の手順にする
   * (5) issue の棚卸し: 候補を挙げて止まる2段で行う（判断は平野さん）。#239（11月の (5) で「シートの列の件」と取り違えた。中身を確かめてから候補にする）・#21（平野さんは「まだ決めない」〈11/1〉）・pro/ に関わる issue 10件（#159・#13・#24・#82・#238・#405・#23・#22・#139・#416。#641〈pro/ の公開〉の後にどうなったか）も見る
   * (6) #357 の通知: scripts/ が参照するログを残す決定は、2026-11 の後半に置き換わった（docs/decisions/operations.md の「scripts/・workers/・.github/ のコメントが Chat-Ref を書いているログも消してよい」の行。要確認）。11月の通知の件数と、残っているログを書く
   * #653（Web Analytics の計測の停止を週次で検知する）は Open のまま（2026-12-01 にチャット側が REST で確かめた）。作るか・閾値は平野さんに聞く（チャット側が行う）
* 画面でしか見られない項目は、チャット側が平野さんの Chrome（Claude in Chrome、ログイン済み）で読む。手順は docs/notes/chrome-reading.md と、Cloudflare の照合は docs/notes/cloudflare.md「Chrome からダッシュボードの API を読む」。Code は画面を見られないので、その項目は「どの画面のどこを見るか」の手順にする

手順

1. #304 の state・本文の (1)〜(14) と、「2026-11 実施」のコメントとその追記、11/12 以降のコメントを読み、着手中のコメントを残す（本文・状態・ラベルは変えない）。各項目を表にする: 項目・見る場所（画面の名前と直接開ける URL、または API・ワークフロー）・Code でできるか（できる／チャット側が画面で）・11月の値（比べる項目は、値を全部書く。「略」にしない）
2. Code でできる項目を実施し、結果を表に入れる（例: (4) の 12/1 の run-monthly〈fetch-gsc〉の結果と #304 への robots.txt の差分のコメントの有無、(6) の #357 の11月の通知、Search Console の API で取れるもの、Cloudflare の API で取れる使用量・Synthetic monitoring・監査ログ）。(5) は候補を一覧にして止まる（候補ごとに issue 番号・題・理由・最後の更新日。判断は「判断が必要なこと」へ）。API で見られない項目は理由を書く
3. 残りの項目を「チャット側が平野さんの Chrome で読む手順」としてログに書く（画面の名前・直接開ける URL・見る値・11月の値。前提の「12月の回で追加で見ること」を含める）。11月と比べて大きく変わった値があれば「判断が必要なこと」に書く。決定節を docs/decisions/operations.md に足す（CLAUDE.md「作業ログ」節）

止まる条件

* #304 が Open でない、または他セッションの着手中コメントがあり、その作業がこの回の記録・本文を変えている
* 項目が (1)〜(14) でない（数と見出しを書いて、読み出しだけで止まる）
* 取り込みで docs/decisions/operations.md の末尾への追記どうしが衝突したら両方を残して解き、解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1201-MCK-43.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 0: 「指示」欄の末尾が指示文の最後の行（「不明な点があれば、…この行が指示文の最後の行です。」）と一致することを確かめた
- 同じ Chat-Ref のコミット: `git log origin/cloudflare --grep=CHAT-1201-MCK-43` は0件。`XXX` の重複は対象外（MCK 系列の続き）。0章ゲートは実装を含まないため対象外。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）の欠けなし
- #304 は Open（2026-12-01、GitHub の API）。ラベル「分野: 整理・保守」
- 作業ブランチ: work/1201-mck はローカル・リモートとも無く、`git checkout -b work/1201-mck origin/cloudflare`（436b4d0）で作った
- #304 の着手中のコメント: https://github.com/retroeater/mj/issues/304#issuecomment-7295956458 。ほかの着手中（11-12・11-19・11-27・11-28 の本文の行の追加）はどれも直後に完了のコメントがあり、今動いているものは無い（止まる条件に当たらない）
- コードを変えない指示なので、サブエージェントのレビューは対象外

### 1. 項目（本文の (1)〜(14)）

本文の「毎月の手作業」は (1)〜(14) の14項目（止まる条件に当たらない）。前提の「11/12 以降に足した行」は本文にあった: (13) の Spend limits の行（11-19）、(9) の Search for Agents の2点（11-27）と Zero Trust の Access の行（11-28）。(13) の Observability の行は「2026-12 の回は Subscriptions を読むだけ」と書いてある（決定のとおり）。

「Code」の列: ○＝Code が実施した、△＝一部だけ（残りは画面）、×＝チャット側が平野さんの Chrome で（Code は画面を見られない。Cloudflare・Search Console のトークンはこのセッションに無い〈環境変数に無い〉。`CLOUDFLARE_API_TOKEN` は登録しない規則）。11月の値は「2026-11 実施」のコメント（https://github.com/retroeater/mj/issues/304#issuecomment-6551825397 ）とその追記、(14) は 11-12 のコメント（https://github.com/retroeater/mj/issues/304#issuecomment-6839097845 ）。

| 項目 | 見る場所 | Code | 11月の値 | 12月（Code の結果） |
|---|---|---|---|---|
| (1) AI 検索での言及（#230） | Search Console の生成 AI 機能・Bing の AI Performance・Web Analytics のリファラ・AI Crawl Control の紹介 | × | 生成 AI 機能（28日、10-02〜10-29）表示回数 247・83ページ、3か月 295。Bing の AI Performance 引用 460（09-16〜10-29。うち 10-01〜10-29 が 432）、grounding query 上位「麻雀最強戦 2025 プロ対局」141・「麻雀 プロ 一覧」64・「麻雀最強戦2026」59。Web Analytics の AI のリファラは計測停止で読めない（10月: 5つとも 0）。AI Crawl Control の AI からの紹介 387（Google 334・Microsoft 50） | なし（API で取れない。画面） |
| (2) Core Web Vitals（#262） | Web Analytics → Core Web Vitals | × | LCP 良好 99%・p50 256ms・p75 500ms・p90 860ms。INP 95% / 3% / 1%。CLS 97% / 2% / 1%（ほぼ 10-21 より前のデータ） | なし（画面） |
| (3) デバイス比率 | Cloudflare の HTTP Traffic（Source device type）・Search Console のデバイス別 | △ | Cloudflare（30日、リクエスト）desktop 57.6% / mobile 41.8% / tablet 0.7%。Search Console（10-02〜10-29、表示回数 11,653）モバイル 77.9% / PC 20.4% / タブレット 1.8% | Search Console（11-01〜11-28、表示回数 54,933）: モバイル 79.9% / PC 18.3% / タブレット 1.8%（クリック 1,851: モバイル 1,466・PC 351・タブレット 34）。`docs/gsc/2026-12-01/20261101-20261128/device.csv` から計算。Cloudflare の側は画面 |
| (4) robots.txt の差分 | #304 への自動のコメント（`fetch-gsc.yml`） | ○ | 10-01 の後、差分の通知なし。11-01 の取得は 10-09 と同じ | 月次の運行（`run-monthly.yml`、run 46468363464、11-30 17:00 UTC = 12-01 02:00 JST）は全ジョブ success（gsc / fetch・redirects / fetch・closed / convert・closed-issue）。#304 に robots.txt の差分のコメントは付いていない（差分のコメントは 10-01 の1件だけ）。`docs/gsc/2026-12-01/robots.txt` は `docs/gsc/2026-11-01/robots.txt` と同じ（`diff` で差なし） |
| (5) issue の棚卸し | GitHub の issue | △ | Open 214・保留 51・90日以上更新なし 0・保留の待ちが満たされた候補 0。深い棚卸しは MCK-28・32 で（閉じた 8・統合 5・本文の直し 1） | 下の「(5) の結果」（候補を挙げて止まる） |
| (6) #357 の通知 | #357 のコメント（`cleanup-logs.yml`） | ○ | 10-18（212件）・10-25（198件・165件）の通知に片付けのコメントなし → MCK-27・31・34 で片付けた | 下の「(6) の結果」 |
| (7) インデックスの登録（ページ） | Search Console → ページ | × | 登録済み 1,310 / 未登録 2,250（重複 1,010・代替〈適切な canonical〉99・リダイレクト 17・soft 404 8・404 5・noindex 2・検出未登録 860・クロール済み未登録 247・5xx 1） | なし（API で取れない） |
| (8) クロールの統計情報の 403 | Search Console → 設定 → クロールの統計情報 | × | 2,690 リクエスト・平均 104ms。403 の行は無し。200 90%・404 5%・301 4%・その他・304 は 1% 未満 | なし（画面） |
| (9) Cloudflare の設定と記録の照合 | ダッシュボードの API（GET）と `docs/notes/cloudflare.md` | △ | 食い違い無し。Speed: HTTP/3・0-RTT・Always use HTTPS はオン、Rocket Loader・Early Hints・Polish・WebP・Email Obfuscation・Speed Brain はオフ。AI bot policies: ai_training=disallow・Bot Preference Sync オン・AI Labyrinth 無効・SBFM の definitely automated は allow。Rate limiting 2本（#124: Managed Challenge・30回/60秒、`/api/ask`: Block・5回/60秒・10分）。カスタムルール1本「Block non-GET/HEAD methods」。Domain Registration: Auto renew オン・期限 2028-03-20・lock オン。Workers Builds の除外: mj の本番 `.git/`・`docs/**`・`node_modules/**`・`workers/**`、非本番は `workers/**` なし、mj-ask・mj-scheduler は path_includes のみ | Search for Agents の (b) だけ Code が公式を読んだ（下の「(9) の結果」）。ほかは画面（ダッシュボードの API） |
| (10) ホストの状態・手動による対策・セキュリティの問題 | Search Console | × | ホストの状態: ryoei.pro・www とも問題なし。手動による対策・セキュリティの問題: どちらも「問題は検出されませんでした」 | なし（画面） |
| (11) Synthetic monitoring | Speed → Synthetic monitoring | × | 10-31 の実行: / 99・jpml_pros 99・houou_results 100・live/ 99・title/ 99 | なし（画面） |
| (12) 分析情報 | Search Console → 分析情報 | △ | クリック 375（+287%）・表示 1.17万（+413%）。参考（API）: クリックの伸びが大きいページ `/houou/ranking/total/`（0→27）・選手個別ページ3件・`/title/`（0→14）・`/saikyo/2026.html`（0→10） | 参考（API の page.csv・query.csv、11-01〜11-28 と 10-02〜10-29 の比較）: page.csv のクリック合計 383 → 1,890、表示 12,239 → 58,912、行数 599 → 2,179。クリックの伸びが大きいページは `/houou/ranking/total/`（27 → 168）、鳳凰戦の選手個別ページ（`/houou/players/?name=…`）4件（0 → 69・40・35・28）、`/title/houou/`（0 → 31）、WRC-R の選手個別ページ1件（2 → 32）、`/title/pro-queen/24.html`（0 → 26）。表示の伸びは選手個別ページ（wrcr・ouka・saikyo）が上位。画面の「分析情報」の値は画面で控える |
| (13) Workers Paid の使用量・ビルド1回の所要時間・Observability・Spend limits | Billing・Workers & Pages → mj → Deployments | △ | 使用量（10-09〜10-31）: ビルド 280 / 6,000 分・リクエスト 6.65k・CPU 32.13k ms・D1 読み 1.2k / 書き 523・$0。8割超えなし。ビルド1回（Deployments）: 25〜38秒、1回だけ 1分33秒、失敗1回（36秒）。基準は約30秒（前提の「要確認」は「2026-11 実施」のコメントにあった） | 下の「(13) の結果」（上限の目安だけ）。Billing・Deployments・Subscriptions・Spend limits は画面 |
| (14) Bing Webmaster Tools | Bing Webmaster Tools | × | 11-12 の申告値（データは 11-08 まで）: Search Performance 3M クリック 167・表示 4.6K・CTR 3.62%。AI Performance 3M 引用 722・引用ページ 31（301 済みの旧 URL `saikyo/2025.html` 87・`saikyo/2026.html` 60 など）。Recommendations High 1（IndexNow の案内）・Moderate 55（短い description 54 ページ、被リンク）・Low 1（alt 無し 1 ページ）、h1 無しの指摘は消えていた | なし（画面） |

#### (5) の結果（候補を挙げて止まる。判断は平野さん）

- Open の issue は 212件（2026-12-01、GitHub の API。PR を除く）。うち「状況: 保留」46件
- 90日以上コメントも更新も無いもの: **0件**（最も古い更新は #105 の 2026-09-11。60日以上は 37件で、2027-01 の回にはこの 37件がすべて 90日を超える）
- 保留の待ちの条件が満たされたもの（保留の 46件の本文で、保留・再判断・完了後・待つ・後に などを含む行が挙げる issue がすべて Closed）: 機械的には #529・#465 の2件が当たったが、どちらも待ちの条件ではない（#529 は「#184 の意図どおり」の参照、#465 は11月と同じ見送りの理由）。**候補は0件**
- 前提で名指しされたもの:

| issue | 題 | 状態・最後の更新 | 候補か・理由 |
|---|---|---|---|
| #239 | 生成ページにデータの最終更新日と件数を表示する | Open・2026-11-30（ラベル: 分野: UI/UX・対象: 全ページ） | **候補にしない**。11-30 に PRP のチャットが「データの種類ごとの時点の出し方」の論点を足した（pro/ の公開の後でよい、担当の見立て PRP）。生きている課題で、閉じる理由が無い |
| #21 | Astroへの移行を検討する | Open・2026-11-01（状況: 保留、#296 の子） | 候補にしない（平野さんは「まだ決めない」〈11-01〉。11-01 に #95・#164 を統合した後、動きなし） |
| #159 | ?name= 付きURLから選手個別ページへの301マッピングを設計する | Open・2026-11-01（状況: 保留。#296 の子ではない） | **候補**: 保留のラベルが今の扱いと合っていない見込み。11-01 に設計（別の Worker `mj-pros-redirect`）が書かれ、#641（pro/ の公開）で行う扱い。#641 は Open（状況: 待ち。11-30 に画面の変更を再マージ、pro/ は noindex のまま）なので、閉じる時機ではない。ラベルを「保留」のままにするか |
| #13 | 構造化データ(JSON-LD)を追加する | Open・2026-10-29（状況: 保留、#296 の子） | #641 の公開の後に見直す（今は判断できない） |
| #24 | 五十音の行タブで絞り込めるようにする | Open・2026-09-13（状況: 保留、#296 の子） | 同上（対象は jpml_pros。pro/ が jpml_pros の後継になれば題の対象が変わる） |
| #82 | SNSシェア・URLコピーボタンを設置する | Open・2026-09-19（状況: 保留、#296 の子） | 同上 |
| #238 | 表の行全体を選手個別ページへのリンクにする | Open・2026-10-03（状況: 保留、#296 の子） | 同上 |
| #405 | 名簿の属性（段位・性別）を pro/ の一覧・個別ページに載せる | Open・2026-11-01（状況: 保留、#296 の子） | 同上。本文が pro/ を名指ししており、#641 の公開と同時か後に「新サイト送りをやめる」候補になりうる |
| #23 | スクロール中に検索ボックスを開くと背後にデータ行が見える | Open・2026-10-08（状況: 保留。#296 の子ではない） | 同上（jpml_pros の不具合。pro/ に置き換わった後に残るか） |
| #22 | X・note・YouTube列をかな順でソートできるようにする | Open・2026-10-03（状況: 保留。#296 の子ではない） | 同上 |
| #139 | check_image_links.py の対象を jpml_pros.html 以外の生成済みページへ広げるか決める | Open・2026-09-30（保留なし） | 同上 |
| #416 | jpml_pros の列見出しの略語に凡例を足す | Open・2026-09-30（保留なし） | 同上 |

- pro/ に関わる 10件（#159・#13・#24・#82・#238・#405・#23・#22・#139・#416）は、**#641 がまだ Open で pro/ が noindex のまま**（11-30 の PRP-33 で画面の変更だけ再マージ。AI 検索は外した）のため、公開の後どうなったかはまだ見られない。2027-01 の回で見直すか、#641 の公開の指示で扱うか

#### (6) の結果（#357 の11月の通知）

- 11月の通知は5回: 11-01（25件。削除 208件）・11-08（44件。削除 108件）・11-15（89件。削除 178件）・11-22（18件。削除 100件）・11-29（20件。削除 49件）。時刻はどれも 18:00 UTC ごろ（月曜 03:00 JST ごろ）
- 片付けのコメント: 11-15 の 89件は 11-16 に ACF-51・52・53 が片付けた（消した 83＋5件）。**11-01・11-08・11-22・11-29 の通知には片付けのコメントが無い**（11-01・11-08 の分は 11-15 の 89件に重なって 11-16 に片付いた見込み。重なりは数えていない）
- 11-22 の 18件のうち 6件（LVP-18・AIC-39〜43）は今は無い。残り 12件は 11-29 の通知にも出た
- 11-29 の 20件は今も全部ある。ただし今日（12-01、作業ブランチの上）の `scripts/cleanup_logs.py --dry-run` では、**削除対象 35件**（11-29 の 20件のうち 16件〈NWS-01〜06・WBK-01・02・04〜09・LVP-30・31。続き先が完了・削除済みになった〉を含む）、**通知対象 4件**（pending 3件: CHAT-1116-LVP-27・CHAT-1117-AIC-53・CHAT-1123-AIC-54、待っているだけ 1件: CHAT-1123-LVP-35）。CHAT-1115-NWS-07・CHAT-1116-LVP-21・CHAT-1116-LVP-22 は 11-30 に完了へ直された（7日以内のため今は対象外）
- 決定の置き換え: docs/decisions/operations.md「2026-11-16（CHAT-1116-ACF-51）」の「scripts/・workers/・.github/ のコメントが Chat-Ref を書いているログも消してよい。HOU に限らない（… CHAT-1101-MCK-34 の「… HOU-48・HOU-60〜62 は残す」を置き換える）」を確かめた（前提のとおり）
- 手で片付けが要りそうなのは、次の週次（12-07 03:00 JST ごろ）の後も残る見込みの pending 3件だけ（LVP-27 は 11-16 から判断待ち）

#### (9) の結果（Code が読めた分）

- Search for Agents の (b): Cloudflare の公式2ページ（https://developers.cloudflare.com/ai-search/platform/limits-pricing/ と https://developers.cloudflare.com/ai-search/how-to/search-for-agents/ 、12-01 に取得、200）を spend・cap・disable・remove・delete・turn off・opt out の語で探した。**使用量の上限（spend cap）と、Search for Agents のやめ方（インスタンス・メタタグ・課金）の記述は見つからなかった**（remove・delete は R2・保存の話だけ）。語で探しただけで、ほかのページ（設定の一覧など）は読んでいない。(a)（Agent の区分の要求）は画面
- 監査ログ（`accounts/{id}/logs/audit`）: Code はトークンが無く読めない → 下の手順の 3

#### (13) の結果（ビルド1回の所要時間の上限の目安）

- 11月と同じ測り方（コミットの時刻から check-run「Workers Builds: mj」の完了まで。check-run の started_at と completed_at は同じ時刻で所要時間が出ないため）で、cloudflare の first-parent の 2026-11-28〜12-01 の本番ビルド 18回: **最短 37秒・中央値 57秒・最長 101秒、失敗 0**（11月〈10-29〜31 の 25回〉: 最短 31秒・中央値 59秒・最長 109秒）。push の待ちと Builds の待ちを含む上限の目安。**大きな伸びは無い**。Deployments の画面の所要時間は画面で控える

#### ほかに見つかったこと（#304 の項目ではない）

- 毎朝の運行（`run-daily.yml`、run 46490460542、11-30 19:00 UTC）が失敗した。失敗したジョブは `live / update` だけ（ほかは success、`live / regenerate`・`live / yotei` は skipped）。原因は見ていない
- 「公開対象の検査」が 12-01 00:03 UTC に1回失敗し（run 46542008525）、その後の2回は success
- 転送の件数: 月次の運行の `redirects` で `docs/redirect-counts/2026-11.csv` ができた（a414e7191）

### 2. チャット側が平野さんの Chrome で読む手順

URL は画面の場所の目安（Cloudflare は `?to=/:account/...` の形、Search Console はプロパティ `sc-domain:ryoei.pro`）。開けなければ画面の名前でたどる。読むだけで、設定は変えない。Cloudflare の設定はダッシュボードの API を GET で読む（docs/notes/cloudflare.md「Chrome からダッシュボードの API を読む」、docs/notes/chrome-reading.md）。記録は全項目がそろってから「2026-12 実施」のコメントに書く（別の指示）。

1. **(13) Billing の使用量**: https://dash.cloudflare.com/?to=/:account/billing → Workers Paid の使用量（期間は 11 月の請求期間）。見る値: Workers Builds のビルド分 / 6,000 分・Workers のリクエスト・CPU・D1 の読み / 250 億・書き / 5,000 万・金額。11月: ビルド 280 / 6,000 分・リクエスト 6.65k・CPU 32.13k ms・D1 読み 1.2k / 書き 523・$0（10-09〜10-31）。8割を超えた項目があれば #298 にコメント
2. **(13) Subscriptions と Spend limits**: Billing → Subscriptions で Observability が Free のままか（**読むだけ。解約の確認・手続きはしない**。12/2 の【R#298】で OBS のチャットが行う）。Observability の取り込み量（1日 0.5GB の枠に迫る日が無いか。Workers & Pages → Observability か Billing の使用量）。Billing → Spend limits で Workers の行が $20・Block usage のままか（初回の確認。11月の値は無い）
3. **(9) 監査ログ**（12月の追加）: ダッシュボードの API で `accounts/{id}/logs/audit?since=2026-11-01T00:00:00Z&before=2026-12-02T00:00:00Z`（`since`・`before` が必須）。**2026-11-02 の変更（ログインメール・連絡先・Minimum TLS 1.2）が出ているか**を見て、平野さんの申告値を検証済みにする。あわせて 11 月の設定の変更（Spend limits の設定〈11-19・20〉、Zero Trust の有効化〈11 月、ryoei.net〉など）を一覧にし、docs/notes/cloudflare.md の記録と照らす
4. **(13) ビルド1回の所要時間**: https://dash.cloudflare.com/?to=/:account/workers/services/view/mj/production/deployments （Workers & Pages → mj → Deployments／Builds）。直近の本番のビルド3〜5回の所要時間を控える（11月の基準: 25〜38秒、1回だけ 1分33秒、約30秒。Code の上限の目安は中央値 57秒で11月の 59秒と同じ）。伸びの目安を決めるかは平野さんに聞く（チャット側）
5. **(9) 設定の照合**: 上の表の11月の値（Speed・AI bot policies・Rate limiting 2本・カスタムルール1本・Domain Registration・Workers Builds の除外）を API で読み直して docs/notes/cloudflare.md と照らす。加えて:
   - Security → Insights の一覧（全ゾーン。初回の確認）
   - AI Crawl Control（直近7日の全・許可・失敗、AI からの紹介。11月: 合計 7k・許可 6k・失敗 1k、2xx 5.49k・4xx 1.35k・3xx 479、AI からの紹介 387〈Google 334・Microsoft 50〉）。Search for Agents の (a): Agent の区分の要求が目に見えて増えていないか（(b) は上の「(9) の結果」で Code が見た）
   - Zero Trust → Access controls → Applications（https://one.dash.cloudflare.com/ ）: ryoei.pro・`*.workers.dev` を対象にしたアプリケーションが無いか（初回の確認）
6. **(3) Cloudflare のデバイス**: Analytics → Traffic（HTTP Traffic）の Source device type（直近30日、リクエスト）。11月: desktop 57.6% / mobile 41.8% / tablet 0.7%
7. **(2) Core Web Vitals**: Web Analytics → ryoei.pro → Core Web Vitals（直近30日 = 11-01〜11-30 ごろ。計測は 11-01 13:40 JST に戻ったので、30日の範囲はほぼ欠けの後になる）。LCP・INP・CLS の良好の割合と LCP の p50・p75・p90。**11月の値は 10-21 より前が中心のため、比べられるかを書く**（期間をずらして欠けの前後を分けられるかも）
8. **(1) Web Analytics のリファラ**: 同じ画面の Referers（直近30日）で chatgpt.com・perplexity.ai・gemini.google.com・claude.ai・copilot.microsoft.com。**11月は計測停止で読めず、10月は5つとも 0**。11-01 以降で読めるか・前月と比べられるかを書く
9. **(11) Synthetic monitoring**: Speed → Synthetic monitoring → Browser tests の5本の最新のスコア（11月: / 99・jpml_pros 99・houou_results 100・live/ 99・title/ 99）
10. **(1) 生成 AI 機能**: https://search.google.com/search-console/performance/search-analytics?resource_id=sc-domain%3Aryoei.pro → 検索の外観などの「生成 AI」。28日と3か月の表示回数・ページ数、ページ別の表示回数（11月: 28日 247・83ページ、3か月 295）
11. **(7) ページ**: https://search.google.com/search-console/index?resource_id=sc-domain%3Aryoei.pro 。登録済み・未登録の理由別の件数（11月の値は上の表）
12. **(8)・(10) クロールの統計情報とホストの状態**: https://search.google.com/search-console/settings/crawl-stats?resource_id=sc-domain%3Aryoei.pro 。リクエスト数・平均応答・レスポンス別（403 の行が無いか。11月: 2,690・104ms・200 90%・404 5%・301 4%）、ホストの状態（ryoei.pro・www）
13. **(10) 手動による対策・セキュリティの問題**: https://search.google.com/search-console/manual-actions?resource_id=sc-domain%3Aryoei.pro と https://search.google.com/search-console/security-issues?resource_id=sc-domain%3Aryoei.pro
14. **(12) 分析情報**: Search Console → 分析情報（既定の比較）。クリック・表示と伸び率、伸びたページ・クエリを1〜3件（11月: クリック 375〈+287%〉・表示 1.17万〈+413%〉。Code の参考値は上の表）
15. **(14) Bing Webmaster Tools**: https://www.bing.com/webmasters/ （サイト ryoei.pro）
    - Search Performance（3M）: クリック・表示・CTR、表示の多いページ上位10、表示が多いのにクリック0のクエリ・ページ（11-12: クリック 167・表示 4.6K・CTR 3.62%）
    - AI Performance（3M）: 引用数、grounding query の上位、引用されたページの上位。301 済みの旧 URL（`saikyo/<年度>.html`・`jpml_pros.html?name=` など）がまだ残っているか（11-12: 引用 722・引用ページ 31、`saikyo/2025.html` 87・`saikyo/2026.html` 60）
    - Recommendations: 重大度ごとの件数と種類（11-12: High 1・Moderate 55・Low 1）。前月から増えた種類だけ #486 へ
16. **(5) の判断**（平野さん）: 上の「(5) の結果」を見て、#159 のラベル・pro/ の 10件の見直しの時機を決め、#304 にコメントで残す
17. **(6)**（平野さん）: pending 3件（LVP-27・AIC-53・AIC-54）を今月片付けるか（12-07 の週次の後に残るかを見てからでもよい）
18. **#653**（チャット側が平野さんに聞く）: Web Analytics の計測の停止を週次で検知するものを作るか・閾値（12-01 に Open を確かめた）

### 3. 決定の記録

- docs/decisions/operations.md に「2026-12-01（CHAT-1201-MCK-43）」を足した（指示文の「決定」節の3つ）

## 報告

- 状態: 判断待ち / 続き: CHAT-1201-MCK-44
- ブランチ: work/1201-mck
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1201-MCK-43.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1201-mck
- 確認用URL: なし
- マージ: 済（898dee712。cloudflare へ fast-forward。直前に origin/cloudflare〈3f9ebd3e6、live_channel_raw の取り込み〉をマージして衝突なし）
- issue: #304（着手中のコメントのみ。本文・状態・ラベルは変えていない）。参照: #357・#641・#653・#159・#239・#21
- 判断が必要なこと:
  - 11月と比べて大きく変わった値: Search Console（API、28日分）の表示回数 11,653 → 54,933（約4.7倍）、クリック 375 → 1,851（約4.9倍）、ページの行数 599 → 2,179。伸びの中心は `/houou/ranking/total/`（クリック 27 → 168）と選手個別ページ（houou・wrcr・ouka・saikyo の `players/?name=…`）、`/title/houou/`
  - (5) #159 のラベル「状況: 保留」: 設計は 11-01 に済み、#641（pro/ の公開）で行う扱い。保留のままにするか
  - (5) pro/ に関わる 10件（#159・#13・#24・#82・#238・#405・#23・#22・#139・#416）: #641 が Open・pro/ は noindex のままで、公開の後の姿をまだ見られない。2027-01 の回で見直すか、#641 の公開の指示で扱うか。ほかの候補（保留の待ちの解消・90日以上更新なし）は0件。#239・#21 は候補にしない（理由は経過の「(5) の結果」）
  - (6) #357: 11-22・11-29 の通知に片付けのコメントが無い。今日の dry-run では 11-29 の 20件のうち 16件が次の週次で消える見込みで、残る pending は 3件（LVP-27・AIC-53・AIC-54）。今月手で片付けるか
- 未確認の項目:
  - 経過の「2. チャット側が平野さんの Chrome で読む手順」の 1〜15（画面の項目すべて。(9) の監査ログによる 11-02 の変更の検証、(13) のビルド1回の所要時間・Subscriptions・Spend limits、Web Analytics の 11-01 以降の値と前月との比べ方を含む）
  - #653（計測の停止の週次の検知）を作るか・閾値と、(13) のビルドの伸びの目安を決めるか（チャット側が平野さんに聞く）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj fb1b4602）: https://github.com/retroeater/mj-logs/tree/main/guide/fb1b4602

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/fb1b4602/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/fb1b4602/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/fb1b4602/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/fb1b4602/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/fb1b4602/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/fb1b4602/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/8ee10b05.md
