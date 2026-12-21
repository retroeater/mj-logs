# CHAT-1221-SRV-80

- 着手日時: 2026-12-21
- 対象issue: #775
- ブランチ: work/1221-srv-mark2（origin/cloudflare から作った）
- 着手時HEAD: b6b86a3bad（origin/cloudflare）

## 指示

【Claude作成】Claude Code 向け指示：iPhone の Safari で pro/ の一覧の2行に出る黄色い字の正体を突き止めて直す（#775、SRV-79 の続き）
Chat-Ref: CHAT-1221-SRV-80
マージ: 判断待ちで止まる
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1221-srv-mark2 を使う（SRV-79 の work/1221-srv-mark はログだけでマージ済みのため、名前を分ける）。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1221-SRV-79 は、Chromium では再現せず判断待ちで止まった。平野さんの iPhone の画面の録画で、出ているものの形が分かったので、その正体を突き止めて直し、プレビューで止まる。
決定（2026-12-21、平野さん）

* （報告）2026-12-21 21:45 JST、iPhone の Safari（暗い配色）で https://ryoei.pro/pro/?month=12 を送ると、「菊田政俊」と「安藤りな」の2行に同じものが出る。平野さんによると、菊田政俊さんの誕生日は今日ではない（2週間以上前）
* ケーキは「今日（日本時間）が誕生日の選手」にだけ付ける（docs/decisions/pros.md の #775 の節の決定のまま。変えない）

前提（チャット側。平野さんの決定ではない）

* チャット側が録画を拡大して見たこと:
   * 出ているのはケーキの線画ではなく、黄色い文字。英小文字の「a」に見える1字（その前に字が続いていて、写真に隠れている可能性がある）
   * 名前の字と同じ高さ（同じ基線）で、写真の右の縁と名前の間にあり、左側は写真の下に隠れている
   * 色はケーキの暗い配色の線の色 `#f2c230` に近い黄色（要確認）
   * 同じ画面のほかの行（青木いちな・赤木クロ・安東郁敬・池田来斗・石川愛など）には出ていない
   * 13:42 のスクリーンショット（安藤りなの行）と 21:45 の録画で同じ形
* SRV-79 の Chromium の撮影では、印は今日が誕生日の7人にだけ付き、隠れたものは 0。したがってこの文字は、Chromium では見えない（描かれない・切られる・別の字になる）ものの可能性が高い（要確認）
* 疑い（どれも要確認）: 読み上げ用の隠した字（`.visually-hidden` など。たとえば SRV-77 で足した読み上げの文や、名前の `data-name`）が Safari では切られずに出ている。ケーキの SVG が読めずに代わりの字が出ている。2行だけが持つ字（旧名・別名・slug の字など）が写真の下に入っている。この作りは #775 より前からあった可能性もある
* 2人の行の誕生日は、ログに名前と並べて書かない（数で書く）

手順

1. #775 に着手のコメントを書く（本文・状態・ラベルは変えない）。CHAT-1221-SRV-79 のログの `## 報告` の状態の末尾に `/ 続き: CHAT-1221-SRV-80` を足す。`git branch -r --no-merged origin/cloudflare` で、変えるファイルの同じ関数・行・規則を変えている未マージの work/ が無いかを確かめる
2. 本番の `/pro/?month=12` の HTML と、JS が組んだ後の DOM で、2人の行の名前のセル（写真と名前の間）に何があるかを、ほかの行と比べて書く。字・要素・クラス・計算済みスタイル（色・`position`・`clip`・`overflow`・`font`）を表にする。黄色い字の出どころ（生成のコード・JS・CSS の関数と行）と、#775 の前（SRV-65 の前の cloudflare）からあったかを書く。Chromium で見えない理由と、Safari で見える理由を、仕組みで説明する（WebKit で試せないときは、その旨と根拠を書く）
3. 原因を直す（Safari でも出ない作りにし、読み上げに要るものは残す）。テストを足して流す（足したテストは、直しを外すと落ちることを確かめる）。同じ作りがほかのページ（トップ・houou・title・saikyo・calendar・log）にあれば直し、直したページを書く。直したところを Chromium の 390px の明暗で撮り、印の無いページの撮り比べ（SRV-77 と同じ8ページ）をやり直して、判断待ちで止まる

止まる条件

* #775 が閉じている、他セッションの着手中コメントがある
* 未マージの work/ ブランチが、変えるファイルの同じ関数・行・規則を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
* 手順2で、2人の行にだけある黄色い字の出どころが見つからない（推測で直さず、調べたものを全部書いて止まる）
* 直すには、決定（今日が誕生日の人だけ・写真の右上に重ねる線画）を変える必要がある
* 印の無いページの撮り比べで、既知のノイズ（CHAT-1213-SRV-55 などのログのとおり）のほかの違いが出た
* テストが通らない

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1221-SRV-80.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 同じ Chat-Ref のコミットなし。#775 は open、他セッションの着手中コメントなし（最後は本セッションの SRV-79 の判断待ち）。指示欄の末尾は指示文の最後の行と一致。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は揃っている
- 手順1: #775 に着手のコメント（7912532734）。CHAT-1221-SRV-79 のログの `## 報告` の状態に ` / 続き: CHAT-1221-SRV-80` を足した。未マージの work/（15本）で `assets/marks.css`・`assets/marks.js`・`scripts/tests/js/marks.test.js`・`scripts/tests/test_marks.py` を変えているものは無い（この作業ブランチを除く）

### 手順2: 2人の行の名前のセル

本番の `/pro/?month=12`（1097行中 12月生まれ 106行）を、HTML と Chromium の JS が組んだ後の DOM で見た。2人の行と、ほかの行（2行）の `th` は同じ作りで、字の違いは名前・写真の URL・頭の1字だけ。

| 行 | `th` の中身（JS の後） | 写真と名前の間の字 | 計算済みスタイル（Chromium、暗い配色） |
|---|---|---|---|
| 2人の行 | `a.mj-pro-row-link` > `img.mj-houou-suggest-photo`（40px）＋ `span.mj-pro-row-name` | なし | 字の色 rgb(245,245,247)。`::before` なし、`a::after` は `content: ""`（行全体の押せる範囲） |
| ほかの行（2行） | 同じ | なし | 同じ |
| 今日が誕生日の行（7行） | 写真が `span.mj-mark`（position: relative、inline-flex）に包まれ、`span.mj-mark-cake`（position: absolute、top/right -6px、40%）と読み上げの `span.mj-mark-text`（`.visually-hidden` と同じ形、clip・overflow: hidden）が足される | なし（ケーキは写真の右上） | ケーキの線の色は明 #8a5a00・暗 #f2c230 |

- 2人の写真（pbs.twimg.com の 80x80・200x200）は 200 を返し、黄色い字は写っていない
- 2人の行は、どちらも今日が誕生日の行のすぐ下だった（12月生まれの並びの 3番目と 30番目。すぐ上の 2番目と 29番目が今日が誕生日の行）。平野さんの報告の「ほかの行に出ていない」に、すぐ上の今日が誕生日の行が入っていて、ケーキが本人の行に無いことと合う
- 出どころの見当: 黄色い字は、すぐ上の行のケーキが下へずれたもの。2人の行のものではない

### WebKit での再現

- Playwright の WebKit はこの環境に無い（SRV-79）。Ubuntu の `webkit2gtk-driver`（WebKitGTK 2.52.6 の WebKitWebDriver と MiniBrowser）と Xvfb を apt で入れ（コンテナにだけ。リポジトリの依存は足していない）、WebDriver の REST を python の requests で操作した。iOS の Safari と同じ WebKit の描画エンジン（端末は Linux の GTK）
- 本番の `/pro/?month=12`（幅 390px の窓、明）で、7つのケーキはどれも包み `.mj-mark-cake` が 16×16 なのに、中の `svg` は 16×150（計算済みの height: 150px）だった。`svg` の style に `height: 16px` を直接書くと 16 になる
- 絵の位置: SVG は既定の preserveAspectRatio（xMidYMid meet）で、24 の絵を 16×150 の箱の縦の真ん中に描く。絵の中心は包みの上端から 75px、写真の上端から 69px 下。行の高さは 53px なので、絵は1つ下の行の写真の中心より 4px 上、名前と同じ高さに来て、x は写真の右の縁の 10px 内から 6px 外にかかる
- 左側が隠れる理由: どの `th` も position: relative なので、位置指定の層で木の順に描かれる。下の行の `th`（写真を含む）が後から描かれ、ずれたケーキの左側に重なる
- 撮影（WebKit、明）: 今日が誕生日の行の写真にはケーキが無く、すぐ下の行の写真の右の縁と名前の間に、ケーキの右半分（「a」に見える形）が出る。チャット側が録画から読んだ形・位置と合う。画像は scratchpad にだけ置いた（名前とケーキが並ぶため、リポジトリには入れない）
- Chromium で見えない理由: Chromium は、絶対配置で高さ % の包み（中身の高さ 16px）を、子の `height: 100%` の基準に使って 16px に解く。WebKit はこの組み合わせで子の % の高さを解けずに auto とみなし、置換要素の既定の高さ 150px にする（上の計測の値）
- #775 の前からあったか: 無かった。`.mj-mark-cake svg` の規則は `assets/marks.css` と一緒に 50fb0da0b9（CHAT-1218-SRV-65、2026-12-18）で入った。それより前はケーキが無い
- 疑いのうち、読み上げ用の隠した字（`.mj-mark-text`）は2人の行には無く、今日が誕生日の行でも WebKit で clip され見えない。ケーキの SVG が読めない・2行だけの字（旧名・別名・slug）も無い

### 手順3: 直し

- `assets/marks.css` の `.mj-mark-cake svg` に `position: absolute; inset: 0` を足した（ca18c88fb1）。絶対配置の子の % は包みの大きさで解かれるので、% の高さの連鎖に頼らない。大きさ（40% の 16px）・位置（右上に -6px、候補の 32px は -3px）・線の色は変えていない。読み上げの `.mj-mark-text` は変えていない
- 試した候補（WebKit で、本番の marks.css に CSSOM の insertRule で足した。`<style>` は CSP で効かない）: (a) `position: absolute; inset: 0` と (b) `height: auto` はどちらも 16×16 に収まった。(a) を選んだ（viewBox の縦横比に頼らない）
- 同じ作りのほかのページ: ケーキは `assets/marks.js` が組み、`assets/marks.css` の同じ規則で描く。読み込むのはトップ（お気に入り・最近見た選手）・pro/・houou・title・saikyo・calendar・log の各ページ（marks.js の呼び出し元は navbar.js・top.js・saikyo.js・title.js・league.js・calendar.js）。1か所の直しで全部に効き、ページごとの直しは無い。CSS の `height: 100%` は assets/*.css ではこの1か所だけ
- 検査: `scripts/tests/test_marks.py` の `MarksCssTest` が `.mj-mark-cake svg` の position・inset・width・height を見る。直しを外す（cloudflare の marks.css に戻す）と落ち、戻すと通ることを確かめた
- テスト: `python3 -m unittest discover -s scripts/tests` 3714件 OK（skip 1）、`node --test scripts/tests/js/*.test.js` 363件 pass

### プレビューでの確かめ（ca18c88fb1 の版）

- Workers Builds: mj は success。プレビューの marks.css に直しが入っていることを確かめた
- WebKit（WebKitGTK、390px の窓）: 7つのケーキの SVG がどれも 16×16、包みの上端と同じ位置で、本人の行の中に収まる。すぐ下の2行には何も出ない
- Chromium（390px、DPR 2、明暗）: 7つとも 16×16 で本人の行の中。線の色は明 rgb(138,90,0)、暗 rgb(242,194,48)。今日が誕生日の行の写真の右上にケーキ、すぐ下の行には何も無い（画像は scratchpad にだけ置いた）

### 印の無いページの撮り比べ

- SRV-77 と同じ 8ページ（/、/pro/、/saikyo/2025/、/saikyo/years/、/saikyo/vs/、/houou/ranking/total/、/title/houou/、/calendar/）× 390・1280 × 明暗 の32枚を、本番とプレビューで比べた（marks.json は両方とも空にし、外の画像は止めた）
- 31枚が同じ。残る1枚（saikyo/vs の明 390）は、角の縁の23画素で、色の値の差が最大3だけ。SRV-77 の既知のノイズと同じ場所・同じ大きさ

### レビュー（新しい文脈のサブエージェント、1往復）

| 往復 | 指摘 | 扱い |
|---|---|---|
| 1 | must-fix: なし。大きさ・位置（16px、`.is-tight` の -3px、番組の写真の flex の包み、頭の1字の丸）は仕様上どのエンジンでも変わらない。overflow・縁取り・pointer-events も問題なし。検査は直しを外すと落ちる | 問題なし |
| 1 | should-fix: コメントの「包み」が、ファイルの中で `.mj-mark` を指す語と食い違う | 「ケーキの箱(.mj-mark-cake)」に直した（80122b6a60） |
| 1 | nit: テストの空行が3行。テストのコメントが CSS のコメントの言い換え | 2行にし、テストのコメントは CSS のコメントの参照にした（80122b6a60） |
| 1 | nit: `css_rule` は選択子だけの最初の規則しか見ないので、規則を分けたり `inset` を書き換えたりすると落ちる | 今の形で困らないのでそのまま |

- 2往復目は、直したのがコメントと空行だけなので行っていない

## 報告

- 状態: 判断待ち / 続き: CHAT-1221-SRV-81
- ブランチ: work/1221-srv-mark2
- ログ: https://github.com/retroeater/mj/blob/work/1221-srv-mark2/docs/logs/CHAT-1221-SRV-80.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1221-srv-mark2
- 確認用URL: プレビューあり（URL は最終報告）。確認したページは /pro/?month=12（WebKit と Chromium の 390px）と、印の無い8ページ。この版で見えるはずの印: 今日が誕生日の行の写真の右上にケーキがあり、そのすぐ下の行の写真と名前の間に黄色い形が無い（iPhone の Safari で見る）
- マージ: 未（平野さんの判断待ち）
- issue: #775
- 判断が必要なこと:
  - 黄色い字の正体は、すぐ上の行（今日が誕生日の選手）のケーキだった。Safari（WebKit）は SVG の高さを 150px にし、絵が1つ下の行の名前の横へ下がっていた。2人の行にも、2人のデータにも原因は無い。#775 で入った作りで（50fb0da0b9、2026-12-18）、それより前には無かった
  - 直しは `assets/marks.css` の1つの規則に2行を足しただけ（ca18c88fb1、80122b6a60）。トップ・pro/・houou・title・saikyo・calendar・log の全部のケーキに効く。決定（今日が誕生日の人だけ・写真の右上に重ねる線画）は変えていない
  - cloudflare へマージしてよいか。マージするまで、本番では今日が誕生日の人のケーキが Safari で下の行に出たままになる
- 未確認の項目:
  - iPhone の Safari そのものでは見ていない。WebKitGTK 2.52.6（Linux）で再現と直しを確かめた。平野さんが iPhone の Safari でプレビューの /pro/?month=12 を開き、今日が誕生日の行の写真の右上にケーキがあり、そのすぐ下の行に黄色い形が無いことを見れば済む
  - WebKit の暗い配色は撮っていない（MiniBrowser の配色を切り替えていない）。直しは大きさと位置だけを変え、色の規則は変えていないので、Chromium の暗い配色で代えた
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 35747fdf）: https://github.com/retroeater/mj-logs/tree/main/guide/35747fdf

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/35747fdf/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/35747fdf/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/35747fdf/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/35747fdf/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/35747fdf/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/35747fdf/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/b221798f.md
