# CHAT-1219-SRV-70

- 着手日時: 2026-12-19
- 対象issue: #734
- ブランチ: work/1219-srv-img（origin/cloudflare から作った）
- 着手時HEAD: 1ed6a6b699（origin/cloudflare）

## 指示

【Claude作成】Claude Code 向け指示：出どころの画像3点（125_arr_hoso.png・avatar.svg・twitter.svg）をやめて既存の部品に代え、各話の代わりの絵の取りこぼしを直す

Chat-Ref: CHAT-1219-SRV-70

マージ: 判断待ちで止まる

貼る時機: いつでも（CHAT-1219-SRV-69・71 と別のセッションに貼ってよい。作業ブランチは別）

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1219-srv-img を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
出どころがフリー素材の画像3点を使うのをやめ、サイトに既にある部品に代える。あわせて、動画の各話のページで画像がすぐ失敗したときに代わりの絵に替わらない取りこぼしを直す（#734）。

### 決定（2026-12-19、平野さん）
- `img/125_arr_hoso.png`（動画のサムネイルが読めないときの代わりの絵）: 使うのをやめる。CHAT-1219-SRV-67 の判断1 の案A: 放送対局のページと同じ透明の 1×1 の GIF（data URI）にして、枠の灰色の地を見せる。画像のファイルは消す
- `img/avatar.svg`（写真の無い人の絵）: CHAT-1219-SRV-67 の判断2 の案A: 名前の頭の1字の丸（`.is-initial`）にそろえる。X の写真が無い人（最初から avatar.svg の人）は、生成のときに丸の `<span>` を焼き込む
- `img/twitter.svg`（段位戦の成績の詳細の X へのリンク）: CHAT-1219-SRV-67 の判断3 の案A: `scripts/lib/sns_icons.py` の `SNS_ICONS["X"]`（インラインの SVG、`currentColor`）に代え、暗い配色の `invert` の規則（style.css の `img[src$="twitter.svg"]`）を消す
- 各話のページの代わりの絵の取りこぼし（CHAT-1219-SRV-67 の判断5）: この指示で一緒に直す

### 前提（チャット側。平野さんの決定ではない）
- 使っている箇所・直し方の詳細・既存の形（LVP-66・log/ の透明 GIF、各 JS の `.is-initial`）は CHAT-1219-SRV-67 のログ `## 経過` の表と判断1〜3・5 の案のとおり。今の実物と食い違えば、その箇所だけ外して報告する
- リーグの図の顔（SVG の `<image>`）は丸の部品が無いので、図の中に丸と頭の1字を描く手当てが要る（SRV-67 の判断2 の悪い点）。形は Code が決めてよい。理由をログに書く
- 作り直しのページが多い（SRV-67 の見積もりで live/ 971・saikyo/ 667 など）。生成スクリプトは他の系列の受け持ちを含む（動画の系列・LVP・最強戦の系列〈SNU〉・PRP など）。変えた受け持ちの外のファイルと差分の要点を、受け持ちごとにログに書く（チャット側が伝言で見てもらってから、マージの指示を出す。CHAT-1209-SRV-13 と同じ形）
- 暗い配色の `invert` の規則を消すと style.css の宣言が変わる。2026-12-19 の決定で、style.css 7行目の `/*!` のコメントは「次に style.css の宣言を変える指示で一緒に直す」ので、この指示で直す（CHAT-1219-SRV-68 の判断1、文面は CHAT-1216-SRV-64 の要修正の案）
- 撮り比べ: 直した箇所は 390px・1280px の明暗で前後を撮ってログに添付する。直していないページで、既知のノイズ（CHAT-1213-SRV-55 などのログのとおり）のほかの違いが出ないことを撮り比べで確かめる。代わりの絵・頭の1字が出る状態は、写真・サムネイルの要求を落として作ってよい

## 手順
1. #734 に着手のコメントを書く（本文・状態・ラベルは変えない）。`git branch -r --no-merged origin/cloudflare` で、変えるファイルの同じ関数・行を変えている未マージの work/ が無いかを確かめる（重なる対象だけ外して進め、外したものと理由を報告に書く。全部が重なるときだけ止まる）
2. 上の4件を直し、style.css 7行目のコメントを直して `style.min.css` を書き直し、テスト（Python と node）を足して流す。足したテストは、確かめる対象を外すと落ちることを確かめる。作り直しが要るページを再生成する
3. 撮り比べ・差分だけのサブエージェントのレビュー（docs/notes/self-review.md）を行い、プレビューで確かめる。受け持ちの外のファイルの差分の要点を受け持ちごとにログに書き、判断待ちで止まる

## 止まる条件
- #734 が閉じている、同じ論点の open issue・他セッションの着手中コメントがある
- 未マージの work/ ブランチが、変えるファイルの同じ関数・行を全部の対象で変えている
- 直していないページの撮り比べで、既知のノイズのほかの違いが出た
- テストが通らない
- レビューで、決定の外の変更が要る指摘が出た（直さずに報告する）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1219-SRV-70.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認
- 同じ Chat-Ref のコミットは無かった。#734 は open。同じ論点の open issue は無く（検索で #257・#451 が出たが別の論点）、最新の着手中コメントは LGS-01（log/ の作業で別の論点）。#734 に着手のコメントを書いた
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）の欠けは無い
- 未マージの work/1204-prp-nenpyo・work/1215-prp・work/1219-lgs は style.css を変えているが、変えている箇所（5506・4563・6830 行付近の塊）は twitter の規則・7行目・足す規則と重ならない。生成スクリプト・JS の同じ関数を変えている未マージのブランチは無い。外した対象なし

### 直したこと（4e19fcdc5b）
1. 動画のサムネイルの代わり: `scripts/lib/wayhome.py` に `THUMB_FALLBACK`（透明な 1×1 の GIF。live/ の `THUMB_FALLBACK`・log/ の `BLANK_IMAGE` と同じ値）を置き、4番組の一覧（generate_video_wayhome・mtsuku・study・exam）と各話（generate_*_episodes）が使う。`img/125_arr_hoso.png` を消した
2. 人型をやめて名前の頭の1字:
   - 動画の各話のカード（Mつく・女流勉強会・プロテスト）: `wayhome.card_photo_html()` を足した。写真が無い人は `<span class="mj-saikyo-photo is-initial" role="img" aria-label="<alt>">頭の1字</span>`、ある人は `data-initial` 付きの img。見出しの丸は `wayhome.player_photo_html()`（写真が無い人は丸の span、`data-initial` から CSS が字を出す）
   - live/（`build_player_card`）・最強戦（`build_player_html`・未対局の行・`image_url()` は既定のアイコンを空に）・タイトル戦（`photo_card_html`）も同じ形。JS（live.js・saikyo.js・title.js）は写真が読めないとき `data-initial` から頭の1字の span に替え、カード（alt に名前）は role="img"・aria-label、行の丸（alt が空）は aria-hidden
   - `data-avatar`・`data-avatar-fallback` をやめた（houou・title・saikyo の焼き込みと、読む JS）
   - 四角いカードの頭の1字: style.css に `:is(.mj-saikyo-photo, .mj-title-holder-photo).is-initial`（地 `--mj-n-avatar`・字 `--mj-n-text`・字の大きさ 40cqi）と `[data-initial]::before`（JS が替えた後）を足した。形は四角いカードのまま（角丸の四角に字）。丸にはしていない（下の「判断」）
   - リーグの図の顔（league.js）: SVG の中なので span の部品は使えない。写真の下に `<g class="mj-houou-lg-initial">`（半径 13 の丸と頭の1字の text）を敷き、写真が無いときは image を置かず、読めないときは image を外して下の丸を見せる。理由: 図の中の顔は輪（ring）と同じ中心の丸なので、行の `.is-initial` と同じ色の丸を SVG で描くのが最も近い。読めない写真を差し替える処理（JS で要素を作り直す）より、敷いておいて外すほうが分岐が少ない
3. 成績詳細の X: `generate_rh_results_detail.py` が `SNS_ICONS["X"]` のインラインの SVG（16px、`fill="currentColor"`、role="img"・aria-label「<対局> X」）を出す。style.css の `img[src$="twitter.svg"]` の invert の規則を消した
4. 各話・一覧の取りこぼし: wayhome_episodes.js・video_wayhome.js の受け手を置いた直後の拾い上げを `img[data-initial], img[data-fallback]` にし、読み込み済みで壊れている data-fallback の画像も代わりに替える（`useFallback()` に分けた）。2つのファイルは同じ関数を持つ決まり（コメント）なので両方を直した
5. style.css 7行目の `/*!` のコメントを「同じ表の「怪しい」も1件ずつ確かめ、効かないものを消した(2026-12-15〜16、CHAT-1215-SRV-55〜61・CHAT-1216-SRV-64)」に直し、`python3 scripts/build_style_min.py` で style.min.css を作り直した

### テスト
- 足した・直したテスト: Python（test_live_pages・test_saikyo_pages・test_x_images・test_mtsuku・test_study・test_exam・test_wayhome_player_links・test_rh_results_detail・test_player_parts〈四角いカード・人型の無いこと・リーグの図の顔〉）、node（`live_photo.test.js`・`title_photo.test.js` を新設、`video_player_photo.test.js` に実行前に失敗したサムネイルの1件）
- 対象を外すと落ちるか: 対象を1件ずつ外した版でテストを流し、元に戻した（作業用のスクリプト。ファイルは毎回書き戻した）。11件すべて落ちた（live.js の aria-label・title.js の aria-label・wayhome_episodes.js と video_wayhome.js の拾い上げのセレクタ・rh の SVG・wayhome.py のカードと見出しの丸・league.js の頭の1字・live／最強戦／タイトル戦の data-initial）
- 再生成の後: `python3 -m unittest discover -s scripts/tests` は 3569 件 OK（skipped=1）。`node --test scripts/tests/js/*.test.js` は pass 328・fail 0（再生成の前。JS は再生成で変わらない）
- 再生成の前は test_player_parts の生成物を読む2件（四角いカード・人型の無いこと）が落ちていた（古い生成物を読むため。再生成の後に通った）
- 途中で、テストの実行と一緒に `git stash list` を書いたコマンドを mj-git-guard が止めた（コマンドごと実行されなかった）。その中のテストの追加が入っていなかったのを、対象を外す確かめで気づいて足し直した

### 再生成
- regenerate-page.yml を work/1219-srv-img で手動実行（対象: live_pages saikyo_pages title_pages houou_pages jwrc_pages ouka_pages wrcr_pages mtsuku mtsuku_episodes study study_episodes exam exam_episodes video_wayhome wayhome_episodes rh_results_detail）。run 50472338335 は success、コミット d25e61881e（1818 ファイル、+5175/−5175）
- 生成物の差分の行は、avatar・is-initial・data-initial・125_arr_hoso・透明 GIF・twitter.svg・SVG のほかに、`data-avatar`／`data-avatar-fallback` を外した行だけ（houou・jwrc・ouka・wrcr の players、saikyo_vs_view、title の年の一覧）。サイトマップは lastmod だけ
- 再生成の後、`*.html`・`*.json` に avatar.svg・125_arr_hoso・twitter.svg を読むものは0件。`img/avatar.svg`・`img/twitter.svg` を消した（a36197beef）
- docs/notes の部品の決まり（design.md「選手の部品」）と各系列の設計メモの「代わりの絵（img/avatar.svg）」を頭の1字に直した（16a2264588）。日付つきの経緯の節（video-wayhome.md の #215・#192 の節、static-generation.md の saikyo_mens、handover-archive）は当時の記述なので変えていない

### 撮り比べ
- 前: 本番（https://ryoei.pro）。後: プレビュー（work/ の別名。URL は最終報告）。390px・1280px × 明暗。外の画像の要求を落として代わりが出る状態にした（前は代わりの画像〈人型・125_arr_hoso〉の要求も落ちるので、壊れた画像の印と alt が出る）
- 直したページ（live の卓・最強戦の卓・プロテスト／Mつく／女流勉強会の各話・帰り道の一覧と各話・Mつくの一覧・title/ の入口・成績詳細）: カードは頭の1字、サムネイルは空の枠、見出しの丸は頭の1字。代表を docs/logs/CHAT-1219-SRV-70/ に置いた（左が前、右が後）
  - exam-card-dark-1280.jpg・live-card-light-390.jpg・saikyo-card-light-1280.jpg・title-card-dark-1280.jpg（四角いカード）
  - wayhome-thumb-light-1280.jpg（一覧のサムネイル）
  - houou-chart-face-1280.jpg（鳳凰戦の白鳥翔のリーグのタブ。左: 本番・写真なし、中: 後・写真なし〈「白」の丸〉、右: 後・写真あり）
  - rh-x-icon-light-1280.jpg・rh-x-icon-dark-1280.jpg（成績詳細の X。画像を落とさずに撮った。前は img の黒白、後は SVG でリンクの色）
- 直していないページ（/・pro/・title/houou/1.html・houou/players/）: /・title/houou/1.html・houou/players/ は前後で同じ画素。pro/ は行の丸の列（x 465〜503 など）だけ違った。本番同士を2回撮っても同じ列が違う（読めない写真を頭の1字に替える時機が撮影ごとにずれる）ので、既知の種類のノイズと判断した
- 成績詳細は画像を落とすと前が alt の文字で行が伸びる（高さ 13129 → 8002）ため、画像ありで撮り直した。高さは前後とも 8002 で、違いは X のアイコンの列（x 663〜782）だけ

### 受け持ちの外のファイルと差分の要点（伝言用）
- 動画の系列（wayhome・mtsuku・study・exam）: `scripts/lib/wayhome.py`（`THUMB_FALLBACK`・`player_photo_html()`・`card_photo_html()` を足し `AVATAR_URL` を消した）、`generate_video_wayhome/mtsuku/study/exam(_episodes).py`（代わりの画像を `wayhome.THUMB_FALLBACK` に、各話のカードを `card_photo_html()` に）、`wayhome_episodes.js`・`video_wayhome.js`（実行前に失敗した data-fallback の画像も拾う）。生成物 wayhome/ 48・mtsuku/ 62・study/ 41・exam/ 14
- LVP（live/）: `generate_live_pages.py` の `build_player_card(name, olds, photos, book, slugs, role="")`（引数 prefix を外した）・`staff_cards(page, photos, book, slugs)`。写真が無い人は頭の1字の span、ある人は data-initial。`assets/live.js` に `replaceWithInitial()`（書き出しも）と実行前に失敗した写真の拾い上げ。生成物 live/ 973
- SNU（最強戦）: `generate_saikyo_pages.py`（`AVATAR_FALLBACK`・`SUB_AVATAR_FALLBACK` を消し、`image_url()` は既定のアイコンを空に、`build_player_html(player, unplayed, role="", slug="")`、未対局の行の印は span、`saikyo_vs_view` の data-avatar-fallback を外した）、`assets/saikyo.js`（`initialMark()` に名前の引数、avatarFallback を外した）。生成物 saikyo/ 667
- PRP（個人成績のリーグ）: `generate_houou_pages.py`（`data-avatar` を外した）、`assets/league.js`（`renderPlayer`・`createLeagueView` の引数から fallback を外し、図の顔に頭の1字の丸）。生成物 houou・jwrc・ouka・wrcr の players/index.html 各1
- タイトル戦（title/）: `generate_title_pages.py`（`AVATAR_PATH` を消し `photo_card_html(person, band, href, alt)`、年の一覧の data-avatar-fallback を外した）、`assets/title.js`（`initialMark()`、`photo()` は写真が無ければ頭の1字。`handleImageError`・`initialMark` を書き出した）。生成物 title/index.html 1
- 成績詳細（rh_results_detail）: `generate_rh_results_detail.py` の X のアイコン。生成物 1

### 差分のレビュー（サブエージェント、docs/notes/self-review.md）
1回目（`git diff origin/cloudflare...HEAD`、生成物は代表の数ファイル）。証跡: テスト 3569 件 OK・node fail 0、生成物に avatar.svg・125_arr_hoso・twitter.svg・data-avatar を読むものは0件、署名を変えた関数と消した定数の参照元はすべて直っている、`--mj-n-avatar`・`--mj-n-text` と `container-type` は頭の1字が出るページすべてで当たる

| 指摘 | 扱い |
|---|---|
| 要修正: 動画の4番組のサムネイルの代わり（透明の GIF）の下に地が無く、カードと同じ色の空いた箱になる（決定は「枠の灰色の地を見せる」） | 直した（aaa5149790）。`:is(.mj-video-card-img, .mj-video-prevnext-img)[src^="data:"]` に `--mj-n-avatar` の地（pro/ のサムネイルと同じく替えた後だけ）。テスト1本（test_wayhome_prevnext） |
| 要修正: generate_mtsuku_episodes.py・generate_study_episodes.py で、消した定数の上のコメントが残っている | 直した（aaa5149790） |
| 確認: docs/notes/video-wayhome.md の #215・#192 の節の 125_arr_hoso の記述 | 経緯の節なので残し、「2026-12-19 から透明な GIF」を添えた（5060a4f0e8） |
| 確認: wayhome_episodes.js の四角いカードの `::before`・title.js の `photo()` の写真なし・saikyo.js の `initialMark(label)` の直接の検査が無い | 意図どおり。`::before` と写真なしのカードは撮り比べで見た（exam・Mつく・title/ の入口）。saikyo.js の分岐は title.js と同じ形で、title.js 側を検査した。対象を外すと落ちることはこのログの「テスト」のとおり |
| 提案: 透明な GIF の data URI が3か所（wayhome・live・log） | 見送り。live・log は受け持ちの外で、test_live_pages・test_pro_pages が同じ値を突き合わせている |
| 提案: title.js の `c[3].slice(0, 1)` はサロゲートペアを半分で切る | 見送り。title.js の既存の箇所（485・592 行）も slice で、揃えるなら別件 |
| 提案: saikyo.js と title.js の `initialMark()` に「両方を揃える」の一言 | 見送り（書き方の提案） |
| 提案: live.js の冒頭のコメントに頭の1字の役を足す | 直した（aaa5149790） |
| 提案: rh の `X_BOX, X_PATH` に説明のコメント | 意図どおり。関数の中のコメント（「絵は pro/ の個別ページと同じ X の形」）に書いた |

2回目（`git diff 231b5b8fdc..HEAD`）: 要修正なし。証跡: `.mj-video-card-img`・`.mj-video-prevnext-img` を使う6種のページ（wayhome・mtsuku・study・exam・live・saikyo）すべてで `--mj-n-avatar` が定義される、live/ の個別ページの既存の規則と値・特異度が同じで見た目は変わらない、style.min.css は作り直しても同じ、test_style_min・test_wayhome_prevnext は通る

| 指摘 | 扱い |
|---|---|
| 提案: テストの空行の数（メソッドの前2行・クラスの前1行） | 見送り。2回目の後に直すとレビューを受けない直しになるため |
| 提案: style.css のコメント「pro/・top/ と同じ形」は「pro/ と同じ形」が正確 | 見送り（同じ理由）。top/ は pro/ の規則のコメントにある記述（docs/notes/top-page.md にもある） |
| 提案: テストを assertRegex にする | 見送り（同じ理由） |

- 2回目の報告にある「wayhome_episodes.js が無い」はレビューの読み違い（リポジトリの直下にある。各話のページが読む）

### プレビュー
- 最後のコード（aaa5149790）の Workers Builds: mj は success。プレビュー（URL は最終報告）で、画像の要求を落とした wayhome/ の一覧と各話のサムネイルの src が透明な GIF に替わり、背景が rgb(72, 72, 74)（`--mj-n-avatar` の #48484a）になることを確かめた（Playwright で getComputedStyle）
- この版で見える印: 帰り道の一覧で、読めないサムネイルが灰色の枠になる（前は 125_arr_hoso の絵）。成績詳細の X のアイコンがリンクの色の X の形

## 報告

- 状態: 判断待ち / 続き: CHAT-1219-SRV-73
- ブランチ: work/1219-srv-img
- ログ: https://github.com/retroeater/mj/blob/work/1219-srv-img/docs/logs/CHAT-1219-SRV-70.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1219-srv-img
- 確認用URL: プレビューあり（URL は最終報告）。確認したページ: live の卓・最強戦の卓・title/ の入口・鳳凰戦のリーグのタブ・Mつく／女流勉強会／プロテストの各話・帰り道の一覧と各話・Mつくの一覧・成績詳細。この版の印: 帰り道の一覧で読めないサムネイルが灰色の枠、成績詳細の X のアイコンがリンクの色の X の形
- マージ: 未（指示どおり判断待ちで止まる）
- issue: #734
- 判断が必要なこと:
  - マージしてよいか。受け持ちの外のファイルと差分の要点は `## 経過`「受け持ちの外のファイルと差分の要点（伝言用）」（動画の系列・LVP・SNU・PRP・タイトル戦・成績詳細）
  - 四角いカードの頭の1字の形: 決定は「頭の1字の丸」だが、四角いカード（live・最強戦・タイトル戦・動画の各話）は丸にせず、カードの四角い枠いっぱいに灰色の地と大きな字（カードの幅の 40%）にした。カードは名前の帯・役の帯を重ねる四角の部品で、丸を中に置くと帯との間に余白ができるため。丸にするなら CSS だけで変えられる（docs/logs/CHAT-1219-SRV-70/ の *-card-*.jpg が今の形）
  - 成績詳細の X のアイコンの色: `currentColor` にしたのでリンクの色（青）になった（前の img は字の色の黒・白）。字の色にそろえるなら CSS を1つ足す（rh-x-icon-*.jpg）
  - CHAT-1219-SRV-69（work/1219-srv-docs、判断待ち）の P4 の行をマージしてよいかの問いは、まだ答えをもらっていない
- 未確認の項目:
  - check-assets.yml の手動実行はしていない（マージしないため。マージの指示を受けたら、作業ブランチに origin/cloudflare を取り込んでから実行する。今は origin/cloudflare より後ろ）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 57c0de6c）: https://github.com/retroeater/mj-logs/tree/main/guide/57c0de6c

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/57c0de6c/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/57c0de6c/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/57c0de6c/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/57c0de6c/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/57c0de6c/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/57c0de6c/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/7ab9338f.md
