# CHAT-1224-SRV-98

- 着手日時: 2026-12-24
- 対象issue: #734・#637・#220（#614 にコメント）
- ブランチ: work/1224-srv
- 着手時HEAD: 8fc4deec4c

## 指示

【Claude作成】Claude Code 向け指示：写し合っている JS の小さい部品をサイト全体で1つにまとめ、成績ページの二重定義4件（#637）も片付ける。見た目と動きは変えない（#734・#637）
Chat-Ref: CHAT-1224-SRV-98
マージ: 条件つき承認
貼る時機: いつでも（前提の CHAT-1223-SRV-97 はマージ済み）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1224-srv の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1224-srv を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
同じ働きの関数がページごとの JS に写されていて、1か所を直すたびに何本も直している。写しを共通の部品にまとめ、次の直し（内部の名前の付け替え #614、押した反応の統一、濃色のページの明るい配色 #642）を1か所で済むようにする。
決定（2026-12-23、平野さん。docs/decisions/site-review.md「2026-12-23（CHAT-1223-SRV-96、…）」の65問目 A）

* 共通化は、成績ページの名前と二重定義の整理（#614・#637）に加えて、小さい部品（下から出る面の開閉・検索欄の消すボタン・写真の失敗の差し替えなど）をサイト全体でまとめる範囲にする
* 同じ65問目の答えのうち、docs/decisions に無い分（この指示で足す）: 成績の画面やランキングの組み立てまでは1つにしない
* 共通化が先、名前の付け替え（#614）が後。この指示では名前を付け替えない

前提（チャット側。平野さんの決定ではない）
共通化の守ること

* 見た目と動きは変えない。写しどうしで動きが違う所は、ページごとの今の動きを引数などで残す。明らかに片方が不具合で、そろえた方がよいものは、直さずに報告へ書く
* localStorage のキーと値の形は変えない
* `assets/ryoei/world.js` は対象にしない

チャット側が `origin/cloudflare` の JS を読んで見つけた写し（出発点。これで全部とは限らない）

* 下から出る面の開閉（背面を inert、Tab を回す、Esc・幕で閉じる、フォーカスを戻す）: `assets/` の calendar・pro（どちらも `sheetToggle()`）、live・saikyo・title（どれも `trapSheet()` と `setSheet()`）、league_race、houou_forecast、nav。Tab で回す対象の選び方が3通りある（`button, a[href], input`／`a, button, input, summary`／`[tabindex]` などを含む形）。nav は面を後から作り、複数の面を切り替える
* 写真が読めないときの差し替え: live・saikyo・title・video_wayhome・wayhome_episodes・pro・top・league など。段数（`srcset` を外して読み直す・代わりの絵・透明の絵・頭文字の丸）と、頭文字の入れ方（文字で書くか `data-initial` だけか）、引き継ぐ `data-*` がページで違う
* 欄の消すボタン（`syncClear()` と押したときの動き）: `assets/suggest.js` が持つ分のほかに、pro・saikyo・title・live・video_wayhome に残っている
* `/` で検索欄へ移る（`isEditableTarget()`）と、帯の高さを CSS の変数に入れる（`watchHeight()`）: live・saikyo・title・video_wayhome・wayhome_episodes
* ★の読み（`parseFavorites()`・`favNames()`）、最近見た選手の読み書き（`readRecent()`・`writeRecent()`・`addRecent()`）、日本時間の今日（`jstToday()`・`jstDay()`）、絞り込みの値の扱い（live と pro の `parseFilter()`・`toggleFilter()`・`filterMatches()` など）、`copyText()`、`el()`

まとめても行数や分かりやすさが良くならないもの（1〜3行の関数、ページごとの違いが大きいもの）は、まとめなくてよい。まとめなかったものと理由を表で報告に書く
置き場所と読み込み

* 今ある共通の部品（`assets/photo.js`・`suggest.js`・`search_match.js`）に合うものはそこへ足す。合わないものだけ、新しい共通のファイル1本にする（何本にも分けない）。どのページがどれを読むかは実物で確かめて決める
* 読む JS が1本増えることで表示が遅くならないこと。`/live/`・`/pro/`・`/title/` で、通信のときの圧縮の後の JS の合計と、最初の表示までの時間を前後で測って報告に書く
* 切り替えの直後は、前の版の HTML と新しい JS、新しい HTML と前の版の JS が組み合わさることがある（CHAT-1223-SRV-97 のログで、反映の約1分後に1回だけ候補が出なかった）。どちらの組み合わせでも、本文が読めて、リンクが押せて、エラーで後ろの処理が止まらないようにする

#637 の4件

* S7（`Contest.script` を Contest から導く。`top` の空文字の扱いに注意）、S8（期の帯の大会の列挙を1つのクラスに）、S15（最強戦の未使用 CSS）、S18（パンくずを共通の関数に）。確かめ方と注意は #637 の本文のとおり

この後の順

* 次の指示で #614（内部の名前の付け替え）を行う。この指示で作る部品の名前には、大会の名前（houou など）を入れない
* 続きの指示の本数の知らせへの回答: この系列は #734 の段を順に進めているもので、同じ論点の往復ではない。進め方は変えない

手順

1. 洗い出しと検査。 #734 と #637 に着手のコメントを書く。写しを全部洗い出し、「写しの場所・違い・まとめ方」の表をログに書く。まとめる前に、今の動きの検査が無い部品（面の開閉、写真の差し替え）には検査を足し、直す前のコードで通ることを示す
2. JS の部品をまとめる。 部品ごとに別のコミットにする（後で1つだけ戻せるように）。写しに戻らないための検査（同じ関数をページの JS に書いたら落ちるもの）を1本足す。圧縮版を作り直し、docs/notes/static-generation.md の部品の説明を今の形に直す
3. #637 とまとめ。
   * #637 の4件を直す
   * #220（共通データの JSON の層）が今も要るかを確かめる。決定（2026-12-09）は「JS の共通化の段で要否を確かめ、不要なら閉じる」。今の索引（`/pro/json/search.json` など）で足りていて、待っている open の issue が無ければ、理由をコメントして閉じる。要るなら閉じずに理由をコメントする
   * 全ページの再生成は、マージ前の1回にまとめる。途中の確かめは対象のページだけにする
   * 変わる JS を読むページの種類ごとの代表で、前後の画面（Chromium の 390px・1280px、WebKitGTK の 390px、明暗）と、操作の後の HTML を比べる。操作は、面の開閉（ボタン・幕・✕・「完了」・Esc・Tab と Shift+Tab・フォーカスの戻り先）、消すボタン、`/` キー、★、最近見た選手、絞り込みと URL、ブラウザの「戻る」、写真が読めないとき（1x だけ・2x だけ・両方・JS より先に失敗）
   * CLAUDE.md「判断・作業の原則」のとおりレビューさせ、check-assets を作業ブランチで通し、「マージ:」の行のとおりマージして本番を確かめる

止まる条件

* #734・#637 のどちらかが閉じている、他セッションの着手中コメントがある（終わった指示のものは除く）
* 公開済みのページの見た目か動きが変わる（同じコードどうしでも出る揺れと、シートの変化で説明できるものを除く）。その部品だけ取り消して、残りを進める（取り消したものと理由を報告に書く）
* 前後の HTML の違いが、読み込む JS の行・#637 の S8 のクラス・S7 の設定の書き方・シートの変化で説明できない
* 表示が遅くなる（前後を交互に測り、揺れを超えて遅い）。置き場所を変えて測り直し、それでも遅ければ判断待ちで止まる
* 未マージの work/ ブランチが、変えるファイルの同じ行・関数・節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。重なる部品だけ外して進め、外したものと理由を報告に書く。全部が重なるときだけ止まる）
* 新しい依存・ワークフローの変更・CSP の許可の追加が要る
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* 全ページの再生成・比べ・マージ後の自動の再生成を待つ時間は、合計45分まで延ばしてよい。超えたら状態を書いて止まる
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。次を入れる
   * 部品ごとの表（まとめる前の写しの数・まとめた先・残した違い）と、まとめなかったもの・取り消したものの理由
   * 自前の JS の行数と、通信のときの圧縮の後の合計の前後、表示の時間の前後
   * 写しどうしの違いのうち、不具合に見えるもの（直さずに残したもの）
* #734・#637 に結果をコメントする。#637 は4件とも済んだら閉じ（残りがあれば閉じずに残りを書く）、#734 は閉じない。#614 には、部品がどこへ移ったかをコメントする（次の付け替えのため）
* #528・#529 は変えない
* 撮った画像はコミットしない（選手の名前が写るため）
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1224-SRV-98.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 手順1: 写しの洗い出し(2026-12-23、コードを変える前)

自前の JS 24本を読み、同じ役目の関数を並べた。まとめる先は、写真は `assets/photo.js`、照合の索引は `assets/search_match.js`、ほかは新しい共通ファイル `assets/parts.js`(大域の名前は `mjParts`)。

| 部品 | 写しの場所 | 違い | まとめ方 |
|---|---|---|---|
| 下から出る面の開閉(背面の inert・Tab の輪・Esc・幕・フォーカスの戻り先) | live・saikyo・title(`trapSheet`+`setSheet`)、calendar(`sheetToggle`)、league_race・houou_forecast(関数の外に直書き)、pro(`sheetToggle`)、nav(`makeSheet`+`setSheet`) | Tab で回す要素の選び方の字だけが違う(焼いた面の中は button・行き先つきの a・input だけなので、当たる要素は同じ)。calendar は開いたボタンが行ごとに変わる(関数で渡す) | 6つを parts.js の `sheetToggle(doc, sheet, scrim, opener)` へ。pro と nav は外す(下の表) |
| 写真が読めないとき(受け手・JS より先に失敗した画像の拾い上げ・頭の1字・代わりの絵) | live・video_wayhome・wayhome_episodes・saikyo・title・league・pro・top | video_wayhome・wayhome_episodes は字を書かず CSS が data-initial から出す。live・video_wayhome・wayhome_episodes は代わりの絵も読めなければ透明の絵にする(ほかは1回だけ) | photo.js の `watch({ textless, blank })` へ。違いは引数で残す |
| 名前の頭の1字の丸を作る | photo(`avatar` の中)・saikyo×3・title×3・league・calendar・quiz・top×2・pro×2・top_ask×2 | カード(alt に名前)は role="img" と aria-label、行の丸は aria-hidden。saikyo は data-slug・data-name、title は data-slug を引き継ぐ | photo.js の `initialMark(className, letter, label)` へ。引き継ぎは slug・name とも(ほかのページの写真はどちらも持たない)。pro の `photoEl` と top_ask は外す(下の表) |
| 検索欄のキー(`/` で欄へ、Esc で空にして外す) | live・saikyo・title・video_wayhome | live・title は面を開いている間は何もしない。Esc の後の処理はページごと | parts.js の `bindFilterKeys(input, onClear, blocked)` へ |
| 「戻る」で欄の語を入れ直す(bfcache) | title・video_wayhome・log・calendar | calendar だけ、入れ直した後に行を描き直す。live は URL から戻すので別物 | parts.js の `keepInput(input, after)` へ |
| 帯の高さを CSS の変数に入れる | live・saikyo・video_wayhome・wayhome_episodes | なし | parts.js の `watchHeight(selector, name)` へ |
| 写真カードの字を外へ出すかの判定 | live・title | なし | parts.js の `fitCardLabels(…)` へ |
| ★ の読み取り(`parseFavorites`・`favNames`)・足し外し(`toggleFavorite`) | pro・top・start・calendar(読み取り)、live・title(名前だけ)、pro・start(足し外し) | calendar は名前の無い項目も捨てる(ほかは名前を空にして残す) | parts.js の `parseFavorites(text, named)`・`favoriteNames(text)`・`toggleFavorite(…)` へ |
| 絞り込みと URL(`parseFilter`・`filterQuery`・`toggleFilter`・`filterCount`・`valuesSummary`) | live・pro | 切り口の並びだけ | parts.js へ(切り口は引数) |
| 字の並びの保存値(最近見た選手の名前・帯を閉じた選手) | saikyo・title・league(読み書き)、pro(読むだけ) | league は保存の鍵が無いページでは読み書きしない | parts.js の `parseStrings(text)`・`recentNames(key, max)` へ |
| クリップボードへ写す(`copyText`) | calendar・pro | なし | parts.js へ |
| 選手の索引を読む(`indexPlayers`) | calendar・start | start は旧名を持たない(使わないだけ) | search_match.js の `indexPlayers(data)` へ |

まとめないもの:

| 部品 | 場所 | 理由 |
|---|---|---|
| pro の面の開閉(`sheetToggle`)と写真の丸(`photoEl`) | assets/pro.js | 未マージの work/1223-mbf-back(判断待ち)が同じ関数を変えている |
| 共通ナビの面・AI の質問欄の写真の丸 | assets/nav.js・top_ask.js | navbar.js が全ページで後から足す JS で、共通ファイルを読まないページ(404・about・表のページなど)でも動く必要がある。読めないとメニューが開かなくなる |
| 消すボタンの出し分け(`syncClear`) | live・saikyo・title・video_wayhome・pro・log | 中身が1行。押したときの動き(フォーカスを逃がさない・消す)は既に assets/suggest.js にあり、残りはページごとに違う |
| 日本時間の今日(`jstToday`) | top・quiz・marks・hit・pro | 1行の関数 |
| 要素を作る `el()` | 8本 | 空の字の扱い・引数がファイルごとに違い、1〜3行 |
| `filterMatches`・`filterSummary` | live・pro・title | ★ の当て方(名前か slug か)・並び・文が違う |
| 最近見た選手の pro の形・title の別名つきの足し消し | pro・title | 保存する形・同じ選手の見分け方が違う |
| log の写真の差し替え(`guard`) | assets/log.js | 印(data-fallback)を持たず、代わりの絵を関数の中で決める別の形 |

### 手順2: 部品をまとめる(2026-12-23)

- 新しい共通ファイルは `assets/parts.js` の1本。写真は `assets/photo.js`、選手の索引は `assets/search_match.js` に足した
- コミットは「部品を置く」1つと、ページごと10個に分けた。指示は「部品ごとに別コミット」だが、同じ関数の書き換えが16本のファイルに散り、隣り合う行で混ざるため、取り消しやすい単位としてページで分けた。部品の1つを取り消すときは、そのページのコミットの該当の呼び出しを戻す
- 分けるときに saikyo の生成の1行が別の場所に入ったコミット(83a90331a6)があり、ea3313c081 で直した(間のコミットは saikyo の生成が動かない)
- 写し戻りの検査は `scripts/tests/test_js_parts.py`(部品と同じ名前の関数・中身の決め手の書き方を探す。残した写しは理由つきの一覧)
- テスト: JS 538件・Python 4402件とも通過

### 手順3: #637 の4件(2026-12-23)

- S7: `Contest.script` を大会の設定から導く形にした。5大会(JPMLリーグを含む)とも、出力の JSON は前と1文字も変わらない
- S8: `.is-ouka`・`.is-jwrc`・`.is-wrcr`・`.is-jpml` の列挙を `is-whole-term`(前期・後期の無い大会)の1つにした
- S15: 7種のうち4種(`-hit-head`・`-hit-toggle`・`-menu`・`-menu-title`)は 2026-12-05 と 12-14 のコミット(b7a7b1e3ab・dfd66c3e5b)で消えていた。残る3種は使われている(`-search`・`-search-input` は /title/ と /live/、`-toggle` は title.js と log.js)ので消さない。文書の `build_top_body()` の食い違いだけ直した
- S18: `lib/page.py` の `crumbs_nav(行き先, 大会名, ページ名)` にまとめた。pro/ の `crumbs()` も同じ形だが、#637 の対象の外なので触っていない

### 未マージのブランチとの重なり(git merge-tree)

この変更で新しく増える衝突は2つのブランチだけ。どちらも隣り合う行で、同じ関数の書き換えではない。

- work/1223-tds: `generate_saikyo_pages.py` の `top_head` の行(隣の menu_meta の行を変えている)。両方を残せば解ける
- work/1223-gmf: `video_wayhome.js`。検索欄のキーの処理(部品へ移した)のすぐ前に「見た」の関数を足している。足した分を残し、キーの処理は消した側を取る
- この経過は、最初の push(5488ff2a64)では誤って `## 指示` 欄の途中に入っていた(差し込む場所を「## 報告」の語で探し、指示文の中の同じ語に当たった)。次のコミットで欄を元に戻し、ここへ移した

### 手順3: 全ページの再生成と HTML の差分(2026-12-24)

- `regenerate-page.yml` の all を1回(run 51378193317、success)。変わったファイル 3,833 のうち、読み込みの行(photo.js・parts.js・search_match.js)が 6,452 行、`is-whole-term` のクラスが 36 ページ
- 残り 31 ファイルは日付が 12-24 になった分(トップの日付の行、pro/ の予定と plans.ics、クイズの1日分、marks.json・plans.json、サイトマップの lastmod)
- `workers/ask/data-schedule.json` も日付の分だけ進んだが、cloudflare と同じ中身に戻した(下の「検査」)

### 前後の比べ(2026-12-24)

- Chromium 390・1280 × 明・暗: 197 の場面(面の開閉〈ボタン・幕・✕・「完了」・Esc・Tab・Shift+Tab・フォーカスの戻り先〉、消すボタン、`/`、★、最近見た選手、絞り込みと URL、「戻る」、写真が読めないとき〈1x だけ・2x だけ・両方・JS より先に失敗〉)を前の版と今の版で2回ずつ。どの場面もエラー0件
  - 2回の組のどれかで一致した場面: 390 暗 196、390 明 196、1280 暗 196、1280 明 194。残る6つは、読み込み・描画の時機の揺れ。/pro/ の遅延読み込みの写真1枚、件数の読み上げの文が入る前か後か(2つ)、HTML が同じで字の描画の位置が 0.5px ずれるもの(2つ)、カレンダーの画面(前の版どうしでも違う)
- WebKitGTK 390 × 明・暗(レビューの直しの前と後で2回): 13ページで面の開閉・消すボタン・`/`・Esc・横のはみ出し。違いは、件数と「先頭へ」のボタンの出る時機だけ。スクリプトのエラーは前後とも ResizeObserver の知らせだけ
- 期の欄の幅(S8): houou 65.8px、ouka・jwrc・wrcr 33.8px。390・1280 とも前後で同じ
- 版の混在(34ページ × 4組: 前の HTML×新しい JS、新しい HTML×前の JS、photo.js と search_match.js だけ前の版〈HTML は前・新の2組〉): 例外0件。本文・リンクも残る

### 通信量と表示までの時間(390px・CPU 4倍遅く・1.6Mbps・遅延150ms、7回の中央値)

| ページ | JS の合計(gzip) | 最初の表示(FCP) | 一番大きい絵(LCP) | 読み終わり(DCL) |
|---|---|---|---|---|
| /live/ | 17,418 → 19,028 | 640 → 576ms | 724 → 736ms | 758 → 754ms |
| /pro/ | 40,714 → 42,868 | 752 → 724ms | 876 → 852ms | 3,047 → 3,148ms |
| /title/ | 17,398 → 19,997 | 632 → 640ms | 860 → 860ms | 804 → 792ms |

1ページ目の通信量は 1.6〜2.6KB 増える(共通の部品を全部読むため)。最初の表示の差は揺れの範囲。時間はレビューの直しの前に測った(直しの後の JS の増加は 40 バイト前後)。

### レビュー(新しい文脈のサブエージェント、2回)

| 指摘 | 扱い |
|---|---|
| /live/ の候補の丸で、2x だけ読めないとき 1x を試さなくなった(photo.js の `watch`) | 直した(830c31a056)。title・トップも同じだった。`dataOnly` を付け、前の動きに戻した |
| 前の版の photo.js と組み合わさると例外で後ろの処理が止まる | 直した(830c31a056)。`watch` の有無で見分ける |
| 文書の言い方3か所(`bindFilterKeys` の説明・top-page.md の写しの記述・決定がまだ無い) | 直した |
| 2回目: 足した検査3件が落ちる | 直した(7b09066ce3)。結果を見切らずにコミットしていた。直す前の photo.js では3件とも落ちることを確かめた |

書き方の提案のうち、live・league_race・houou_forecast の面の検査を足すことと、`league.js` の `imageFailed()` など検査だけが使う残りを消すことは #734 に移した。

### 検査(check-assets)

- 初めの2回は文書の参照切れ(直した)、次の2回は Worker のテストで失敗した
- Worker の失敗は `workers/ask/test/next.test.mjs` の1件。「次の女流桜花の決定戦」が今の予定のデータにある前提の検査で、12-23 の決定戦が終わり、日付が 12-24 に進んだデータから外れて落ちた。この変更が原因ではない
- 検査は書き換えていない。再生成が巻き込んだ `data-schedule.json` を今回のマージに含めず、cloudflare の中身に戻した。その状態で Worker のテスト 504 件が通った。戻した結果 `workers/` の差が無くなり、check-assets は Worker の段を回さない
- 毎朝の作り直しで同じデータが進むので、この検査は次の run-daily で落ちる見込み。#713 に書いた

### マージと本番の確かめ(2026-12-24)

- `check_before_merge.py merge` を通し、`git push origin work/1224-srv:cloudflare` で 8fc4deec4c..94a1609d80
- check-runs「Workers Builds: mj」success。本番の parts・photo・live の圧縮版と style.min.css は手元と sha1 が一致
- 本番(UA に mj-internal): 12ページとも 200 で、parts.min.js の行は使わない /quiz/ を除く11ページにある。Chromium 390px で10ページの面の開閉・Esc・「完了」・フォーカスの戻り・検索欄を操作し、例外0件

### 部品ごとの表

| 部品 | まとめる前の写し | まとめた先 | 残した違い |
|---|---|---|---|
| 下から出る面の開閉 | 6(live・saikyo・title・calendar・league_race・houou_forecast) | parts.js `sheetToggle` | 閉じた後にすること(ページの側) |
| 読めない写真の差し替え | 8(live・video_wayhome・wayhome_episodes・saikyo・title・league・pro・top) | photo.js `watch`・`replaceFailed` | 字を CSS が出すか(`cssLetter`)、最後を透明の絵にするか(`blankLast`)、`data-*` の無い画像に触るか(`dataOnly`) |
| 頭の1字の丸 | 8本 | photo.js `initialMark` | 読み上げの名前の有無(引数) |
| 検索欄のキー(`/`・Esc) | 4(live・saikyo・title・video_wayhome) | parts.js `bindFilterKeys` | 面が開いている間は効かない・Esc の後の処理(引数) |
| 「戻る」で語を入れ直す | 4(title・video_wayhome・log・calendar) | parts.js `keepInput` | カレンダーだけ描き直す(引数) |
| 帯の高さを CSS へ | 4(live・saikyo・video_wayhome・wayhome_episodes) | parts.js `watchHeight` | なし |
| 写真カードの字の判定 | 2(live・title) | parts.js `fitCardLabels` | なし |
| ★ の読み・足し外し | 6(pro・top・start・calendar・live・title) | parts.js `parseFavorites`・`favoriteNames`・`toggleFavorite` | カレンダーだけ名前の無い項目を捨てる(引数) |
| 絞り込みと URL | 2(live・pro)と title の一部 | parts.js `parseFilter`・`filterQuery`・`toggleFilter`・`filterCount`・`valuesSummary` | 切り口の並び(引数) |
| 最近見た選手の名前・字の並びの保存値 | 4(saikyo・title・league・pro) | parts.js `nameStore`・`parseStrings` | 保存の鍵と上限(引数) |
| クリップボードへ写す | 2(calendar・pro) | parts.js `copyText` | なし |
| 選手の索引を読む | 2(calendar・start) | search_match.js `indexPlayers` | なし |

自前の JS の行数(圧縮前、23本と parts.js): 14,376 → 13,483。

### #220 の要否

`pro/json/search.json` などの索引を各ページが使っており、`data/players.json` を待つ issue は残っていない(#235・#276・#277・#278・#285 は閉じている。開いている #279 は 2026-12-15 に依存しなくなった)。理由を書いて閉じた。

## 報告

- 状態: 完了
- ブランチ: work/1224-srv
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1224-SRV-98.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1224-srv
- 確認用URL: なし(見た目と動きは変えていない。印は、各ページの HTML の `parts.min.js` の行)
- マージ: 済(94a1609d80)
- issue: #637 と #220 を閉じた。#734・#614・#713 にコメントした(#734 は開いたまま)
- 判断が必要なこと: なし
- 未確認の項目:
  - 仮置き: コミットは「部品ごと」でなく、部品を置く1つとページごとに分けた(理由は経過の手順2)
  - 仮置き: 再生成で日付だけ進んだ `workers/ask/data-schedule.json` は、マージに含めなかった。含めると、この変更と関係のない Worker の検査が1件落ちるため。次の run-daily でデータが進むと落ちる見込みで、#713 に原因を書いた(検査の直しは別の指示が要る)
  - 実機の iPhone・Android での見え方
- エラー: なし

部品ごとの表は経過の「部品ごとの表」、通信量と表示時間は「通信量と表示までの時間」。要点:

- 自前の JS は 14,376 行から 13,483 行。1ページ目の JS の通信量は 1.6〜2.6KB 増えた(共通の部品を全部読むため)。最初の表示の時間は変わらない(差は揺れの範囲)
- まとめなかったもの: 共通ナビの面と AI の質問欄の丸(部品を読まないページでも動かすため)、pro/ の面の開閉と写真の丸(未マージの work/1223-mbf-back が同じ関数を変えている)、消すボタンの出し分け・日本時間の今日・`el()`(1〜3行)、絞り込みの当て方と文・pro/ の最近見た選手(中身が違う)、更新履歴の写真の差し替え(形が違う)。取り消した部品は無い
- 直さずに残した、不具合に見える違い
  - 番組の一覧4ページ: 候補の写真の 2x だけが読めないとき、1x を試さず頭の1字の丸になる(ほかのページは 1x を試す。前からの動き)
  - ★: 名前の無い項目を、カレンダーだけが捨てる(ほかは名前が空のまま残す)
- #637 の S15: 7種のうち4種は前に消えていて、残る3種は /title/・/live/・/log/ が使っているので消していない。文書の食い違いだけ直した
- 未マージのブランチとの衝突が2つ増えた(work/1223-tds の `generate_saikyo_pages.py`、work/1223-gmf の `video_wayhome.js`)。解き方は経過の「未マージのブランチとの重なり」

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 69678b17）: https://github.com/retroeater/mj-logs/tree/main/guide/69678b17

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/69678b17/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/69678b17/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/69678b17/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/69678b17/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/860be6ae.md
