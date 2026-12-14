# CHAT-1214-SRV-56

- 着手日時: 2026-12-14
- 対象issue: #734・#528
- ブランチ: work/1214-srv（origin/cloudflare から作った）
- 着手時HEAD: d7f7eb4c4b（origin/cloudflare）

## 指示

【Claude作成】Claude Code 向け指示：style.css の順位変動 race/ の土台の系統で、判定の「怪しい」宣言・規則を1件ずつ確かめ、効いていないものを消して cloudflare へマージする（系統ごとの2本目） Chat-Ref: CHAT-1214-SRV-56 マージ: 承認済み（チャットで） 作業ブランチ: クラウドセッションで実行する。work/1214-srv を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」） 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1214-srv を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1214-srv の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1213-SRV-51 で「怪しい」とした宣言・規則（表A 276・表B 264）を、系統ごとに1件ずつ確かめて、効いていないものを消す。2本目は「順位変動 race/ の土台」の系統（表A 怪しい 52・表B 怪しい 6）と、CHAT-1213-SRV-55 から #734 に移した次の回の分。見た目は変えない。
決定（2026-12-13〜14、平野さん）

* SRV-54 の後の判断: 案A。「怪しい」540 件を系統ごとに1本ずつ確かめて消す。順は怪しいものの数の多い系統から（houou/ → race/ の土台 → saikyo/ → 共通ナビ → 残りはまとめる）。場所のはっきりしている残り（SRV-53 の別件、:root の `--bs-*` の変数3つ、`place-items: normal`、最強戦の残ったセレクタ）は、それぞれの系統の回に入れる
* 前提の訂正: 「古い系統のページは新サイトに移すときに書き直す」は誤り（#296 は 2026-12-09 に閉じ、今のサイトを新サイトにする方針。docs/decisions/site-review.md）。後で書き直すきっかけは無いので、今確かめて消す
* 系統ごとの指示のマージ: 案A。承認済みで出す。JS の状態ごとに撮り比べ、違いが出たらマージせずに止まる
* 撮り比べのノイズ（2026-12-14、SRV-55 の判断。#734 issuecomment-7676640967）: 案A。既知のノイズに「描画の揺れ」を足す。条件は「全要素の計算済みスタイルが同じで、同じ CSS 同士の撮り直しでも出る画素の違い」。条件に当てはまらない画素の違いが出たら、これまでどおり止まる。この決まりは撮り比べの手順を書いている文書（SRV-27 のログの既知のノイズを引いている docs の箇所。無ければ docs/notes/design.md か撮り比べの手順の文書）に足す

前提（チャット側。平野さんの決定ではない）

* 対象の正は SRV-51 のログの表A・表B の、系統が「順位変動 race/ の土台」で確かさが「怪しい」の行。SRV-52〜55 の削除で行番号が動き、空になった規則もあるので、セレクタと宣言で探す
* あわせて、SRV-55 が #734 に移した次の回の分（issuecomment-7676595795）を入れる: 判定の誤りで残した `.mj-houou-player-photo` の `background: var(--mj-race-soft)`、2回目のレビューのコメントの要修正2件と提案、使われなくなった変数（`--mj-houou-l`・`--mj-houou-shadow-pressed` と見出しの「（--mj-houou-l/m/s）」）、残した側の効かない宣言（`.mj-houou-menu` の gap、タブのボタンの flex、期の行の区画の flex・align-items・min-width、`.mj-houou-term-bar` の左右の padding とそのコメント）、使われなくなった @keyframes。中身の正は #734 のコメントと SRV-55 のログ
* SRV-53 の別件のうち race/ の土台に入るもの（`.mj-race-title` の宣言ほか）も含める。`place-items: normal`・`display: table-cell` は「新サイトの基本の形」の節なので、この回では扱わない（その系統の回へ）
* 「怪しい」の理由（SRV-51 のログの「限界」）を1件ずつ潰す。少なくとも次を見る
   * JS の状態: race/ のページ（houou/race/・ouka/race/・jwrc/race/・wrcr/race/ ほか、土台を使うページ）で、再生・一時停止・期の切り替え・選手を選ぶ など、assets/ の JS を読んで状態を洗い出す。#734 から入れた houou/ 系の分は、SRV-55 と同じページと状態で確かめる
   * 幅: 390・800・1280 に加えて、SRV-51 で踏んでいない 481〜575 の区間（例: 520）
   * `@media (hover: none)` で効く宣言（指で触る端末）と、Chromium 以外のブラウザだけが読む宣言（`-webkit-backdrop-filter` など）。確かめられないものは消さずに残す
   * 見本の外のページ: 土台を使う別のページ（houou/forecast/ など）にだけある要素
* 確かめた結果は3つに分ける: 消す（どの状態でも効いていない）・残す（ある状態で効く。その状態を書く）・確かめられない（理由を書いて残す）
* 撮り比べ: 消す前と後で、当たるページを明暗 × 4つの幅 × 洗い出した JS の状態で、並列なしで撮る。画素と計算済みスタイルを比べる。既知のノイズは SRV-52 の指示の前提のもの（SRV-27 のログ、houou/players/ の検索欄のカーソル、SVG の乱数の id）と、決定の「描画の揺れ」
* 消した宣言・規則を指すコメントは、実物に合わせて直すか消す。レビューで出た要修正がコメントの食い違いだけなら、直して docs/notes/self-review.md「収束」の上限の内で再レビューしてよい。上限に達した時点で残る指摘がコメントの食い違いだけなら、直さずに #734 に移してマージしてよい（未レビューの直しは入れない）。宣言・規則の変更が要る指摘が出たら、直さずに止まる（SRV-54 と同じ）
* style.css を変えたら style.min.css も作り直す。生成物（HTML）は変わらない見込み

手順

1. 作業ブランチを用意する。対象の行が実物にあるかを確かめ、件数をログに書く。未マージの work/ ブランチのうち、対象の規則を変えているものを確かめる。#734・#528 に着手中のコメントを書く。
2. 1件ずつ確かめ、表（行番号・セレクタ・宣言・結果〈消す・残す・確かめられない〉・理由〈残すときは効く状態〉）をログに全件で書く。「消す」を消し、コメントを直し、style.min.css を作り直す。撮り比べる。`python3 -m unittest discover -s scripts/tests` と `node --test scripts/tests/js/*.test.js` を回す。docs/decisions の分野のファイル（SRV-52〜55 の決定を書いたファイル）に、この指示の決定を `## 2026-12-14（CHAT-1214-SRV-56）` の節で書く。
3. 差分をサブエージェントに1回レビューさせる（docs/notes/self-review.md。観点: 「消す」が本当にどの状態でも効いていないか・「残す」の理由が実物に合うか・コメントが実物に合うか・受け持ちの外の変更）。前提のとおりに扱う。マージできるときは、CLAUDE.md「ブランチ運用」の手順で cloudflare へマージし、本番の style.min.css が作業ブランチのものと一致することを確かめる。#734・#528 にコメントする（どちらも閉じない）。`## 報告` に、次の回（最強戦 saikyo/）に回したものを書く。

止まる条件

* 「指示」欄の末尾がこの指示文の末尾と一致しない。#734・#528 のどちらかが閉じている
* 対象の件数が SRV-51 のログと大きく食い違う（見込み: 表A 怪しい 52・表B 怪しい 6。SRV-52〜55 で消えた・動いたもの以外のずれが ±5 を超える）
* 撮り比べで、既知のノイズ（描画の揺れを含む）のほかに画素か計算済みスタイルの違いが出た（マージせずに止まる）
* 未マージの work/ ブランチが、この指示で消す同じ規則を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。対象が複数なら重なる対象だけ外して進め〈外したものと理由を報告に書く〉、全部が重なるときだけ止まる、#277）
* テストが落ちた。レビューで、宣言・規則の変更が要る要修正が出た
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（確かめた表の全件、#734 から入れた分の結果、消した数・残した数・確かめられない数、撮り比べの結果、マージした日時〈JST〉を含める）
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1214-SRV-56.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 指示文の最後の行がログの `## 指示` の末尾と一致した
- 同じ Chat-Ref のコミットは無い（`git log --all --grep=CHAT-1214-SRV-56` は着手ログのみ）。`SRV` は既存の系統の続き（最初の指示ではない）
- #734・#528 は open
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は揃っている
- 着手中のコメント: #734 issuecomment-7683014287、#528 issuecomment-7683014426
- ブランチ work/1214-srv を origin/cloudflare（d7f7eb4c4b）から作った
- 未マージで style.css を変えるブランチは work/1204-prp-nenpyo だけ。足すのは `.mj-pro-timeline`・`.mj-pro-dot`・`.mj-pro-tag` で、今回の対象と重ならない

### 件数

- SRV-51 のログから、順位変動 race/ の土台の行を読み直した。怪しい A は 52 件、B は 6 件。今の style.css で全件の場所が見つかり、ずれは 0（止まる条件の ±5 に当たらない）

### 確かめ方

- 解析: SRV-55 の解析（規則ごとに、当たる要素で宣言がカスケードに勝つかを状態ごとに見る）を作業ブランチの `git archive` を手元のサーバで配って回した。
  - ページは SRV-55 と同じ 146（houou/ 系・race 4・予想・pro/ の見本・最強戦など）。
  - 条件は明暗 × 390/520/800/1280、タッチ（hover:none）の 390、動きを減らす、印刷の 11。
  - 外部の画像を「1画素の画像を返す」に変え、チップの `has-img`・選手の写真が読めた状態を見た。
  - 画像を断つ（`.is-initial`）状態は、race・予想・選手のページに絞った 2 本目で見た。
- race ページで足した JS の状態:
  - Tab での焦点（`:focus-visible`）。
  - 表を押す・Esc での一時停止。
  - 節のラベルで飛ぶ（2つ目・最後〈もう一度見る〉）。
  - もう一度見る（`snap` の瞬間と、帯が `:not(.bands)` から入る途中）。
  - 期の前後。
  - シートを開いてリーグを選び「完了」。
  - 読み込みの失敗。
  - 再生中を 0.2 秒ごとに 10 秒（`rise`・`gone`・`.mj-race-play.hide`）。
- カスケードでは勝つが効かない持ち越し（親が grid の子の `flex`、`display: contents` の要素の `flex`・`align-items`・`min-width`、`display: block` の `gap`、`animation: none` の `animation-delay`）は、6 つの条件で全ページの要素と親の計算値を見た。
  - タブのボタンの親はいつも grid。
  - `.mj-houou-term-left`・`.mj-houou-term-after` はいつも `display: contents`。
  - `.mj-houou-menu` はいつも block か none で、段組なし。
  - トップのカードの `animation-name` はいつも none。
- 持ち越しのコメントの直し（2回目のレビューの要修正2件と提案）は先に入れた: 期の行の区画、紺の点・紺の線、「地の色」→「面の色」、アイコンの書き方、R-12 に `--mj-race-ctl`。
- 撮り比べの「描画の揺れ」の決まりを docs/notes/design.md「更新のしかた」に足した（50af67caf3）。撮り比べの手順を書いた文書と、SRV-27 の既知のノイズを引いている docs の箇所は無かったので、決定のとおり design.md にした。

### 結果（全件の表は `## 報告` の後ろ）

- 解析は 2 本とも誤りなし（画像あり: 146 ページ・11 条件、画像なし: 53 ページ・11 条件。hover:none も通った）
- 表A 52: 消す 51、残す 1（`.mj-race-name small` の `display: none`。wrcr/race/ で一時停止したときに勝つ）
  - 消す 51 は、どの状態でも後ろの houou/ 版（`.mj-houou-race …`・`:is(.mj-houou, .mj-houou-race) …`）が勝つ。race/・予想の部品は 5 ページとも `.mj-houou-race` の中にあり、`.mj-race-title` は全 60 か所が `.mj-houou` か `.mj-houou-race` の中にある
  - 再生ボタンは race/ の 4 ページとも題の行の `.mj-houou-play-slot` に入る（league_race.js の `playSlot`）ので、その中の規則がいつも勝つ
  - `backdrop-filter`: 上書きする側も `-webkit-backdrop-filter`・`backdrop-filter` の両方を none にしているので、Chromium 以外でも負ける
- 表B 6: すべて残す（`rise`・`has-img`・`snap`・`hide` は解析で当たった。`:not(.bands)` の 2 つは、再生を押した瞬間に `reset()` の後の `offsetWidth` で帯の始点が決まる。解析の待ち合わせでは捉えられないので、押して 0・100・250・700ms の帯の transform を実測した〈-375px → -134px → -26px → none〉）
- 表E（土台の `.mj-race-title` の `border-radius`）: 残す。houou/ 版が角丸を決め直さず、すべての題名で勝つ（枠・地が無いので描画には出ない）
- 表C（#734 の持ち越し）:
  - 消す: `.mj-houou-player-photo` の地（3679）、`@keyframes` 2つ、`.mj-houou-term-bar` の左右の padding（`padding-block: 8px` に書き換え）
  - 残す（判断待ち）12: 使わない変数 4（`--mj-houou-l/m/s`・`--mj-houou-shadow-pressed`）、`.mj-houou-menu` の `gap`、タブのボタンの `flex`、期の行の区画の `flex`・`align-items`・`min-width`、トップのカードの `animation-delay` 3
  - この 12 は描画には効かない。ただしカスケードでは勝っているので、消すと要素の計算済みスタイルの値が変わり、撮り比べの止まる条件（計算済みスタイルの違い）に当たる。変数は `--mj-houou-m`・`--mj-houou-s` も参照が無いので一緒に挙げた
- コメント: 土台の題名、再生ボタン（題の行に置く）、トップのカード（`@keyframes` を消した）を直し、term-bar の左右の余白と reveal の名残のコメントを消した
- 消した数: 宣言 53（規則ごと消えたもの 5 を含む）と `@keyframes` 2。style.css は 98 行減った。style.min.css を作り直した（f843cec296）
- テスト: unittest 3281 件 OK（skip 1）、node 180 件 pass

### レビュー（docs/notes/self-review.md、2 回）

1 回目（差分全体。観点: 消すが本当にどの状態でも効かないか・残すの理由・コメント・受け持ちの外）

| 指摘 | 扱い |
|---|---|
| 要修正: 表B 3365 `.mj-race-chip.has-img` の `color: transparent` は、どの状態でも 6557・6564 行（`.mj-houou-race .mj-race-chip`〈.has-img〉）が勝ち効かない。表B を「当たるか」で判定していた | 表の理由を「判定の誤り」に直した（宣言は変えず、#734 へ。次の回で消す）。解析の宣言ごとの勝ち負けでも勝たないことを確かめた |
| 要修正: `.mj-houou-avatar` のコメントの「面の色」は `--mj-n-surface` を指す語で、アイコンの地（`--mj-n-avatar`）と合わない | 直した（9f5ed05bce、「地〈--mj-n-avatar〉」）。ほかに「面の色」にした所は `--mj-n-surface` で合っている（指摘のとおり） |
| 提案: 3461 `.mj-race-play.hide` で効くのは `pointer-events` だけ | 表の理由を直した（2 回目の指摘でさらに直した） |
| 提案: 3379 の効く状態が狭い | 表の理由を直した |
| 提案: 今回の削除で、相手を失った宣言（初期値と同じ `height: auto` など）・動きを減らすの一覧の相手・参照の無い変数（`--mj-race-l`・`--mj-race-soft`）、残った `-webkit-backdrop-filter`・`left`・`top` ができた | 見送り（表の対象外。#734 へ。次の回の候補） |
| 未了: 決定の節がまだ無い | 足した（下の決定のコミット） |

2 回目（新しい差分だけ: 9f5ed05bce と表の直した 3 行）

| 指摘 | 扱い |
|---|---|
| 要修正: 3461 の `pointer-events: none` も、ボタンが `visibility: hidden` なので働かない。行番号 6309 は消した後の番号（消す前は 6397） | 表の理由と行番号を直した（ログの表だけ。宣言は変えない。pointer-events はカスケードで勝つので、消すと計算値が変わる。3 宣言とも #734 へ） |
| 要修正: 3379 の「出場なし」は small に入らない（入るのは「第n節まで」だけ） | 表の理由を直した |
| 提案: 3379 の行番号をセレクタの行（3378）にそろえる | 見送り（表A はどの行も宣言の行で書いている） |
| 提案: 3377 行の CSS コメントの「出場なし」が実物と合わない | 見送り（今回の範囲外。#734 へ） |

2 回目の後に直したのはログの表だけで、コード・生成物は直していない。

### 撮り比べ

- 道具: SRV-55 と同じ入れ替え（同じページ・同じ JS の状態のまま style を消す前 A → 後 B → 前 A と入れ替える）。比べたのは、消した宣言の性質の計算値（69 の性質）と、変えた規則が当たる要素とその子孫の矩形、画面の画素
  - 画素だけ違ったときは、全要素の全性質を比べた（fullSame）
  - ページは型ごとの代表 56。race/ の 4 ページには、Tab の焦点・表を押して一時停止・節へ飛ぶ・もう一度見る（押して 100ms の帯のすべりこみの途中）・期の前へを足した
  - 条件は明暗 × 390/520/800/1280、タッチの 390、動きを減らすの 1280 の 10。外部の画像は 1 画素の画像を返した。並列なしで撮った
- 結果: 3334 状態。計算値の違いは 0。画素だけの違いが 30。A と A の違い（読み込みの間合い・検索欄のカーソルの点滅）は 334
- 画素だけの 30 件はすべて全要素の計算値が同じ（fullSame）で、場所は 2 つだけ:
  - saikyo/vs/ の検索欄の右端（縦 53px・幅 1〜4px、3〜12 画素、1〜3 段）
  - houou/players/ の推移の図（6×10px ほど、9〜13 画素、最大 46 段）
- 描画の揺れの条件を確かめた（4 条件 × 2 ページ）:
  - 消す前後を撮り直すと 14 件が同じ場所に出た
  - 効きが同じで文字列だけ違う CSS（消す前の CSS の後ろに使わない規則を 1 つ足したもの）との入れ替えでも 11 件が、同じ場所・同じ段数で出た
  - 文字列がまったく同じ CSS の入れ替えでは 0 件だった（入れ直しても計算し直さないため、試験にならない）
  - houou/players/ は、別の道具（読み込んでから CSS の文字列を差し替えて撮る）でも、同じ CSS 同士で 3 回とも違いが出た
  - 30 件は決定の「描画の揺れ」に当たるので、ノイズとした

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj a2825d8f）: https://github.com/retroeater/mj-logs/tree/main/guide/a2825d8f

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/a2825d8f/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/a2825d8f/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/a2825d8f/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/a2825d8f/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/a2825d8f/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/a2825d8f/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/a06857d1.md
