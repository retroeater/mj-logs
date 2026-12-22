# 静的生成（#7）の実装記録

このファイルは完了済み作業の記録。現状とルールは docs/handover.md。

---

### #7（型Aの静的化）で用意した共通部品

`jpml_titles.html` の移行(#7)で、型A(表とフィルターのみ)の残りページで
使い回せる汎用クラスを style.css に用意した: `.mj-table`(表の見た目)、
`.mj-pager`(ページ送りのUI)〔2026-12-06: 使うページが無くなり消した〕、`.mj-left`(列ごとの左寄せ)〔2026-12-13: 使うページが無く消した〕、`.mj-plain`
(リンクの下線を消す。`resource_logs.html`の移行で追加)。
ページ固有の列幅・列固定・行高(`contain-intrinsic-size`)などはIDセレクタ
側に残している。`.mj-sort`(ソート見出し用のbuttonスタイル)は
旧`jpml_pros.html`専用の機能のため`#pros_table`側に置いていた(2026-12-05 の退役で消した、#645)。`jpml_test.html` / `resource_logs.html` /
`video_live.html` の移行で2〜4ページ目の適用例ができた。
`video_live.js`は`jpml_test.js`とテーブルidが違うだけでほぼ同一で、
型Aの実装が収束してきた最初の例。

**2026-09-11、上記4ページを`scripts/lib/page.py` + `table.js`に共通化し、
続けて5ページ（`video_wayhome` / `video_en` / `rh_paifu` / `saikyo_mens` /
`video_mtsuku`）を移行した。** 残りページを移行する人向けに仕組みを記録する。

**`scripts/lib/page.py`**（Python側の共通処理）

- `PageMeta`: head用の設定(title/description/og_url/h1/caption)
- `TableConfig`: テーブル・検索欄・ページ送りの設定。主な項目:
  - `table_id` / `headers`(リスト。2列とは限らない。`video_mtsuku`は3列)
  - `extra_table_class`(既定`"mj-table-2col"`。3列ページは`""`にして
    代わりに`.mj-table-3col`を`headers`の列数に応じて明示的に指定する)
    〔2026-12-06: `saikyo_mens` の廃止〈#442〉で既定を`""`にし、`.mj-table-2col`を消した〕
  - `page_size`(既定100。`None`にするとページ送りなし。`video_mtsuku`が該当)〔2026-12-06: 使うページが無くなり消した〕
  - `name_mode`(`"exact"`で`?name=`をdata-nameの完全一致に使う。
    今は`saikyo_mens`が該当)〔2026-12-06: 使うページが `saikyo_mens` だけになり、その廃止〈#442〉で消した〕
  - `filter_param`(絞り込み欄の初期値に使うURLパラメータ。`"name"`か`"tag"`)〔2026-12-06: 使うページが無くなり消した〕
  - `filter_label` / `filter_placeholder`〔2026-12-06: 使うページが無くなり消した〕
  - `search_boxes_before` / `search_boxes_after`(ページ固有UIの差し込み。
    今は使うページが無い。旧`resource_logs`の名前セレクトボックスが使っていた)〔2026-12-06: 使うページが無くなり消した〕
  - `extra_script`(ページ固有の小さなJSをheadにもう1本追加する)〔2026-12-06: 使うページが無くなり消した〕
  - `content_before`(h1直後・`#searchBoxes`手前に差し込むページ固有の
    HTMLブロック。既定は空文字で、空文字のときはテンプレート出力が
    バイト単位で無変化。`video_wayhome`のヒーロー画像で使用。#158の
    lead文もこのスロットの手前にPageMeta側で足す想定、#102)〔2026-12-06: 使うページが無くなり消した〕
- `build_image_cell(alt, url, image_url, css_class, width, height, fallback)`:
  画像セル共通処理。`url`が空なら`<a>`で包まず`<img>`のみを返す
  (`saikyo_mens`のXアカウントなし行で使う分岐)〔2026-12-06: 使うページが `saikyo_mens` だけになり、その廃止〈#442〉で消した〕
- `generate(spreadsheet_id, sheet_name, query, output_path, meta, table_config,
  build_row_html, formatted=False, build_content_before=None)`:
  取得〜書き出しまでの`main()`相当。`build_content_before(raw_rows) -> str`を
  渡すと、取得済みの全行から`content_before`用HTMLを組み立てて`render()`に渡す
  (`video_wayhome`の最新話ヒーローが該当。取得済み行に依存しない静的な
  `content_before`は`TableConfig`側にそのまま渡せばよく、この引数は不要)〔2026-12-06: 使うページが `saikyo_mens` だけになり、その廃止〈#442〉で `check_rows()` とともに消した〕
- 各`generate_<ページ名>.py`は「設定(`PageMeta`/`TableConfig`) + 行組み立て
  関数(`build_row_html`)」だけを持てばよい

**`table.js`**（JS側の共通処理。リポジトリ直下に配置）

- `<table>`要素の`data-page-size` / `data-name-mode` / `data-filter-param`
  属性を読んで動く。属性はテーブルに付けるため、table.js自体はページごとの
  設定を一切ハードコードしていない〔2026-12-06: 使うページが無くなり消した〕
- `data-page-size`を省略するとページ送りなし(`video_mtsuku`)。`.mj-pager`の
  `<nav>`自体をHTML側で出力しなければ、table.js側は`pagerEl`がnullになり
  何もしない〔2026-12-06: 使うページが無くなり消した〕
- 絞り込み対象の列を1列だけに絞りたい場合(`video_mtsuku`の3列目「選手」)は、
  table.js側に新しい属性は不要。`data-info`に検索対象にしたい文字列だけを
  入れれば、他の列の文言は自動的に検索対象から外れる(`resource_logs`が
  非表示の駅名・カテゴリを検索対象に含めているのと逆の応用)〔2026-12-06: 使うページが無くなり消した〕
- ページ固有のUIは共通化せず、`window.mjTable.getSearchParam`を最小限の
  フックとして公開している。`resource_logs.js`(26行に縮小)はこれを使って
  名前セレクトボックスの初期値・遷移だけを担当する〔2026-12-06: 使うページが無くなり消した〕

**移行時の個別事情**（`docs/lighthouse-baseline.md`の行数調査で判明した内容と合わせて）

- `rh_paifu`: 画像クラス`videos`がstyle.css未定義だったため、
  `img.rectangle`と同じ160×90を追加した。リンクは`videoUrl + '&t=' +
  videoStartTime + 's'`の形式を維持
- `saikyo_mens`: フォールバックを`abs.twimg.com`の既定アイコンから
  `img/avatar.svg`に差し替え、外部ドメイン依存を1つ解消した。Xアカウント
  なし行は`<img>`のみ(`<a>`で包まない)という分岐を維持。`?name=`(完全一致)
  と`?tag=`(絞り込み欄の初期値)を両方持つ、`jpml_titles`と同型の構成
- `video_mtsuku`: 3列(動画/概要/選手)。`.mj-table-2col`ではなく新設した
  `.mj-table-3col`を使う。ページ送りなし。絞り込み対象は3列目(選手)のみで、
  `data-info`には選手名・所属だけを入れ概要列の文言は含めない〔`video_mtsuku.html` は 2026-10-15 に mtsuku/ へ作り直して消し（#570）、名残の `.mj-table-3col` は 2026-12-05 に消した（b7a7b1e3ab）〕

**2026-09-11、型A'(多列テキストテーブル、画像列なし)を`rh_results`→
`rh_results_detail`の順に移行し完了した。** 型Bの表部分もこの共通部品を
使う想定。

- `TableConfig.show_filter`(既定`True`)を追加した〔2026-12-06: 使うページが無くなり消した〕。`False`にすると
  `#searchBoxes`ごと出力せず(`search_boxes_before`/`after`があればそれだけは
  出す)、`<table>`の`data-filter-param`属性も付けない。`rh_results`が
  最初の適用例
- `.mj-table-auto`(style.css)を新設した。`.mj-table-2col`/`.mj-table-3col`は
  1列目を画像168px固定にする前提のため、画像列を持たないページでは使えない。
  こちらは`width: 100%`のみを指定し、列幅は`table-layout: auto`の自動計算に
  任せる(旧Google Charts版の`options.width: '100%'`と同じ見た目になる)
- `table.js`のテーブル検出セレクタを`.mj-table[data-filter-param]`から
  `.mj-table`に変更した(絞り込み欄を持たないページでも件数の読み上げが要るため。
  帯の高さを `--content-offset` に入れる `updateOffsets()` は、帯を fixed から sticky に替えた
  2026-12-13 にやめた〈#417。見出し行の `top` は既定値の 48px〉)
- **`fetch_sheet()`に`formatted: bool = False`を追加した。** シートは
  生の数値とは別に表示用文字列を持ち、表示形式(`#,##0.0`等)が反映されている
  (gviz の`f`、今は Sheets API の`FORMATTED_VALUE`)。旧Google Charts版の`Table`は
  `f`をそのまま描画していたため、`rh_results`のような小数・桁区切りを
  持つ数値列は`v`だけでは見た目が変わってしまう(`1861.4000000000012`の
  ような生の浮動小数になる)。`formatted=True`にすると、セルに`f`が
  あればそれを優先して使う。**既定は`False`のまま。** 選手IDやYouTube
  動画IDなどURL・HTML属性に埋め込む値では`f`の桁区切り("6,010")が
  リンクを壊すため(`_normalize()`がfloatの"6010.0"を防いでいるのと
  同じ問題)。`generate()`(page.py)も`formatted`引数をそのまま
  `fetch_sheet()`へ渡す(表示の設定ではなくデータ取得の設定のため
  `TableConfig`ではなく`generate()`の引数にした)。`rh_results`が最初の
  適用例。数値列を含む他のページを移行する際は、URL・属性に使う列が
  含まれていないことを確認したうえで`formatted=True`を使う
- **必要な列はQUERY側で最初から絞り込む。** 旧Google Charts版は
  `SELECT A,B,...V`のように全列を取得してから`view.setColumns([...])`で
  表示列を間引くことが多いが、Python移行では22列取得して後から捨てるより
  `SELECT A,C,E,G,I,R,S,T,V WHERE W = "Y"`のように必要な列だけを最初から
  クエリする。WHERE句はSELECTに含めない列も参照できるため、絞り込み
  専用の列(旧`W`列)をSELECTに含める必要はない(`rh_results_detail`で適用)
- **テキストの後ろにアイコンを添えるセルは`build_image_cell()`を使わない。**〔2026-12-06: `build_image_cell()` は #442 で消した〕
  `build_image_cell()`は画像セル1つを丸ごと作る関数で、`rh_results_detail`の
  対局名+Xアイコンのように「テキスト + 条件付きでアイコン付きリンクを後置」
  という形には合わない。この場合はセルの組み立てをそのまま`build_row_html`
  内に書く。アイコンのalt属性は`f"{name} X"`のように「名前 サービス名」の
  形式にそろえる(`jpml_pros`の`get_x()`等と同じ慣習。旧版は`alt="Twitter"`
  固定だった)
- **セルの折り返しは列を選ばず全体に適用したほうが安全な場合がある。**
  `rh_results_detail`は当初、明らかに長い3列だけ`white-space: normal`に
  していたが、旧Google Charts版のTable chartを実レンダリングして比較した
  ところ、**全列を折り返しており**、短そうに見える列(団体・着順)にも
  実測すると幅を圧迫する例外的に長い値があった。列を選ばず
  `#<table_id> td { white-space: normal; overflow-wrap: anywhere; }`と
  指定するほうが、旧版との差分調査の手間も含めて安全

**2026-09-11、型D(静的SVG、表を持たない)として`resource_efficiency`を
移行した。** グラフ系6ページの中で唯一、URLパラメータに依存せずデータ量も
固定(34行)のため、完全に静的SVG化できた。

- `scripts/lib/page.py`に`render_content(meta, body_html, extra_head="")`を
  追加した。`render()`(表を持つページ用)と違い`table.js`は読み込まない。
  これに伴い`PAGE_TEMPLATE`から`<head>`部分を`HEAD_TEMPLATE`として切り出し、
  `PAGE_TEMPLATE`/`CONTENT_TEMPLATE`の両方がそれを取り込む形にした。
  既存11ページの出力が1バイトも変わらないことを確認済み
- `scripts/lib/chart.py`を新規作成し、横棒グラフのSVG生成
  (`horizontal_bar_chart()`)をまとめた。外部の描画ライブラリ
  (matplotlib等)は使わず、SVG文字列をPython側で直接組み立てる方式
  (scripts/配下は現在すべて標準ライブラリのみで完結している)。
  `#127`(型C)は積み上げ棒+選手の折れ線という別物のため、汎用化を
  狙いすぎず横棒グラフに限定した
- **ツールチップはJS/CSSなしで再現できる。** 各棒を`<g>`で包み内側に
  `<title>`を置くと、ブラウザが標準のホバーツールチップを表示する。
  この事実は#111/#127/#128の3issueすべてにコメントで追記した
  (3issueとも「ツールチップは失われる」を静的化のデメリットとして
  挙げていたが、これは誤りだったため)
- **「幅100%・高さ700pxの両立」はviewBoxのアスペクト比固定だけでは
  実現できなかった。** 幅に応じて高さも比例して変わるため、デスクトップ
  幅(1280px)でほぼ700pxになるよう設計したSVGは、375px幅では高さも
  文字サイズも同じ比率で縮み読めなくなった。CSSで文字サイズだけを
  引き上げる案は、バーの太さ・行間が連動せず文字が行をまたいで重なり
  失敗した。最終的にデスクトップ用・モバイル用で寸法設計を変えた2枚の
  SVGを両方埋め込み、`@media (max-width: 480px)`で表示を切り替える形に
  した。詳細な経緯は`scripts/lib/chart.py`のモジュールdocstring参照

〔2026-10-19: 型C の2ページと生成・`leagues.js` は #582 で消した。この節は移行当時の記録〕

**2026-09-11、型C(積み上げ棒+選手1名の折れ線)として`houou_leagues` /
`ouka_leagues`を移行した。** 方針は(c)静的SVG+折れ線だけクライアント描画の
ハイブリッド（ECharts等の導入は見送り）。着手前の事前調査で
egressポリシーに阻まれ実データを見られない状態が一度あり、そのときの
コード精読の結果（E列の正体・A1/A2補完・鳳凰位の扱い等）をissue #127の
コメントに残してから再開した。実データで検証し直したところ、いくつか
コードの精読だけでは分からなかった論点が見つかった。

- **選手選択リストの出典が不明だった。** 旧HTMLの`<option>`一覧
  （houou 695名・ouka 149名）は、鳳凰・桜花シートの参加経験者
  （1,296名・248名）の単純なサブセットではなく、出典を特定できな
  かった。検証の結果、**「プロ」シートのY列="Y"（公開対象）かつ
  鳳凰最高/桜花最高列に値がある選手**を採用した（houou 716名・
  ouka 178名）。この基準は`jpml_pros.html`が同じ列を使って
  `houou_leagues.html?name=`のリンクを生成しているのと同じ条件で、
  「URLパラメータの棚卸し」の内部リンク件数表（716/178件）と一致する。
  前原雄大・土田浩翔・阿部孝則の3名は「プロ」シートの鳳凰最高列が
  未記入のため候補から漏れるが、**2026-09-12に平野さんへ確認した結果、
  3名はいずれも現時点で連盟の所属プロではないと判明した。** 鳳凰位
  経験の有無にかかわらず非所属プロ（`jpml_pros`に存在しない選手）は
  選択肢に含めない方針を確定し、現在の生成条件は意図どおりに機能して
  いる（データ不備ではなく修正不要、詳細は#127のコメント）。
  〔2026-10-11 追記: 鳳凰最高/桜花最高列は廃止し、今は「鳳凰」「桜花」タブに1行でもある在籍者で判定する（同じ意味、#536）〕
  - 選定した候補選手のうち、鳳凰/桜花シートの実データに1件もヒットしない
    選手（houou 25名・ouka 14名）は生成時にスキップする（選んでも
    折れ線が出ない項目を作らないため）。**この25名/14名は表記ゆれでは
    なく、進行中の期（houou 43後・ouka 21期）が初参加である選手。**
    成績未確定のためこの期を積み上げ棒から除外している結果、実データが
    0件になっている。期が確定すれば自然に解消するが、**新しい期が
    始まるたびに、その期が初参加の選手が一時的にスキップされる現象は
    毎期発生する。** これに伴い、`jpml_pros`が生成するリンク数
    （716本/178本）と`<option>`の実数（691名/164名）が毎期ズレるが、
    **これは意図的なズレとして許容する**（2026-09-12判断、詳細は
    #127のコメント）
- **最新の進行中の期は積み上げ棒からも除外する。** houou 43後・ouka 21期は
  リーグ配属は決まっているが対局はこれからで、順位(F列)が全行空になる。
  「F値が1件もない期は除外する」規則（`lib/leagues.py`の
  `select_periods()`）で旧版と同じ見た目（houou52期・ouka20期）になる
- **y軸の最大値は独自にキリの良い値を設定する。** 旧版の実際の描画を
  実測（選手の折れ線の座標とその値を回帰）したところ、Google Chartsの
  自動スケーリングは単純な「最大値を丸める」ではなく、0にも実データ最大値
  にも揃わない独自のpaddingが乗っていた。忠実な再現は狙わず、その期の
  最大積み上げ合計を基準に自前で丸めた値を使う
- **鳳凰位はvalue=0として明示的に扱う。** 旧JSは鳳凰位を除外しておらず、
  `0(上位人数) + null(順位) = 0`というJSの暗黙変換でたまたま最上部に
  来ていた。桜花側の同様のプレースホルダ行（「桜花」、前期優勝者）は
  `WHERE F > 0`で最初から除外されるため特別扱い不要
- **凡例はページ送りJSをやめてflex-wrapにした。** 旧版はモバイル幅で
  13色/5色の凡例が`◀ 1/4 ▶`のようなページ送りUIになっていたが、
  `lib/chart.py`の`render_legend()`で単純なflex-wrapの凡例に変更し、
  ページ送りJS自体をなくした。色見本は`style`属性ではなく`<svg><rect
  fill="...">`にしている（#9のCSP前提。style属性はインラインスタイルとして
  弾かれうるが、SVGのfill属性はプレゼンテーション属性で対象外）
- `scripts/lib/chart.py`に`stacked_column_chart()`（積み上げ棒+折れ線の
  SVG生成）と`render_legend()`を追加。型D同様、デスクトップ用・モバイル用の
  2枚のSVGを生成し`@media (max-width: 480px)`で切り替える
- `scripts/lib/leagues.py`を新規作成。houou/ouka で異なるのは期の形
  （年+前後 / 期のみ）とzero_leagues（鳳凰位相当）の有無だけなので、
  集計処理（`select_periods` / `count_leagues` / `upper_counts` /
  `build_player_series`）を共通化した
- `leagues.js`（houou_leagues.html / ouka_leagues.html共通）を新規作成。
  `?name=`が無ければ何もしない（焼き込み済みの既定選手のまま）。あれば
  `houou_leagues_data.json` / `ouka_leagues_data.json`（選手ごとの
  折れ線データ、{名前: [[期のindex, value], ...]}）をfetchし、
  `<polyline>`のpoints属性と凡例ラベルを差し替える。SVG側は
  `data-plot-left`等のdata属性でプロット領域の座標・y軸最大値・期数を
  持っており、JSはそこから再計算する
  - JSONは別ファイルに分離した（hououの実データがgzip後36KB程度あり、
    `<script type="application/json">`でHTML本体に埋め込むには大きい
    ため）
  - 旧版の`onchange="javascript:location.href = this.value"`を廃止し、
    `leagues.js`側で`addEventListener('change', ...)`にした（#9の
    インラインハンドラ排除が2ページ分進んだ）
- 旧版の`curveType: 'function'`（スプライン）は再現せず、`<polyline>`の
  直線でつないでいる。実機比較で見た目の差は気にならない範囲だった

---

## 現行の仕組み（CLAUDE.md・docs/handover.md から移管、#336）

この節は完了記録ではなく、現行の仕様。CLAUDE.md「構成」「データの流れ」「メンテナンス用スクリプト」と
handover.md 5章から移した。ページの一覧は下の「ページの一覧」、件数の正は
`python3 scripts/regenerate.py --list`。
**2026-10-19 に鳳凰戦・女流桜花・WRC の旧9ページ（型C の2・順位変動の1・Google Charts 依存の6）を消し、下の「HTMLは24ページ」は15ページになった**（#582。旧 URL は `_redirects` で新しいページへ 301）。

### ページの一覧

ルート直下のHTMLは6ページ（2026-12-06、`ls *.html`） + 「帰り道」の一覧とエピソード個別ページ（`wayhome/`、#162・#559） + 最強戦のトップと年度ページ（`saikyo/`、#319/#355、2026-09-21 に公開） + 最強戦の年度・対局・卓のページ（`saikyo/<年度>/`、#425、#549 で公開） + 最強戦の対戦成績（`saikyo/vs/`、#372、noindex・メニュー未掲載、公開は #623） + 最強戦の年度別・個人成績・ランキングと新しいトップ（`saikyo/years/`・`saikyo/players/`・`saikyo/ranking/`・仮の `saikyo/next/`、#626、noindex・メニュー未掲載、公開は #627） + タイトル戦の新構成（`title/`、#222、2026-09-28 に公開、#413） + 放送対局ページ（`live/`、#346、公開は #362。旧 `video_live.html` は `/live/` へ 301） + 鳳凰戦の新ページ（`houou/`、#518、公開は #540。`houou/leagues/` だけ noindex） + Mつくの一覧と各話（`mtsuku/`、#569、2026-10-15 に公開、#570） + 女流勉強会の一覧と各話（`study/`、#575、noindex・メニュー未掲載、公開は #576） + 女流桜花の新ページ（`ouka/`、#519、noindex・メニュー未掲載、公開は #591） + WRC リーグの新ページ（`jwrc/`、#594、公開は #599） + WRC-R リーグの新ページ（`wrcr/`、#366、公開は #611） + JPMLリーグの成績ページ（`jpml/`、#787、noindex・メニュー未掲載、公開は #788。成績の行が入るまでトップだけ） + プロテストの一覧と各話（`exam/`、#612、2026-10-19 に公開、#613） + 連盟プロの新ページと選手の個別ページ（`pro/`、#219、公開は #641。navbar・サイドメニュー・`sitemap-pro.xml` に載せる） + 「ログ」（`log/`、#639・#640。旧 `resource_logs.html` は `log/` へ 301） + 「良栄」のトップ（`r/`、#655、noindex・メニュー未掲載、公開は #656） + 「このサイトについて」（`about/`、#739、noindex・メニュー未掲載、公開は #740） + カレンダーを選んで登録するページ（`calendar/`、#727、2026-12-09 に公開、#728） + 「はじめての方へ」（`start/`、#770、手書き、noindex・メニュー未掲載、公開は #771） + 「今日の一問」と日ごとのページ（`quiz/`、#279、noindex・メニュー未掲載、公開は #772） + 推しの1年の共有用のページ（`pro/<slug>/2026/`、#776、noindex・メニュー未掲載） + 連盟プロの X のランキング（`pro/sns/` と部門・区分の8ページ、#792、noindex・メニュー未掲載、公開は #797）。大きく3系統に分かれる。

| 系統 | ページ数 | 状態 |
|---|---|---|
| ビルド時生成（型A・2列/3列） | 0 | 最後の `saikyo_mens.html` は 2026-12-06 に廃止し転送しない（404、#442）。旧 `resource_logs.html` は廃止し `/log/` へ 301（#640。生成スクリプト・`resource_logs.js` も消した）。旧 `video_live.html` は廃止し `/live/` へ 301（`?name=` は期限つきで `?q=` と同じに受ける、#362）。`scripts/lib/page.py` + 共有JS `table.js` を使う（#7）。3列だった旧 `video_mtsuku.html` は廃止し `/mtsuku/` へ 301（2026-10-15、#570。下の節の `video_mtsuku` の記述は移行当時の記録）。旧表 `jpml_titles.html` は廃止し `/title/` へ 301（#441）。旧 `jpml_test.html` は廃止し `/exam/` へ 301（2026-10-19、#613）。旧 `video_en.html` は廃止し転送しない（404、2026-10-19、#617）。旧 `rh_paifu.html` は廃止し転送しない（404、2026-11-06、#673） |
| ビルド時生成（型A'・多列テキスト） | 2 | `rh_results.html` / `rh_results_detail.html`。画像列を持たないため`.mj-table-auto`を使う（#7、完了）。どちらもブック「R_タイトル戦_成績」（`lib/houou_tab.py` の `SPREADSHEET_ID`）の「良栄」シートを**見出しの名前で**読む（要る見出しが無い・重なるときは止まる）。`rh_results` は「表示」が Y の行を「日付」の年ごとに集計する（得点＝「得点」の合計、「着順」〈半荘ごとの着順の文字〉の 1〜4 の個数から平均順位・トップ率・4位回避率・半荘数。着順に 1〜4 以外・空、「日付」と「ID」の年の食い違いで止まる。書式は旧「成績」シートの表示形式をコードで持つ）。`rh_results_detail` は 日付・団体・タイトル・対局・対局者・着順・得点・結果・twitter_url を表示の文字で読む。2026-11-07 までは mj_ryoei の「成績」「成績詳細」シートを読んでいた（#674）。暗い配色は `style.css` の `body.mj-nav-only-page` の規則が置き換える（#719） |
| ビルド時生成（型D・静的SVG） | 1 | `resource_efficiency.html`。表を持たないため`render_content()`を使う。外部JS・外部ドメインへの依存が一切ない（#7/#128、完了）。暗い配色は `style.css` が棒の `fill` 属性と文字の色を上書きする（生成物は明暗で共通、#719） |
| ビルド時生成（独自: 全カテゴリをまとめた辞書ファイルを組み立てる） | 1 | `resource_dictionary.html`。`scripts/generate_resource_dictionary.py` が「辞書」タブ（スプレッドシート「R_辞書・書籍・CD・記事・所属」、`lib/other_book.py`。「サブカテゴリ」列は読まない）と「プロ」タブから、カテゴリごとのデータ `dic/<スラッグ>.json` とページを書く。カテゴリは 一般用語 `mahjong`・連盟用語 `renmei`・連盟プロ `pros`（「プロ」タブから）・Mリーグ `mleague` の順（保存する行の順）。「辞書」タブに行の無いカテゴリは出さない。ページはカテゴリを選ばせず、形式のボタン（Microsoft IME・Google 日本語入力・Gboard）を押すと、`resource_dictionary.js` が全カテゴリを（読み, 語）が同じ行は先に並ぶカテゴリの行を残してまとめ、Microsoft IME 用（UTF-16LE・BOM 付き・CR+LF）・Google 日本語入力用（UTF-8・LF）・Gboard 用（見出し行 `# Gboard Dictionary version:1` と「読み TAB 語 TAB ja-JP」の `dictionary.txt` を無圧縮の zip に入れる）で保存させる。description と末尾の説明文に、同じ数え方の語数（`{count}`）を生成のたびに入れる。見た目は log/ と同じ新しい形の枠（`.mj-race.mj-houou`。色・暗い配色・白地の新しいナビは `style.css` と `navbar.js`）に、辞書だけの部品を `resource_dictionary.css` に置く（`style.css` には入れない。題名は見える h1「辞書」〈`.mj-race-title`、log/ と同じ〉。形式のボタン3つを1枚の面の中の行〈右に灰色の保存の印〉にする。保存した後に、押したボタンのすぐ下〈同じ面の中〉に「辞書ファイルをダウンロードしました。」とその形式の登録方法を出す〈JS が `#dicDownload` の `data-saved` に形式を入れ、CSS が出し分ける〉、#522・#672）（#377・#515） |
| ビルド時生成（サブディレクトリ、独自: 全画面ヒーロー+横スクロールカード列） | 1 | `wayhome/index.html`（URL は `/wayhome/`。2026-10-13 に `/video_wayhome.html` から移し、旧 URL は `_redirects` で 301、#559。ページ名は `video_wayhome` のまま）。`render_content()`+専用JS`video_wayhome.js`。新サイトのパイロット（`docs/notes/video-wayhome.md`）。個別ページ（下の行）と同じく、動画のタブをまとめたブック（`lib/video_book.py`、#578）の「帰り道」タブを見出しの名前で読み（`lib/wayhome.py` の `fetch_rows()`）、`data/youtube_meta.json` に無い回は外して生成する（#194） |
| ビルド時生成（サブディレクトリ、ヒーロー構成のエピソード個別ページ） | 39 | `wayhome/<動画ID>.html`。`scripts/generate_wayhome_episodes.py`（`docs/notes/video-wayhome.md`） |
| ビルド時生成（サブディレクトリ、Mつくの一覧と各話） | 一覧1＋61（2026-10-15） | `mtsuku/index.html`（URL は `/mtsuku/`）・`mtsuku/<動画ID>.html`。`scripts/generate_mtsuku.py`・`scripts/generate_mtsuku_episodes.py`（帰り道と同じ形、`docs/notes/video-mtsuku.md`）。2026-10-15 に公開（navbar・`sitemap-mtsuku.xml`・`llms.txt`、#570）。旧 `/video_mtsuku.html` は `_redirects` で 301 |
| ビルド時生成（サブディレクトリ、女流勉強会の一覧と各話） | 一覧1＋40（2026-10-15） | `study/index.html`（URL は `/study/`）・`study/<動画ID>.html`。`scripts/generate_study.py`・`scripts/generate_study_episodes.py`（帰り道・Mつくと同じ形、`docs/notes/video-study.md`）。noindex・メニュー未掲載、公開は #576 |
| ビルド時生成（サブディレクトリ、プロテストの一覧と各話） | 一覧1＋12（2026-10-19） | `exam/index.html`（URL は `/exam/`）・`exam/<動画ID>.html`。`scripts/generate_exam.py`・`scripts/generate_exam_episodes.py`（女流勉強会と同じ形、`docs/notes/video-exam.md`）。旧 `jpml_test.html` の YouTube の動画だけを移した。2026-10-19 に公開（navbar の「番組」・`sitemap-exam.xml`・`llms.txt`、#613）。旧 `/jpml_test.html` は `_redirects` で `/exam/` へ 301 |
| ビルド時生成（サブディレクトリ、最強戦のトップ） | 1 | `saikyo/index.html`。`scripts/generate_saikyo_pages.py`。2026-09-21 に一般公開し、navbar・`sitemap-saikyo.xml`・`llms.txt` に載る（#319・#348、`docs/notes/saikyo-page-design.md`）。2026-10-26 に質問欄とメニュー（年度別・個人成績・ランキング・対戦成績）の新しいトップに切り替えた（質問欄は 2026-11-04 に外した）（#627。下の「年度別・個人成績・ランキング」の行と同じ `write_menu()`）。旧年度ページ `saikyo/<年度>.html` は #549 で下の行へ移し、`_redirects` で 301 |
| ビルド時生成（サブディレクトリ、最強戦の年度・対局・卓のページ） | 年度数＋対局数＋卓数（878、2026-10-11） | `saikyo/<年度>/index.html`・`saikyo/<年度>/<対局識別子>.html`・`saikyo/<年度>/<卓のアンカー>.html`。`scripts/generate_saikyo_pages.py`（トップと同じスクリプト）。#549 で公開（`sitemap-saikyo.xml`・`llms.txt`。年度ページの URL は `/saikyo/<年度>/`、`_redirects` で `index.html` を返す）（#425、`docs/notes/saikyo-page-design.md`「新しい年度・対局・卓のページ」） |
| ビルド時生成（サブディレクトリ、最強戦の対戦成績） | 1 | `saikyo/vs/index.html`（URL は `/saikyo/vs/`、`_redirects` で index.html を返す。`?name=A`・`?name=A,B`）。`scripts/generate_saikyo_pages.py`（トップと同じスクリプト、`write_vs()`）。2026-10-26 に公開（トップのメニュー・`sitemap-saikyo.xml`・`llms.txt`、#623。#372、`docs/notes/saikyo-page-design.md`「対戦成績」） |
| ビルド時生成（サブディレクトリ、最強戦の年度別・個人成績・ランキング） | 8 | `saikyo/years/index.html`・`saikyo/players/index.html`・`saikyo/ranking/<スラッグ>/index.html`（6部門、2026-10-27 に9部門から減らした。外した3部門の URL は最強位へ 301。`_redirects` で index.html を返す）と、最強戦の出場の名簿 `saikyo/ask-players.json`（pro/ の生成が読む）。`scripts/generate_saikyo_pages.py`（`write_menu()`。新しいトップ `saikyo/index.html` も書く）。2026-10-26 に公開（トップのメニュー・`sitemap-saikyo.xml`・`llms.txt`、#627。#626、`docs/notes/saikyo-page-design.md`「年度別・個人成績・ランキングと新しいトップ」） |
| ビルド時生成（サブディレクトリ、タイトル戦の新構成） | 入口1＋大会数＋期数 | `title/index.html`・`title/<slug>/index.html`・`title/<slug>/<期>.html`（入口は年の切り替え〈`?year=`、#277〉を持つ）。`scripts/generate_title_pages.py`。navbar の「タイトル戦」から入口へ（#413、`docs/notes/title-pages.md`） |
| ビルド時生成（サブディレクトリ、鳳凰戦の新ページ） | 14＋在籍者数（691、2026-10-11。14 は 2026-12-10 の昇降級予測を足した数） | `houou/index.html`（トップ）・`houou/players/`（個人成績。リーグ推移はそのタブ）・ランキング9部門の `houou/ranking/<スラッグ>/`（通算は `total/`。`houou/ranking/` は `total/` へ 301）・`houou/leagues/`（個人成績のリーグのタブへ移すだけ、2026-10-12）・`houou/race/` の各 `index.html`・`houou/forecast/index.html`（昇降級予測。トップの4枚目のカード・サイトマップ・`llms.txt` に載せる。#376、公開は #758、CHAT-1212-FCS-14。確率は生成のときに `scripts/houou_forecast_calc.js`（node。100万回、表・節ごとに同じ種）で前もって計算して `houou/forecast/prob/<期>.json` に置き、`assets/houou_forecast.js` は読んで出すだけ〈CHAT-1211-FCS-08。1節の点の標準偏差は生成のときに順位変動のデータから数え直して小数1桁に丸める。前の結果と入力〈表の点・σ・回数・種・式の版 `FORECAST_CALC_VERSION`〉が同じ表は計算し直さない。全部の期を計算し直すと手元の4並列で約13分かかるので、Actions では100表を超えたら、過去の期の表のうち同じ位置・同じ人数の前の結果を、上限に収まらない分だけ古いまま使って警告を出す（進行中の期の表は古いまま使わない。古いまま使えない表だけで超えれば止める）〈σ の丸め・名前・回数・式が変わったときは、セッションの手元で順位変動のデータ `houou/race/*.json` から `generate_houou_pages.forecast_probs()` で計算してコミットする。CHAT-1211-FCS-08 の最初の計算もこの形〉〉、進行中の期は R_昇降級予測の「鳳凰」シート〈`lib/houou_live.py`、取り込みは `import-houou-ampai.yml`〉から `houou/forecast/<期>.json`、選手を探す部品の索引といる期・リーグは `houou/forecast/players.json`）。データは `houou/search.json`・`houou/players/leagues.json`（期ごとの各段の人数）・`houou/results/<選手名>.json`（在籍者だけ）・`houou/race/<期>-<1|2>.json`。`scripts/generate_houou_pages.py`（集計は `lib/ranking.py`・`lib/results.py`、順位変動は既存の生成スクリプトの部品）＋`assets/league.js`（検索の照合の規則は先に読む `assets/search_match.js`、#705）・`assets/league_race.js`（順位変動の写し。ouka/ と共有、2026-10-17 に改名）。公開は #540（`houou/leagues/` だけ noindex・サイトマップ外。旧4ページ〈`houou_*.html`〉は `houou/` へ 301。ファイルと生成は #582 で消した。#518・#520、`docs/notes/houou-top.md`） |
| ビルド時生成（サブディレクトリ、女流桜花の新ページ） | 13＋在籍者数（178、進行中の期だけの選手を含む、2026-10-18） | `ouka/index.html`（トップ）・`ouka/players/`・ランキング8部門の `ouka/ranking/<スラッグ>/`（`ouka/ranking/` は `total/` へ 301）・`ouka/leagues/`（リーグのタブへ移すだけ）・`ouka/race/`。データは houou/ と同じ並び。`scripts/generate_ouka_pages.py`（`generate_houou_pages.py` を設定 `OUKA` で動かす入口）＋`assets/league.js`・`assets/league_race.js`（houou/ と共有）。公開は #591（houou/ と同じく `ouka/leagues/` だけ noindex・サイトマップ外。旧3ページ〈`ouka_*.html`〉は `ouka/` へ 301。ファイルと生成は #582 で消した。#519・#516、`docs/notes/ouka-top.md`） |
| ビルド時生成（サブディレクトリ、WRC リーグの新ページ） | 13＋在籍者数（320、2026-10-18） | `jwrc/index.html`（トップ）・`jwrc/players/`（「リーグ」のタブが無く、期別・通算・部門別の3つ。名前の面に最高到達〈「タイトル」タブの決勝〉）・ランキング9部門の `jwrc/ranking/<スラッグ>/`（`jwrc/ranking/` は `total/` へ 301）・`jwrc/race/`。データは houou/ と同じ並び（`players/leagues.json` は無い）。`scripts/generate_jwrc_pages.py`（`generate_houou_pages.py` を設定 `JWRC` で動かす入口）＋`assets/league.js`・`assets/league_race.js`（houou/・ouka/ と共有）。公開は #599（noindex なし。旧2ページ〈`wrc_ranking.html`・`wrc_results.html`〉は `jwrc/` へ 301。ファイルと生成は #582 で消した。#594、`docs/notes/jwrc-top.md`） |
| ビルド時生成（サブディレクトリ、WRC-R リーグの新ページ） | 13＋在籍者数（184、2026-10-19） | `wrcr/index.html`（トップ）・`wrcr/players/`・ランキング9部門の `wrcr/ranking/<スラッグ>/`（`wrcr/ranking/` は `total/` へ 301）・`wrcr/race/`。jwrc/ と同じ並び。`scripts/generate_wrcr_pages.py`（`generate_houou_pages.py` を設定 `WRCR` で動かす入口）。公開は #611（noindex なし。旧ページは無い。#366、`docs/notes/wrcr-top.md`） |
| ビルド時生成（サブディレクトリ、JPMLリーグの成績ページ） | 1（2026-12-18。成績の行が入るまでトップだけ） | `jpml/index.html`（トップ）。行が入ると jwrc/ と同じ並び（`jpml/players/`・ランキング9部門・`jpml/race/`）。`scripts/generate_jpml_pages.py`（`generate_houou_pages.py` を設定 `JPML` で動かす入口）。noindex・メニュー未掲載、公開は #788（#787、`docs/notes/jpml-top.md`） |
| ビルド時生成（サブディレクトリ、連盟プロの新ページ） | 2＋在籍者数（1,098、2026-10-31） | `pro/index.html`（トップ: 選手を探す部品・最近見た選手・下から出るシートの絞り込み〈カテゴリの一覧〈よみ・所属・入会期・鳳凰・桜花・段位・性別・★〉から値を選ぶ、複数選択と重ね掛け。既定は全員〉・在籍者の表〈検索欄の語でも絞る〉。ページの中の質問欄は無い）・`pro/<slug>/index.html`（選手ごとの個別ページ。中身を HTML に焼き込む）と `pro/<slug>/plans.ics`（その選手の今後の予定の購読用カレンダー、全員分）・`pro/compare/index.html`（2人を並べる比較ページ、#276。`?a=&b=` を JS が読んで描く。noindex・canonical なし・サイトマップに載せない）。データは `pro/search.json`（選手を探す部品の索引）と `pro/plans.json`（全在籍者の今後の予定。サイトのトップ index.html が読む）と `pro/compare.json`（比較ページの値）。`scripts/generate_pro_pages.py`（各大会のページの生成物と live/ の対局者・実況・解説を読むので `regenerate.py` の `RUN_LAST` でそれらの後に作る）＋`assets/pro.js`・`assets/league.js`（検索）・`assets/search_match.js`（照合の規則、#705）。OGP は `docs/notes/pro-pages.md` の OGP の行。canonical は自分自身、サイトマップは `sitemap-pro.xml`。公開は #641（#219、`docs/notes/pro-pages.md`） |
| ビルド時生成（サブディレクトリ、連盟プロの X のランキング） | 9 | `pro/sns/index.html`（フォロワー数）・`pro/sns/<部門>/index.html`（ほかの6部門）・`pro/sns/office/`・`pro/sns/joined/`（フォロワー数の所属別・入会期別）。`scripts/generate_pro_sns.py` が SNS ブックの【5】X数値と `pro/search.json` を読む（`regenerate.py` の `RUN_LAST` で pro/ の後）。中身は `docs/notes/pro-pages.md`「X のランキング」。noindex・メニュー未掲載、公開は #797 |
| 手で動かす生成（サブディレクトリ、推しの1年） | 載せる数が 0 でない選手の数（604、2026-12-18） | `pro/<slug>/2026/index.html`（共有用のページ）と `pro/<slug>/2026/card-<ハッシュ>.png`（カード）。`scripts/pro_year_card.py` を公開時と 2027-01-04 に手で動かす（`regenerate.py` には入れない）。仕様は `docs/notes/pro-pages.md`「推しの1年（2026年のまとめ、#776）」。noindex・メニュー未掲載 |
| ビルド時生成（サブディレクトリ、「ログ」のページ） | 1 | `log/index.html`（URL は `/log/`、`_redirects` で index.html を返す）と検索用のデータ `log/search.json`。`scripts/generate_log_pages.py` が3層の【2】を【3】で直した行（`lib/log_rows.py` の `merged_rows()`）から再投稿（過去メシ）・載せない投稿・本文の語（催事・再掲）・店名が空の投稿を外し（docs/notes/log-page.md「載せない投稿・店」）、店（place_id）ごとにまとめて書く（店の駅の座標・駅の候補・都道府県は国土数値情報の駅の一覧から、`lib/stations.py`）＋`assets/log.js`。公開は #640（「リソース」の「ログ」、旧 `resource_logs.html` から 301。#639、`docs/notes/log-page.md`） |
| ビルド時生成（サブディレクトリ、放送対局ページ） | 947（2026-11-04） | `live/index.html`・`live/<タイトル戦>/index.html` 以下と、トップの検索用のデータ `live/search.json`。`scripts/generate_live_pages.py`（`sitemap-live.xml` も書き出す）。公開は #362（`docs/notes/live-page-design.md`） |
| ビルド時生成（サブディレクトリ、カレンダーのページ） | 1 | `calendar/index.html`（URL は `/calendar/`、`_redirects` で index.html を返す）。カレンダーを1つずつ選んで自分のカレンダーに登録するページ（7行。まとまり〈連盟・Mリーグ・最強戦〉ごとの見出しと面に分ける〈#763〉。行ごとに下から出るシートで追加の仕方を選ぶ。一覧の上に重ねた月表示〈Google カレンダー〉へのリンク。7行の下に「選手の予定」〈検索欄。空ならお気に入り〈★〉、入力すれば候補〈10人まで〉を、ほかのページの候補と同じ形の行〈写真・名前・所属と期・追加のアイコン〈7行と同じ右端〉〉で出し、押すとその選手の `pro/<slug>/plans.ics` のシート。`pro/search.json` は、★ のいる端末では開いた時に、いない端末では先読み（「navbar.js と検索欄」）か最初の操作のときに1回だけ読む。JS が動かなければ出さない。#730・#732・#733・#761〉。シートの部品は pro/ の `ics_sheet()` と同じ、開閉とコピーは `assets/calendar.js`）。`scripts/generate_calendar_page.py`（#727、公開は #728） |
| ビルド時生成（サブディレクトリ、「このサイトについて」） | 1 | `about/index.html`（URL は `/about/`、`_redirects` で index.html を返す）。運営者・データの出典と反映の時点・誤りの連絡先・記録の扱い・クレジットの1枚。文面は `scripts/generate_about_page.py` の定数で、シートは読まない。クレジットの表記は楽天（`lib/other_book.py`）・log/ の利用条件と駅の出典（`generate_log_pages.py`）・最強戦の ABEMA（`generate_saikyo_pages.py`）の定数を読み込む。noindex・メニュー未掲載、公開は #740（#739、全体の直し #734 の段2） |
| ビルド時生成（サブディレクトリ、「今日の一問」） | 2＋日ごとのページ（初日〜再生成の日の先14日。初日より後は消さない） | `quiz/index.html`（URL は `/quiz/`）・`quiz/<YYYY-MM-DD>/index.html`（日ごとのページ。`_redirects` の `/quiz/:slug/` で index.html を返す）・出題の `quiz/json/days.json`（初日〜先365日。再生成の日までの日は前の値を残す。型〈`format`〉・初日〈`first`〉の違う前の値は残さない）・名前の欄の候補の `quiz/json/players.json`（在籍者全員）・トップのカードの元の `quiz/json/top.json`（公開しているかと今日〜先14日の番号・ヒント①。未公開の間は `{"open":false,"days":[]}`）。JSON を `quiz/json/` に置くのは、`_redirects` の `/quiz/:slug  /quiz/:slug/  301`（末尾 `/` の無い日ごとのページ）に当てないため。`quiz/index.html` はその前の静的な行で `/quiz/` へ 301（2026-12-19 の決定34）・日ごとの OGP 画像 `quiz/ogp/`（字体と Pillow があるときだけ描く。regenerate-page.yml は push・`all`・`pro_pages` のときだけ字体を取るので、`quiz_pages` だけの手動実行では描かず、新しい日のページは共通の画像を指し、次の週次の `all` で描く）。`scripts/generate_quiz_pages.py` が pro/ の生成物（`workers/ask/data-profile.json`・`pro/compare.json`・`pro/search.json`。シートは読まない）を読み、「今日の選手は誰？」（ヒント5つ、⑤は誕生日。誕生月は出さない）を出す。名前の欄は問いのすぐ下に置き、その下にヒント①〜⑤と答えた選手の札（候補の一覧はヒントの上に重ねる。2026-12-18 の決定）。答えた後は、当てたときだけ「正解！ …」の一言、答えの選手のカード（pro/ の上部と同じ写真・名前・読み。写真が無い・読めないときは頭の1字の丸。カード全体が `/pro/<slug>/` へのリンク。読みと写真〈200×200〉は `days.json` の各日に持たせる）、投稿文（1行目「今日の一問 #N」・2行目のマス・3行目の URL）、共有のアイコン（X と、Web Share API の使える端末は共有・使えない端末はコピー。アイコンは生成時に焼き、JS が出し分ける）を出す（2026-12-19 の決定）。初日より前の日のページ・画像と、先の日のどのページも指さない画像は生成のたびに消す（`prune()`）。公開の切り替えは下の「今日の一問の公開の切り替え」。`regenerate.py` の `RUN_LAST` で pro/ の後に作る。動きは `assets/quiz.js`（名前の欄は `assets/suggest.js`・照合は `assets/search_match.js`。記録は localStorage の `mj:quiz-days`。今日の問いを答え終えたら `mj:quiz-answered` の知らせを出し、`assets/hit.js` が計測に送る〈`docs/notes/hit-worker.md`〉。スマホでキーボードが出ている間は名前の欄を見える範囲の上へ送り、候補の一覧を見える高さに収める〈visualViewport〉）、見た目は `assets/quiz.css`。決定は `docs/decisions/quiz.md`。noindex・メニュー未掲載、公開は #772 |
| ビルド時生成（サブディレクトリ、「良栄」のトップ） | 1 | `r/index.html`（URL は `/r/`、`_redirects` で index.html を返す）。平野良栄の経歴とポートフォリオの1枚のページ（自己紹介・数字で見る・出演）。中身はスプレッドシート「R_良栄」と `scripts/generate_ryoei_pages.py` の定数から作り、`pro/search.json` を読むので `RUN_LAST` で pro/ の後に作る（毎朝の再生成の対象）。その上に「記憶の中を一人称で歩ける空間」（夜の水辺の広場・屋外上映・雀荘の建物の中の対局室。`assets/ryoei/world.js`・`world.css`、Three.js は `assets/vendor/three-0.169.0/`）を重ねる（#657、`docs/notes/ryoei-world.md`）。「新サイトの基本の形」の例外。noindex・メニュー未掲載、公開は #656（#655） |
| ビルド時生成（サイトのトップ） | 1 | `index.html`（URL は `/`、`_redirects` 先頭の行で index.html を返す）と、お気に入りの予定が読む `top/birthdays.json`。同じ `top/` の `updates.json`（更新情報）はトップの生成ではなく `scripts/feed_updates.py` が書く（#748、`docs/notes/updates-feed.md`）。#101 の新トップ。お気に入りの予定（JS が描く。誕生日の JSON は `lib/birthdays.py`、鍵が要る）・道場部ゲスト（`pro/plans.json`・`workers/ask/data-profile.json`）・書籍（「書籍」シート）・番組（帰り道・プロテスト・Mつく、シートを読む）・今日は何の日？（title/ の生成物・書籍）。pro/ の生成物を読むので pro/ の後に作る（`RUN_LAST`）。毎朝 `update-live-channel.yml` が作り直す。`scripts/generate_top_page.py`、`assets/top.js`（日付の出し分け・「もっと見る」）。2026-12-09 に未公開の `top/` から切り替えて公開した（旧 `/top`・`/top/` は `/` へ 301。手書きのトップ〈iPortfolio テンプレート由来〉と `index.css`・`index.js`・テンプレートの vendor 6つは消した。#101、`docs/notes/top-page.md`） |
| 静的なページ | 2 | `404.html`・`start/index.html`（「はじめての方へ」、URL は `/start/`、`_redirects` で index.html を返す。1画面×5ステップ〈連盟とは・推しを見つける・★・カレンダー・ホーム画面〉。手書きで、ロジックは同じフォルダの `start/start.js`〈見た目は `start/start.css`〉。シートは読まず、人数と検索は `pro/search.json` を開いた時に1度読み、照合は `assets/search_match.js`、★ は `mj:favorites` に足す。今のステップは URL の hash（`#2`〜`#5`、replaceState）。ステップ4は /calendar/ の「放送対局」の行とシートの写しで、動きは `assets/calendar.js`〈見た目は `assets/calendar.css`、写しのずれは `scripts/tests/js/start.test.js`〉。`start.js` は calendar.js と名前がぶつからないよう関数で包む。ステップ5のブラウザ（Safari・Chrome）のボタンは辞書の `resource_dictionary.css` の `.mj-dic-btn` で、中は端末ごとの段（判定した端末を上。1行目は「トップを開く」のボタン、手順の中のボタン〈共有・︙ など〉は読み上げの名前の付いたインラインの SVG のアイコン）。`lib/page.py` を通らないので、共通の head の変更は手で足す。noindex・メニュー未掲載、公開は #771（#770）） |

ページを書かない生成対象が4つある: `ask_data`（`scripts/generate_ask_data.py`）と `ask_data_ouka`（`scripts/generate_ask_data_ouka.py`、女流桜花の分、#519）・`ask_data_jwrc`（`scripts/generate_ask_data_jwrc.py`、WRC リーグの分、#594）・`ask_data_wrcr`（`scripts/generate_ask_data_wrcr.py`、WRC-R リーグの分、#366）は Worker `mj-ask` が同梱する検索データ `workers/ask/data.json`・`data-ouka.json`・`data-jwrc.json`・`data-wrcr.json` だけを書く（配信しない。#542、`docs/notes/ask-worker.md`）。

### 今日の一問の公開の切り替え（#772、2026-12-19 の決定29〜31・2026-12-20 の決定37）

切り替えは `scripts/generate_quiz_pages.py` の `LAUNCH_DAY`（`None` は未公開）1か所。quiz の生成が `quiz/json/top.json` の `open` に書き、トップの生成（`scripts/generate_top_page.py` の `quiz_open()`）は生成の時点でその `open` だけを読む（トップの生成は quiz の生成に依存しない）。公開していれば見出しとカード1枚の枠を見せて焼き、`assets/top.js` が中身（#N・ヒント①・答えのマス）だけを入れる（下の面を押し下げない、決定37・#780）。JSON が読めない・今日の出題が無いときは枠ごと隠す。公開していなければ見出しと面は hidden で、カードも焼かない

| | `LAUNCH_DAY = None`（今） | `LAUNCH_DAY = datetime.date(年, 月, 日)` |
|---|---|---|
| #1 の日（`FIRST_DAY`） | `TRIAL_FIRST_DAY`（2026-12-16、試し） | 公開の日。`days.json` の `first` が変わるので、前の出題は残さず選び直す |
| 日ごとのページ・OGP 画像 | 2026-12-16〜 | 公開の日より前のページ・画像を消す（決定30。その URL は 404） |
| noindex | 全ページにあり | 外す |
| トップの「今日の一問」 | 出さない（`top.json` の `open` が偽。トップの生成は枠を焼かない） | トップの生成が枠を焼き、今日の問いのカードを1枚出す |

公開の日の手順（公開の指示で）:

1. `LAUNCH_DAY` に公開の日を書く（日本時間のその日に生成する。前の日に生成すると前の日が #1 になる）
2. `OGP_FONT=<NotoSansJP-Bold.otf のパス> python3 scripts/regenerate.py quiz_pages`（字体が無いと OGP 画像を描かない。`cloudflare` への push の再生成は字体を取るので、そこでも描かれる）。`quiz/json/top.json` の `open` が真になる
3. 2 を作業ブランチに push してから、トップを作り直す: `regenerate-page.yml` を作業ブランチの ref・`target_page: top_page` で手動実行する（Code の環境にはシートの鍵が無い。トップの生成は2の `top.json` を読むので、必ず quiz の生成の後。毎日の `all` も `RUN_LAST` で top_page が quiz_pages の前だが、読むのは公開の日から変わらない `open` だけなので2日目からは順は効かない）。index.html の今日の一問の節が見えるカードの枠になったことを確かめる
4. 未公開を確かめているテスト（`test_quiz_pages.py` の `UnpublishedTest`、日ごとのページ・/quiz/ の noindex、`test_top_page.py` の `test_quiz_open_reads_only_open` の「今は未公開」）を公開の形に直す
5. `docs/new-page-checklist.md` の段2のうち quiz で要るもの: navbar・サイトマップ・`llms.txt`・トップのお知らせに1回（決定31）・上の「ページの一覧」の「noindex・メニュー未掲載」・#304 の公開日。トップの面の計測の名前（`top-quiz`）は入れてある
6. 効果を見る: 自ドメインの計測（`docs/notes/hit-worker.md`）の `quiz-<hit|miss>-prev-<yes|no>`（答えた端末の数と、前の日も答えた割合）と `top-quiz`（トップのカードを押した数）を、月次で #304 に付く計測のコメント（`scripts/fetch_hit_counts.py`。答えた数・当てた割合・前の日も答えた割合・`top-quiz`、決定38）と CSV で読む

公開を取り消すとき（`LAUNCH_DAY` を `None` に戻す）も、quiz の生成の後にトップを作り直す（作り直すまでは焼いた枠が残り、`assets/top.js` が隠すときに一度ずれる）。

### 今日の一問の過去の問題・次の問題まで・端末の記録（#279、2026-12-23 の決定40〜42）

- 過去の問題の一覧（決定40）: /quiz/ の問題の面の下（答えた日数の行の下）に見出し「過去の問題」。昨日から前へ7日（`assets/quiz.js` の `PAST_DAYS`）、新しい順。今日・明日以降と、初日（`days.json` の `first`）より前の日は出さない。1行は「#N 12月22日（火）」と右に端末の記録の結果（「ヒント③で正解」「外れ」「途中」「まだ」。後から答えた日も同じ）で、行全体が日ごとのページへのリンク。答えの名前は出さない。生成は閉じた枠（`#quiz_past`）だけを焼き、行は JS が `days.json` と記録から入れる。0件なら見出しごと出さない
- 「前の問題」（決定40）: 日ごとのページの下に、前の日のページへのリンク（初日のページには無い）。先の日のページ（先の14日分を置いている）から明日以降のページへ行かせないよう閉じて焼き、JS が前の日が今日（日本時間）までのときだけ出す。「次の問題」のリンクは作らない
- 次の問題まで（決定42）: 今日の問題を答え終えたとき（開き直したときも）だけ、共有のアイコンの下に「次の問題まで あと 3時間12分」（1時間を切ったら「あと 12分」。分は切り上げ）。/quiz/ と今日の日ごとのページで出し、過去の問題・後から答えた日では出さない。切り上げた分が変わるたびと、画面に戻ったとき（`visibilitychange`・`pageshow`）に書き直す。日本時間の0時を過ぎたら「新しい問題が出ました」（/quiz/ へのリンク）。行（`#quiz_next`）は読み上げの `#quiz_result`（`aria-live`）の外に置く
- 端末の記録（localStorage の `mj:quiz-days`）: `{日付: {g: [[slug, 名前], …], k: 当てたヒントの数（外し切ったら 0。答え終えるまで無い）, l: 1}}`。`l` は後から答えた印で、答え終えた時点の日本時間の日付が問題の日と違えば付ける（今日の問題を開いたまま0時を過ぎた場合を含む）。`l` の無い今までの印はその日に答えたもの。今までの印は書き換えない
- 後から答えた日（決定41）は、答えた日数（「M月に答えた日数」）・投稿文の「今月 N日目」・計測の「前の日も答えた」（`answeredDayBefore()`）に数えない。投稿文は「 · 今月 N日目」を省く。計測の「答えた」も送らない（今日の問いでないため）。送る名前・区分は増やさない
- `docs/new-page-checklist.md` の `mj:quiz-days` の行と `docs/notes/hit-worker.md` の `prev` の説明は、未マージの `work/1221-top` が同じ行・同じ表を変えているため、CHAT-1223-QIZ-11 では直していない（この節が正）

### 生成スクリプトの構成（lib/page.py）

- **`scripts/lib/sheets.py` はすべての生成スクリプトがスプレッドシートを読む共通の入口なので、改修するときは汎用性を保つ**（特定のページの都合を入れない。退役した `docs/new-site-design.md` §9 から移した）
- 型A/A'のページは`scripts/lib/page.py`（HTMLテンプレート・行組み立て・画像セル・エスケープの共通処理）を使い、各`scripts/generate_<ページ名>.py`は「設定(`PageMeta`/`TableConfig`) + 行組み立て関数」だけを持つ（#7の共通化）。型C・型D・`video_wayhome.html`・`wayhome/`のエピソード個別ページは表を持たないため`lib/page.py`の`render_content()`を使う。いずれも`scripts/lib/sheets.py`経由でスプレッドシートを読む（Sheets API、`google.visualization.Query`と同じSELECT構文の一部を再現する。下の「シートの読み方（Sheets API）」）
- `lib/page.py`はサブディレクトリのページ（`wayhome/`配下）向けに`asset_prefix`引数を持つ（既定は空文字、#162）。head内のアセット参照（`style.css`・`assets/vendor/*`・`favicon.ico`・`navbar.js`・`table.js`）にこの接頭辞を付ける。`wayhome/`配下のページは`"../"`を渡す。あわせて`PageMeta`に`og_image`/`og_image_width`/`og_image_height`/`og_image_alt`/`canonical`を持たせ、ページごとに差し替えられるようにした（既定はそれぞれ`img/ogp/site/index-white.png`（#581）・1200×630・`"ryoei.pro"`・`None`=canonicalなし。#113の判断どおり）。サブディレクトリを増やす場合はこの仕組みを再利用できる
- **ページ別のOGP画像は`img/ogp/<区分>/`以下に置く（#339）。** 全ページ共通の画像は`PageMeta.og_image`の既定`img/ogp/site/index-white.png`（白地・黒字、#581。旧`img/ogp.png`は promo_video の締めの画面が使う）。「帰り道」は一覧ページの`img/ogp/wayhome/index-<最新話の公開日>.jpg`1枚だけで、`scripts/build_wayhome_ogp.py`が書き出す。名前は`lib/wayhome.py`の`list_og_image_name()`で決め（immutable配信のため中身が変わるときは名前を変える、`docs/notes/ogp.md`）、参照は`resolve_list_og_image()`を通す。今の最新話の画像が未生成なら共通の画像に戻るためページ生成は止まらない。**個別39ページの`og:image`はYouTubeのサムネイル（`resolve_hero_thumb()`、幅・高さはAPIの実寸）をそのまま使う。** 一度はページ別に焼いた画像を使ったが、サムネイルにシリーズ名・大会名・選手名が焼き込まれており、Xのカードでは`og:title`も画像に重なるため二重になる。2026-09-16に取りやめた。最強戦のトップは`img/ogp/saikyo/index-white.png`（`og_image_for()`、卓・カードの代わりの画像も同じ、#343・#581）。title/ は全ページ`img/ogp/title/index-white.png`（`OG_IMAGE`、#232・#581）、houou/ と旧`houou_*.html`は`img/ogp/houou/index-white.png`。4枚とも共通画像と同じ白地・黒字（#212529・#ffffff）で、作り方は`docs/notes/ogp.md`「ページの種類ごとの og:image・og:type の規則」（2026-10-16 に最強戦の橙色・黒地〈CHAT-0916-SY-07〉と大会ごとの画像をやめた、#581）
- `PageMeta`は`og_title`（既定`None`＝`<title>`と同じ）を持つ。SNSのカード見出しだけを短くしたいページで指定する。「帰り道」の個別ページは`<title>`にシリーズの正式名を残したまま、og:titleを「<大会名> <選手名> | 帰り道 | ryoei.pro」にしている（#339。短縮形は`lib/wayhome.py`の`SERIES_SHORT`）
- `wayhome/`のエピソード個別ページは`?name=`等のURL変種を持たないため、#113（canonicalなしの判断）の理由が当てはまらない例外として`<link rel="canonical">`を持つ（39ページ）。他27ページはcanonical無しのまま
- 在籍者の英字の姓名・所属は「プロ」シート（C・D・E列）ではなく連盟員名簿のブック（`lib/meibo.py`。英字の姓名は「【2】値貼付」タブの「登録名英字姓」「登録名英字名」、所属は「公開」タブ）から登録名で引く。在籍者が名簿のどちらかのタブにいない・名簿の人数が1,000〜1,300を外れるときは生成を止める（#536 の段2）
- 最新の期のリーグの Ampai の URL は「R_タイトル戦_マスタ」の「Ampai」シート（`lib/ampai.py`、`live.SPREADSHEET_ID`、#624）から引く。最新の期の行がブックに1行も無いときは `check-meibo.yml` の毎週月曜の実行（run-weekly。2026-12 までは毎朝 run-daily、`scripts/check_ampai.py`）が issue「Ampai の URL が無い期」に書く（#548。点検が読むのは集計元の「鳳凰」「桜花」の期だけ、`lib/pro_stats.py`）。`generate_ouka_leagues.py` の選手候補は「桜花」タブに1行でもある在籍者
- X・note・YouTube の ID と画像の URL は「プロ」「連盟プロ以外」の列ではなく SNS ブックから `lib/sns.py` で引く（2026-10-11、#514、`docs/notes/sns-book.md`）。SNS ブックの YouTube の画像は YouTube Data API（channels.list）から取った `data/youtube_channels.json` を `update_sns_book.py` が読む（#3。キーは Actions secret `YOUTUBE_API_KEY`、`fetch-youtube.yml`）
- 旧 `jpml_pros.html`（独自の `generate_jpml_pros.py`。鳳凰戦の列・成績の8項目〈`lib/pro_stats.py` が集計〉・YouTube アイコン）は 2026-12-05 に退役し pro/ へ 301 で移した（#645。`workers/pros-redirect/`）
- `wayhome_episodes`だけは出力が単一ページではなく`wayhome/`配下39枚になる（#162）
- `saikyo_pages`（`scripts/generate_saikyo_pages.py`）も出力が単一ページではなく、`saikyo/`配下のトップ・年度・対局・卓のページと、`sitemap-saikyo.xml`（全部）になる（#319・#549、`regenerate.py`の`OUTPUT_OVERRIDES`は`"saikyo/"`）。表を持たず`render_content()`と`assets/saikyo.js`を使う。設計は`docs/notes/saikyo-page-design.md`
- `title_pages`（`scripts/generate_title_pages.py`）は`title/`配下の入口・大会ページ・期ページと、`sitemap-title.xml`を書き出す（#222、`OUTPUT_OVERRIDES`は`"title/"`）。`sitemap-title.xml`は公開（#413、2026-09-28）から`sitemap.xml`が参照する。仕組みは`docs/notes/title-pages.md`
- **複数のスクリプトが使う定数・関数（シートのクエリ・列の定義など）を変えるときは、その名前を import・参照している所を `git grep` ですべて洗い出し、マージの前に `python3 scripts/regenerate.py all` で全ページを再生成して差分を確かめる。** ほかのスクリプトが借りて列の位置で読んでいると、そちらのページが黙ってずれる

### シートの読み方（Sheets API、#557）

2026-10-21 から、`lib/sheets.py` は読み取り専用のサービスアカウント `sheets-reader` の鍵（環境変数 `SHEETS_READER_SA_KEY`、GitHub Actions のシークレットにだけ置く）で Sheets API を読む。
それまではログインせずに gviz・htmlview・CSV エクスポートで読んでいた。鍵の用意と、専用フォルダ「【本番環境】」の非公開化の段取りは `docs/notes/sheets-reader.md`。

- **gviz の返し方をそのまま再現する**（`_select()`。生成物を変えないため。2026-10-21 に全タブで gviz と CSV エクスポートを突き合わせて規則を確かめ、全ページの新旧の生成の差分0でマージした）:
  見出しは1行目の表示の文字、列はグリッドの列数まで、完全に空の行は返さない、列ごとに空でないセルの型（数・文字・真偽）の多い方を列の型にして型の違うセルは空（None）にする（#548 の Ampai の「組」もこれ）。
  日付は表示の文字で返す（gviz は `Date(y,m,d)` だったが、日付の列は `formatted=True` でしか読んでいない）
- **SELECT 文は生成が使う形だけを読む**: `SELECT 列,…`（または `*`）・`WHERE 列 = "値"`（生の値と比べる。前後の空白は落とさない）・`ORDER BY 列 [DESC]`（空は小さい値、同じ値は元の順）・`LIMIT`。ほかの形は止める
- **読む回数**: ブックごとに `spreadsheets.get` 1回（タブ・gid・グリッドの列数・隠れた行）、タブごとに `values.get` 2回（生の値と表示の文字）。プロセスの中ではキャッシュする。
  `regenerate.py` の1回の実行の中では、ページ（別のプロセス）の間でも共有する（#662）: 実行の始めにリポジトリの外の一時ディレクトリを作って環境変数 `SHEETS_CACHE_DIR` で子に渡し、
  `lib/sheets.py` は同じ要求（URL・引数）の応答をそこから返す（ファイル名は要求の SHA-256。読めないファイルは読み直す）。実行の終わりに消すので、次の実行はシートを読み直す。
  環境変数が無ければ（生成スクリプトを単独で動かす・ほかのワークフローから呼ぶ）プロセスの中だけ。生成の途中でシートへ書くページは無い前提（書くページを足すときは見直す）
  読み取りの上限（1分あたり）の 429 と 5xx は待って繰り返す（最大7回、64秒まで）。タイムアウト・接続の失敗は `lib/net_retry.py`
- **止める**: 鍵が無い、認証・権限の失敗（401・403）、無いブック。警告で通さない（非公開の後に検査が黙って省かれないように）。Claude Code の環境には鍵を置かないので、
  コンテナではシートを読む生成は動かない。確かめは `regenerate-page.yml` の手動実行（入力 `dry_run`・`check`、`docs/notes/github-actions.md`「regenerate-page.yml」）と `check-sheets-reader.yml` で行う

### シートのフィルタ・隠れた行の検知（#432・#510）

gviz はフィルタで隠れた行・手で非表示にした行・折りたたんだグループの行を返さなかった（2026-09-21、「連盟プロ以外」が732行のうち460行しか読めず、
最強戦の選手154名が未登録に見えた。CHAT-0921-MT-04。#510 で非表示・折りたたみも同じと実測）。Sheets API は隠れた行も返すが、
シートの見た目と生成物が食い違わないよう、今までどおり止める。

- `check_not_filtered()` が、ブックのメタデータの `rowMetadata` の `hiddenByFilter`・`hiddenByUser` と、`rowGroups` の折りたたみ（`collapsed`）から隠れた行を引き、
  A列が空でない行が1行でも隠れていれば `FilteredSheetError`（`ValueError` の派生）で生成を止める（メッセージは「フィルタ、または非表示・折りたたみの行があります」）。
  `fetch_sheet()`・`fetch_records()`・`fetch_table()` の入口で呼ぶので、シートを読むスクリプトはすべてこの検査を通る。タブごとに1回
- **通知は生成の失敗そのもの**（常設issueは作らない）。止まったページだけが飛ばされ（ほかのページは生成・コミットされる）、`regenerate-page.yml` が失敗して GitHub から通知が届く
  （飛ばしたページと理由はジョブのサマリ。`docs/notes/github-actions.md`「regenerate-page.yml」、#533）。解くには、フィルタの解除か行の再表示（グループの展開）

### 生成を止める条件の設計（#222 の実例）

スプレッドシートを読む生成スクリプトは、入力の食い違いに気付かないまま壊れたページを書き出さないよう、次を「生成を止める条件」にする。
止まるのはそのページだけで、`regenerate.py` が途中の出力を戻して飛ばし、ほかのページは続ける（`docs/notes/github-actions.md`「regenerate-page.yml」、#533）。
`generate_title_pages.py` はこの形で、title/ の第1段（CHAT-0916-TT-07〜TT-16）で止まったのはすべて実際の食い違いだった。新しい生成スクリプトでも同じ形にする。

- 読むタブの見出しの照合。列の並べ替え・改名で別の列を読んだまま生成が通らないように
- タブのフィルタ・隠れた行。A列が空でない行が隠れていれば止める
  （上の「シートのフィルタ・隠れた行の検知」。`lib/sheets.py` が共通の入口で行うので、生成スクリプト側の実装は要らない）
- 置換文字（U+FFFD）・制御文字。取り込みでの文字化けをページに出る前に捕まえる
- マスタのタブとの不整合。キー（大会名など）の欠け、組み立てた値と記録されている値の食い違い、出力の件数と入力の行数の一致検査

**シート由来の止まる理由・警告には、動画ID（か行番号）と列名を含める**（名前だけでは直す側がセルを探し、直しが漏れる。Mつくで1セル漏れた）。

**一般の方の名前（女流勉強会の生徒など）は、生成のログ・警告・止まる理由に出さない。** Actions のログは残るため。Actions（環境変数 `CI`）では件数だけにし、名前の一覧は手元で生成するときだけ出す（`lib/study.py` の `student_report()`、2026-10-16）。公開しているプロの名前は今のまま出してよい

**マスタのタブは、チャットの指示と並行して平野さんが変えることがある。** 読み込んだ現在の値（行数、表示・区分・状態のように
表示対象が変わる列）を生成の出力に出し、指示文の前提と違えば手を入れずに報告する（CLAUDE.md「Chat-Ref」）。
title/ では「タイトル戦」タブの大会の改名が「タイトル」タブと合わずに生成が止まり（CHAT-0916-TT-14、TT-15 で解消）、
区分の変更・大会の追加でも表示対象と検査対象が変わった（CHAT-0916-TT-11・TT-15）。

- **読んでいる最中に平野さんがタブを貼り替えていることがある。** 貼り替えの途中を読むと、行数が急に減った状態が返る
  （CHAT-0916-LV-17 で「放送対局」3,115行が 1,254行に見えて中断。LV-23 も編集の途中の可能性で中断）。
  シートを読む作業では、行数が想定と違う・読み直すたびに変わるときに止める。大量の貼り替えを伴う作業では、平野さんが貼り終えたと伝えてから読む
- **無いタブ名は止める。** `lib/sheets.py` は Sheets API のタブの一覧（`check_sheet_exists()`）に無いタブ名なら止める（gviz は先頭のタブを黙って返していた、CHAT-0916-LV-11）。
  生成では見出しの照合も必ず行う
- **列は見出しの名前で読む。** タブ名・列名・列順はシート側で変わる（LV-11「プロ以外」→「連盟プロ以外」、
  LV-29「全動画」→「連盟ch」・列「候補」→「放送対局」・列の並べ替え）。`fetch_records()` のように、生成に使う列の見出しが
  欠けている・重複しているときだけ止め、知らない列が増えても止まらない形にする（列記号の `SELECT A,I,J` は並べ替えで無言に別の列を読む）
- **「プロ」シートは `lib/pro_sheet.py` の `fetch_pros()` で読む**（#536）。ブックは「ryoei.pro_選手」（`pro_sheet.SPREADSHEET_ID`。「連盟プロ以外」「別名」も同じブックで、`lib/live.py` の `PLAYERS_SPREADSHEET_ID`・`spreadsheet_of()`、#567）。読む列は見出しの定数（`pro_sheet.NAME`・`SORT_KEY` など）の組で渡し、
  在籍は見出し「表示」が Y の行（旧 `WHERE Y = "Y"`）、並びは `sort=True` で「ソートキー」の順（旧 `ORDER BY B`）。
  「表示」が N の人（名簿にいて本番に出す時機を待つ人）は、本人のページ（pro/・houou/ の在籍者・辞書・誕生日・SNS ブック）には出さず、
  ほかの人のページ（/live・title/・saikyo/・順位変動・帰り道・書籍）と検査（名簿・最強戦の未登録・帰り道）・道場部ゲストの照合では
  登録済みとして名前だけで扱う（写真・X は出さない）。後者は `fetch_pros(..., hidden=True)`（`lib/sns.py` の同名の関数は、その人の SNS の値を空にする）で読む（2026-10-13）。見出しはセル内改行を除いて比べ
  （「鳳凰\nAmpai」は `鳳凰Ampai`）、A列の「登録名\n0.74」は改行の前の「登録名」で引く（#467）。必要な見出しが無い・2つ以上の列に当たるときは止める。
  SNS の見出し（`X_ID` など `pro_sheet.SNS_HEADERS`）を渡すと止める（列は 2026-10-12 に廃止。値は `lib/sns.fetch_pros()` が SNS ブックから入れる、#514）。
  列記号で「プロ」を読む箇所は無い（`scripts/tests/test_pro_sheet.py` が `WHERE Y = "Y"`・`PRO_QUERY` などの再登場を検査する）。
  **廃止する11列（C・D・E・O〜U・W、`pro_sheet.RETIRED`）はどこも読まない**: 英字の姓名・所属・読みは名簿（`lib/meibo.py`。`check_pros()` が在籍者の欠けと人数を検査して止める）、
  成績の8列は読まない（旧 jpml_pros だけが使っていた）、鳳凰戦の選手候補は `lib/houou_leagues.py` の `load_candidates()`（「鳳凰」タブに1行でもある在籍者）
- **在籍者（「プロ」シート）が変わったとき（退会・入会・「表示」の切り替え）に作り直す生成物**（2026-10-17、HOU-67。HOU-64 で退会者1名を除いたとき、指示の対象の外の生成物が残った）。
  ページ名は `regenerate.py` の対象名。読み元は `pro_sheet.fetch_pros()`（`lib/sns.py` の同名を含む）と `lib/meibo.py`。洗い出しは `grep -l "fetch_pros\|meibo\.fetch" scripts/generate_*.py scripts/lib/*.py`
  - 在籍者だけを出す（行・人数・順位が変わる）: `houou_pages`（`houou/search.json`・`houou/ask-players.json`・`houou/results/`・ランキング・説明文の人数）、`pro_pages`（在籍者のページと人数）、
    `ask_data`（`workers/ask/data.json` の `people`・ランキング）、`resource_dictionary`（`dic/pros.json`）。
    `scripts/sync_birthday_calendar.py`（誕生日のカレンダー、ページではない）も在籍者を読む
  - 登録済みの名前として読む（`hidden=True`。「プロ」から行が消えると写真・X が外れ、/live などでは未登録の名前になる。過去の記録の名前は残る）:
    `houou_pages`・`ouka_pages`・`jwrc_pages` の順位変動（部品は `lib/houou_race.py`）、`title_pages`、`live_pages`・`saikyo_pages`（`lib/name_book.py`）、`wayhome_episodes`・`video_wayhome`
  - 週次の all（`fetch-youtube.yml` が月曜に呼ぶ）で全部作り直されるので、急ぐときだけ `regenerate-page.yml` を対象名で手動実行する
- **作業の途中で平野さんがシートを直すことがある。** 最強戦の作業（CHAT-0918-SX）では、SX-08 の「連盟プロ以外」の見出しの改名
  （「備考」→「所属補足」）、SX-09 の「放送対局」の動画の移動があった。見出しの改名は、`lib/live.py` の `OTHER_HEADERS` と
  `generate_title_pages.py` の `EXPECTED_HEADERS` の照合で /live・/title・最強戦（作業ブランチの実装）の生成が止まり、壊れたページを書き出す前に拾えた
  （SX-08 で判明、/live・/title は SX-09、最強戦は SX-10 で見出しを合わせた）。
  平野さんはシートを直したらチャットに伝える運用にした（2026-09-19）

#### 平野さんがシートを用意した・直した・移した・消したと言ったときのチャット側の指示

`docs/notes/chat-side-operations.md`「書く前に実物で確かめる」から移した（2026-10-13）。

- 平野さんがシート（タブ）を用意した・直したと言ったとき: 実装の指示の前に、生成と同じ経路で読ませ、見出し・件数・既存の公開物との差を報告させる（差は止まる条件にせず、どちらを正とするかを平野さんに聞いてから書く）。生成で止まるかどうかだけなら、先に `regenerate-page.yml` を作業ブランチの ref・入力 `check` で手動実行させる（`regenerate.py --check`。ファイルを書かず止まる理由と警告を全部出す。Code の環境には鍵が無く直接は回せない、github-actions.md「regenerate-page.yml」）。
  消す・直すを頼むときは済んだ後の状態（ブックごとのタブの数など）を書き、平野さんに数を返してもらってから次の指示を作る（申告だけで作ると、残りがあって止まる）
- タブ・列を変えた、シート・スプレッドシートを移した・消した・廃止すると言われたら、答える前に、それを読む処理（検査を含む）を `git grep`（スプレッドシートの定数名・シート名）で洗わせ、移したならコピーか移動か（旧い側に残っているか）も確かめさせる。読む処理が残っているうちは消すのを待ってもらう（読む処理が残っていると本番の再生成で失敗する。2026-10-15 に旧 Mつくの生成が失敗した。#337 の一覧ができたら `git grep` をそれに置き換える）。廃止の後は、旧ブックを sheets-reader で読めない（404・403）ことを `check-sheets-reader.yml` の手動実行（旧 ID を一時的に対象に足す）で確かめさせ、読めたら止めてゴミ箱からの完全な削除を頼む（ゴミ箱にある間は共有を受けた sheets-reader から読める）

### 新しいページを作るとき（/live の実例、CHAT-0916-LV-33）

- **作る段の確かめ・未公開で本番に入れる手順・公開の手順は `docs/new-page-checklist.md`（#243）。** 公開は作る issue と別の issue で行う
- **件数・容量・配信ファイル数を先に見積もる。** /live は、1回戦1ページなら約3,300ページという見積もり（CHAT-0916-LV-03）から、
  個別ページの単位を「同一ステージの同一卓」に変えた（LV-04、約960ページ）。Workers の静的アセットの上限（Workers Paid で 100,000 ファイル。2026-10-21 までの Free は 20,000）、
  `_redirects` の上限（静的 2,000行）、埋め込むページの大きさも同時に見る
- **検査で外れる行の一覧を平野さんに返す流れを、最初から組む。** データを構造化すると、表のページでは表に出なかった誤りが出る。
  /live では動画IDの重複、卓の取り違え、対局者の欠落（他団体の選手を抜いていた時期がある）、概要欄の誤記が多数見つかった。
  外れた行は公開せずに警告し（ジョブのサマリにも出す）、行・理由・今の値・直し方の案を表にして返す（例: https://github.com/retroeater/mj/blob/4be965e22e7e64c4ba0db6400a943ffcd17a99f2/docs/logs/CHAT-0916-LV-26.md 「2.」）

### サイトマップ

`sitemap.xml`（インデックス）が`sitemap-pages.xml`（53件、2026-12-01。pro/ の公開〈2026-12-05〉で `jpml_pros.html` を外した。旧sitemap.xml。ルート直下のページと、専用のサイトマップを持たない houou/・ouka/・jwrc/・wrcr/・log/ のページ。`404.html`〈noindex〉は意図的に除外）と`sitemap-wayhome.xml`（wayhome/39ページ、`generate_wayhome_episodes.py`が生成）と`sitemap-saikyo.xml`（saikyo/配下、`generate_saikyo_pages.py`が生成、#319）と`sitemap-title.xml`（title/配下、`generate_title_pages.py`が生成、#413）と`sitemap-mtsuku.xml`（mtsuku/配下、`generate_mtsuku_episodes.py`が生成、#570）と`sitemap-exam.xml`（exam/配下、`generate_exam_episodes.py`が生成、#613）と`sitemap-live.xml`（live/配下、`generate_live_pages.py`が生成、#362）と`sitemap-pro.xml`（pro/配下、`generate_pro_pages.py`が生成、#641）を束ねる方式（#162）。`robots.txt`のSitemap行は`sitemap.xml`のまま変更していない。lastmodは生成・非生成を区別せずgitの最終コミット日（JST）で、`scripts/update_sitemap_lastmod.py --from-git`が導出する。HTMLを含むpushでは`regenerate-sitemap.yml`、再生成では`regenerate-page.yml`が呼ぶ（#265）。手で書き換えない（`docs/notes/sitemap-lastmod.md`）

### ページ側のJS（table.js / video_wayhome.js）

- 生成後の絞り込み・並び替え・ページ送りはページ側の軽量JSに委譲する。型A'のページ（rh_results・rh_results_detail）は共通の`table.js`（件数の読み上げだけ。帯の高さの実測は帯を sticky に替えた 2026-12-13 に消した。絞り込み欄・ページ送り・`data-*` の設定・画像の代替・`getSearchParam`、`TableConfig` のページ固有の検索欄UI・追加のJSの経路は使うページが無くなり 2026-12-06 に消した）を使う。`video_wayhome.html`は`.mj-table`を持たないため`table.js`は読み込まず、専用の`video_wayhome.js`が絞り込み・画像フォールバック等を担う（#102第2段。共有ボタンは #530 で外した）
- 鳳凰戦・女流桜花・WRC の旧ページの JS（型C の `leagues.js`、Google Charts 依存の `houou_results.js`・`ouka_results.js`・`wrc_results.js`・`league_ranking.js`、順位変動の `houou_race.js`）は #582 で消した（2026-10-19）。新しいページの JS は `assets/league.js`・`assets/league_race.js`

#### 候補の部品(assets/suggest.js)

検索欄の候補（WAI-ARIA の combobox〈リストの自動補完〉）の共通部品（#752、2026-12-12 の決定、docs/decisions/site-review.md）。
使うページは suggest.js をページの JS より先に読み、`mjSuggest.bind({ input, list, clear, match, key, draw, onChoose, … })` で欄と一覧（ul）をつなぐ（差すものの一覧は suggest.js の bind の注釈）。

- ページが決めるもの: 照合（`match`。`mjSearch` や saikyo の `playerKey` はページ側のまま）・行の中身（`draw`。CSS は `.mj-houou-suggest*` のまま）・選んだときの動き・空欄のときの行（`idle`。最近見た選手）と「✕」・開いておくか（`pinned`）・選ぶだけの欄か（`pickOnly`。候補が1件なら Enter で選び、送信はしない）・「戻る」で欄へ戻す値（`restore`）か、戻ったときは閉じるだけにするか（`closeOnBack`）・一覧を本文の上に重ねて出すか（`float`。下を押し下げない。高さは画面の下端までで、はみ出す分は一覧の中で送る。開いておく空欄の行は流れの中のまま、打って重ねる間はその高さを空けておく。一緒に重ねる見出しは `head`。#779。指定は `createSearch()`・pro/compare/〈`head` も〉・saikyo/vs/・live/）
- 部品が決めるもの: ↑↓（選んでいないときの ↑ は一番下、端で回る）・Enter・Esc（候補が開いていれば1回目は候補だけ閉じ、閉じていれば `onEscape`）・Delete（空欄の行を消す）・変換中のキー（`isComposing` か keyCode 229）は何もしない・欄と一覧の外へフォーカスが移れば閉じる（Tab も）・欄にフォーカスがあるときだけ候補を描く・一覧を押している間は描き直しを持ち越し、同じキーの行は li を使い回す・aria（role・aria-expanded・aria-controls・aria-activedescendant・行の id `mj_suggest_<部品の番号>_<行>`）・消すボタン（mousedown で欄のフォーカスを外さない）・「戻る」（bfcache の pageshow で、少し後〈WebKit が欄を空にした後〉に `restore` の値を欄へ戻す。CHAT-1212-SRV-42）
- 使っているページ: `assets/league.js` の `createSearch()`（pro/ のトップ・houou/ouka/jwrc/wrcr の個人成績・houou/forecast/）と saikyo/players/（`assets/saikyo.js`）・pro/compare/（`assets/pro.js` の `initCompare()`。側ごとに一覧を1つ、`onShow` で見出しと0件の文、`scrollActive`）・ナビの AI 検索（`assets/top_ask.js`。suggest.js を要るときに読む）・live/ のトップの検索欄（`assets/live.js` の `bindSuggest()`。索引を読み終えたら `refresh()` で ↑↓ の選択を保って描き直し、`closeOnBack`）・title/ の入口の最近見た選手（`assets/title.js`。`pinned`）・saikyo/vs/（`assets/saikyo.js` の対戦成績。左右の欄ごとに一覧を1つ、選ぶと `?name=` へ移る。「戻る」で「変更」の途中なら `restore` で元の選手のカードに戻す。#752 段4）。pro/ のトップは、表の絞り込みに当たる選手だけを候補に出す（`createSearch` の `allow`。判定は `assets/pro.js` が root〈`[data-pro="top"]`〉に置く `mjSuggestAllow(slug)`）。suggest.js を読まない古い HTML（キャッシュ）では、league.js・saikyo.js・pro.js（比較ページ）・live.js・title.js は例外を出さずに候補なしで動く（欄に名前を入れるだけ。比較ページは `?a=&b=` の比較だけ。live/ は全文検索だけ、title/ は最近見た選手と大会の行を出さない。saikyo/vs は `?name=` の対戦成績と初期画面の行だけ）。log/ と calendar/ は移さず、消すボタンの手当（mousedown で欄のフォーカスを外さない）だけ足した（2026-12-12 の判断5・9、#752 段4）
- 種類・名前・右端の数の1行（`mjSuggest.kindRow(node, 種類, 名前, 数)`。`.mj-log-suggest-kind`・`.mj-houou-suggest-name`・`.mj-log-suggest-count`）: live/ の候補の行（option）と title/ の入口の大会の行（リンク。`li.mj-houou-suggest-item.is-link > a.mj-houou-suggest-link`）が使う（2026-12-13 の決定、CHAT-1213-TSF-08・SUG-06）
- 検査は `scripts/tests/js/suggest.test.js`。候補（`role="option"`・`aria-activedescendant`）を suggest.js の外へ写さないことは `scripts/tests/test_suggest_component.py`（段4で全ページが移ったので許可リストは無い）

#### 写真の 2x(assets/photo.js)

X の `_80x80` の写真に「`_80x80` 1x, `_200x200` 2x」の srcset を付ける `mjPhoto.srcset2x(src)` と、2x だけ読めないときに srcset を外して src を読み直す `mjPhoto.retryWithoutSrcset(img)`（外したら真。呼ぶ側は偽なら頭の1字の丸などへ進む）。規則の元は生成の側の `scripts/lib/x_images.py` の `srcset_2x()`（値が同じことは `scripts/tests/test_x_images.py`）。
`assets/league.js`・`pro.js`・`calendar.js`・`top.js` が使い、それらを読むページ（houou 系・pro/・saikyo/ranking/・calendar/・トップ）は photo.js を先に読む（CHAT-1214-SUG-10 で4つの写しをまとめた）。photo.js を読まない古い HTML では srcset を付けず外さない（例外は出さない）。
`assets/saikyo.js` は大きさが違い（1x が `_200x200`、src が `_400x400`）、外した後に代わりの画像へ替えるので使わない（docs/notes/saikyo-page-design.md「写真の解像度」）。規則を JS に写さないこと・読む順は `scripts/tests/test_x_images.py`

### regenerate-page.yml

`docs/notes/github-actions.md`「regenerate-page.yml」へ移した（#492）。

### ワークフローの一覧

`docs/notes/github-actions.md`「ワークフローの一覧」へ移した（#492）。

### ワークフローを手動実行するとき

`docs/notes/github-actions.md`「ワークフローを手動実行するとき」へ移した（#492）。

### style.css の共通クラス

**ページが読むのは `style.min.css`（`style.css` からコメントと空白を落としたもの、#734）。`style.css` を直したら `python3 scripts/build_style_min.py` を回し、`style.min.css` も一緒にコミットする**（食い違いは `scripts/tests/test_style_min.py` が落とす）。書き直さずに `cloudflare` へマージすると、`scripts/tests` を回す定期実行（fetch-gsc・sync-dojo-calendar・update-live-channel）が落ち、本番は古い `style.min.css` を配る。取り込み・マージで `style.min.css` が衝突したときは docs/notes/branch-operations.md「生成物を含む作業ブランチを取り込む・マージするとき」。

型A（表とフィルターのみ）の他ページへ展開するための共通クラスを `style.css` に用意している: `.mj-table`（表の見た目）、`.mj-table-auto`（画像列を持たない型A'向け、列幅は自動計算）。`.mj-pager`（ページ送りUI）は 2026-12-06 に使うページが無くなり消した。`.mj-plain`（リンクの下線を消す）は使うページが無くなり消した（#673）。`.mj-left`（列ごとの左寄せ）は 2026-12-13 に使うページが無く消した（CHAT-1213-SRV-52）。2列の `.mj-table-2col`（画像列固定幅＋残り列の折り返し）は 2026-12-06（`saikyo_mens` の廃止、#442）、3列の `.mj-table-3col` は 2026-12-05 に、使うページが無くなり消した。列幅・列固定・行高（`contain-intrinsic-size`）などページ固有の構造はIDセレクタ側に残す

### navbar.js と検索欄

- **navbar.jsの18本のページhref（項目の `NAV_ITEMS` の17本とロゴの `NAV_LOGO`）はルート相対パス（先頭`/`）にしてある（#162）。** すべて実ページ（2026-12-09 に `resource_calendar` の転送を `/calendar/` に替えた、#728）。 `wayhome/`配下などサブディレクトリのページからも同じnavbar.jsがそのまま使えるようにするため
- **`<body>` の `data-search="off"`（#163。navbar.js の古い虫眼鏡アイコンを出し分けていた）は、2026-12-11 に `lib/page.py`・手書きの `404.html` から外し、全ページから消した（古いナビの片付け、#734）。** 検索欄（`#searchBoxes`）を持つページも無い。新しいページにも付けない（`scripts/tests/test_page_body.py` が全ページで確かめる）
- **検索データの先読み（#798 の案9）**: title/（`title/search.json`）・calendar/（`pro/search.json`）・quiz/ と日ごとのページ（`quiz/json/players.json`。答え終えていないときだけ）・houou/forecast/（`players.json`）は、読み込みが済んだ後の手の空いた時間に検索のデータを1回だけ読む（`assets/search_match.js` の `mjSearch.prefetch()`。`requestIdleCallback` の無い iPhone の Safari では1秒後。`saveData` なら読まない）。先読みの途中で欄に触れても二重に読まず、失敗したら何も出さずに欄に触れたとき読み直す（calendar/ は、先読みの途中で欄に触れた後に失敗したときだけ、読めない文を出して開き直すまで読み直さない。houou/forecast/ を `?name=` で開いたときは、同じファイルを開いたときに読むので先読みしない）。入れないページ: live/・log/（データが重い）、共通ナビの AI 検索（全ページで読むことになる）、各大会の個人成績（選手を選んでいない画面）と pro/（開いたときに読んでいる）

### メンテナンス用スクリプトの詳細

`scripts/`は公開対象外（`.assetsignore` でCloudflareへの配信から除外）。多くは GitHub Actions から定期実行され、結果をissueに書き出す。
依存は、特記の無いものは標準ライブラリのみ（実行例: `python3 scripts/check_image_links.py --json result.json`）。
外部からの読み取り（`lib/sheets.py` のスプレッドシート〈Sheets API〉、`lib/dojo_guest.py` の連盟サイト、YouTube Data API の取得）は、タイムアウト・接続の失敗を `lib/net_retry.py` で2回まで繰り返す（5秒・15秒おき、HTTP の応答は繰り返さない。YouTube Data API の3本だけは 500・502・503・504 も同じ回数だけ繰り返す、#699。`lib/sheets.py` は 429・5xx を別に待って繰り返す）。
Google の API（`lib/sheets.py`・`lib/gcal.py`・`lib/sheets_write.py`・`sync_birthday_calendar.py`）には接続10秒・読み取り60秒のタイムアウトを渡し、読み取り（GET）だけ同じく繰り返す。書き込みは、届いたかが分からず重複しうるため繰り返さない（#472）。

- `check_image_links.py` — pro/ の在籍者の画像URL全件（#641）にHEADリクエストを送りリンク切れを検知（毎朝 `run-daily.yml` から〈04:00 JST 起動、`update-sns-book` の後。2026-11-05〜11-10 は毎週月曜の `run-weekly.yml` から〉）
- `collect_saikyo_images.py` — 最強戦の選手写真（SNS ブックの実効の値、#514）で取得できなくなった画像URLを見つけ、SNS ブックでの状態（【3】の X状態・【4】の有無）と一緒にCSV・検知の issue に出す（#333、手動実行＋`check-image-links.yml`から毎朝`--json`実行）。X API は呼ばない（取り直しは `update_sns_book.py`）。`--resolve-test <X ID>`で X API を1件だけ呼んで診断を出す。使い方は`docs/notes/saikyo-page-design.md`「選手写真の更新」
- `update_sns_book.py` — SNS ブック（選手の X・note・YouTube の ID と画像の URL、#514）の【1】元データ・【2】ID・【3】画像取得を書く（`--check`・`--init`・毎日の更新・`--dry-run`。`update-sns-book.yml`から毎日）。X の画像を X API で取り直すのはここだけ。ページの生成は SNS の値を `lib/sns.py` から読む（2026-10-11 から）。仕組みは`docs/notes/sns-book.md`
- `cleanup_logs.py` — `docs/logs/`の作業ログのうち、7日を過ぎて片付けてよいもの（完了で「判断が必要なこと」「エラー」が「なし」・取り下げ・続き先が完了／取り下げ／削除済み・論点の無い旧形式）を削除し、条件外のものを種類別（判断待ち・中断／書き方の違反／読めない）に一覧にする（`cleanup-logs.yml`から週1で実行、`--dry-run`で一覧のみ、`--new-rule-date`で規則を入れた日を試せる）。条件は`docs/notes/branch-operations.md`「作業ログの寿命」
- `delete_merged_branches.py` — マージ済み（`origin/cloudflare` の祖先）で先頭が24時間より前の `work/*` を削除し、ブランチ名と先頭の SHA を出力する（`cleanup-branches.yml`から毎週月曜〈run-weekly、2026-12 までは毎日〉、`--dry-run`で一覧のみ。完全な履歴のクローンが要る）
- `check_meibo.py` — 連盟員名簿データ（`lib/meibo.py`）と「プロ」シートの在籍者を登録名で突き合わせ、名簿のみ・プロのみを一覧にする（#370、`check-meibo.yml`から毎週月曜〈run-weekly、2026-12 までは毎朝 run-daily〉、生成は止めない）。テストは CLAUDE.md「判断・作業の原則」
- `check_ampai.py` — 最新の期（集計元「鳳凰」「桜花」）の行が Ampai のブック（`lib/ampai.py`）に無いかを調べる（#548、`check-meibo.yml` から毎週月曜（run-weekly、2026-12 までは毎朝 run-daily）。無ければ issue「Ampai の URL が無い期」に書く。生成は止めない）
- `regenerate.py` — ページ再生成の共通入口。`scripts/generate_<ページ名>.py`が存在するページを「生成対象」とみなす。`--list`で対象ページ一覧、`all`で全ページ再生成、ページ名指定で単体再生成、`--changed`で変更ファイルから対象判定（`regenerate-page.yml`が使用。借りている生成スクリプトの変更でも選び、`SHARED_GENERATORS` の元の元まで最後までたどる、#722）。ほかのページの生成物を読むページ（pro/・良栄・番組の各話と帰り道・Mつく・女流勉強会・プロテストの一覧・AI 検索のデータ〈最強戦の分を除く〉・サイトのトップ）は `RUN_LAST` で後に作る（pro/ と生成物を読み合う輪の組は今の並びのまま。`scripts/tests/test_regenerate.py`）
- `regenerate.py --check <ページ名…|all>` — シートを直した直後、再生成（push・手動実行）の前に、各ページが生成で止まるかだけを確かめる（#551）。対象の選び方は `all` と同じ。`--check` を持たないページは**普通に生成してから作業ツリーをそのページの前に戻す**（#533 の `TreeSnapshot`。未コミットの変更も元に戻る。`.gitignore` のファイルは対象外）。生成と同じ経路なので、live_pages の img.youtube.com・帰り道の pbs.twimg.com への HEAD も回る（割り当ての要る API は呼ばない）。`scripts/lib/check.py` を使う生成スクリプトは `--check` を持つとみなし、生成の代わりに `--check` で呼ぶ（書かない。書いたら止まる理由にして戻す）。**2026-10-12 から、`regenerate.py --list` の全ページが書かない `--check` を持つ**（#551）。生成して戻す形は、`--check` を持たない生成スクリプトを足したときの受け皿として残る。どのページも、生成では最初の理由で止まる検査に `stop` を渡せる形（生成では `lib/check.py` の `fail()`・`guard()` が今までどおり止める）にして、`--check` では全部出す。生成では書き出しの後にある検査（title_pages の決勝メンバー行数の照合、houou_race の既定の表示、houou/race/ の枠と説明文、live_pages の `_redirects` の上限）も書く前に回す。ページごとの要点: 帰り道の2本は `lib/wayhome.py` の `check_inputs()` を共有し、写真の HEAD も回す。title_pages は title の検査を通る（同じ関数を通っていた jpml_test・jpml_pros は退役、#613・#645）。live_pages はヒーローの画像の HEAD を回すが `data/live_thumbs.json` は書かない。ask_data は /live で公開しなかった行を警告に出す（生成でも出る）。`lib/page.py` の `generate()` を使うページは `check_rows()`（1行ずつ組み立てて、列の数の違う行などを全部出す。0件は警告）。ouka_leagues は期が0件、resource_efficiency は値が数でない行を止まる理由にする。saikyo_pages は `main()` を書かずに回し（年度・対局・卓・トップの各ページとサイトマップの XML の検査を1つずつ）、生成が print する「警告: 」の行を `lib/check.py` の `warnings_from_print()` で集める。対局が0件なら止まる理由。最後に、ページごとの結果と、止まる理由（生成は失敗したときの出力の最後の行、`--check` は「検査: 止まります」の後の「- 」の行）と警告（出力の`警告: `・`::warning::`で始まる行。続く字下げの行は詳細として数える）を分けて出す。止まる理由があれば終了コード 1、警告だけなら 0。`check_asset_limits` とコミット対象の一覧は出さず、ワークフローからは呼ばない。全ページで約3分（2026-10-12）
- `generate_resource_dictionary.py --check` — 「辞書」タブと「プロ」タブを生成と同じ経路で読み、生成と同じ検査（見出し・知らないカテゴリ・品詞・不正な文字・読みと語の組の重複）を止めずに行い、止まる理由をすべてとカテゴリごとの語数を出す。ファイルは書かない（止まる理由があれば終了コード1。出力の形は `scripts/lib/check.py`）。シートを直した後、指示を書く前に回す
- `check_asset_limits.py` — 配信ファイル数・最大のファイル・`_redirects`（静的・動的）・`_headers`のルール数を Cloudflare の上限（Workers Paid。ファイル数 100,000）との比で表にし、80% 以上で警告、100% 超でエラー終了する（#387）。`regenerate.py`の最後と`check-assets.yml`から呼ばれ、Actions ではジョブのサマリにも出す。あわせて、公開される HTML の大きさ（`gzip -9`）が目安（ふつうのページ 30,000 バイト、一覧の全行を HTML に置く4ページは個別の値。`PAGE_TARGET`・`PAGE_TARGETS`）を超えたら警告を出す（失敗にはしない、#798 の案4）。警告は実行のページとジョブのサマリに出るだけで、朝の報告には届かない
- `<title>`・meta description・OGP の正は、生成ページは各生成スクリプトの `META`（`PageMeta`）、手書きのページは HTML そのもの（直すときは HTML を直接直す）。一括で書き換える `apply_page_meta.py`（#5）は 2026-10-18 に消した（#517）
- `build_ogp_image.py` — OGP画像を生成（#78、手動実行）。Pillowが必要。全ページ共通の1枚は `img/ogp/site/index-white.png`（白地・黒字の「ryoei.pro」、#581。作り方は `--text ryoei.pro --color '#212529' --bg '#ffffff' --max-size 180 --tracking -0.03`。色は旧 `img/ogp.png` と同じ）で、`lib/page.py` の `PageMeta` の既定・手書きのページの `og:image` に入っている（`generate_jpml_pros.py` のテンプレートは 2026-10-19 から区分の画像 `img/ogp/pro/index-white.png`）。引数なしで書き出す旧 `img/ogp.png`（背景#ffffff）は promo_video の締めの画面が使う（books/ は 2026-12-09 に廃止）。生成したPNGもコミットする（生成環境のフォント差で再生成のたびに差分が出るのを避けるため）。`--check`でコミット済みのPNGと一致するか確認できる。`--text` と `--out` で任意の文字列・出力先の1枚も作れる（#343）。和文は `~/.local/share/fonts/NotoSansJP-Bold.otf`（`OGP_FONT`で差し替え可、無ければ失敗）を使い、横幅1040pxに収まるまで文字を小さくする。段を重ねるときは `--text` を繰り返し、`--scale`（1段目に対する比）・`--color`・`--max-size`・`--tracking`・`--line-gap` で調整する。背景は `--bg`（既定#ffffff）。`--footer <文字>` は最後に固定の大きさ（`FOOTER_SIZE` 48px・間隔 `FOOTER_GAP` 40px）の段を足す（区分の画像の「ryoei.pro」、#581）。文字ベースの画像の種類は `docs/notes/ogp.md` の規則で決まり（#581）、年度・大会が増えても作らない。**引数なしの `--check` は、コミット時と環境のフォントが違うと、スクリプトを変える前から一致しない**（2026-09-16 の Codespace では FONT_CANDIDATES のうち DejaVuSans が使われ、変更前のスクリプトでも一致しなかった）。スクリプトを変えたときの回帰確認は、変更前後のスクリプトの `render()` の出力同士を比べる（CHAT-0916-SY-07/08）

- `build_station_list.py` — 「ログ」の駅の一覧 `data/stations_n02.json` を国土数値情報（鉄道 N02・行政区域 N03）から作る（手動、年1〜数回。#367・#639、docs/notes/log-stations.md）
- `build_wayhome_ogp.py` — 「帰り道」一覧ページのOGP画像`img/ogp/wayhome/index-<最新話の公開日 YYYYMMDD>.jpg`（1200×630、JPEG品質88）を書き出す（#339。週次の再生成〈`regenerate-page.yml`〉が作り直す、#340）。必要なのはPillowだけ（文字を描かないためフォントは要らない）。最新4本のサムネイルを2×2に並べ、切り抜かずに収める（全体が16:9なので高さが先に埋まり、左右の余りは`--mj-v-bg`=#121212のまま。サムネイル同士の区切りは8px）。実行のたびに作り直すが、最新4本が同じなら同じ名前・同じJPEGになり差分は出ない。ほかの`index*.jpg`は削除する。最新話と同じ公開日の回が2本以上なら名前に連番を付け（`index-<日付>-N.jpg`）、同じ名前で中身が変わる場合は上書きせず今のファイルを残す。生成したJPEGもコミットする。個別ページの og:image はYouTubeのサムネイルのまま。**ページ別のOGP画像は `img/ogp/<区分>/` 以下に置く。共通の画像（`PageMeta` の既定）は動かさない。** 新しい回を足したときの手順は`docs/notes/video-wayhome.md`「新しい回を追加する手順」
- `check_wayhome.py` — 「帰り道」の取り込みの知らせ（新しい回・YouTube の情報が無い回・見られなくなった回）を組み立てる（#194、毎朝の運行〈`--scope daily`、新しい回〉と週次の再生成〈`--scope weekly`、残りの2種類〉が呼び、常設 issue「帰り道の新しい回」にコメントする。前回の状態の注記は両方で共有）。判定は `lib/wayhome_intake.py`。手順は`docs/notes/video-wayhome.md`「新しい回を追加する手順」

### #7 の期待値

2026-09-11、Lighthouse実測を受けて修正した。

- **「移行済みだから速い」は成り立たない。データ件数（DOM要素数）に依存する。** 件数の少ないページは改善し、多いページ（旧 `jpml_pros` 等）は移行しても解決しない
- 件数の多いページの根本解決は表示件数を絞ること（#24の五十音タブ、新サイトで対応）
- #7 の目的は外部ドメイン依存の解消（#9 の前提）とインラインハンドラの排除でもあるため、件数に関わらず続ける
- DOM規模の最大の懸念は `houou_results`（15,416行。自前の `row.hidden` 方式に置き換えると全行がDOMに乗る）〔2026-10-19: houou/players/ の選手ごとのJSONへ移し、旧ページは #582 で消した〕
- 実測値・行数調査は `docs/lighthouse-baseline.md`、経緯の全文は `docs/notes/handover-archive-2026.md`

### 型Aの表の方針

型A（`.mj-table`）に列ヘッダのソートを持つページは無い（旧 `jpml_pros.html` だけが持っていた。必要と判断したときだけ追加。pro/ のトップは独自の `.mj-pro-sort`）。2列の `.mj-table-2col`（2026-12-06、`saikyo_mens` の廃止〈#442〉）と3列の `.mj-table-3col`（2026-12-05）は使うページが無くなり消した。経緯は `docs/notes/handover-archive-2026.md`

