# CHAT-1207-FLT-03

- 着手日時: 2026-12-07
- 対象issue: 未定（手順1で検索・起票）
- ブランチ: work/1207-flt-live
- 着手時HEAD: a537713de

## 指示

【Claude作成】Claude Code 向け指示：放送対局の題名のプルダウンをやめ、トップの検索欄の右に pro/ と同じ絞り込みのアイコン（★お気に入り・タイトル戦・年・公開・配信・ステージ）を置いてプレビューで止まる Chat-Ref: CHAT-1207-FLT-03 マージ: 判断待ちで止まる（見た目の変更なので、平野さんがプレビューを見てから決める） 貼る時機: いつでも（CHAT-1207-FLT-01・FLT-02 とは作業ブランチを分けてあるので、別のセッションに貼る） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1207-flt-live の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1207-flt-live を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
放送対局（live/）のトップ・タイトル戦・期のページで、題名を兼ねたプルダウン（「放送対局 ▾」「十段戦 ▾」「第43期十段戦 ▾」、`build_picker()` と下からのシート）をやめる。トップには、連盟プロ（pro/ のトップ）と同じ絞り込みのアイコンを検索欄の右に置き、6つの条件で対局の一覧を絞れるようにする。
決定（2026-12-07、平野さん）

* 連盟プロで採用した、検索欄の右の「絞り込み」アイコンを放送対局にも採用する。題名から選ぶ形（題名のプルダウン）はやめる（12:01）
* タイトル戦・期のページ（検索欄が無いページ）は、題名の ▾ をやめて題名を文字だけにする（案 A、12:44。横の移動はパンくずとトップの絞り込みで行う）
* トップの絞り込みの条件は「★お気に入り」「タイトル戦」「年」「公開」「配信」「ステージ」（12:44〜12:51）
   * 「公開」の値は「無料」「メンバー限定」（12:47）
   * 「配信」の値は「ライブ」「動画」（12:47）
   * 「ステージ」の値は「決勝」1つ（12:51。トップの段「決勝」と同じ対局）

前提（チャット側。平野さんの決定ではない）

* 今の形は docs/notes/live-page-design.md の「トップ・タイトル戦・期」の節と「2-8」（検索の動き）、`scripts/generate_live_pages.py`（`build_picker()`・`build_search()`・`build_top_rows()`・`build_top()`）、`assets/live.js`（`bindSheet()`・`readParams()`・`matchesEntry()`、`?q=`・`?player=`・`?staff=`）。トップは 題名のボタン → 検索欄 → 段（ライブ・動画・決勝）→ 全件の行（検索したときだけ出る `#live_list`）。実物で確かめ、記述と違えば実物に合わせる
* pro/ のトップの形（手本）: 検索欄の段に検索欄・絞り込みのアイコン（`#pro_filter`、`scripts/lib/icons.py` の `line_icon()` の横向きのスライダー）。絞り込みなしはアイコンだけ。絞り込み中はアイコンを強調の色にして右上に件数の丸（掛けているカテゴリの数）、検索欄の段の下に何で絞っているかの1行と右端の「✕ 解除」。アイコンを押すとカテゴリの一覧のシート（B 案。行を押すとそのカテゴリの値のチップ、「‹ 戻る」、右上の ✕ で閉じる）。カテゴリの中は複数選択、カテゴリの間は AND。docs/notes/pro-pages.md「トップ」と `assets/pro.js`。同じ部品（CSS の class・アイコン）を使い、JS は `assets/live.js` に写す案（pro/ の生成物・`assets/pro.js` を変えずに共通化できるなら、それでもよい）
* トップの題名: 見える h1 を「放送対局」にする（今の読み上げ用の h1 と同じ語）。シートの「すべての放送対局」の行はなくなる
* 絞り込み中は、検索したときと同じく段（`#live_home`）を隠し、全件の行（`#live_list`）から当たる行だけを出す（今の件数の文 `#live_count` もそれに合わせる）。検索の語と絞り込みは AND
* 条件ごとの当て方（行は対局のページ1つ。1つのページに動画が複数あることがある）:
   * 「タイトル戦」: 値はトップの今のシートの大会の並び（表示順、22大会）。行の大会で当てる
   * 「年」: 値は行の日付の年の新しい順。案は「その対局の動画のどれかの日付がその年」（年をまたぐ対局は両方の年で当たる）。年をまたぐ行の件数と例を報告に書く
   * 「公開」: 「無料」はメンバー限定でない動画が1本でもある行、「メンバー限定」はメンバー限定の動画が1本でもある行（両方に当たる行がある）。件数を報告に書く
   * 「配信」: 「ライブ」は段「ライブ」と同じ判定（`is_live`）の動画が1本でもある行、「動画」は段「動画」と同じ判定の動画が1本でもある行
   * 「ステージ」: 「決勝」は段「決勝」と同じ判定（`p.slug == FINAL_SLUG`）
   * 「★お気に入り」: 値は「お気に入りの選手」1つ（pro/ と同じ）。pro/ の★（localStorage の `mj:favorites`、値は `[{"slug", "name"}]`、`assets/pro.js` の `FAV_KEY`）を読むだけで書かない。行の対局者（実況・解説は含めない案）に★の `name` が入っている行だけを出す。URL には載せない。localStorage が使えない・★が0人のときの出し方は pro/ のトップにそろえる
   * 当て方に要る値は、行の `data-info` の文字から推さず、行に専用の data 属性で焼き込む案（生成の段で判定が決まっているため）
* URL: `?q=`・`?player=`・`?staff=` は今のまま働かせる（pro/ の個別ページ・AI 検索からのリンクがある）。新しい条件は pro/ の絞り込みの URL と同じ考え方で、カテゴリごとのキーに値を「,」でつなぐ形（キーの名前は Code の案）
* タイトル戦・期のページ: `build_picker()` の ▾・シート・スクリム・JS の結び付けを外し、題名を同じ文字の見出しにする（パンくずは今のまま）。個別ページは今もプルダウンが無いので変えない
* 0件のときは今の検索の0件と同じ出し方
* 最小の画面幅 360px で検索欄の段が折り返さない・はみ出さない（docs/notes/design.md「最小の画面幅」）。暗い配色でも見えること
* `.mj-saikyo-n-picker`・`.mj-saikyo-n-sheet` は最強戦の年度ページも使う。CSS を消さず、live/ から使わなくなるだけにする
* docs/notes/live-page-design.md の「トップ・タイトル戦・期」と「2-8」の節、docs/notes/design.md の該当行を、新しい形に直す

手順

1. 関係する issue（「放送対局」「絞り込み」「#362」「#695」で、クローズ済みを含む）を検索し、同じ論点の open issue があれば着手中のコメントを書いてそこで扱う。無ければ起票してから着手する。未マージの work/ ブランチとの重なりを `git branch -r --no-merged origin/cloudflare` で確かめる
2. 上の決定と前提の形に直す（`scripts/generate_live_pages.py`・`assets/live.js`・`style.css`）。分岐（6つの条件の当て方・年をまたぐ行・公開の両方に当たる行・★の一致・URL の読み書き・今の `?player=`・`?staff=`・`?q=`）は `scripts/tests/`（`scripts/tests/js/live.test.js` を含む）に検査を足す。docs を直す
3. 確かめ: テスト。live/ を作り直して、差分がトップ・タイトル戦・期のページ（と共通の CSS・JS）だけで、個別ページ・最強戦・pro/・title/ の生成物が変わらないことを見る。条件ごとの当たる件数の表（6条件の値ごと）を報告に書く。headless Chromium（UA に mj-internal）で 360px・1280px、明るい・暗い配色の、トップの絞り込みなし／「タイトル戦: 十段戦」と「ステージ: 決勝」／「公開: 無料」と「年: 2025」／★お気に入り（テスト用に localStorage へ2人を入れる）／シートを開いたところ／タイトル戦のページ／期のページ、の画面写真をログのフォルダに残す。CLAUDE.md の自己レビュー（docs/notes/self-review.md）を行い、プレビューで止まる

止まる条件

* 決定に無い形を選ぶ必要が出た（6つの条件以外を足す・値を変える・タイトル戦や期のページに検索欄や絞り込みを置く、など）。そこまでの形を作業ブランチに残し、画面写真と選択肢を報告に書く
* live/ のトップ・タイトル戦・期のページ以外（個別ページ、最強戦の年度ページなど `.mj-saikyo-n-*`・`.mj-houou-sheet` を使うページ、pro/・title/）の生成物や見え方が変わる
* `?q=`・`?player=`・`?staff=` のリンクの動きが変わる
* 360px で検索欄の段が折り返す・はみ出す
* テストが通らない（変更と無関係な失敗は、原因を報告に書いて止まらない）
* （未マージの work/ ブランチとの重なり）未マージの work/ ブランチが `scripts/generate_live_pages.py`・`assets/live.js`・`style.css` の同じ行・関数・節を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く。対象が複数なら重なる対象だけ外して進め〈外したものと理由を報告に書く〉、全部が重なるときだけ止まる、#277）
* origin/cloudflare の取り込みで衝突した: `docs/decisions/*.md`・`docs/logs/` の末尾の追記どうしと生成物は docs/notes/branch-operations.md のとおり解く。両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり（プレビューで止まる）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1207-FLT-03.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 0. 「指示」欄の末尾と指示文の最後の行が一致（「不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。」）
- 冒頭の雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし。貼る時機は「別のセッションに貼る」だが、FLT-02 を終えた同じセッションに貼られた（作業ブランチは分けた）
- 着手前の確認: 同じ Chat-Ref のコミットなし。`work/1207-flt-live` はリモートに無く、origin/cloudflare（a537713de）から作った
- 1. issue: 「放送対局 絞り込み」「放送対局 プルダウン」「live 絞り込み」「放送対局 題名」で検索。#362・#695 はクローズ済みで、同じ論点の open issue は無い。#721 を起票して着手中のコメント
  - 未マージの work/ との重なり: work/1204-prp-nenpyo（style.css の年表の節）、work/1205-top（design.md の別の行）、work/1207-flt（style.css の変数のセレクタ・表のページの余白・質問欄、design.md の別の行）、
    work/1207-flt-title（style.css の pro/ の絞り込みの部品の規則を `:is(.mj-pro, .mj-title)` に広げた行、design.md の title/ の行）。generate_live_pages.py・live.js を変えている未マージのブランチは無い
  - work/1207-flt-title と同じ行（`.mj-pro .mj-pro-filter-btn` など）を live/ のために広げると取り込みで衝突するので、その行は変えず、live/ の検索欄の段・1行・シートを `<div class="mj-pro mj-live-n-filter">` で包んで pro/ の規則をそのまま当てた（`.mj-pro` の根の規則はリーグの色の変数だけ）。live/ だけの規則は style.css の放送対局の節に置いた
  - regenerate.py の `SHARED_GENERATORS` も、FLT-02 が `title_pages` を足した行の隣を避けて `exam_episodes` の後ろに置いた
- 2. 実装（e7c3f4f7c）
  - `scripts/generate_live_pages.py`: `build_picker()`・`title_items()` と題名のシートの定数を消し、題名は `page_heading()`（`.mj-saikyo-n-page-title`、28px 太字の文字だけ）。トップは h1「放送対局」→ 検索欄の段（検索欄・絞り込みのアイコン・人名の候補）→ 絞り込み中の1行 → シート → 件数の文 → ★0人の案内 → 段 → 全件の行。
    シートは `filter_sheet()`（pro/ の `FAV_FACET`・`SHEET_TITLE`・`CLEAR_LABEL`・`FAV_EMPTY`・`CHEVRON`・`close_button()` を読む）。行の値は `filter_values()` で、トップの行の `data-taikai`・`data-year`・`data-access`・`data-stream`・`data-stage`（空なら属性を省く）
  - pro/ の生成が live/ を読むので import が循環する（pro → live → pro）。live/ では pro の属性を関数の中でだけ読む（モジュールの読み込みの段では読まない）。どちらを先に読んでも import が通ることを確かめた
  - `assets/live.js`: 題名のシートの `bindSheet()` を消し、pro.js の絞り込みの純関数（`parseFilter`・`filterQuery`・`toggleFilter`・`filterMatches`・`filterCount`・`valuesSummary`・`filterSummary`）と `favNames`・`rowFilterValues` を写して書き出す。
    `render()` は「検索（語・人）と絞り込みの重ね掛け」に。URL は絞り込みのクエリの後ろに今までの `?q=`・`?player=`・`?from=`。シートの開閉・画面の切り替えは `bindFilter()`（pro.js・title.js と同じ動き）
  - URL のキー（Code の案）: `taikai`（title/ の入口〈#720〉と同じ語）・`year`・`access`（`free`・`members`）・`stream`（`live`・`video`）・`stage`（`final`）
  - `style.css`: 放送対局の節に、検索欄の段の2列・アイコンの右端・カテゴリの行のボタンの初期化・大会名のチップ（`minmax(96px, 1fr)`、収まらなければ2行）。検索欄と行の面の間の 16px は `.mj-live-n-search ~ section` を `.mj-live-n-filter ~ section` に。`.mj-saikyo-n-picker`・`.mj-saikyo-n-sheet` の CSS は消していない
  - `scripts/regenerate.py`: `SHARED_GENERATORS["live_pages"] = ("pro_pages",)`
- テスト: `test_live_pages.py`（`FilterTest`: 年をまたぐ・公開と配信の両方・単一の値・トップの行だけの data・シートの6カテゴリと値・タイトル戦と期の題名。`test_layout` に h1 と絞り込み）、`live.test.js`（重ね掛け・年をまたぐ行・公開の両方・★の一致〈実況では当てない・0人〉・壊れた★・URL の読み書きと往復・絞り込みと一緒の `?q=`・`?player=`・`?staff=`・値の押し方・要約）。
  `test_search_clear.py` は `build_search()` の引数が増えたので呼び方だけ直した。変更前のコード（a537713de）で新しい検査が落ちることを確かめた（Python 7件、JS はファイルごと）。全体 2704 件 OK、node 50 件 OK
- docs（7644edb84）: live-page-design.md の 2-8 に「トップの絞り込み」、段の「大会から探す」と 2-10 の「トップ・タイトル戦・期」の題名の記述。docs/notes/design.md には live/ の題名のプルダウンを書いた行が無かった（最強戦の年度ページ・houou/ の順位変動の行だけ）ので変えていない
- 3. 作り直し: regenerate-page.yml（live_pages）を dry_run・compare_ref origin/cloudflare → 新旧で中身の違うファイルはトップ1・タイトル戦21・期177 の 199件だけ（個別 970 は同じ。_redirects・data/ も同じ）。本実行（4c9253fdf）で同じ 199件と sitemap-live.xml（変わったページの lastmod の 194行）
- 画面写真（`CHAT-1207-FLT-03/`、headless Chromium・UA に mj-internal）: 360・1280 × 明・暗 × トップ／タイトル戦: 十段戦＋ステージ: 決勝／公開: 無料＋年: 2025／★（佐々木寿人・清水香織を localStorage に）／シート（一覧と、タイトル戦の値で十段戦）／タイトル戦のページ（十段戦）／期のページ（第43期十段戦）。変更前はトップ・タイトル戦・期（`-before`）
  - 実測: どの幅・配色でも検索欄とアイコンの上端が同じ（115px）・横のはみ出しなし。十段戦＋決勝 5行（丸 2）、無料＋2025 76行（丸 2）、★ 138行（丸 1）、十段戦 90行。絞り込み中は段を隠す。URL は `?taikai=judan&stage=final`・`?year=2025&access=free`（カテゴリの並びで書き直す）
  - 絞り込み中の1行は 360px で2行に折り返すことがある（「タイトル戦: 十段戦・ステージ: 決勝」。検索欄の段は折り返さない）
- 検索のリンク: `?q=十段戦`・`?q=十段戦 決勝 2025`・`?player=佐々木寿人&from=…`・`?player=佐々木寿人`・`?staff=古橋崇志`・`?q=該当しない語xyz`・`?name=清水香織`・クエリなし の8件で、出る行・検索欄・書き直した URL・段・0件の文が変更前と同じ
- 重ね掛け: `?taikai=judan&q=決勝` は0行で「該当する対局はありません」（十段戦の決勝は「十段位決定戦」の名前で、変更前の「十段戦 決勝」の検索も0行）。★0人は pro/ と同じ案内だけで0件の文は出さない。「解除」で段に戻りアイコンへフォーカス。`?player=…&stage=final` は 17行、続けて検索欄に打つと人の絞り込みが外れ、絞り込みは残る
- 他のページ: pro/（シートの一覧・値まで開く）・saikyo/2025/（年のシート）・title/・title/houou/・houou/・live/ の個別ページ2つ を、変更前と全ページの画面写真（写真の画像は隠す）で比べ、360・1280 × 明・暗の全 40 件が一致
- 告知動画の撮影（`scripts/promo_video/live/capture.mjs`、2026-11-29）は場面6で `#livePicker`・`#liveSheet`（タイトル戦の題名のシート）を押している。この変更の後の本番では場面6が動かない（指示の範囲外なので変えていない）

- 自己レビュー（新しい文脈のサブエージェント1回、対象 `a537713de..HEAD` の live.js・generate_live_pages.py・style.css・regenerate.py・テスト・生成した live/ の3ページ、観点: 状態と URL・検索との重ね掛け・キーとフォーカス・storage・`.mj-pro` の包みが拾う規則・循環 import・CSS・規約・テスト）

  | 指摘 | 重さ | 対応 | 証跡 |
  | --- | --- | --- | --- |
  | 360px で検索欄の例文「タイトル戦・選手・実況・解説等で検索」の末尾が切れる（欄が 288px → 251px） | should-fix | 直さない（はみ出し・折り返しは無い。判断が必要なことに書く） | `live-top-360-*-after.png` |
  | 行を出す判定（検索・人・絞り込みの重ね掛け）と★0人のときの0件の文に検査が無い | should-fix | 直した（c2102b0bc。`rowVisible()`・`showNoMatch()` に切り出し、node で検査） | node 52件 OK。`?q=` などの8件と重ね掛けの7件を作り直した後も同じ結果 |
  | ★のカテゴリ名を `"fav"` と `pro.FAV_FACET` で混ぜて書いている | nit | 直した（`FAV_FACET` の定数にし、pro/ と同じ値かを検査） | テスト全体 2705 件 OK |
  | `FilterTest` の前の空行が3行 | nit | 直した | — |
  | アイコンの `margin-right: -11px` で、絞り込み中の淡い丸とフォーカスの輪が面の右端より 11px 外に出る（title/ の入口と同じ） | nit | 直さない（絵の右端をそろえる pro/ の形のまま） | — |
  | pro/ の生成を変えるたびに `--changed` で live/ も作り直す | nit | そのまま（部品を借りるため意図どおり） | — |
  | 絞り込み中の1行が値の多いとき 360px で2行になる | nit | そのまま（pro/ と同じ。検索欄の段は折り返さない） | `live-judan-final-360-*-after.png` |

  問題なしとされた点: `.mj-pro` の包みが当てる規則は意図した部品だけ（`grep '\.mj-pro '` の全件）・循環 import（どちらを先に読んでも、どちらを `__main__` にしても通る）・件数の独立の数え直し・URL の書き方・Esc・`/`・Tab の循環・解除のフォーカス・★0人・storage・localStorage が使えないとき・暗い配色・個別ページの HTML が変わらないこと・`.mj-saikyo-n-picker` の CSS が残ること・規約。往復は1回で止めた
- プレビュー: c2102b0bc の Workers Builds と check（check-assets）が success。プレビューの HTML に `#live_picker` と「ステージ」の値、タイトル戦のページに題名のプルダウンが無いこと、live.js に修正が入っていることを確かめた（ブラウザでの見え方は手元の画面写真まで）
- 決定を `docs/decisions/live.md` に足した

## 報告

- 状態: 判断待ち / 続き: CHAT-1207-FLT-06
- ブランチ: work/1207-flt-live
- ログ: https://github.com/retroeater/mj/blob/work/1207-flt-live/docs/logs/CHAT-1207-FLT-03.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1207-flt-live
- 確認用URL: ターミナルへの最終報告に書いた（c2102b0bc のプレビュー）
- マージ: 未（指示のとおりプレビューで止まる）
- issue: #721（着手中のコメントと状況のコメント）
- 判断が必要なこと:
  - マージするか（プレビューの `/live/`、`/live/?taikai=judan&stage=final`、`/live/?access=free&year=2025`、`/live/judan/`、`/live/judan/43.html` などで確かめてほしい）
  - 当たる件数（生成した live/ のトップの 970 行。2026-12-07 時点）:

    | 条件 | 値と件数 |
    | --- | --- |
    | タイトル戦（21） | 麻雀グランプリMAX 168・WRCリーグ 93・十段戦 90・桜蕾戦 82・プロクイーン 79・若獅子戦 67・麻雀日本シリーズ 63・女流プロ麻雀日本シリーズ 62・WRC-Rリーグ 51・鸞和戦 42・達人戦 39・麻雀マスターズ 35・紅龍戦 23・王位戦 18・リーチ麻雀世界選手権 12・小島武夫杯帝王戦 11・新人王戦 9・女流桜花 9・鳳匠戦 7・昇龍戦 6・鳳凰戦 4 |
    | 年（13） | 2026年 157・2025年 167・2024年 153・2023年 157・2022年 111・2021年 56・2020年 37・2019年 45・2018年 37・2017年 22・2016年 16・2015年 20・2014年 22 |
    | 公開 | 無料 647・メンバー限定 611（両方に当たる行 288） |
    | 配信 | ライブ 620・動画 649（両方に当たる行 299） |
    | ステージ | 決勝 151 |
    | ★お気に入り | 端末ごと（試しに佐々木寿人・清水香織の2人で 138） |

  - 年をまたぐ行は 30（例: 「2024女流プロ麻雀日本シリーズ 決勝」が 2024年と 2026年、「第3期達人戦 決勝」が 2025年と 2026年、「第15期WRCリーグ 決勝」が 2024年と 2025年。後から公開した動画の年でも当たる）
  - 「タイトル戦」の値は 21（指示文の「22大会」は、今のシートの行〈「すべての放送対局」＋21大会〉の数と思われる）
  - URL のキーの名前（Code の案）: `taikai`・`year`・`access`（free・members）・`stream`（live・video）・`stage`（final）
  - 360px で検索欄の例文の末尾が切れる（アイコンの分だけ欄が狭い。はみ出し・折り返しは無い）。短くするかどうか
  - 告知動画の撮影 `scripts/promo_video/live/capture.mjs` の場面6（タイトル戦の題名のシート）が、マージ後の本番では動かない。撮り直すときに直すかどうか
  - work/1207-flt-title と style.css の同じ行（pro/ の部品の規則）を変えないよう、live/ は `.mj-pro` の包みで pro/ の規則を当てた。両方がマージされた後に、`:is(.mj-pro, .mj-title)` に寄せるかどうか
  - 既存の漏れ: `generate_live_pages.py` は `generate_saikyo_pages` も読むが `SHARED_GENERATORS` に無い（今回は pro_pages の分だけ足した）
- 未確認の項目: iPhone の Safari などの実機での見え方（手元の headless Chromium の画面写真まで）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 7233b9c7）: https://github.com/retroeater/mj-logs/tree/main/guide/7233b9c7

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/7233b9c7/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/7233b9c7/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/7233b9c7/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/7233b9c7/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/7233b9c7/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/7233b9c7/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/9961f55d.md
