# CHAT-1206-LVP-85

- 着手日時: 2026-12-06
- 対象issue: #705
- ブランチ: work/1206-lvp
- 着手時HEAD: c5dd77a37d

## 指示

【Claude作成】Claude Code 向け指示：#705 の続き（候補が出ている間は0件の文を出さない・照合の規則 mjSearch を別のファイルに分ける）を直し、機械的な確かめが通ればマージして #705 を閉じる
Chat-Ref: CHAT-1206-LVP-85
マージ: 承認済み（チャットで）。ただし下の「止まる条件」の機械的な確かめが1つでも通らなければ、マージせずに判断待ちで止まる（docs/notes/chat-side-operations.md「平野さんの判断とマージの許可」の例外 #372）
貼る時機: CHAT-1206-LVP-84 の判断待ちの後（work/1206-lvp に CHAT-1206-LVP-84 のログがあり、`## 報告` の状態が「判断待ち」。満たされなければ何もせず止まる）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。未マージの work/1206-lvp を続けて使う（CHAT-1206-LVP-84 の候補の実装の続きのため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）
取り込みの衝突: 両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。生成物は docs/notes/branch-operations.md「生成物を含む作業ブランチを取り込む・マージするとき」のとおり。それ以外の衝突は解かずに止まる

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1206-LVP-84（判断待ち）の「判断が必要なこと」への回答。#705 の候補の実装を直して cloudflare にマージし、#705 を閉じる。

### 決定（2026-12-06、平野さん）
- 人名の候補が出ている間は、全文検索の「該当する対局はありません」を出さない（候補が閉じれば今までどおり出す）
- 候補を選んだ後に欄から離れる動き（スマホでキーボードを閉じる）は今のまま
- 照合の規則 `mjSearch` を `assets/league.js` から別のファイルに分け、live/ のトップは league.js を読まずにそのファイルだけを読む。league.js・`assets/pro.js` ほか mjSearch を使うページもそのファイルを読む（規則は1か所のまま）
- LVP-84 の仮置きの細部（`## 経過` の「仮置きにした細部」の表）は、上の0件の文のほかは今のまま
- マージは、下の「止まる条件」の機械的な確かめがすべて通ればしてよい（ほかの問いと分けて認めた）

### 前提（チャット側。平野さんの決定ではない）
- 平野さんが 2026-12-06 にプレビュー（LVP-84 の版）で日本語入力の「なつめ」を確かめ、スクリーンショットを2枚送った: 1枚目は候補（対局者 夏目一花 10件／対局者 夏目翠 5件）の下に「該当する対局はありません」が出た状態、2枚目は Enter の後に候補が閉じ、全文検索の「該当する対局はありません」だけが残った状態（変換の確定で候補が選ばれ、ページが移ることは無かった）。画面の文字の形から PC の Chrome（Windows の日本語入力）と見ている。iPhone の Safari の変換中の Enter は、引き続き実機で確かめていない（「未確認の項目」に残してよい）
- チャット側が Chrome でプレビューを開き（広い画面）、「二階堂」で4行（亜樹・瑠美 × 対局者／実況・解説、51・7・61・4件）が見本どおりの形で出ることを見た
- **キャッシュの移り変わりの注意（チャット側の見立て。要確認）**: 古い league.js（mjSearch を `const` で宣言している版）がブラウザに残っている人が、新しい HTML（分けたファイルと league.js の両方を読む）を開くと、同じ名前の `const` を2つのスクリプトが宣言して、後から読んだ方が SyntaxError で止まるおそれがある（houou/・pro/ ほかの検索が動かなくなる）。`_headers` で非 vendor の assets/ のキャッシュの期間を確かめ、古い league.js が残っていても壊れない形にする（例: 分けたファイルの側を、既に定義されていれば上書きしない形にする、など。形は Code が選び、確かめた方法をログに書く）
- LVP-84 の2回目のレビューで #705 に移した提案（`show()` のコメント「（閉じる処理は先に済んでいる）」が合わない場合がある）も、この指示でコメントを直す
- mjSearch を使うのは league.js の候補・`assets/pro.js`（表の絞り込み・比較ページの候補）・`assets/live.js`。league.js を読む生成は `scripts/generate_houou_pages.py`・`generate_pro_pages.py`・`generate_saikyo_pages.py`・`scripts/lib/results.py`（チャット側の grep。洗い出しは Code が `git grep` で行う）

## 手順
1. **着手前の確かめと前のログ**: #705 が open で、ほかのセッションの着手中のコメントが無いことを確かめる（LVP-84 の着手中のコメントは自分の系列）。LVP-84 のログの `## 報告` の「状態:」の行の末尾に ` / 続き: CHAT-1206-LVP-85` を足す。`git branch -r --no-merged origin/cloudflare` の各ブランチで、`assets/league.js`・`assets/pro.js`・`assets/live.js`・league.js を読む生成と重なる変更が無いかを見てログに書く
2. **直し・再生成・機械的な確かめ**: 決定の2点と `show()` のコメントを直す。mjSearch を分けたファイルを読むページを `git grep 'league.js'`・`git grep mjSearch` で洗い出してログに列挙し、関係するページをすべて再生成してコミットする。**その後で** `python3 -m unittest discover -s scripts/tests` と node のテストの全件を流す。作業ブランチのプレビューを headless Chrome の 360px と 375px で開き（UA に `mj-internal`）、下の止まる条件の確かめを行う。最終報告の前に docs/notes/self-review.md のとおりサブエージェントにレビューさせる
3. **マージ・本番の確かめ・#705・記録**: 止まる条件に1つも当たらなければ、CLAUDE.md「ブランチ運用」のとおりマージする。本番（`?v=<未使用の値>` 付き、UA に `mj-internal`）で、(a)(b)(e) を繰り返す。本番の反映が15分で確かめられなければ「未確認の項目」に回して完了にし、#705 は閉じない。問題が無ければ、#705 に決定と確かめた結果（ログの手順3の節を引用）をコメントして閉じる（残るものがあれば起票してから）。LVP-84・LVP-85 の決定を docs/decisions/live.md に足し、docs/notes/live-page-design.md・docs/notes/pro-pages.md・docs/notes/houou-top.md ほかの、mjSearch の置き場所を書いた記述を直す

## 止まる条件
- #705 が closed、またはほかのセッションの着手中のコメントがある
- 前提の実物の記述が食い違い、決定の形で作れない。**決定に無い形を選ぶ必要が出たら、マージせずに止まる**
- 未マージの work/ ブランチが上のファイルの同じ箇所を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く）
- 新しい依存（パッケージ・外部の読み込み）が要る
- 機械的な確かめ（マージの条件。1つでも外れたらマージせずに判断待ちで止まり、外れた点を表で書く）:
  - (a) live/ のトップで、候補が出ている間は「該当する対局はありません」が出ない（「なつめ」「natsume」）。候補を閉じた後（Enter・Escape）と、候補の出ない語（「多井」で行がある、行も候補も無い語）では、今までどおり行または0件の文が出る
  - (b) LVP-84 の機械的な確かめの16人で、候補の件数と選んだ先の `?player=`／`?staff=` の行の数と data の数が一致（食い違い 0）。上下キー・Enter（選んだとき・選ばないとき）・Escape の動きが LVP-84 のキーの表と同じ
  - (c) live/ のトップが league.js を読まない。mjSearch を使うすべてのページが、分けたファイルを league.js・pro.js・live.js より先に読む（生成済みのファイルで機械的に数える）
  - (d) `scripts/tests/test_search_match.py` を含むテストの全件と node のテストの全件の成功を、生成物をコミットした後に流した結果で確かめた
  - (e) プレビューで、pro/ のトップの検索（候補と表の絞り込み）・pro/ の比較ページの候補・houou/players/ の検索・saikyo/ の mjSearch を使う欄で、代表の語（漢字・読み・ローマ字・旧名を1つずつ）の結果が、直す前（本番）と同じ。コンソールのエラーが無い（Cloudflare Web Analytics の読み込みの失敗は除く）
  - (f) 古い league.js（直す前の版）を読み込ませた状態で新しいページを開いても、SyntaxError が出ず検索が動く（確かめ方は Code が選び、ログに書く）
  - (g) live/ のトップの 360px・375px で横スクロールが無い
  - (h) 生成物の差分が、スクリプトの読み込みの行（と再生成で入るシートの変化）で説明できる。説明できない種類の差分が出たら、想定外の行をすべて書いて止まる（docs/notes/chat-routines.md「生成物を含む変更の止まる条件」）
- スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから再生成する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる
- マージ後の check-run の失敗は、今回の変更による失敗なら止まり、無関係な失敗なら原因を報告に書いて残りの手順を進めてよい。全ページの再生成やマージ後の再生成を待つときは、同じセッションで合計45分まで待ってよい
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。機械的な確かめ (a)〜(h) の結果を表で `## 経過` に書く。iPhone の Safari の変換中の Enter は、確かめられなければ「未確認の項目」に書く
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1206-LVP-85.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確かめ（手順1）

- 0: このログの「指示」欄の末尾は指示文の最後の行と一致
- 貼る時機: origin/work/1206-lvp の CHAT-1206-LVP-84 のログの `## 報告` は「状態: 判断待ち」。CHAT-1206-LVP-85 のコミット・ログは無かった
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は欠けていない
- ブランチ: ローカルの work/1206-lvp は origin/work/1206-lvp と同じ（c5dd77a37d）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽だったので origin/cloudflare を merge で取り込んだ（PRP-105・PCR-07 ほかの14ファイル、衝突なし）
- #705 は open。コメントは CHAT-1205-LVP-79 の材料と、自分の系列（LVP-84）の着手中・判断待ちの3件だけ
- LVP-84 のログの「状態:」の行に ` / 続き: CHAT-1206-LVP-85` を足した（5e0f05990e）
- 未マージのブランチ（`git branch -r --no-merged origin/cloudflare`）で `assets/league.js`・`assets/pro.js`・`assets/live.js`・league.js を読む生成（`generate_houou_pages.py`・`generate_pro_pages.py`・`generate_saikyo_pages.py`・`generate_live_pages.py`・`scripts/lib/results.py`）を変えているのは work/1204-prp-nenpyo だけ。中身は `assets/pro.js` の年表の折りたたみの行の数え方（1行）と `generate_pro_pages.py` の年表の部分で、script の行・mjSearch とは別の箇所。止まる条件に当たらない

### 洗い出し（`git grep 'league.js'`・`git grep mjSearch`）

- mjSearch を使う JS: `assets/league.js`（IIFE の先頭で `mjSearch.normalize`、候補の loadIndex()・matches()）・`assets/pro.js`（表の絞り込み・比較ページの候補）・`assets/live.js`（人名の候補）。ほかに mjSearch を読むのはテスト（`scripts/tests/test_search_match.py`・`test_live_pages.py`）。`assets/saikyo.js`・`assets/log.js`・`scripts/lib/results.py` はコメントで league.js の normalize() と同じと書くだけで、mjSearch を読まない
- league.js を読む生成物（cloudflare 取り込み後の作業ブランチ）: houou/ 13・ouka/ 12・jwrc/ 12・wrcr/ 12（`generate_houou_pages.py` の `head()`）、pro/ 1,100（`generate_pro_pages.py` の `head()`。league.js → pro.js の順）、saikyo/ranking/ 6（`generate_saikyo_pages.py` の `ranking_head`。検索欄は無いが、league.js の IIFE の先頭が mjSearch を読むので要る）、live/index.html 1（LVP-84 の `generate_live_pages.py` の `extra_head()`）
- `scripts/tests/test_saikyo_vs.py` は league.js の文字から `normalize()` を切り出して比べていたので、読む先を `assets/search_match.js` にした（関数の字下げは同じ1タブ）

### 直し（手順2）

- `_headers` には非 vendor の assets/ の規則が無い。本番の応答（2026-12-06、`curl -sI`、UA に mj-internal）は `assets/league.js`・`pro/`・`houou/players/` とも `cache-control: public, max-age=0, must-revalidate`（ETag あり）で、毎回確かめ直す。vendor は `max-age=2592000`。古い league.js が残るのは、HTML と JS の取得の間に本番が変わったときなどに限られる
- `assets/search_match.js`（新）: league.js の先頭の mjSearch（normalize・keys・hit・rank）をそのまま移した。ページでは `const` で宣言せず `globalThis.mjSearch` に置き、既にあれば置き換えない（古い league.js の `const mjSearch` と宣言がぶつからないため。代入で作った global のプロパティは configurable なので、後から読む古い league.js の `const` の宣言は SyntaxError にならず、その const が使われる）。node では `module.exports` だけを返す
- `assets/league.js`: 先頭の mjSearch を外し、node の `module.exports.search` は `require('./search_match.js')`。IIFE の中で `const mjSearch = globalThis.mjSearch || require('./search_match.js')`
- `assets/pro.js`・`assets/live.js`: node の require の先を `./search_match.js` にした
- 生成: houou/ 系の `head()`・pro/ の `head()`・saikyo/ranking/ の `ranking_head` は league.js の前に search_match.js を読む。live/ のトップは league.js の代わりに search_match.js を読む
- `assets/live.js`: 0件の文を `syncCount()` で出す。候補が出ている間（`#live_suggest` が hidden でない）は空にし、候補を開く・閉じるたびに合わせる（決定）。`show()` のコメントを「（出ていた候補は直後の close() で閉じる）」にした（LVP-84 の2回目のレビューの提案）
- テスト: `test_live_pages.py` はトップだけが search_match.js を live.js より先に読み、live/ のどのページも league.js を読まないことを見る。`test_search_match.py` に `LoadOrderTest` を足した（git の管理下のすべての HTML で、league.js・pro.js〈と live/ のトップの live.js〉を読むページは search_match.js を1回、それより先に読む。live/ のトップは league.js を読まない）。直す前の生成物では `LoadOrderTest` が 1,157 ページで落ちることを見た（再生成の前）
- コミット f3a7a4a14c。再生成は `regenerate-page.yml` を target_page「houou_pages ouka_pages jwrc_pages wrcr_pages pro_pages saikyo_pages live_pages」で1回（実行中・待ちのワークフローが無いことを見てから、04:10 UTC）
- ローカル（写しの live/index.html に新しい head を差し込んだもの）で (a) の動きを確かめた: 「なつめ」で候補2行・0件の文なし、Enter で候補が閉じて0件の文が出る。「natsume」→ Escape も同じ。「多井」は候補なし・行41・文なし。行も候補も無い語は文が出る

### 再生成・テスト・プレビュー（手順2）

- 再生成: run 47606874990 は success。bot のコミット 37da07bc33 で HTML 1,156（houou 13・ouka 12・jwrc 12・wrcr 12・pro 1,100・saikyo 6・live 1）と sitemap-pages.xml・sitemap-pro.xml・sitemap-saikyo.xml が変わった
- 再生成の後のテスト: `python3 -m unittest discover -s scripts/tests` は Ran 2664 tests OK（test_search_match.py の3件を含む）。`node --test .github/actions/upsert-issue/test/*.test.js .github/actions/worker-tests/test/*.test.js scripts/tests/js/*.test.js` は pass 60・fail 0
- プレビュー: Workers Builds: mj（37da07bc33）は success で、要約に Preview URL がある（URL は最終報告にだけ書く）。headless Chromium（UA に mj-internal）。本番は `?v=<時刻>` 付き

機械的な確かめ（マージの条件）:

| 項目 | 確かめ方 | 結果 |
|---|---|---|
| (a) 候補が出ている間は0件の文が出ない | プレビューの live/ を 360・375px で開き、各語を打って `#live_count` の文字・候補の数・行の数を読む | 「なつめ」「natsume」は候補2行・文は空。Enter（なつめ）・Escape（natsume）の後は候補が閉じて「該当する対局はありません」。「多井」は候補0・行41・文は空。行も候補も無い語（「zzqq存在しない」）は「該当する対局はありません」。両方の幅で同じ。通る |
| (b) 16人の件数と行の数、キーの動き | LVP-84 と同じスクリプトを使い、候補の件数・`?player=`／`?staff=` の行の数・data の数を比べる。キーの表も同じ手順 | 16人（両方の役14人）・30行で食い違い0。数は LVP-84 の表と同じ。候補を押す（二階堂瑠美の実況・解説）と `?staff=…&from=`・行4。キー: 下キー2回で2行目、上キーで1行目、選んで Enter で `?player=夏目一花&from=`・行10・欄から離れる、選ばずに Enter は `?q=` のまま、Escape は1回目で候補だけ、2回目で欄が空。LVP-84 のキーの表と同じ。通る |
| (c) 読み込みの順 | git の管理下の HTML を読み、`<script defer src>` の並びを数える（test_search_match.py の LoadOrderTest と同じ判定） | league.js・pro.js（と live/ のトップの live.js）を読むページは 1,156（houou 13・jwrc 12・live 1・ouka 12・pro 1,100・saikyo 6・wrcr 12）で、すべて search_match.js を1回、それより先に読む。外れは0。search_match.js だけを読むページは0。live/ の 1,168 ページで league.js を読むものは0。通る |
| (d) テストの全件 | 生成物のコミット（37da07bc33）の後に流した | Python 2664 OK、node pass 60・fail 0。通る |
| (e) ほかのページの検索が本番と同じ | 本番とプレビューで同じスクリプトを使い、6語（白鳥・しらとり・shiratori・樫野〈かしのなぎの旧名〉・二階堂・たか）の結果を集めた。対象は pro/ のトップ（候補の文字と表の残る行の slug の並び）・pro/compare/ の1人目の欄の候補・houou/players/ の候補。saikyo/ranking/games/ は検索欄が無い（league.js は順位の表のために読む）ので、行の数と mjSearch があることを見た | 20項目すべて本番と同じ（例: pro「たか」候補10・行62、比較「たか」20、houou「樫野」は「該当する選手がいません」〈houou/ の索引は旧名を持たない。本番も同じ〉）。ページのエラーは0（Cloudflare Web Analytics の失敗は除く）。通る |
| (f) 古い league.js が残っていても動く | Playwright の route で、プレビューの `assets/league.js` を直す前の版（origin/cloudflare の版。本番の配信と cmp で同じ）に差し替え、houou/players/・pro/・pro/compare/・saikyo/ranking/games/ を開いた（4回差し替えた） | SyntaxError を含むページのエラーは0。global の mjSearch（search_match.js）があり、古い league.js の `const mjSearch` がそれを隠して使われている。(e) と同じ20項目も本番と同じ。通る。対照: 空のページで `const mjSearch` か `var mjSearch` の後に `const mjSearch` を読むと「Identifier 'mjSearch' has already been declared」の SyntaxError が出る。`globalThis.mjSearch = …` の後なら出ない（この形を選んだ理由） |
| (g) 横スクロール | (a) と同じ開き方で `document.documentElement.scrollWidth` を読む | 360px は 360、375px は 375（すべての語で）。通る |
| (h) 生成物の差分 | 37da07bc33 の前後を比べ、HTML ごとに search_match.js の1行（live/ は league.js の1行を消したもの）を除いて残る行を数えた | HTML 1,156 のすべてで、search_match.js の行の追加（live/index.html はそれと league.js の行の削除）だけ。sitemap の3ファイルは `<lastmod>` の行だけ（2026-12-06 に。pages 47・pro 326・saikyo 6 行。ページが変わったので再生成の手順が付け直したもの）。想定外の行は0。通る |

### レビュー（docs/notes/self-review.md）

1回目（新しい文脈のサブエージェント。対象 origin/cloudflare..37da07bc33 の docs/logs を除く差分。観点: 決定どおりか・古い league.js の残りで壊れないか・生成とテストの漏れ）。要修正は0。

| # | 指摘 | 扱い |
|---|---|---|
| 1 | 古い HTML（search_match.js を読まない）に新しい league.js が当たると、`globalThis.mjSearch` も `require` も無く ReferenceError で検索が止まる | 直さない。HTML も非 vendor の assets/ も `max-age=0, must-revalidate` で、起きるのはデプロイの切り替わりの間に読み込んだときだけ。再読み込みで直る |
| 2 | league.js の `typeof document === 'undefined'` の return のコメントが分けた後の形と合わない | 583edd19fe で直した |
| 3 | live/ の索引を読み込むまでの間、候補が出ず0件の文が一瞬出る | 直さない（候補は索引を読んだ後に出る。決定の「候補が出ている間」に当たらない） |
| 4 | 0件の文を同じ文で書き直し、role="status" の読み上げが重なりうる | 583edd19fe で、同じ文なら書かないようにした |
| 5 | LoadOrderTest の正規表現が `/assets/`（ルート相対）を拾わない | 583edd19fe で直した |
| 6 | test_saikyo_vs.py の変数名 `LEAGUE_JS` が中身（search_match.js）と合わない | 直さない（変更行を最小にする） |
| 7 | static-generation.md「ページの一覧」の houou・pro の行が search_match.js を挙げていない | 5c19967a0c で直した |

2回目（対象 630a44b58d..5c19967a0c の docs/logs を除く差分）。Python 2664 OK・node 35 pass を流し、全 HTML で LoadOrderTest の数え方を前後の正規表現で比べた（判定に効くページは 1,156 で同じ）。要修正は0。

| # | 指摘 | 扱い |
|---|---|---|
| 1 | 同じ処理の中の「文を書く → すぐ消す」往復（`show()` の先頭の `close()`、`choose()` の `close()` → `render()`）は、同じ文を書かない処理では防げない。画面には出ないが role="status" の変更は2回起きる。候補が出ていた語を消して全文検索で当たる語を貼ると、debounce の120ms の間だけ古い0件の文が出る | 2回目の後にコードを直すとレビューされない差分になるため直さない。#705 のコメントに提案として残す |
| 2 | LoadOrderTest の正規表現が `data-src=` を拾い、単引用符・クエリ付きを拾わない（今の HTML に該当なし） | 同上（テストの提案。#705 のコメントに残す） |
| 3 | pro-pages.md が league.js にも `searchKeys()`・`queryMatches()` があるように読める | bc774798c4 で直した（docs のみ） |

### 最新のプレビューでの確かめ直し（5c19967a0c）

Workers Builds: mj（5c19967a0c）は success。配信の live.js に `countEl.textContent !== text` がある。(a)・(g)（360・375px）、(b)（16人・30行で食い違い0、前回と同じ。キーの表も同じ）、(e)（20項目が本番と同じ、エラー0）、(f)（古い league.js に4回差し替え、エラー0・`lexicalIsOld` true・結果は本番と同じ）をすべて繰り返し、すべて通った。docs のみの bc774798c4 は配信物を変えない。

### マージ・本番の確かめ（手順3）

- マージの前の fetch で origin/cloudflare が b3d4d1e6ae（CHAT-1206-PRP-106 のログと docs/decisions/pros.md のみ）に進んでいたので merge で取り込んだ（8c3ad52f59。衝突なし）。push の直前に再 fetch して `git merge-base --is-ancestor origin/cloudflare HEAD` が真なことを確かめ、`git push origin work/1206-lvp:cloudflare` で b3d4d1e6ae..8c3ad52f59 にした
- 8c3ad52f59 の check-runs: Workers Builds（mj・mj-ask・mj-scheduler・mj-pros-redirect）・regenerate・sync は success、notify・patrol は skipped。regenerate は cloudflare にコミットを足さなかった。直後に別のセッションのマージ（65262578b6、workers/ask と docs のみ）が入ったが、配信の assets/ と HTML は変えない
- 本番（https://ryoei.pro、`?v=<未使用の値>`、UA に mj-internal、headless Chromium）。live/ のトップの HTML は search_match.js → live.js の順で読み、league.js を読まない。pro/ は search_match.js → league.js → pro.js

| 項目 | 結果 |
|---|---|
| (a) | 360・375px とも、「なつめ」「natsume」は候補2行・文は空。Enter・Escape の後は「該当する対局はありません」。「多井」は候補0・行41・文は空。「zzqq存在しない」は「該当する対局はありません」。scrollWidth は 360・375。ページのエラー0。通る |
| (b) | 16人・30行の候補の件数・選んだ先の行の数・data の数は、プレビュー（5c19967a0c）の結果と完全に同じ（食い違い0）。キーの表（360・375px）も同じ。コンソールのエラーは Cloudflare Web Analytics の beacon.min.js の読み込みの失敗だけ（除く対象）。通る |
| (e) | 6語・20項目が直す前の本番の結果と同じ。エラー0。通る |

- 2回目のレビューの提案（0件の文の書き直しの往復、LoadOrderTest の正規表現）は #715 に起票した

## 報告

- 状態: 完了
- ブランチ: work/1206-lvp
- ログ: https://github.com/retroeater/mj/blob/work/1206-lvp/docs/logs/CHAT-1206-LVP-85.md
- 比較URL: https://github.com/retroeater/mj/compare/c5dd77a37d...8c3ad52f59
- 確認用URL: https://ryoei.pro/live/
- マージ: 済（cloudflare 8c3ad52f59。マージ前の (a)〜(h) と本番の (a)(b)(e) はすべて通った）
- issue: #705（決定と本番の確かめをコメントして閉じた）、#715（2回目のレビューの提案2点を起票）
- 判断が必要なこと: なし
- 未確認の項目: iPhone の Safari の変換中の Enter（実機が無く確かめていない）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 65262578）: https://github.com/retroeater/mj-logs/tree/main/guide/65262578

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/65262578/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/65262578/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/65262578/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/65262578/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/65262578/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/65262578/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/b64af965.md
