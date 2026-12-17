# Cloudflare（Workers Builds・配信基盤）の決定

## 2026-10-04（CHAT-1004-WBD-01）

- docs だけのコミットで Workers Builds が起動している疑い（cloudflare d8f0c08）の実態を調べ、起票する（#171）

## 2026-10-04（CHAT-1004-WBD-02）

- マージコミットを含む push で配信物が変わらないのにビルドが走る件を issue に起票する（未実施: 2026-09-28 の「減らす運用は採らない」〈#363〉と重なるため止めた） → 置き換え: 2026-10-04（CHAT-1004-WBD-02、平野さんの回答）
- 起票しない。2026-09-28（CW-18、減らす運用は採らない）と 2026-09-29（CX-15、ビルド回数は今のままでよい）の決定のままとする。#363・#171 へのコメントも足さない（上の「起票する」を置き換える）

## 2026-10-12（CHAT-1012-BOT-01）

- Cloudflare のボット急増のメール（2026-10-11 着）を受けても、設定は変えない（Super Bot Fight Mode は #91 の却下のまま）
- Security Overview の提案（Security action items）3件はすべて見送る
  - Super Bot Fight Mode の標準設定（Moderate）: 見送り。#91 に再確認として記録する（クローズのまま）
  - AI Labyrinth（Low）: 見送り。#447 に却下として記録してクローズする
  - security.txt（Low）: 見送り。`docs/notes/cloudflare.md` の見送った技術に書く（issue は作らない） → 置き換え: 2026-12-09（CHAT-1209-SRV-03、docs/decisions/site-review.md）

## 2026-10-12（CHAT-1012-BOT-03）

- AI クローラーへの 403（AI Crawl Control、直近7日 1.42k）は、原因の調査を起票する（#554）。設定は変えない（BOT-02 で出た決定）
- 月次チェック（#304）の取得の自動化を起票する（#555）。Cloudflare は、読み取り専用で、デプロイできない、`CLOUDFLARE_API_TOKEN` とは別名のトークンで API から取ってよい。Search Console は、API で取れるもの（#458）は API で、取れない部分（「ページ」の件数・クロールの統計情報など）は Claude in Chrome で読む（BOT-02 で出た決定）

## 2026-10-12（CHAT-1012-BOT-04）

- サイトの Worker `mj` の非本番ブランチのビルド（Deploy non-production branches）の除外にも `workers/**` を足すのが本来の形とする（本番と同じ4つ）。設定は平野さんがダッシュボードで変える

## 2026-10-12（CHAT-1012-BOT-05）

- ダッシュボードの Build watch paths の画面は1つ（本番の値を表示）。平野さんが `workers/**` を消して足し直して保存した（申告値）
- 再試験でも `workers/` だけの作業ブランチの push で「Workers Builds: mj」が走ったため、受け入れる: 非本番のトリガーは `workers/` だけの変更でもプレビューがビルドされる。画面から非本番の除外は直せない。害はプレビューのビルドが1回増えることだけ。API などで直すことは今はしない（本来の形は BOT-04 のまま）

## 2026-10-13（CHAT-1013-BLD-02）

- 本番の Workers Builds の失敗を知らせる仕組みを入れる。方式（GitHub Actions の `check_run`・常設 issue へのコメント・Cloudflare のイベント購読）の選定は調査の後（#561）

## 2026-10-13（CHAT-1013-BLD-03）

- 本番ビルドの失敗の通知は方式 A: `check_run` の completed で起動し、該当すればジョブを失敗させて GitHub の失敗通知メールで知らせる。常設 issue は作らない（#561）
- 本番かどうかは「失敗した check-run の `head_sha` が `cloudflare` に入っているか」で近似する。同じコミットのプレビューだけが失敗したときに余計な通知が出るのは受け入れる
- 対象は名前が `Workers Builds:` で始まるもの（`mj`・`mj-scheduler`・`mj-ask`）

## 2026-10-13（CHAT-1013-BLD-04）

- BLD-03 の成果物（本番ビルドの失敗の通知）を cloudflare にマージする
- cloudflare での手動実行3回が期待どおりなら `NOTIFY_ENABLED` を `'true'` にして有効化する（期待と違えば有効化しない。#561）

## 2026-10-14（CHAT-1014-BLD-05）

- #561 をクローズする。本物の失敗での通知は、次に起きたときに届くことで確かめる（待たずに閉じる）

## 2026-10-14（CHAT-1014-RDR-01・CHAT-1014-RDR-02）

- 転送の棚卸しの周期を決め、一定期間流入の無い転送を削除する運用を始める（常設 issue #568、一覧は `docs/notes/redirects.md`）
- 流入は、GitHub Actions が月1回 Cloudflare の API を呼んで転送元ごとの転送の件数を記録し、issue にコメントする形で測る（案A。実装は次の指示）
- 棚卸しは四半期ごと（1・4・7・10月）に行う
- 削除の基準は「直近90日で、ボット以外の転送が0件、かつ Search Console の着地も0件」。#485 の基準もこれにそろえる（#485 本文の案「廃止後2か月続けて表示が一桁」は採らない）
- 一覧はリポジトリの `docs/notes/redirects.md` に置き、テストで `_redirects` と照らし合わせる
- #434（saikyo_results.html の 301 を消すか、#350 第3段）は常設の棚卸し issue に統合してクローズする。`/saikyo_results.html` にも「90日で0件」を当てる（2026-09-21 の「当面着手しない・期限を切らない」〈CHAT-0921-MT-13、決定の記録の導入前〉を置き換える。RDR-01 の判断待ちへの回答）

## 2026-10-14（CHAT-1014-RDR-03）

- `/resource_calendar.html`・`/resource_books.html` は「別名」として棚卸しの対象外のままにする（RDR-02 の判断待ちへの回答） → 置き換え: 2026-11-27（CHAT-1127-BKS-01、`/resource_books.html`）・2026-12-09（CHAT-1209-LVP-101、`/resource_calendar.html`）
- Cloudflare のトークンは読み取りだけ（Analytics Read、ゾーン ryoei.pro だけ）にし、GitHub の Secret 名は `CF_ANALYTICS_TOKEN` にする。`CLOUDFLARE_API_TOKEN` とは別の名前・別の権限なので、CLAUDE.md「禁止事項」に触れないものとして扱う
- 月次の集計（`fetch-redirect-counts.yml`）のマージは条件付きで承認する。API が通ることと `_redirects` の 301 が集計に出ることの両方を確かめたら有効にし、どちらかが駄目なら止まって報告する（両方を確かめて有効にした、#568）

## 2026-10-15（CHAT-1015-RDR-04）

- RDR 系列の振り返りの提案2と3を行う。提案1（外部サービスの画面を頼むときの規則の追加）は行わない
- #485 の「転送の件数を数える仕組みは次の指示で作る」の記述は古いので直す（仕組みは RDR-03 で作り、2026-10-14 に有効化済み）
- 2026-09 の集計で `/jpml_titles.html` に 504 が多かった件は今は調べない。2026-10 分の集計にも 504 が残っていれば調べる（条件は #568 に書いた）

## 2026-10-16（CHAT-1016-SKR-09）

- 本番のビルドが順番待ちの間に `cloudflare` へ新しい push が来ると古い本番のビルドは飛ばされ最新だけが走ること、同じコミットにプレビューの check-run も付き、本番かどうかは完了後の `output.summary` のプレビューの URL の有無で見分けること（実行中は見分けられない）を、`docs/notes/cloudflare.md`「ビルド成否と本番の確認範囲（check-runs）」に足す（CHAT-1016-SKR-08 の判断待ちへの回答）
- 作業中の回答: なし

## 2026-10-21（CHAT-1021-BIL-03）

- Cloudflare のアカウントを Workers Paid（月 $5）に切り替えた（平野さんの手作業。Workers Builds の枠が Free の月3,000分に近づいたため、#363）
- ビルドを減らす案（`mj-ask`・`mj-scheduler` のプレビューのビルドを止める、watch paths を直す）は今は採らない。Workers Paid の枠（月6,000分）に迫ったら検討する
- 作業中の回答: なし

## 2026-10-21（CHAT-1021-WKP-01）

- Free の値のまま残っている記述・コメントを Paid の値に直す
- `mj-scheduler` のログ（Workers Logs）を構造化（1 行 1 JSON、`event` の鍵で種類を分ける）にする
- 月次チェック（#304）に「Cloudflare の Billing で Workers の使用量（Builds のビルド分・Workers Logs の件数など、超過課金になりうる項目）を見る」を足す
- Paid で使えるようになる製品（Logpush・Tail Workers・Queues・Durable Objects・Smart Placement・KV・Cron Triggers の増設）は採らない。製品を増やさず、上限が外れた分を使うだけにする
- 週次・月次の定期実行を Worker の起動の表へ移す作業（段④）は、この指示の後に別の指示（CHAT-1021-WKP-02）で行う
- 作業中の回答: なし

## 2026-10-21（CHAT-1021-WKP-03）

- `scripts/check_asset_limits.py` の `MAX_FILES`（20,000。Workers Free の上限）を Paid の上限 100,000 に直す。コメントの「プランは Free」も直す（WKP-01 の判断待ちへの回答）
- Workers Observability の新しい料金（月 2,000 万件まで含む・超過 $0.60/100 万件）への同意（ダッシュボードの「Agree」）は行わず「Review later」のままにする。同意しないと超過時は課金されずサンプリングになる（頭打ち）。今の量（月 5 万件程度）では差が出ない。2026-12-01 の切り替えで扱いが変わるかは 11/25 にダッシュボードで見る → 置き換え: 2026-11-02（CHAT-1102-OBS-01）
- 作業中の回答: なし

## 2026-10-21（CHAT-1021-BIL-06）

- CHAT-1021-BIL-05 の次の手は案 (a)（何もしない）と案 (c)（docs/notes/cloudflare.md に1行足す）。非本番のトリガーの `docs/**` の除外は効いていて、減らせる無駄が小さいため
- 案 (b)（`mj-ask`・`mj-scheduler` のプレビューを止める、cloudflare の取り込みを要るときだけにする など）は、2026-11-20 の使用量の確認（#298）で Workers Builds が月 6,000 分に迫っていたら検討する
- 作業中の回答: なし

## 2026-10-23（CHAT-1023-BIL-10）

- Cloudflare の Workers Paid（月 $5）を続ける。Free には戻さない（比較と理由は `docs/notes/cloudflare.md`「ビルド時間の見積もり」）
- 見直しの目安: 並行するセッションが減ってビルドの順番待ちが気にならず、かつビルド時間が月 1,000 分を下回る月が続き、新サイト（#296）でファイルが増える前なら、Free に戻すことを検討する（チャット側の案を平野さんが読んだうえで決めた）
- 作業中の回答: なし

## 2026-10-27（CHAT-1027-NTF-01）

- 本番ビルド失敗の通知（`check-build-failure.yml`）の誤報（プレビューの失敗）を止める。読み取り専用のトークン（Secret `CF_BUILDS_TOKEN`、Workers CI Read）で、失敗した check-run の Build ID を Cloudflare のビルドの API に問い合わせ、本番のトリガーの失敗のときだけ通知する（#634）
- 問い合わせができないとき（トークンが無い・Cloudflare が答えない・答えの形が想定と違う）は、今までどおり通知する（安全側）
- マージは止まる条件の確かめが全部通ったときだけ承認
- 作業中の回答: なし

## 2026-11-01（CHAT-1101-RDR-05）

- 転送の件数の集計（`fetch_redirect_counts.py`、#568）で、ボットとみなす UA に、よく使われる道具の UA と自分たちの目印の UA `mj-internal` を足す
- `httpRequestsAdaptiveGroups` の `count` が抜き取りを補正した推定値かを公式の資料で確かめ、#568 のコメントに注記する（注記だけで済ませず、意味を確かめる）
- 月初の数時間の欠け（保持期間31日）は受け入れる。集計の時刻は変えない
- 文書と表の変更（入れた日の直し・判定できる日の列・目印の UA の規則）は次の指示 CHAT-1101-RDR-06 で行う。Search Console の着地の列の自動化は今は行わず、2027-01 の棚卸しはチャット側が page.csv を見る
- 作業中の回答: なし

## 2026-11-01（CHAT-1101-RDR-07）

- RDR-05 の作業ブランチの変更は、429 の件と切り離してマージする
- 道具の UA の候補（Wget・python-httpx・aiohttp・okhttp・Java/・libwww-perl・Scrapy）を `BOT_UA_PATTERNS` に足す。空の UA も「ボット以外」に数えない
- 旧 URL への 429 の出どころは今は調べない（削除の基準と #568 の表は 301 だけを数え、429 は Rate limiting が止めているため）
- `count` は推定値という RDR-05 の判断はそのまま採る
- 作業中の回答: なし

## 2026-11-01（CHAT-1101-RDR-06）

- 転送の削除の基準（直近90日でボット以外の転送0件かつ Search Console の着地0件、2026-10-14）に「入れてから90日経っていない行は判定せず、次の棚卸しへ回す」を足す
- #568 の月次のコメントの表に「判定できる日」（入れた日＋90日）の列を足す
- 本番へまとめて要求を送るとき（ページの一括取得・HEAD の確かめなど）は、UA に `mj-internal` を含める
- Search Console の着地の列の自動化は今は行わない（2027-01 はチャット側が page.csv を見る）
- 作業中の回答: なし

## 2026-11-01（CHAT-1101-RDR-08）

- `scripts/check_image_links.py` の `USER_AGENT` に `mj-internal` を足す
- 本番へ要求を送る共通の HTTP の部品は、今は作らない（本番をまとめて巡回する仕組みを新しく作るときに作る）
- 作業中の回答: なし

## 2026-11-02（CHAT-1102-OBS-01）

- Cloudflare Observability の契約だけを解約して Free プランにする。Workers Paid（月 $5）は続ける（2026-10-23 の CHAT-1023-BIL-10 は変えない）（2026-10-21 の CHAT-1021-WKP-03 の「新しい料金に同意せず Review later のままにする」を置き換える） → 置き換え: 2026-12-02（CHAT-1102-OBS-02）
- 理由: ログは月 5 万件・推定 月 50MB 程度で Free の1日 0.5GB に収まり、保存7日も今と同じ。有料のままだとログが急に増えたとき止まらずに課金される（Budget Alert は通知だけ）。Free は取り込みが止まるだけ。解約は Subscriptions に Observability の行が現れてから平野さんが手作業で行う（#298） → 置き換え: 2026-12-02（CHAT-1102-OBS-02）
- 作業中の回答: なし

## 2026-11-02（CHAT-1102-DNR-01）

- Cloudflare のアカウント・連絡先の記録の追記先は retroeater/mj の docs/notes/cloudflare.md（#648）
- 連絡用のアドレスは ryoei.net 以外にそろえる（Cloudflare のログインメール、ryoei.pro の Contact の4種、Registrations の Default contact）
- ryoei.net・selflessness.net の設定は claude.ai のプロジェクト「セルフレスネス合同会社の経営」の文書「ドメイン・Cloudflare設定台帳」が正。ryoei.pro 側の文書には線引きだけを書く
- MTA-STS・TLS-RPT は保留（#652）
- 作業中の回答: #648 がクローズ済みでも、承知のうえで進める（コメントを残し、本文・状態・ラベルは変えない）

## 2026-11-02（CHAT-1102-CFS-01）

- Minimum TLS Version は TLS 1.2（既定の 1.0 から変更。1.3 にはしない）
- 通知に HTTP DDoS Attack Alert を足す（宛先は Universal SSL Alert と同じ）
- Certificate Transparency Monitoring を有効にする。宛先はログインメール（ryoei.net 以外）にそろえる
- 2段階認証に2つ目の方法（セキュリティキー。Windows Hello）を足す。バックアップコードは残す
- CAA レコードは足さない（足すなら Cloudflare が使う CA を許す必要があり、誤ると証明書の更新が止まる）
- 2人目の Super Administrator は今は足さない（判断材料として記録だけ）
- #304 の月次 (9)（設定と記録の照合）に Security Insights を見ることを足す（#304 への追記は MCK 系列のチャットが別に指示する）
- 作業中の回答: なし

## 2026-11-02（CHAT-1102-MCK-41）

- #304 の (9) に、Security Insights（Security → Insights）を全ゾーンについて見る行を足す（CFS のチャットでの決定を MCK で受けた）
- 見送った提案（security.txt・Super Bot Fight Mode）の判断は変えない → 置き換え（security.txt の分）: 2026-12-09（CHAT-1209-SRV-03、docs/decisions/site-review.md）
- 作業中の回答: なし

## 2026-11-02（CHAT-1102-CFS-02）

- 決定の変更は無い（CHAT-1102-CFS-01 の決定のまま。CT Monitoring の宛先の差し替えとセキュリティキーの追加は実施済み）
- 作業中の回答: なし

## 2026-11-12（CHAT-1112-RDR-09）

- 転送の削除の基準に3つ目の条件「Bing Webmaster Tools の AI Performance の Pages で、直近の引用が0件」を足す（「参考として見るだけ」の案は採らない。棚卸しで迷わないため）（#568。2026-10-14 の基準に足す）
- Bing の検索のクリックは Cloudflare の転送の件数（ボット以外）に出るので、Bing の Search Performance は基準に足さない
- Bing の値は API で取らず、棚卸しのとき（四半期に1回）に画面で見る
- 作業中の回答: なし

## 2026-11-12（CHAT-1112-RDR-10）

- #568 の月次のコメント（`scripts/fetch_redirect_counts.py`）の「削除の基準:」の行は、基準の中身を書かず、`docs/notes/redirects.md`「棚卸しの手順」への参照だけにする（基準の正を1か所にし、次に基準を変えても食い違わないため。「3条件に直す」案は採らない）
- 作業中の回答: なし

## 2026-11-15（CHAT-1115-DMR-01）

- #650 のやること2を前倒しで 2026-11-15 に行う。両ドメイン（ryoei.net・selflessness.net）の `_dmarc` を `p=quarantine` にする（rua は残す）。平野さんが Cloudflare で変更した
- fail の送信元に外部のメーリングリスト経由の投稿（1件のリスト）が含まれるが、平野さんはそのリストへ投稿しないので、影響を承知のうえで進める
- selflessness.net はメールに使っていない
- 記録は #650 のコメントと「ドメイン・Cloudflare設定台帳」の両方に残す（台帳は平野さんがあちらのチャットに頼む）
- ryoei.net・selflessness.net の設定は台帳が正で、docs/notes/cloudflare.md には書かない（2026-11-02 の決定のまま）
- 作業中の回答: なし

## 2026-11-15（CHAT-1115-DMR-02）

- #650 の本文の末尾の署名（GitHub MCP での更新で消えた）は、消えたままでよい（足さない）
- 作業中の回答: なし

## 2026-11-19（CHAT-1119-CFX-01）

- User API Token `mj-builds-read`（権限 Account.Workers Builds Configuration）は削除しない。`check-build-failure.yml` の Secret `CF_BUILDS_TOKEN` の元のトークンとみられ、消すと本番かプレビューかを確かめられず、プレビューの失敗でも通知が来る（#634 の前の誤報に戻る）
- Billing → Subscriptions → Available の7製品（Workers for Platforms・Calls・Images & Stream・Zero Trust Free・Tunnels for Platforms・Zaraz・Log Explorer）は、今はどれも有効にしない（理由は docs/notes/cloudflare.md「Billing の Available の製品（2026-11-19）」）（→ 置き換え: 2026-11-28（CHAT-1128-CFX-05）。Zero Trust Free の分）
- Workers の Spend limits（Billing → Spend limits、Beta）で Block usage を有効にし、上限は $20 にする。Alert thresholds は足さない（通知は既存の Budget alert〈$5〉に任せる）。Durable Objects の行は触らない（使っていない）。平野さんが 2026-11-19 に保存済み（申告値）
- 作業中の回答: なし

## 2026-11-20（CHAT-1120-CFX-03）

- Workers の Spend limits の Block usage（$20）は有効のまま続ける。上限に達すると `mj-scheduler` が止まり、GitHub の予約実行の起動（`workers/scheduler/schedule.json` の全行。毎朝の run-daily・/live の取り込みなど）が止まってサイトの毎日の更新が止まることを聞いたうえでの判断（2026-11-19 の問いでは、チャット側が「`mj-scheduler` の同期が止まる」とだけ書いていた）。止まる範囲と再開の手順は docs/notes/cloudflare.md「Workers の Spend limits」
- 作業中の回答: なし

## 2026-11-27（CHAT-1127-BKS-01）

- 「書籍」のリニューアルに着手する。booklog は今後使用しない
- メニューから、リソース「書籍」の外部リンク（booklog）を廃止する
- `/resource_books.html` → booklog の 301 は今は消さず、「別名」から「棚卸しの対象」へ移し、四半期の棚卸しの削除の基準（直近90日で流入0）で消す。2026-10-14（CHAT-1014-RDR-03）の「別名として棚卸しの対象外のままにする」を `/resource_books.html` についてだけ置き換える（`/resource_calendar.html` は変えない）
- マージは、指示文の止まる条件に当たらなければプレビューの確認なしで行ってよい
- 作業中の回答: なし
- 実装は止まる条件に当たって未着手。続きの CHAT-1127-BKS-02 で行った

## 2026-11-27（CHAT-1127-BKS-02）

- 「書籍」のリニューアルは新しい issue（#692）を起票して扱う（#97 は再オープンしない）。メニューの変更はその issue の最初の作業とする
- docs/notes/static-generation.md（「navbar.js と検索欄」の navbar.js の href の本数の記述）を、マージしてよい差分の範囲に加える。止まる条件を満たせばプレビューの確認なしでマージしてよい
- 作業中の回答: なし

## 2026-11-28（CHAT-1128-CFX-05）

- Zero Trust（Billing → Subscriptions の「Teams Free Base」）は、平野さんが意図して有効にした。使うのは ryoei.net だけ（2026-11-19 の CHAT-1119-CFX-01 の「Available の7製品は、今はどれも有効にしない」のうち Zero Trust Free の分を置き換える。ほかの6製品はそのまま）
- 月次チェック（#304）に、Access のアプリケーションが ryoei.pro・`*.workers.dev` を対象にしていないかを見る行を足す
- 作業中の回答: なし

## 2026-11-29（CHAT-1129-ETG-01）

- #156 は担当の系列が無いので、新しいチャット（ETG）で扱い、カレンダーの予定（11/30）から前倒しして進める
- 作業中の回答: なし

## 2026-11-29（CHAT-1129-DMR-03）

- #650 のやること3を前倒しで 2026-11-29 に行う。両ドメイン（ryoei.net・selflessness.net）の `_dmarc` を `p=reject` にした（rua は残す）。平野さんが Cloudflare で変更した
- #650 をクローズする
- GWS の一覧で selflessness.jp（#650 の対象外）が「対応が必要」と出ている件は、今は扱わない（issue も起こさない）
- 作業中の回答: なし

## 2026-11-29（CHAT-1129-ETG-02）

- #156 は CHAT-1129-ETG-01 の結果で閉じる。デプロイの直後の計測（03:50 JST ごろに測る案・再生成を手動で実行して測る案）は行わない
- 閉じるときも、「デプロイの直後は測っていない」ことは事実として記録に残す
- この指示（文書だけの変更）は、完了報告のうえ cloudflare へマージしてよい
- 作業中の回答: なし

## 2026-12-01（CHAT-1201-MCK-46）

- Cloudflare の請求先メール（Billing → Subscriptions の「Billing email」）も ryoei.net 以外にそろえる（2026-11-02 の「連絡用のアドレスは ryoei.net 以外にそろえる」の列挙に足す、#648）。平野さんが 2026-12-01 に変更した
- 作業中の回答: なし

## 2026-12-02（CHAT-1102-OBS-02）

- Cloudflare Observability は画面から解約できないため、有料（Paid）の枠のまま使う。Workers Paid は続ける（2026-11-02 の CHAT-1102-OBS-01 の「Observability の契約だけを解約して Free プランにする」を置き換える）
- 理由: 取り込みは 11/9〜12/2 の24日で 0.03 GB で、枠の 50 GB の約1,600分の1（申告値）。超過が出るほどログが増えるころには Workers の Spend limits（$20 で Block usage、2026-11-19）にほぼ同時に当たり、Workers が止まってログも増えなくなる見込み（チャット側の概算。Spend limits が Observability の料金を含むかは未確認。#298）
- `workers/scheduler/wrangler.jsonc` の observability のコメント（「Workers Paid で月2,000万件・7日保存」）を今の料金に合わせて直す（設定の値は変えない）
- 作業中の回答: なし

## 2026-12-03（CHAT-1203-BKS-03）

- books/ の HTML に焼き込まれた楽天の書影と楽天へのリンクを、2026-12-22 までに外す。書名などの文字は残す
- 今の生成（`scripts/generate_books_pages.py`）を直して作り直すことはしない（リニューアル #692 で作り直すため）
- `data/rakuten_books.json` は pro/ が使うので消さない・変えない。外すのは books/ の HTML の書影・リンクだけ
- 書籍のシートの著者の列の見出しは「著者等」のままにし、books/ は再開のときに「著者等」に合わせる（置き換わった: 見出しは 2026-12-03 に「登録名」へ変わった。books/ は再開のときに「登録名」に合わせる。事実の更新、CHAT-1208-BKS-06）
- 止まる条件に当たらなければ、プレビューの確認なしでマージしてよい
- 作業中の回答: なし

## 2026-12-03（CHAT-1203-BKS-04）

- work/1101-prp-pub（pro/ の公開）を待たずに、books/ から楽天のデータを外した変更を今マージする。両方が入ったときに古くなる docs/notes/books-freeze.md「楽天の期限」の1行は、後から入る pro/ の公開の側で直す
- 再開手順3が古くなる件と `data/rakuten_books.json` 自体の 2026-12-22 の期限は、pro/ の公開の側（PRP）の扱いとする
- 作業中の回答: なし

## 2026-12-08（CHAT-1208-BKS-05）

- 「mj_書籍」の予定を「書籍」シートから自動で作るようにする。メニューの「カレンダー」を作り替える新しいページに、今の埋め込みの6つと mj_書籍 の7つを載せるため（#692）
- 予定の形・実行の頻度・置き場所・再開の時機はまだ決まっていない（調べ〈CHAT-1208-BKS-05〉の後に平野さんに聞く）
- 作業中の回答: なし

## 2026-12-08（CHAT-1208-BKS-06）

- 「mj_書籍」カレンダーの同期を戻し、毎日動かす（run-daily のジョブ。削除済みの同期を戻すことを含めて承認）
- 予定の説明欄のリンク先は楽天ブックスの商品ページ（pro/ の選手のページの書籍の面からリンクしている先と同じ）にする
- 「書籍」シートの「表示」が N の行は予定から外す
- 予定の形は凍結前のまま: 発売日の終日の予定（繰り返しなし）、タイトルは書名だけ、説明欄はリンク、表示は「空き時間」、載せるのは発売日が日まで入った本だけ
- 「mj_書籍」は今すぐ一般公開にする（平野さんが画面で行う）
- 止まる条件に当たらなければ、プレビューの確認なしでマージしてよい。マージ後は翌朝の run-daily が初めて予定を書き込む
- 作業中の回答: なし

## 2026-12-09（CHAT-1209-BKS-07）

- books/（書籍の一覧と個別ページ）は廃止する。書籍は pro/ の個別ページと top/ に表示されれば十分なため（包括レビューのチャット〈系列 SRV〉での決定。対応は BKS の系列に任された）
- 廃止の形: books/ のページは消して 404 にする（/pro/ などへの転送は足さない）
- 止まる条件に当たらなければ、プレビューの確認なしでマージしてよい
- mj_書籍のカレンダーの同期は残す（2026-12-08 の決定のまま。run-daily のジョブ books、リンク先は楽天ブックス）
- 作業中の回答: なし（未マージの work/1208-prp-note が同じ箇所を変えていたため、手順1で止めた）

## 2026-12-09（CHAT-1209-BKS-08）

- BKS-07 の判断が必要なこと1つめは (a): work/1208-prp-note のマージを待ってから books/ の廃止をやり直す（CHAT-1209-PRP-133 でマージ済み）
- 順番: BKS の廃止を先にし、PRP の楽天の照会の直し（CHAT-1209-PRP-135）はこの廃止のマージの後に始める
- 廃止しても、楽天の取り直し（書籍と CD）と pro/ の個別ページの書籍・CD・記事の面は今のまま動くこと
- BKS-07 の決定（books/ は廃止、消して 404、条件を満たせばプレビューなしでマージ、mj_書籍の同期は残す）は変えない
- 作業中の回答: なし（mj_書籍の同期の dry-run が更新 1件で止まる条件に当たり、マージせずに判断待ちで止めた）

## 2026-12-09（CHAT-1209-LVP-101）

- docs/notes/redirects.md の `/resource_calendar.html` の行は「別名」から「棚卸しの対象」の節へ移す（「別名」のままにする案は採らない）。`/resource_logs.html` を `/log/` の公開の時に移した前例と同じにする。2026-10-14（CHAT-1014-RDR-03）の「別名として棚卸しの対象外のままにする」を `/resource_calendar.html` について置き換える（#728・#568）
- 作業中の回答: なし

## 2026-12-09（CHAT-1209-BKS-09）

- BKS-08 の判断1: mj_書籍の同期の dry-run の「更新 1件」（2019-12-25「岡田紗佳写真集 secret trip」）は、廃止の前の cloudflare でも同じ結果なので廃止とは無関係とみなし、廃止はマージする。更新の中身は別の指示で調べる
- BKS-07・BKS-08 の決定は変えない
- 作業中の回答: なし

## 2026-12-09（CHAT-1209-BKS-10）

- books/ の廃止の後片付けとして、① docs/notes/static-generation.md の「ページの一覧」の books/ の項目と cloudflare.md の books/ の行を今に合わせる、② generate_saikyo_pages.py・generate_video_wayhome.py の img/ogp.png の古いコメントを直す、③ /img/ogp.png をほかが参照していなければ消す
- 止まる条件に当たらなければ、プレビューの確認なしでマージしてよい
- 作業中の回答: なし（/img/ogp.png を promo_video が使っていることと、未マージの work/1205-top が同じ行を変えていることで、洗い出しの後に止めた）

## 2026-12-09（CHAT-1209-BKS-11）

- /img/ogp.png は promo_video の締めの画面が使っているので消さない。promo_video の締めの画面を替えることもしない（BKS-10 の判断1への答え）
- books/ の廃止の後片付けは、文書とコメントの直しだけ行う。止まる条件に当たらなければ、プレビューの確認なしでマージしてよい
- 作業中の回答: なし

## 2026-12-10（CHAT-1210-BKS-12）

- 同期の「更新 1件」は books/ の廃止とは無関係とみなし、中身は別に調べる（2026-12-09、CHAT-1209-BKS-09 の決定のまま。この指示がその調べ。コード・ワークフロー・カレンダー・シートは変えない）
- 作業中の回答: なし

## 2026-12-10（CHAT-1210-BKS-13）

- #692（書籍のリニューアル）を閉じる。書籍は pro/ の個別ページとトップに表示する形になり、リニューアルとして残る作業は無い。mj_書籍の同期の不具合が出たら新しい issue で扱う
- mj_書籍の同期で、楽天のデータのリンクが変わったときの更新と、取り直しが止まって期限が切れたときの一括の更新は、決めたとおりの振る舞いとして扱う（直さない。CHAT-1210-BKS-12 の判断2への答え）
- 作業中の回答: なし

## 2026-12-15（CHAT-1215-ANL-04）

- 404 のページの工夫の1つとして「どの URL で 404 が出たかを数える」を入れる（ねらいは壊れたリンク・古い URL を見つけること）
- まず Cloudflare の側のデータで取れるかを確かめ、取れれば新しく計測を足さない（自ドメインの計測 `mj-hit` には足さない）
- 確かめ方は、Claude Code に API で試させる（調べだけの指示）
- クエリ文字列は扱わない（パスだけ）
- 作業中の回答: なし

## 2026-12-17（CHAT-1217-RDR-11）

- 404 のパス別の件数は、今ある転送の月次の集計に足す（`scripts/fetch_redirect_counts.py`・`fetch-redirect-counts.yml`。別のスクリプト・ワークフローは作らない。#568。未マージ）
- 404 の CSV には、毎月すべてのパスを書く（上位で切らない）
- #568 の月次のコメントには、直せる見込みのある区分の行だけを出し、残りは区分ごとの合計1行にまとめる
- ics（`/pro/*/plans.ics`）と RSS（`/feed.xml`）の取得回数は、まず1回だけ試してから、作るか・どこ（#568 か #304）に出すかを決める（この指示では試すだけ）
- `/jpml_logs.html` に `/log/` への 301 を足す（未マージ）
- `/apple-touch-icon-precomposed.png` は、今のアイコンと同じ画像をサイトの直下に置く（転送にはしない。未マージ）
- 作業ブランチ `work/1215-anl-404`（CHAT-1215-ANL-04 の試しのコード）は、この指示で参考にし、この指示のマージの後に消してよい
- この指示のマージは判断待ちで止まる（dry-run のコメントの見本を見てから決める）
- 作業中の回答: なし

## 2026-12-17（CHAT-1217-RDR-12）

- CHAT-1217-RDR-11 をマージする（dry-run のコメントの見本と報告の要点を見たうえでの承認。#568。未マージ: マージ前の検査が許可リストで失敗して止めた）
- 作業中の回答: なし

## 2026-12-18（CHAT-1218-RDR-14）

- `.github/workflows/check-assets.yml` の許可リスト（`allowed()`）に `apple-touch-icon-precomposed.png` を足す（#568）
- 次の条件をすべて満たしたらマージしてよい: 作業ブランチでの check-assets の手動実行が success、`python3 -m unittest discover -s scripts/tests` がすべて通る、RDR-12 の報告の時点から増える差分が `check-assets.yml` のその1語と「入れた日」の直しとログ・決定だけ
- 作業中の回答: なし

## 2026-12-17（CHAT-1217-RDR-13）

- ics（`/pro/*/plans.ics`）・RSS（`/feed.xml`）の取得回数を毎月数える。出し先は #304。UA の種類ごと（Google カレンダー・Apple のカレンダー・集約サービス・ブラウザ など）の全体の件数で出す（未マージ）
- #568 の 404 の区分に「今あるページ（`.html` なし）」を足し、「直せる見込みのある行」に出す。直す（301 を足す）かは件数を見てから別に決める（未マージ）
- この指示のマージは判断待ちで止まる（dry-run の #304 のコメントの見本を見てから決める）
- 以前からの決定（CHAT-1217-RDR-11 の節）: 404 は今ある転送の月次の集計に足す
- 作業中の回答: なし

## 2026-12-18（CHAT-1218-RDR-15）

- CHAT-1217-RDR-13 をマージする。条件: テストだけの直し（552a2713ac）の自己レビューで集計の出力を変える要修正が出ない、`origin/cloudflare` を取り込んだ後のテストの全件と作業ブランチでの check-assets.yml の手動実行が通る、cloudflare との差分が RDR-13 の範囲から出ない
- RDR-13 が足した UA の種類「ボットらしい UA」の行は残す（チャットで見本を見たうえでの承認）
- 作業中の回答: なし

## 2026-12-17（CHAT-1217-LVP-137、#694）

- 案A: #694 の範囲をサイト全体に広げる。index.html を持つディレクトリのうち末尾 `/` なしの 301 が無いものに `/<dir>  /<dir>/  301` を足し、抜けがあれば落ちるテスト（`scripts/tests/test_trailing_slash_redirects.py`）を1本足す。行の置き場所は仕組みに合わせる（live/ は生成の節、ほかは title/ と同じ形の手書きの節を群ごと）。quiz/<日付>/ は足さずテストの除外に入れ、公開の #772 で扱う。外すトリガは「外さない（ページがある限り要る）」
- マージは判断待ち（承認の行なし）
- 作業中の回答: なし

## 2026-12-18（CHAT-1217-LVP-138、#694）

- CHAT-1217-LVP-137 の work/1217-lvp を cloudflare にマージする（チャットで「よい」。足した 73 本の内訳・テスト・プレビューの確かめ・live/ の生成物にシートの変化が混ざることを見たうえで）
- レビューの提案（テストのディレクトリの集め方の重複）と docs/new-page-checklist.md の言い回しは、このマージに入れず別の issue に起票して #694 を閉じる
- 作業中の回答: なし
