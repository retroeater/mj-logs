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

### マージ

- check-assets（手動実行）: 0666d72e9a で success。cloudflare の取り込み（303a54965b）の後にもう一度実行し、success
- 取り込みの衝突: docs/decisions/site-review.md の末尾の節だけ（両方の節を残し、cloudflare 側を先にした）。style.css は cloudflare 側で変わっていない
- 取り込み後: unittest 3281 件 OK（skip 1）、node 180 件 pass、style.min.css を作り直して差なし
- `git push origin work/1214-srv:cloudflare`: a2825d8fe9..303a54965b（2026-12-14 13:39 JST）
- 本番の style.min.css（UA に mj-internal）: 13:40 JST に作業ブランチのものと sha256 が一致（先頭 211b401a2aaad6b4）
- コメント: #734 issuecomment-7687811304（結果と次の回へ回すもの）、#528 issuecomment-7687811477。どちらも閉じていない

## 報告

- 状態: 完了
- ブランチ: work/1214-srv
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1214-SRV-56.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1214-srv
- 確認用URL: プレビューは見ていない（見た目は変わらない変更）。本番の style.min.css が作業ブランチのものと一致することを確かめた（sha256 の先頭 211b401a2aaad6b4）
- マージ: 済（303a54965b。範囲 a2825d8fe9..303a54965b、2026-12-14 13:39 JST）
- issue: #734・#528（どちらも閉じていない。#734 に結果と次の回へ回すものを書いた: 判断待ちの 12 件、判定の誤りで残した `.mj-race-chip.has-img` の color、`.mj-race-play.hide` の 3 宣言、今回の削除で相手を失った宣言・変数、`.mj-race-name small` のコメント。次の回は最強戦 saikyo/）
- 判断が必要なこと: 持ち越しのうち、カスケードでは勝つが描画には効かない 12 件（使わない変数 `--mj-houou-l/m/s`・`--mj-houou-shadow-pressed`、`.mj-houou-menu` の `gap`、タブのボタンの `flex`、期の行の区画の `flex`・`align-items`・`min-width`、トップのカードの `animation-delay` 3）を消してよいか。消すと要素の計算済みスタイルの値が変わり、撮り比べの止まる条件（計算済みスタイルの違い）に当たるので、今回は残した。「計算値は変わるが描画に効かないものは消してよい」とするなら、止まる条件の書き方も変わる
- 未確認の項目: なし
- エラー: なし

件数: 確かめた 75 件。消す 55・残す 20・確かめられない 0。表A（宣言 52）は消す 51・残す 1。表B（規則 6）は残す 6（うち 1 は判定の誤り）。
表E（土台の `.mj-race-title` の残り 1）は残す 1。表C（持ち越し 16）は消す 4（宣言 2・@keyframes 2。うち 1 は左右だけ消す書き換え）・残す 12（判断待ち）。style.css は 98 行減った。

撮り比べ: 型ごとの代表 56 ページ × 10 の条件（明暗 × 4 つの幅、タッチ、動きを減らす）× JS の状態で、3334 状態を並列なしで撮った。
- 計算済みスタイルの違いは 0 件
- 画素だけの違い 30 件（saikyo/vs/ の検索欄の右端・houou/players/ の推移の図）は描画の揺れ。全要素の計算値が同じで、効きが同じで文字列だけ違う CSS 同士でも、同じ場所・同じ大きさで出た（`## 経過`「撮り比べ」）

### 全件の表

行番号は着手時（d7f7eb4c4b）の style.css。理由の中の行番号も同じ。

#### 表A（SRV-51 の怪しい A、52 件）

| 行 | セレクタ | 宣言 | 結果 | 理由（残すときは効く状態） |
|---|---|---|---|---|
| 3184 | `.mj-race button:focus-visible, .mj-race a:focus-visible` | `outline: 2px solid var(--mj-race-ink)` | 消す | どの状態でも 5447 行の `:is(.mj-houou, .mj-houou-race) button:focus-visible` が勝つ（条件なし。race/・予想の部品はすべて .mj-houou-race の中、題名はすべて .mj-houou か .mj-houou-race の中） |
| 3190 | `.mj-race-title` | `height: var(--mj-race-ctl)` | 消す | どの状態でも 3502 行の `:is(.mj-houou, .mj-houou-race) .mj-race-title` が勝つ（条件なし。race/・予想の部品はすべて .mj-houou-race の中、題名はすべて .mj-houou か .mj-houou-race の中） |
| 3191 | `.mj-race-title` | `margin: 0 0 4px` | 消す | どの状態でも 5455 行の `:is(.mj-houou, .mj-houou-race) .mj-race-title` が勝つ（条件なし。race/・予想の部品はすべて .mj-houou-race の中、題名はすべて .mj-houou か .mj-houou-race の中） |
| 3192 | `.mj-race-title` | `border: 1px solid var(--mj-race-line)` | 消す | どの状態でも 5455 行の `:is(.mj-houou, .mj-houou-race) .mj-race-title` が勝つ（条件なし。race/・予想の部品はすべて .mj-houou-race の中、題名はすべて .mj-houou か .mj-houou-race の中） |
| 3194 | `.mj-race-title` | `white-space: nowrap` | 消す | どの状態でも 5455 行の `:is(.mj-houou, .mj-houou-race) .mj-race-title` が勝つ（条件なし。race/・予想の部品はすべて .mj-houou-race の中、題名はすべて .mj-houou か .mj-houou-race の中） |
| 3233 | `.mj-race-seg` | `margin-top: 4px` | 消す | どの状態でも 6504 行の `.mj-houou-race .mj-race-seg` が勝つ（条件なし。race/・予想の部品はすべて .mj-houou-race の中、題名はすべて .mj-houou か .mj-houou-race の中） |
| 3235 | `.mj-race-seg` | `background: var(--mj-race-soft)` | 消す | どの状態でも 6504 行の `.mj-houou-race .mj-race-seg` が勝つ（条件なし。race/・予想の部品はすべて .mj-houou-race の中、題名はすべて .mj-houou か .mj-houou-race の中） |
| 3236 | `.mj-race-seg` | `border-radius: 8px` | 消す | どの状態でも 6504 行の `.mj-houou-race .mj-race-seg` が勝つ（条件なし。race/・予想の部品はすべて .mj-houou-race の中、題名はすべて .mj-houou か .mj-houou-race の中） |
| 3240 | `.mj-race .mj-race-seg button` | `height: var(--mj-race-ctl)` | 消す | どの状態でも 3506 行の `:is(.mj-houou, .mj-houou-race) .mj-race-seg button` が勝つ（条件なし。race/・予想の部品はすべて .mj-houou-race の中、題名はすべて .mj-houou か .mj-houou-race の中） |
| 3242 | `.mj-race .mj-race-seg button` | `border-radius: 6px` | 消す | どの状態でも 6510 行の `.mj-houou-race .mj-race-seg button` が勝つ（条件なし。race/・予想の部品はすべて .mj-houou-race の中、題名はすべて .mj-houou か .mj-houou-race の中） |
| 3244 | `.mj-race .mj-race-seg button` | `font-size: var(--mj-race-l)` | 消す | どの状態でも 6510 行の `.mj-houou-race .mj-race-seg button` が勝つ（条件なし。race/・予想の部品はすべて .mj-houou-race の中、題名はすべて .mj-houou か .mj-houou-race の中） |
| 3245 | `.mj-race .mj-race-seg button` | `font-weight: 700` | 消す | どの状態でも 6510 行の `.mj-houou-race .mj-race-seg button` が勝つ（条件なし。race/・予想の部品はすべて .mj-houou-race の中、題名はすべて .mj-houou か .mj-houou-race の中） |
| 3246 | `.mj-race .mj-race-seg button` | `color: var(--mj-race-muted)` | 消す | どの状態でも 6510 行の `.mj-houou-race .mj-race-seg button` が勝つ（条件なし。race/・予想の部品はすべて .mj-houou-race の中、題名はすべて .mj-houou か .mj-houou-race の中） |
| 3247 | `.mj-race .mj-race-seg button` | `transition: transform 0.12s, background-color 0.15s, color 0.15s` | 消す | どの状態でも 6510 行の `.mj-houou-race .mj-race-seg button` が勝つ（条件なし。race/・予想の部品はすべて .mj-houou-race の中、題名はすべて .mj-houou か .mj-houou-race の中） |
| 3251 | `.mj-race-seg button:active` | `transform: scale(0.95)` | 消す | どの状態でも 6520 行の `.mj-houou-race .mj-race-seg button:active` が勝つ（条件なし。race/・予想の部品はすべて .mj-houou-race の中、題名はすべて .mj-houou か .mj-houou-race の中） |
| 3255 | `.mj-race .mj-race-seg button[aria-pressed="true"]` | `background: var(--mj-race-ink)` | 消す | どの状態でも 6524 行の `.mj-houou-race .mj-race-seg button[aria-pressed="true"]` が勝つ（条件なし。race/・予想の部品はすべて .mj-houou-race の中、題名はすべて .mj-houou か .mj-houou-race の中） |
| 3256 | `.mj-race .mj-race-seg button[aria-pressed="true"]` | `color: var(--mj-race-bg)` | 消す | どの状態でも 6524 行の `.mj-houou-race .mj-race-seg button[aria-pressed="true"]` が勝つ（条件なし。race/・予想の部品はすべて .mj-houou-race の中、題名はすべて .mj-houou か .mj-houou-race の中） |
| 3257 | `.mj-race .mj-race-seg button[aria-pressed="true"]` | `font-weight: 800` | 消す | どの状態でも 6524 行の `.mj-houou-race .mj-race-seg button[aria-pressed="true"]` が勝つ（条件なし。race/・予想の部品はすべて .mj-houou-race の中、題名はすべて .mj-houou か .mj-houou-race の中） |
| 3277 | `.mj-race .mj-race-nd` | `height: 28px` | 消す | どの状態でも 4416 行の `.mj-houou-race .mj-race-nd` が勝つ（条件なし。race/・予想の部品はすべて .mj-houou-race の中、題名はすべて .mj-houou か .mj-houou-race の中） |
| 3281 | `.mj-race .mj-race-nd` | `border-radius: 3px` | 消す | どの状態でも 6531 行の `.mj-houou-race .mj-race-nd` が勝つ（条件なし。race/・予想の部品はすべて .mj-houou-race の中、題名はすべて .mj-houou か .mj-houou-race の中） |
| 3282 | `.mj-race .mj-race-nd` | `background: var(--mj-race-line)` | 消す | どの状態でも 6531 行の `.mj-houou-race .mj-race-nd` が勝つ（条件なし。race/・予想の部品はすべて .mj-houou-race の中、題名はすべて .mj-houou か .mj-houou-race の中） |
| 3292 | `.mj-race-nd .fill` | `background: var(--mj-race-ink)` | 消す | どの状態でも 6536 行の `.mj-houou-race .mj-race-nd .fill` が勝つ（条件なし。race/・予想の部品はすべて .mj-houou-race の中、題名はすべて .mj-houou か .mj-houou-race の中） |
| 3293 | `.mj-race-nd .fill` | `color: var(--mj-race-bg)` | 消す | どの状態でも 6536 行の `.mj-houou-race .mj-race-nd .fill` が勝つ（条件なし。race/・予想の部品はすべて .mj-houou-race の中、題名はすべて .mj-houou か .mj-houou-race の中） |
| 3311 | `.mj-race-rk` | `width: 32px` | 消す | どの状態でも 4428 行の `.mj-houou-race .mj-race-rk` が勝つ（条件なし。race/・予想の部品はすべて .mj-houou-race の中、題名はすべて .mj-houou か .mj-houou-race の中） |
| 3314 | `.mj-race-rk` | `line-height: var(--mj-race-row)` | 消す | どの状態でも 4428 行の `.mj-houou-race .mj-race-rk` が勝つ（条件なし。race/・予想の部品はすべて .mj-houou-race の中、題名はすべて .mj-houou か .mj-houou-race の中） |
| 3325 | `.mj-race-row` | `left: 32px` | 消す | どの状態でも 4422 行の `.mj-houou-race .mj-race-row` が勝つ（条件なし。race/・予想の部品はすべて .mj-houou-race の中、題名はすべて .mj-houou か .mj-houou-race の中） |
| 3330 | `.mj-race-row` | `grid-template-columns: 28px minmax(0, 1fr) auto` | 消す | どの状態でも 4422 行の `.mj-houou-race .mj-race-row` が勝つ（条件なし。race/・予想の部品はすべて .mj-houou-race の中、題名はすべて .mj-houou か .mj-houou-race の中） |
| 3354 | `.mj-race-chip` | `width: 28px` | 消す | どの状態でも 4448 行の `.mj-houou-race .mj-race-chip` が勝つ（条件なし。race/・予想の部品はすべて .mj-houou-race の中、題名はすべて .mj-houou か .mj-houou-race の中） |
| 3355 | `.mj-race-chip` | `height: 28px` | 消す | どの状態でも 4448 行の `.mj-houou-race .mj-race-chip` が勝つ（条件なし。race/・予想の部品はすべて .mj-houou-race の中、題名はすべて .mj-houou か .mj-houou-race の中） |
| 3358 | `.mj-race-chip` | `color: #0b1526` | 消す | どの状態でも 6557 行の `.mj-houou-race .mj-race-chip`・6564 行の `.mj-houou-race .mj-race-chip.has-img` が勝つ（条件なし。race/・予想の部品はすべて .mj-houou-race の中、題名はすべて .mj-houou か .mj-houou-race の中） |
| 3359 | `.mj-race-chip` | `font-size: 11px` | 消す | どの状態でも 6557 行の `.mj-houou-race .mj-race-chip` が勝つ（条件なし。race/・予想の部品はすべて .mj-houou-race の中、題名はすべて .mj-houou か .mj-houou-race の中） |
| 3360 | `.mj-race-chip` | `font-weight: 700` | 消す | どの状態でも 6557 行の `.mj-houou-race .mj-race-chip` が勝つ（条件なし。race/・予想の部品はすべて .mj-houou-race の中、題名はすべて .mj-houou か .mj-houou-race の中） |
| 3370 | `.mj-race-name` | `overflow: hidden` | 消す | どの状態でも 4436 行の `.mj-houou-race .mj-race-name` が勝つ（条件なし。race/・予想の部品はすべて .mj-houou-race の中、題名はすべて .mj-houou か .mj-houou-race の中） |
| 3371 | `.mj-race-name` | `white-space: nowrap` | 消す | どの状態でも 4436 行の `.mj-houou-race .mj-race-name` が勝つ（条件なし。race/・予想の部品はすべて .mj-houou-race の中、題名はすべて .mj-houou か .mj-houou-race の中） |
| 3372 | `.mj-race-name` | `text-overflow: ellipsis` | 消す | どの状態でも 4436 行の `.mj-houou-race .mj-race-name` が勝つ（条件なし。race/・予想の部品はすべて .mj-houou-race の中、題名はすべて .mj-houou か .mj-houou-race の中） |
| 3373 | `.mj-race-name` | `font-size: var(--mj-race-m)` | 消す | どの状態でも 6547 行の `.mj-houou-race .mj-race-name` が勝つ（条件なし。race/・予想の部品はすべて .mj-houou-race の中、題名はすべて .mj-houou か .mj-houou-race の中） |
| 3374 | `.mj-race-name` | `font-weight: 500` | 消す | どの状態でも 6547 行の `.mj-houou-race .mj-race-name` が勝つ（条件なし。race/・予想の部品はすべて .mj-houou-race の中、題名はすべて .mj-houou か .mj-houou-race の中） |
| 3379 | `.mj-race-name small` | `display: none` | 残す | 効く: 名前に small（「第n節まで」）のある行で、その行が `.gone`（予想は `tr.is-out`）でない間。解析では wrcr/race/ の一時停止で当たった |
| 3391 | `.mj-race-pt` | `min-width: 4.6em` | 消す | どの状態でも 4444 行の `.mj-houou-race .mj-race-pt` が勝つ（条件なし。race/・予想の部品はすべて .mj-houou-race の中、題名はすべて .mj-houou か .mj-houou-race の中） |
| 3393 | `.mj-race-pt` | `font-size: var(--mj-race-m)` | 消す | どの状態でも 6552 行の `.mj-houou-race .mj-race-pt` が勝つ（条件なし。race/・予想の部品はすべて .mj-houou-race の中、題名はすべて .mj-houou か .mj-houou-race の中） |
| 3394 | `.mj-race-pt` | `font-weight: 700` | 消す | どの状態でも 6552 行の `.mj-houou-race .mj-race-pt` が勝つ（条件なし。race/・予想の部品はすべて .mj-houou-race の中、題名はすべて .mj-houou か .mj-houou-race の中） |
| 3407 | `.mj-race-band` | `font-size: var(--mj-race-m)` | 消す | どの状態でも 6568 行の `.mj-houou-race .mj-race-band` が勝つ（条件なし。race/・予想の部品はすべて .mj-houou-race の中、題名はすべて .mj-houou か .mj-houou-race の中） |
| 3408 | `.mj-race-band` | `font-weight: 800` | 消す | どの状態でも 6568 行の `.mj-houou-race .mj-race-band` が勝つ（条件なし。race/・予想の部品はすべて .mj-houou-race の中、題名はすべて .mj-houou か .mj-houou-race の中） |
| 3439 | `.mj-race .mj-race-play` | `position: absolute` | 消す | どの状態でも 6371 行の `.mj-houou-race .mj-houou-play-slot .mj-race-play` が勝つ（条件なし。再生ボタンは race/ の4ページとも題の行の .mj-houou-play-slot に入る〈league_race.js の playSlot〉。race/・予想の部品はすべて .mj-houou-race の中、題名はすべて .mj-houou か .mj-houou-race の中） |
| 3445 | `.mj-race .mj-race-play` | `width: 92px` | 消す | どの状態でも 6371 行の `.mj-houou-race .mj-houou-play-slot .mj-race-play` が勝つ（条件なし。再生ボタンは race/ の4ページとも題の行の .mj-houou-play-slot に入る〈league_race.js の playSlot〉。race/・予想の部品はすべて .mj-houou-race の中、題名はすべて .mj-houou か .mj-houou-race の中） |
| 3446 | `.mj-race .mj-race-play` | `height: 92px` | 消す | どの状態でも 6371 行の `.mj-houou-race .mj-houou-play-slot .mj-race-play` が勝つ（条件なし。再生ボタンは race/ の4ページとも題の行の .mj-houou-play-slot に入る〈league_race.js の playSlot〉。race/・予想の部品はすべて .mj-houou-race の中、題名はすべて .mj-houou か .mj-houou-race の中） |
| 3447 | `.mj-race .mj-race-play` | `margin: -46px 0 0 -46px` | 消す | どの状態でも 6371 行の `.mj-houou-race .mj-houou-play-slot .mj-race-play` が勝つ（条件なし。再生ボタンは race/ の4ページとも題の行の .mj-houou-play-slot に入る〈league_race.js の playSlot〉。race/・予想の部品はすべて .mj-houou-race の中、題名はすべて .mj-houou か .mj-houou-race の中） |
| 3450 | `.mj-race .mj-race-play` | `background: color-mix(in srgb, var(--mj-race-ink) 58%, transparent)` | 消す | どの状態でも 6371 行の `.mj-houou-race .mj-houou-play-slot .mj-race-play` が勝つ（条件なし。再生ボタンは race/ の4ページとも題の行の .mj-houou-play-slot に入る〈league_race.js の playSlot〉。race/・予想の部品はすべて .mj-houou-race の中、題名はすべて .mj-houou か .mj-houou-race の中） |
| 3451 | `.mj-race .mj-race-play` | `color: var(--mj-race-bg)` | 消す | どの状態でも 6371 行の `.mj-houou-race .mj-houou-play-slot .mj-race-play` が勝つ（条件なし。再生ボタンは race/ の4ページとも題の行の .mj-houou-play-slot に入る〈league_race.js の playSlot〉。race/・予想の部品はすべて .mj-houou-race の中、題名はすべて .mj-houou か .mj-houou-race の中） |
| 3453 | `.mj-race .mj-race-play` | `backdrop-filter: blur(3px)` | 消す | どの状態でも 6371 行の `.mj-houou-race .mj-houou-play-slot .mj-race-play` が勝つ（条件なし。再生ボタンは race/ の4ページとも題の行の .mj-houou-play-slot に入る〈league_race.js の playSlot〉。race/・予想の部品はすべて .mj-houou-race の中、題名はすべて .mj-houou か .mj-houou-race の中） |
| 3454 | `.mj-race .mj-race-play` | `transition: opacity 0.25s, transform 0.25s` | 消す | どの状態でも 6371 行の `.mj-houou-race .mj-houou-play-slot .mj-race-play` が勝つ（条件なし。再生ボタンは race/ の4ページとも題の行の .mj-houou-play-slot に入る〈league_race.js の playSlot〉。race/・予想の部品はすべて .mj-houou-race の中、題名はすべて .mj-houou か .mj-houou-race の中） |
| 3458 | `.mj-race-play:active` | `transform: scale(0.92)` | 消す | どの状態でも 6383 行の `.mj-houou-race .mj-houou-play-slot .mj-race-play:active` が勝つ（条件なし。再生ボタンは race/ の4ページとも題の行の .mj-houou-play-slot に入る〈league_race.js の playSlot〉。race/・予想の部品はすべて .mj-houou-race の中、題名はすべて .mj-houou か .mj-houou-race の中） |

#### 表B（SRV-51 の怪しい B、6 件。規則ごと）

| 行 | セレクタ | 宣言 | 結果 | 理由（残すときは効く状態） |
|---|---|---|---|---|
| 3345 | `.mj-race-row.rise` | （2 宣言） | 残す | 効く: 再生中に順位が上がった行（0.48 秒） |
| 3365 | `.mj-race-chip.has-img` | （1 宣言） | 残す | 判定の誤り（レビューで判明）: 当たるが、どの状態でも 6557 行の `.mj-houou-race .mj-race-chip`（同じ詳細度で後ろ）と 6564 行の `.mj-houou-race .mj-race-chip.has-img` が勝ち、効かない。解析で「当たるか」だけを見て残した。宣言は今回は変えず、次の回で消す |
| 3423 | `.mj-race-table:not(.bands) .mj-race-band.up` | （1 宣言） | 残す | 効く: 再生・もう一度見るを押した瞬間（reset() の後の offsetWidth で、帯のすべりこむ始点 translateX(-102%) が決まる。押して 0〜250ms で -375〜-26px を実測） |
| 3427 | `.mj-race-table:not(.bands) .mj-race-band.down` | （1 宣言） | 残す | 効く: 同上（降級の帯の始点 translateX(102%)） |
| 3432 | `.mj-race-table.snap, .mj-race-table.snap *` | （1 宣言） | 残す | 効く: もう一度見るを押した瞬間（reset の間の transition を止める） |
| 3461 | `.mj-race-play.hide` | （3 宣言） | 残す | 描画・操作には効かない: 再生ボタンはいつも .mj-houou-play-slot の中にあり、`.hide` のときは 6397 行の `.mj-houou-play-slot .mj-race-play.hide`（visibility: hidden・opacity: 1・transform: none）が当たる。`opacity`・`transform` はいつも負け、`pointer-events: none` はカスケードでは勝つ（再生中）が visibility: hidden の要素は押せないので働かない。pointer-events は消すと計算値が変わるので今回は残す（3宣言とも次の回の候補） |

#### 表E（SRV-53 の別件: 土台の .mj-race-title の残りの宣言）

| 行 | セレクタ | 宣言 | 結果 | 理由（残すときは効く状態） |
|---|---|---|---|---|
| 3193 | `.mj-race-title` | `border-radius: 8px` | 残す | 効く: すべての .mj-race-title で勝つ（houou/ 版は角丸を決め直さない）。枠・地が無いので描画には出ないが、消すと計算済みスタイルの値が変わる |

#### 表C（#734 から入れた持ち越し）

| 行 | セレクタ | 宣言 | 結果 | 理由（残すときは効く状態） |
|---|---|---|---|---|
| 3679 | `.mj-houou-player-photo` | `background: var(--mj-race-soft)` | 消す | どの状態でも同じセレクタの後ろの 5674 行の規則（5678 `background: var(--mj-n-avatar)`、条件なし）が勝つ（SRV-55 の判定の誤りで残したもの） |
| 3487 | `.mj-houou` | `--mj-houou-l: 1.875rem` | 残す | 使う所が無い変数（var() の参照が CSS・JS・HTML に無い）。描画には効かないが、消すと計算済みスタイルの値が変わり、撮り比べの止まる条件（計算済みスタイルの違い）に当たる。今回は消さず判断待ち |
| 3488 | `.mj-houou` | `--mj-houou-m: 1.25rem` | 残す | 同上。描画には効かないが、消すと計算済みスタイルの値が変わり、撮り比べの止まる条件（計算済みスタイルの違い）に当たる。今回は消さず判断待ち |
| 3489 | `.mj-houou` | `--mj-houou-s: 0.9375rem` | 残す | 同上。描画には効かないが、消すと計算済みスタイルの値が変わり、撮り比べの止まる条件（計算済みスタイルの違い）に当たる。今回は消さず判断待ち |
| 5435 | `.mj-race.mj-houou-players` | `--mj-houou-shadow-pressed: none` | 残す | 同上。描画には効かないが、消すと計算済みスタイルの値が変わり、撮り比べの止まる条件（計算済みスタイルの違い）に当たる。今回は消さず判断待ち |
| 3528 | `.mj-houou-menu` | `gap: 10px` | 残す | 効かない: .mj-houou-menu はいつも display: block か none（段組なし。6 条件で実測）。描画には効かないが、消すと計算済みスタイルの値が変わり、撮り比べの止まる条件（計算済みスタイルの違い）に当たる。今回は消さず判断待ち |
| 3706 | `.mj-houou-section-bar.is-tabs .mj-houou-seg-btn` | `flex: 1 1 0` | 残す | 効かない: 親（.mj-houou-seg）がいつも grid で、flex は効かない（6 条件で実測）。描画には効かないが、消すと計算済みスタイルの値が変わり、撮り比べの止まる条件（計算済みスタイルの違い）に当たる。今回は消さず判断待ち |
| 3822 | `.mj-houou-term-left, .mj-houou-term-after` | `flex: 1 1 0` | 残す | 効かない: 要素がいつも display: contents（6 条件で実測）。描画には効かないが、消すと計算済みスタイルの値が変わり、撮り比べの止まる条件（計算済みスタイルの違い）に当たる。今回は消さず判断待ち |
| 3823 | `.mj-houou-term-left, .mj-houou-term-after` | `align-items: center` | 残す | 同上。描画には効かないが、消すと計算済みスタイルの値が変わり、撮り比べの止まる条件（計算済みスタイルの違い）に当たる。今回は消さず判断待ち |
| 3824 | `.mj-houou-term-left, .mj-houou-term-after` | `min-width: max-content` | 残す | 同上。描画には効かないが、消すと計算済みスタイルの値が変わり、撮り比べの止まる条件（計算済みスタイルの違い）に当たる。今回は消さず判断待ち |
| 3747 | `.mj-houou-term-bar` | `padding: 8px clamp(6px, calc(6px + (100vw - 375px) * 0.2), 16px)` | 消す | 左右だけ消す（`padding-block: 8px` に書き換え）。左右は同じセレクタの後ろの 5784 行の `padding-inline`（条件なし）がいつも勝つ。上下は効くので残す |
| 3537 | `.mj-houou .mj-houou-card:nth-child(2)` | `animation-delay: 0.06s` | 残す | 効かない: .mj-houou .mj-houou-card の animation が none（5513 行、6 条件で実測）。描画には効かないが、消すと計算済みスタイルの値が変わり、撮り比べの止まる条件（計算済みスタイルの違い）に当たる。今回は消さず判断待ち |
| 3538 | `.mj-houou .mj-houou-card:nth-child(3)` | `animation-delay: 0.12s` | 残す | 同上。描画には効かないが、消すと計算済みスタイルの値が変わり、撮り比べの止まる条件（計算済みスタイルの違い）に当たる。今回は消さず判断待ち |
| 3539 | `.mj-houou .mj-houou-card:nth-child(4)` | `animation-delay: 0.18s` | 残す | 同上。描画には効かないが、消すと計算済みスタイルの値が変わり、撮り比べの止まる条件（計算済みスタイルの違い）に当たる。今回は消さず判断待ち |
| 3541 | `@keyframes mj-houou-rise` | （規則ごと） | 消す | 参照が無い（animation の名前に使う所が CSS・JS に無い）。消しても計算値は変わらない |
| 3966 | `@keyframes mj-houou-reveal` | （規則ごと） | 消す | 同上 |

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 303a5496）: https://github.com/retroeater/mj-logs/tree/main/guide/303a5496

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/303a5496/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/303a5496/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/303a5496/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/303a5496/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/303a5496/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/303a5496/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/a06857d1.md
