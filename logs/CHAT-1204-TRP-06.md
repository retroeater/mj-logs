# CHAT-1204-TRP-06

- 着手日時: 2026-12-04
- 対象issue: #706
- ブランチ: work/1203-trp
- 着手時HEAD: 45fff36b6

## 指示

【Claude作成】Claude Code 向け指示：saikyo/vs/ の欄の動きの提案4件（TRP-05 のレビュー）を直し、プレビューで止まる（#706 の続き）
Chat-Ref: CHAT-1204-TRP-06
マージ: 判断待ちで止まる
貼る時機: CHAT-1203-TRP-05 の判断待ちの後（済み）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1203-trp の push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。未マージの work/1203-trp を続けて使う（TRP-04・05 の続きのため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）
取り込みの衝突: 両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。生成物と docs/decisions・docs/logs の末尾の追記どうしは docs/notes/branch-operations.md「生成物を含む作業ブランチを取り込む・マージするとき」のとおり。それ以外の衝突は解かずに止まる

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1203-TRP-05 のログ（`## 経過` のレビューの表）にある 0b63ac33c のレビューの提案1〜4を、マージの前にこのブランチで直す。プレビューで止まる。

### 決定（2026-12-04、平野さん）
- TRP-05 のレビューの提案1〜4をすべて、マージの前にこのブランチで直す（2・3 は TRP-04 より前からある不具合だが、別 issue にせず今回まとめて直す）
- iPhone の Safari で title/ のプレビュー（TRP-05 の版）を開き直したところ、✕ は欄の中に出た（前回出なかったのは古い版を表示していたため）。WebKit 向けの守りの規則は足さない
- マージはプレビューを見てから決める（TRP-04 の決定のまま）

### 前提（チャット側。平野さんの決定ではない）
- 提案の中身は TRP-05 のログの表のとおり（チャット側の要約: 1 = iPhone で ✕ を押してずらして離した後、欄の外へ出てから欄をタップすると、タップの途中でカードが元の選手に戻ることがある。2 = 候補の pointerdown で立てる `choosing` を下ろす処理が無く、候補の一覧の上からスクロールする・「該当する選手はいません」をタップすると、以後は欄を出てもカードが戻らない。3 = `clearing` が左右を区別せず、左の「変更」の後に右の ✕ を押すと左のカードが空の欄のまま残る。4 = `簡略化:` のコメントの壊れたときの確かめ方に「✕ の上で押し始めてずらして離す → 外を押す」が無い）。直し方はログの提案を元に Code が決める
- 仕様「候補を選ばずに欄を出たら、元の選手のカードに戻す」は変えない
- 実機（iPhone）で起きるか分からない動き（提案1）は、Chromium のタッチのエミュレーションで再現できる形で確かめ、できない所はログに書く

## 手順
1. TRP-05 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1204-TRP-06` を足す。提案1〜4の該当の関数と行番号を確かめて `## 経過` に書く。`git branch -r --no-merged origin/cloudflare` の各ブランチが、この指示で変えるファイルの同じ行・関数・節を変えていないか確かめる
2. 提案1〜4を直す。提案2・3の場面と、TRP-04・05 で確かめた場面（✕ で空になる・「変更」の後の ✕・選ばずに欄を出たら戻る）を、左右の欄それぞれで確かめ、表にして `## 経過` に書く。node の検査を回せる形なら足す。テストを回し、docs/notes/self-review.md のとおりレビューする。push してプレビューを用意する
3. docs: saikyo/vs/ の欄の動きを説明する docs/notes/ の該当の節（実物で探す）を、直した動きに合わせる（追記先の今の内容を読み、矛盾して判断が要るときだけ止まる）。docs/decisions/ の該当の分野に上の決定を足す。#706 に着手中のコメント（本文・状態・ラベルは変えない）

## 止まる条件
- 直すのに仕様「候補を選ばずに欄を出たら、元の選手のカードに戻す」を変える必要がある
- 未マージの work/ ブランチが変えるファイルの同じ行・関数・節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
- 差分（TRP-05 からの増分）が、saikyo/vs/ の JS・CSS・HTML（生成スクリプトとテンプレート）、テスト、生成物の saikyo/vs/（読み込みの版の値だけが変わるほかのページは許す）、上の docs、ログの範囲を超える。`scripts/generate_ask_data.py` は変えない
- スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる
- テストが落ちる（今回の変更で落ちると分かっているテストは直してよい）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（確認用 URL は最終報告の「確認用:」の行。ログには書かない）
- マージは冒頭の「マージ:」の行のとおり（プレビューで止まる）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1204-TRP-06.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: `CHAT-1204-TRP-06` のコミットはどのブランチにも無い。`TRP` は TRP-01〜05 と同じ系列。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は欠けていない
- 作業ブランチ: ローカル・リモートとも `work/1203-trp` が 45fff36b6 で一致（未マージ）。origin/cloudflare は祖先でなく、1コミット進んでいる（取り込む）
- 0. 「指示」欄の末尾は指示文の最後の行と一致
- 手順1: TRP-05 のログの状態に ` / 続き: CHAT-1204-TRP-06` を足した（このログ先行の push に同梱）
- #706 に着手中のコメント（ログ先行の push の直後。本文・状態・ラベルは変えていない）
- 取り込み: `origin/cloudflare` を merge（b4fc99f6d、1コミット〈PRP-55 のログと docs/decisions/pros.md〉、衝突なし）

### 提案1〜4の場所（直す前、45fff36b6 の `assets/saikyo.js`）

| 提案 | 関数・行 |
|---|---|
| 1. iPhone で、`clearing` が残ったまま欄の外へ出た後に欄をタップすると、タップの途中で戻る | `endClearing()`（615〜621 行。pointerdown の capture で `clearing` を下ろし、すぐに `leaveIfOutside()`〈626〜635 行、setTimeout 0〉で見直す） |
| 2. `choosing` を下ろす処理が無い | `let choosing`（606 行）と候補の pointerdown（608〜610 行）。下ろすのは無く、`leaveIfOutside()` の判定で `choosing` があると戻さない |
| 3. `clearing` が左右を区別しない | `let clearing = false`（614 行）、消すボタンの pointerdown の `clearing = true`（663 行）。`leaveIfOutside()` は `activeSide` の側だけを見る（629〜633 行） |
| 4. `簡略化:` のコメントの確かめ方 | 625 行 |

### 未マージの work/ ブランチ

`git branch -r --no-merged origin/cloudflare` の11本（`work/1203-trp` を除く）で、`git diff --name-only origin/cloudflare...<ブランチ>` に `assets/saikyo.js`・`scripts/tests/test_saikyo_vs.py`・`docs/notes/saikyo-page-design.md`・`docs/decisions/design-renewal.md` を含むものは0本。同じ行の重なりは無い。

### 直し方（a23aba5bf・f598b08ee）

- 戻すかの判定を、トップレベルの純粋関数 `vsLeavesField(side, at, activeSide, choosing, clearing)` に切り出した（`at` はフォーカスのある所: その側の欄か消すボタンなら `'left'`・`'right'`、候補なら `'suggest'`、ほかは `''`）。`leaveIfOutside()` は左右それぞれで判定し、`restoreCard()` を呼ぶ（開いていない側では何もしない）
- 3: `clearing` を押している側（`'left'`・`'right'`・`''`）にした。もう片方の消すボタンを押したときも、元の側は戻す。`restoreCard()` は、今の側（`activeSide`）のときだけ候補を隠す（もう片方の欄へ移ったときに、その側の候補を消さないため）
- 2: `choosing` も `clearing` と同じく、次の pointerdown・pointercancel・keydown で下ろして見直す（`endClearing()` を `endPress()` にした）
- 1: `endPress()` は、pointerdown の先が今の側の欄・消すボタン・候補なら見直さず、続く focus・blur に任せる（判定は `vsLeavesField()` を使う）
- 1回目のレビューの後: 欄に触れた指がスクロールに変わる場合は focus・blur が来ないので、pointercancel では印が無くても見直す（f598b08ee）
- 4: `簡略化:` のコメントを、検査のある判定と検査の無いつなぎに分けて書き直し、壊れたときの確かめ方に「✕ の上で押し始めてずらして離す → 外を押す」と、2・3 の場面を足した
- 検査: `scripts/tests/test_saikyo_vs.py` の `test_leaves_field_per_side`（node で `vsLeavesField()` を呼ぶ。10件の組み合わせ）。直す前のコード（45fff36b6 の saikyo.js）に向けると、この検査は落ちる（関数が無いため。#310）
- `python3 -m unittest discover -s scripts/tests`: 2600件 OK（a23aba5bf の時点）、f598b08ee の後も OK
- 生成物は変わらない（`saikyo/vs/index.html` の HTML は同じ。`assets/saikyo.js` は版の値なしで読み込む）。スプレッドシートを読む実行は起動していない

### 場面の確かめ（左右の欄それぞれ）

Playwright の Chromium、ローカル（`python3 -m http.server`）で `?name=佐々木寿人,猿川真寿`（F だけ `?name=佐々木寿人`）。直す前は、`assets/saikyo.js` を 45fff36b6 の版に差し替えて（`page.route`）同じ場面を回した。「マウス」は 1280×900、「タッチ」は `devices['iPhone 13']`（タッチ・UA は iPhone、エンジンは Chromium）。UA に `mj-internal` を含めた。ページのエラーはすべて0件。

| 場面 | 左 直す前 | 左 直した後 | 右 直す前 | 右 直した後 |
|---|---|---|---|---|
| A「変更」→ 入力 → ✕: 空になり、欄にフォーカス、検索欄のまま、候補が出る（マウス） | OK | OK | OK | OK |
| B「変更」→ 入力 → 外を押すと戻る（マウス） | OK | OK | OK | OK |
| C「変更」→ 入力 → ✕ → 外を押すと戻る（マウス） | OK | OK | OK | OK |
| D「変更」→ 入力 → ✕ の上で押し始めてずらして離す（入力は残る）→ 外を押すと戻る（マウス） | OK | OK | OK | OK |
| D2 D のずらして離した後に欄を押すと、検索欄のまま（マウス） | OK | OK | OK | OK |
| E「変更」→「zzzz」→「該当する選手はいません」を押す → 外を押すと戻る（提案2、マウス） | NG（戻らない） | OK | NG | OK |
| Esc で戻り、「変更」にフォーカス（キーボード） | OK | OK | OK | OK |
| G「変更」→ 候補の一覧の上からスクロール（pointercancel）→ 外をタップすると戻る（提案2、タッチ） | NG（戻らない） | OK | NG | OK |
| H「変更」→ 入力 → ✕ の上で押し始めてずらして離す → 欄の blur → 欄をタップすると検索欄のまま（提案1、タッチ） | NG（タップの途中で戻る） | OK | NG | OK |
| I「変更」→ 先頭の候補を押すと、その組のページへ（マウス・タッチ） | OK | OK | OK | OK |
| K「変更」→ Tab で先頭の候補へ（検索欄のまま、キーボード） | OK | OK | OK | OK |
| F ?name=A で右に入力 → 左の「変更」→ 右の ✕: 左は戻り、右は空で欄にフォーカス、候補が出る（提案3、マウス・タッチ） | NG（左が空の欄のまま） | OK | ―（注） | ― |

- 注: 提案3 の場面は「右が選ばれておらず、右の欄に文字がある」ときだけ起きる。左は右より先に選ぶので（左が空のまま右だけ選ばれた状態は無い）、左右を入れ替えた場面は無い。?name=A,B で一方の「変更」の後にもう一方の「変更」を押すと、元の側は戻る（1回目のレビューで確かめた。直す前は空の欄のまま残っていた）
- H の作り方: Chromium のタッチでは、✕ の上で指をずらすと必ず pointercancel になり、印が解ける（イベントの記録で確かめた）。このため「ずらしても pointercancel にならない」押し方は、タッチでは作れなかった。ずらすのはマウスで行い（印だけが残る）、欄からフォーカスを外し（`blur()`、キーボードの「完了」の代わり）、欄をタッチでタップした。Chromium のタッチのタップは pointerdown と mousedown・focus が別の処理になるので、直す前の「タップの途中で戻る」は再現した。iPhone の実機で「ずらしても pointercancel にならない」押し方が起きるかは未確認
- プレビュー（746bb548a。`assets/saikyo.js`・`saikyo/vs/index.html`・`style.css` の配信の sha1 は HEAD と一致）でも同じ表の「直した後」を回し、20通りすべて OK。I・K も同じ
- レビューの後の直し（f598b08ee・6ebc284b5）の後も、ローカルとプレビュー（配信の `assets/saikyo.js` の sha1 が 6ebc284b5 と一致）で同じ表を回し、20通りすべて OK。I・K も同じ
- TRP-04・05 の検査（7ページの ✕ が入力で出る → 押すと空・検索前・欄にフォーカス、幅 360・1280 × 明るい・暗い配色）をプレビュー（746bb548a）で回し、28通りすべて OK、ページのエラー0件。books/ はブラウザの ✕ のまま（`::-webkit-search-cancel-button` の display が block）

### 自己レビュー（docs/notes/self-review.md）

1回目（a23aba5bf・746bb548a の差分を、新しい文脈のサブエージェントに渡した）: 要修正0件、提案3件。サブエージェントは直す前と後の saikyo.js を差し替えて Playwright で場面を回した（Safari・iPhone の動きはイベントの順を送った近似）。1〜3 の場面は直す前は壊れていて、直した後は通った。

| 指摘 | 扱い |
|---|---|
| 1. 欄に触れた指がスクロールに変わると、pointerdown で印を下ろした後に focus・blur が来ない。続く pointercancel は印が無いので返り、カードが空の欄のまま残る（場面: 「該当する選手はいません」をタップ → キーボードの「完了」→ 欄に指を置いてスクロール → 外をタップ。近似の場面で再現） | 直した（f598b08ee。pointercancel は印が無くても見直す）。サブエージェントの近似の場面（`s1scroll`）で、直した後は戻ることを確かめた |
| 2. 検査に、Safari の経路（`at=''`・`clearing='right'`）と activeSide が右の場合が無い | 直した（f598b08ee、2件足した） |
| 3. `簡略化:` のコメントに 2・3 の場面の確かめ方が無い。関数の説明の行と境目が読みにくい | 直した（f598b08ee） |
| 範囲外: 欄の入力の 120ms のタイマー（`applySuggest`）は blur しても止まらず、?name=A で左に入力して 120ms 以内に右の欄へ移ると候補が隠れることがある（推定、実測なし。今回の差分が原因ではない） | 直していない。範囲外（報告の「判断が必要なこと」） |

2回目（f598b08ee の差分だけを、新しい文脈のサブエージェントに渡した）: 要修正0件、提案3件（どれもコメントの書き方）。サブエージェントは Chromium のタッチのエミュレーションでスクロールの pointercancel を出し、直す前（f598b08ee~1）と後を比べた。「該当する選手はいません」→ 欄に触れてスクロール、の場面は直す前は空の欄のまま、直した後は戻った。欄にフォーカスがあるまま、ページ・候補・欄の上からスクロールしても戻らない。?name=A で右の欄にいるままのスクロール、選手の無いページのスクロールでも変わらない。いずれも新旧で同じ。

| 指摘 | 扱い |
|---|---|
| 1. `簡略化:` の確かめ方の一覧に、f598b08ee で直した場面（印が立って欄から外れた後に、欄に触れた指がスクロールに変わる）が無く、各項目の期待（戻る・戻らない）も無い。3行に伸びている | 直した（6ebc284b5。場面と期待を足し、1行にした） |
| 2. pointercancel はスクロールのほか長押し・ピンチ・ドラッグでも出るのに、コメントがスクロールだけを書いている | 直した（6ebc284b5） |
| 3. 検査のコメント「同じ(...)」が前の行を指していて、単独で読めない | 直した（6ebc284b5） |

6ebc284b5 はコメントだけの変更（`node --check assets/saikyo.js` は OK、`python3 -m unittest discover -s scripts/tests` は OK）。2回目のレビューの後の直しなので、レビューを受けていない（報告の「判断が必要なこと」）。

### docs（手順3）

- docs/notes/saikyo-page-design.md「対戦成績」の「1段目 左右のカード」: 戻すかを左右ごとに決めること（`vsLeavesField()`）と、押し始めの印を解く時機を足した（746bb548a）。追記先の今の内容と矛盾は無い
- docs/decisions/design-renewal.md に TRP-06 の決定を足した（TRP-04・05 と同じ分野）

### issue

- #706: 着手中のコメントと、判断待ちのコメントを書いた（本文・状態・ラベルは変えていない）

## 報告

- 状態: 判断待ち / 続き: CHAT-1204-TRP-07
- ブランチ: work/1203-trp
- ログ: https://github.com/retroeater/mj/blob/work/1203-trp/docs/logs/CHAT-1204-TRP-06.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1203-trp
- 確認用URL: プレビューあり（URL は最終報告）。対象ページ: /saikyo/vs/?name=佐々木寿人,猿川真寿（左右の「変更」）と /saikyo/vs/?name=佐々木寿人（右に入力 → 左の「変更」→ 右の ✕ で左が戻る）。この版の印: ?name=佐々木寿人 で右の欄に文字を入れ、左の「変更」を押してから右の ✕ を押すと、左のカードが佐々木寿人に戻る（前の版では空の欄のまま残った）。iPhone では、前のタブを使わず新しいタブで開くか再読み込みしてから見る
- マージ: 未（平野さんの判断待ち）
- issue: #706
- 判断が必要なこと:
  - マージの可否（プレビューを見てから、の決定どおり。TRP-04・05・06 をまとめてマージすることになる）
  - 6ebc284b5（コメントだけの変更。2回目のレビューの提案3件を直した）はレビューを受けていない
  - マージすると、`scripts/lib/wayhome.py` を変えた（TRP-04）ため、自動の再生成が全ページ（凍結のページを除く）を作り直し、その時点までのシートの変更もまとめて本番に出る（TRP-04・05 から変わらない）
  - 範囲外で見つかったこと: 欄の入力の 120ms のタイマー（候補を出し直す）は欄の blur で止まらない。?name=A で左に入力して 120ms 以内に右の欄へ移ると、右の欄にいるのに候補が隠れることがある（1回目のレビューの推定。実測していない。今回の差分が原因ではない）。別 issue にするか
- 未確認の項目: iPhone の Safari の実機での動き（WebKit はこの環境に無い。確かめたのは Chromium のマウスとタッチのエミュレーション）。提案1の「✕ の上でずらしても pointercancel にならない」押し方が iPhone で起きるか（Chromium のタッチでは、ずらすと必ず pointercancel になった）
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
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/26f41230.md
