# CHAT-1203-TRP-05

- 着手日時: 2026-12-04
- 対象issue: #706
- ブランチ: work/1203-trp
- 着手時HEAD: b1d5bd23a

## 指示

【Claude作成】Claude Code 向け指示：title/・live/ の検索欄の自前の ✕ が iPhone の幅で見えない件を直し、プレビューで止まる（#706 の続き）
Chat-Ref: CHAT-1203-TRP-05
マージ: 判断待ちで止まる
貼る時機: CHAT-1203-TRP-04 の判断待ちの後（済み）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1203-trp の push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。未マージの work/1203-trp を続けて使う（TRP-04 の続きのため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）
取り込みの衝突: 両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。生成物と docs/decisions・docs/logs の末尾の追記どうしは docs/notes/branch-operations.md「生成物を含む作業ブランチを取り込む・マージするとき」のとおり。それ以外の衝突は解かずに止まる

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
TRP-04 のプレビューを平野さんが iPhone の Safari で見たところ、title/ の検索欄に「山田」と入れても自前の ✕ が出なかった（スクリーンショットで確認。saikyo/vs/ の左の欄には ✕ が出ていた）。iPhone の幅でも ✕ が欄の中に見えるように直し、プレビューで止まる。

### 決定（2026-12-03〜04、平野さん）
- TRP-04 の決定（books/ を除く7ページを `.mj-houou-clear` の自前の ✕ にそろえる・ブラウザの ✕ は消す・マージはプレビューを見てから）は変えない
- 平野さんの iPhone での確認: saikyo/vs/ は ✕ が出て問題なし。title/ は ✕ が出ない

### 前提（チャット側。平野さんの決定ではない）
- チャット側が 2026-12-04 に PC の Chrome（広い幅）で b6d4d8758 以降のプレビューを読んだ: title/ の `#title_filter_clear`（`.mj-houou-clear`）は `position: static` のまま input の後ろに並び（input の右端 972px・ボタンの左端 976px）、PC の幅では枠の中に見えた。`.mj-houou-clear` に位置を決める規則は `.mj-video-filter-search` と `.mj-saikyo-n-vs-card` の下にしか無く、title/・live/ の欄（`mj-saikyo-n-search-input` の親）には無い。live/ も同じく `position: static`。狭い幅では input が幅いっぱいを取り、ボタンが枠の外へ押し出されるか隠れていると見られる（要確認。原因は Code が実物で確かめる）
- TRP-04 で Code が確かめたのは Chromium と iPhone 13 のエミュレーション。今回は、エミュレーションの画面写真でも ✕ が見えることを確かめる（要素があること・display だけでなく、枠の中の位置と、ほかの要素に隠れていないこと〈`elementFromPoint`〉）
- 2026-12-03 の PRP 系列の伝言: TRP-01 で `title/search.json` の `p` の行が4つの値になり、`scripts/generate_ask_data.py` が落ちる不具合がある。直しは PRP 系列の CHAT-1204-PRP-55 が行う。今回はこのファイルに触らない

## 手順
1. TRP-04 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1203-TRP-05` を足す。原因を確かめて `## 経過` に書く。対象7ページ（title/・live/・wayhome/・mtsuku/・study/・exam/・saikyo/vs/）それぞれで、幅 360px・390px（iPhone のエミュレーション）と PC 幅で、文字を入れたときの ✕ の位置（欄の枠との関係）と `elementFromPoint` の結果を表にする
2. ✕ が欄の枠の中に見えない所を直す（title/・live/ の欄の構造に合った位置の規則を足す。ほかのページの見た目は変えない）。テストを回し、docs/notes/self-review.md のとおりレビューする（TRP-04 の 0b63ac33c を含む）。push してプレビューを用意し、手順1の表を直した後の版でもう一度作る。title/ で ✕ を押した後に「最近見た選手」が出ること、books/ が変わっていないことも書く
3. TRP-04 で直した docs に、今回の原因と直し方が要るなら足す（追記先の今の内容を読み、矛盾して判断が要るときだけ止まる）。#706 に着手中のコメント（本文・状態・ラベルは変えない）

## 止まる条件
- 原因が上の前提と違い、直すのに TRP-04 の決定を変える必要がある
- 未マージの work/ ブランチが変えるファイルの同じ行・関数・節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
- 差分（TRP-04 からの増分）が、対象7ページの検索欄の HTML（生成スクリプトとテンプレート）・CSS・JS、テスト、生成物の対象ページ（読み込みの版の値だけが変わるほかのページは許す）、TRP-04 で直した docs、ログの範囲を超える。books/ の見た目や動きが変わる差分が出たら止まる。`scripts/generate_ask_data.py` は変えない
- スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる
- テストが落ちる（今回の変更で落ちると分かっているテストは直してよい）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（確認用 URL は最終報告の「確認用:」の行。ログには書かない）
- マージは冒頭の「マージ:」の行のとおり（プレビューで止まる）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1203-TRP-05.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: `CHAT-1203-TRP-05` のコミットはどのブランチにも無い。`TRP` は TRP-01〜04 と同じ系列
- 作業ブランチ: ローカル・リモートとも `work/1203-trp` が b1d5bd23a で一致（未マージ）。origin/cloudflare は祖先でなく、260コミット進んでいる（取り込む）
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は欠けていない
- 0. 「指示」欄の末尾は指示文の最後の行と一致
- 手順1: TRP-04 のログの状態に `/ 続き: CHAT-1203-TRP-05` を足した（このログ先行の push に同梱）
- 取り込み: `origin/cloudflare` を merge（cd74d057a、260コミット、衝突なし）。取り込んだ後に `python3 -m unittest discover -s scripts/tests` は成功。プレビューが cd74d057a で作り直されたこと（Workers Builds の「mj」が success）と、`assets/title.js`・`assets/live.js`・`assets/saikyo.js`・`video_wayhome.js`・`style.css`・`title/index.html`・`live/index.html`・`saikyo/vs/index.html`・`wayhome/index.html`・`books/index.html` の配信の sha1 が HEAD と一致することを確かめた
- 未マージの work/ ブランチ: 12本それぞれで `git merge-tree` を HEAD と origin/cloudflare の両方に取り、HEAD とだけ衝突するファイルは0件。この指示で触るファイル（上の JS・CSS・生成スクリプト・`scripts/tests/test_search_clear.py`）を変える未マージのブランチは `work/1203-trp` 自身のほかに無い（`work/1101-prp-pub`・`work/1203-prp-s1` は取り込みの時点で `cloudflare` に入っていた）。今回はコードを変えていないので、同じ行の重なりは起きない

### 原因の確かめ（手順1）

測り方: Playwright の Chromium。欄を押して「山田」と打ち、400ms 待ってから ✕ と枠の位置を取った。✕ の中心で `document.elementFromPoint` を呼んだ。枠は、title/・live/ では欄の入れ物（`.mj-title-search`・`.mj-live-n-search`、地の色の角丸）、ほかは input そのもの（✕ が input に重なる作り）。390 は `devices['iPhone 13']`（タッチ・DPR 3・iPhone の UA。エンジンは Chromium）。UA に `mj-internal` を含めた。

ローカル（cd74d057a を `python3 -m http.server` で配信）とプレビュー（同じ版）の結果は全21行で一致した（座標まで同じ）。表はプレビューの値。x は左端〜右端（px）。

| 幅 | ページ | ✕ の position | ✕ の x | 枠の x | 枠の中か | elementFromPoint |
|---|---|---|---|---|---|---|
| 360 | title/ | static | 296〜340 | 16〜344 | 中 | `#title_filter_clear` |
| 360 | live/ | static | 296〜340 | 16〜344 | 中 | `#live_filter_clear` |
| 360 | wayhome/ | absolute | 283〜327 | 48〜327 | 中 | `#info_filter_clear` |
| 360 | mtsuku/ | absolute | 283〜327 | 48〜327 | 中 | `#info_filter_clear` |
| 360 | study/ | absolute | 283〜327 | 48〜327 | 中 | `#info_filter_clear` |
| 360 | exam/ | absolute | 283〜327 | 48〜327 | 中 | `#info_filter_clear` |
| 360 | saikyo/vs/ | absolute | 104〜148 | 24〜148 | 中 | `#saikyo_vs_left_clear` |
| 390（iPhone 13） | title/ | static | 326〜370 | 16〜374 | 中 | `#title_filter_clear` |
| 390（iPhone 13） | live/ | static | 326〜370 | 16〜374 | 中 | `#live_filter_clear` |
| 390（iPhone 13） | wayhome/ | absolute | 327〜371 | 50〜371 | 中 | `#info_filter_clear` |
| 390（iPhone 13） | mtsuku/ | absolute | 327〜371 | 50〜371 | 中 | `#info_filter_clear` |
| 390（iPhone 13） | study/ | absolute | 327〜371 | 50〜371 | 中 | `#info_filter_clear` |
| 390（iPhone 13） | exam/ | absolute | 327〜371 | 50〜371 | 中 | `#info_filter_clear` |
| 390（iPhone 13） | saikyo/vs/ | absolute | 119〜163 | 24〜163 | 中 | `#saikyo_vs_left_clear` |
| 1280 | title/ | static | 776〜820 | 456〜824 | 中 | `#title_filter_clear` |
| 1280 | live/ | static | 776〜820 | 456〜824 | 中 | `#live_filter_clear` |
| 1280 | wayhome/ | absolute | 1173〜1217 | 78〜1217 | 中 | `#info_filter_clear` |
| 1280 | mtsuku/ | absolute | 1173〜1217 | 78〜1217 | 中 | `#info_filter_clear` |
| 1280 | study/ | absolute | 1173〜1217 | 78〜1217 | 中 | `#info_filter_clear` |
| 1280 | exam/ | absolute | 1007〜1051 | 78〜1051 | 中 | `#info_filter_clear` |
| 1280 | saikyo/vs/ | absolute | 564〜608 | 464〜608 | 中 | `#saikyo_vs_left_clear` |

- 21行すべてで、✕ は表示され（`hidden` が外れ、display は block）、枠の中にあり、`elementFromPoint` は ✕ 自身に当たった。390 の画面写真（title/・live/）でも、欄の右端に灰色の「×」が見えた
- 前提の「狭い幅で input が幅いっぱいを取り、✕ が枠の外へ押し出される」は、この環境では再現しなかった。title/・live/ の ✕ は `position: static` だが、houou/ の欄と同じく flex の子として並ぶ作りで、位置の規則が無くても枠の中に収まる
  - 欄（`.mj-saikyo-n-search-input`、style.css 2098 行）は `flex: 1 1 auto; min-width: 0` なので、狭い幅では input の側が縮む（360 では input が 52〜292、✕ が 296〜340）
  - 入れ物の右の余白は 4px（1735 行、TRP-04 で 44px の ✕ の分に変えた）。✕ を隠す規則・`overflow` の規則は title/・live/ の入れ物に無い
- 仕組みの確かめ（手順2の、✕ を押した後）: 同じ版のプレビューで、7ページ × 幅 360・1280 × 明るい・暗い配色の28通りすべてで、✕ が初めは隠れている → 入力で出る → 押すと空になり、✕ が隠れ、欄にフォーカスが戻り、検索前の表示に戻る、を確かめた。ページのエラーは0件。title/ では4通りとも、✕ を押した後に「最近見た選手」（`#title_recent`）が出た
- books/: 幅 360・1280 で「麻雀」と入れると、ブラウザの ✕（Chromium の黒い ×）が1つだけ出る。books/ の HTML に `mj-houou-clear` は無い。TRP-04 の前と同じ
- 本番の https://ryoei.pro/title/ の HTML に `title_filter_clear` は0件（未マージなので、本番には自前の ✕ が無い）。本番とプレビューの HTML・JS・CSS の Cache-Control は、どれも `public, max-age=0, must-revalidate`（読み込みのたびに確かめる）
- iPhone の Safari（WebKit）はこの環境に無い（Playwright の Chromium だけ。`playwright install` はしない）。WebKit でだけ崩れる可能性は、ここからは確かめられない。ただ、入れ物の幅は 360 で 328px あり、虫眼鏡 20px・間 4px×2・✕ 44px・左右の余白 16px を除いても 240px が欄に残る。WebKit の input の既定の幅（およそ 150〜200px）が縮まなかったとしても、✕ は枠の中に収まる計算になる
- `assets/title.js` に、古い Safari が読めない書き方（後読みの正規表現、`.at()`、`findLast`、`??=` など）は無い（grep）。TRP-04 で足したのは 19 行の `syncClear` と ✕ の click だけ

#### 平野さんの見え方の説明として考えられること（推定。ここからは確かめられない）

1. 見ていたのが本番の title/（ryoei.pro）だった。本番にはまだ自前の ✕ が無く、ブラウザの ✕ も iPhone の Safari では出ない。#706 で見つけたときの見え方と同じになる
2. TRP-02 のプレビュー確認のときに開いた title/ のタブを、読み込み直さずに使った。iPhone の Safari は、裏のタブを再読み込みせずに前の版のまま見せることがある。その版には ✕ のボタンが無い。saikyo/vs/ は TRP-04 で初めて開いたので、新しい版が出た。平野さんの申告（title/ は出ない、saikyo/vs/ は出る）と合う
3. WebKit でだけ起きる表示の違い（上のとおり CSS からは見当たらない）

いずれでも、推定のまま CSS を足すことはしなかった（前提と実物が食い違ったときは手を入れずに止まる、CLAUDE.md「Chat-Ref」節）。見分け方: プレビューのアドレスで title/ と live/ を新しいタブで開き直す（または下へ引いて再読み込みする）。それでも出なければ、アドレスバーが写る画面写真をもらう。title/ と同じ作りの live/ で ✕ が出れば、3 は外れる。

### 自己レビュー（docs/notes/self-review.md）

TRP-05 ではコードを変えていない。レビューは、TRP-04 の 0b63ac33c（`assets/saikyo.js` の、✕ の押し始めの印 `clearing` を下ろしたときに、欄の外へ出たかを見直す。`pointercancel` でも下ろす）を、新しい文脈のサブエージェントに見せた（1回目。差分とコードだけを渡した）。この環境では、サブエージェントはブラウザで動かしておらず、指摘はコードと各ブラウザのイベントの出し方からの推定。

結果: 要修正は0件。直したかった2つ（Mac の Safari・Firefox で ✕ の上で押し始めてずらして離す場合、iPhone で ✕ に触れた指がスクロールに変わる場合）は直っている。Chrome のマウスとキーボードで、新たに壊した場面は見つからなかった。

| 指摘 | 扱い |
|---|---|
| 1. iPhone では pointerdown がタップの始めに出て、欄へのフォーカスは指を離した後になる。`clearing` が残ったまま欄の外へ出た後に欄をタップすると、タップの途中でカードが元の選手に戻ることがある（「ずらしても pointercancel にならない」押し方が起きるかは未確認）。直すなら、`endClearing` で押した先がその側の欄・✕・候補なら見直さない（提案） | 直していない。仕様（選ばずに欄を出たら戻す）からは外れず、戻るのが遅れるだけ。直すかは平野さんの判断（報告の「判断が必要なこと」） |
| 2. 候補の pointerdown で立てる `choosing` を下ろす処理が無い。iPhone で候補の一覧の上からスクロールする（pointercancel）か、「該当する選手はいません」をタップすると、以後は欄を出てもカードが戻らない（TRP-04 より前からある。提案） | 直していない。TRP-04 の差分の外で、この指示の範囲（✕ の見え方）を超える。別 issue にするかは平野さんの判断 |
| 3. `clearing` が左右を区別しない。左の「変更」の後に右の ✕ を押すと、左のカードが空の欄のまま残る（TRP-04 より前からある形の不具合。提案） | 直していない。理由は2と同じ |
| 4. `簡略化:` のコメントの、壊れたときの確かめ方に「✕ の上で押し始めてずらして離す → 外を押す」が無い（任意） | 直していない。コードを変えない判断にそろえた。マージの前に足すかは平野さんの判断 |

### docs（手順3）

今回はコードも原因の説明も変えていないので、TRP-04 で直した docs（docs/notes/design.md・docs/notes/title-pages.md・docs/decisions/design-renewal.md）には足していない。決定は docs/decisions/design-renewal.md に TRP-05 の節を足した（TRP-04 の決定は変えない）。

### issue

- #706 に、着手と判断待ちのコメントを1件で書いた（コードを触っていないため、着手中のコメントを先に分けて書くことはしなかった。本文・状態・ラベルは変えていない）

## 報告

- 状態: 判断待ち / 続き: CHAT-1204-TRP-06
- ブランチ: work/1203-trp
- ログ: https://github.com/retroeater/mj/blob/work/1203-trp/docs/logs/CHAT-1203-TRP-05.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1203-trp
- 確認用URL: プレビューあり（URL は最終報告）。対象ページ: /title/・/live/（ほかの5ページも同じ）。この版の印: /title/ の欄に文字を入れると、欄の右端に灰色の「×」が出る。**前のタブを使わず、新しいタブで開くか下へ引いて再読み込みしてから見る**
- マージ: 未（平野さんの判断待ち）
- issue: #706
- 判断が必要なこと:
  - 前提（狭い幅で ✕ が枠の外へ押し出される）は再現しなかった。360・390（iPhone 13 のエミュレーション）・1280 の 7ページすべてで、✕ は枠の中にあり、`elementFromPoint` も ✕ に当たる。推定のまま CSS は足していない。プレビューの title/ と live/ を新しいタブで開き直して（または再読み込みして）もう一度見てほしい。それでも出なければ、アドレスバーが写る画面写真がほしい（見ていたのが本番の title/ か、古いタブかを見分けるため）
  - それでも出ないときに、WebKit を前提にした守りの規則（例: ✕ に `flex: 0 0 44px`）を推定で足すかどうか
  - 0b63ac33c のレビューの提案4件（要修正は0件）を直すか。1・4 は TRP-04 の差分の中、2・3 は TRP-04 より前からある、saikyo/vs/ の「変更」の後にカードが戻らない場面（別 issue にするか）
  - マージすると、`scripts/lib/wayhome.py` を変えたため、自動の再生成が全ページ（凍結のページを除く）を作り直し、その時点までのシートの変更もまとめて本番に出る（TRP-04 から変わらない）
- 未確認の項目: iPhone の Safari の実機での見え方（WebKit はこの環境に無い）。0b63ac33c の提案1の「ずらしても pointercancel にならない」押し方が iPhone で起きるか
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj fcf4bcb4）: https://github.com/retroeater/mj-logs/tree/main/guide/fcf4bcb4

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/fcf4bcb4/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/fcf4bcb4/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/fcf4bcb4/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/fcf4bcb4/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/fcf4bcb4/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/fcf4bcb4/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/9a6ee9ac.md
