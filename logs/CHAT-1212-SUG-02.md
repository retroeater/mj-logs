# CHAT-1212-SUG-02

- 着手日時: 2026-12-12
- 対象issue: #752
- ブランチ: work/1212-sug
- 着手時HEAD: 2fe0d53a1e

## 指示

【Claude作成】Claude Code 向け指示：候補の共通部品 assets/suggest.js とテストを作り、league.js（pro/ トップ・houou 系 players/・houou/forecast/）と saikyo/players を移す（段1。プレビューで止まる。#752） Chat-Ref: CHAT-1212-SUG-02 マージ: 判断待ちで止まる 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1212-sug の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1212-sug を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない。CHAT-1212-SUG-01 のログと決定は cloudflare へ入っている）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1212-SUG-01 の設計案（`## 報告`「判断が必要なこと」1〜12）への答えで、候補の部品を1つにまとめる最初の段を作る。共通の部品 `assets/suggest.js` とテストを作り、写しの一番多い league.js（pro/ トップ・houou/ouka/jwrc/wrcr の players/・houou/forecast/）と、その写しの saikyo/players を部品に移す。あわせて、この部品を使う欄の「戻る」で欄が空になる件（CHAT-1212-SRV-42）を部品の中で直す。
決定（2026-12-12、平野さん。CHAT-1212-SUG-01 の判断への答え）

* 答え方: 判断2・4・12 は1件ずつ答え、残りの9件は推奨どおり
* 判断1（部品の形）: 案A。置き場所は `assets/suggest.js`（`globalThis.mjSuggest` と `module.exports` の2つの出口。node のテスト `scripts/tests/js/suggest.test.js`）。ページが差すもの・部品の中に固定するものは SUG-01 の判断1 のとおり。WAI-ARIA の combobox（リストの自動補完）の形に寄せる。見立て (a) の避け方は案A（行を押し始めて〈pointerdown〉から click までは描き直しを持ち越し、押し終えてから1回描く。同じ候補が並ぶときは `li` をキーで突き合わせて使い回す）
* 判断2（Esc）: 案A。候補が開いていれば、1回目の Esc は候補だけ閉じる。候補が閉じているときの Esc は今のページの動き（欄を空にする・「変更」を戻す）。変換を取り消す Esc（変換中）は何もしない。これで saikyo.md「2026-10-23（CHAT-1023-HTH-09）」の「変更は Esc で元に戻る」と pros.md「2026-12-04（CHAT-1204-PRP-69）」の「saikyo/vs にそろえる」は「候補が開いていれば1回目は候補を閉じ、2回目で戻る」に置き換わる
* 判断3（1件のときの Enter）: 案A。部品の設定にする。欄が選手を選ぶだけのページ（houou 系 players/・pro/ トップ・saikyo/players・pro/compare・title の最近見た選手）は選ぶ。Enter に別の意味があるページ（live の全文検索・ナビの AI への送信）は選ばない（live.md「2026-12-06（CHAT-1206-LVP-84、#705）」はそのまま）
* 判断4（Tab）: 案A。Tab は候補を閉じて次の要素へ移る（候補を選ぶのは ↑↓ と Enter）。saikyo/vs も移すときに同じにする。saikyo.md「2026-10-23（CHAT-1023-HTH-09）」の「検索欄の Tab・Enter・Shift+Tab の操作は残す」は置き換わる
* 判断5（部品に入れる範囲）: 案A。listbox の6か所と saikyo/vs を部品に移す（saikyo/vs は行を `li[role=option]` にし、選んだら `?name=` へ移って今と同じく読み直す）。log/ と calendar/ は移さず、消すボタンの手当だけ足す
* 判断6（閉じ方）: 案A。欄と一覧の `focusout` で、移った先（`relatedTarget`）が欄・一覧の中でなければ閉じる。行と消すボタンは pointerdown（mousedown）で preventDefault してフォーカスを欄に残す
* 判断7（名前）: 案A。部品の JS・関数・id は大会に依らない名前（`mjSuggest`・`*_suggest`）。CSS のクラス `.mj-houou-suggest*` と localStorage のキーは変えない（CSS の改名は #614）
* 判断8（照合と旧名）: 照合は部品に入れずページが差す。houou 系の search.json の旧名の列（SRV-32 の (b)13）は段2で足す。saikyo.js・title.js の独自の normalize は移す段では寄せない（案A）
* 判断9（移す順）: SUG-01 の案のとおり。段1（この指示）・段2（旧名・pro/compare・ナビ）・段3（live/・title/。title/ は work/1212-tsf のマージの後）・段4（saikyo/vs・log/ と calendar/ の消すボタン・写さないための検査の許可リストを空にする）
* 判断10（写さないための検査）: 案A。段1で入れる。`assets/suggest.js` のほかの `assets/*.js` に `setAttribute('role', 'option')`・`aria-activedescendant` が書かれたら落ちるテストを置き、まだ移していないファイルの許可リストを持って段ごとに減らす
* 判断11: 知らせは要らない（#752 の最初の指示）
* 判断12（CHAT-1212-SRV-42 との分け方）: 案A。候補の部品を使う欄（houou 系の個人成績4つ・pro/・saikyo/players/・ナビの「AI に質問」）の「戻る」で欄が空になる件は、SUG が部品の pageshow（persisted で setTimeout 0 に回し、ページが差す「欄に戻す値」を入れてから空欄の行を読み直す）として段1・段2で直す。SRV-42 の判断3（saikyo/players の pageshow が WebKit の欄の空けより先に `pinned()` を見る）も段1で扱う。絞り込みだけの欄（title/・log/・動画の一覧・calendar/）は SRV が直す（SRV-42 の判断2 の案C。SRV のチャットへは伝言済み）
* SUG-02 のマージ: 判断待ちで止まる。プレビューを平野さんが iPhone で見てから、マージの指示を別に出す

前提（チャット側。平野さんの決定ではない）

* チャット側の判断: work/1212-fcs-pub（CHAT-1212-FCS-14、houou/forecast/ の公開。league.js そのものは変えていない、SUG-01 の表）のマージは待たない。この指示は league.js を変えるので、forecast（league.js の `createSearch` を `kind === 'forecast'` で使う、SUG-01 の表A の2）も同じ部品で動くことを確かめる
* チャット側の判断: SRV のチャットは SRV-42 の直しで league.js・saikyo.js・top_ask.js・nav.js を変えない（伝言で頼んだ）。もし未マージのブランチがそれらの pageshow を変えていれば、止まる条件の重なりの行に当たる
* 部品の作り・各ページの今の動き・行番号は CHAT-1212-SUG-01 の `## 経過`（表A・表B）と `## 報告` の判断1・9 を正とする。表の ※ の行（SUG-01 で開いて確かめていない行）は、使う前に実物で確かめる
* 今の重さの基準は SUG-01 の `## 経過`「打つたびの重さ（今の基準）」の表とスクリプト。各1回の計測でばらつきは測っていない（SUG-01 の未確認の項目）
* 今の動きのうち、この段で変わるもの（見込み。実物で確かめて違えば報告に書く）:
   * league.js（pro/ トップ・players/）: Esc は今「`pinned()` でなければ候補を閉じる」→ 判断2 の形。閉じ方は blur の 150ms 後 → `focusout`。消すボタンの手当・pageshow が無い → 入る。語のある分岐でフォーカスを見ない → 欄にフォーカスがあるときだけ描く
   * saikyo/players: league.js と同じ。pageshow（SRV-37 で入った 1162 付近）は部品の pageshow に置き換わる
   * 変わらないもの: 照合（mjSearch・saikyo.js の `playerKey`）、候補の行の見た目（CSS のクラスは変えない）、最近見た選手のキー、`pinned()`（選手を選んでいない画面で最初から開く。houou.md「2026-10-12（CHAT-1012-HOU-30・31）」）、1件のときの Enter で選ぶ、候補の上限と並び
* 確かめの観点は docs/instruction-template.md の入力の部品の行（ひらがな・変換中・指〈touch〉・絞り込みとの組み合わせ・遅い端末〈CPU を落とした計測〉。iPhone の実機は平野さんに見てもらうページと操作を書く）

手順

1. 着手前の確かめ（食い違いはログに書いて進め、止まるのは「止まる条件」に当たったときだけ）:
   * CHAT-1212-SUG-01 のログの `## 報告` の状態の末尾に `/ 続き: CHAT-1212-SUG-02` を足す
   * #752 の状態とコメント（Open・他のセッションの着手中が無いこと）を確かめ、着手中のコメントを書く
   * `git branch -r --no-merged origin/cloudflare` の各ブランチと cloudflare の差に、この指示で変えるファイル（assets/league.js・assets/saikyo.js・league.js を読み込む生成スクリプト・pro.js〈下の手順2で変える必要が出たとき〉・scripts/tests/）が入っているかを表にする
   * SUG-01 の表A・表B のうち、league.js（2）と saikyo/players（5）の行の ※ の箇所を開いて確かめ、違えば書く
   * 移す前の重さを、SUG-01 のスクリプトで pro/ トップ・houou/players/・saikyo/players/ について3回ずつ測る（幅を取る）
2. 部品を作って移す:
   * `assets/suggest.js` を作る（判断1・2・3・4・6・7 と判断12 の pageshow）。キー・閉じ方・変換中（全キーで `isComposing`・`keyCode 229` を除き、document の Esc にも同じ除外）・押している間の描き直しの持ち越しと `li` の使い回し・欄にフォーカスがあるときだけ描く・pageshow・消すボタンの手当・aria を部品に固定し、ページが差すものは関数と設定で受ける
   * `scripts/tests/js/suggest.test.js` を足す（キー・閉じ方・変換中・aria・pageshow・持ち越し・1件の Enter の設定）。写さないための検査（判断10）を `scripts/tests/` に足し、許可リストは段1の後に残る未移行のファイル（live.js・pro.js・top_ask.js・title.js・saikyo.js の vs の部分〈ファイル単位なら saikyo.js は vs が残るので許可リストに残す〉）にする
   * league.js の `createSearch` と saikyo.js の players の候補を部品に移し、写していた関数（`upFrom` など）のうち使われなくなったものを消す。生成スクリプトで `assets/suggest.js` を読み込ませ、対象のページを再生成する
   * pageshow で欄に戻す値はページが差す（houou 系 players/・saikyo/players は選んである選手か URL の値、pro/ トップは表の絞り込みが使っている語）。pro/ トップで表の絞り込み（pro.js）と欄が食い違わないよう、pro.js の表の部分を変える必要があれば変えてよい（変えた箇所を報告に書く）
3. 確かめ（作業ブランチのプレビューと手元）:
   * テスト: `node --test scripts/tests/js/*.test.js` と `python3 -m unittest discover -s scripts/tests` がすべて通る。足したテストは、確かめる対象を外すと落ちることを確かめる
   * ヘッドレス Chromium（390×844・hasTouch）で、pro/ トップ・houou/players/（ouka・jwrc・wrcr は1つずつ開くだけ）・saikyo/players/・houou/forecast/ について: ひらがな（「なつめ」「さとう」）・変換中（`compositionstart` と `isComposing` の Enter・Esc を模したイベント）・指（`page.tap` で候補の行・最近見た選手の ✕・欄の消すボタン）・Esc の2段・Tab・1件の Enter・pro/ トップの絞り込みを掛けてからの候補・「戻る」（bfcache で欄の値と候補・最近見た選手が合っているか。SRV-42 の `## 経過` のまねる方法）。結果をページ × 操作の表で書く
   * 重さ: 手順1 と同じ条件で3回ずつ測り、前後を表にする
   * docs/notes/self-review.md のとおり、新しい文脈のサブエージェントに差分をレビューさせる（往復は「収束」の上限まで。生成物・画面・データを変えない要修正は直して上限内で再レビューし、変えるものと上限超えは直さずに止まる）
   * 部品の作りを書く先の docs/notes（league.js・saikyo/players の仕様を書いている文書。例: docs/notes/houou-top.md・pro-pages.md・saikyo-page-design.md・static-generation.md のページ側の JS）を読み、部品に移った記述を直す。新しい文書を作らない（部品の説明は static-generation.md のページ側の JS の項など既存の文書に足す）

止まる条件

* #752 が閉じている、または他のセッションの着手中のコメントがある
* 未マージの work/ ブランチが assets/league.js・saikyo.js の players の部分・pageshow を変えている（同じファイルの別の箇所なら止まらずログに書く）
* 移した後の重さが、移す前の3回の幅を超えて上がった（どのページ・どの文字かを書いて止まる）
* 部品に移すと、上の「変わらないもの」のどれかが変わる、または決定に無い形を選ぶ必要が出た（変えずに止まる）
* 変える範囲が、assets/suggest.js・assets/league.js・assets/saikyo.js・assets/pro.js（pageshow の整合だけ）・league.js を読み込む生成スクリプトと再生成されたページ・scripts/tests/・style.css（部品に要るクラスの追加だけ。今のクラス名は変えない）・docs/notes の当たる文書・docs/decisions・docs/logs の外に出た
* レビューの要修正が生成物・画面・データを変える、または往復の上限を超えた
* マージはしない（判断待ちで止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。「判断が必要なこと」には、平野さんに iPhone で見てもらうページ（プレビューの URL はターミナルの最終報告にだけ書く）と操作を書く: ①かなを打ち変換しないまま候補の行を指で押す（1回で選べるか）②確定してから押す ③候補を出したまま欄の消すボタンを押す ④最近見た選手の ✕ を押す ⑤候補を選んで移った先から「戻る」（欄の値・最近見た選手・候補の枠）⑥変換中にキーボードを閉じる。ページは houou/players/・saikyo/players/・pro/
* #752 に状態のコメントを書く（本文・状態・ラベルは変えない）
* docs/decisions に、この指示の「決定」を足す（SUG-01 の判断への答え。置き換わる既決〈saikyo.md HTH-09・pros.md PRP-69〉には置き換えの注記を付ける）
* マージは冒頭の「マージ:」の行のとおり（コードは cloudflare へ入れない。判断待ちで止まる）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1212-SUG-02.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 識別子: `CHAT-1212-SUG-02` のコミットは全ブランチで0件
- ブランチ: origin/work/1212-sug は origin/cloudflare の祖先（SUG-01 で入れた）、ローカルも祖先。`git merge --ff-only origin/cloudflare` で 2fe0d53a1e へ進めた
- 0. 指示欄の末尾は「不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。」で、指示文の最後の行と一致
- 雛形の行: Chat-Ref・マージ・貼る時機・共通手順の4行とも有り（欠けなし）
- 続きの本数: SUG-01 → SUG-02 の2本目（知らせは要らない）
- 未マージの work/ ブランチ: league.js・saikyo.js（players）・pageshow を変えるものは無い（止まる条件に当たらない）。
  generate_houou_pages.py を work/1212-fcs-pub（forecast の canonical）、generate_pro_pages.py を work/1212-top-3・work/1204-prp-nenpyo、
  pro.js を work/1204-prp-nenpyo、style.css を work/1212-tsf が変えている（取り込み時に衝突しうる）
- 移す前の重さ（Chromium・390×844・タッチ・CPU 6倍・1文字ずつ 400ms・50ms を超える長いフレームの最大、3回）:
  pro/ は「佐」231〜310ms・「2」206〜312ms・「な/つ/め」254〜277/90〜103/61〜74ms、houou/players/・saikyo/players/ はどの文字も 0（50ms 超なし）
- ※の行の読み直し（コードで確かめた）: league（2）は 2319〜2322 行の選ぶ・forecast のイベント、0件の行は aria-disabled、
  saikyo/players（5）はデータがページ内、1件の Enter で選ぶ、別名は最近見た選手だけ、消すボタンに mousedown の手当なし
- 実装（05a6bb4d5d）:
  - assets/suggest.js を足した（globalThis.mjSuggest と module.exports。bind・composing・step）
  - league.js の createSearch を部品で包む形にし、upFrom を消した（↑↓ は部品の step）。pro/ は ?q=、個人成績は表示中の選手名を「戻る」で欄へ戻す
  - saikyo.js の players の候補（一覧・キー・閉じ方・pageshow・消すボタン）を部品へ移し、行の描き方（drawRow）だけ残した。upFrom を消した
  - 生成: houou（個人成績・forecast。ouka/jwrc/wrcr も同じ関数）・pro トップ・saikyo/players で suggest.js を league.js／saikyo.js より先に読む
  - テスト: upFrom を見ていた test_houou_pages.py・test_saikyo_vs.py の SuggestArrowTest を消し、↑↓ は suggest.test.js の step で見る。
    scripts/tests/js/suggest.test.js（17件）と scripts/tests/test_suggest_component.py（写さない検査）を足した
  - 修正前の形で落ちるか: suggest.js の変換中の除外・Esc の2段・pageshow の setTimeout・relatedTarget・pickOnly・li の使い回し・押している間の持ち越し
    （2か所とも）をそれぞれ外すと suggest.test.js が1件ずつ落ちる。写さない検査は移す前の league.js で落ちる
  - node 132件・python 3230件（skip 1）とも通る
- 写さない検査の許可リスト: live.js・pro.js・top_ask.js・title.js・saikyo.js。saikyo.js は移した後は型に当たらない（saikyo/vs は候補をボタンで作る）が、
  指示どおり段3（saikyo/vs）まで残す

## 報告

- 状態: 対応中
- ブランチ: work/1212-sug
- ログ: https://github.com/retroeater/mj/blob/work/1212-sug/docs/logs/CHAT-1212-SUG-02.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1212-sug
- 確認用URL:
- マージ:
- issue: #752
- 判断が必要なこと:
- 未確認の項目:
- エラー:

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj eaa5eff5）: https://github.com/retroeater/mj-logs/tree/main/guide/eaa5eff5

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/eaa5eff5/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/eaa5eff5/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/eaa5eff5/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/eaa5eff5/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/eaa5eff5/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/eaa5eff5/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/eaa5eff5.md
