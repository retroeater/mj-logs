# CHAT-1209-TOP-56

- 着手日時: 2026-12-09
- 対象issue: #101
- ブランチ: work/1209-top-2
- 着手時HEAD: 4fd0dc72f5

## 指示

【Claude作成】Claude Code 向け指示：AI 検索の要求に section を足し、公開から外した3か所とレビューの提案3件を入れて、プレビューで止まる Chat-Ref: CHAT-1209-TOP-56 マージ: 判断待ちで止まる（cloudflare へはマージしない。チャット側が報告を読んでから、平野さんにマージの可否を聞く） 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1209-top-2 を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1209-top-2 の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1209-top-2 を使う（同じ日の work/1209-top は CHAT-1209-TOP-55 でマージ済みなので、連番を付けた別の名前にする）。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
(1) AI 検索の画面から、要求に `section`（どの系統のページから聞いたか）を足して送る（AIC のチャットからの依頼。Worker と D1 は先に入っている）。(2) 新しいトップの公開（CHAT-1209-TOP-54・55）から外した3か所を直す。(3) 公開のレビューの提案のうち3件を入れる。マージはせず、プレビューで止まる。
決定（2026-12-09、平野さん）

* AI 検索の質問の記録に、どの系統のページから聞かれたかの列 `section` を足す。記録するのは系統の名前だけ（個別の URL・選手名は記録しない）。質問欄の注意書きの文面は変えない。辞書のページ（最上位の `/resource_dictionary.html`）は `dic`。フォルダを持たないほかの最上位のページ（牌効率・良栄の成績・成績詳細・404）は送らない。今の `context` はそのまま。画面の変更は TOP の系列に頼む（AIC のチャットで決め、伝言で TOP に渡った）
* 公開のレビューの提案のうち、ナビの分岐の検査・`top/` を置き場所と書いたコメントと記述の残り・`book_list()` の注意のコメントへの一文の3件を入れる。`/top/index.html` の 301 は入れない
* X・LINE のカードの題（og:title）は変えない（「日本プロ麻雀連盟の選手と大会のデータ | ryoei.pro」のまま。「ryoei.pro」はあってよい）
* 紹介（About・Facts・Portfolio・Resume）が載るページが無い状態は、r/ の公開までこのままでよい（古い紹介を別の URL で仮に戻す案は採らない）
* 女流勉強会 /study/ の公開（JBK が 2026-12-23 に行う予定）に合わせて、トップの「番組」の面にも女流勉強会を足す。公開のマージの後に TOP が別の指示で足す（この指示では足さない）

前提（チャット側。平野さんの決定ではない）
チャット側が 2026-12-09 に mj の clone で確かめたこと（cloudflare aa7b41b420 の時点）:

* `section` の値と決め方の正は docs/notes/ask-worker.md「ページの系統」の表: トップ `/` は `top`、最上位のフォルダの下のページはフォルダの名前（houou・ouka・jwrc・wrcr・saikyo・log・title・live・pro・calendar・exam・mtsuku・r・study・wayhome）、辞書 `/resource_dictionary.html` は `dic`、`/resource_efficiency.html`・`/rh_results.html`・`/rh_results_detail.html`・404 は送らない。Worker の一覧は `workers/ask/src/ask.mjs` の `SECTIONS`（17個）で、一覧に無い値・省略は NULL で記録し 400 にしない
* `index.html` を持つ最上位のフォルダは calendar・exam・houou・jwrc・live・log・mtsuku・ouka・pro・r・saikyo・study・title・wayhome・wrcr の15個で、表の15個と同じ
* `/index.html` も `/` と同じページを返す（`_redirects` の先頭の行）。`section` は `top` にする（チャット側の案。表には `/` だけが書いてある）
* 今の画面: `assets/nav.js` の `askContext()` が `context`、`askPlayer()` が `player` を決めて欄の `data-context`・`data-player` に書き、`assets/top_ask.js` の 421 行目あたりが `{ question, contest, context }` に `player` を足して送る。`section` も同じ形（`assets/nav.js` に決める関数、欄の `data-section`、`assets/top_ask.js` が値のあるときだけ足す）にするのがチャット側の案。実物に合わせて変えてよい
* `assets/nav.js` の冒頭のコメントによると、`context` の決め方のテストは `scripts/tests/test_top_page.py`（node で動かす）にある
* Worker（mj-ask）は `section` を受け取って記録する形でマージ済み（CHAT-1209-AIC-111、cloudflare 0bb27edaa7。そのログの報告）。D1 の列は平野さんが足した（AIC の伝言。チャット側は確かめていない）。画面が先でも後でも動く
* プレビュー（別名 URL）からは Worker に届かない（405）ので、`section` が送られることはテストと、マージの後の本番の1問で確かめる
* 外した3か所（CHAT-1209-TOP-54 の報告の「後に回したもの」）。重なっていた work/1209-bks・work/1209-prp-thumb は cloudflare にマージ済み（`git merge-base --is-ancestor` で確かめた）
   * 楽天のクレジットの span: `scripts/generate_top_page.py` の `rakuten_credit()` で、読み上げ用の `NEW_TAB_HINT`（`scripts/lib/page.py`）の span を `<a>` の中へ入れる。クレジットの HTML の定数は work/1209-bks のマージで `scripts/lib/other_book.py` の `RAKUTEN_CREDIT_HTML` に移っている。pro/ の個別ページの同じ形は PRP の受け持ちなので、pro/ の出力は変えない
   * docs/notes/cloudflare.md の CSP の記述: 消した vendor（glightbox・typed.js）と `index.css` に触れる文を消す（今は 582 行目あたり。要確認）
   * docs/notes/cloudflare.md の canonical の箇条: 「付けないページ」の「トップ階層」の記述を旧ページだけにし、「付けているページ」にサイトのトップ `index.html`（クエリを読まないので自分自身）を足す
* レビューの提案3件（CHAT-1209-TOP-54・55 のログの `## 経過` の自己レビューの表）
   * (1) `navbar.js` の `/`・`/index.html` の分岐を node で動かす検査を足す（`scripts/tests/test_navbar.py` の `test_other_pages_keep_their_branch` に足す案）
   * (2) `top/` をトップの置き場所と書いたコメント・記述の残り8か所（`assets/top.js`・`assets/top.css`・`.github/workflows/update-live-channel.yml`・`.github/workflows/regenerate-page.yml`・docs の4か所。TOP-54 の報告）を、`index.html`（と `top/birthdays.json`）に合わせて直す。ワークフローはコメントだけを直し、動きは変えない
   * (4) `book_list()` の `redirect_stdout` の注意のコメントに、「本番の `load_books()` は警告を捨てるので今は効かない」の趣旨を足す（TOP-55 の (a) の取り消しのレビューの提案）
* SRV のチャットは、公開のマージの後に「Bootstrap を外す・`style.min.css`」の段と handover.md の書き直しを進めている見込み。JBK は 12/23 に `navbar.js`・`assets/nav.js` の「番組」に1行を足す予定

手順

1. 着手前の確かめ（食い違えば止まる）: #101 が Open で他のセッションの着手中のコメントが無い（着手中のコメントを書く）。上の「前提」の事実（表・`SECTIONS`・最上位のフォルダ・`assets/nav.js` と `assets/top_ask.js` の今の形・`rakuten_credit()`・cloudflare.md の該当箇所・提案の8か所）を実物で確かめる。`git branch -r --no-merged origin/cloudflare` の各ブランチが、この指示で変える同じ行・関数・節を変えていないかを見る
2. `section` を送る（成果物のコミット）
   * ページのパスから `section` を決め、要求に足す。表のとおりに決め、送らないページでは項目ごと送らない。`context`・`player`・質問欄の注意書き・入力欄の例は変えない
   * テスト: 表の全部の行（トップ `/` と `/index.html`、15個のフォルダそれぞれの入口と下の階層のページ〈例 `/pro/<slug>/`・`/saikyo/2026/…`〉、辞書、送らない4ページ）で値が表のとおりになること、決めた値が `workers/ask/src/ask.mjs` の `SECTIONS` に入っていること（送らないページを除く）、要求の本文に `section` が入る・入らないこと。足した検査は、決め方を外すと落ちることを確かめる
   * docs/notes/ask-worker.md「ページの系統」の「2026-12-09 の時点では画面はまだ送らない」を、送る形に直す（表は変えない）。`/index.html` の扱いを1行足す
3. 外した3か所と提案3件（`section` とは別のコミット）
   * 楽天のクレジットの span を `<a>` の中へ入れる（トップだけ。pro/ の生成物が変わらないことを確かめる。定数を pro/ と共有していて分けられないなら、変えずに報告する）。`index.html` は、CHAT-1209-TOP-54 と同じやり方（`regenerate-page.yml` を作業ブランチで手動実行）で作り直す
   * docs/notes/cloudflare.md の2か所を直す
   * 提案 (1)(2)(4) を入れる
4. 確かめて止まる
   * `python3 -m unittest discover -s scripts/tests` がすべて通る
   * 差分を新しい文脈のサブエージェントにレビューさせる（docs/notes/self-review.md のとおり。往復は2回まで）
   * ブランチ名の別名 URL のプレビューで、`/` のクレジットの span が `<a>` の中にあること、画面の見え方が変わらないこと（360px・1280px の画面写真を docs/logs/CHAT-1209-TOP-56/ に置く）、`assets/nav.js`・`assets/top_ask.js` が読めてコンソールにエラーが無いことを確かめる
   * マージせずに止まる。`## 報告` に、マージで動く自動処理の見込みと、マージの後に本番で確かめること（1問送って `section` が入ること）を書く

止まる条件

* 手順1の確かめが食い違う、#101 が Closed、他のセッションの着手中のコメントがある
* 表の決め方では値を決められないページがある（質問欄のあるページで、表のどの行にも当たらないもの）。決めずに、そのページを報告して止まる
* `section` を足すと、`context`・`player`・答えの表示・候補のどれかの動きが変わる
* 未マージの work/ ブランチが、この指示で変えるファイルの同じ行・関数・節を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く。重なる対象だけ外して進め、外したものと理由を報告に書く。`section` の変更そのものが重なるときだけ止まる）
* 差分が、この指示の変更とシートの変化で説明できる範囲を超える。生成物は `index.html` のクレジットの行だけが変わる見込みで、ほかの行・ほかのページの生成物が変わったら、シートの変化で説明できるもののほかは止まる
* 画面の表示を変えないと入れられないものがある（その1件を入れずに報告する。全体は止めない）
* `regenerate-page.yml` の手動実行が、今回の変更による理由で失敗した（一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない。無関係な失敗は原因を報告に書いて進めてよい）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり（マージしない）
* 上の「決定」を docs/decisions に足す（トップに関わるものは top.md。`section` の決定は AIC が記録済みなら重ねず、TOP が画面を直すことだけを足す）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1209-TOP-56.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 作業中
- ブランチ: work/1209-top-2
- ログ: https://github.com/retroeater/mj/blob/work/1209-top-2/docs/logs/CHAT-1209-TOP-56.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1209-top-2
- 確認用URL: なし
- マージ: 未
- issue: #101
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 0009b4b5）: https://github.com/retroeater/mj-logs/tree/main/guide/0009b4b5

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/0009b4b5/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/0009b4b5/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/0009b4b5/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/0009b4b5/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/0009b4b5/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/0009b4b5/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/d1387058.md
