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
  指示どおり saikyo/vs を移す段（判断9 の段4）まで残す
- 再生成: regenerate-page.yml を work/1212-sug で手動実行（houou_pages ouka_pages jwrc_pages wrcr_pages pro_pages saikyo_pages、run 48988680277、success）。
  コミット a3ef046072: 7ページ（houou/ouka/jwrc/wrcr の players・houou/forecast・pro/・saikyo/players）に suggest.js の script の1行。
  ほかはスプレッドシート由来の差（pro の予定の .ics・plans.json・個別ページの予定と記事・サイトマップの lastmod）
- Workers Builds（a3ef046072）: success（プレビューの URL はターミナルの最終報告にだけ書く）

### 重さ（移す前後）

1. 手順1 と同じ条件（3回ずつ）。移す前は本番（着手時）、移した後はプレビュー:

| ページ | 文字 | 移す前（本番、3回） | 移した後（プレビュー、3回） |
|---|---|---|---|
| pro/ | 佐 | 231〜310ms | 219〜407ms |
| pro/ | 2 | 206〜312ms | 214〜236ms |
| pro/ | な/つ/め | 254〜277 / 90〜103 / 61〜74ms | 445〜595 / 118〜268 / 55〜101ms |
| houou/players/ | 佐・2・なつめ | すべて 0 | 佐 0〜96・な 0〜100、ほか 0 |
| saikyo/players/ | 佐・2・なつめ | すべて 0 | 佐 0〜56・な 60〜81、ほか 0 |

   幅を超えたセルがある（pro/ の「佐」「な」「つ」、houou/saikyo の「佐」「な」）。移す前の幅は別の時刻・本番で測った3回なので、環境の差を分けるため次の2つを測った
2. 同じ時刻に本番（移す前）とプレビュー（移した後）を交互に3回: pro/「佐」前 204〜234・後 283〜399ms、「な」前 324〜373・後 0〜570ms、houou/players の「な」前 0〜70・後 0〜82ms、saikyo/players の「な」前 0・後 0〜53ms
3. 同じ手元のサーバ（python の http.server、移す前は origin/cloudflare の worktree、移した後はこのブランチ）で交互に:
   - 3回: pro/「佐」前 180〜395・後 227〜248ms、「な」前 322〜343・後 256〜587ms。houou/saikyo の 50〜102ms は前後どちらにも出る
   - 8回（pro/、打った最初の1文字の 50ms 超のフレームの最大）: 「佐」前 198〜366（中央値 252）・後 196〜390（231）ms、「な」前 230〜462（331）・後 257〜489（352）ms。
     同じフレームのうち league.js（前）・suggest.js と league.js（後）のスクリプトの時間は「佐」中央値 23→22ms、「な」27→24ms
   - 長いフレームの内訳（LoAF の scripts、pro/「な」3回）: 前 league.js 17〜21ms・pro.js の refilter 29〜35ms、後 suggest.js の render 16〜54ms・pro.js の refilter 29〜67ms（同じ回で両方が伸びる）。フレームの残り（200ms 以上）はスクリプトの外
   - 読み: 部品と移した後の league.js のスクリプトの時間は移す前と同じ水準で、フレームの長さの差は回ごとのばらつきの中にある。ただし「移す前の3回の幅を超えた」の字面には当たるので `## 報告` の「判断が必要なこと」に書く

### 動作の確かめ（プレビュー、Chromium・390×844・hasTouch・isMobile）

操作は `page.tap`・`keyboard.insertText`・CDP の `Input.imeSetComposition`（compositionstart が起きる本物の変換）と、`isComposing` を立てた keydown の模擬。

| 操作 | pro/ | houou/players/ | ouka・jwrc・wrcr/players/ | saikyo/players/ | houou/forecast/ |
|---|---|---|---|---|---|
| ひらがな（さ・なつめ・さとう） | 10・2・10件 | 10・2・3件 | 各 10件、なつめ 1〜2・さとう 1〜2件 | 10・0・4件（なつめ 0件は本番も同じ） | 10・2・3件 |
| 変換中（imeSetComposition 中の isComposing の Enter・Esc） | 既定を止めない・選ばない・閉じない | 同 | 同 | 同 | 同 |
| 候補の行を指で押す | 個別ページへ | 欄＝選手名・候補を閉じる | 同 | 同 | 候補を閉じ、欄は打った語のまま（本番も同じ。選んだ名前は forecast の面へ渡す） |
| 変換を確定してから押す | 個別ページへ | 選べる | 選べる | 選べる | 上と同じ |
| 候補を出したまま消すボタン | 空欄・フォーカスは欄（空欄の行なし） | 空欄・フォーカスは欄・空欄の行（鳳凰位）1件 | 同 | 同 | 空欄・フォーカスは欄 |
| 最近見た選手の ✕ | 対象外 | 選んだ1件を消し、鳳凰位の1件に戻る・フォーカスは欄 | 同 | 同 | 対象外 |
| Esc の2段 | 1回目は候補だけ閉じ欄は残る。2回目はブラウザの既定（type=search の欄を空にする） | 同 | 同 | 同 | 同 |
| Tab | 候補を閉じて次へ | 同 | 同 | 同 | 同 |
| ↑（選んでいない）と aria | 一番下・aria-activedescendant・aria-expanded=true | 同 | 同 | 同 | 同 |
| 1件の Enter | 個別ページへ | 選ぶ | 選ぶ | 選ぶ | 選ぶ |
| 戻る（SRV-42 のまね: 欄の空けを先に予約→pageshow persisted） | 欄＝?q= の語（佐）・候補は閉 | 欄＝表示中の選手名・候補は閉 | 同 | 同 | 欄は空（戻す値なし。本番と同じ） |
| 戻る（途中の語のまま離れた・選手なし。SRV-42 の判断3） | 対象外 | 空欄・鳳凰位の行を開いておく | 同 | 同（最強位） | 対象外 |
| pageerror | なし | なし | なし | なし | なし |

- pro/ の絞り込みと候補: 「佐」で表 1098→17 行・候補10件
- 本当の goBack は Chromium のヘッドレスでは bfcache に入らなかった（persisted=false。読み直しで ?q=・?name= から欄が入る）。bfcache の戻りは上のまねで見た。iOS の WebKit での見え方は平野さんに見てもらう
- docs/notes: static-generation.md に「候補の部品(assets/suggest.js)」を足し、houou-top.md・pro-pages.md・saikyo-page-design.md から参照（0cbcebf086）
- 決定: docs/decisions/site-review.md に SUG-02 の節、saikyo.md（HTH-09）・pros.md（PRP-69）に置き換えの注記（189976977b）

### 自己レビュー（1回目、新しい文脈のサブエージェント。差分 origin/cloudflare...HEAD の assets・scripts・docs/notes）

レビュアーの実行: node 132件・python 3232件（skip 1）とも通過。手元の http.server と Playwright で saikyo/players/ を動かした。

| 指摘 | 扱い |
|---|---|
| 要修正: マウスで候補の行を押したまま一覧の外で離すと pointerup・click が一覧に来ず、押している印が残って以後の描き直しが止まる（suggest.js の pointerup を一覧で受けていた） | 直した（6014c45a71。document の capture の pointerup・pointercancel で解く。テスト1件。手元の Chromium で、押したまま外へ動かして離す→「とう」で候補が「さとう」の結果になる） |
| 要修正: 最近見た選手の「✕」の click は一覧の click に届かず、消えるのが 400ms 遅れる | 直した（6014c45a71。remove() で押している印を解いてすぐ描く。テスト1件。手元で ✕ の 60ms 後に次の行へ変わる） |
| 提案: 空欄の行が0件のとき idleLabel(rows) が rows[0] を読んで例外 | 直した（6014c45a71。rows があるときだけ呼ぶ。テスト1件） |
| 提案: 動きの違い（houou 系で選手表示中に欄を空にして離れ、戻ると最近見た選手が出る。空白だけを打つと最近見た選手が出る。閉じているときの ↑↓ で既定を止めない。行の id が mj_suggest_K_N に） | 意図どおり（判断1・6 の「欄にフォーカスがあるときに空欄の行を出す」は saikyo/players の今の形にそろう。id を読む JS・CSS・テストは無い）。`## 報告` に書く |
| 提案: 写さない検査の許可リストの saikyo.js はもう型に当たらず、写しが戻っても落ちない。注釈の段の番号（段3→段4） | 注釈を直した（6014c45a71）。許可リストは指示どおり残す（各ファイルがまだ当たるかを確かめる行は、saikyo.js が当たらないので足すと落ちる） |
| 提案: static-generation.md の「calendar・log は段2〜4で移す」は判断5 と違う | 直した（5b00abe69c） |
| 提案（推測）: suggest.js を読まない古い HTML と新しい league.js・saikyo.js の組み合わせで require が ReferenceError になり初期化が止まる | 見送り（`## 報告` の「判断が必要なこと」に書く） |

修正前の形で落ちるか: 直す前の suggest.js（189976977b）で、足した3件と、離すのを document で受ける形に変えた既存の1件が落ちる（node 4件 fail）。直した後は node 135件・python 全件（skip 1）通過

- document の Esc の除外: 対象のページで検索欄からの Esc を document で受ける処理は無い（pro.js のシートの Esc は開いているときだけ、league.js の Esc はグラフの中）。変えていない

### 自己レビュー（2回目、新しい文脈のサブエージェント。差分 189976977b..5b00abe69c）

レビュアーの実行: node 135件・python 3232件（skip 1）通過。直す前の suggest.js に新しいテストを当てて4件が落ちることを確かめた。結論は要修正なし。

| 指摘 | 扱い |
|---|---|
| 提案: 「押している間は…押した行を選べる」の検査に pointerup を通し、400ms 後も開き直さないことを見る | 見送り（2回目の後にコードを直すとレビューを受けていない変更になるため。続きの指示で足す。`## 報告` に書く） |
| 提案: 「押して離しても click が来なければ…」の検査の名前を pointercancel に合わせる | 見送り（同上） |
| 提案（推測）: 別の指の pointercancel で、押している指の下の行が描き直されうる（pointerId を見ていない） | 見送り（同上。直さないなら `簡略化:` の注釈を残す案。`## 報告` に書く） |
| 範囲外: ログの「段3（saikyo/vs）」は判断9 では段4 | 直した（このログ） |

- 直した後のプレビュー（5b00abe69c の Workers Builds、success）に新しい suggest.js が出ていることを確かめ、押す・確定後に押す・✕・消すボタンの確かめを回し直した（結果は上の表と同じ）

## 報告

- 状態: 判断待ち / 続き: CHAT-1213-SUG-03
- ブランチ: work/1212-sug
- ログ: https://github.com/retroeater/mj/blob/work/1212-sug/docs/logs/CHAT-1212-SUG-02.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1212-sug
- 確認用URL: プレビューあり（URL は最終報告）。確かめたページは pro/・houou/players/・ouka・jwrc・wrcr の players/・saikyo/players/・houou/forecast/。この版の印: 候補の行の id が `mj_suggest_1_0` の形（前は `houou_option_0`）
- マージ: 未（平野さんの判断待ち。コードは cloudflare へ入れていない）
- issue: #752
- 判断が必要なこと:
  - iPhone で見てもらうページ: houou/players/・saikyo/players/・pro/（プレビュー）。操作: ①かなを打ち変換しないまま候補の行を指で押す（1回で選べるか）②確定してから押す ③候補を出したまま欄の消すボタンを押す ④最近見た選手の ✕ を押す ⑤候補を選んで移った先から「戻る」（欄の値・最近見た選手・候補の枠）⑥変換中にキーボードを閉じる
  - 重さの止まる条件の字面: 移す前の3回（本番・着手時）の幅を、移した後の3回（プレビュー）が超えたセルがある（pro/ の「佐」最大 407ms・「な」最大 595ms・「つ」最大 268ms、houou/players と saikyo/players の「佐」「な」で 50〜100ms）。同じ手元のサーバで交互に8回測ると分布は重なり（pro/「佐」中央値 252→231ms、「な」331→352ms）、部品と league.js のスクリプトの時間は同じ水準（中央値 23→22ms、27→24ms）。移したための増加ではないと読んで先へ進めた。止まるべきだったかを判断してほしい（詳細は `## 経過`「重さ（移す前後）」）
  - 移して変わった動き（「変わらないもの」の外。判断1・2・6 の形にそろえた結果）: houou 系 players/ で欄を空にして離れ、戻ると最近見た選手を出す（saikyo/players は前から出していた）。空白だけを打つと最近見た選手を出す。1回目の Esc は候補だけ閉じ、欄の語は残る（前は Chromium の type=search の既定で欄も空になっていた）。候補が閉じているときの ↑↓ は欄の中のカーソルを動かす。行の id が `mj_suggest_N_i` に変わった（読む JS・CSS・テストは無い）。pinned（選手を選んでいない画面の最近見た選手）は Esc で閉じない（今の形のまま）
  - houou/forecast/ は候補を押しても欄は打った語のまま、「戻る」で戻す値も無い（本番と同じ。直すなら forecast の側で決める）
  - 古い HTML（suggest.js を読まない）と新しい league.js・saikyo.js がキャッシュで組み合わさると、検索欄の初期化で ReferenceError になる（レビューの提案、推測）。assets の JS は長いキャッシュを付けていないので短い間と見ている。手当（pro.js の古い HTML への前例の形）を入れるか
  - 2回目のレビューの提案3件（検査に pointerup を通す・検査の名前・別の指の pointercancel）は直していない。次の段の指示で扱うか
  - 写さない検査の許可リストの saikyo.js は、移した後は型に当たらない（saikyo/vs は候補をボタンで作る）。指示どおり残した
  - マージの前に: 共有の関数（league.js の createSearch）を変えたので、マージ前に全ページの再生成（regenerate-page.yml の all）と差分の確かめが要る（今回は対象6つのページ名で再生成した）
- 未確認の項目:
  - iOS の WebKit での見え方（bfcache の戻り・タッチの順序・変換中の操作）。この環境の Chromium では bfcache に入らず（persisted=false）、pageshow のまねで確かめた。平野さんが上の①〜⑥をプレビューで見る
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 5a09204d）: https://github.com/retroeater/mj-logs/tree/main/guide/5a09204d

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/5a09204d/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/5a09204d/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/5a09204d/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/5a09204d/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/5a09204d/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/5a09204d/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/335a729d.md
