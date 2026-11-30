# CHAT-1130-PRP-23

- 着手日時: 2026-11-30
- 対象issue: #641
- ブランチ: work/1130-prp-pre
- 着手時HEAD: a1e0db48e

## 指示

【Claude作成】Claude Code 向け指示：pro/ の中だけで効く直し（「すべて」のリンク・今後の予定・★の案内と注記・title・旧名の検索・検索語の URL ほか）を作業ブランチに入れ、プレビューで止まる
Chat-Ref: CHAT-1130-PRP-23
マージ: 判断待ちで止まる（平野さんがプレビューを見てから、別の指示でマージする。公開の前に入れる変更を同じブランチに重ねてから、まとめて確認する）
貼る時機: いつでも（新しいセッションを推奨。CHAT-1130-PRP-22 と同時に動かしてよい〈ブランチが別〉）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1130-prp-pre を使う（公開の準備の work/1101-prp-pub とは分ける。work/1101-prp-pub はこの指示では変えない）。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1130-prp-pre origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる。取り込みで両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。生成されたページだけの衝突は、取り込んだ後のスクリプトで生成し直して解く。それ以外の衝突は解かずに止まる

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1130-PRP-21 のレビュー（そのログの `## 経過`「5. レビューの表」。番号はその表）で pro/ がほかのページとずれていた点のうち、pro/ の中だけで効くものを直す。pro/ は未公開（noindex）のまま。平野さんがプレビューで確かめてから本番に入れる。

### 決定（2026-11-30、平野さん）
- L1: 個別ページの「放送対局」の面に、live/ の `?player=<名前>` の「すべて（N件）」を付ける（件数はその面の対局の数と合わせる）。今の `?q=<名前>` のリンクは残す
- T6: 個別ページの「今後の予定」を top/ の「お気に入りの予定」とそろえる。日付に今日・明日の語、今日の行の強調、「ほかN件」は「もっと見る」に変える（最初は5件、押すと残りを全部開く、開いた件数の読み上げ、開いた最初の行へフォーカス）
- T7: ★の空の案内を「お気に入りの選手はまだいません。選手のページの ☆ で追加できます」にする
- K11: pro/ のトップの末尾に、★の保存についての短い注記を、log/ の「利用条件・出典」と同じ折りたたみ（`<details>`）で置く。趣旨は「お気に入りはこの端末のブラウザにだけ保存されます（ほかの端末には引き継がれません）」。データの時点（「毎朝更新」など）は書かない（別の課題にした）
- E1: pro/ のトップの title だけ「連盟プロ一覧 | 日本プロ麻雀連盟 | ryoei.pro」にする。h1 と og:title は「連盟プロ」のまま。個別ページの title（「<名前> | 連盟プロ | …」）は変えない
- L6: 改名した選手の旧名でも pro/ の検索で引けるようにする（表示は今の名前のまま。live/ の `search_text()` と同じ元）
- T15: 検索欄の語を `?q=` としてアドレスバーに書く（live/ のトップと同じ replaceState の形）。すでに書いていれば作業なしと報告する。「/」キーの近道と件数の文は、pro/ の今の動きを確かめて報告するだけ（下の L4 を除き変えない）
- 進め方: 公開の前に入れられる変更をまずすべて入れてプレビューで確認し、問題が無ければ本番に反映する

### 前提（チャット側。平野さんの決定ではない）
- 次は PRP-21 の表で「援用できる」とされた直しで、平野さんには「判断の要らない直しも入れる」とだけ伝えてある。プレビューで見てもらう前提で入れる: L3（個別ページの放送対局の行に、すべての動画がメンバー限定のときの札。pro/ の地に合う色の規則は pro/ のクラスに限って足す）・L4（絞り込みで0人のときだけ、見える文「該当する選手はいません」を出す。読み上げの「N名」は今のまま）・S12（個別ページの名前の面の写真の `loading` を、最初に見える写真として `lazy` でなくする）・S15（個別ページの説明文〈meta description・og:description・本文末尾〉を、そのページにある節の名前だけを並べる形にし、何も無い人はその一文を外す）・L21（`docs/new-page-checklist.md` の URL パラメータの表の `q`・`player`・`from` の行）・S5 のうち `docs/notes/pro-pages.md` の節
- L1 の実況・解説の面: live/ に実況・解説だけで絞る指定があるかを `assets/live.js` で確かめて報告する。無ければ下のリンクは今の `?q=` のまま。あっても、この指示では使わずに報告する（使うかは平野さんに伺う）
- T6: 今日・明日の語は日付で変わるので JS で書く（`assets/top.js` の形を読み、同じ語・同じクラスの考え方にそろえる。top/ の側のファイルは変えない。共通の部品に出す必要があるなら、出さずに報告する）
- K11 の文言・置き場所は案。log/ の `<details>` の形（キーボードで開ける、(i) のアイコンは使わない）に合わせる
- `.mj-pro-*` のクラスと `lib/sns_icons.py` は top/・帯の質問欄・saikyo/players も使っている（PRP-21 の T10）。pro/ の CSS を直すときは、その3つの見た目が変わらないことを確かめる
- 本番（ryoei.pro）へのリクエストは、この指示の全体で20件まで、1分に10件以下（CLAUDE.md）

## 手順
1. 個別ページの直し（L1・T6・L3・S12・S15）を入れ、検査を足す（足した検査は修正前のコードで失敗することを確かめる）
2. トップの直し（T7・K11・E1・L6・T15・L4）を入れ、検査を足す。docs（L21・S5）を直す。pro/ を Actions の生成（`regenerate-page.yml`、`target_page: pro_pages`）で作業ブランチに作り直す
3. 確かめ: テスト（`python3 -m unittest discover -s scripts/tests`）。生成物の差分を種類ごとに数えた表（見込み: pro/ のトップ・個別ページ・`search.json`。ほかのページの生成物は 0）。プレビュー（付かなければローカル）で、pro/ のトップ・予定が5件以上の選手の個別ページ・何も節の無い選手の個別ページ・旧名のある選手の検索を、360px と広い幅・ライトとダークで見る。top/・帯の質問欄・saikyo/players の見た目が変わらないこと。新しい文脈のサブエージェントの差分レビュー（CLAUDE.md「判断・作業の原則」）。上の「決定」を docs/decisions/pros.md に足す

スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる

## 止まる条件
- 生成した pro/ の全ページに `<meta name="robots" content="noindex">` が残っていない（1件でも無い）
- 生成物の差分が pro/ の外に出た（毎朝の生成などで動いた差分として分けられるものは除き、分けたものを書く）。または `navbar.js`・`llms.txt`・`sitemap*.xml`・`_redirects`・`wrangler.jsonc`・`workers/`・`.github/workflows/` が origin/cloudflare から変わっている
- top/・帯の質問欄・saikyo/players の見た目が変わる
- テストが1つでも落ちる、または `regenerate-page.yml` の `check`（`pro_pages`）で止まる理由が出た（一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない）
- 未マージの work/ ブランチ（work/1101-prp-pub を除く）が、変えるファイルの同じ行・関数・節を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く。重なる対象だけ外して進め、全部が重なるときだけ止まる）
- この指示では `cloudflare` へマージしない

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。プレビューの URL はターミナルにだけ書く。報告に、平野さんがプレビューで見るページと見どころ（上の決定・前提の番号ごと）を表で書く
- マージは冒頭の「マージ:」の行のとおり（しない）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1130-PRP-23.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 0. 着手前の確認

- 「指示」欄の末尾は指示文の最後の行と一致。同じ Chat-Ref のコミットは無い（`git log --all --grep` は0件。最初に1行出たのは同じコマンドで出した origin/cloudflare の先頭 a1e0db48e の表示）。冒頭の雛形の行（Chat-Ref・マージ・貼る時機・共通手順）はそろっている。#641 は open
- 作業ブランチ: work/1130-prp-pre はローカルにもリモートにも無かったので `git checkout -b work/1130-prp-pre origin/cloudflare`（a1e0db48e）。ログを先に push（991869158）。この指示では `origin/cloudflare` の取り込みはしていない（作ったときの cloudflare のまま）
- 0章ゲート: #641 の本文（PRP-22 で書き直した「公開の前に入れる」）と指示の範囲は合っている。CLAUDE.md 23,298 バイト・handover.md 23,826 バイト（警告域の 26KB より下）。触るファイル（`generate_pro_pages.py`・`assets/pro.js`・`assets/league.js`・`style.css`・テスト・`docs/notes/pro-pages.md`・`docs/new-page-checklist.md`）を変えている未マージの work/（work/1101-prp-pub を除く）は2本: work/1028-lgn（`new-page-checklist.md` の URL パラメータの一覧に log/ の1行〈cloudflare にはもう入っている〉・`style.css` の末尾に log/ の節）と work/1104-lgn-policy（`style.css` の末尾。/policy/ は作らない決定で cloudflare へ入らない）。どちらも別の行・節なので進めた
- #641 に着手中のコメント（issuecomment-7269308469）

### 1. 実装（fbf408295・13bb6dd02）

- `scripts/generate_pro_pages.py`
  - L1: `live_cards()` が対局者として出た対局の数も返す（live/ の `data-players` と同じ `page.people("players")` の現在名）。「放送対局」の面の下に「すべて（N件）」（`/live/?player=<名前>`）。今の `?q=` のリンクは残し、最後の面の下に1つ。**語を「すべて（N件）」から「名前で検索（N件）」に変えた**（同じ面に「すべて」が2つ並ぶため。判断が必要なことに書いた）
  - L1 の前提の確かめ: `assets/live.js` の `?player=` は対局者だけ（`entry.players.includes(...)`、data-players は対局者の名前）。実況・解説だけで絞る指定は無いので、実況・解説の面の下は今の `?q=` のまま
  - T6: 予定は全部の行を焼き、「ほかN件」をやめて「もっと見る」のボタン（top/ と同じ `mj-houou-card mj-houou-ask-more` と下向きの山形）と読み上げの `#pro_plans_status` を置く。`data-plans="5"`
  - L3: `Card` に `members`（`page.all_members`）を足し、日付の後ろに `members.badge_html()`
  - S12: `photo_html(..., lazy=True)` の引数を足し、名前の面だけ `lazy=False`（top/ の呼び出しは既定のまま）
  - S15: `description_of()` はページにある節（成績・獲得タイトル・放送対局）の名前だけを並べ、どれも無ければ「…へのリンクをまとめています。」を出さない
  - E1: `TOP_LIST_TITLE`「連盟プロ一覧 | 日本プロ麻雀連盟 | ryoei.pro」を <title> に、og:title は `TOP_TITLE`（今の値）を `og_title` で渡す
  - T7: `FAV_EMPTY` を「お気に入りの選手はまだいません。選手のページの ☆ で追加できます」に
  - L4: `#pro_none`「該当する選手はいません」（hidden）
  - K11: 説明文を `<div class="mj-lead">` で自前に出し、文末に `<details class="mj-log-terms">`「お気に入りの保存」（log/ と同じクラス。(i) のアイコンなし）
  - L6: `old_names(book)`（「別名」シートの区分「登録名変更」の 変換前 → 変換後。訂正は入れない）を `Site.olds` に持ち、`search.json` の10列目（旧名のある人だけ）
- `assets/pro.js`: `setupPlans()`（過ぎた行を隠す → 残りの最初の5件 → 「もっと見る」で全部、`N+1〜M件目を表示しました` を読み上げ、開いた最初の行へフォーカス。今日・明日の語と `.is-today`。`planDayWord()`）、`#pro_none` の出し分け、検索欄の語を `?q=` に（`topQuery()`。絞り込みのクエリの後ろ。開いたときに `?q=` を検索欄へ入れる）。top/ の `assets/top.js` は変えていない（同じ語・同じクラスの考え方を pro.js に書いた。共通の部品は作っていない）
- `assets/league.js`（共有の部品）: 索引の10列目（旧名の配列）があれば引く語に足す1行。houou/ などの索引は9列以下なので動きは変わらない
- `style.css`: 今日の行の日付を紺の太字・「メンバー限定」の札の白地の色（暗い配色は濃色の地の値）・札のある日付の行だけ折り返す規則。**どれも `.mj-pro[data-pro="player"]` に限った**（top/ の外枠も `mj-pro` を持つため）。使われなくなった `.mj-pro-plan-more` を消した
- T15 の確かめ（変えていないもの）: pro/ のトップに「/」キーで検索欄へ移る近道は無い（`assets/league.js`・`assets/pro.js` に `/` のキーの処理が無い。live/ にはある）。件数の文は読み上げ用の見えない「N名」（`#pro_count`、`role="status"`）だけで、見える件数の文は無い。どちらも変えていない（L4 の0人の文だけ足した）
- docs: `docs/notes/pro-pages.md`（トップの `?q=`・旧名・0人の文・title・注記、個別ページの予定・放送対局のリンク・札・写真・説明文、★ の案内の語、「SKN との重なり」の節〈S5〉）・`docs/new-page-checklist.md`（`q` の行を live/ のトップ・pro/ のトップに直し、`player`・`from` の行を足した〈L21〉）

### 2. 検査

- `scripts/tests/test_pro_pages.py`: 既存の4件を新しい形に直した（`live_cards()` の4つ目の値・`?q=` のリンクの数え方・説明文の `<div>`・予定の全部の行と「もっと見る」）。足した: `test_all_played_link_in_player_panel`（L1）・`test_members_badge_only_when_all_members`（L3）・`AlignTest` の5件（S12・S15・E1・T7/L4/K11・L6）
- `scripts/tests/test_pro_js.py`: `AlignJsTest`（`planDayWord()` の今日・明日・月をまたぐ・ほか、`topQuery()`）
- 修正前のコード（a1e0db48e を `git archive`）に新しいテストを入れると FAIL 7・ERROR 5（足した検査と直した検査はすべて落ちる。`test_more_link_under_last_panel` だけは `?q=` の行き先が同じなので修正前でも通る）
- 全体: `python3 -m unittest discover -s scripts/tests` 2,389件 OK（CSS の直しの後も OK）

### 3. 生成（`regenerate-page.yml`、`target_page: pro_pages`）

- 起動の前に、動いている・待っている実行が無いことを確かめた（`actions/runs?status=in_progress|queued` が0件）。`pro_pages` の生成はスプレッドシートとカレンダーを読むだけで書かない（`generate_pro_pages.py` に書き込みの呼び出しが無い。カレンダーは `calendar.readonly`）
- `check: true`（run 46357706650）success → 本生成（run 46357849019）success、コミット 94757aadf
- 差分（fbf408295..94757aadf）: 1,100 ファイル、すべて pro/ の中

| 種類 | 件数 |
|---|---|
| pro/index.html（トップ） | 1 |
| pro/<slug>/index.html（個別ページ） | 1,098（全員。説明文・予定のボタン・放送対局のリンクが変わるため） |
| pro/search.json | 1 |
| pro/plans.json | 0（中身が同じ） |
| pro/ の外の生成物 | 0 |

- 止まる条件の確かめ: pro/ の 1,099 ページすべてに `<meta name="robots" content="noindex">` がある（欠け0件）。`navbar.js`・`llms.txt`・`sitemap*.xml`・`_redirects`・`wrangler.jsonc`・`workers/`・`.github/workflows/` は origin/cloudflare から変わっていない（`git diff --stat` が空）
- 生成物の中身: 旧名のある人 21名（例 石渡正志 ← 石渡正譲）。説明文の一文が無い人 353名（PRP-21 の S15 の数と同じ）。「すべて（N件）」（`?player=`）のある人 462名。札のある人 287名。予定が6件ある人 2名（優月みか・阿久津翔太）
- 「すべて（N件）」の N を live/index.html の `data-players`（965行）で数え直した数と、41名（無作為 40名と白鳥翔）で突き合わせて全員一致

### 4. 見た目の確かめ

- プレビュー（Workers Builds、94757aadf のビルド success）で、pro/ のトップ・予定が5件より多い選手（優月みか）・何も節の無い選手（山中翼）・白鳥翔・旧名での検索を、360px と 1280px × ライトとダークで見た（Playwright、UA に mj-internal。本番へのリクエストは0件）
  - トップ: title「連盟プロ一覧 | …」、横スクロールなし。「お気に入りの保存」を押すと注記が開く。`?joined=30&league=A1` で「該当する選手はいません」が見え、読み上げは「0名」。「石渡正譲」で候補に「石渡正志（東京・7期）」が出て、アドレス欄が `/pro/?q=石渡正譲` になる
  - 優月みか: 見える予定は5件（1件目「今日 16:00」が紺の太字）と「もっと見る」。押すと6件、読み上げ「6〜6件目を表示しました」、フォーカスは6件目の行
  - 山中翼: description は「日本プロ麻雀連盟の山中翼（関西・25期）。」だけ
  - 白鳥翔: 「すべて（106件）」→ `/live/?player=白鳥翔`、「名前で検索（162件）」→ `/live/?q=白鳥翔`。札4つ。名前の面の写真に `loading` なし
- 見つけて直したこと: 360px で、放送対局の行の日付の後ろの札が「…」で切れて見えなかった（行は題と日付を1行に収める規則）。札のある日付の行だけ折り返す規則を足した（13bb6dd02。live/ の段のカードの日付の行と同じ形）。ローカルで、札が行の中に収まること（360px・1280px、ライト・ダーク）と色（ライト #1a5d2b / #e3f1e6、ダーク #8fd19e / #1d3524）を確かめた。この直しはプレビューのビルドの後なので、プレビューでは次のビルドで見える
- top/・帯の質問欄（top/ でナビの AI 検索を開いた状態）・saikyo/players（`?name=白鳥翔`）を、origin/cloudflare と今のブランチをそれぞれローカルで配信して、360px・1280px × ライト・ダークの12通りで画素を比べ、すべて差なし（CSS の直しの前と後の2回。時計は固定、外部の画像は止めた）

### 5. 差分レビュー（新しい文脈のサブエージェント、2回）

- 1回目（対象 `git diff 991869158 13bb6dd02`。観点: JS の境界・URL の組み立てとエスケープ・league.js の共有の影響・CSS のセレクタが top/・saikyo/ に当たらないか・テスト・docs の食い違い・最小の変更）: must-fix なし。should-fix 5件:
  1. `?q=` で開いたとき値を入れるだけで、✕ も候補も出ない（docs の記述とも食い違い）→ 値を入れて `input` を送る形に直した
  2. ✕ を押しても `?q=` が残る（league.js の ✕ は `input` を送らない）→ ✕ のクリックで URL を書き直す（league.js のリスナーが先に動く）
  3. `plans_json()` の docstring に古い関数名 `hidePastPlans()` → 直した
  4. `setupPlans()` の分岐の検査が無い → DOM を使わない `planView()`・`moreStatus()` に分けて検査を足した（7件で過去1件・ちょうど5件・全部過去・0件・読み上げの文）
  5. `docs/notes/pro-pages.md` の「SKN との重なり」の節は狙いと関係ない → 指示文の前提「S5 のうち docs/notes/pro-pages.md の節」の作業なので直していない
  - nit: テストのクラスが `__main__` の後ろ → 前へ移した。古い HTML（キャッシュ）に `#pro_none` が無いと止まる → ガードを足した。`input` ごとの `replaceState`（live/ は 120ms まとめる）・`planDayWord()` が top.js の計算の書き直し → そのまま
- 直しを入れて確かめる途中で、`?place=東京&q=…` で開くと `place` がアドレス欄から消えることに気づいた（絞り込みを読む前に `input` を送っていた）。`?q=` の処理を絞り込みの適用の後ろへ移して直した（c7c0e8e4d。ローカルで `?place=東京&q=石渡正譲` が両方残り、✕ で `?q=` だけ消えることを確かめた）
- 2回目（対象 c7c0e8e4d）: must-fix・should-fix なし。nit 2件: (a) `?q=` で開くと、検索欄にフォーカスが無いまま候補の一覧が開いて残る（live/ のトップが `?q=` で絞った結果を出すのに合わせたなら、そのままでよい）→ 判断が必要なことに書いた (b) `writeUrl` は `#…` を付け直さない（ページ内リンクが無いので実害なし）→ そのまま
- 直しの後: テスト全体 OK。プレビュー（c7c0e8e4d のビルド success）で、白鳥翔の札が 360px で行の中に見えること、`/pro/?place=東京&q=石渡正譲` で ✕ が出て両方のクエリが残ることを確かめた
- コミット: fbf408295（実装）・94757aadf（生成）・13bb6dd02（札の折り返し）・c7c0e8e4d（レビューの直し）・023494e67（docs/decisions/pros.md）。c7c0e8e4d は JS・テスト・docstring・docs だけで、生成物は変わらない（docstring は出力に出ない）

## 報告

- 状態: 判断待ち / 続き: CHAT-1130-PRP-25 / 続き: CHAT-1201-PRP-32
- ブランチ: work/1130-prp-pre
- ログ: https://github.com/retroeater/mj/blob/work/1130-prp-pre/docs/logs/CHAT-1130-PRP-23.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1130-prp-pre
- 確認用URL: プレビューあり（URL は最終報告）。この版の印: pro/ のトップの title が「連盟プロ一覧 | 日本プロ麻雀連盟 | ryoei.pro」、白鳥翔の個別ページの放送対局の下に「すべて（106件）」と「名前で検索（162件）」
- マージ: 未（判断待ち。平野さんがプレビューを見てから別の指示で）
- issue: #641
- 判断が必要なこと:
  - プレビューで見てほしいページと見どころ（下の表）
  - L1 の `?q=` のリンクの語を「すべて（N件）」から「名前で検索（N件）」に変えた（`?player=` の「すべて（N件）」と同じ面に並ぶため）。語をどうするか
  - `?q=` で開くと、検索欄に語が入り、候補の一覧がフォーカス無しで開いたままになる（live/ のトップが `?q=` で絞った結果を出すのに合わせた）。候補は出さず ✕ だけにする形もできる（そのときは pro.js から league.js の部品に触る）
  - 「もっと見る」で1件だけ開いたときの読み上げは「6〜6件目を表示しました」（top/ の新着の番組と同じ文の形のまま）
  - マージの時機（公開の前に入れる変更を同じブランチに重ねてからまとめて確認、という指示の進め方のとおり）

| 見るページ | 番号 | 見どころ |
|---|---|---|
| pro/（トップ） | E1 | タブの題が「連盟プロ一覧」で始まる（後ろは今と同じ「日本プロ麻雀連盟」「ryoei.pro」）。見出しは「連盟プロ」のまま |
| pro/ の末尾の説明文 | K11 | 文末の下線の語「お気に入りの保存」を押すと「お気に入り（★）はこの端末のブラウザにだけ保存されます（ほかの端末には引き継がれません）。」が開く |
| pro/ の絞り込み「★」（お気に入りが0人の端末） | T7 | 「お気に入りの選手はまだいません。選手のページの ☆ で追加できます」 |
| pro/?joined=30&league=A1 | L4 | 「該当する選手はいません」が見える（読み上げの「0名」は今のまま） |
| pro/ の検索欄に「石渡正譲」 | L6・T15 | 候補に今の名前「石渡正志」が出る。アドレス欄が `?q=石渡正譲` になり、戻る・再読み込みで語が残る。✕ で消える |
| pro/mika.yuzuki.30/（今後の予定が6件） | T6 | 最初の5件と「もっと見る」。今日の行は「今日 16:00」で紺の太字（明日の行は「明日」）。押すと残りが開き、6件目へフォーカス |
| pro/sho.shiratori.23/ | L1・L3・S12 | 「放送対局」の下に「すべて（106件）」（live/ のトップで対局者として出た対局だけ）、実況・解説の下に「名前で検索（162件）」。メンバー限定の対局に緑の札（360px では日付の次の行）。名前の面の写真 |
| pro/tsubasa.yamanaka.25/（節の無い人） | S15 | ページ末尾の説明文が「日本プロ麻雀連盟の山中翼（関西・25期）。」だけ（「…へのリンクをまとめています」が無い） |
| 上の各ページを 360px と広い幅、ライトとダーク | — | 崩れ・色（札はダークで濃い緑の地） |
| top/・saikyo/players/ | — | 変わっていない（ローカルで cloudflare と画素が同じことを確かめた） |

- 未確認の項目: 本番での見え方（マージしていない）。iPhone など実機での見え方。プレビューのサムネイル・X の写真は外部の画像で、ローカルの比べでは止めた
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 47f7c6f5）: https://github.com/retroeater/mj-logs/tree/main/guide/47f7c6f5

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/47f7c6f5/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/47f7c6f5/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/47f7c6f5/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/47f7c6f5/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/47f7c6f5/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/47f7c6f5/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/47f7c6f5.md
