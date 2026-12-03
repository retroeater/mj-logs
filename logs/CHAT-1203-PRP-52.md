# CHAT-1203-PRP-52

- 着手日時: 2026-12-03
- 対象issue: #641
- ブランチ: work/1203-prp
- 着手時HEAD: ddadbcc64

## 指示

【Claude作成】Claude Code 向け指示：pro/ の公開のブランチの中身と残りの作業を「第1弾／第2弾／公開の段／別のブランチ」に振り分ける案と、切り離せるかの調べ（調べだけ。変わるのはログだけ） Chat-Ref: CHAT-1203-PRP-52 マージ: ドキュメントのみ（ログ）なので完了報告のうえ cloudflare へ入れてよい 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1203-prp の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1203-prp を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1203-prp origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる。 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
pro/ の公開（#641）を2段に分けて進めるため、公開のブランチ work/1101-prp-pub の中身と残りの作業を振り分ける案を作り、平野さんが1件ずつ決める材料にする。コード・生成物・issue の本文は変えない（ログだけ）。公開のブランチには push しない。
決定（2026-12-03、平野さん。docs/decisions/pros.md の CHAT-1203-PRP-50 の節が正）

* 公開は2段に分ける。第1弾＝公開状態にせずに今すぐ入れられる変更、第2弾＝平野さんの手作業などが要る変更。第2弾が済んでから公開する。公開の後に P1（転送の Worker）→ 旧ページの退役（#645）→ 告知動画
* pro/ の公開に固有でないもの（#668・#330・#257/#139・「最近見た選手」のキーの統一と鳳凰戦の引っ越し・#696）は、cloudflare から分けた別のブランチで、公開を待たずに入れる
* #696 は CHAT-1203-LVP-75 と TTL の作業が本番に入ってから別のブランチで着手する
* 公開のマージの指示とは別に、差分全体のレビューだけの指示を先に出す

前提（チャット側。平野さんの決定ではない）

* 4つの区分の意味（チャット側の案。合わなければ区分を足す・分けて報告してよい）:
   * 第1弾: pro/ が noindex・未公開のまま cloudflare に入れて、利用者に何も見えない（または見えても困らない）変更
   * 第2弾: 平野さんの手作業（シートの直し・iPhone での確かめ・外部の設定など）か判断が済むまで入れられない変更
   * 公開の段: 入れると pro/ が公開になる・利用者に見える変更（noindex を外す・ナビ・サイトマップ・`llms.txt`・AI 検索のカードの行き先・旧ページからの転送・`playerUrl()` や title/ の優勝者の行き先の切り替えなど。要確認）
   * 別のブランチ: 上の決定の「公開に固有でないもの」
* 2026-12-03 14:00 時点のチャット側の見立て（要確認）: 公開のブランチは cloudflare より 247 コミット先・6 コミット後ろ、変更ファイルは 300 を超える。PRP-37〜39・41〜46・48・49 が載っている。差分全体のレビューが済んでいないコミットとして a84986e11・3de9e8846・2bae40d82・d166e869e・0b323c0a2 がある
* 残りの作業（まだ入っていないもの。決定の正は docs/decisions/pros.md の CHAT-1203-PRP-48〜50 の節。実物と食い違えばそちらに従い、食い違いをログに書く）:
   * 301 を `_redirects` に戻し、転送の Worker の分岐（abb0b3882）を外す
   * 役職を「役職」シートの値のまま出す
   * 「順位を見る」をランキングの表に載っている選手だけに／ISBN の13桁の検査／検索の照合の規則（`assets/league.js` と `assets/pro.js`）を1か所に
   * 年表を見本1の形に
   * #695 の pro/ 側（案 D。LVP-75 が cloudflare に入ってから）
   * 楽天の書籍データの週1回の取り直し（入っているか・どこまでかを確かめる）
* 振り分けは案で、決めるのは平野さん。コミットを動かす（cherry-pick・revert・ブランチを作る）のは次の指示で行う
* 選手の名前と役職を結び付けた一覧はログに書かない

手順

1. 振り分けの表を作る。`git log --oneline origin/cloudflare..origin/work/1101-prp-pub`（merge は除く）の全コミットと上の「残りの作業」を1行ずつ、区分（第1弾／第2弾／公開の段／別のブランチ）・理由・関係する issue・触るファイルの表にする（全件。略さない）。1つのコミットに区分の違う変更が混ざっていれば、そのことと分けられるか（ファイル単位か、ファイルの中で混ざるか）を書く。「別のブランチ」の行には、cloudflare から分けたブランチへ移す案（cherry-pick できるか・衝突の見込み・公開のブランチ側をどうするか）を書く。レビュー未済の5コミットがどの区分に入るかも書く。あわせて `git branch -r --no-merged origin/cloudflare` の各ブランチのうち、この表のファイルと重なるもの（LVP-75・TTL を含む）と、LVP-75・TTL が cloudflare に入ったかを書く
2. 「公開の段」と「第1弾」を分けられるかを調べる: (a) 公開の段のコミット・変更を取り除いた形で、残りを未公開のまま cloudflare に入れられるか（取り除く方法の案と、残る依存）(b) その形で入れたとき利用者に見えるものの一覧（ほかのページから pro/ へのリンク、ナビ、サイトマップ・`llms.txt`・`robots`、AI 検索の答えとカード、`search.json` など。見える・見えない・判断が要るの3つで）。生成コード・テンプレートを読んで、関数名と行番号を添える。プレビューの生成は動かさない
3. .ics の配信の上限: Cloudflare の公式の文書で、このサイトの配信の形（Workers の静的アセット。`docs/notes/cloudflare.md` で確かめる）で配信できるファイル数の上限を調べ、URL を書く。cloudflare と公開のブランチで、配信されるファイル数（`.assetsignore` などで除くものを除いた数、うち `.ics` の数）を数え、上限との差を書く。上限が契約のプランで違うなら、今のプランが分かる場所を書く（分からなければ「未確認」）

止まる条件

* docs/decisions/pros.md の CHAT-1203-PRP-50 の節が公開のブランチに無い、または上の「決定」と食い違う
* origin/work/1101-prp-pub がリモートに無い
* 対象の issue（#641）に他セッションの着手中コメントがある（そのときもログだけの調べは進め、報告に書く）
* ログのほかに変更が要ると分かった（変えずに報告する）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。表は `## 経過` に全件で書く
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1203-PRP-52.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 指示欄の末尾: この指示文の最後の行（「不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。」）と一致
- 雛形の行: Chat-Ref・マージ・貼る時機・共通手順の4行とも有る（欠けなし）
- 同じ Chat-Ref のコミット: 無し（`git log --all --grep=CHAT-1203-PRP-52`）。`PRP` はこのチャットの最初の指示ではないので識別子の重複は見ない
- 作業ブランチ: origin/work/1203-prp はマージ済み（`git merge-base --is-ancestor origin/work/1203-prp origin/cloudflare` が真）、ローカルに無し → `git checkout -b work/1203-prp origin/cloudflare`（ddadbcc64）
- 止まる条件:
  - docs/decisions/pros.md の CHAT-1203-PRP-50 の節は公開のブランチ（origin/work/1101-prp-pub）にあり、指示文の「決定」の4項と食い違いなし
  - origin/work/1101-prp-pub はリモートに有る
  - #641（open）の最後の着手中は 2026-12-01 の PRP-38 で、その後に判断待ちのコメントが続く。他セッションの着手中は無し。着手中のコメントを書いた: https://github.com/retroeater/mj/issues/641#issuecomment-7368487346
  - ログのほかに変更が要ることは見つからなかった（下の「決定の記録」も参照）
- 決定の記録: この指示の「決定」は PRP-50 の節（公開のブランチ）と同じ内容で、作業中の平野さんの回答は無い。docs/decisions に足すとログのほかの変更になるため足していない（PRP-50 の節が公開のブランチから cloudflare に入るときに届く）

### 数（チャット側の見立てとの照合）

- 2026-12-03 の作業時点（origin/cloudflare = ddadbcc64）: 公開のブランチは cloudflare より **247 コミット先・33 コミット後ろ**（見立ての「6 後ろ」は 14:00 時点。その後 LVP-75 ほかが cloudflare に入った）
- 247 のうち merge 23・merge でないもの **224**。merge-base は 00c214b7e（2026-12-02 19:10 UTC）
- 変更ファイルは merge-base から 5,261（生成物の pro/<slug>/ 2,196 ほか）。生成物と docs/logs を除くと 106
- PRP-37〜39・41〜46・48・49 に加え、PRP-03〜20（2026-11-01〜04）のコミットも載っている（PRP-50 はログと決定だけ）
- レビュー未済の5コミット（a84986e11・3de9e8846・2bae40d82・d166e869e・0b323c0a2）はすべて実在した。区分: a84986e11・3de9e8846・2bae40d82 は公開の段、d166e869e は第1弾（check_image_links.py の1行は別のブランチ）、0b323c0a2 は差分なし（202 で外した。301 を戻すときの形）
- `git cherry` では 224 件とも cloudflare に同じパッチは無い。そこで各コミットの足した行が「公開のブランチにだけある／cloudflare にもある／後で消えた」かを数えた（スクリプトは scratchpad、結果は表の「入り済み」「差分なし」）

### 区分の足し方（チャット側の4区分に足した）

| 区分 | 意味 | 件数 |
|---|---|---|
| 第1弾 | 未公開のまま入れて利用者に見えない（pro/ の中だけ） | 33 |
| 第2弾 | 平野さんの判断が済むまで入れられない | 1 |
| 公開の段 | 入れると公開中のページ・ナビ・サイトマップ・AI 検索から pro/ が見える | 35 |
| 別のブランチ | 公開に固有でないもの（PRP-50 の決定） | 8 |
| 入り済み（足した） | 同じ変更が案A（2026-11-04）で cloudflare に入っていて、残る差はコメント1行以下 | 16 |
| 差分なし（足した） | 後のコミットで打ち消され、差分が残らない | 11 |
| 生成物（足した） | ワークフローの再生成。移した先で作り直す | 19 |
| 文書（決定）（足した） | docs/decisions・pro-pages.md の決定の追記。どの段でも可（第1弾に入れる案） | 24 |
| ログ（足した） | docs/logs。動かす対象にしない | 77 |

### 表1: 公開のブランチの全コミット（224件、古い順。merge を除く）

触るファイルの `<dir>/…×N` は生成物の件数（pro/<slug>/ は index.html と plans.ics を含む）。

| # | SHA | 件名 | 区分 | 理由 | issue | 触るファイル |
|---|---|---|---|---|---|---|
| 1 | 54269c8bb | docs: start CHAT-1101-PRP-03 log | ログ | 作業ログ（docs/logs、公開されない）。動かす対象にしない（区分なし） | なし | docs/logs/CHAT-1101-PRP-03.md |
| 2 | 68268f178 | feat: prepare pro/ for release: index, canonical, title, sitemap | 公開の段 | noindex を外す・canonical・個別ページの title・OGP の画像を img/ogp/pro/ へ・sitemap-pro.xml を書く。pro.js・style.css はコメントだけ。generate_pro_pages.py の中で第1弾の変更と同じファイルに混ざる（関数単位で分けられる: head()・render_player()/render_top() の canonical=・build_sitemap()・main()/run_check() の書き出し） | #641 | .github/workflows/check-assets.yml, .github/workflows/regenerate-page.yml, assets/pro.js, docs/notes/cloudflare.md, docs/notes/ogp.md, docs/notes/pro-pages.md, docs/notes/sitemap-lastmod.md, docs/notes/static-generation.md, img/ogp/pro/index-white.png, jpml_pros.html, scripts/generate_jpml_pros.py, scripts/generate_pro_pages.py, scripts/tests/test_og_image.py, scripts/tests/test_pro_pages.py, scripts/update_sitemap_lastmod.py, sitemap.xml, style.css |
| 3 | 99d8df461 | feat: point the menu, top page and llms.txt to pro/ | 公開の段 | navbar・index.html のサイドメニュー・llms.txt の行き先を pro/ に | #641 | index.html, llms.txt, navbar.js, scripts/tests/test_navbar.py, sitemap-pages.xml |
| 4 | f59e5e7cc | docs: log CHAT-1101-PRP-03 progress | ログ | 作業ログ（docs/logs、公開されない）。動かす対象にしない（区分なし） | なし | docs/logs/CHAT-1101-PRP-03.md |
| 5 | 7afdd6315 | docs: keep the pages list intro line as is to avoid a conflict | 差分なし | docs の行の出し入れ。後のコミットで元に戻り、差分が残らない | なし | docs/notes/static-generation.md |
| 6 | 84b9d1983 | docs: leave static-generation.md pages list for the release merge | 差分なし | docs の行の出し入れ。後のコミットで元に戻り、差分が残らない | なし | docs/notes/static-generation.md |
| 7 | 1ccb48144 | chore: regenerate pro/ via GitHub Actions | 生成物 | 生成物（ワークフローの再生成）。cherry-pick せず、移した先で作り直す | なし | pro/index.html, sitemap-pages.xml, sitemap-pro.xml, pro/<slug>/…×1098 |
| 8 | 4550ac94d | docs: log CHAT-1101-PRP-03 checks | ログ | 作業ログ（docs/logs、公開されない）。動かす対象にしない（区分なし） | なし | docs/logs/CHAT-1101-PRP-03.md |
| 9 | 1e475482c | fix: keep pro/ sort buttons within their column width | 入り済み | pro/ の並べ替えボタンの幅。同じ変更が cloudflare にある（案A で先に入った） | なし | style.css |
| 10 | 5718a463f | docs: list sitemap-pro.xml and fix stale pro/ notes | 公開の段 | sitemap-pro.xml の一覧・handover・llms.txt の文 | #641 | .github/workflows/regenerate-sitemap.yml, docs/handover.md, docs/notes/cloudflare.md, docs/notes/static-generation.md, llms.txt, scripts/update_sitemap_lastmod.py |
| 11 | 34d74074e | docs: report CHAT-1101-PRP-03 (preview, awaiting decision) | 文書（決定） | docs/decisions/pros.md 等の追記。利用者に見えない。どの段でも可（第1弾に入れる案。cloudflare 側の末尾の追記と衝突しうるが、追記どうしの衝突として解ける） | #641 | docs/decisions/pros.md, docs/logs/CHAT-1101-PRP-03.md |
| 12 | d2d2e2fa1 | docs: start CHAT-1101-PRP-04 log | ログ | 作業ログ（docs/logs、公開されない）。動かす対象にしない（区分なし） | なし | docs/logs/CHAT-1101-PRP-04.md |
| 13 | daf90ded1 | docs: mark CHAT-1101-PRP-03 as continued by PRP-04 | ログ | 作業ログ（docs/logs、公開されない）。動かす対象にしない（区分なし） | なし | docs/logs/CHAT-1101-PRP-03.md |
| 14 | 4e410b4c6 | feat: link answer cards on pro/ top to player pages | 差分なし | トップの質問欄の答えのカード（assets/houou_ask.js）。後で質問欄ごと消え、差分が残らない | なし | assets/houou_ask.js, docs/notes/pro-pages.md, scripts/generate_pro_pages.py, scripts/tests/test_houou_ask.py, scripts/tests/test_pro_pages.py |
| 15 | 0ed406ea8 | feat: link race icons and title/ final cards to pro/ pages | 公開の段 | 順位変動の playerUrl() と title/ の期ページの決勝メンバー（member_link()）を pro/ へ。lib/pro_search.py を作る | #641 | assets/league_race.js, docs/notes/houou-race.md, docs/notes/houou-top.md, docs/notes/title-pages.md, scripts/generate_houou_pages.py, scripts/generate_title_pages.py, scripts/lib/pro_search.py, scripts/tests/test_houou_pages.py, scripts/tests/test_title_member_links.py |
| 16 | db439d978 | feat: check X images on pro/ top instead of jpml_pros.html | 別のブランチ | X の画像のリンク切れの点検の対象を jpml_pros.html から pro/ のトップへ（#139）。pro/index.html はリポジトリにあるので未公開でも動く | #139・#257 | .github/workflows/check-image-links.yml, docs/notes/github-actions.md, scripts/check_image_links.py, scripts/tests/test_check_sns_book_images.py |
| 17 | 0455bad77 | docs: log CHAT-1101-PRP-04 progress | ログ | 作業ログ（docs/logs、公開されない）。動かす対象にしない（区分なし） | なし | docs/logs/CHAT-1101-PRP-04.md |
| 18 | eebdfc793 | chore: regenerate houou/ ouka/ jwrc/ wrcr/ title/ pro/ via GitHub Actions | 生成物 | 生成物（ワークフローの再生成）。cherry-pick せず、移した先で作り直す | なし | pro/index.html, sitemap-title.xml, houou/race/…×61, jwrc/race/…×19, ouka/race/…×20, title/gpmax/…×16, title/houou/…×40, title/joryu-nihon-series/…×11, title/judan/…×40, title/jwrc-r/…×7, title/jwrc/…×19, title/kouryu/…×4, title/masters/…×22, title/nihon-series/…×11, title/oui/…×37, title/ouka/…×20, title/ourai/…×12, title/pro-queen/…×23, title/ranwa/…×6, title/shinjinou/…×32, title/shouryu/…×2, title/tatsujin/…×3, title/teiou/…×5, title/wakajishi/…×12, title/wrc/…×4, wrcr/race/…×7 |
| 19 | 76c6fe1f1 | fix: fail the image check when no pro/ rows are read | 別のブランチ | 点検で pro/ の行が0件なら失敗にする。check_image_links.py・check_sns_book_images.py（別のブランチ）と generate_pro_pages.py・test_pro_pages.py（第1弾）がファイル単位で混ざる | #139 | scripts/check_image_links.py, scripts/check_sns_book_images.py, scripts/generate_pro_pages.py, scripts/tests/test_check_sns_book_images.py, scripts/tests/test_pro_pages.py |
| 20 | 464e4bafd | docs: note pro/ links for title/ final cards in the data section | 差分なし | docs の1行。後で消えた | なし | docs/notes/title-pages.md |
| 21 | 951a8c213 | docs: report CHAT-1101-PRP-04 (preview, awaiting decision) | 文書（決定） | docs/decisions/pros.md 等の追記。利用者に見えない。どの段でも可（第1弾に入れる案。cloudflare 側の末尾の追記と衝突しうるが、追記どうしの衝突として解ける） | #641 | docs/decisions/pros.md, docs/logs/CHAT-1101-PRP-04.md |
| 22 | 0829018fd | docs: start CHAT-1101-PRP-05 log | ログ | 作業ログ（docs/logs、公開されない）。動かす対象にしない（区分なし） | なし | docs/logs/CHAT-1101-PRP-05.md |
| 23 | 18728eec6 | docs: mark CHAT-1101-PRP-04 as continued by PRP-05 | ログ | 作業ログ（docs/logs、公開されない）。動かす対象にしない（区分なし） | なし | docs/logs/CHAT-1101-PRP-04.md |
| 24 | 12a76bd3a | feat: add a Worker that redirects jpml_pros.html to pro/ | 公開の段 | jpml_pros.html を pro/ へ 301 する Worker（workers/pros-redirect/、.assetsignore で配信されない）。ルートは P1 まで無く、入れても動かない。公開の段に置く案（第1弾に入れても見えない） | #641 | scripts/generate_pro_pages.py, scripts/regenerate.py, scripts/tests/test_pro_pages.py, workers/pros-redirect/src/index.mjs, workers/pros-redirect/src/redirect.mjs, workers/pros-redirect/test/redirect.test.mjs, workers/pros-redirect/wrangler.jsonc |
| 25 | 8d641ae97 | chore: regenerate pro/ workers/pros-redirect/data.json via GitHub Actions | 生成物 | 生成物（ワークフローの再生成）。cherry-pick せず、移した先で作り直す | なし | workers/pros-redirect/data.json |
| 26 | 64eb60885 | docs: describe the jpml_pros.html redirect Worker and its setup | 公開の段 | 転送の Worker の文書（pros-redirect-worker.md・redirects.md・cloudflare.md・handover） | #641 | docs/notes/cloudflare.md, docs/notes/pro-pages.md, docs/notes/pros-redirect-worker.md, docs/notes/redirects.md |
| 27 | 61a04d02a | docs: list the redirect Worker note in handover.md | 公開の段 | 転送の Worker の文書（pros-redirect-worker.md・redirects.md・cloudflare.md・handover） | #641 | docs/handover.md |
| 28 | 321af9de2 | docs: log CHAT-1101-PRP-05 progress | ログ | 作業ログ（docs/logs、公開されない）。動かす対象にしない（区分なし） | なし | docs/logs/CHAT-1101-PRP-05.md |
| 29 | 175dfd147 | fix: cache the jpml_pros.html 301 for a day and pin https | 公開の段 | jpml_pros.html を pro/ へ 301 する Worker（workers/pros-redirect/、.assetsignore で配信されない）。ルートは P1 まで無く、入れても動かない。公開の段に置く案（第1弾に入れても見えない） | #641 | scripts/generate_pro_pages.py, scripts/tests/test_pro_pages.py, scripts/tests/test_regenerate.py, workers/pros-redirect/src/index.mjs, workers/pros-redirect/src/redirect.mjs, workers/pros-redirect/test/redirect.test.mjs |
| 30 | f56497307 | docs: note the 301 cache and the pass-through check for the Worker | 公開の段 | 転送の Worker の文書（pros-redirect-worker.md・redirects.md・cloudflare.md・handover） | #641 | docs/notes/cloudflare.md, docs/notes/pros-redirect-worker.md |
| 31 | 15cb64812 | docs: report CHAT-1101-PRP-05 (awaiting decision) | 文書（決定） | docs/decisions/pros.md 等の追記。利用者に見えない。どの段でも可（第1弾に入れる案。cloudflare 側の末尾の追記と衝突しうるが、追記どうしの衝突として解ける） | #641 | docs/decisions/pros.md, docs/logs/CHAT-1101-PRP-05.md |
| 32 | 410409287 | docs: fix a commit reference in the CHAT-1101-PRP-05 log | ログ | 作業ログ（docs/logs、公開されない）。動かす対象にしない（区分なし） | なし | docs/logs/CHAT-1101-PRP-05.md |
| 33 | c86469452 | docs: start CHAT-1101-PRP-06 log | ログ | 作業ログ（docs/logs、公開されない）。動かす対象にしない（区分なし） | なし | docs/logs/CHAT-1101-PRP-06.md |
| 34 | 44ef97575 | docs: mark CHAT-1101-PRP-05 as continued by PRP-06 | ログ | 作業ログ（docs/logs、公開されない）。動かす対象にしない（区分なし） | なし | docs/logs/CHAT-1101-PRP-05.md |
| 35 | 4c159a121 | feat: count the jpml_pros.html Worker redirect in the monthly tally | 公開の段 | 月次の転送の集計に Worker の転送を数える（テスト） | #641 | docs/notes/pros-redirect-worker.md, docs/notes/redirects.md, scripts/tests/test_redirects_inventory.py |
| 36 | 270c1bcca | fix: read only Worker rows the monthly tally uses in the test | 公開の段 | 月次の転送の集計に Worker の転送を数える（テスト） | #641 | scripts/tests/test_redirects_inventory.py |
| 37 | 287bfdf24 | docs: add fixing the provisional date to the post-P1 checks | 公開の段 | 転送の Worker の文書（pros-redirect-worker.md・redirects.md・cloudflare.md・handover） | #641 | docs/notes/pros-redirect-worker.md, docs/notes/redirects.md |
| 38 | 3b3f2152f | docs: report CHAT-1101-PRP-06 (awaiting decision) | 文書（決定） | docs/decisions/pros.md 等の追記。利用者に見えない。どの段でも可（第1弾に入れる案。cloudflare 側の末尾の追記と衝突しうるが、追記どうしの衝突として解ける） | #641 | docs/decisions/pros.md, docs/logs/CHAT-1101-PRP-06.md |
| 39 | 9e0e8d478 | docs: start CHAT-1103-PRP-07 log | ログ | 作業ログ（docs/logs、公開されない）。動かす対象にしない（区分なし） | なし | docs/logs/CHAT-1103-PRP-07.md |
| 40 | 449131465 | docs: mark CHAT-1101-PRP-06 as continued by PRP-07 | ログ | 作業ログ（docs/logs、公開されない）。動かす対象にしない（区分なし） | なし | docs/logs/CHAT-1101-PRP-06.md |
| 41 | b5df430af | feat: add favorites to pro/ and a JSON of every member's plans | 入り済み | pro/ の中の変更（お気に入り・絞り込み・名前の面など）。同じ変更が案A（CHAT-1104-PRP-11 ほか）で cloudflare に入っている。残る差は「未公開」の語のコメント1行だけ（41・52） | なし | assets/pro.js, scripts/generate_pro_pages.py, scripts/tests/test_pro_favorites.py, style.css |
| 42 | 49ce47f55 | docs: describe pro/ favorites and plans.json | 入り済み | pro/ の中の変更（お気に入り・絞り込み・名前の面など）。同じ変更が案A（CHAT-1104-PRP-11 ほか）で cloudflare に入っている。残る差は「未公開」の語のコメント1行だけ（41・52） | なし | docs/new-page-checklist.md, docs/notes/pro-pages.md |
| 43 | 11a549bd3 | chore: regenerate houou/ ouka/ jwrc/ wrcr/ title/ pro/ workers/pros-redirect/data.json via GitHub Actions | 生成物 | 生成物（ワークフローの再生成）。cherry-pick せず、移した先で作り直す | なし | pro/index.html, pro/plans.json, sitemap-pages.xml, sitemap-pro.xml, sitemap-title.xml, houou/race/…×7, pro/<slug>/…×1098, title/masters/…×1, title/pro-queen/…×1, title/shinjinou/…×2, title/shouryu/…×1 |
| 44 | 09d20656c | fix: keep the pro/ filter tab labels on one line at 360px | 入り済み | pro/ の中の変更（お気に入り・絞り込み・名前の面など）。同じ変更が案A（CHAT-1104-PRP-11 ほか）で cloudflare に入っている。残る差は「未公開」の語のコメント1行だけ（41・52） | なし | style.css |
| 45 | 2865fedc4 | docs: log CHAT-1103-PRP-07 progress | ログ | 作業ログ（docs/logs、公開されない）。動かす対象にしない（区分なし） | なし | docs/logs/CHAT-1103-PRP-07.md |
| 46 | a47e15fa9 | fix: refresh pro/ favorites on other-tab changes and back navigation | 入り済み | pro/ の中の変更（お気に入り・絞り込み・名前の面など）。同じ変更が案A（CHAT-1104-PRP-11 ほか）で cloudflare に入っている。残る差は「未公開」の語のコメント1行だけ（41・52） | なし | assets/pro.js |
| 47 | 3793ab8bc | docs: note pro/ favorites refresh, no clear link and tests | 入り済み | pro/ の中の変更（お気に入り・絞り込み・名前の面など）。同じ変更が案A（CHAT-1104-PRP-11 ほか）で cloudflare に入っている。残る差は「未公開」の語のコメント1行だけ（41・52） | なし | docs/notes/pro-pages.md |
| 48 | c79d2a842 | docs: report CHAT-1103-PRP-07 (awaiting decision) | 文書（決定） | docs/decisions/pros.md 等の追記。利用者に見えない。どの段でも可（第1弾に入れる案。cloudflare 側の末尾の追記と衝突しうるが、追記どうしの衝突として解ける） | #641 | docs/decisions/pros.md, docs/logs/CHAT-1103-PRP-07.md |
| 49 | 295716eb2 | docs: start CHAT-1104-PRP-08 log | ログ | 作業ログ（docs/logs、公開されない）。動かす対象にしない（区分なし） | なし | docs/logs/CHAT-1104-PRP-08.md |
| 50 | 01ef6c8f5 | docs: mark CHAT-1103-PRP-07 as continued by PRP-08 | ログ | 作業ログ（docs/logs、公開されない）。動かす対象にしない（区分なし） | なし | docs/logs/CHAT-1103-PRP-07.md |
| 51 | 6043e78de | feat: simplify the pro/ player name panel and live headings | 入り済み | pro/ の中の変更（お気に入り・絞り込み・名前の面など）。同じ変更が案A（CHAT-1104-PRP-11 ほか）で cloudflare に入っている。残る差は「未公開」の語のコメント1行だけ（41・52） | なし | scripts/generate_pro_pages.py, scripts/tests/test_pro_pages.py, style.css |
| 52 | fef3ec598 | feat: multi-select filter sheet with six equal tabs on pro/ | 入り済み | pro/ の中の変更（お気に入り・絞り込み・名前の面など）。同じ変更が案A（CHAT-1104-PRP-11 ほか）で cloudflare に入っている。残る差は「未公開」の語のコメント1行だけ（41・52） | なし | assets/pro.js, scripts/generate_pro_pages.py, scripts/tests/test_pro_favorites.py, scripts/tests/test_pro_filter.py, style.css |
| 53 | dd2d672da | docs: describe the PRP-08 name panel and filter sheet in pro-pages | 入り済み | pro/ の中の変更（お気に入り・絞り込み・名前の面など）。同じ変更が案A（CHAT-1104-PRP-11 ほか）で cloudflare に入っている。残る差は「未公開」の語のコメント1行だけ（41・52） | なし | docs/notes/pro-pages.md |
| 54 | cb776ad99 | chore: regenerate pro/ workers/pros-redirect/data.json via GitHub Actions | 生成物 | 生成物（ワークフローの再生成）。cherry-pick せず、移した先で作り直す | なし | pro/index.html, pro/plans.json, sitemap-pro.xml, pro/<slug>/…×1098 |
| 55 | 0e8840109 | fix: drop the default あ row when another pro/ facet is picked | 入り済み | pro/ の中の変更（お気に入り・絞り込み・名前の面など）。同じ変更が案A（CHAT-1104-PRP-11 ほか）で cloudflare に入っている。残る差は「未公開」の語のコメント1行だけ（41・52） | なし | assets/pro.js, scripts/generate_pro_pages.py, scripts/tests/test_pro_filter.py |
| 56 | 53bd73f74 | fix: keep the default あ when a pressed すべて is pressed again | 入り済み | pro/ の中の変更（お気に入り・絞り込み・名前の面など）。同じ変更が案A（CHAT-1104-PRP-11 ほか）で cloudflare に入っている。残る差は「未公開」の語のコメント1行だけ（41・52） | なし | assets/pro.js, scripts/tests/test_pro_filter.py |
| 57 | 172b7595c | docs: report CHAT-1104-PRP-08 (awaiting decision) | 文書（決定） | docs/decisions/pros.md 等の追記。利用者に見えない。どの段でも可（第1弾に入れる案。cloudflare 側の末尾の追記と衝突しうるが、追記どうしの衝突として解ける） | #641 | docs/decisions/pros.md, docs/logs/CHAT-1104-PRP-08.md |
| 58 | 3cc4a8a83 | docs: log the CHAT-1104-PRP-08 preview check | ログ | 作業ログ（docs/logs、公開されない）。動かす対象にしない（区分なし） | なし | docs/logs/CHAT-1104-PRP-08.md |
| 59 | 574996d06 | docs: start log for CHAT-1104-PRP-09 | ログ | 作業ログ（docs/logs、公開されない）。動かす対象にしない（区分なし） | なし | docs/logs/CHAT-1104-PRP-09.md |
| 60 | 0fda44f38 | docs: mark CHAT-1104-PRP-08 as continued by PRP-09 | ログ | 作業ログ（docs/logs、公開されない）。動かす対象にしない（区分なし） | なし | docs/logs/CHAT-1104-PRP-08.md |
| 61 | 5c8ff1340 | feat: show every pro/ member by default and one live link | 入り済み | pro/ の中の変更（お気に入り・絞り込み・名前の面など）。同じ変更が案A（CHAT-1104-PRP-11 ほか）で cloudflare に入っている。残る差は「未公開」の語のコメント1行だけ（41・52） | なし | assets/pro.js, scripts/generate_pro_pages.py, scripts/tests/test_pro_filter.py, scripts/tests/test_pro_pages.py, style.css |
| 62 | eb6c692c3 | docs: describe the all-members default and one live link in pro-pages | 入り済み | pro/ の中の変更（お気に入り・絞り込み・名前の面など）。同じ変更が案A（CHAT-1104-PRP-11 ほか）で cloudflare に入っている。残る差は「未公開」の語のコメント1行だけ（41・52） | なし | docs/notes/pro-pages.md |
| 63 | a92251c09 | chore: regenerate pro/ workers/pros-redirect/data.json via GitHub Actions | 生成物 | 生成物（ワークフローの再生成）。cherry-pick せず、移した先で作り直す | なし | pro/index.html, pro/<slug>/…×94 |
| 64 | 85528bba7 | docs: fix the ★ wording in the pro/ CSS comment and notes | 入り済み | pro/ の中の変更（お気に入り・絞り込み・名前の面など）。同じ変更が案A（CHAT-1104-PRP-11 ほか）で cloudflare に入っている。残る差は「未公開」の語のコメント1行だけ（41・52） | なし | docs/notes/pro-pages.md, style.css |
| 65 | dee05fd34 | docs: report CHAT-1104-PRP-09 (awaiting decision) | 文書（決定） | docs/decisions/pros.md 等の追記。利用者に見えない。どの段でも可（第1弾に入れる案。cloudflare 側の末尾の追記と衝突しうるが、追記どうしの衝突として解ける） | #641 | docs/decisions/pros.md, docs/logs/CHAT-1104-PRP-09.md |
| 66 | 254353ae7 | docs: start log for CHAT-1104-PRP-10 | ログ | 作業ログ（docs/logs、公開されない）。動かす対象にしない（区分なし） | なし | docs/logs/CHAT-1104-PRP-10.md |
| 67 | c138bf9f3 | docs: mark CHAT-1104-PRP-09 as continued by PRP-10 | ログ | 作業ログ（docs/logs、公開されない）。動かす対象にしない（区分なし） | なし | docs/logs/CHAT-1104-PRP-09.md |
| 68 | 7da98bb91 | feat: drop a leftover ?all=1 from the pro/ address bar | 入り済み | pro/ の中の変更（お気に入り・絞り込み・名前の面など）。同じ変更が案A（CHAT-1104-PRP-11 ほか）で cloudflare に入っている。残る差は「未公開」の語のコメント1行だけ（41・52） | なし | assets/pro.js, scripts/tests/test_pro_filter.py |
| 69 | c88fdc157 | docs: note the ?all=1 rewrite and the TTL merge order in pro-pages | 文書（決定） | pro-pages.md の1〜2行（TTL のマージの順の注記）。見えない。第1弾に入れる案 | #641 | docs/notes/pro-pages.md |
| 70 | f8db425b7 | docs: move the pro/ publish-merge note away from the file end | 文書（決定） | pro-pages.md の1〜2行（TTL のマージの順の注記）。見えない。第1弾に入れる案 | #641 | docs/notes/pro-pages.md |
| 71 | af08e56eb | docs: spell out the TTL merge steps and fix the ?all=1 comment | 入り済み | pro/ の中の変更（お気に入り・絞り込み・名前の面など）。同じ変更が案A（CHAT-1104-PRP-11 ほか）で cloudflare に入っている。残る差は「未公開」の語のコメント1行だけ（41・52） | なし | assets/pro.js, docs/notes/pro-pages.md, scripts/tests/test_pro_filter.py |
| 72 | caa7bb114 | docs: report CHAT-1104-PRP-10 (awaiting decision) | 文書（決定） | docs/decisions/pros.md 等の追記。利用者に見えない。どの段でも可（第1弾に入れる案。cloudflare 側の末尾の追記と衝突しうるが、追記どうしの衝突として解ける） | #641 | docs/decisions/pros.md, docs/logs/CHAT-1104-PRP-10.md |
| 73 | 44e86cbb9 | docs: mark CHAT-1104-PRP-10 as continued by PRP-11 | ログ | 作業ログ（docs/logs、公開されない）。動かす対象にしない（区分なし） | なし | docs/logs/CHAT-1104-PRP-10.md |
| 74 | cc64d58a2 | docs: start log for CHAT-1104-PRP-14 | ログ | 作業ログ（docs/logs、公開されない）。動かす対象にしない（区分なし） | なし | docs/logs/CHAT-1104-PRP-14.md |
| 75 | 9dd5f0660 | docs: log the merge resolutions for CHAT-1104-PRP-14 | ログ | 作業ログ（docs/logs、公開されない）。動かす対象にしない（区分なし） | なし | docs/logs/CHAT-1104-PRP-14.md |
| 76 | 76094afde | chore: regenerate houou/ ouka/ jwrc/ wrcr/ title/ pro/ workers/pros-redirect/data.json via GitHub Actions | 生成物 | 生成物（ワークフローの再生成）。cherry-pick せず、移した先で作り直す | なし | pro/index.html, title/gpmax/…×16, title/houou/…×40, title/joryu-nihon-series/…×11, title/judan/…×40, title/jwrc-r/…×7, title/jwrc/…×19, title/kouryu/…×4, title/masters/…×22, title/nihon-series/…×11, title/oui/…×37, title/ouka/…×20, title/ourai/…×12, title/pro-queen/…×24, title/ranwa/…×6, title/shinjinou/…×32, title/shouryu/…×2, title/tatsujin/…×3, title/teiou/…×5, title/wakajishi/…×12, title/wrc/…×4 |
| 77 | fc4165b9e | docs: list only the remaining publishing steps in pro-pages | 公開の段 | pro-pages.md の「公開の段」の一覧 | #641 | docs/notes/pro-pages.md |
| 78 | 9a677b95a | docs: repair the CHAT-1104-PRP-13 log split by a heading search | ログ | 作業ログ（docs/logs、公開されない）。動かす対象にしない（区分なし） | なし | docs/logs/CHAT-1104-PRP-13.md |
| 79 | 83a2d2ad6 | docs: repair and extend the CHAT-1104-PRP-14 log | ログ | 作業ログ（docs/logs、公開されない）。動かす対象にしない（区分なし） | なし | docs/logs/CHAT-1104-PRP-14.md |
| 80 | 82b8e6e88 | docs: fix stale title/ references and list the pro/ publish tests | 公開の段 | title/ の決勝メンバーの行き先の文書と generate_title_pages.py のコメント | #641 | docs/decisions/pros.md, docs/notes/pro-pages.md, docs/notes/title-pages.md, scripts/generate_title_pages.py |
| 81 | 04c5d480c | docs: report CHAT-1104-PRP-14 (awaiting decision) | 文書（決定） | docs/decisions/pros.md 等の追記。利用者に見えない。どの段でも可（第1弾に入れる案。cloudflare 側の末尾の追記と衝突しうるが、追記どうしの衝突として解ける） | #641 | docs/decisions/pros.md, docs/logs/CHAT-1104-PRP-14.md |
| 82 | 7483688d2 | docs: start log for CHAT-1104-PRP-18 | ログ | 作業ログ（docs/logs、公開されない）。動かす対象にしない（区分なし） | なし | docs/logs/CHAT-1104-PRP-18.md |
| 83 | 2f61c55da | docs: mark CHAT-1104-PRP-14 as continued by PRP-18 | ログ | 作業ログ（docs/logs、公開されない）。動かす対象にしない（区分なし） | なし | docs/logs/CHAT-1104-PRP-14.md |
| 84 | 9df8ea0cf | chore: list sitemap-live.xml next to sitemap-pro.xml and refresh llms.txt | 公開の段 | regenerate-sitemap.yml の確かめの一覧に sitemap-pro.xml（ほかに sitemap-mtsuku・exam・live の3つも同じ行で入る。この3つは公開に固有でなく、行の中で混ざる）・sitemap-lastmod.md・llms.txt | #641 | .github/workflows/regenerate-sitemap.yml, docs/notes/sitemap-lastmod.md, llms.txt |
| 85 | 842acb907 | chore: regenerate houou/ ouka/ jwrc/ wrcr/ title/ pro/ workers/pros-redirect/data.json via GitHub Actions | 生成物 | 生成物（ワークフローの再生成）。cherry-pick せず、移した先で作り直す | なし | pro/index.html, houou/race/…×5, ouka/race/…×3, title/gpmax/…×8, title/houou/…×24, title/judan/…×33, title/jwrc-r/…×1, title/jwrc/…×6, title/masters/…×17, title/nihon-series/…×1, title/oui/…×31, title/ouka/…×9, title/ourai/…×2, title/pro-queen/…×15, title/ranwa/…×2, title/shinjinou/…×28, title/shouryu/…×1, title/tatsujin/…×3, title/teiou/…×3, title/wakajishi/…×4, title/wrc/…×4 |
| 86 | e414a1b93 | docs: bring the pro/ publish-merge list up to PRP-18 | 差分なし | pro-pages.md。後の書き換えで差分が残らない | なし | docs/notes/pro-pages.md |
| 87 | 9e3528be8 | docs: log progress for CHAT-1104-PRP-18 | ログ | 作業ログ（docs/logs、公開されない）。動かす対象にしない（区分なし） | なし | docs/logs/CHAT-1104-PRP-18.md |
| 88 | dbdec0117 | docs: fix review notes on title/ rows, houou_ask.js and sitemap lists | 公開の段 | regenerate-page.yml・update_sitemap_lastmod.py のコメントと文書（sitemap-pro.xml） | #641 | .github/workflows/regenerate-page.yml, docs/notes/pro-pages.md, docs/notes/static-generation.md, docs/notes/title-pages.md, scripts/update_sitemap_lastmod.py |
| 89 | f99f85741 | docs: report CHAT-1104-PRP-18 (awaiting decision) | ログ | 作業ログ（docs/logs、公開されない）。動かす対象にしない（区分なし） | なし | docs/logs/CHAT-1104-PRP-18.md |
| 90 | c46428f54 | docs: start log for CHAT-1104-PRP-19 | ログ | 作業ログ（docs/logs、公開されない）。動かす対象にしない（区分なし） | なし | docs/logs/CHAT-1104-PRP-19.md |
| 91 | f6700f374 | docs: mark CHAT-1104-PRP-18 as continued by PRP-19 | ログ | 作業ログ（docs/logs、公開されない）。動かす対象にしない（区分なし） | なし | docs/logs/CHAT-1104-PRP-18.md |
| 92 | dd9137778 | feat: link public player cards and photos to pro/ pages | 公開の段 | live/ の選手のカード・成績ページの名前の面の写真・帰り道の写真から pro/ へ（build_player_card()・playerPhoto()・renderPlayer()・with_pro_slugs()）。llms.txt の1行 | #641・#644・#195 | assets/league.js, assets/saikyo.js, llms.txt, scripts/generate_houou_pages.py, scripts/generate_live_pages.py, scripts/generate_saikyo_pages.py, scripts/generate_video_wayhome.py, scripts/generate_wayhome_episodes.py, scripts/lib/wayhome.py, scripts/tests/test_houou_pages.py, scripts/tests/test_live_pages.py, scripts/tests/test_saikyo_menu.py, scripts/tests/test_wayhome_player_links.py |
| 93 | 1f1d32774 | chore: regenerate live/ _redirects data/live_pages.json data/live_thumbs.json sitemap-live.xml houou/ ouka/ jwrc/ wrcr/ saikyo/ wayhome/index.html wayhome/ pro/ workers/pros-redirect/data.json via GitHub Actions | 生成物 | 生成物（ワークフローの再生成）。cherry-pick せず、移した先で作り直す | なし | sitemap-wayhome.xml, wayhome/0OPca1Bl5xk.html, wayhome/0R4-myf-D2g.html, wayhome/2Bn3SktouP4.html, wayhome/6WAPjcxT78A.html, wayhome/6yiTh0oGwjo.html, wayhome/76OsWTSSnso.html, wayhome/8w7SW0XgX64.html, wayhome/9drvti0iySM.html, wayhome/AvqcVlrwU4g.html, wayhome/E_R3Kj0cuno.html, wayhome/FrZWVou_Z6g.html, wayhome/GjzVKdJ5jSM.html, wayhome/MpdXIrcVPlo.html, wayhome/NzbQhNLRS-c.html, wayhome/O0D8Dz7Kqpo.html, wayhome/OkKAh8yP8Uk.html, wayhome/OoK3O2BCm8M.html, wayhome/PPtNFoOwtyc.html, wayhome/RVXat9zRycQ.html, wayhome/S4m-_ZTP52I.html, wayhome/T286EG9Kv-4.html, wayhome/UtxpVoWy2GY.html, wayhome/WDRBtJJME7I.html, wayhome/WztsfHBisUM.html, wayhome/Yjp_PKHvldw.html, wayhome/aNSsJicbMlM.html, wayhome/atD2e-NgnKw.html, wayhome/d8N1SwtQtZU.html, wayhome/dxkS1JZW-U0.html, wayhome/e0BTqZbxB_A.html, wayhome/fQnv5PivP30.html, wayhome/index.html, wayhome/kf3RaFtz8o8.html, wayhome/lPYh4hrZe50.html, wayhome/lrIjJzddSGQ.html, wayhome/m8OoOeMOWNc.html, wayhome/mj3hZ_udzKM.html, wayhome/neHYj-A9Z7c.html, wayhome/scmXoh6zpKY.html, wayhome/tXbbwFA-bjg.html, wayhome/uzYFufi6liQ.html, wayhome/vVin6qbFY8s.html, wayhome/xLdmYKsyd_4.html, wayhome/yVTZqwKpLBY.html, houou/results/…×715, jwrc/results/…×324, live/champions-league/…×2, live/gpmax/…×168, live/houou/…×4, live/housho/…×4, live/joryu-nihon-series/…×1, live/judan/…×90, live/jwrc-r/…×47, live/jwrc/…×93, live/kouryu/…×5, live/masters/…×36, live/nihon-series/…×1, live/oui/…×16, live/ouka/…×9, live/ourai/…×81, live/pro-queen/…×79, live/ranwa/…×42, live/shinjinou/…×9, live/shouryu/…×5, live/tatsujin/…×6, live/teiou/…×2, live/wakajishi/…×67, live/wrc/…×2, ouka/results/…×178, saikyo/players/…×1, wrcr/results/…×191 |
| 94 | df5b4ee60 | docs: record PRP-19 links in pro-pages and the decisions | 文書（決定） | docs/decisions/pros.md 等の追記。利用者に見えない。どの段でも可（第1弾に入れる案。cloudflare 側の末尾の追記と衝突しうるが、追記どうしの衝突として解ける） | #641 | docs/decisions/pros.md, docs/notes/pro-pages.md |
| 95 | c6b010e4c | docs: log progress for CHAT-1104-PRP-19 | ログ | 作業ログ（docs/logs、公開されない）。動かす対象にしない（区分なし） | なし | docs/logs/CHAT-1104-PRP-19.md |
| 96 | 24ed5ee9b | fix: keep wayhome name-only for players without an X ID | 公開の段 | 帰り道の X の ID の無い選手の名前・ヒーローの名前を pro/ へ | #195 | scripts/lib/wayhome.py, scripts/tests/test_live_pages.py, scripts/tests/test_wayhome_player_links.py |
| 97 | 960f98c4d | chore: regenerate wayhome/index.html wayhome/ via GitHub Actions | 生成物 | 生成物（ワークフローの再生成）。cherry-pick せず、移した先で作り直す | なし | wayhome/O0D8Dz7Kqpo.html, wayhome/aNSsJicbMlM.html, wayhome/index.html |
| 98 | 06f7dceb4 | docs: report CHAT-1104-PRP-19 (awaiting decision) | ログ | 作業ログ（docs/logs、公開されない）。動かす対象にしない（区分なし） | なし | docs/logs/CHAT-1104-PRP-19.md |
| 99 | 1b4884189 | docs: start log for CHAT-1104-PRP-20 | ログ | 作業ログ（docs/logs、公開されない）。動かす対象にしない（区分なし） | なし | docs/logs/CHAT-1104-PRP-20.md |
| 100 | ebe43d263 | docs: mark CHAT-1104-PRP-19 as continued by PRP-20 | ログ | 作業ログ（docs/logs、公開されない）。動かす対象にしない（区分なし） | なし | docs/logs/CHAT-1104-PRP-19.md |
| 101 | 519bb46d0 | feat: link wayhome hero name to pro page when no X ID | 公開の段 | 帰り道の X の ID の無い選手の名前・ヒーローの名前を pro/ へ | #195 | scripts/generate_video_wayhome.py, scripts/generate_wayhome_episodes.py, scripts/lib/wayhome.py, scripts/tests/test_wayhome_links.py, scripts/tests/test_wayhome_player_links.py |
| 102 | ab90d6721 | chore: regenerate wayhome/index.html wayhome/ via GitHub Actions | 生成物 | 生成物（ワークフローの再生成）。cherry-pick せず、移した先で作り直す | なし | wayhome/O0D8Dz7Kqpo.html, wayhome/aNSsJicbMlM.html, wayhome/index.html |
| 103 | b727e7aa9 | test: align blank lines around HeroNameLinkTest | 公開の段 | 帰り道の X の ID の無い選手の名前・ヒーローの名前を pro/ へ | #195 | scripts/tests/test_wayhome_links.py |
| 104 | 8ad7c5dfa | docs: report CHAT-1104-PRP-20 (awaiting decision) | 文書（決定） | docs/decisions/pros.md 等の追記。利用者に見えない。どの段でも可（第1弾に入れる案。cloudflare 側の末尾の追記と衝突しうるが、追記どうしの衝突として解ける） | #641 | docs/decisions/pros.md, docs/logs/CHAT-1104-PRP-20.md |
| 105 | 331558a52 | docs: start log for CHAT-1201-PRP-37 | ログ | 作業ログ（docs/logs、公開されない）。動かす対象にしない（区分なし） | なし | docs/logs/CHAT-1104-PRP-20.md, docs/logs/CHAT-1201-PRP-37.md |
| 106 | c58c048f0 | feat: link member photos on result pages to pro/ and note O13 limits | 公開の段 | 成績ページの写真の押したときの反応の検査・O13 の簡略化のコメント | #644 | .github/workflows/regenerate-page.yml, scripts/lib/pro_search.py, scripts/tests/test_houou_pages.py |
| 107 | 23669f6b2 | docs: record the PRP-37 merge resolution and update pro-pages publish list | 公開の段 | pro-pages.md・static-generation.md の「公開した」書き方と lib/pro_search.py のコメント | #641 | docs/logs/CHAT-1201-PRP-37.md, docs/notes/pro-pages.md |
| 108 | 21b24c56d | chore: regenerate workers/ask/data.json workers/ask/data-jwrc.json workers/ask/data-ouka.json workers/ask/data-saikyo.json workers/ask/data-wrcr.json exam/index.html exam/ houou/ jpml_pros.html jwrc/ live/ _redirects data/live_pages.json data/live_thumbs.json sitemap-live.xml log/ mtsuku/index.html mtsuku/ ouka/ resource_dictionary.html dic/ resource_efficiency.html rh_results.html rh_results_detail.html r/ saikyo_mens.html saikyo/ study/index.html study/ title/ wayhome/index.html wayhome/ wrcr/ pro/ workers/pros-redirect/data.json workers/ask/data-schedule.json top/ via GitHub Actions | 生成物 | 生成物（ワークフローの再生成）。cherry-pick せず、移した先で作り直す | なし | data/live_pages.json, data/live_thumbs.json, live/index.html, sitemap-live.xml, sitemap-pages.xml, sitemap-pro.xml, sitemap-saikyo.xml, sitemap-title.xml, sitemap-wayhome.xml, wayhome/PPtNFoOwtyc.html, wayhome/bD_I1lc9uZE.html, wayhome/index.html, wayhome/lrIjJzddSGQ.html, wayhome/sAx65O6q8x4.html, workers/pros-redirect/data.json, houou/race/…×61, houou/results/…×715, jwrc/race/…×17, jwrc/results/…×324, live/gpmax/…×63, live/houou/…×4, live/housho/…×4, live/joryu-nihon-series/…×61, live/judan/…×27, live/jwrc-r/…×41, live/jwrc/…×47, live/kouryu/…×18, live/masters/…×16, live/nihon-series/…×62, live/oui/…×11, live/ouka/…×2, live/ourai/…×45, live/pro-queen/…×16, live/ranwa/…×26, live/shinjinou/…×5, live/shouryu/…×2, live/tatsujin/…×38, live/teiou/…×10, live/wakajishi/…×39, live/wrc/…×12, ouka/race/…×12, ouka/results/…×178, pro/<slug>/…×850, saikyo/players/…×1, title/gpmax/…×5, title/houou/…×8, title/housho/…×1, title/judan/…×2, title/jwrc/…×4, title/kouryu/…×1, title/masters/…×2, title/oui/…×4, title/pro-queen/…×1, title/ranwa/…×1, title/shinjinou/…×2, title/shouryu/…×1, title/tatsujin/…×1, title/teiou/…×1, title/wrc/…×2, wrcr/race/…×7, wrcr/results/…×191 |
| 109 | a5d53928b | docs: record CHAT-1201-PRP-37 decisions | 文書（決定） | docs/decisions/pros.md 等の追記。利用者に見えない。どの段でも可（第1弾に入れる案。cloudflare 側の末尾の追記と衝突しうるが、追記どうしの衝突として解ける） | #641 | docs/decisions/pros.md |
| 110 | 94e55cb35 | docs: describe pro/ as published and fix O13 and saikyo notes | 公開の段 | pro-pages.md・static-generation.md の「公開した」書き方と lib/pro_search.py のコメント | #641 | docs/notes/static-generation.md, scripts/generate_saikyo_pages.py, scripts/lib/pro_search.py |
| 111 | 27bd53cb8 | chore: regenerate live/ _redirects data/live_pages.json data/live_thumbs.json sitemap-live.xml pro/ workers/pros-redirect/data.json via GitHub Actions | 生成物 | 生成物（ワークフローの再生成）。cherry-pick せず、移した先で作り直す | なし | live/wrc/…×1 |
| 112 | d10f9fb0d | docs: report CHAT-1201-PRP-37 (preview, awaiting decision) | ログ | 作業ログ（docs/logs、公開されない）。動かす対象にしない（区分なし） | なし | docs/logs/CHAT-1201-PRP-37.md |
| 113 | 8cb84b846 | docs: fix wording in CHAT-1201-PRP-37 log | ログ | 作業ログ（docs/logs、公開されない）。動かす対象にしない（区分なし） | なし | docs/logs/CHAT-1201-PRP-37.md |
| 114 | d42c18fa8 | docs: start log for CHAT-1201-PRP-38 | ログ | 作業ログ（docs/logs、公開されない）。動かす対象にしない（区分なし） | なし | docs/logs/CHAT-1201-PRP-37.md, docs/logs/CHAT-1201-PRP-38.md |
| 115 | af695c10d | chore: try a trailing-slash 301 rule for pro/ (preview check, L16) | 差分なし | _redirects の試しの1行と戻し。差分なし | なし | _redirects |
| 116 | d99741399 | Revert the trial trailing-slash 301 rule for pro/ | 差分なし | _redirects の試しの1行と戻し。差分なし | なし | _redirects |
| 117 | 2933f41e0 | docs: write the pro/ publish-day steps (O11, E8, E11, E12, L16) | 公開の段 | 公開の日の手順（pro-pages.md・pros-redirect-worker.md） | #641 | docs/notes/pro-pages.md, docs/notes/pros-redirect-worker.md |
| 118 | f048d18ae | docs: record CHAT-1201-PRP-38 progress (L16 check, issue candidates) | ログ | 作業ログ（docs/logs、公開されない）。動かす対象にしない（区分なし） | なし | docs/logs/CHAT-1201-PRP-38.md |
| 119 | 59e09cd49 | docs: address PRP-38 review (dedupe Spend limits, drop stale items) | 公開の段 | 公開の日の手順（pro-pages.md・pros-redirect-worker.md） | #641 | docs/decisions/pros.md, docs/notes/pro-pages.md, docs/notes/pros-redirect-worker.md |
| 120 | 04d3c1a58 | docs: report CHAT-1201-PRP-38 (preview, awaiting decision) | ログ | 作業ログ（docs/logs、公開されない）。動かす対象にしない（区分なし） | なし | docs/logs/CHAT-1201-PRP-38.md |
| 121 | db30c0cca | docs: start log for CHAT-1201-PRP-39 | ログ | 作業ログ（docs/logs、公開されない）。動かす対象にしない（区分なし） | なし | docs/logs/CHAT-1201-PRP-39.md |
| 122 | 2fbbeff94 | feat: read rank and gender for pro/ players and report their counts | 第1弾 | 段位・性別を名簿から読み、個別ページにチップを出す。pro/ の中だけ | #405 | scripts/generate_pro_pages.py |
| 123 | 5bc436abe | feat: show rank and gender chips on pro/ player pages | 第1弾 | 段位・性別を名簿から読み、個別ページにチップを出す。pro/ の中だけ | #405 | assets/pro.js, scripts/generate_pro_pages.py, scripts/tests/test_pro_filter.py, scripts/tests/test_pro_pages.py, style.css |
| 124 | 53cec67f8 | chore: regenerate pro/ workers/pros-redirect/data.json via GitHub Actions | 生成物 | 生成物（ワークフローの再生成）。cherry-pick せず、移した先で作り直す | なし | pro/index.html, pro/plans.json, pro/<slug>/…×1098 |
| 125 | aa262bff3 | docs: record CHAT-1201-PRP-39 decisions and the rank/gender chips | 第1弾 | 段位・性別の文書・決定 | #405 | docs/decisions/pros.md, docs/logs/CHAT-1201-PRP-38.md, docs/notes/pro-pages.md |
| 126 | 26c704200 | docs: mention rank and gender wherever the birthday facet is described | 第1弾 | 段位・性別の文書・決定 | #405 | docs/new-page-checklist.md, docs/notes/pro-pages.md, scripts/generate_pro_pages.py |
| 127 | d3e4f865f | docs: report CHAT-1201-PRP-39 (preview, awaiting decision) | ログ | 作業ログ（docs/logs、公開されない）。動かす対象にしない（区分なし） | なし | docs/logs/CHAT-1201-PRP-39.md |
| 128 | 263514c2d | docs: start log for CHAT-1201-PRP-41 | ログ | 作業ログ（docs/logs、公開されない）。動かす対象にしない（区分なし） | なし | docs/logs/CHAT-1201-PRP-39.md, docs/logs/CHAT-1201-PRP-41.md |
| 129 | cf6f3f215 | feat: drop SNS icons from the five contests' player name faces | 公開の段 | 5大会の個人成績の名前の面から SNS のアイコンを外す。公開中の成績ページで見える。写真から pro/ へ行ける（92）ことを前提にした決定なので、92 と同じ段 | #644 | assets/league.js, assets/saikyo.js, scripts/generate_houou_pages.py, scripts/generate_saikyo_pages.py, scripts/lib/results.py, scripts/tests/test_canonical.py, scripts/tests/test_hidden_pros.py, scripts/tests/test_houou_pages.py, scripts/tests/test_saikyo_check.py, scripts/tests/test_saikyo_menu.py, scripts/tests/test_saikyo_vs.py, style.css |
| 130 | 277a81bfc | chore: regenerate houou/ ouka/ jwrc/ wrcr/ saikyo/ title/ via GitHub Actions | 生成物 | 生成物（ワークフローの再生成）。cherry-pick せず、移した先で作り直す | なし | houou/players/…×1, houou/results/…×715, jwrc/players/…×1, jwrc/results/…×324, ouka/players/…×1, ouka/results/…×178, saikyo/players/…×1, title/gpmax/…×5, title/judan/…×8, title/jwrc/…×1, title/masters/…×2, title/oui/…×2, title/pro-queen/…×4, wrcr/players/…×1, wrcr/results/…×191 |
| 131 | f9a506125 | docs: record CHAT-1201-PRP-41 decisions (SNS icons removed from result pages) | 文書（決定） | docs/decisions/pros.md 等の追記。利用者に見えない。どの段でも可（第1弾に入れる案。cloudflare 側の末尾の追記と衝突しうるが、追記どうしの衝突として解ける） | #641 | docs/decisions/houou.md, docs/decisions/pros.md, docs/decisions/saikyo.md |
| 132 | 6d6a79169 | docs: stop describing SNS icons on the result pages' name faces | 公開の段 | 129 の文書・テスト | #644 | docs/notes/houou-top.md, docs/notes/pro-pages.md, docs/notes/saikyo-page-design.md, scripts/tests/test_houou_pages.py, scripts/tests/test_saikyo_vs.py |
| 133 | bb41b91e8 | docs: report CHAT-1201-PRP-41 (sticky header stopped, SNS icons removed) | ログ | 作業ログ（docs/logs、公開されない）。動かす対象にしない（区分なし） | なし | docs/logs/CHAT-1201-PRP-41.md |
| 134 | a27765158 | docs: start log for CHAT-1201-PRP-42 | ログ | 作業ログ（docs/logs、公開されない）。動かす対象にしない（区分なし） | なし | docs/logs/CHAT-1201-PRP-41.md, docs/logs/CHAT-1201-PRP-42.md |
| 135 | 78eaf88a7 | feat: keep the pro/ top table header visible while scrolling | 第1弾 | pro/ のトップの表の見出しを上端に残す・区切りの線（style.css）。Safari の透けと二重線は受け入れ済み（PRP-48 の節） | #641 | style.css |
| 136 | 15d86ce4b | fix: keep overflow hidden as the fallback for browsers without clip | 第1弾 | pro/ のトップの表の見出しを上端に残す・区切りの線（style.css）。Safari の透けと二重線は受け入れ済み（PRP-48 の節） | #641 | style.css |
| 137 | 8cb53b1b9 | docs: report CHAT-1201-PRP-42 (preview, awaiting decision) | 文書（決定） | docs/decisions/pros.md 等の追記。利用者に見えない。どの段でも可（第1弾に入れる案。cloudflare 側の末尾の追記と衝突しうるが、追記どうしの衝突として解ける） | #641 | docs/decisions/pros.md, docs/logs/CHAT-1201-PRP-42.md |
| 138 | 6cbffafe6 | docs: start log for CHAT-1201-PRP-43 | ログ | 作業ログ（docs/logs、公開されない）。動かす対象にしない（区分なし） | なし | docs/logs/CHAT-1201-PRP-42.md, docs/logs/CHAT-1201-PRP-43.md |
| 139 | 782d5127e | feat: draw a divider under the sticky pro/ table header | 第1弾 | pro/ のトップの表の見出しを上端に残す・区切りの線（style.css）。Safari の透けと二重線は受け入れ済み（PRP-48 の節） | #641 | style.css |
| 140 | 40f54ee22 | docs: report CHAT-1201-PRP-43 (preview, awaiting decision) | 文書（決定） | docs/decisions/pros.md 等の追記。利用者に見えない。どの段でも可（第1弾に入れる案。cloudflare 側の末尾の追記と衝突しうるが、追記どうしの衝突として解ける） | #641 | docs/decisions/pros.md, docs/logs/CHAT-1201-PRP-43.md |
| 141 | 542731901 | docs: start log for CHAT-1201-PRP-44 | ログ | 作業ログ（docs/logs、公開されない）。動かす対象にしない（区分なし） | なし | docs/logs/CHAT-1201-PRP-43.md, docs/logs/CHAT-1201-PRP-44.md |
| 142 | 1f57d9cec | docs: report CHAT-1201-PRP-44 (cause unverified, awaiting decision) | 文書（決定） | docs/decisions/pros.md 等の追記。利用者に見えない。どの段でも可（第1弾に入れる案。cloudflare 側の末尾の追記と衝突しうるが、追記どうしの衝突として解ける） | #641 | docs/decisions/pros.md, docs/logs/CHAT-1201-PRP-44.md |
| 143 | 6356d1775 | docs: start log for CHAT-1202-PRP-45 | ログ | 作業ログ（docs/logs、公開されない）。動かす対象にしない（区分なし） | なし | docs/logs/CHAT-1202-PRP-45.md |
| 144 | 62f151302 | docs: mark CHAT-1201-PRP-44 as continued by PRP-45 | ログ | 作業ログ（docs/logs、公開されない）。動かす対象にしない（区分なし） | なし | docs/logs/CHAT-1201-PRP-44.md |
| 145 | fe8bd647c | feat: point AI search cards to pro/ and answer for all members | 公開の段 | AI 検索の選手のカードを pro/ へ・在籍者の全員の名簿（members）・llms.txt の AI 検索の句。mj-ask はマージで本番に出る | #641・#654 | docs/notes/ask-worker.md, docs/notes/pro-pages.md, llms.txt, scripts/generate_ask_data_schedule.py, scripts/lib/pro_search.py, scripts/tests/test_ask_data_schedule.py, workers/ask/data-schedule.json, workers/ask/src/ask.mjs, workers/ask/src/query.mjs, workers/ask/test/members.test.mjs, workers/ask/test/schedule.test.mjs |
| 146 | d3c5c138c | chore: regenerate houou/ ouka/ saikyo/ title/ pro/ workers/pros-redirect/data.json workers/ask/data-schedule.json via GitHub Actions | 生成物 | 生成物（ワークフローの再生成）。cherry-pick せず、移した先で作り直す | なし | pro/index.html, sitemap-pro.xml, houou/race/…×6, houou/results/…×2, ouka/results/…×1, saikyo/players/…×1, title/pro-queen/…×1 |
| 147 | ffffafdb3 | fix: keep record holders' partial names out of the member answer | 公開の段 | AI 検索の在籍者の答えの直し（ask.mjs）。145 に依存 | #654 | workers/ask/src/ask.mjs, workers/ask/test/members.test.mjs |
| 148 | a84986e11（レビュー未済） | fix: answer from members only on an exact written name | 公開の段 | AI 検索の在籍者の答えの直し（ask.mjs）。145 に依存 | #654 | workers/ask/src/ask.mjs, workers/ask/test/members.test.mjs |
| 149 | b406f8cb9 | docs: report CHAT-1202-PRP-45 (awaiting decision) | 文書（決定） | docs/decisions/pros.md 等の追記。利用者に見えない。どの段でも可（第1弾に入れる案。cloudflare 側の末尾の追記と衝突しうるが、追記どうしの衝突として解ける） | #641 | docs/decisions/pros.md, docs/logs/CHAT-1202-PRP-45.md |
| 150 | df4af4963 | docs: add comparison results to CHAT-1202-PRP-45 log | ログ | 作業ログ（docs/logs、公開されない）。動かす対象にしない（区分なし） | なし | docs/logs/CHAT-1202-PRP-45.md |
| 151 | 750ef6336 | docs: start log for CHAT-1202-PRP-46 | ログ | 作業ログ（docs/logs、公開されない）。動かす対象にしない（区分なし） | なし | docs/logs/CHAT-1202-PRP-46.md |
| 152 | 4c7d9d16c | docs: mark CHAT-1202-PRP-45 as continued by PRP-46 | ログ | 作業ログ（docs/logs、公開されない）。動かす対象にしない（区分なし） | なし | docs/logs/CHAT-1202-PRP-45.md |
| 153 | c1061a3e5 | fix: answer an exactly named member over a partial match | 公開の段 | AI 検索の在籍者の答えの直し（ask.mjs）。145 に依存 | #654 | docs/notes/ask-worker.md, workers/ask/src/ask.mjs, workers/ask/test/members.test.mjs |
| 154 | 2502acc63 | feat: show photos and "ほか N件" on AI search cards | 公開の段 | AI 検索のカードに写真と「ほか N件」（assets/top_ask.js。全ページのナビの AI 検索で見える）。pro/search.json を読むだけで pro/ への行き先は作らないので、写真だけ第1弾に回すこともできる（判断が要る） | #654 | assets/top_ask.js, docs/notes/top-page.md, scripts/tests/test_top_page.py |
| 155 | 47bf36720 | refactor: cache member names and prefer current names for photos | 公開の段 | member の名前の集合のキャッシュ（ask.mjs）と写真の名前の引き方（top_ask.js）。ファイル単位で分けられる | #654 | assets/top_ask.js, scripts/tests/test_top_page.py, workers/ask/src/ask.mjs, workers/ask/test/members.test.mjs |
| 156 | 2bae40d82（レビュー未済） | refactor: rename the photo map helper to putPhoto | 公開の段 | AI 検索のカードに写真と「ほか N件」（assets/top_ask.js。全ページのナビの AI 検索で見える）。pro/search.json を読むだけで pro/ への行き先は作らないので、写真だけ第1弾に回すこともできる（判断が要る） | #654 | assets/top_ask.js |
| 157 | 3de9e8846（レビュー未済） | fix: keep an exactly named member in schedule answers too | 公開の段 | AI 検索の在籍者の答えの直し（ask.mjs）。145 に依存 | #654 | workers/ask/src/ask.mjs, workers/ask/test/members.test.mjs |
| 158 | 40adb7a04 | docs: report CHAT-1202-PRP-46 (awaiting decision) | 文書（決定） | docs/decisions/pros.md 等の追記。利用者に見えない。どの段でも可（第1弾に入れる案。cloudflare 側の末尾の追記と衝突しうるが、追記どうしの衝突として解ける） | #641 | docs/decisions/pros.md, docs/logs/CHAT-1202-PRP-46.md |
| 159 | 26b346a0d | docs: start log for CHAT-1203-PRP-48 | ログ | 作業ログ（docs/logs、公開されない）。動かす対象にしない（区分なし） | なし | docs/logs/CHAT-1203-PRP-48.md |
| 160 | 65cceaa8a | docs: log merge and checks A for CHAT-1203-PRP-48 | ログ | 作業ログ（docs/logs、公開されない）。動かす対象にしない（区分なし） | なし | docs/logs/CHAT-1203-PRP-48.md |
| 161 | 75b19ad43 | feat: 301 pro/<slug> without the trailing slash to pro/<slug>/ | 差分なし | 末尾「/」の無い URL の 301 を _redirects に 1,098行。202 で外して差分なし（残りの作業で戻す） | #641 | _redirects, docs/notes/pro-pages.md, docs/notes/redirects.md, scripts/generate_pro_pages.py, scripts/tests/test_pro_pages.py |
| 162 | 1c67b77fc | feat: name won titles in pro/<slug>/ descriptions | 第1弾 | 個別ページの説明文に獲得タイトル（pro/ の中） | #641 | scripts/generate_pro_pages.py, scripts/tests/test_pro_pages.py |
| 163 | d85b52aee | feat: show seasons played and ranking links on pro/<slug>/ | 第1弾 | 「N期出場」とランキングのリンク（pro/ の中。206 で形が変わる） | #641 | docs/notes/pro-pages.md, scripts/generate_pro_pages.py, scripts/tests/test_pro_pages.py |
| 164 | 88a86ad22 | fix: show the pro/ thumbnail ground only after the fallback | 第1弾 | サムネイルの灰色の縁の直し（style.css の pro/ の部品） | #641 | scripts/tests/test_pro_pages.py, style.css |
| 165 | f45361a5e | feat: keep favorites after a rename changes the pro/ slug | 第1弾 | 改名で slug が変わっても ★ を今の slug に直す（assets/pro.js） | #641 | assets/pro.js, docs/notes/pro-pages.md, scripts/tests/test_pro_favorites.py |
| 166 | 72cf26cdd | docs: log C1 and C2 of CHAT-1203-PRP-48 | ログ | 作業ログ（docs/logs、公開されない）。動かす対象にしない（区分なし） | なし | docs/logs/CHAT-1203-PRP-48.md |
| 167 | 79d850e6d | fix: keep the write token out of pip installs in regenerate-page | 別のブランチ | regenerate-page.yml のチェックアウトで書き込みの資格情報を残さない（#668）。cloudflare へ単独で cherry-pick して衝突なし（git merge-tree で確かめた）。ただし後の 195 が同じファイルの push の段を直しており、195 の regenerate-page.yml の部分も一緒に移す | #668 | .github/workflows/regenerate-page.yml |
| 168 | 56644f1d5 | docs: mark L22 of 2026-11-30 as replaced in pros decisions | 文書（決定） | docs/decisions/pros.md 等の追記。利用者に見えない。どの段でも可（第1弾に入れる案。cloudflare 側の末尾の追記と衝突しうるが、追記どうしの衝突として解ける） | #641 | docs/decisions/pros.md |
| 169 | 476fcc267 | chore: regenerate pro/ workers/pros-redirect/data.json via GitHub Actions | 生成物 | 生成物（ワークフローの再生成）。cherry-pick せず、移した先で作り直す | なし | sitemap-pro.xml, pro/<slug>/…×734 |
| 170 | e1ad665b2 | fix: commit _redirects when pro_pages regenerates | 差分なし | _redirects を再生成の出力に。202 で戻り差分なし（残りの作業で戻す） | #641 | scripts/regenerate.py |
| 171 | d6cf9ae02 | docs: log B and C4 of CHAT-1203-PRP-48 | ログ | 作業ログ（docs/logs、公開されない）。動かす対象にしない（区分なし） | なし | docs/logs/CHAT-1203-PRP-48.md |
| 172 | 9ee8e6b8d | feat: show recently viewed players on the pro/ top | 第1弾 | pro/ のトップの「最近見た選手」（pro/ の中） | #236 | assets/pro.js, docs/notes/pro-pages.md, scripts/generate_pro_pages.py, scripts/tests/test_pro_favorites.py, scripts/tests/test_pro_pages.py, style.css |
| 173 | 026015b8a | docs: mark CHAT-1203-PRP-47 as continued by PRP-48 | ログ | 作業ログ（docs/logs、公開されない）。動かす対象にしない（区分なし） | なし | docs/logs/CHAT-1203-PRP-47.md |
| 174 | 509917f61 | feat: show today's birthdays and broadcasts on the pro/ top | 第1弾 | pro/ のトップの「きょう」（今日が誕生日・今日の放送対局）と文書 | #641 | assets/pro.js, docs/notes/pro-pages.md, scripts/generate_pro_pages.py, scripts/tests/test_pro_favorites.py, style.css |
| 175 | 8ed6f6a0b | docs: note mj:recent-pros and the slug repair for pro/ favorites | 第1弾 | pro/ のトップの「きょう」（今日が誕生日・今日の放送対局）と文書 | #641 | docs/new-page-checklist.md, docs/notes/pro-pages.md |
| 176 | 1aacec9cb | docs: log C3-7 and C3-12 of CHAT-1203-PRP-48 | ログ | 作業ログ（docs/logs、公開されない）。動かす対象にしない（区分なし） | なし | docs/logs/CHAT-1203-PRP-48.md |
| 177 | 4f5e50221 | feat: pick pro/ filters from a category list with rank and gender | 第1弾 | 絞り込みをカテゴリの一覧から選ぶ形・段位・性別（pro/ の中） | #405・#641 | assets/pro.js, docs/notes/pro-pages.md, scripts/generate_pro_pages.py, scripts/tests/test_pro_favorites.py, scripts/tests/test_pro_filter.py, style.css |
| 178 | 6968359f2 | feat: filter the pro/ table as the search box is typed | 第1弾 | 検索欄で打つと表も絞る（pro/ の中） | #641 | assets/pro.js, docs/notes/pro-pages.md, scripts/tests/test_pro_filter.py |
| 179 | 046d769c0 | docs: log C3-11, C3-15 and C5 of CHAT-1203-PRP-48 | ログ | 作業ログ（docs/logs、公開されない）。動かす対象にしない（区分なし） | なし | docs/logs/CHAT-1203-PRP-48.md |
| 180 | 8a3ba49e1 | feat: show board and branch posts on pro/ player pages | 第1弾 | 個別ページに役職（「役職」シート）。残りの作業「役職をシートの値のまま」で書き直してから入れる | #494 | docs/notes/pro-pages.md, scripts/generate_pro_pages.py, scripts/tests/test_pro_pages.py, style.css |
| 181 | 5db0e72b3 | feat: add a career timeline to pro/ player pages | 第2弾 | 個別ページの年表。見本1の形に直し、作ってみてから公開するかを平野さんが判断する（PRP-50） | #219 | assets/pro.js, docs/notes/pro-pages.md, scripts/generate_pro_pages.py, scripts/tests/test_pro_pages.py, style.css |
| 182 | d592204cb | docs: log C3-8 and C3-14 of CHAT-1203-PRP-48 | ログ | 作業ログ（docs/logs、公開されない）。動かす対象にしない（区分なし） | なし | docs/logs/CHAT-1203-PRP-48.md |
| 183 | 800d5cf74 | docs: fix a heading gap in the CHAT-1203-PRP-48 log | ログ | 作業ログ（docs/logs、公開されない）。動かす対象にしない（区分なし） | なし | docs/logs/CHAT-1203-PRP-48.md |
| 184 | 5580875c8 | docs: add comparison tables and A4 results to CHAT-1203-PRP-48 | ログ | 作業ログ（docs/logs、公開されない）。動かす対象にしない（区分なし） | なし | docs/logs/CHAT-1203-PRP-48.md, docs/logs/CHAT-1203-PRP-48/a4-proslug-current-390-light.png, docs/logs/CHAT-1203-PRP-48/a4-proslug-nopickup-390-light.png, docs/logs/CHAT-1203-PRP-48/a4-protop-current-390-light.png, docs/logs/CHAT-1203-PRP-48/a4-protop-nopickup-390-light.png, docs/logs/CHAT-1203-PRP-48/d12-liveother-1280-dark.png, docs/logs/CHAT-1203-PRP-48/d12-liveother-1280-light.png, docs/logs/CHAT-1203-PRP-48/d12-liveother-390-dark.png, docs/logs/CHAT-1203-PRP-48/d12-liveother-390-light.png, docs/logs/CHAT-1203-PRP-48/d12-livetop-1280-dark.png, docs/logs/CHAT-1203-PRP-48/d12-livetop-1280-light.png, docs/logs/CHAT-1203-PRP-48/d12-livetop-390-dark.png, docs/logs/CHAT-1203-PRP-48/d12-livetop-390-light.png, docs/logs/CHAT-1203-PRP-48/d12-pro-1280-dark.png, docs/logs/CHAT-1203-PRP-48/d12-pro-1280-light.png, docs/logs/CHAT-1203-PRP-48/d12-pro-390-dark.png, docs/logs/CHAT-1203-PRP-48/d12-pro-390-light.png, docs/logs/CHAT-1203-PRP-48/d7-houou-face-1280-dark.png, docs/logs/CHAT-1203-PRP-48/d7-houou-face-1280-light.png, docs/logs/CHAT-1203-PRP-48/d7-houou-face-390-dark.png, docs/logs/CHAT-1203-PRP-48/d7-houou-face-390-light.png, docs/logs/CHAT-1203-PRP-48/d7-live-card-1280-dark.png, docs/logs/CHAT-1203-PRP-48/d7-live-card-1280-light.png, docs/logs/CHAT-1203-PRP-48/d7-live-card-390-dark.png, docs/logs/CHAT-1203-PRP-48/d7-live-card-390-light.png, docs/logs/CHAT-1203-PRP-48/d7-pro-face-1280-dark.png, docs/logs/CHAT-1203-PRP-48/d7-pro-face-1280-light.png, docs/logs/CHAT-1203-PRP-48/d7-pro-face-390-dark.png, docs/logs/CHAT-1203-PRP-48/d7-pro-face-390-light.png, docs/logs/CHAT-1203-PRP-48/d7-pro-top-1280-dark.png, docs/logs/CHAT-1203-PRP-48/d7-pro-top-1280-light.png, docs/logs/CHAT-1203-PRP-48/d7-pro-top-390-dark.png, docs/logs/CHAT-1203-PRP-48/d7-pro-top-390-light.png, docs/logs/CHAT-1203-PRP-48/d7-saikyo-year-390-light.png, docs/logs/CHAT-1203-PRP-48/d7-title-period-1280-dark.png, docs/logs/CHAT-1203-PRP-48/d7-title-period-1280-light.png, docs/logs/CHAT-1203-PRP-48/d7-title-period-390-dark.png, docs/logs/CHAT-1203-PRP-48/d7-title-period-390-light.png, docs/logs/CHAT-1203-PRP-48/d7-top-fav-390-light.png |
| 185 | e24a3ec83 | feat: publish a subscribable plans.ics per pro/ player | 第1弾 | 選手ごとの予定の .ics（pro/<slug>/plans.ics、1,098件）。.ics は noindex を持てないが、未公開のページからしかリンクされない（判断が要るの一覧） | #641 | docs/notes/pro-pages.md, scripts/generate_pro_pages.py, scripts/tests/test_pro_ics.py |
| 186 | 6687bb7af | feat: show a books panel on pro/ player pages | 第1弾 | 個別ページの書籍の面（楽天の表紙）。楽天の取り直し（204 ほか）と組。check_unused_names.py の1行は範囲外として受け入れ済み | #646 | assets/pro.js, docs/notes/pro-pages.md, scripts/check_unused_names.py, scripts/generate_pro_pages.py, scripts/tests/test_pro_books.py, scripts/tests/test_pro_pages.py, style.css |
| 187 | 69d17a66d | docs: log C3-9 and C3-10 of CHAT-1203-PRP-48 | ログ | 作業ログ（docs/logs、公開されない）。動かす対象にしない（区分なし） | なし | docs/logs/CHAT-1203-PRP-48.md |
| 188 | 8340b219c | feat: add a pro/compare/ page that sets two players side by side | 第1弾 | 比較ページ pro/compare/（noindex・canonical なし） | #276 | assets/pro.js, docs/new-page-checklist.md, docs/notes/pro-pages.md, docs/notes/static-generation.md, scripts/generate_pro_pages.py, scripts/tests/test_pro_compare.py, style.css |
| 189 | bb4367b39 | docs: log C3-13 of CHAT-1203-PRP-48 | ログ | 作業ログ（docs/logs、公開されない）。動かす対象にしない（区分なし） | なし | docs/logs/CHAT-1203-PRP-48.md |
| 190 | f1822aa88 | docs: log the cancelled check run of CHAT-1203-PRP-48 | ログ | 作業ログ（docs/logs、公開されない）。動かす対象にしない（区分なし） | なし | docs/logs/CHAT-1203-PRP-48.md |
| 191 | 6fcc81c97 | feat: drop gone pro/ photos found by the daily image check | 別のブランチ | 写真のリンク切れの検知（check_image_links.py・lib/broken_images.py・ワークフロー）は別のブランチ、生成での反映（generate_pro_pages.py の drop_gone_photos()）は第1弾。pro-pages.md・test_pro_broken_images.py はファイルの中で混ざる | #257・#139 | .github/workflows/check-image-links.yml, .github/workflows/run-daily.yml, docs/notes/github-actions.md, docs/notes/pro-pages.md, docs/notes/sns-book.md, scripts/check_image_links.py, scripts/generate_pro_pages.py, scripts/lib/broken_images.py, scripts/tests/test_check_sns_book_images.py, scripts/tests/test_pro_broken_images.py, scripts/tests/test_pro_pages.py |
| 192 | e11a70cc1 | fix: push the broken image list from a job without pip installs | 別のブランチ | リンク切れの一覧を push する job（check-image-links.yml・run-daily.yml の権限）と文書。run-daily.yml の書き込みの権限が検知の job だけかは公開のマージのレビューで見る（PRP-49） | #257 | .github/workflows/check-image-links.yml, .github/workflows/run-daily.yml, docs/notes/github-actions.md |
| 193 | 23edd0df4 | fix: read the book author column as the sheet now names it | 第1弾 | 書籍のシートの著者の列名（pro/ の中） | #646 | scripts/generate_pro_pages.py, scripts/tests/test_pro_books.py |
| 194 | 907a118cb | chore: regenerate pro/ workers/pros-redirect/data.json _redirects via GitHub Actions | 生成物 | 生成物（ワークフローの再生成）。cherry-pick せず、移した先で作り直す | なし | pro/compare.json, pro/compare/index.html, pro/index.html, pro/plans.json, pro/search.json, sitemap-pro.xml, pro/<slug>/…×2196 |
| 195 | 464bfbf11 | fix: address review notes on the pro/ release items | 別のブランチ | レビューの直しの寄せ集め: regenerate-page.yml の push の段（#668 → 別のブランチ）・check_image_links.py と test_pro_broken_images.py（#257 → 別のブランチ）・assets/pro.js と generate_pro_pages.py（.ics の簡略化のコメント → 第1弾）。ファイル単位で分けられる | #668・#257 | .github/workflows/regenerate-page.yml, assets/pro.js, scripts/check_image_links.py, scripts/generate_pro_pages.py, scripts/tests/test_pro_broken_images.py |
| 196 | c7e4967dd | docs: align workflow comments and notes with the new push jobs | 別のブランチ | リンク切れの一覧を push する job（check-image-links.yml・run-daily.yml の権限）と文書。run-daily.yml の書き込みの権限が検知の job だけかは公開のマージのレビューで見る（PRP-49） | #257 | .github/workflows/check-image-links.yml, .github/workflows/run-daily.yml, docs/notes/github-actions.md, docs/notes/static-generation.md |
| 197 | dabdc929d | docs: log C3-16, real-data runs and review of CHAT-1203-PRP-48 | ログ | 作業ログ（docs/logs、公開されない）。動かす対象にしない（区分なし） | なし | docs/logs/CHAT-1203-PRP-48.md |
| 198 | d166e869e（レビュー未済） | fix: open the old cached pro/ sheet without switching screens | 第1弾 | 古い HTML のままのシートを開く守り（assets/pro.js → 第1弾）と check_image_links.py の警告文（→ 別のブランチ）。ファイル単位で分けられる。レビュー未済 | #641・#257 | assets/pro.js, scripts/check_image_links.py |
| 199 | 0b323c0a2（レビュー未済） | fix: put the pro/ trailing-slash redirects above placeholder rules | 差分なし | _redirects の pro/ の区画をプレースホルダーの行より前に。202 で外して差分なし。残りの作業で 301 を戻すときはこの置き方にする（動的な規則の上限 100）。レビュー未済 | #641 | _redirects, docs/notes/redirects.md, scripts/generate_pro_pages.py, scripts/tests/test_pro_pages.py |
| 200 | 2a08c0b83 | docs: report CHAT-1203-PRP-48 (preview, awaiting decision) | 文書（決定） | docs/decisions/pros.md 等の追記。利用者に見えない。どの段でも可（第1弾に入れる案。cloudflare 側の末尾の追記と衝突しうるが、追記どうしの衝突として解ける） | #641 | docs/decisions/pros.md, docs/logs/CHAT-1203-PRP-48.md |
| 201 | 96e483bc5 | docs: start log for CHAT-1203-PRP-49 | ログ | 作業ログ（docs/logs、公開されない）。動かす対象にしない（区分なし） | なし | docs/logs/CHAT-1203-PRP-49.md |
| 202 | c3229e826 | revert: drop the pro/ trailing-slash block from _redirects | 第1弾 | _redirects の区画を外した（regenerate.py の出力からも外す）。残りの作業「301 を _redirects に戻す」で打ち消される | #641 | _redirects, docs/notes/pro-pages.md, docs/notes/redirects.md, scripts/generate_pro_pages.py, scripts/regenerate.py, scripts/tests/test_pro_pages.py |
| 203 | abb0b3882 | feat: let mj-pros-redirect add the trailing slash to pro/ pages | 差分なし | mj-pros-redirect に末尾「/」の 301 の分岐。PRP-50 で外すと決めた（残りの作業）。外せば差分なし | #641 | docs/notes/pros-redirect-worker.md, workers/pros-redirect/src/redirect.mjs, workers/pros-redirect/test/redirect.test.mjs |
| 204 | 981189a34 | feat: refetch Rakuten book data weekly for the pro/ books panel | 第1弾 | 楽天の書籍データを週次の all で取り直す（fetch-youtube.yml・run-weekly.yml・regenerate-page.yml）。Secret は登録済みのものを渡すだけ（PRP-49 のログ）。2026-12-22 までに本番で1回取り直す必要がある（第1弾で入れる理由）。ワークフローを変えるので、マージ前に作業ブランチで手動実行が要る | #646 | .github/workflows/fetch-youtube.yml, .github/workflows/regenerate-page.yml, .github/workflows/run-weekly.yml, docs/notes/books-freeze.md, docs/notes/github-actions.md, scripts/fetch_rakuten_books.py, scripts/tests/test_fetch_rakuten_books.py |
| 205 | 75ff26c1f | docs: log merge and steps 4-6 of CHAT-1203-PRP-49 | ログ | 作業ログ（docs/logs、公開されない）。動かす対象にしない（区分なし） | なし | docs/logs/CHAT-1203-PRP-49.md |
| 206 | cdd1f16db | feat: move pro ranking links into the result rows | 第1弾 | 「順位を見る」を成績の行へ。残りの作業「表に載っている選手だけ」を足してから入れる | #641 | docs/notes/pro-pages.md, scripts/generate_pro_pages.py, scripts/tests/test_pro_pages.py, style.css |
| 207 | 89077cc45 | feat: offer the pro plans calendar to everyone via webcal | 第1弾 | 予定の .ics を全員に webcal:// で（pro/ の中） | #641 | assets/pro.js, docs/notes/pro-pages.md, scripts/generate_pro_pages.py, scripts/tests/test_pro_ics.py, scripts/tests/test_pro_js.py, scripts/tests/test_pro_pages.py, style.css |
| 208 | 1e03b4513 | feat: read pro posts from the two-column sheet | 第1弾 | 役職を2列のシートから読む。語尾で選ぶ判定が残る（PRP-50 で外すと決めた）。残りの作業で書き直す | #494 | docs/notes/pro-pages.md, scripts/generate_pro_pages.py, scripts/tests/test_pro_pages.py |
| 209 | 03811bbe0 | feat: drop the titles row from the pro compare page | 第1弾 | 比較ページの獲得タイトルの行を消す | #276 | assets/pro.js, docs/notes/pro-pages.md, scripts/generate_pro_pages.py, scripts/tests/test_pro_compare.py, style.css |
| 210 | 10412f448 | feat: date the pro/ Rakuten expiry from the fetched day | 第1弾 | 楽天のデータの期限を取得日から決める（generate_pro_pages.py） | #646 | docs/notes/pro-pages.md, scripts/generate_pro_pages.py, scripts/tests/test_pro_books.py |
| 211 | ef1361f4f | docs: log steps 1-2 and the Rakuten expiry of CHAT-1203-PRP-49 | ログ | 作業ログ（docs/logs、公開されない）。動かす対象にしない（区分なし） | なし | docs/logs/CHAT-1203-PRP-49.md |
| 212 | 30ef97e7e | feat: key houou recent players per contest and move the old key | 別のブランチ | 鳳凰戦（houou/・ouka/・jwrc/・wrcr/ の league.js）の最近見た選手のキーを大会ごとにし、mj:recent-players を引っ越す。cloudflare へ単独で cherry-pick すると assets/league.js の module.exports の1行と houou-top.md の1行が衝突（92・129 の行が隣にあるため。小さく手で解ける）。公開のブランチ側は、別のブランチが cloudflare に入った後の取り込みで同じ変更になる | #236 | assets/league.js, docs/notes/houou-top.md, docs/notes/league-pages-compare.md, docs/notes/ouka-top.md, scripts/generate_houou_pages.py, scripts/tests/test_houou_pages.py |
| 213 | 7a1b577a7 | feat: rename the pro recent key to mj:recent-players:pro | 第1弾 | pro/ の最近見た選手のキーを mj:recent-players:pro に。キーの統一の一部だが、pro/ の最近見た選手（172）が cloudflare に無いので別のブランチへは移せない。第1弾に置く案 | #236 | assets/pro.js, docs/new-page-checklist.md, docs/notes/pro-pages.md, scripts/generate_pro_pages.py, scripts/tests/test_pro_favorites.py |
| 214 | a6c7eb32c | docs: log step 3 of CHAT-1203-PRP-49 | ログ | 作業ログ（docs/logs、公開されない）。動かす対象にしない（区分なし） | なし | docs/logs/CHAT-1203-PRP-49.md |
| 215 | ca54d7fee | fix: check only ISBNs before fetching Rakuten book data | 第1弾 | 楽天の取得の前の ISBN の検査・週次の all だけで動かす・ハイフンを除く。216・217 は取得側（fetch_rakuten_books.py・regenerate-page.yml）と pro/ 側（generate_pro_pages.py）がファイル単位で混ざる。217 は凍結中の generate_books_pages.py にも1か所（isbn_digits() の利用）を足している（books/ は生成しないので出力は変わらない） | #646 | scripts/fetch_rakuten_books.py, scripts/tests/test_fetch_rakuten_books.py |
| 216 | a2f61b6e9 | fix: run the Rakuten fetch only on the weekly all and refuse future days | 第1弾 | 楽天の取得の前の ISBN の検査・週次の all だけで動かす・ハイフンを除く。216・217 は取得側（fetch_rakuten_books.py・regenerate-page.yml）と pro/ 側（generate_pro_pages.py）がファイル単位で混ざる。217 は凍結中の generate_books_pages.py にも1か所（isbn_digits() の利用）を足している（books/ は生成しないので出力は変わらない） | #646 | .github/workflows/regenerate-page.yml, scripts/fetch_rakuten_books.py, scripts/generate_pro_pages.py, scripts/tests/test_fetch_rakuten_books.py, scripts/tests/test_pro_books.py |
| 217 | 8a80df9ac | fix: drop hyphens from sheet ISBNs before Rakuten and cover lookups | 第1弾 | 楽天の取得の前の ISBN の検査・週次の all だけで動かす・ハイフンを除く。216・217 は取得側（fetch_rakuten_books.py・regenerate-page.yml）と pro/ 側（generate_pro_pages.py）がファイル単位で混ざる。217 は凍結中の generate_books_pages.py にも1か所（isbn_digits() の利用）を足している（books/ は生成しないので出力は変わらない） | #646 | scripts/fetch_rakuten_books.py, scripts/generate_books_pages.py, scripts/generate_pro_pages.py, scripts/tests/test_fetch_rakuten_books.py, scripts/tests/test_pro_books.py |
| 218 | 896115d37 | chore: regenerate houou/ title/ pro/ workers/pros-redirect/data.json via GitHub Actions | 生成物 | 生成物（ワークフローの再生成）。cherry-pick せず、移した先で作り直す | なし | houou/index.html, pro/compare.json, pro/compare/index.html, pro/index.html, sitemap-pages.xml, houou/leagues/…×1, houou/players/…×1, houou/race/…×1, houou/ranking/…×9, houou/results/…×1, pro/<slug>/…×1098, title/pro-queen/…×1 |
| 219 | 6dbf05f12 | docs: log regeneration and review round 1 of CHAT-1203-PRP-49 | ログ | 作業ログ（docs/logs、公開されない）。動かす対象にしない（区分なし） | なし | docs/logs/CHAT-1203-PRP-49.md |
| 220 | 459eafdd4 | docs: add PRP-49 decisions and screenshots | 文書（決定） | docs/decisions/pros.md 等の追記。利用者に見えない。どの段でも可（第1弾に入れる案。cloudflare 側の末尾の追記と衝突しうるが、追記どうしの衝突として解ける） | #641 | docs/decisions/pros.md, docs/logs/CHAT-1203-PRP-49/compare-1280-dark.png, docs/logs/CHAT-1203-PRP-49/compare-1280-light.png, docs/logs/CHAT-1203-PRP-49/compare-390-dark.png, docs/logs/CHAT-1203-PRP-49/compare-390-light.png, docs/logs/CHAT-1203-PRP-49/ics-1280-dark.png, docs/logs/CHAT-1203-PRP-49/ics-1280-light.png, docs/logs/CHAT-1203-PRP-49/ics-390-dark.png, docs/logs/CHAT-1203-PRP-49/ics-390-light.png, docs/logs/CHAT-1203-PRP-49/results-1280-dark.png, docs/logs/CHAT-1203-PRP-49/results-1280-light.png, docs/logs/CHAT-1203-PRP-49/results-390-dark.png, docs/logs/CHAT-1203-PRP-49/results-390-light.png, docs/logs/CHAT-1203-PRP-49/sheet-cats-1280-dark.png, docs/logs/CHAT-1203-PRP-49/sheet-cats-1280-light.png, docs/logs/CHAT-1203-PRP-49/sheet-cats-390-dark.png, docs/logs/CHAT-1203-PRP-49/sheet-cats-390-light.png, docs/logs/CHAT-1203-PRP-49/sheet-rank-1280-dark.png, docs/logs/CHAT-1203-PRP-49/sheet-rank-1280-light.png, docs/logs/CHAT-1203-PRP-49/sheet-rank-390-dark.png, docs/logs/CHAT-1203-PRP-49/sheet-rank-390-light.png, docs/logs/CHAT-1203-PRP-49/today-1280-dark.png, docs/logs/CHAT-1203-PRP-49/today-1280-light.png, docs/logs/CHAT-1203-PRP-49/today-390-dark.png, docs/logs/CHAT-1203-PRP-49/today-390-light.png |
| 221 | 58d637949 | docs: report CHAT-1203-PRP-49 (preview, awaiting decision) | ログ | 作業ログ（docs/logs、公開されない）。動かす対象にしない（区分なし） | なし | docs/logs/CHAT-1203-PRP-49.md |
| 222 | 0c7dd7e90 | docs: start log for CHAT-1203-PRP-50 | ログ | 作業ログ（docs/logs、公開されない）。動かす対象にしない（区分なし） | なし | docs/logs/CHAT-1203-PRP-50.md |
| 223 | 4382cf913 | docs: record 2026-12-03 PRP-50 decisions for pro/ | 文書（決定） | docs/decisions/pros.md 等の追記。利用者に見えない。どの段でも可（第1弾に入れる案。cloudflare 側の末尾の追記と衝突しうるが、追記どうしの衝突として解ける） | #641 | docs/decisions/pros.md |
| 224 | 1d99c8686 | docs: report CHAT-1203-PRP-50 (decisions recorded, awaiting decision) | ログ | 作業ログ（docs/logs、公開されない）。動かす対象にしない（区分なし） | なし | docs/logs/CHAT-1203-PRP-49.md, docs/logs/CHAT-1203-PRP-50.md |

### 表2: 残りの作業（まだ入っていないもの）

決定の正は docs/decisions/pros.md の PRP-48〜50 の節（公開のブランチ）。実物と照らした。

| 作業 | 区分 | 理由 | issue | 触るファイル | 今の状態（公開のブランチ） |
|---|---|---|---|---|---|
| 末尾「/」の無い個別ページの 301 を `_redirects` に戻し、mj-pros-redirect の分岐（abb0b3882）を外す | 第1弾 | 未公開の pro/ の URL の 301 だけで、ほかのページの見え方は変わらない。ただし `_redirects` は全体の配信設定。置き方は 0b323c0a2 の形（プレースホルダーの行より前。動的な規則の上限 100）。静的な行は今の 144 に 1,099 前後が足され上限 2,000 の内（1,800行を超えたら Worker へ、の `簡略化:` を書く） | #641 | `_redirects`・`scripts/generate_pro_pages.py`（`_redirects` の区画を書く処理）・`scripts/regenerate.py`（出力に `_redirects`）・`scripts/tests/test_pro_pages.py`・`workers/pros-redirect/src/redirect.mjs`・`workers/pros-redirect/test/redirect.test.mjs`・`docs/notes/pro-pages.md`・`docs/notes/redirects.md`・`docs/notes/pros-redirect-worker.md` | 未実装（161・199 は 202 で外れ、203 が残る）。決定と食い違いなし |
| 役職を「役職」シートの値のまま出す（語尾で選ぶ判定を外す・所属と別・出典は出さない・複数行は「・」で1行） | 第1弾 | pro/ の個別ページの中だけ。シートは平野さんが作成済み（PRP-50 の節）なので手作業は残っていない | #494 | `scripts/generate_pro_pages.py`（役職の読み取りと名前の面の1行）・`scripts/tests/test_pro_pages.py`・`docs/notes/pro-pages.md` | 未実装。今は 180・208 の形（語尾で選ぶ判定あり）。決定と食い違いなし |
| 「順位を見る」をランキングの表に載っている選手だけに | 第1弾 | pro/ の中だけ | #641 | `scripts/generate_pro_pages.py`（成績の行）・`scripts/tests/test_pro_pages.py` | 未実装（206 の形） |
| ISBN の13桁の検査（13桁の数字でない行は飛ばして警告） | 第1弾 | 楽天の取得と pro/ の書籍の面の中だけ | #646 | `scripts/fetch_rakuten_books.py`・`scripts/generate_pro_pages.py`（`isbn_digits()` の利用箇所）・テスト2本 | 未実装。215 は空・重複の検査、217 はハイフンを除くだけ（PRP-49 の判断待ちの提案のまま） |
| 検索の照合の規則（`assets/league.js` と `assets/pro.js`）を1か所に | 第1弾（判断が要る） | `assets/league.js` は公開中の houou/・ouka/・jwrc/・wrcr/ も読む。照合の結果が変わらなければ見えないが、まとめ方しだいで公開中のページの検索の動きが変わりうる。別のブランチ（212）も同じファイルを変える | #641 | `assets/league.js`・`assets/pro.js`・`scripts/tests/test_pro_filter.py` ほか | 未実装 |
| 年表を見本1の形に | 第2弾 | 作ってみてから公開するかを平野さんが判断（PRP-50）。181 と組 | #219 | `scripts/generate_pro_pages.py`（年表）・`assets/pro.js`・`style.css`・`scripts/tests/test_pro_pages.py` | 未実装（181 の形） |
| #695 の pro/ 側（案 D: 最後の動画の日付の順・最初と最後の両方） | 第1弾 | pro/ の「放送対局」の面だけ。前提の LVP-75 は cloudflare に入った（下の「並行するブランチ」） | #695 | `scripts/generate_pro_pages.py`（`live_panels()`）・テスト | 未着手。着手できる状態 |
| 楽天の書籍データの週1回の取り直し | 第1弾 | 公開のブランチに入っている（204・215・216・217・210）。本番では一度も動いていない（cloudflare の `data/rakuten_books.json` は 2026-09-22 の取得のまま・`fetched_on` 無し）。`RAKUTEN_UNTIL`（2026-12-22）までに本番の週次で1回取り直さないと表紙・楽天へのリンクが消える（`rakuten_until()`）。月曜の週次は 12-07・12-14・12-21 | #646 | 204 ほかの行のとおり | 実装済み・本番は未。週1回は仮置き（PRP-50） |

### 1つのコミットに区分の違う変更が混ざるもの

| # | SHA | 混ざり方 | 分けられるか |
|---|---|---|---|
| 2 | 68268f178 | 公開の段（noindex・canonical・サイトマップ・OGP の移動）と、pro/ の中の小さな変更（個別ページの title の形）が `generate_pro_pages.py` に | ファイルの中で混ざる。関数単位（`head()`・`render_player()`/`render_top()` の `canonical=`・`build_sitemap()`・`main()`）で分けられる |
| 19 | 76c6fe1f1 | 点検（別のブランチ）と pro/ の生成・テスト（第1弾） | ファイル単位 |
| 84 | 9df8ea0cf | `regenerate-sitemap.yml` の1行に sitemap-pro（公開の段）と sitemap-mtsuku・exam・live（公開に固有でない） | 行の中で混ざる（並べ直せば分けられる） |
| 155 | 47bf36720 | `ask.mjs`（公開の段）と `top_ask.js`（写真。判断しだいで第1弾） | ファイル単位 |
| 191 | 6fcc81c97 | 検知（別のブランチ）と `drop_gone_photos()`（第1弾） | 大半はファイル単位。`docs/notes/pro-pages.md`・`scripts/tests/test_pro_broken_images.py` はファイルの中で混ざる |
| 195 | 464bfbf11 | #668（regenerate-page.yml）・#257（check_image_links.py・テスト）・第1弾（pro.js・generate_pro_pages.py） | ファイル単位 |
| 198 | d166e869e | pro.js（第1弾）と check_image_links.py の警告文（別のブランチ） | ファイル単位 |
| 216・217 | a2f61b6e9・8a80df9ac | 楽天の取得側と pro/ の書籍の面。どちらも第1弾なので分けなくてよい | ファイル単位 |

### 別のブランチへ移す案（cloudflare から分けたブランチ）

確かめ方: `git merge-tree --write-tree --merge-base=<C>^ <先> <C>` で cherry-pick をまねた（コミットを順に積むときは一時のツリーを `git commit-tree` で親につないだ。ref は作っていない）。

| 対象 | コミット | cherry-pick | 衝突の見込み | 公開のブランチ側 |
|---|---|---|---|---|
| #668 | 167（79d850e6d）＋ 195 の `regenerate-page.yml` の部分 | 167 は単独で衝突なし | 195 は寄せ集めなので `regenerate-page.yml` のハンクだけ手で写す。push の段は 204・216（楽天）も同じファイルの別の段を触るが行は離れている | 別のブランチが cloudflare に入った後、公開のブランチに cloudflare を取り込めば同じ内容になる（衝突は同じ変更どうしで小さい見込み） |
| #330 | 公開のブランチにコミット無し | — | — | 確かめの枝 work/1203-prp-yt（公開のブランチの e1ad665b2 の上に「チャンネルの取得の鍵を壊して失敗の動きを見る」テストのコミット1件）がある。cloudflare から分けたブランチで改めて行う |
| #257・#139 | 16・19（点検側）・191（検知側）・192・195（check_image_links.py・test_pro_broken_images.py）・196・198（check_image_links.py の1行） | 16 から順に積むと 16・191・192・196 で文書（github-actions.md・static-generation.md）、19・191・195 で `generate_pro_pages.py`・`test_pro_pages.py`・`assets/pro.js`・`regenerate-page.yml` が衝突 | 生成側（`drop_gone_photos()`）は pro/ の機能の上に書かれているので、検知側だけをファイル単位で移す（`scripts/check_image_links.py`・`scripts/check_sns_book_images.py`・`scripts/lib/broken_images.py`・`.github/workflows/check-image-links.yml`・`.github/workflows/run-daily.yml`・テスト2本・文書）。生成での反映は第1弾。検知だけ先に入ると `data/broken_images.json` が毎朝書かれるが、読む側（pro/ の生成）が無いので何も変わらない | 生成での反映（`drop_gone_photos()` と pro/ 側のテスト）は公開のブランチに残し、第1弾で入れる。ワークフローを変えるので、別のブランチで手動実行が要る |
| 最近見た選手のキーの統一と鳳凰戦の引っ越し | 212（30ef97e7e） | 単独で衝突あり | `assets/league.js` の `module.exports` の1行（cloudflare は `snsIcons` を残す・212 は `moveRecent`・`RECENT_KEY`・`RECENT_FROM` を足す）と `docs/notes/houou-top.md` の1行。どちらも隣の行が 92・129（公開の段）で変わっていたため。手で解ける大きさ | 213（pro/ のキー）は pro/ の最近見た選手（172）が cloudflare に無いので移せない（第1弾）。title/ のキーは work/1203-trp（下） |
| #696 | 公開のブランチにコミット無し | — | — | LVP-75 と TTL の作業が本番に入ってから着手（PRP-50） |

### 並行するブランチ（`git branch -r --no-merged origin/cloudflare`）で表のファイルと重なるもの

生成物（pro/・houou/ などの下の ページ）と docs/logs を除いて数えた。

| ブランチ | cloudflare より先 | 重なるファイル | 備考 |
|---|---|---|---|
| work/1203-prp-yt | 193（うち1件だけが自分のコミット） | 134（生成物 3,912） | 公開のブランチ（e1ad665b2 の時点）の上に #330 の確かめのコミット1件。中身はほぼ公開のブランチそのもの |
| work/1203-trp（TRP-01・02） | 17 | `docs/notes/title-pages.md`・`scripts/generate_title_pages.py`・`scripts/tests/test_title_years.py`・`sitemap-title.xml`・`style.css` | title/ の最近見た選手（キー `mj:recent-players:title`）。PRP-49 の「TTL に伝言済み。title/ は mj:recent-players:title」に当たる作業と見られる（Chat-Ref の識別子は TRP）。未マージ・判断待ち。15・80（公開の段）が `generate_title_pages.py` の `member_link()` を変えている |
| work/1115-rsc-autowrite | 9 | `.github/workflows/run-daily.yml`・`scripts/check_unused_names.py` | 191・192（#257）と 186 が同じファイルを触る |
| work/1130-prp-pre | 1 | `docs/decisions/pros.md` | |
| work/1103-ryo5 | 12 | `docs/notes/github-actions.md` | |
| ほか（1009-swp-526・1011-swp-hnd・1011-swp-nav・1015-skd-notes・1130-prp-wf・1201-prp-pg・1203-bil） | 1〜2 | なし | |

- **LVP-75**: cloudflare に入った。cloudflare の先頭 ddadbcc64 が「Merge origin/cloudflare into work/1203-lvp」で、LVP-75 のコミット（d7aff90ec・36ddc2861 ほか）を含む。ddadbcc64 の check-runs は `Workers Builds: mj` success（2026-12-03 05:11 UTC）・`regenerate` success。check-runs の成功までで、ブラウザでの見え方は確かめていない。work/1203-lvp は未マージの一覧に無い
- **TTL**: 「TTL の作業」に当たると見られる work/1203-trp は cloudflare に入っていない（TTL の識別子のコミットは 2026-11-05 の TTL-13 が最後）。#696 の着手の前提（LVP-75 と TTL が本番に入る）はまだ満たされていない

### 手順2: 公開の段と第1弾を分けられるか

#### (a) 公開の段を取り除いて入れられるか

入れられる。公開の段の変更は、どれも「行き先・目印・一覧」を切り替える小さなハンクで、第1弾の機能はそれに依存しない。依存は逆向き（公開の段が第1弾の `pro/search.json` の slug を読む）。

取り除く方法の案:

- **案1（推奨）: cloudflare から分けた新しいブランチに公開のブランチを merge し、公開の段だけを戻すコミットを1つ足す。** 戻すもの: `generate_pro_pages.py` の `head()` の `NOINDEX_TAG`・`render_player()`/`render_top()` の `canonical=`・`build_sitemap()` と `main()`/`run_check()` の `SITEMAP_PATH`・`sitemap.xml`・`update_sitemap_lastmod.py`・`regenerate-sitemap.yml`／`regenerate-page.yml` の sitemap-pro の行、`navbar.js`・`index.html`・`llms.txt`、`assets/league_race.js` の `playerUrl()`、`generate_houou_pages.py` の `add_pro_slugs()` と `result_files()` の slug、`generate_title_pages.py` の `member_link()`、`generate_live_pages.py` の `build_player_card()`、`lib/wayhome.py` の `with_pro_slugs()` と帰り道の2つの生成、`generate_saikyo_pages.py` の `players_data()` の slug・`assets/saikyo.js` の `renderPlayer()`・`assets/league.js` の `playerPhoto()` のリンク、129 の SNS のアイコンを外す変更、`workers/ask/`（145〜157）と `scripts/generate_ask_data_schedule.py` の members、`assets/top_ask.js`（154〜156。判断しだい）。公開の日はこのコミットを revert する。履歴がたどりやすく、公開の日の差分が「戻しの revert 1つ」で読める
- 案2: 第1弾のコミットだけを cherry-pick で積む。第1弾のコード 31 件を古い順に cloudflare へ積むまねをすると、最初の9件（122〜165）は衝突なし、残りで 11 件が衝突した（172・177・180・185・188・198・202・206・207・213・216。ファイルは `generate_pro_pages.py`・`assets/pro.js`・`regenerate.py`・`test_pro_pages.py`・`regenerate-page.yml` と文書）。積まなかったコミット（公開の段の 2・混在の 191 など）の上に書かれたハンクがあるため。解く量が多く、解き方の誤りが入りやすい
- 案3: 公開の切り替えを1つの定数（例: 公開したか）にまとめる。CLAUDE.md「コード規約」の「後のため」の抽象化に当たりうるので勧めない

残る依存・注意:

- 公開の段の Worker（24・29・203）は `.assetsignore` の `workers` で配信されず、ルートも P1 まで無いので、入れても見えない。第1弾に入れても公開の段に置いても結果は同じ（表では公開の段に置いた）
- 129（SNS のアイコンを外す）を写真のリンク（92）より先に入れると、成績ページから選手の SNS への道が無くなる。同じ段にする
- 公開の段を戻すと、`lib/pro_search.py`（15 で作った）を読むのは AI 検索の名簿（145）と成績・帰り道・title/ のリンクだけなので、戻すときは `lib/pro_search.py` ごと残しても読まれないだけ（`load_slugs()` を呼ぶ側を戻す）
- `regenerate.py` の `pro_pages` の出力に `workers/pros-redirect/data.json` を足す変更（24）は、Worker を第1弾に入れるなら残す。表は生成のたびに書き換わる（見えない）
- 戻した後の生成物は、作業ブランチで `regenerate-page.yml` の all を回して作り直す（公開の段の生成物〈成績・live/・title/・帰り道の HTML と JSON の slug〉が cloudflare と同じに戻ることを比べる）

#### (b) その形で入れたときに利用者に見えるもの

行番号は cloudflare（ddadbcc64）と公開のブランチ（1d99c8686）のファイル。プレビューの生成は動かしていない。

| もの | 見える／見えない／判断が要る | 根拠 |
|---|---|---|
| ナビの「連盟プロ」 | 見えない（旧ページのまま） | `navbar.js:30` は `/jpml_pros.html`（cloudflare）。`navbar.js:87` の `/pro/` の判定は pro/ の中で印を付けるだけ |
| 旧サイトのトップのサイドメニュー | 見えない | `index.html:76` は `jpml_pros.html` のまま |
| サイトマップ | 見えない | `sitemap.xml` に sitemap-pro.xml の項が無い。`sitemap-pro.xml` は cloudflare に無い（`build_sitemap()` を戻せば書かれない） |
| `llms.txt` | 見えない | `llms.txt:16` は `jpml_pros.html` の行のまま |
| `robots.txt` | 変わらない（pro/ を止めていない） | `robots.txt` は Sitemap の1行だけ。pro/ は noindex の meta で外す。`_headers` の `X-Robots-Tag: noindex` は workers.dev のホストだけ（`_headers:23`） |
| pro/ のトップ・個別ページ・比較ページ | 判断が要る（URL を知っていれば開ける。検索には出ない） | cloudflare の `head()`（`scripts/generate_pro_pages.py:735`）が全ページに `NOINDEX_TAG` を足す。案1 で戻せば第1弾の新しい面（きょう・最近見た選手・年表以外の各面・比較）も noindex のまま。今も同じ状態（pro/ は 1,101 ファイルが配信中） |
| pro/<slug>/plans.ics（1,098件） | 判断が要る | .ics は meta の noindex を持てない。リンクは noindex の個別ページ（`plans_panel()` の .ics の入口）からだけなので、見つけられにくい。止めるなら `_headers` に `X-Robots-Tag` を足す（今は無い） |
| `pro/search.json`・`pro/plans.json`・`pro/compare.json` | 判断が要る（URL で読める。今も search.json・plans.json は配信中） | `search_index()`（公開のブランチ `generate_pro_pages.py:1315`）。compare.json が新しく増える |
| 公開中の成績ページ（houou/・ouka/・jwrc/・wrcr/・saikyo/）の写真・SNS | 見えない（案1 で戻すなら今のまま） | 戻す箇所: `add_pro_slugs()`（公開のブランチ `generate_houou_pages.py:925`）・`result_files()`（同 1041）・`playerPhoto()`（`assets/league.js:668`）・`players_data()`（`generate_saikyo_pages.py:1652`）・`renderPlayer()`（`assets/saikyo.js:955`）と 129 |
| 順位変動のアイコン | 見えない（戻すなら X のまま） | `playerUrl()`（cloudflare `assets/league_race.js:65` は X） |
| title/ の期ページの決勝メンバー | 見えない（戻すなら X のまま） | `member_link()`（cloudflare `generate_title_pages.py:847` は X、公開のブランチ 847 は slug を受ける） |
| live/ の選手のカード・帰り道の写真 | 見えない（戻すなら今のまま） | `build_player_card()`（公開のブランチ `generate_live_pages.py:859`）・`with_pro_slugs()`（公開のブランチ `lib/wayhome.py:444`） |
| AI 検索の答えとカード | 見えない（戻すなら今のまま） | cloudflare の `workers/ask/src/ask.mjs` に `/pro/` は無く、カードは各大会の個人成績（`ask.mjs:1100` など）。公開のブランチの `proCard()`（`ask.mjs:1026`）と members（`generate_ask_data_schedule.py` の `build()`）を戻す |
| AI 検索のカードの写真・「ほか N件」 | 判断が要る | 公開のブランチの `assets/top_ask.js:35`（`PRO_SEARCH_URL`）・`photoMap()`（40）・`putPhoto()`（62）。全ページのナビの AI 検索で見える。pro/ への行き先は作らない |
| 未公開の top/・r/ から pro/ へのリンク | 今もある（未公開のページの中） | `generate_top_page.py:229`〜237 の `birthday_row()`・`PLANS_URL`（60）、`assets/top.js:129`・409〜428、`generate_ryoei_pages.py:148` の `pro_page()`。top/・r/ はどちらも noindex（`generate_top_page.py:41`・`generate_ryoei_pages.py:36`） |
| 旧 `jpml_pros.html` | 見えない | 201 のまま。OGP の画像の場所の変更（2）は戻す案（og:image の URL だけで中身は同じ） |
| `_redirects` の末尾「/」の 301（残りの作業） | 判断が要る | 入れると `/pro/<slug>` が 404 でなく 301 になる。未公開の URL の動きだけ。`_redirects` 全体の行数・動的の数えに効く（0b323c0a2 の失敗の例） |
| 楽天の取り直し（ワークフロー） | 見えない | 週次の all で `data/rakuten_books.json` が書き直される。books/ は凍結中で生成しないので books/ の見え方は変わらない |

### 手順3: .ics の配信の上限

- 配信の形: Workers の静的アセット（`wrangler.jsonc` の `assets.directory: "./"`・`html_handling: "none"`）。docs/notes/cloudflare.md「Workers Paid」の節と `scripts/check_asset_limits.py` の `MAX_FILES`
- 公式の上限（https://developers.cloudflare.com/workers/platform/limits/#static-assets 、ページの更新日 2026-11-25）: 「Files per Worker version」Workers Free 20,000・Workers Paid 100,000。「Individual file size」どちらも 25 MiB。`.assetsignore` で除いたファイルを数えるかは、このページ・static-assets の2ページに書かれていない（除いたものは上げないので数えない、と読むのが自然だが、公式の文での裏付けは無い）
- 数え方: `scripts/check_asset_limits.py` と同じ（`.assetsignore` の項目とその下を除く）。ブランチの追跡中のファイル（`git ls-tree -r`）で数えた

| | 配信されるファイル | うち .ics | うち pro/ | Paid の上限との差 | Free の上限との差 |
|---|---|---|---|---|---|
| cloudflare（ddadbcc64） | 5,588 | 0 | 1,101 | 94,412（5.6%） | 14,412（27.9%） |
| 公開のブランチ（1d99c8686） | 6,689 | 1,098 | 2,201 | 93,311（6.7%） | 13,311（33.4%） |

- `_redirects`: どちらも静的 144・動的 12（上限 2,000・100）。残りの作業で 301 を戻すと静的が 1,099 前後増える
- 今のプラン: docs/notes/cloudflare.md の「プランは Workers Paid（月 $5）。2026-10-21 に Free から切り替えた」（平野さんのスクリーンショットによる申告値。ここからは検証できない）。確かめる場所はダッシュボードの Billing → Subscriptions（同じ節）

## 報告

- 状態: 判断待ち / 続き: CHAT-1203-PRP-54
- ブランチ: work/1203-prp
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1203-PRP-52.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1203-prp
- 確認用URL: なし
- マージ: 済（`git push origin work/1203-prp:cloudflare`。ドキュメントのみ〈ログ〉。マージの SHA はこのログを含むコミット）
- issue: #641（着手中・判断待ちのコメント）。表の関係: #668・#330・#257・#139・#236・#405・#494・#276・#646・#644・#195・#654・#695・#696・#219
- 判断が必要なこと:
  - 振り分け（`## 経過` の表1・表2）を1件ずつ決める。案: 第1弾 33件＋残りの作業6件、第2弾は年表（181・見本1の形）の1件、公開の段 35件、別のブランチ 8件（#668・#257/#139・鳳凰戦のキー）。ほかは入り済み16・差分なし11・生成物19・文書24・ログ77
  - 取り除き方: 案1（cloudflare から分けたブランチに公開のブランチを merge し、公開の段だけを戻すコミットを1つ足す。公開の日はそれを revert）を勧める。案2（第1弾だけ cherry-pick）はまねると11件で衝突した
  - 判断が要る区分: AI 検索のカードの写真と「ほか N件」（154〜156、`assets/top_ask.js`。全ページで見えるが pro/ への行き先は作らない）を公開の段に置くか第1弾に回すか／転送の Worker（24・29）を第1弾に入れるか（入れても P1 まで動かない）／検索の照合の規則のまとめを第1弾にするか（公開中の4大会も読む `assets/league.js` を触る）
  - 未公開のまま見える可能性のあるもの: pro/<slug>/plans.ics 1,098件（noindex を持てない。`_headers` で X-Robots-Tag を足すか）・`pro/compare.json`（新しく配信）・`_redirects` の末尾「/」の 301
  - 213（pro/ の最近見た選手のキー）は、キーの統一の一部だが pro/ の最近見た選手が cloudflare に無いので別のブランチに移せない。第1弾に置く案でよいか
  - 楽天の取り直しは本番で一度も動いていない。2026-12-22（`RAKUTEN_UNTIL`）までに本番の週次（12-07・12-14・12-21 の月曜）で1回取り直さないと、pro/ の書籍の面の表紙・楽天へのリンクが消える。第1弾をいつまでに入れるかの目安
  - #696 の前提: LVP-75 は cloudflare に入った（本番のビルド成功まで確認）。TTL の作業と見られる work/1203-trp（TRP-01・02）は未マージ・判断待ち
  - この指示の決定は docs/decisions に足していない（PRP-50 の節と同じ内容で、足すとログのほかの変更になるため）
- 未確認の項目:
  - `.assetsignore` で除いたファイルを上限の数に含めないこと（公式の limits・static-assets の2ページに記述なし）
  - 今のプランが Workers Paid であること（docs/notes/cloudflare.md の申告値。ダッシュボードの Billing → Subscriptions）
  - 楽天の Secret 2つが今も登録されていること（PRP-49 のログでは作業ブランチの dry_run で渡っていた。このセッションからは Actions の Secret の一覧を読めない）
  - LVP-75 のブラウザでの見え方（check-runs の成功まで）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 27f09489）: https://github.com/retroeater/mj-logs/tree/main/guide/27f09489

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/27f09489/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/27f09489/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/27f09489/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/27f09489/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/27f09489/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/27f09489/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/ddadbcc6.md
