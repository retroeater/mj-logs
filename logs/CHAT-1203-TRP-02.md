# CHAT-1203-TRP-02

- 着手日時: 2026-12-03
- 対象issue: #236
- ブランチ: work/1203-trp
- 着手時HEAD: 31dce9b50

## 指示

【Claude作成】Claude Code 向け指示：title/ の「最近見た選手」に node の検査を足し、キー操作を最強戦にそろえて、プレビューで止まる Chat-Ref: CHAT-1203-TRP-02 マージ: 判断待ちで止まる 貼る時機: CHAT-1203-TRP-01 の判断待ちの後（済み） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1203-trp の push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。未マージの work/1203-trp を続けて使う（TRP-01 の続きのため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」） 取り込みの衝突: 両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1203-TRP-01（判断待ち）の「判断が必要なこと」への平野さんの回答を反映する。履歴の動きを node から確かめる検査を足し、キー操作を最強戦の「最近見た選手」にそろえて、プレビューまで作って止まる。
決定（2026-12-03、平野さん）

* 「最近見た選手」の名前を押したときも、その選手を履歴の先頭へ移す（今のまま）。TRP-01 の決定「写真カードを開き、期の一覧を出したときだけ」は「写真カードを開いたとき、または最近見た選手から開いたとき」と読む
* 履歴の行が `search.json` を読み終えてから入り、下の写真カードが後からずれるのは受け入れる（今のまま。場所を先に空けない）
* 履歴の分岐（重複・別名・上限・自動の展開で入れない）を node から確かめる検査を足す。そのために `assets/title.js` の形を変えてよい
* キー操作は最強戦の「最近見た選手」にそろえる（矢印キーで選ぶ・Delete で消すなど、最強戦にある操作）
* 行の右端は出場した最後の年（「2026年」の形）のまま（最強戦の「2025年度」にはそろえない）
* マージはプレビューを見てから決める

前提（チャット側。平野さんの決定ではない）

* チャット側が 2026-12-03 に作業ブランチの別名のプレビュー（769306f4d）を PC の Chrome で見た: 写真カードを開くと履歴に入り、1人に絞れて自動で開いたときは入らない。履歴の名前を押すとその名前で検索し写真カードと期の一覧が開く。今の検索データに無い名前は出ない。崩れは見ていない（360px 幅・明るい配色・実機は見ていない）
* 最強戦のキー操作の作り（`assets/saikyo.js` の該当の関数と行番号、検索欄を候補の部品〈combobox など〉にしているか）は Code が実物で確かめる（要確認）。title/ の検索欄にそのまま写せない所は、合わせ方と理由をログに書く
* node の検査の置き場所・回し方は既存のテスト（最強戦・league.js の JS の検査があればそれ）に合わせる（要確認）
* 769306f4d は TRP-01 でレビューを受けていない。今回の変更とまとめてレビューする

手順

1. TRP-01 のログの `## 報告` の状態の末尾に `/ 続き: CHAT-1203-TRP-02` を足す。確かめて `## 経過` に書く（食い違えば止まる）: 上の前提の各項／`git branch -r --no-merged origin/cloudflare` の各ブランチが、この指示で変えるファイルの同じ関数・節を変えていないか
2. 決定のとおり作る（検査を足し、キー操作をそろえる）。テストを回し、docs/notes/self-review.md のとおりレビューする（769306f4d を含む）。作業ブランチに push してプレビューを用意し、キー操作（矢印キー・Enter・Delete・Esc・Tab）と、TRP-01 で確かめた端のデータの見え方が変わっていないことを `## 経過` に書く
3. docs を直す: docs/notes/title-pages.md「検索」の今回の節と、docs/decisions/title.md の TRP-01 の節に続けて上の決定を足す（追記先の今の内容を読み、矛盾して判断が要るときだけ止まる。同じ趣旨の記述は置き換え・拡張してよい）。#236 に着手中のコメント（本文・状態・ラベルは変えない）

止まる条件

* 手順1の前提が実物と食い違う、#236 が Closed、他セッションの着手中コメントがある
* 未マージの work/ ブランチが変えるファイルの同じ行・関数・節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
* 差分（TRP-01 からの増分）が次の範囲を超える: `assets/title.js`、title/ の CSS、title/ を生成するスクリプト、テストとテストを回す設定、生成物の title/ のページ、docs/notes/title-pages.md、docs/decisions/title.md、ログ。生成物の差分は、入口の検索の部品と title/ の JS・CSS の読み込みの版の値で説明できるものだけ（ほかのページ・シートの変化による差分が出たら一覧を書いて止まる）。`assets/league.js`・`assets/saikyo.js`・docs/new-page-checklist.md は変えない
* スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる
* テストが落ちる（今回の変更で落ちると分かっているテストは直してよい）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（確認用 URL は最終報告の「確認用:」の行。ログには書かない）
* マージは冒頭の「マージ:」の行のとおり（プレビューで止まる）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1203-TRP-02.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: `CHAT-1203-TRP-02` のコミットはどのブランチにも無い。CLAUDE.md は TRP-01 の着手時から変わっていない（`HEAD..origin/cloudflare -- CLAUDE.md` が0件）。識別子 TRP は TRP-01 で使ったもの（続き）
- 作業ブランチ: ローカル・リモートとも `work/1203-trp` が 31dce9b50 で一致。`git merge-base --is-ancestor origin/cloudflare HEAD` は真（origin/cloudflare 00c214b7e は TRP-01 の着手時から進んでいない）ので取り込みなし
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は欠けていない（指示文は改行が詰まった1段落で貼られた。そのまま写した）
- 0. 「指示」欄の末尾は指示文の最後の行と一致

### 手順1の確かめ

- #236: Open。最後のコメントは TRP-01 の判断待ち（03:45）と PRP の判断待ち（03:59、`work/1101-prp-pub`、pro/）。他セッションの着手中は無い。TRP-01 のログの状態に「/ 続き: CHAT-1203-TRP-02」を足した（0f8ca0ab3）
- #236 の着手中のコメントは、コードを書き始めた後（3c81926a0 の push の後）に書いた（CLAUDE.md「issueの着手ルール」の「コードを触る前に」に遅れた。他セッションの着手中が無いことは着手時に確かめていた）
- 前提「チャット側がプレビューを見た」: チャット側の確かめなので、ここでは確かめられない（食い違う実物は無い）
- 前提「最強戦のキー操作の作り」: `assets/saikyo.js` の個人成績の節。検索欄は候補の部品（`generate_houou_pages.py` の検索欄 427行: `role="combobox" aria-controls="houou_suggest" aria-autocomplete="list" aria-expanded="false"`）、一覧は `role="listbox"`。
  `optionItem()` 791行（行が `role="option"`・`aria-selected`、mousedown で preventDefault して欄のフォーカスを保つ、行全体の click で選ぶ）、✕ は `tabIndex = -1`（828行）・mousedown の preventDefault・click で `remove()`。
  `setActive()` 877行（`(i + 件数) % 件数`、`aria-activedescendant`）、欄の keydown 1063行（↓↑ で選ぶ・Esc は固定表示でなければ閉じる・Delete で選んだ履歴を消す・Enter は選んだ行か1件だけならそれ）、focus 1058行・blur 1086行（欄が空なら出し直す）
- 前提「node の検査の置き場所」: JS の node の検査は `scripts/tests/test_pro_js.py`（`assets/pro.js` の末尾の `if (typeof module !== 'undefined') { module.exports = … }` を `node -e` で require）と、`test_houou_pages.py` の `run_league_js()`（league.js、仮の document）。最強戦（saikyo.js）の JS の検査は無い。`python3 -m unittest discover -s scripts/tests` で回る（CI と同じ）
- 前提「769306f4d はレビューを受けていない」: そのとおり。今回の1回目のレビューに含めた（下）
- 未マージの `work/`: `origin/work/1101-prp-pub`・`origin/work/1203-prp-yt` が `style.css`（pro/ の `.mj-pro-recent-link` などの新しい規則。`.mj-title-recent`・`.mj-houou-suggest-*` の既存の規則は変えていない）・`scripts/tests/test_title_years.py`（`period_body()`・`member_link()` の引数の行）・`scripts/generate_title_pages.py`・`docs/notes/title-pages.md`（TRP-01 で書いたとおり期ページの行き先）を変える。この指示が変える関数・節・規則とは別の箇所なので止まらない

### 手順2: 作ったもの（3c81926a0・9244243f7、生成物 8f0620471）

- `assets/title.js`: 履歴の扱いを DOM を使わない関数にして先頭に出した（`parseRecent()`・`recentNames()`・`addRecent()`・`removeRecent()`・`openTarget()`・`stepActive()`・`RECENT_MAX`）。`pro.js` と同じ形で、node のときだけ `module.exports`。
  ページの中の `readRecent()`・`remember()`・`forget()`・`showRecent()`・`applyFilter()` はこれらを呼ぶ
- キー操作を最強戦の個人成績にそろえた: 検索欄を `role="combobox"`（`aria-controls="title_recent"`・`aria-autocomplete="list"`・`aria-expanded`）、一覧を `role="listbox"`、行を `role="option"` にし、行全体を押せる（TRP-01 の行の中のボタン `.mj-title-recent-pick` はやめた）。
  ↓↑ で選び（`aria-activedescendant`、式は最強戦の `setActive()` と同じ）、Enter で開く（選んでいなくて1件だけならその1件）、Delete で選んだ行を消す。✕ は `tabIndex=-1` と mousedown の preventDefault（TRP-01 の ✕ の後のフォーカスの移し〈769306f4d〉は無くなった。最強戦と同じ）。欄を出たら選択を戻す（blur）。
  合わせ方を変えた所: Esc は最強戦では「固定表示でなければ一覧を閉じる」で、検索欄が空のときは何もしない。title/ は今までの Esc（欄を空にしてフォーカスを外す）のまま（検索欄が空のときは一覧はそのまま出ている）。
  `aria-controls` は `title_results`（写真カードの結果）から `title_recent` に替えた（combobox が指すのは一覧のため）
- `style.css`: `.mj-title-recent-pick` と行のカーソルの規則を消した（行は最強戦と同じ `.mj-houou-suggest-item` の指定のまま）
- `scripts/generate_title_pages.py`: 検索欄と一覧の属性だけ（上）
- テスト: `scripts/tests/test_title_js.py`（新規、13件。壊れた値・名前でない要素、別名で現在名に直して重複を除く、データにいない名前を落とす、上限5件、先頭に入れる・改名前の名前も消す、該当1人の自動の展開は開くが入れない・2人以上は開かない・最近見た選手からはその人を開いて入れる、↑↓ の位置）。
  変更前の title.js（769306f4d）で回すと13件とも失敗する（`module.exports` が無い）。`test_title_years.py` に検索欄の combobox と一覧の listbox の確かめを足した。
  `python3 -m unittest discover -s scripts/tests`: 2461件 OK（9244243f7 の後も OK）。
  node で確かめていないこと: 写真カードを押したときに入れる1行（`buildPlayer()` の click）と、`openTarget()` の `remember` を見て入れる1行、キー操作の状態（下の Playwright で確かめた）
- 生成: 起動の前に実行中・待ちの実行を見た（1回目の前は無し、2回目の前はこのブランチの「公開対象の検査」だけで、シートを読み書きしない）。
  dry_run（run 47036112112、compare_ref `origin/cloudflare`）の注釈は「compare: 差分あり 1 件 / title/index.html (2 行)」。本実行（run 47036295006）のコミット 8f0620471 は `title/index.html` の1ファイル1行（検索欄の属性と一覧の `role="listbox"`）。ほかのページ・シートの変化による差分は無かった

### 1回目のレビュー（769306f4d と 3c81926a0、新しい文脈のサブエージェント）

| 指摘 | 扱い |
|---|---|
| 要修正: 入力から 120ms の間は一覧が残り、貼り付け・1字の直後の Enter で履歴の1件が開いて記録される（↓→Enter も） | 直した（9244243f7。入力を受けた時点で `showRecent()` を呼んで一覧を消す。最強戦は入力ですぐ描き直す）。「佐藤」を貼って直後に Enter で、欄は「佐藤」のまま・履歴は変わらないことを Playwright で確認 |
| 欄を出ても ↓ の選択（`aria-selected`・`aria-activedescendant`）が残り、戻って Enter で古い選択が開く | 直した（9244243f7。blur で欄が空なら `showRecent()`。最強戦の blur と同じ）。↓↓ → Tab で選択が消え、戻って Enter で何も開かないことを確認 |
| ✕ の後のフォーカスの移し（769306f4d）が無くなった。スクリーンリーダーで ✕ にフォーカスが付くと消した後に body に落ちる | 意図どおり（最強戦と同じ形にした。Tab では ✕ に止まらない） |
| 検索欄が常に combobox で、写真カードの結果を出している間も「コンボボックス、折りたたみ」と読まれる。`aria-controls` が結果の領域を指さなくなった | 判断が必要なこと（最強戦は欄が本当に候補の部品。title/ だけの食い違い） |
| `role="option"` の中に ✕ のボタンがある（axe の nested-interactive）。行の読み上げ名が長い | 意図どおり（最強戦と同じ形。記録だけ） |
| `stepActive()` の `delta` をページで使っていない | 直した（9244243f7、`stepActive(i, count)`） |
| node の検査が DOM 側の決まり（写真カードの click で入れる・`remember` を見る1行）とキー操作を見ていない | 上の「node で確かめていないこと」に書いた。Playwright で確かめた |

### 2回目のレビュー（9244243f7 の差分だけ。要修正なし、提案3件）

| 指摘 | 扱い |
|---|---|
| 入力のたびに `showRecent()` を呼ぶので、欄を空にした直後に一覧が先に出て古い結果を押し下げ、120ms 後にもう一度動く。その間の ↓ の選択も消える | 直した（b6d4d8758。入力では隠すときだけ描き直し、出すのは 120ms 後の `applyFilter()` に任せる） |
| blur の条件 `!filterInput.value` が、空白だけの欄（一覧は出る）で選択を戻さない | 直した（b6d4d8758。blur では条件なしで `showRecent()`。文字があるときは一覧が空なので害は無い） |
| `test_title_js.py` の `if __name__` の前の空行が1行（PEP 8 は2行） | 直した（b6d4d8758） |

b6d4d8758 は2回目のレビューの後の直しで、レビューを受けていない（docs/notes/self-review.md「収束」）。直した後も下の確かめを回し直した。

### キー操作と端のデータの確かめ（Playwright、幅 390px・360px、b6d4d8758。ローカルの http.server とプレビューの両方）

キー操作:

| 操作 | 見え方 |
|---|---|
| ↓↓ | 2行目が選ばれ（`aria-selected`）、検索欄の `aria-activedescendant` が `title_recent_1` |
| ↑ | 1行目へ（最強戦と同じ式で、選択なしから ↑ は最後から2つ目） |
| Delete | 選んだ行（1行目）が消え、選択は戻る。フォーカスは検索欄のまま |
| Enter | 選んだ行の名前で検索し、その写真カードを開き、先頭へ移す。選んでいなくて1件だけのときはその1件を開く。2件以上で選んでいなければ何もしない |
| Esc | 欄を空にしてフォーカスを外し、一覧が出る（今までの title/ の Esc のまま） |
| Tab | 検索欄から一覧と ✕ を飛ばして入口の写真カードへ。↓ で選んだ後に Tab で出ると選択が戻る |
| 文字を打った直後の Enter | 「佐藤」を貼って直後に Enter で、欄は「佐藤」のまま、履歴は変わらない |
| 行・✕ をマウスで押す | 行: その選手を開いて先頭へ。✕: その行だけ消え、フォーカスは検索欄のまま |
| 写真カード・自動の展開・`?q=` | 写真カードを押すと入る。「荒正義」で1人に絞れて自動で開いたとき・`?q=白鳥翔` では入らない |

端のデータ（TRP-01 から変わっていない）:

| 場合 | 見え方 |
|---|---|
| いちばん長い名前 | 「西嶋ゆかり（北関東・28期）」「かしのなぎ（東京・40期）」「末続ヒロトシ（東京・22期）」は所属・期が2行目に折り返す（行の高さ 60〜61px。TRP-01 は行の中のボタンの負の余白で 48〜49px だったが、今は最強戦と同じ行の形）。横のはみ出し無し（scrollWidth 390・360） |
| 出場した期がいちばん多い選手 | 荒正義（33期）は1行。開くと期の一覧 33件 |
| 連盟の外の選手 | Valentin Courtois は表記なし・頭の1字「V」の丸・「2022年」 |
| 別名（改名） | 「樫野凪」→「かしのなぎ（東京・40期）」 |
| 今の検索データに無い名前・壊れた値 | 「存在しない人」は出ない。`{broken`・`{"a":1}` は何も出さず、`aria-expanded` は false、エラー 0件 |
| 履歴が5件を超えたとき | 7件入れても5件（上限は最強戦と同じ5） |

### プレビュー

- b6d4d8758 の「Workers Builds: mj」は success。作業ブランチの別名のプレビューが `assets/title.js`・`style.css`・`title/search.json`・`title/index.html` で手元と同じ内容（sha1 一致）を返した。上のキー操作と端のデータをプレビューでも回し、同じ結果（ページのエラー 0件）

## 報告

- 状態: 判断待ち / 続き: CHAT-1203-TRP-03
- ブランチ: work/1203-trp
- ログ: https://github.com/retroeater/mj/blob/work/1203-trp/docs/logs/CHAT-1203-TRP-02.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1203-trp
- 確認用URL: プレビューあり（URL は最終報告）。確認したページは title/（入口）。この版で見える印: 写真カードを開いた後に検索欄を空にして ↓ を押すと、最近見た選手の1行目の地が灰色になる（TRP-01 の版では ↓ で何も起きない）
- マージ: 未（平野さんの判断待ち。プレビューを見てから決める）
- issue: #236
- 判断が必要なこと:
  - マージするか（プレビューを見てから。TRP-01 と TRP-02 の変更をまとめて入れる）
  - 検索欄を常に `role="combobox"`（`aria-controls="title_recent"`）にした。写真カードの結果を出している間も読み上げは「コンボボックス」で、欄と結果の領域（`title_results`）の結び付きは無くなった（最強戦は欄が本当に候補の部品なので、この食い違いは title/ だけ）。このままでよいか
  - ↑ を選択なしから押すと最後から2つ目が選ばれる（最強戦の `setActive()` と同じ式を写した。最強戦も同じ動き）
  - b6d4d8758（入力・blur のときの描き直しの直し）は2回目のレビューの後の直しで、レビューを受けていない
- 未確認の項目: 実機（iPhone の Safari・Android の Chrome）での見え方とタップ、日本語入力（IME）の変換中の矢印キー・Enter、スクリーンリーダーでの読み上げ
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj c1c789a3）: https://github.com/retroeater/mj-logs/tree/main/guide/c1c789a3

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/c1c789a3/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/c1c789a3/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/c1c789a3/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/c1c789a3/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/c1c789a3/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/c1c789a3/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/ddadbcc6.md
