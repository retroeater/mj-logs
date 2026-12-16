# CHAT-1216-FCS-37

- 着手日時: 2026-12-16（JST）
- 対象issue: #769
- ブランチ: work/1216-fcs-namehead

## 指示

【Claude作成】Claude Code 向け指示：昇降級予測の表の見出し「名前」を名前の文字列の左端にそろえ、ほかのページの表の「名前」の見出しのそろい方を一覧にする Chat-Ref: CHAT-1216-FCS-37 マージ: 承認済み（チャットで。下の「止まる条件」をすべて満たしたときだけ。2026-12-16 に平野さんが単独の問いで認めた） 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1216-fcs-namehead を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
昇降級予測 houou/forecast/ の順位表の見出し「名前」が列の中央に出ていて、名前の文字列（名前チップの右）とそろっていない（平野さんのスクリーンショット: 第42期 A1、暗い配色）。見出しを名前の文字列の左端にそろえる。あわせて、ほかのページで名前の列に見出しがある表を洗い出し、同じようにそろっているかを一覧にする（ほかのページは直さない）。
決定（2026-12-16、平野さん）

* 昇降級予測の見出し「名前」は、名前の文字列と左揃えにする
* 他のページの表も「名前」の見出しは名前の文字列と左揃えになっているはず。なっていないところがあれば挙げる（直すかは一覧を見てから決める）
* マージ: 下の「止まる条件」をすべて満たせば、プレビューを待たずにマージしてよい（単独の問いで承認）

前提（チャット側。平野さんの決定ではない）

* チャット側が cloudflare の style.css で読んだこと（行番号は読んだ時点のもの）: `.mj-houou-forecast th`（7231 行あたり）に `text-align` の指定が無く、既定の中央揃えになっている。名前のセル `.mj-houou-forecast .mj-fc-name`（7299 行あたり）は `padding-left: 4px`、中の `.mj-fc-who` は `grid-template-columns: 1.75rem minmax(0, 1fr); gap: 8px`。よって名前の文字の左端はセルの左から 4px + 1.75rem + 8px の位置と見込む（要確認）。見出しのセルのクラス（`th.mj-fc-name` か別か）は assets/houou_forecast.js で確かめる（要確認）
* チャット側の案: 見出しの「名前」のセルだけ `text-align: left` にして、左の余白を名前の文字の左端に合わせる（値は実物の計算に合わせて変えてよい）。ほかの列の見出し（順位・累計・確率）の揃えは変えない
* 「名前の文字列と左揃え」の確かめ方: Playwright（本番は CSP があるので `bypassCSP`）で、見出しの「名前」の文字の左端（Range の getBoundingClientRect）と、名前のある行の名前の文字の左端を比べる。名前チップが写真の行と頭文字の行の両方で確かめる
* ほかのページの一覧の対象: 名前（選手名）の列に見出しのある表すべて（例: houou/ の順位変動、ouka/・jwrc/・wrcr/ の同じ形の表、pro/、title/、saikyo/ の個人成績・ランキング、live/、良栄の成績など。どのページに当たるかは生成物とスクリプトで洗い出す〈要確認〉）。見出しの語は「名前」でなくても（「選手」「氏名」など）名前の列の見出しなら含める

手順

1. #769 が Open で他セッションの着手中コメントが無いことを確かめ、着手中のコメントを書く（本文・状態・ラベルは変えない）。`git branch -r --no-merged origin/cloudflare` で、style.css の昇降級予測の節・assets/houou_forecast.js の見出しを作る箇所を変えている未マージの work/ ブランチが無いかを確かめる
2. 昇降級予測の見出し「名前」を名前の文字列の左端にそろえる直しをし、そろっていることを検査するテスト（CSS の規則か、見込みの値の検査）があれば足す（足すなら、直しを外すと落ちることを確かめる）。docs/decisions/houou.md に「2026-12-16（CHAT-1216-FCS-37）」の節を足す（決定と直した内容）。origin/cloudflare を取り込み、テストと check-assets を回し、作業ブランチのプレビュー（docs/notes/cloudflare.md「work/ ブランチのプレビュー」。URL はログ・issue に書かない）で上の確かめ方で測る。止まる条件に当たらなければ cloudflare にマージし、本番でもう一度測る
3. ほかのページの洗い出しと測定: 名前の列に見出しのある表をすべて洗い出し、本番で 360px と 1280px で、見出しの文字の左端と名前の文字の左端の差（px）を測る。表を全件で書く（列: ページ〈URL〉・表・見出しの語・見出しの揃え〈left／center／right〉・360px の差・1280px の差・判定〈そろっている＝差が ±1px 以内／そろっていない〉）。選手の氏名は書かなくてよい。結果を #769 ではなく、同じ論点の open issue があればそこに、無ければ新しい issue に起票して書く（題の例「表の『名前』の見出しを名前の文字列と左揃えにそろえる（全ページの一覧）」。ほかのページは直さない）

止まる条件

* #769 が Open でない、または他のセッションの着手中のコメントがある
* 未マージの work/ ブランチが、style.css の昇降級予測の節の同じ規則か、assets/houou_forecast.js の見出しを作る箇所を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
* 差分が、style.css の昇降級予測の節（と style.min.css の対応する差）、assets/houou_forecast.js の見出しを作る箇所（クラスを足す必要があるときだけ）、足したテスト、docs/decisions/houou.md、このログのほかに及ぶ（マージせずに止まる）
* プレビューで、360px か 1280px のどちらかで見出し「名前」の左端と名前の文字の左端の差が ±1px を超える、または見出しの行の高さ・ほかの列の見出しの位置が直しの前から変わった（マージせずに止まる）
* テストが1つでも通らない、または check-assets が失敗した（マージせずに止まる。報告に check の run を必ず書く）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* マージの後に本番で差が ±1px を超える、または表示が崩れている（cloudflare を戻す変更はせず、直ちに報告する）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（マージの SHA、プレビューと本番の測定値、ほかのページの一覧〈全件〉と起票した issue の番号を書く）
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1216-FCS-37.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。
## 経過

### 着手前の確認

- Chat-Ref の重複: `git log --all --grep CHAT-1216-FCS-37` で該当なし（このログの着手前）
- 0章ゲート: 指示文の最後の行が「不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。」で、この「指示」欄の末尾と一致
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし
- 作業ブランチ: work/1216-fcs-namehead は無かったので origin/cloudflare から作った
- #769: Open。他セッションの着手中は無い。着手中のコメントを書いた（7761455347）
- 未マージの work/ ブランチ: style.css の昇降級予測の節の同じ規則（`.mj-houou-forecast th`・`.mj-fc-name`・`.mj-fc-who`）と assets/houou_forecast.js の見出しを作る箇所を変えるものは無い（止まる条件に当たらない）
  - work/1204-prp-nenpyo・work/1215-prp: style.css を変えるが昇降級予測の節の外
  - work/1215-srv: 昇降級予測の節の `.mj-houou-forecast .mj-fc-live[hidden]`（別の規則）

### 1・2. 直し

- 見出しの出どころ: 「名前」の `<th scope="col">名前</th>` は assets/houou_forecast.js ではなく生成スクリプト scripts/generate_houou_pages.py の雛形（`FORECAST_TEMPLATE`）にあり、クラスが無い（前提の「JS で確かめる」と違う。JS は表の行だけを作る）。クラスを付けるには生成スクリプトと生成物を変えることになり、許された差分の範囲（CSS の節・JS の見出し）の外なので、CSS だけで2列目を選んだ
- 本番（直す前）の測定（Playwright、UA に mj-internal、bypassCSP。差は「見出しの文字の左端 − 名前の文字の左端」）: 第42期 A1・現行の C2・第43期前期 E3 の2組、明・暗の配色

  | 幅 | 表 | 写真の行の差 | 頭文字の行の差 | 見出しの行の高さ |
  |---|---|---|---|---|
  | 360 | 42-0 A1 | 10.83px | （頭文字の行なし） | 28.5px |
  | 360 | C2 | 14.14px | 14.14px | 28.5px |
  | 360 | 43-1 E3 2組 | 14.38px | 14.38px | 28.5px |
  | 1280 | 42-0 A1 | 30.83px | （頭文字の行なし） | 28.5px |
  | 1280 | C2 | 34.14px | 34.14px | 28.5px |
  | 1280 | 43-1 E3 2組 | 34.38px | 34.38px | 28.5px |

  名前の文字の左端はセルの左から 4px + 1.75rem + 8px（= 40px）の見込みどおりで、写真の行と頭文字の行で同じ
- style.css: 名前のセルの規則の後に `.mj-houou-forecast .mj-fc-table th:nth-child(2) { padding-left: calc(4px + 1.75rem + 8px); text-align: left; }` を足し、style.min.css を作り直した
- 手元（`python3 -m http.server` で配信）の測定: 上の 6 通り×明暗のすべてで差 0px、見出しの行の高さ 28.5px（変わらず）、ほかの見出し（順位・累計・昇級／決定戦・降級）の文字の左端は直す前と同じ値
- テスト scripts/tests/test_forecast_name_head.py を足した: 見出しの padding-left が名前のセルの padding-left＋チップの列＋gap の和になっていることと text-align: left、雛形の表の2列目の見出しが「名前」であること。style.css を直す前に戻すと1件落ち、直すと通ることを確かめた
- テスト: Python 3379 件 OK（skipped 1）、JS 267 件 pass
- コミット 44baa1fffa
- docs/decisions/houou.md の末尾に「2026-12-16（CHAT-1216-FCS-37）」の節を足した（fd147ce216）

### 自己レビューと check

- 1回目（新しい文脈のサブエージェント、対象 baa21555bf..44baa1fffa。観点: セレクタがほかの表・行に当たらないか、style.min.css、狭い幅、テストの妥当性、コメント）: 要修正なし、軽微 2 件
  - セレクタを `thead` に絞るとよい（いまは tbody に th が無く当たらないが、予防として）→ 直した（ff04b7264c。セレクタを `.mj-houou-forecast .mj-fc-table thead th:nth-child(2)` にし、テストも合わせた）
  - 画面の幅 280〜約 292px（確率の見出しが「決定戦」の部は約 309px までの見込み。計算による推定）で、名前の列が見出しの幅（約 67px）より縮まなくなり、表が右の余白へ最大 13px はみ出す（横スクロールは出ない。レビュー担当の実測は 280px）。320px 以上には影響なし → 直さない（止まる条件は 360・1280 の測定で、この指示の範囲の外。#769 に移す）
  - 確かめ方（レビュー担当の報告）: 雛形 1377 行・houou/forecast/index.html 65 行・assets/houou_forecast.js の行の組み立て（td だけ）を読んだ。`build_style_min.py` を走らせて差なし。テストは直しを外す・td の値を変えると落ちる。320・360・390・768px で見出しと名前の文字の左端が一致
- 2回目（対象 fd147ce216..ff04b7264c）: 要修正なし。軽微 1 件（thead に絞る変更は今の表示を変えない予防の変更で、効き目はテストだけが確かめる。直す必要なし）。新しいセレクタが当たるのは「名前」1つ（ページの th は5つ）、詳細度 (0,3,2) が `.mj-houou-forecast th` に勝つ、min の作り直しで差なし、規則を消す・thead なしに戻す・8px を変えるとテストが落ちる、手元の 360・1280px で 47 行すべて差 0
- テスト: Python 3379 件 OK（skipped 1）、JS 267 件 pass
- check-assets: 49735425935（fd147ce216）・49736123698（ff04b7264c）とも success。Workers Builds: mj（ff04b7264c）success

### 3. プレビューの測定（ff04b7264c）

- 直す前の本番と同じ 6 通り×明暗: すべて差 0px（写真の行・頭文字の行とも。42-0 A1 は頭文字の行が無い）、見出しの文字の左端は 360px で 88px・1280px で 528px、見出しの行の高さ 28.5px（変わらず）、ほかの見出しの文字の左端は直す前の本番と同じ値（例: 360px の C2 で 順位 19・累計 201.22・昇級 253.39・降級 302.31）。止まる条件に当たらない

### マージと本番の測定

- 再 fetch で origin/cloudflare が進んでいた（3ac70665cb。docs のみ: docs/decisions/pros.md・docs/logs/CHAT-1216-RSC-74.md・docs/notes/research-candidates.md）。`git merge --no-edit origin/cloudflare` で衝突なし（f163773adf）。新しい head で check-assets 49736462979 success
- 再 fetch して `git merge-base --is-ancestor origin/cloudflare HEAD` が真であることを確かめ、`git push origin work/1216-fcs-namehead:cloudflare`（`3ac70665cb..f163773adf`）
- Workers Builds: mj（f163773adf）success。本番の style.min.css に `.mj-houou-forecast .mj-fc-table thead th:nth-child(2){padding-left:calc(4px + 1.75rem + 8px);text-align:left;}` がある
- 本番の測定（直す前と同じ 6 通り×明暗）: すべて差 0px、見出しの文字の左端は 360px で 88px・1280px で 528px、見出しの行の高さ 28.5px、ほかの見出しの位置は直す前と同じ（プレビューと同じ値）

### 4. ほかのページの一覧

- 洗い出し: 生成物の HTML の `<th>` で語が「名前」「選手」「氏名」を含むもの → 「選手」41 ページ（houou 9・jwrc 9・ouka 8・saikyo 6・wrcr 9 の ranking/、雛形は scripts/generate_houou_pages.py 499 行ほか）、「名前」2 ページ（houou/forecast/・pro/）。JS で `<th>` を作るのは assets/pro.js の比較の行見出しだけ（名前の列ではない）。名前を並べる列として rh_results_detail.html の「対局者」を足した。対象外: pro/compare/（列の見出しが2人の名前そのもの）、about/ の行見出し「選手の写真」、名前の列の無い表
- 本番（2026-12-16、マージ前に測定。ほかのページはこの指示で変えていない）で 360px・1280px を測った。差は見出しの文字のノードの左端 − 名前の文字のノードの左端。写真の行と頭文字の行を別に測った
  - ランキング 41 表・pro/: すべて差 0px（写真・頭文字とも。wrcr/ranking/round-plus-streak/ は頭文字の行なし）。pro/ は見出しのボタンの padding-left 46px でそろえている（style.css「見出しの『名前』は画像の上ではなく名前の文字の頭にそろえる」）。初めの粗い測り方（th の Range の最初の矩形）ではボタンの箱の左端を拾って 46px ずれて見えたが、文字のノードで測り直して 0px
  - rh_results_detail.html の「対局者」: 見出し・セルとも中央揃えでチップなし。名前のある 159 行で 360px は −0.16〜+6.5px、1280px は −111.11〜−52px（そろっていない）
- 同じ主題の open の issue を検索（「見出し 左揃え」「名前 見出し」「見出し そろえる 表」）: 当たりなし（#529 は表のリンクの大きさなどの要件で別の主題）→ #774「表の「名前」の見出しを名前の文字列と左揃えにそろえる（全ページの一覧）」を起票（分野: UI/UX・対象: 全ページ）。一覧（44 表）は issue の本文
- #769 に結果をコメントした（7761787825。レビューの軽微〈280〜約 292px で表が右の余白へ最大 13px はみ出す〉を残しとして書いた）

### 一覧（44 表、#774 の本文と同じ）

| ページ | 表 | 見出し | 揃え | 360px の差 | 1280px の差 | 判定 |
|---|---|---|---|---|---|---|
| https://ryoei.pro/houou/forecast/ | 順位表（`.mj-fc-table`） | 名前 | 左（名前の文字の頭。CHAT-1216-FCS-37 で直した） | 写真 0px・頭文字 0px | 写真 0px・頭文字 0px | ○（直す前は 360px で 10.83〜14.38px、1280px で 30.83〜34.38px） |
| https://ryoei.pro/houou/ranking/promotion-streak/ | ランキング（`.mj-houou-rank`） | 選手 | 左（名前の文字の頭） | 写真 0px・頭文字 0px | 写真 0px・頭文字 0px | ○ |
| https://ryoei.pro/houou/ranking/round-high/ | ランキング（`.mj-houou-rank`） | 選手 | 左（名前の文字の頭） | 写真 0px・頭文字 0px | 写真 0px・頭文字 0px | ○ |
| https://ryoei.pro/houou/ranking/round-plus-rate/ | ランキング（`.mj-houou-rank`） | 選手 | 左（名前の文字の頭） | 写真 0px・頭文字 0px | 写真 0px・頭文字 0px | ○ |
| https://ryoei.pro/houou/ranking/round-plus-streak/ | ランキング（`.mj-houou-rank`） | 選手 | 左（名前の文字の頭） | 写真 0px・頭文字 0px | 写真 0px・頭文字 0px | ○ |
| https://ryoei.pro/houou/ranking/term-high/ | ランキング（`.mj-houou-rank`） | 選手 | 左（名前の文字の頭） | 写真 0px・頭文字 0px | 写真 0px・頭文字 0px | ○ |
| https://ryoei.pro/houou/ranking/term-plus-rate/ | ランキング（`.mj-houou-rank`） | 選手 | 左（名前の文字の頭） | 写真 0px・頭文字 0px | 写真 0px・頭文字 0px | ○ |
| https://ryoei.pro/houou/ranking/term-plus-streak/ | ランキング（`.mj-houou-rank`） | 選手 | 左（名前の文字の頭） | 写真 0px・頭文字 0px | 写真 0px・頭文字 0px | ○ |
| https://ryoei.pro/houou/ranking/total-per-term/ | ランキング（`.mj-houou-rank`） | 選手 | 左（名前の文字の頭） | 写真 0px・頭文字 0px | 写真 0px・頭文字 0px | ○ |
| https://ryoei.pro/houou/ranking/total/ | ランキング（`.mj-houou-rank`） | 選手 | 左（名前の文字の頭） | 写真 0px・頭文字 0px | 写真 0px・頭文字 0px | ○ |
| https://ryoei.pro/jwrc/ranking/pass-count/ | ランキング（`.mj-houou-rank`） | 選手 | 左（名前の文字の頭） | 写真 0px・頭文字 0px | 写真 0px・頭文字 0px | ○ |
| https://ryoei.pro/jwrc/ranking/pass-rate/ | ランキング（`.mj-houou-rank`） | 選手 | 左（名前の文字の頭） | 写真 0px・頭文字 0px | 写真 0px・頭文字 0px | ○ |
| https://ryoei.pro/jwrc/ranking/pass-streak/ | ランキング（`.mj-houou-rank`） | 選手 | 左（名前の文字の頭） | 写真 0px・頭文字 0px | 写真 0px・頭文字 0px | ○ |
| https://ryoei.pro/jwrc/ranking/round-high/ | ランキング（`.mj-houou-rank`） | 選手 | 左（名前の文字の頭） | 写真 0px・頭文字 0px | 写真 0px・頭文字 0px | ○ |
| https://ryoei.pro/jwrc/ranking/round-plus-rate/ | ランキング（`.mj-houou-rank`） | 選手 | 左（名前の文字の頭） | 写真 0px・頭文字 0px | 写真 0px・頭文字 0px | ○ |
| https://ryoei.pro/jwrc/ranking/round-plus-streak/ | ランキング（`.mj-houou-rank`） | 選手 | 左（名前の文字の頭） | 写真 0px・頭文字 0px | 写真 0px・頭文字 0px | ○ |
| https://ryoei.pro/jwrc/ranking/term-high/ | ランキング（`.mj-houou-rank`） | 選手 | 左（名前の文字の頭） | 写真 0px・頭文字 0px | 写真 0px・頭文字 0px | ○ |
| https://ryoei.pro/jwrc/ranking/total-per-term/ | ランキング（`.mj-houou-rank`） | 選手 | 左（名前の文字の頭） | 写真 0px・頭文字 0px | 写真 0px・頭文字 0px | ○ |
| https://ryoei.pro/jwrc/ranking/total/ | ランキング（`.mj-houou-rank`） | 選手 | 左（名前の文字の頭） | 写真 0px・頭文字 0px | 写真 0px・頭文字 0px | ○ |
| https://ryoei.pro/ouka/ranking/round-high/ | ランキング（`.mj-houou-rank`） | 選手 | 左（名前の文字の頭） | 写真 0px・頭文字 0px | 写真 0px・頭文字 0px | ○ |
| https://ryoei.pro/ouka/ranking/round-plus-rate/ | ランキング（`.mj-houou-rank`） | 選手 | 左（名前の文字の頭） | 写真 0px・頭文字 0px | 写真 0px・頭文字 0px | ○ |
| https://ryoei.pro/ouka/ranking/round-plus-streak/ | ランキング（`.mj-houou-rank`） | 選手 | 左（名前の文字の頭） | 写真 0px・頭文字 0px | 写真 0px・頭文字 0px | ○ |
| https://ryoei.pro/ouka/ranking/term-high/ | ランキング（`.mj-houou-rank`） | 選手 | 左（名前の文字の頭） | 写真 0px・頭文字 0px | 写真 0px・頭文字 0px | ○ |
| https://ryoei.pro/ouka/ranking/term-plus-rate/ | ランキング（`.mj-houou-rank`） | 選手 | 左（名前の文字の頭） | 写真 0px・頭文字 0px | 写真 0px・頭文字 0px | ○ |
| https://ryoei.pro/ouka/ranking/term-plus-streak/ | ランキング（`.mj-houou-rank`） | 選手 | 左（名前の文字の頭） | 写真 0px・頭文字 0px | 写真 0px・頭文字 0px | ○ |
| https://ryoei.pro/ouka/ranking/total-per-term/ | ランキング（`.mj-houou-rank`） | 選手 | 左（名前の文字の頭） | 写真 0px・頭文字 0px | 写真 0px・頭文字 0px | ○ |
| https://ryoei.pro/ouka/ranking/total/ | ランキング（`.mj-houou-rank`） | 選手 | 左（名前の文字の頭） | 写真 0px・頭文字 0px | 写真 0px・頭文字 0px | ○ |
| https://ryoei.pro/pro/ | 選手の一覧（`.mj-pro-table`） | 名前 | 左（名前の文字の頭） | 写真 0px・頭文字 0px | 写真 0px・頭文字 0px | ○ |
| https://ryoei.pro/saikyo/ranking/appearances/ | ランキング（`.mj-houou-rank`） | 選手 | 左（名前の文字の頭） | 写真 0px・頭文字 0px | 写真 0px・頭文字 0px | ○ |
| https://ryoei.pro/saikyo/ranking/champion/ | ランキング（`.mj-houou-rank`） | 選手 | 左（名前の文字の頭） | 写真 0px・頭文字 0px | 写真 0px・頭文字 0px | ○ |
| https://ryoei.pro/saikyo/ranking/final/ | ランキング（`.mj-houou-rank`） | 選手 | 左（名前の文字の頭） | 写真 0px・頭文字 0px | 写真 0px・頭文字 0px | ○ |
| https://ryoei.pro/saikyo/ranking/games/ | ランキング（`.mj-houou-rank`） | 選手 | 左（名前の文字の頭） | 写真 0px・頭文字 0px | 写真 0px・頭文字 0px | ○ |
| https://ryoei.pro/saikyo/ranking/pass-rate/ | ランキング（`.mj-houou-rank`） | 選手 | 左（名前の文字の頭） | 写真 0px・頭文字 0px | 写真 0px・頭文字 0px | ○ |
| https://ryoei.pro/saikyo/ranking/streak/ | ランキング（`.mj-houou-rank`） | 選手 | 左（名前の文字の頭） | 写真 0px・頭文字 0px | 写真 0px・頭文字 0px | ○ |
| https://ryoei.pro/wrcr/ranking/pass-count/ | ランキング（`.mj-houou-rank`） | 選手 | 左（名前の文字の頭） | 写真 0px・頭文字 0px | 写真 0px・頭文字 0px | ○ |
| https://ryoei.pro/wrcr/ranking/pass-rate/ | ランキング（`.mj-houou-rank`） | 選手 | 左（名前の文字の頭） | 写真 0px・頭文字 0px | 写真 0px・頭文字 0px | ○ |
| https://ryoei.pro/wrcr/ranking/pass-streak/ | ランキング（`.mj-houou-rank`） | 選手 | 左（名前の文字の頭） | 写真 0px・頭文字 0px | 写真 0px・頭文字 0px | ○ |
| https://ryoei.pro/wrcr/ranking/round-high/ | ランキング（`.mj-houou-rank`） | 選手 | 左（名前の文字の頭） | 写真 0px・頭文字 0px | 写真 0px・頭文字 0px | ○ |
| https://ryoei.pro/wrcr/ranking/round-plus-rate/ | ランキング（`.mj-houou-rank`） | 選手 | 左（名前の文字の頭） | 写真 0px・頭文字 0px | 写真 0px・頭文字 0px | ○ |
| https://ryoei.pro/wrcr/ranking/round-plus-streak/ | ランキング（`.mj-houou-rank`） | 選手 | 左（名前の文字の頭） | 写真 0px | 写真 0px | ○ |
| https://ryoei.pro/wrcr/ranking/term-high/ | ランキング（`.mj-houou-rank`） | 選手 | 左（名前の文字の頭） | 写真 0px・頭文字 0px | 写真 0px・頭文字 0px | ○ |
| https://ryoei.pro/wrcr/ranking/total-per-term/ | ランキング（`.mj-houou-rank`） | 選手 | 左（名前の文字の頭） | 写真 0px・頭文字 0px | 写真 0px・頭文字 0px | ○ |
| https://ryoei.pro/wrcr/ranking/total/ | ランキング（`.mj-houou-rank`） | 選手 | 左（名前の文字の頭） | 写真 0px・頭文字 0px | 写真 0px・頭文字 0px | ○ |
| https://ryoei.pro/rh_results_detail.html | 成績詳細（`.mj-table`）の「対局者」の列 | 対局者 | 中央（見出し・セルとも。チップなし） | 名前のある 159 行で −0.16〜+6.5px | 同じ 159 行で −111.11〜−52px | ×（そろっていない。名前の長さで左端が変わる） |

## 報告

- 状態: 完了
- ブランチ: work/1216-fcs-namehead
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1216-FCS-37.md
- 比較URL: https://github.com/retroeater/mj/compare/3ac70665cb...f163773adf
- 確認用URL: https://ryoei.pro/houou/forecast/?term=42-0&league=A1&v=fcs37r
- マージ: 済み `3ac70665cb..f163773adf`。マージ前の確認: テスト OK（Python 3379 件〈skipped 1〉・JS 267 件）、check-assets run 49736462979 success（head f163773adf）、新しい文脈のレビュー2回で要修正なし（1回目の軽微のうちセレクタを thead に絞る点は直した）、取り込みの衝突なし。Workers Builds: mj success
- 直したこと: style.css の昇降級予測の節に `.mj-houou-forecast .mj-fc-table thead th:nth-child(2) { padding-left: calc(4px + 1.75rem + 8px); text-align: left; }`（style.min.css も）。テスト scripts/tests/test_forecast_name_head.py（直しを外すと落ちる）。docs/decisions/houou.md「2026-12-16（CHAT-1216-FCS-37）」。見出しは JS ではなく生成スクリプトの雛形にあり、クラスが無いので列の位置で選んだ（生成スクリプトは変えていない）
- 測定（見出しの文字の左端 − 名前の文字の左端）: 直す前の本番は 360px で 10.83〜14.38px、1280px で 30.83〜34.38px。プレビュー（ff04b7264c）と本番（f163773adf）は第42期 A1・現行の C2・第43期前期 E3 2組、明暗、360px・1280px のすべてで 0px（写真の行・頭文字の行とも）。見出しの行の高さ 28.5px とほかの見出しの位置は変わらない
- ほかのページの一覧: 44 表（上の「一覧」と #774）。そろっていないのは rh_results_detail.html の「対局者」の列だけ（見出し・セルとも中央揃え）。ランキング 41 表と pro/ は 0px
- issue: #774 を起票（一覧）。#769（open のまま。コメント 7761455347〈着手中〉・7761787825〈結果〉）
- 判断が必要なこと: なし（ほかのページを直すかは #774 に、280〜約 292px のはみ出しは #769 に移した）
- 未確認の項目: 幅 280〜約 309px でのはみ出しは、レビュー担当の 280px の実測と計算による見込みだけ（#769）。実機の iPhone では見ていない
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj f163773a）: https://github.com/retroeater/mj-logs/tree/main/guide/f163773a

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/f163773a/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/f163773a/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/f163773a/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/f163773a/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/f163773a/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/f163773a/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/00156293.md
