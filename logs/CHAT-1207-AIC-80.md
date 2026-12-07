# CHAT-1207-AIC-80

- 着手日時: 2026-12-07
- 対象issue: #707
- ブランチ: work/1207-aic-suggest
- 着手時HEAD: 7233b9c78c

## 指示

【Claude作成】Claude Code 向け指示：#707 ナビの AI 検索の欄で、入力中に選手名の候補を出す（プレビューで止まる） Chat-Ref: CHAT-1207-AIC-80 マージ: 判断待ちで止まる（チャット側と平野さんがプレビューを見てから、マージの可否を別に聞く） 貼る時機: いつでも（CHAT-1207-AIC-79 は判断待ちで、変更は docs/logs と docs/decisions だけが cloudflare に入っている。この指示は別の作業ブランチを使う） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1207-aic-suggest の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1207-aic-suggest を使う（同じチャットの CHAT-1207-AIC-79 が work/1207-aic で判断待ちのため、ブランチを分ける）。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
#707 のとおり、ナビの AI 検索の欄（帯のすぐ下に開く横断の質問欄）で、入力中に連盟プロの選手名の候補を出す。候補を選べばその選手の pro/ の個別ページへ移り、選ばずに送れば今のとおり AI に聞く。プレビューで止め、マージは平野さんの判断の後。
決定（平野さん）

* 2026-12-03（#707 の本文の「決定」。CHAT-1203-AIC-61）: ナビの AI 検索の欄で、入力中に選手名の候補を出す。候補の行き先は pro/ の個別ページ。候補の出どころは `pro/search.json`（Worker のデータは増やさない）。AI 検索が上限・停止で使えないときに限らず、常に出す。候補を選べばその選手のページへ移り、選ばずに送れば今のとおり AI に聞く
* 2026-12-07: 今から着手する（pro/ は 2026-12-05 に公開済み）。プレビューで止め、マージの時期は pro/ の告知動画の撮影に合わせる（マージの可否は別に聞く）

前提（チャット側。平野さんの決定ではない）

* 画面のファイルの受け持ちは TOP 系列（docs/notes/ask-worker.md「運用の学び」）。TOP のチャットからの返事（2026-12-07）: TOP の未マージのブランチと予定の指示に `assets/nav.js`・`assets/top_ask.js` を変えるものは無い。work/1205-top は `navbar.js` を変えるだけ。ほかの古い未マージのブランチ（work/1101-prp-pub、work/1203-aic・bil・bks・lvp・prp・prp-s1・prp-yt）の差分には2つのファイルが出るが、中身は未確認（手順1で確かめる）
* PRP のチャットからの返事（2026-12-07）: 告知動画の場面9で、ナビの欄に「白鳥翔について知りたい」と打ち、打っている途中に候補が出て、選ばずに送ると AI の答えが出る流れを撮る見込み。マージは撮影の前の見込み（今日 16:00 ごろまでに本番に入ると撮影に間に合う見込み）。マージしたら、SHA と候補の出方（何文字目から出るか・行に何が出るか・送ったときの動き）を PRP へ知らせる
* 今の作り（cloudflare で読んだ。行番号は 2026-12-07 の時点、要確認）:
   * `assets/nav.js` の `buildAsk()`（269〜332行目あたり）が欄を組み立てる。入力欄は `input.mj-houou-ask-input`（292行目）、`autocomplete = 'off'`。動きは遅れて読む `assets/top_ask.js`（361行目で script を足す）
   * `assets/top_ask.js` は `PRO_SEARCH_URL = '/pro/search.json'` を `loadPhotos()`（150〜160行目）で読み、カードの写真に使っている。列の位置は `SEARCH_NAME = 0`・`SEARCH_PHOTO = 7`・`SEARCH_OLDS = 9`（36〜38行目）
   * `pro/search.json` の行は `scripts/generate_pro_pages.py` の `search_index()`（1376〜1382行目）: [名前, 読み, ローマ字, "", 鳳凰戦の今のリーグ, 所属, 入会期, 写真(80), slug] ＋ 旧名がある人だけ [旧名の配列]。slug の位置は `scripts/lib/pro_search.py` の `SLUG = 8`（13行目）
   * 照合の規則は `assets/search_match.js`（`globalThis.mjSearch`。normalize・keys・hit・rank）の1か所（2026-12-03 の決定）。pro/ のページは `generate_pro_pages.py` 1224〜1225行目で league.js・pro.js より先に読む。ナビの欄はすべてのページに出るので、search_match.js が読まれていないページがある（要確認）
   * 候補の一覧の手本: `assets/league.js` の「選手を探す」（combobox。候補の行は写真 32px・名前・右端の短い説明、`MAX_SUGGEST` 件まで、340〜372行目あたり）と、`assets/live.js` の人名の候補（#705。上下キーで選び、選んでいるときだけ Enter で決める。候補が1件でも Enter だけでは選ばない。日本語の変換中〈Safari の keyCode 229〉は今までの欄の動き。393〜510行目あたり）
   * docs/notes/design.md の選手の部品の行: 候補の一覧は写真 32px・› なし（意図して残す違い）。AI 検索の答えのカードは 40px・`.mj-saikyo-n-avatar`（CHAT-1206-TOP-36・37、`scripts/tests/test_player_parts.py` の `test_ask_cards`）。候補を 32px のクラスで足しても、カードの `initialMark()`・`photoMark()` を 32px に戻さない。欄の幅は本文の面と同じ（`scripts/tests/test_top_page.py` の `test_ask_panel_is_as_wide_as_the_body_panel`）
* 形の案（決定に無い細部。手本に合わせて仮置きし、報告に書く）:
   * 照合・並び・何文字目から出すか・件数の上限は league.js の「選手を探す」にそろえる
   * 候補が0件のときは何も出さない（「該当する選手がいません」の行は出さない。質問の文を打つ欄なので、名前でない語のたびに出ると邪魔になる）
   * 欄の語の全体で照合する（「白鳥翔について知りたい」まで打つと候補は消え、送ると AI に聞く）
   * 候補を選ぶ（クリック・タップ、または上下キーで選んで Enter）と `/pro/<slug>/` へ移る。選んでいない Enter・送るボタンは今のとおり AI に聞く
   * 索引は欄に触れた・打ったときに初めて読む（`loadPhotos()` と同じ fetch を使い回し、二重に読まない）。読めなければ候補を出さない（AI の質問は今のとおり）
   * 候補の行の写真が無い人は、league.js と同じ頭文字の丸

手順

1. #707 に着手中のコメントを書く（本文・状態・ラベルは変えない）。前提の「今の作り」を実物で確かめ、食い違えば止まる。`git branch -r --no-merged origin/cloudflare` の各ブランチと cloudflare の差に `assets/nav.js`・`assets/top_ask.js`・`assets/search_match.js` があるか、あれば同じ関数を変えているかを見て、表（ブランチ・ファイル・関数・最後のコミットの日付）を `## 経過` に書く。ナビの AI 検索の欄の動きを書いた文書（docs/notes/ の該当の節。`mj_nav_ask`・`top_ask.js` で grep）と、docs/decisions の #707 の記録を探して読む
2. 前提の決定と形の案のとおりに作る。search_match.js をナビの欄で使えるようにする（読み込みの順・読まれていないページの扱いは実物に合わせて決め、報告に書く）。node のテスト（照合・Enter の分かれ・0件で出さない・行き先の URL）と、既存の `test_ask_cards`・`test_ask_panel_is_as_wide_as_the_body_panel` が通ることを確かめる。1で見つけた文書に動きを足し、決定を docs/decisions に記録する
3. push し、作業ブランチのプレビューを headless Chrome で確かめる。360px と 1280px で、ナビの AI 検索を開き、(a)「白鳥」(b)「しらとり」(c)「shiratori」(d) 旧名のある選手の旧名 (e)「白鳥翔について知りたい」(f)「あ」の1文字 を打ったときの候補の件数と行の中身、(g) 候補を選んだときの行き先、(h) 上下キーで選んでの Enter と選ばない Enter の分かれ、を `## 経過` に表で書く。AI への質問は送らない（本番の AI 検索は IP ごとに1日10問・全体で200問の枠を使い、今日の告知動画の撮影に残すため。送ったときに AI へ渡ることは、テストと送る処理のコードで確かめる）。PRP へ知らせる「候補の出方」（何文字目から出るか・行に何が出るか・送ったときの動き）を `## 報告` の「判断が必要なこと」の前に3行で書く

止まる条件

* 前提の「今の作り」が実物と食い違い、形の案のどれかが成り立たない
* 未マージの work/ ブランチが `assets/nav.js`・`assets/top_ask.js`・`assets/search_match.js` の同じ関数を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く）。docs/notes・docs/decisions の衝突は、両方の変更が両立するとき（追記どうし・隣り合う行）は両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突は除く）
* 同じ論点の着手中のコメントが、ほかのセッションから #707 にある
* 既存のテスト（`test_ask_cards`・`test_ask_panel_is_as_wide_as_the_body_panel` ほか）が、今回の変更で落ちて直せない
* 作り終えたら、プレビューの確かめの後に判断待ちで止まる（マージしない）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（仮置きした形はすべて「判断が必要なこと」に書く）
* マージは冒頭の「マージ:」の行のとおり（マージしない）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1207-AIC-80.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 同じ Chat-Ref のコミット: なし。#707 は open、ほかのセッションの着手中のコメントは無い。
- 0章ゲート（`git branch -r --no-merged origin/cloudflare` の9本と cloudflare の差〈`origin/cloudflare...<branch>`〉で、3つのファイルを変えているもの。push 後の 2026-12-07 に取り直した）:

  | ブランチ | ファイル | 関数 | 最後のコミットの日付 |
  |---|---|---|---|
  | work/1207-aic-suggest（この指示） | `assets/nav.js`・`assets/top_ask.js` | `buildAsk()`・`initAsk()` ほか | 2026-12-07 |

  ほかの8本（work/1103-ryo5・1115-rsc-autowrite・1130-prp-pre・1204-prp-nenpyo・1205-top・1207-flt・1207-flt-live・1207-flt-title）は3つのファイルを変えていない。前提に挙がった work/1101-prp-pub・work/1203-aic・bil・bks・lvp・prp・prp-s1・prp-yt はリモートに無い（マージ済みで消えた）。
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）の欠け: なし。

### 前提の確かめ（手順1）

- 前提の「今の作り」は実物と合っていた。違いは2点で、どちらも止まる条件ではない:
  - `pro/search.json` は配列でなく `{"players": [...]}`（1,098 行。列は 名前・読み・ローマ字・空・鳳凰戦の今のリーグ・所属・入会期・写真・slug・〈改名の前の名前〉）。
  - houou/ の候補の部品（`.mj-houou-suggest` ほか）の CSS は `style.css` の全体の規則。ただし「（所属・入会期）」とリーグの色・大きさは `.mj-race` などの中でだけ決まる変数を使うので、ナビの欄では効いていなかった（レビュー1回目の指摘で直した。下の「レビュー」）。
- `assets/search_match.js` は 1,238 ページのうち 1,156 ページが読む（top/・log/ などは読まない）。ナビの欄はすべてのページに出る。
- `assets/top_ask.js` の受付を止める処理 `close()` は入力欄も `disabled` にしていた。決定「常に出す」と合わせるには欄を打てるまま残す必要がある。

### 作ったもの（手順2、0272856638）

- `assets/nav.js`: 入力欄に combobox の属性、欄の下に `ul#mj_nav_ask_suggest.mj-houou-suggest`（listbox、`hidden`）。
- `assets/top_ask.js`:
  - 純関数 `suggestIndex`・`suggestPlayers`・`proUrl`・`enterChoice` と `SUGGEST_MAX`（10。`league.js` の `MAX_SUGGEST`）を export。
  - `pro/search.json` の fetch を写真の索引と共有（`loadIndex()`。読むのは1回）。
  - `search_match.js` は、先に読んだページではそれを使い、無いページでは初めて要るときに `<script>` を足して読む（`loadSearch()`）。`LoadOrderTest` の対象外（動的な読み込み）。
  - 候補の行・キー操作は形の案のとおり。Esc は候補だけを閉じ、`stopPropagation` で欄ごと閉じない。
  - `close()` は送るボタンだけを止め、欄は打てるまま（`closed` の旗で送信を止める）。
- テスト:
  - `scripts/tests/test_top_page.py` の `TopAskJsTest` に7件（実物の索引と照合の規則で 白鳥・しらとり・shiratori・シラトリ・「白鳥 翔」・指示文の例の旧名 → 今の名前の1件、並びと10件、質問の文・空・居ない名前で 0件、索引の行の選び方、行き先の URL、Enter の分かれ、送信と `close()` の形）。直す前の `top_ask.js` では7件とも落ち、直した後は通る。
  - `scripts/tests/test_player_parts.py` の `test_ask_cards`: 「`mj-houou-suggest-photo` を使わない」の検査を、ファイル全体からカードの関数（`initialMark`・`photoMark`・`playerCard`）の本体に狭めた（同じファイルの候補は 32px の丸を使うため）。
  - `python3 -m unittest discover -s scripts/tests`: 2,707 件 OK（`test_ask_cards`・`test_ask_panel_is_as_wide_as_the_body_panel` を含む）。
- 文書: `docs/notes/ask-worker.md`（「入力中の選手名の候補」の段落と構成の表）、`docs/notes/design.md`「共通ナビ（新しい形）」に1文。
- ローカル（`python3 -m http.server`、/api/ask は Playwright の route で作り物）で top/（`search_match.js` を読まない）と houou/（読む）を確かめた: 候補は出る。選ばない Enter は `{"question":"白鳥","contest":"all","context":null}` を送り、選んで Enter は `/pro/sho.shiratori.23/` に移った。


### プレビューでの確かめ（手順3、e5b228e934 のプレビューのビルド success）

- Workers Builds: mj（プレビュー）success。headless Chromium（UA に `mj-internal`）で、プレビューの版の URL の /top/（`search_match.js` を読まないページ）と /houou/（読むページ）を 360px と 1280px で開いた。
- `/api/ask` と `/api/ask/status` は Playwright の route で作り物にした（`/api/ask` は「作り物の応答」を返す。ほかの `/api/*` は止める）。本番の AI には送っていない（4回とも、作り物の外へ出た `/api/*` の要求は0件）。
- 行の中身は形だけを書く（名前に結びつく所属・入会期の値は書かない）。行は「写真（32px）・名前（所属・入会期）・右端に鳳凰戦の今のリーグ（無い人は空）」。

| 打った語 | 360px /top/ | 1280px /top/ | 360px /houou/ | 1280px /houou/ | 1件目の行 |
|---|---|---|---|---|---|
| (a)「白鳥」 | 1件 | 1件 | 1件 | 1件 | 白鳥翔・写真・（所属・入会期）・リーグ |
| (b)「しらとり」 | 1件 | 1件 | 1件 | 1件 | 同上 |
| (c)「shiratori」 | 1件 | 1件 | 1件 | 1件 | 同上 |
| (d) 指示文の例の旧名 | 1件 | 1件 | 1件 | 1件 | 今の名前で出る・写真・（所属・入会期）・リーグ |
| (e)「白鳥翔について知りたい」 | 0件（枠は出ない） | 0件 | 0件 | 0件 | — |
| (f)「あ」 | 10件 | 10件 | 10件 | 10件 | 先頭一致の10件（索引の並び） |

| 操作 | 結果（4回とも同じ） |
|---|---|
| (g) 候補を押す（「白鳥」の1件目） | `/pro/sho.shiratori.23/` へ移り、題名は白鳥翔の連盟プロのページ |
| (h-1) 「白鳥」で候補を選ばずに Enter | 移らない。`/api/ask` に `{"question":"白鳥","contest":"all","context":null}`（/houou/ では `context: "houou"`）が1回渡り、欄の下に作り物の応答が出た |
| (h-2) 「白鳥」で ↓ を押して Enter | `aria-activedescendant` が `mj_nav_ask_option_0` になり、`/pro/sho.shiratori.23/` へ移った。`/api/ask` への要求は増えない |

- 画面（360px・1280px、(a) のとき）: 候補の枠は入力欄のすぐ下で、欄の面（本文の面と同じ幅）の中に収まり、注意書きの行を下へ押す。ページの JS のエラー（pageerror）は4回とも0件。


### レビュー（1回目、新しい文脈のサブエージェント、0272856638）

- 要修正2件・任意5件。直したもの（0794429c05）:
  - 要修正1: 選んでいないときに ↑ を押すと下から2番目が選ばれた（`(active - 1 + n) % n`）。`assets/live.js` と同じ式の純関数 `nextActive()` にし、node のテスト（↓ で先頭・↑ で末尾・端で回る）を足した。
  - 要修正2: ナビの欄では「（所属・入会期）」とリーグが名前と同じ 16px の黒だった（変数 `--mj-race-muted`・`--mj-race-s` が `.mj-race` の外で未定義）。`.mj-nav-ask-panel` に `.mj-title-results` と同じ値を渡し、検査を足した。直した後、ローカルの /top/・/houou/ で 13px・`rgb(85, 85, 85)`（houou/players/ の候補と同じ）。
  - 任意3: ソースの並びを見るだけの Enter の検査を外し、`nextActive()` の検査と `close()`・送信の形の検査に置き換えた。
  - 任意4: 欄を開き直すと前の語の候補がすぐ出た。focus では索引を読むだけにした（league.js・live.js と同じ）。
  - 任意5: 読めなかったときにページを読み直すまで候補が出ないことに `簡略化:` のコメントを足し、索引の読み方の古いコメントを直した。
  - 任意6: 頭文字の丸を作る処理の重なりを `suggestInitial()` にまとめた。
  - 任意7: ask-worker.md の「IME の変換中は候補を動かさない」を「変換中のキーは候補に使わない」に直した。決定の参照（operations.md の 2026-12-07）は 51d3e31925 で足してある。
- 範囲外で見つかったもの: `assets/league.js` の「選手を探す」も ↑ で下から2番目が選ばれる（houou/players/ で `houou_option_8`）。この指示では直さない（「判断が必要なこと」）。
- 新しい2件の検査は、直す前のコード（0272856638）では落ち、直した後は通る。`python3 -m unittest discover -s scripts/tests`: 2,709 件 OK。

### レビュー（2回目、同じサブエージェント、0794429c05）

- 要修正なし。1回目の7件は直っていて、直したことによる新しい不具合は無い。
  - 確かめた範囲: 索引の読み込みを 1.5 秒遅らせても、打った後に候補が出る。欄の中の54要素の計算済みスタイルを直す前と比べ、差は0件（/top/・/houou/・濃色の /wayhome/）。
- 任意2件。往復の上限（2回）に達したので直さず、「判断が必要なこと」に回した。
  - (1) 語が入ったまま欄を開き直して ↓ を押しても、候補の枠は開かない（`assets/live.js` と同じ動き）。
  - (2) 初めて欄を開いた直後、`top_ask.js` を読み終える前に打ち終えた分は、次のキーを打つまで候補にならない。前のコミットからある動き。

### プレビューでの確かめ（直した版、986ec7b90a のプレビューのビルド success）

- 上の (a)〜(h) を、/top/・/houou/ の 360px・1280px で取り直した。件数・行き先・Enter の分かれは1回目の表と同じ。`/api/*` で作り物の外へ出た要求は0件、pageerror も0件。
- 直したところ（360px、/top/・/houou/）:
  - 「あ」で ↑ を押すと末尾（`mj_nav_ask_option_9`）が選ばれる。
  - 「（所属・入会期）」は 13px・`rgb(85, 85, 85)`。
  - 欄を閉じて開き直したとき、前の語の候補は出ない。

### 手順の外れ

- `docs/decisions/operations.md` への追記（51d3e31925）を、Write・Edit ではなく、シェルの引用符付き heredoc で書いた（CLAUDE.md「文章をシェル経由で書かない」）。展開される文字は含まれず、中身は書いたとおり。

## 報告

- 状態: 完了 / 続き: CHAT-1207-AIC-81（この指示の成果物は AIC-81 の直しと一緒に、CHAT-1207-AIC-82 で cloudflare 098abd3248 へマージした）
- ブランチ: work/1207-aic-suggest
- ログ: https://github.com/retroeater/mj/blob/work/1207-aic-suggest/docs/logs/CHAT-1207-AIC-80.md
- 比較URL: https://github.com/retroeater/mj/compare/7233b9c78c...work/1207-aic-suggest
- 確認用URL: プレビューあり（URL は最終報告）。確かめたのは /top/ と /houou/ の 360px・1280px。この版で見える印: ナビの AI 検索の欄に「白鳥」と打つと、欄のすぐ下に「白鳥翔（所属・入会期）」の1行が出て、右端に鳳凰戦のリーグが出る
- マージ: 未（指示どおり判断待ちで止まった。成果物は 0272856638 と 0794429c05、決定は 51d3e31925）
- issue: #707 に着手中のコメントと、判断待ちで止まったことのコメントを書いた
- PRP へ知らせる候補の出方:
  - 何文字目から: 1文字目から出る（「白」で出る）。照合するのは欄の語の全体なので、「白鳥翔」までは候補が出て、「白鳥翔に」と打ち足すと消える
  - 行に出るもの: 写真（無い人は頭文字の丸）・名前（所属・入会期）・右端に鳳凰戦の今のリーグ。10件まで出る（先頭一致の後に部分一致）
  - 送ったときの動き: 候補を選ばずに Enter または「質問する」で送ると、今のとおり AI に聞く（候補が1件でも Enter だけでは選ばれない）。候補を押すか ↓ で選んで Enter を押すと、その選手の連盟プロのページへ移る
- 判断が必要なこと:
  - マージの可否と時期（指示どおり。pro/ の告知動画の撮影に合わせる）
  - 形の案のとおりに仮置きしたもの:
    - 照合・並び・件数は houou/ の「選手を探す」と同じ（1文字目から、先頭一致 → 部分一致、10件）
    - 0件のときは何も出さない
    - 欄の語の全体で照合する
    - 選んだときだけ移る（候補が1件でも Enter は AI に聞く。IME の変換中のキーは候補に使わない）
    - 索引は欄に触れた・打ったときに読み、写真と同じ fetch を使い回す（読めなければ候補なし）
    - 写真が無い人は頭文字の丸
  - Code が決めたもの:
    - `assets/search_match.js` を読まないページ（1,238 ページのうち 82）では、`top_ask.js` が初めて要るときに `<script>` を足して読む（読むページではそれを使う）
    - 上限・使えないときも欄は打てるままにし、送るのだけ止める（今までは欄も打てなくしていた。決定「常に出す」に合わせた）
    - Esc の1回目は候補だけを閉じ、2回目で欄を閉じる
    - 候補を出すのは打ったときだけ。欄を開き直したときや、欄に戻ったときは、前の語では出さない（↓ でも開かない。`assets/live.js` と同じ）
    - 候補の枠は入力欄のすぐ下に出て、注意書きの行と答えを下へ押す（上に重ねない）
    - 既存の検査 `test_ask_cards` の「32px の丸を使わない」を、ファイルの全体からカードの3つの関数の本体だけに狭めた
  - 直していないもの:
    - 初めて欄を開いた直後に `top_ask.js` を読み終える前に打ち終えると、次のキーを打つまで候補が出ない（レビュー2回目の任意(2)）。撮影で、開いてすぐ一気に打つと候補が遅れて見える場合がある。直すなら、候補を動かし始めた時点で欄に語があり、欄にフォーカスがあれば1回描く
  - 範囲外: houou/ の「選手を探す」（`assets/league.js`）も、何も選んでいないときに ↑ を押すと下から2番目が選ばれる。ナビの欄の候補では直した。league.js を直すかどうか
- 未確認の項目:
  - 実機（iPhone・Android）のタップと日本語の変換中の見え方。確かめたのは headless Chromium だけ
  - 本番の AI への送信。指示どおり送っていない。作り物の応答と、テスト・送る処理のコードで確かめた
- エラー: なし（手順の外れ1件は `## 経過`「手順の外れ」）

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj da1e26de）: https://github.com/retroeater/mj-logs/tree/main/guide/da1e26de

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/da1e26de/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/da1e26de/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/da1e26de/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/da1e26de/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/da1e26de/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/da1e26de/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/9961f55d.md
