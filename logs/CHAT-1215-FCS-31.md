# CHAT-1215-FCS-31

- 着手日時: 2026-12-15（JST）
- 対象issue: #758
- ブランチ: work/1215-fcs-tap

## 指示

【Claude作成】Claude Code 向け指示：昇降級予測で検索欄を押すと選手の個別ページへ移る不具合（PRP-145 と同じ形）を直し、サイト全体で同じ作りを無くして再発を防ぐ。プレビューで止まる（#758）
Chat-Ref: CHAT-1215-FCS-31
マージ: 判断待ちで止まる
貼る時機: いつでも（本番の不具合なので早めに）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1215-fcs-tap を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
平野さんの iPhone（Safari）の画面収録（2026-12-15 13:58、約17秒）で、本番の昇降級予測（第43期後期 B1 の表）の「選手を探す」の欄を押すと、キーボードが出ずに選手の個別ページ（江崎しんのすけ）へ移った。2026-12-09 に pro/ のトップで直した不具合（CHAT-1209-PRP-145。表の行全体のリンクの `::after` の基準を `tr` の `position: relative` にすると、`tr` を基準にしない iOS の WebKit で `::after` が最初の画面いっぱいに広がり、表の最後の行のリンクが上に重なる）と同じ形と見られる。昇降級予測を直し、サイトの他のページに残る同じ作りも直し、今後入らないように検査と docs を足す。
決定（2026-12-15、平野さん）

* 昇降級予測の不具合を直す
* 今後このバグが入らないよう、最初から対応する（作り方の決まりと検査を入れる）

前提（チャット側。平野さんの決定ではない）

* 原因の見込み: 昇降級予測の行全体のリンク（2026-12-11 の決定「行全体を個別ページへのリンクにする」、FCS-07〜12）が、PRP-145 の前の pro/ と同じく `tr { position: relative }` を `::after` の基準にしている。江崎しんのすけは第43期後期 B1 の表の最後の行（要確認）。確かめ方は docs/notes/pro-pages.md「トップ」の手順（Playwright で表の `tr` に `position: static !important` を足し、`document.elementFromPoint` で検索欄の点が `INPUT` のままか）
* 直し方は PRP-145 と同じ形（基準を表のセル〈`th` か `td`〉に移し、`::after` は行の右端まで、表の外は `overflow: hidden` と `clip` で切る）を案とする。もっと良い形（例: `::after` を使わず行の JS のクリックで移る、各セルをリンクにする）があれば、iOS の古い WebKit でも確かに効くこと・キーボードと読み上げで使えることを比べて報告に書き、案と違う形にしてよい
* 再発の防止:
   1. サイト全体（`style.css` と各ページの CSS・生成スクリプトの中の CSS）で、`tr`（と `display: table-row` の要素）を `position: relative` にして子の `position: absolute` の当たりを広げる作りを全部探し、同じ形に直す（直した場所の一覧を報告に書く。houou/・ouka/・title/・saikyo/・top/ など。docs/notes に「行全体」の記述があるページは特に）
   2. 検査（`scripts/tests/`）を足す: CSS の中に `tr`（`tbody tr` などを含む）への `position: relative|absolute|sticky` と、行全体のリンクの `::after` の `inset: 0` を `tr` 基準で使う形があれば落とす。PRP-145 の `test_pro_row_link.py` を一般化してよい
   3. docs/notes/design.md に「行全体のリンクは `tr` を基準にしない（理由・直し方・確かめ方）」を作り方の決まりとして足す（PRP-145 で pro-pages.md にだけ書いた内容を、サイト全体の決まりに上げる）
* 本番の不具合だが、iOS の実機でしか確かめられないので、プレビューで止めて平野さんに iPhone で確かめてもらってからマージする

手順

1. #758 に着手中のコメントを書く（本文・状態・ラベルは変えない）。CHAT-1209-PRP-145 のログと docs/notes/pro-pages.md の記述を読み、昇降級予測の行全体のリンクの CSS を確かめ、上の確かめ方で症状を再現する（第43期後期 B1 の表の最後の行・押した点の要素を書く）。サイト全体で同じ作りを探して一覧にする
2. 昇降級予測と一覧のページを直し、検査を足し、docs/notes/design.md に決まりを足す。直す前の CSS で検査が落ち、直した後に通ることを確かめる。上の確かめ方で、直したページの検索欄など（ページの上の部品）の点が `INPUT` などのままであることを確かめる
3. 作業ブランチで作り直し、プレビューで昇降級予測と直したページを 360px と 1280px で確かめ、docs/decisions/houou.md（と、直したページの分野の decisions）に足して、判断待ちで止まる。平野さんが iPhone で確かめる手順（開く URL・押す場所・期待する結果）を報告に書く

止まる条件

* #758 が Open でない、または他のセッションの着手中のコメントがある
* 上の確かめ方で症状が再現せず、原因が別にありそう（見たことを書いて止まる）
* 直す場所が多く、各ページの見た目（行の高さ・角の丸め・横のはみ出し）が変わる（変わったページと変わり方を書いて止まる）
* 生成物の差分に、上の直しで説明できない行が出た（想定外の行は全部ログに書く）
* テストが通らない、または公開対象の検査（check）が失敗した（報告の check の結果を必ず書く）
* 未マージの work/ ブランチが、変えるファイルの同じ行・関数・節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（直した場所の一覧、検査の名前、iPhone での確かめの手順を書く）
* マージは冒頭の「マージ:」の行のとおり（判断待ちで止まる）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1215-FCS-31.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- Chat-Ref の重複: `git log --all --grep CHAT-1215-FCS-31` で該当なし。FCS は既存の識別子（最初の指示ではない）
- 0章ゲート: 指示文の最後の行が「不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。」で終わる
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし
- #758: Open。他セッションの着手中コメントなし。着手中コメントを投稿した（7724295190）
- 作業ブランチ: work/1215-fcs-tap（origin/cloudflare から）
- 未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare`）で変えるファイルに触れるもの:
  - work/1204-prp-nenpyo: docs/notes/pro-pages.md（年表の行〈46行目付近〉と 130 行目付近）・style.css（年表 `.mj-pro-timeline` の追加）。こちらが変える pro-pages.md の「トップ」の行（28 行目）・`.mj-fc-*` とは別の箇所
  - work/1215-srv: docs/notes/design.md（160 行目付近の色の節）・style.css / style.min.css（動きを止める規則の削除など）。`.mj-fc-*`・`has-link`・「行全体」には触れない
  - 同じ行・節を変えるものはなし（止まる条件に当たらない）

### 1. 再現と、同じ作りの洗い出し

- 本番 `/houou/forecast/?league=B1`（第43期後期 B1）を Playwright で開き、`document.elementFromPoint` で 検索欄・選手を探す（シート）・回戦のボタン・ナビ の点を見た（360・1280・iPhone 12 Mini。UA に mj-internal、`bypassCSP`）
  - そのまま（Chromium）: 検索欄の点は `INPUT`。行の点はその行のリンク。検索欄を押してもページに留まる
  - 古い WebKit を模して `table tr { position: static !important }` を足すと: 検索欄・シート・回戦のボタン・ナビの点がすべて表の最後の行のリンク（`A.mj-fc-who`。表の最後の行の選手＝指示文の例の選手の個別ページ）。どの行の点も最後の行のリンクになり、表の外の点もリンク。iPhone 12 Mini で検索欄を押すと最後の行の選手の個別ページへ移った
  - → 指示文の症状を再現。原因は `.mj-houou-forecast .mj-fc-table tr.has-link { position: relative }` を基準にした `a.mj-fc-who::after { inset: 0 }`（CHAT-1209-PRP-145 と同じ形）
  - そのままの寸法: 行の高さ 34px、横のはみ出しなし（scrollWidth = 画面の幅）
- サイト全体の洗い出し（`git ls-files` の CSS〈assets/vendor と style.min.css を除く〉の各規則、.py/.js/.html の `position`・`display: table-row`・JS の `style.position`）
  - `tr`（または `display: table-row`）に `position` を付けている規則は 1 件だけ: `style.css` の `.mj-houou-forecast .mj-fc-table tr.has-link`（relative）
  - pro/ は CHAT-1209-PRP-145 で直し済み（`th` 基準）。docs/notes の「行全体」の他のページ（最強戦・タイトル戦・トップ）は `tr` を基準にしない作り
  - → 直す場所は 昇降級予測 1 か所

### 2. 直しと検査・決まり

- 形の比べ（指示文の前提の PRP-145 の形を基にした）
  - 採用: 基準を名前のセル `td.mj-fc-name { position: relative }` に移し、`a.mj-fc-who::after { inset: 0 -100vw }` で左右へ伸ばし、表の外は `.mj-fc-table` の `overflow: hidden; overflow: clip` で切る。順位のセルが名前のセルの左にあるため、pro/ の「右だけ」（`inset: 0 auto 0 0; width: 100vw`）ではなく左右に伸ばした。キーボードの印は `::after` の左右が切れるため、リンクそのもの（写真と名前）に付けた
  - 退けた形: 行に JS のクリック処理を付ける（JS が動かないと押せない・中クリックや長押しのメニューが効かない）、各セルをリンクにする（読み上げでリンクが列の数だけ重なる）
- 直した場所: `style.css`（`.mj-houou-forecast` の節）と `style.min.css`（`python3 scripts/build_style_min.py` で作り直し）
- 検査: `scripts/tests/test_table_row_link.py`（新規）
  - `test_no_css_positions_table_rows`: 公開する CSS の全規則で、最後の複合セレクタが `tr`、または本体に `display: table-row` を持つ規則に `position`（relative / absolute / sticky / fixed）があれば落とす
  - `test_detects_row_based_forms`: 上の判定が落とす形・通す形の例
  - `ForecastRowLinkTest.test_after_is_based_on_the_name_cell`: 昇降級予測の `::after` の基準が名前のセルで、表が `overflow: hidden` → `clip` の順であること
  - 直す前の style.css で 2 件 FAIL（`.mj-houou-forecast .mj-fc-table tr.has-link` を検出）、直した後に OK
- 決まり: docs/notes/design.md「4. 部品」に「行全体のリンク（表）」の行を足した（決まり・理由〈古い iOS の Safari。PRP-145・FCS-31。iOS の実機での原因は推定〉・直し方・確かめ方・検査の名前）。docs/notes/pro-pages.md の「トップ」の行の長い括弧書きは同じ内容になるため design.md への参照に置き換えた
- 確かめ（ローカルの配信、直した CSS）: `tr` を static にしても、しなくても、360・1280・iPhone 12 Mini で
  - 検索欄 `INPUT.mj-houou-search-input`・シート `SPAN`・回戦のボタン `svg`・ナビ `NAV.mj-nav-new`（リンクでない）
  - 最初の行の左・中・右の点はその行の選手のリンク。表の外の点は `DIV`
  - 行の高さ 34px のまま、scrollWidth = 画面の幅（360 / 1280 / 375）
  - iPhone 12 Mini で検索欄を押してもページ（/houou/forecast/）に留まる
- コミットの混入: 1317bdf166（fix）に、先に `git add` していたこのログの経過が入った（ログは成果物と別のコミットにする決まりに反する）。push 済みのため履歴は書き換えず、ここに記録する
- テスト: `python3 -m unittest discover -s scripts/tests` 3344 件 OK（skipped 1）、`node --test scripts/tests/js/*.test.js` 228 件 pass

### 3. プレビューでの確かめ

- 39b4f51a33 の Workers Builds: success（プレビューの URL はターミナルへの最終報告にだけ書く）。プレビューの style.css に `inset: 0 -100vw` がある
- `/houou/forecast/?league=B1` で `tr` を static にしても、しなくても（360・1280・iPhone 12 Mini）: 検索欄 `INPUT`・シート `SPAN`・回戦のボタン `svg`・ナビ `NAV`、最初の行の左・中・右はその行のリンク、表の外は `DIV`、行の高さ 34px、scrollWidth = 画面の幅。iPhone 12 Mini で検索欄を押してもページに留まる
- 全 18 行（うちリンクの無い行 2）の左・中・右の点（`tr` を static、360・1280）: 本番は 17 行が表の最後の行のリンクに当たる（リンクの無い行も含む）。プレビューは 0 行（各行は自分のリンク、リンクの無い行はリンクに当たらない）
- 見た目（表の要素のスクリーンショット、本番とプレビュー）: 360 は一致。1280 は表の左下の角の 1 画素だけが RGB 210→209（角の丸めのにじみ。本番どうしの撮り直しは一致）。行の高さ・角の丸め・横のはみ出しは変わらない
- キーボード: Tab で名前のリンクに移ると、本番は `outline: none`（`::after` に付けた印）、プレビューはリンクに `solid 2px` の印

### 4. 自己レビューと check

- 1回目（新しい文脈のサブエージェント。対象 d905a67e43..39b4f51a33 の style.css・test_table_row_link.py・design.md・pro-pages.md。観点: 正しさ・検査・ドキュメント・コード規約）: 要修正なし、軽微 6 件
  | 指摘 | 対応 |
  |---|---|
  | 検査のセレクタ解析の上限に `簡略化:` が無い | 足した（d97be0dd26） |
  | コメント・docstring の参照名「行全体のリンク」が design.md の「行全体のリンク（表）」とずれる | 合わせた（d97be0dd26） |
  | test_pro_row_link.py の docstring の手順の参照先が pro-pages.md のまま | design.md へ付け替えた（d97be0dd26） |
  | 「古い iOS の Safari」は版を確かめていない | 自分が書いた style.css・test_table_row_link.py・design.md を「iOS の Safari（版は未確認）」にした（d97be0dd26・82a1508777） |
  | 参照先の decisions の節がまだ無い | 90acebb23e で足し済み |
  | `overflow: clip` の無いブラウザでは表が JS から横に送れるスクロールコンテナになる／行の下線 1px は押せなくなる／CSS 一覧の処理が test_navbar.py と重なる／`position: relative` を既存の `.mj-fc-name` の規則に足していない | 直さない（利用者の操作では送れず pro/ と同じ形・実害なし・共有には他のテストを変える必要・テストがセレクタに依存するため） |
  - 確かめ方（レビュー担当の報告）: 新旧の style.min.css を差し替えて Playwright（Chromium）で表より上の全域を格子で `elementFromPoint`（新は 0 点、旧に `tr` static で 1036 点）、各行の左・中・右（43-2 B1・43-2 E3 2組・43-1 E3 2組で誤り 0）、明・暗のスクリーンショットの画素比較（一致）、Tab の印、リンクの無い行。WebKit・Firefox・iOS 実機は未確認
- 2回目（対象 90acebb23e..82a1508777）: 要修正なし、軽微 4 件。往復の上限（2回）に達したため直さず、`## 報告` の「判断が必要なこと」に回す
  - test_pro_row_link.py:3 と style.css の pro/ の節のコメント（5064 行目付近）に「古い iOS の Safari」が残り、昇降級予測・design.md の「（版は未確認）」と言い方が2通りになる
  - `簡略化:` の1行に、`display: table-row` と `position` を別の規則に書いた形・括弧の中のカンマ（`tr:is(.a, .b)`）の見逃しが書かれていない
  - 82a1508777 のコミットに本文が無い
- テスト（82a1508777）: Python OK（skipped 1）、`test_*row_link.py` 5 件 OK
- check-assets: run 49470875197 success（head 82a1508777）
- #758 に結果のコメント（7724632697）

## 報告

- 状態: 判断待ち / 続き: CHAT-1215-FCS-32
- ブランチ: work/1215-fcs-tap
- ログ: https://github.com/retroeater/mj/blob/work/1215-fcs-tap/docs/logs/CHAT-1215-FCS-31.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1215-fcs-tap
- 確認用URL: ターミナルの最終報告の3行目（プレビュー）
- マージ: 未（指示のとおり判断待ちで止まる）。マージ前の確認: テスト OK（Python 3344 件〈skipped 1〉・JS 228 件）、check-assets run 49470875197 success（head 82a1508777）。CSS だけの変更のため生成物の作り直しは無い（ページは style.css を版なしで読む）
- 原因: 昇降級予測の表で行全体のリンクの `::after` の基準を `tr`（`.mj-houou-forecast .mj-fc-table tr.has-link { position: relative }`）にしていた。本番で `tr` を static にすると、検索欄・選手を探す・回戦のボタン・ナビの点がすべて表の最後の行のリンクになり、押すとその選手の個別ページへ移る（指示文の症状を再現。CHAT-1209-PRP-145 と同じ作り）
- 直した場所（サイト全体の洗い出しで見つかったのはこの 1 か所。pro/ は PRP-145 で直し済み）:
  - `style.css`（と `style.min.css`）の昇降級予測の節: 基準を名前のセル `td.mj-fc-name` に移し、`a.mj-fc-who::after` を `inset: 0 -100vw` で左右へ伸ばし、表の外は `.mj-fc-table` の `overflow: hidden; overflow: clip` で切る。キーボードの印はリンク（写真と名前）に付ける
- 形の比べ: PRP-145 の形を基にした。順位のセルが名前の左にあるため、pro/ の「右だけ」ではなく左右へ伸ばした。行に JS のクリック処理を付ける形（JS が動かないと押せない・中クリックや長押しのメニューが効かない）と各セルをリンクにする形（読み上げでリンクが列の数だけ重なる）は採らなかった
- 検査: `scripts/tests/test_table_row_link.py`（公開する CSS で `tr`〈または `display: table-row`〉に `position` を付けた規則を落とす。昇降級予測の `::after` の基準が名前のセルであることも見る）。直す前の style.css で 2 件 FAIL、直した後に OK
- 決まり: docs/notes/design.md「4. 部品」に「行全体のリンク（表）」（決まり・理由・直し方・確かめ方・検査の名前）。docs/notes/pro-pages.md の同じ内容の括弧書きはそこへの参照にした
- プレビューでの確かめ（Playwright・Chromium、`tr` を static にした場合とそのまま、360・1280・iPhone 12 Mini）: 検索欄などの点は `INPUT` など、全 18 行の左・中・右は自分の行のリンク（リンクの無い 2 行はリンクに当たらない）、表の外はリンクでない、行の高さ 34px・横のはみ出しなし。見た目は 1280 の表の左下の角の 1 画素の差（RGB 210→209）だけ
- 平野さんに見てほしい操作（iPhone の Safari、プレビュー）:
  1. 3行目の URL（`/houou/forecast/?league=B1`、第43期後期 B1）を開き、上の「選手を探す」の欄を押す → キーボードが出てページに留まる（表の最後の行の選手の個別ページへ移らない）
  2. 回戦のボタン・題名のボタン（期・リーグを選ぶ）を押す → それぞれの動きをし、個別ページへ移らない
  3. 表の行の 順位の数字・名前・右端の数字 のあたりをそれぞれ押す → その行の選手の個別ページへ移る（戻って別の行でも）
  4. 表の角が丸いまま、表を横に動かせない（ページが横にずれない）ことを見る
  5. 同じことを 第43期後期 C2 の表（題名のボタンから選ぶ）でも見る
- issue: #758（open。コメント 7724295190〈着手中〉・7724632697〈結果〉）
- 判断が必要なこと:
  - マージ（指示のとおり、平野さんが iPhone で確かめた後）
  - 自己レビュー2回目の軽微な指摘（往復の上限のため直していない）: test_pro_row_link.py の docstring と style.css の pro/ の節のコメントに「古い iOS の Safari」が残り、昇降級予測・design.md の「（版は未確認）」と言い方が2通り／`簡略化:` の1行に「`display: table-row` と `position` が別の規則」「括弧の中のカンマ」の見逃しが書かれていない／82a1508777 のコミットに本文が無い。直すなら次の指示で
  - 1317bdf166（fix）にこのログの経過が混ざった（ログは成果物と別のコミットにする決まりに反する）。push 済みのため履歴は書き換えていない
- 未確認の項目: iOS の実機（Safari）での見え方と押した先（平野さんの確かめ待ち）。WebKit・Firefox で表の `overflow` が `::after` を切ること（Chromium だけで確かめた。pro/ も同じ前提で本番に出ている）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 5bf390d8）: https://github.com/retroeater/mj-logs/tree/main/guide/5bf390d8

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/5bf390d8/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/5bf390d8/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/5bf390d8/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/5bf390d8/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/5bf390d8/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/5bf390d8/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/473cd5f7.md
