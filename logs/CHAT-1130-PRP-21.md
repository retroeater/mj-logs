# CHAT-1130-PRP-21

- 着手日時: 2026-11-30
- 対象issue: #641
- ブランチ: work/1130-prp
- 着手時HEAD: b51cdae48

## 指示

【Claude作成】Claude Code 向け指示：pro/ の公開の前に、11/1 以降のほかのページ（放送対局・最強戦・ログほか）の変更・改善と pro/ との平仄と、pro/ に援用できるかを包括的にレビューする（読むだけ） Chat-Ref: CHAT-1130-PRP-21 マージ: ドキュメントのみ（ログ）なので完了報告のうえ cloudflare へ入れてよい（変えるのは docs/logs と docs/decisions だけ） 貼る時機: いつでも（新しいセッションを推奨〈調べる範囲が広いため〉） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1130-prp を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1130-prp origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
pro/（#641）は公開のブランチ work/1101-prp-pub の準備を 2026-11-04 に終え、告知動画を待っている。その後の約4週間に、ほかのページで変更・改善が多く入った。pro/ がそれらと食い違ったまま公開しないように、11/1 以降の変更を洗い出し、pro/ との平仄と、pro/ に援用できるかを1つの表にする。平野さんが1件ずつ進めるかを決められる形にする。この指示では表を作るだけで、コード・生成物・公開のブランチ・issue の本文と状態は変えない（#641 への着手中・完了のコメントは書く）。
決定（2026-11-30、平野さん）

* 「放送対局」「最強戦」「ログ」などで 11/1 以降に入ったすべての変更・改善について、pro/ との平仄と、機能を pro/ に援用できるかを包括的にレビューする。観点は UI・デザイン・アクセシビリティ・SEO/AIO・AI コンシェルジュなど
* （以前の決定、2026-11-04）告知動画はまだ保留する。非公開のまま進められる作業をすべて済ませて、公開直前の状態にする
* （以前の決定、2026-11-15）Search Console の基準は、公開のマージの指示の冒頭で `fetch-gsc.yml` を手動で実行して取る

前提（チャット側。平野さんの決定ではない）

* 平野さんは 2026-11-30 に「live/ が公開されました」と伝えた。live/ 自体は 2026-11-04 に公開済み。告知動画は CHAT-1130-LVP-64・65 で仕上げの段階にある（要確認。LVP-65 のログの `## 報告` を読んで、今の状態を書く）
* origin/work/1101-prp-pub は 2026-11-04（CHAT-1104-PRP-20）のままで、origin/cloudflare から約2,000コミット遅れている（チャット側が 2026-11-30 に `git rev-list --count` で 1,995 と数えた）
* 11/5 以降に cloudflare の pro/ に入った変更がある（チャット側が `git log` で見たもの: 990ffc85a「drop opening frames from live/ 放送予定 and pro/ plans」・884575e3a・d8b3a5bfb・b1276d8af）。ほかのチャットが pro/ を変えた例で、平仄の表に載せる
* 11/1 以降によく変わった文書（チャット側が `git log --name-only` で数えた。読む手がかりで、全部ではない）: `docs/notes/ask-worker.md`・`docs/notes/log-page.md`・`docs/notes/live-page-design.md`・`docs/notes/saikyo-page-design.md`・`docs/notes/design.md`・`docs/notes/top-page.md`・`docs/notes/title-pages.md`・`docs/notes/static-generation.md`・`docs/notes/cloudflare.md`・`docs/notes/redirects.md`、`docs/decisions/` の live・saikyo・houou・top・title・seo-bing・security・pros・site-review・operations・automation、`style.css`・`navbar.js`・`assets/log.js`・`assets/top.*`・`scripts/lib/live*.py`
* pro/ のトップの質問欄は 2026-11-04 に外した（PRP-11、TOP の依頼）。AI コンシェルジュの観点は「ほかのページでコンシェルジュに入ったものが pro/ の個別ページ・データ（`pro/search.json`・`plans.json`）を使う／使えるか」と「pro/ に入れるべきか」の2つ
* 本番（ryoei.pro）へのリクエストは、この指示の全体で20件まで、1分に10件以下。まとめて送るときは UA に `mj-internal` を含める（CLAUDE.md）

手順

1. #641 に着手中のコメントを書く（本文・状態・ラベルは変えない）。CHAT-1104-PRP-16 のログの「2. 洗い出しの表」と CHAT-1104-PRP-20 のログの `## 報告`、`docs/notes/pro-pages.md`「公開のマージ」を読み、4週間前の時点の残りを把握する。`git log --since=2026-11-01 origin/cloudflare`（生成のコミットを除く）と `docs/decisions/` の 11/1 以降の決定から、pro/ に関係しうる変更を全部拾う。未マージの `work/*`（`git branch -r --no-merged origin/cloudflare`）のうち pro/・navbar・`style.css`・共有の `scripts/lib/`・生成の部品に触れるものも表にする。公開のブランチと origin/cloudflare の取り込みの見込みを `git merge-tree` などで、作業ツリーを変えずに確かめる（衝突するファイルの一覧と、PRP-18 の解き方で解けるか）
2. レビューの表を1つ作る（件数で済ませず全件。「略」にしない）。列: 番号・出所（ページ／コミット・決定・文書の節）・変更・改善の中身・観点（UI／デザイン／アクセシビリティ／SEO・AIO／AI コンシェルジュ／性能・配信／運用・生成／セキュリティ・CSP／テスト）・pro/ の今（cloudflare と公開のブランチのどちらで確かめたか、ファイルと行）・平仄（合っている／ずれている／該当なし）・援用（できる／できない／判断が要る）・大きさ（S/M/L と触るファイル）・依存・区分（①未公開のまま本番に入れられる〈pro/ の中だけで効く〉 ②公開のブランチに足しておける ③公開のマージ・当日にしかできない ④公開の後でよい）・Code の見立て（見立てであって決定ではないと書き分ける）。少なくとも次を確かめて表に入れる: 共通の部品・CSS の変更が pro/ の見た目を変えていないか（プレビューか本番の pro/・pro/sho.shiratori.23/ を 360px と広い幅、ライトとダークで見る）、canonical・構造化データ・`llms.txt`・サイトマップ・OGP の新しい決まりと公開のブランチの差、アクセシビリティ（見出しの順・ラベル・コントラスト・キーボード操作）の新しい決まり、ほかのページの検索・絞り込み・お気に入り・予定の出し方の改善
3. 表の後に、区分ごとの件数と番号の一覧、公開のマージの前にしておくと良いものの見立て（3本程度の指示に分けたときの束ね方）を書く。上の「決定」を docs/decisions/pros.md に足す。#641 に完了のコメント（ログの表へのリンクと区分ごとの件数）を書く

止まる条件

* #641 にほかのセッションの着手中のコメントが残っている
* この指示で変えてよいのは docs/logs・docs/decisions と #641 へのコメントだけ。ほかを変える必要が出たら、変えずに「判断が必要なこと」に書く（公開のブランチへの取り込みもしない）
* 本番へのリクエストが上の上限を超えそうになった（超える前にやめ、見られなかったものを「未確認の項目」に書く）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1130-PRP-21.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 0. 着手前の確認

- 「指示」欄の末尾は指示文の最後の行（「不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。」）と一致
- 同じ Chat-Ref のコミットは無い。`PRP` は既存の識別子の続き。読むだけの指示なので 0章ゲートは対象外。#641 は open（「状況: 待ち」「分野: SEO/AIO」「分野: UI/UX」）
- 冒頭の雛形の行（Chat-Ref・マージ・貼る時機・共通手順）はそろっている。貼られた指示文は冒頭の行の改行が詰まって1行になっていたので、そのまま写した
- 作業ブランチ: work/1130-prp はローカルにもリモートにも無かったので、`git checkout -b work/1130-prp origin/cloudflare`（b51cdae48）。ログを先に push（6869f683b）
- #641 のコメントにほかのセッションの着手中は無い（最後は 2026-11-16 の論点の移し）。着手中のコメントを書いた（issuecomment-7267298077）

### 1. 前提の確かめ

- LVP-65 のログの `## 報告`: 状態は「完了」、cloudflare へマージ済み、#362 は閉じた（告知の後の作業は #690・#354・#693）。LVP-64 は「判断待ち / 続き: CHAT-1130-LVP-65」。**前提の「告知動画」は live/ のもの（#362）で、仕上げは済んでいる。pro/ の告知動画は別で、docs/decisions/pros.md の決定（「告知動画はこれまでのテンプレートで作り、X の告知と同時に公開する」「告知動画はまだ保留する」）のまま**。残るのは「投稿の URL が未記入」と LVP-21・22・27 のログの状態の2点（LVP-65 の判断待ち）
- origin/cloudflare は origin/work/1101-prp-pub の 2,010 コミット先（`git rev-list --count origin/work/1101-prp-pub..origin/cloudflare`、2026-11-30）。merge-base は ada6990de（2026-11-04 07:21 UTC）
- 11/1 以降の cloudflare のコミット（マージを除く）は 2,713件。うち件名が `docs:` の作業ログ・`chore: regenerate` 以外が 1,604件。Chat-Ref の系列の多い順: LVP 323・AIC 288・LGV 285・RSC 153・TOP 119・ACF 106・RYO 86・LGN 82・WBK 77・NWS 74・SKN 67・SEO 63・SKP 59・LGF 59・MCK 58・TTL 50・TYP 47・PRP 35 ほか
- docs/decisions の 2026-11 以降の節: operations 149・automation 59・live 50・houou 37・saikyo 25・top 22・cloudflare 21・ryoei 17・title 14・seo-bing 14・security 12・pros 11・site-review 7・wayhome・dojo-guest・design-renewal 各3・aio 2・mtsuku・features 各1
- pro/ を直接変えた cloudflare のコミット（公開のブランチの後）: 990ffc85a（CHAT-1125-LVP-43、live/ の放送予定と pro/ の予定から始まる前の枠を除く。`generate_pro_pages.py`・`lib/live_calendar.py`・テスト）・884575e3a と d8b3a5bfb（CHAT-1116-LVP-23、docstring の並び）・b1276d8af（CHAT-1126-LVP-46、コメントの語）。どれも `generate_pro_pages.py` を触るが、公開のブランチとの `merge-tree` では衝突しない

### 2. 取り込みの見込み（`git merge-tree --write-tree origin/cloudflare origin/work/1101-prp-pub`、作業ツリーは変えていない）

- 衝突は 501 ファイル。生成物が大半: live/ 335・title/ 34・wayhome/ 3・saikyo/ 1・pro/ 1 の HTML、houou/ouka/jwrc/wrcr の race と results の JSON 約110、`sitemap-pages.xml`・`sitemap-wayhome.xml`（lastmod）。これらは PRP-18 の解き方（取り込んだ後のスクリプトで生成し直す・サイトマップは `update_sitemap_lastmod.py --from-git`）で解ける見込み
- 生成物でない衝突は6つ:
  - `scripts/generate_saikyo_pages.py`（4か所）・`assets/saikyo.js`（2か所）: cloudflare の名前の面の SNS アイコン（`sns` の配列・`data.s`）・「対戦成績」タブ（`vs`、12番目の値）と、公開のブランチの個別ページの slug（12番目の値・`renderPlayer` の分岐）が同じ配列の位置と同じ関数を変えた。**機械的には解けない**（両方を残し、p の並びを決め直す。#641 の SKN-02・SKN-03 のコメントが予告した重なり）
  - `scripts/generate_live_pages.py`（2か所）: import の行（cloudflare の `live_candidate`・`live_extract` と公開のブランチの `pro_search`）と、対局者の節（cloudflare は対局者の無いページで節を出さない〈#682 No.29〉、公開のブランチは `staff_cards(..., slugs)`）。両方を残せば解ける
  - `scripts/tests/test_live_pages.py`（1か所）: 末尾に両方がクラスを足した。両方を残す
  - `llms.txt`（1か所、サイトマップの行）・`docs/notes/github-actions.md`（1か所、`check-image-links.yml` の行）: 文の書き換えどうし。手で1行にまとめる
- 「PRP-18 の解き方で解けるか」: 生成物・サイトマップ・docs/logs は解ける。最強戦の2ファイルは解き方を指示文に書いておく必要がある（下の表 S の行）

### 3. 未マージの work/*（`git branch -r --no-merged origin/cloudflare`、10本）

pro/・navbar・`style.css`・共有の `scripts/lib/`・`llms.txt`・サイトマップ・`_headers`・`_redirects`・`index.html` に触れるもの（公開のブランチ自身を除く）:

- origin/work/1104-lgn-policy（2026-11-04、CHAT-1104-LGN-27、「本文の確かめ待ち」）: 利用規約・プライバシーの policy/（#663）。navbar に「サイトについて」の項目、`llms.txt` に節、`sitemap-pages.xml`。cloudflare とは navbar・style.css・log/ などで衝突、公開のブランチとは docs と style.css で衝突
- origin/work/1028-lgn（2026-10-29、CHAT-1029-LGN-03、プレビュー・判断待ち）: log/ の旧い作業。navbar・style.css・`_headers`・`_redirects`。cloudflare とも衝突（log/ はその後 cloudflare で別に進んだ）
- origin/work/1115-rsc-autowrite（2026-11-15、CHAT-1115-RSC-31〜33）: `scripts/lib/candidates_book.py`・`sheets_write.py`。pro/ の生成は使わない（関係なし）

### 4. 見た目（共通の CSS・navbar の変更が pro/ を変えていないか）

- 本番へのリクエストは使わず、cloudflare の今（作業ツリー = origin/cloudflare + ログ）と公開のブランチ（`git archive` をスクラッチに展開）をそれぞれローカルの `python3 -m http.server` で配信し、Playwright で pro/ と pro/sho.shiratori.23/ を 360px・1280px × ライト・ダークで撮って比べた（外部の画像は止めた）。プレビューは使えなかった: docs だけの push は Workers Builds の非本番の除外（`docs/**`）でビルドされない（`docs/notes/cloudflare.md` の Build watch paths の行）
- 結果: 背景・文字色・ナビの色と高さ（48px）・フォント・h1（28px）・見出しの並び（一覧 H1H2、個別 H1H2×5）・横スクロール（なし）は、両方の ref・8通りすべてで同じ。画素の差は、一覧では 360px の 12×2px の1か所（件数の数字）だけ、個別ページは「今後の予定」の節から下だけで、中身はデータの差（cloudflare は予定5件・実況解説 162件、公開のブランチは予定0件・94件）。**共通の CSS・navbar の 11/1 以降の変更は、pro/ の見た目を変えていない**（表の T の行に、セレクタを読んだ判断を足す）

## 報告

- 状態: 作業中
- ブランチ: work/1130-prp
- ログ: https://github.com/retroeater/mj/blob/work/1130-prp/docs/logs/CHAT-1130-PRP-21.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1130-prp
- 確認用URL: なし
- マージ: 未
- issue: #641
- 判断が必要なこと: 作業中
- 未確認の項目: 作業中
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj b51cdae4）: https://github.com/retroeater/mj-logs/tree/main/guide/b51cdae4

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/b51cdae4/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/b51cdae4/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/b51cdae4/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/b51cdae4/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/b51cdae4/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/b51cdae4/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/b51cdae4.md
