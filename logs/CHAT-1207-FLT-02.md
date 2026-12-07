# CHAT-1207-FLT-02

- 着手日時: 2026-12-07
- 対象issue: 未定（手順1で検索・起票）
- ブランチ: work/1207-flt-title
- 着手時HEAD: 9961f55d2

## 指示

【Claude作成】Claude Code 向け指示：タイトル戦の入口の題名の年のプルダウンをやめ、検索欄の右に pro/ と同じ絞り込みのアイコン（★お気に入り・年・タイトル戦）を置いてプレビューで止まる Chat-Ref: CHAT-1207-FLT-02 マージ: 判断待ちで止まる（見た目の変更なので、平野さんがプレビューを見てから決める） 貼る時機: いつでも（CHAT-1207-FLT-01 とは作業ブランチを分けてあるので、別のセッションに貼る。CHAT-1207-FLT-03 とも並行してよい） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1207-flt-title の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1207-flt-title を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
タイトル戦の入口（title/）で、題名を兼ねた年のプルダウン（「現タイトルホルダー ▾」、`#title_year` と下からのシート）をやめる。代わりに、連盟プロ（pro/ のトップ）と同じ絞り込みのアイコンを検索欄の右に置き、条件「★お気に入り・年・タイトル戦」で入口の写真カードを絞れるようにする。
決定（2026-12-07、平野さん）

* 連盟プロで採用した、検索欄の右の「絞り込み」アイコンをタイトル戦にも採用する。題名から選ぶ形（題名のプルダウン）はやめる（12:01）
* タイトル戦（入口）の絞り込みの条件は「★お気に入り」「年」「タイトル戦」の3つ（12:44）
* タイトル戦の大会ページ・期ページには題名のプルダウンが無いので、変えない（12:44。チャット側が確かめた事実を伝え、平野さんが入口の条件だけを答えた）

前提（チャット側。平野さんの決定ではない）

* 今の形は docs/notes/title-pages.md「入口の年の切り替え（#277）」と「検索（#364）」の節（`scripts/generate_title_pages.py`・`assets/title.js`。題名のボタン `#title_year`、シート `#title_year_sheet`、年を選ぶと `title/years.json` を読み `?year=` を書き換える）。実物で確かめ、記述と違えば実物に合わせる
* pro/ のトップの形（手本）: 検索欄の段に検索欄・絞り込みのアイコン（`#pro_filter`、`scripts/lib/icons.py` の `line_icon()` の横向きのスライダー）。絞り込みなしはアイコンだけ。絞り込み中はアイコンを強調の色にして右上に件数の丸（掛けているカテゴリの数）、検索欄の段の下に何で絞っているかの1行と右端の「✕ 解除」。アイコンを押すとカテゴリの一覧のシート（B 案。行を押すとそのカテゴリの値のチップ、「‹ 戻る」、右上の ✕ で閉じる）。docs/notes/pro-pages.md「トップ」と `assets/pro.js`。同じ部品（CSS の class・アイコン）を使い、JS は `assets/title.js` に写す案（title.js は最強戦と共通化しない今の方針のまま。pro/ の生成物・`assets/pro.js` を変えずに共通化できるなら、それでもよい）
* 題名: 見える h1 を「タイトル戦」にする（大会ページの題名と同じ 28px 太字の形〈`page_title_html()`〉か、pro/ の h1「連盟プロ」と同じ形かは、入口の今の余白に合う方を選んで報告に書く）。読み上げ用の h1 を年で替える今の動き（「タイトル戦 2025年優勝者」）とタブの題名の切り替えは残す
* 「年」: 1つだけ選ぶ（既定は「現タイトルホルダー」。値は今のシートの項目と同じ「現タイトルホルダー」と決勝のあった年の新しい順）。`?year=` の URL・読み込む `years.json`・カードの並びは今のまま。「年」が既定のときは絞り込み中と数えない
* 「タイトル戦」: 大会を複数選べる（値は `title/search.json` の `t` の並び〈表示順〉）。選んだ大会のカードだけを出す。URL は pro/ の絞り込みの URL と同じ考え方で `?taikai=<slug>,<slug>` の形（案）
* 「★お気に入り」: 値は「お気に入りの選手」1つ（pro/ と同じ）。pro/ の★（localStorage の `mj:favorites`、値は `[{"slug", "name"}]`、`assets/pro.js` の `FAV_KEY`）を読むだけで書かない。カードの選手名（「別名」を当てた今の名前）が★の `name` と一致するカードだけを出す。URL には載せない（pro/ と同じ）。localStorage が使えない・★が0人のときの出し方は pro/ のトップ（「選手のページの ☆ で追加できます」）にそろえる案
* 0件のときは、カードの並びの所に「該当するタイトル獲得者はいません」の1行（案）
* 検索している間に本来の内容を隠す今の動き（`.mj-title-content`）は変えない。絞り込みは本来の内容（写真カード）に掛かる。検索と絞り込みを同時に使ったときの動きは、今の検索の動きを変えない形を選んで報告に書く
* 最小の画面幅 360px で検索欄の段が折り返さない・はみ出さない（docs/notes/design.md「最小の画面幅」）。暗い配色でも見えること
* 告知動画の撮影（`scripts/promo_video/title/capture.mjs`）が `.mj-title-result-toggle` などの名前を見ている。撮影が見ている名前を変えない
* docs/notes/title-pages.md の「入口の年の切り替え」の節と「検索」の節、docs/notes/design.md の該当行を、新しい形に直す

手順

1. 関係する issue（「タイトル戦」「絞り込み」「#277」「#364」で、クローズ済みを含む）を検索し、同じ論点の open issue があれば着手中のコメントを書いてそこで扱う。無ければ起票してから着手する。未マージの work/ ブランチとの重なりを `git branch -r --no-merged origin/cloudflare` で確かめる
2. 上の決定と前提の形に直す（`scripts/generate_title_pages.py`・`assets/title.js`・`style.css`）。分岐（年が既定のときの件数・★の一致・大会の複数選択・URL の読み書き）は `scripts/tests/` に検査を足す。docs を直す
3. 確かめ: テスト。title/ を作り直して、差分が入口（と共通の CSS・JS）だけであることを見る（大会ページ・期ページの生成物が変わらない）。headless Chromium（UA に mj-internal）で 360px・1280px、明るい・暗い配色の、絞り込みなし／年「2025」／タイトル戦2つ／★お気に入り（テスト用に localStorage へ2人を入れる）／年とタイトル戦の組み合わせ／シートを開いたところ、の画面写真をログのフォルダに残す。CLAUDE.md の自己レビュー（docs/notes/self-review.md）を行い、プレビューで止まる

止まる条件

* 決定に無い形を選ぶ必要が出た（3つの条件以外を足す・年を複数選べる形にする・大会ページ・期ページを変える、など）。そこまでの形を作業ブランチに残し、画面写真と選択肢を報告に書く
* title/ の入口以外のページ（大会ページ・期ページ、最強戦・live/・pro/ など `.mj-saikyo-n-*`・`.mj-houou-sheet` を使うページ）の生成物や見え方が変わる
* 360px で検索欄の段が折り返す・はみ出す
* テストが通らない（変更と無関係な失敗は、原因を報告に書いて止まらない）
* （未マージの work/ ブランチとの重なり）未マージの work/ ブランチが `scripts/generate_title_pages.py`・`assets/title.js`・`style.css` の同じ行・関数・節を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く。対象が複数なら重なる対象だけ外して進め〈外したものと理由を報告に書く〉、全部が重なるときだけ止まる、#277）
* origin/cloudflare の取り込みで衝突した: `docs/decisions/*.md`・`docs/logs/` の末尾の追記どうしと生成物は docs/notes/branch-operations.md のとおり解く。両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり（プレビューで止まる）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1207-FLT-02.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 0. 「指示」欄の末尾と指示文の最後の行が一致（「不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。」）
- 冒頭の雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし
- 1. issue: 「タイトル戦 絞り込み」「#277」「#364」で検索。同じ論点の open issue は無く、#720 を起票して着手中のコメント。
  未マージの work/ との重なり: work/1204-prp-nenpyo（style.css の年表の節）、work/1207-flt（style.css の変数のセレクタ・表のページの余白・質問欄）、
  work/1205-top・work/1207-flt（design.md の別の行）。どれも同じ行・関数・節ではないので進めた。generate_title_pages.py・title.js を変えている未マージのブランチは無い
- 2. 実装（15094e7ad）
  - `scripts/generate_title_pages.py`: 題名を `page_title_html("タイトル戦", …, h1_id="title_heading")` に（大会ページと同じ 28px 太字。pro/ の h1 と比べ、入口の今の余白〈題名→検索欄〉に合うのはこちら）。
    `year_picker_html` を `filter_sheet_html` に置き換え（pro/ の `FAV_FACET`・`SHEET_TITLE`・`close_button`・`CHEVRON` を読む）。検索欄の段を `.mj-pro-search-row`（検索欄とアイコン）にし、下に絞り込み中の1行・「✕ 解除」。
    本来の内容に `#title_fav_empty`（pro/ の `FAV_EMPTY`）と `#title_none`「該当するタイトル獲得者はいません」
  - `assets/title.js`: 年のシートの処理を絞り込みに置き換え。純関数（`parseTitleFilter`・`titleFilterSearch`・`cardMatches`・`titleFilterCount`・`toggleTaikai`・`favNames`・`cardSlug`・要約）を足して書き出す。
    年は今までどおり years.json を1回読み、読み上げの h1 とタブの題名を替える。タイトル戦はカードの行き先の slug、★はカードの名前で選ぶ
  - `style.css`: pro/ の絞り込みの部品の規則のうち要るものを `:is(.mj-pro, .mj-title)` に広げた（詳細度は同じ）。入口だけの規則（検索欄の段の2列・カテゴリの行のボタンの初期化・大会名のチップを広く〈`minmax(96px, 1fr)`、収まらなければ2行〉）
  - pro/ の生成物・`assets/pro.js` は変えていない
  - 検索と絞り込みを同時に使ったとき: 今の検索の動きを変えない形（検索している間は本来の内容〈絞り込みの結果を含む〉を隠し、絞り込みは検索結果に掛けない）
- テスト: `test_title_years.py`（シートの3つのカテゴリと並び・年は1つで既定が「現タイトルホルダー」・大会の並び・入口の題名とシート・生成物）、
  `test_title_js.py`（URL の読み書きと往復・知らない値を捨てる・年が既定のとき件数に数えない・★の一致と壊れた値・大会の複数選択・slug の読み取り・要約）。
  変更前のコード（origin/cloudflare）で新しい 17 件が落ちることを確かめた。全体 2714 件 OK
- docs（a13dce75c）: title-pages.md の「入口の年の切り替え（#277）」を「入口の絞り込み（#720。年の切り替えは #277）」に置き換え、「検索」の節に絞り込みとの関係を1句。design.md の「タイトル戦（title/）の新しい形」の行の入口の形
- 3. 作り直し: regenerate-page.yml（title_pages）を作業ブランチで dry_run・compare_ref origin/cloudflare → 新旧で中身の違うファイルは `title/index.html` の1件（8行）だけ。
  本実行（70b8c016e）で `title/index.html` と `sitemap-title.xml`（入口の lastmod が 2026-12-07 に）だけが変わった。大会ページ・期ページは変わらない
- 画面写真（`CHAT-1207-FLT-02/`、headless Chromium・UA に mj-internal）: 360・1280 × 明・暗 × 絞り込みなし／年 2025／タイトル戦2つ（鳳凰戦・十段戦）／★（石川正明・夏目一花を localStorage に）／年 2025＋鳳凰戦・王位戦／シート（一覧と、タイトル戦の値）。変更前は絞り込みなしだけ（`-before`）
  - 実測（作り直した入口）: どの幅・配色でも検索欄とアイコンの上端が同じ（115px）・横のはみ出しなし（scrollWidth = 幅）。件数は既定 21・年 2025 で 25・タイトル戦2つで 2・★で 2・年＋タイトル戦で 2。丸は既定で出ず、1・1・1・2。
    年 2025 で読み上げの h1「タイトル戦 2025年優勝者」・タブ「2025年優勝者 | タイトル戦 | …」
  - 大会名のチップが pro/ の `.mj-pro-values` の後の規則に負けて4列になっていたのを、入口の規則の詳細度を上げて3列に直した（360px）
- 他のページ: pro/（シートの一覧・値まで開く）・saikyo/2025/（年のシート）・live/（シート）・title/houou/・title/houou/41.html・houou/ を、変更前（origin/cloudflare）と全ページの画面写真（写真の画像は隠す）で比べ、360・1280 × 明・暗の全 40 件が一致
- 告知動画の撮影（`scripts/promo_video/title/capture.mjs`）が見ている `#title_filter`・`.mj-title-result-toggle`・`.mj-title-holder-card` は変えていない（`#title_select` は前から無い）

- 自己レビュー（新しい文脈のサブエージェント1回、対象 `9961f55d2..HEAD` の title.js・generate_title_pages.py・style.css・テスト・title/index.html、観点: 状態と URL・フォーカスとキー・読み込み失敗・検索との関係・aria・CSS の詳細度・規約・テスト）

  | 指摘 | 重さ | 対応 | 証跡 |
  | --- | --- | --- | --- |
  | years.json の読み込みに失敗した後、同じ年を選び直しても読み直さない（前のシートでは読み直せた） | should-fix | 直した（ef9bdc17a。エラーの行があれば選び直しで読み直す） | 500 を返してから戻し、同じ年を押す: 修正前 `err:true, cards:0`、修正後 `err:false, cards:22` |
  | pro/ の生成の部品を借りるのに `SHARED_GENERATORS` に無く、`--changed` で title/ を作り直さない | should-fix | `title_pages` に `pro_pages` を足した（ef9bdc17a）。前からの `saikyo_pages` の分は足していない | テスト全体 OK |
  | years.json に無い年を選ぶと何も出ない | nit | 直さない（チップと JSON は同じ生成元） | — |
  | facet 名 `fav`・`year`・`taikai` の直書き | nit | 直さない（判断が必要なことに書く） | — |
  | 360px で検索欄の例文が「…年で検索」の途中で切れる | nit | 直さない（はみ出し・折り返しは無い。判断が必要なことに書く） | 画面写真 `title-default-360-*-after.png` |
  | JS が無いと年を選べない（前は `?year=` のリンク） | nit | 直さない（pro/ と同じ） | — |
  | DOM 側の分岐（0件の文の出し分けなど）に検査が無い | nit | 画面写真の実測で代える | 上の実測 |

  問題なしとされた点: URL の読み書きと不正値・年を替えたときの掛け直しと h1・タブの戻り・読み込み中に戻したとき・★0人・解除のフォーカス・storage と pageshow・Tab の循環と inert・Esc・`/`・aria・CSS の詳細度（pro/ の計算済みスタイルが一致）・360px と暗い配色・★の名前の照合（一致しないのは連盟の外の2名だけ）・capture.mjs の名前・規約。往復は1回で止めた（直した2件は修正前後の実測で確かめた）
- プレビュー: ef9bdc17a の Workers Builds が success。プレビューの HTML に `#title_picker`・`#title_sheet`、title.js に修正が入っていることを確かめた（ブラウザでの見え方は手元の画面写真まで）
- 決定を `docs/decisions/title.md` に足した

## 報告

- 状態: 判断待ち / 続き: CHAT-1207-FLT-05
- ブランチ: work/1207-flt-title
- ログ: https://github.com/retroeater/mj/blob/work/1207-flt-title/docs/logs/CHAT-1207-FLT-02.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1207-flt-title
- 確認用URL: ターミナルへの最終報告に書いた（ef9bdc17a のプレビュー）
- マージ: 未（指示のとおりプレビューで止まる）
- issue: #720（着手中のコメントと状況のコメント）
- 判断が必要なこと:
  - マージするか（プレビューの入口 `/title/`、`?year=2025`、`?taikai=houou,judan` などで確かめてほしい）
  - 選んだ形: 題名は大会ページと同じ `page_title_html()`（28px 太字）。検索と絞り込みを同時に使ったときは今の検索の動きのまま（検索中は本来の内容を絞り込みの結果ごと隠し、絞り込みは検索結果に掛けない）
  - 360px で検索欄の例文「選手名・タイトル戦・期・年で検索」がアイコンの分だけ狭くなり、末尾が切れる（はみ出し・折り返しは無い）。短くするかどうか
  - 自己レビューの nit（facet 名の定数化・JS が無いときに年を選べない）は直していない
  - 既存の漏れ: `generate_title_pages.py` は `generate_saikyo_pages` も読むが `SHARED_GENERATORS` に無い（今回は pro_pages の分だけ足した）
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
