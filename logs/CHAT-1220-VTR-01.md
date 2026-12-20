# CHAT-1220-VTR-01

- 着手日時: 2026-12-20
- 対象issue: なし
- ブランチ: work/1220-vtr
- 着手時HEAD: e198a0004c

## 指示

【Claude作成】Claude Code 向け指示：SRV-70・73 の差分（フリー素材の画像3点をやめる）のうち、動画とタイトル戦の分を見る（調査だけ。何も直さない）

Chat-Ref: CHAT-1220-VTR-01

マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1220-vtr の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1220-vtr を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
SRV のチャットから、CHAT-1219-SRV-70・73（作業ブランチ work/1219-srv-img、未マージ）の差分のうち、動画（帰り道・Mつく・女流勉強会・プロテスト）とタイトル戦（title/）の分を見て、「入れてよい」か直してほしい点を返すよう頼まれた。この2つは今動いている受け持ちのチャットが無いので、新しい系列 VTR で見る。この指示では何も直さない（work/1219-srv-img にも cloudflare のコード・生成物にも手を入れない。ワークフローは動かさない。変わるのはこの指示のログだけ）。形は CHAT-1219-SNU-20（最強戦の分の同じ確かめ）に合わせる。

### 決定（平野さん）
- なし（この指示は、伝言への返事の材料を作るだけ。SRV-70・73 の中身の決定は SRV の系列のもの。docs/decisions/site-review.md の CHAT-1219-SRV-69・70・73 の節）

### 前提（チャット側。平野さんの決定ではない）
- SRV の伝言（2026-12-20）による動画の分: `scripts/lib/wayhome.py`（`THUMB_FALLBACK`・`player_photo_html()`・`card_photo_html()` を足し、`AVATAR_URL` を消した）、`generate_video_wayhome/mtsuku/study/exam(_episodes).py`（代わりの画像を `wayhome.THUMB_FALLBACK` に、各話のカードを `card_photo_html()` に）、`wayhome_episodes.js`・`video_wayhome.js`（実行前に失敗した data-fallback の画像も拾う。`useFallback()` に分けた）。生成物は wayhome/ 48、mtsuku/ 62、study/ 41、exam/ 14
- 同じくタイトル戦の分: `generate_title_pages.py`（`AVATAR_PATH` を消し `photo_card_html(person, band, href, alt)` に、年の一覧の data-avatar-fallback を外した）、`assets/title.js`（`initialMark()` を足し、`photo()` は写真が無ければ頭の1字に、`handleImageError`・`initialMark` を書き出した）。生成物は title/index.html 1
- 中身: `img/125_arr_hoso.png` は透明の 1×1 の GIF に、`img/avatar.svg` は名前の頭の1字に代えた。四角いカードは、枠いっぱいの灰色の地に大きな字（SRV-73 で、丸にしないと決まった）
- チャット側が mj で見たこと: work/1219-srv-img は未マージで、先端は 9cef3bddbc（SRV-73 のログ）。その手前に origin/cloudflare の取り込み 992a9bec67 がある。上のファイルは cloudflare...work/1219-srv-img の差分に出る。今の origin/cloudflare の先端を含むかは見ていない（要確認）
- 先に読むもの: docs/logs/CHAT-1219-SRV-70.md の「受け持ちの外のファイルと差分の要点（伝言用）」とレビューの節、CHAT-1219-SRV-73 のログ、docs/logs/CHAT-1219-SNU-20.md（確かめの形の参考）
- 照らす決定・仕様: docs/decisions の wayhome.md・mtsuku.md・study.md・exam.md・title.md、docs/notes の video-wayhome.md・video-mtsuku.md・video-study.md・video-exam.md・title-pages.md

## 手順
1. 動画とタイトル戦の分の差分（上のスクリプト・JS・その検査・生成物の代表の数ページ・効く style.css の行・docs/notes の文言）を読み、上の決定・仕様と食い違わないかを見る（女流勉強会 /study/ は未公開で公開の予定があること、各話の前後のエピソードの作りなども含む）。`git branch -r --no-merged origin/cloudflare` で、動画・タイトル戦の同じ関数・行を変えている未マージの work/ ブランチが無いかを確かめる（SRV の系列のブランチ以外）。作業ブランチに origin/cloudflare を取り込んだとき（手元の一時の場所で試すだけ。push しない）に衝突が出るか、検査（Python と node）が通るかを確かめる
2. 呼び出し漏れを確かめる: 引数や形を変えた `card_photo_html()`・`player_photo_html()`・`photo_card_html()`・`initialMark()`・`photo()`・`handleImageError`、消した `AVATAR_URL`・`AVATAR_PATH`、外した data-avatar-fallback・data-avatar を、ほかに呼ぶ・読むところ（scripts・assets・workers・ルートの JS・生成物・検査の取り付け具。動画・タイトル戦の部品を使うほかのページ〈pro/・top/・houou/ など〉を含む）。2つの JS（wayhome_episodes.js・video_wayhome.js）が同じ関数を持つ決まりが保たれているか
3. 写真・サムネイルが読めないときの見え方を、手元で画像の要求を落として確かめる（Playwright など。本番には要求を出さない。SNU-20 のように、決めた URL だけ abort し、ほかは小さな画像に差し替えてよい。倍率で naturalWidth が 0 になる罠に注意）: 動画の一覧と各話のサムネイル（実行前に失敗した場合と、後から失敗した場合）、各話のカードと見出しの丸、タイトル戦の入口のカード・年の一覧の丸。写真の無い人と読めない人の出方が同じ頭の1字になるか、明暗の配色でも読めるか（撮った画像はログに添付）。その後、返事の材料を報告に書く: 「入れてよい」か「直してほしい点がある」か、直してほしい点（ファイル・関数・何が起きるか）、SRV がマージの前にすること、確かめられなかった所

## 止まる条件
- work/1219-srv-img が無い、またはすでに cloudflare にマージ済み（その旨を書いて止まる）
- 調べるために work/1219-srv-img・cloudflare のコード・生成物・シート・ワークフローを変える・動かす必要が出た（変えずに、分かった所までを書いて止まる）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（返事の材料〈入れてよいか・直してほしい点・SRV がマージの前にすること〉を、動画とタイトル戦に分けて報告の先頭に置く）
- マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1220-VTR-01.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: `CHAT-1220-VTR-01` のコミットなし、`VTR` の識別子のコミット・ログなし（`git fetch --unshallow` の後に全ブランチで確認）。issue の指定なし（state の確認は対象外）。実装を含まないので0章ゲートは対象外。「マージ:」は条件つきでない。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）の欠けなし
- 手順0: 指示欄の末尾は指示文の最後の行「不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。」と一致
- 作業ブランチ: origin/work/1220-vtr・ローカルとも無いため `git checkout -b work/1220-vtr origin/cloudflare` で作成
- work/1219-srv-img はあり、未マージ（`git merge-base --is-ancestor origin/work/1219-srv-img origin/cloudflare` が偽）。先端は 9cef3bddbc

### 手順1: 差分と決定・仕様の照らし合わせ
- work/1219-srv-img の先端 9cef3bddbc は、今の origin/cloudflare の先端 e198a0004c を含まない（`git merge-base --is-ancestor origin/cloudflare origin/work/1219-srv-img` が偽。取り込み 992a9bec67 の後に cloudflare が 110 コミット進んだ）
- 動画の分の差分は伝言のとおり。`scripts/lib/wayhome.py` に `THUMB_FALLBACK`（透明の 1×1 の GIF の data URI）・`player_photo_html(x_image, label, name)`・`card_photo_html(x_image, alt, name)` を足し、`AVATAR_URL` を消した。8本の生成スクリプトは代わりの画像を `wayhome.THUMB_FALLBACK` に、Mつく・女流勉強会の各話のカードを `card_photo_html()` に替えた（プロテストの各話は出演者のカードが無いので、代わりの画像だけ）。生成物は wayhome/ 48・mtsuku/ 62・study/ 41・exam/ 14
- タイトル戦の分の差分も伝言のとおり。`photo_card_html(person, band, href, alt)` は写真があって名前が分かる人だけ `<img ... data-initial>`、ほかは `<span class="mj-title-holder-photo is-initial" role="img" aria-label>頭の1字</span>`。`assets/title.js` の `photo()` は src が無ければ `initialMark()`、あれば data-initial。生成物は title/index.html だけ（大会ページ・期ページの行の丸は前から data-initial で、生成物は変わらない）
- style.css の効く行: `:is(.mj-video-card-img, .mj-video-prevnext-img)[src^="data:"]` に `--mj-n-avatar` の地、`:is(.mj-saikyo-photo, .mj-title-holder-photo).is-initial`（枠いっぱいの灰色の地・字 40cqi）と `[data-initial]::before { content: attr(data-initial) }`。見出しの丸 `.mj-video-player-photo.is-initial` は #783 からの規則で変わっていない
- 決定との照らし合わせ: docs/decisions/site-review.md の SRV-69・70・73 の節（透明の GIF・頭の1字・四角いカードは枠いっぱいで丸にしない）と食い違いは無い。wayhome.md（184行）・mtsuku.md（48行）の「代替アバター＋警告」（2026-10-15）は、警告して止めない形はそのままで、出す絵だけが SRV-70 の決定で頭の1字に替わった。study.md（53行）の「名前だけ（代わりの絵）」は生徒の載せ方の予定の文で、今の出演者のカードには効かない
- 女流勉強会 /study/: 差分は画像の属性だけ（41ファイル 198行の入れ替えで、ほかの行の変更なし）。`noindex` はそのまま、サイトマップ・llms.txt・navbar への追加も無い（未公開のまま）。各話の前後のエピソードは data-fallback の値だけが変わり、行き先・並びは変わらない（`test_wayhome_prevnext.py` に6行の検査が足されている）
- docs/notes の文言: video-wayhome.md・video-mtsuku.md は直っている。取り残しが2か所ある（報告の「直してほしい点」）
  - docs/notes/title-pages.md 19行目「画像の読み込み失敗は `assets/title.js` が `data-fallback`（アバター）へ差し替える」（今は data-initial から頭の1字）
  - docs/notes/video-study.md 15行目「名前だけ（代わりの絵）」（今は頭の1字。写真が読めない人も同じ）
- 未マージの work/ ブランチ（11本）: 動画・タイトル戦のスクリプト・JS・検査を変えているのは work/1219-srv-img だけ。style.css を変えている work/1204-prp-nenpyo は 5506 行付近の塊で、SRV-70 の規則（613・1099・1358・2308・4051 行付近）と重ならない。work/1219-srv-icon は SRV の系列
- 取り込みの試し（一時の worktree で `git merge --no-commit --no-ff origin/cloudflare`。push・コミットはしない）: 衝突は 11 ファイル。live/ の生成物 9（masters/33/b8-a・f、ourai/10/b16-d、ourai/2/b16-d・b8-b、ourai/3/b16-d・b8-b・f、ourai/9/b16-b）、sitemap-live.xml、docs/decisions/site-review.md（両側が末尾に節を足しただけ）。動画・タイトル戦のファイルの衝突は無い。cloudflare 側は 992a9bec67 の後に動画・タイトル戦のスクリプト・JS を変えておらず、title/ は生成物 3（masters/33・ourai/3・search.json）だけで、取り込みは自動で済む
- 検査: work/1219-srv-img のまま Python 3571 件 OK（skipped 1）・node 328 件 pass。取り込んだ後（衝突は cloudflare 側を採って埋めた）は node 354 件 pass、Python は 3615 件中 2 件が落ちた（`test_player_parts` の `test_no_avatar_image`・`test_square_card_falls_back_to_initial`）。落ちたのは img/avatar.svg を読む live/ の 10 ページで、衝突の 9 ページと、自動で cloudflare 側の版が入った live/tatsujin/4/f.html。どれも古い生成スクリプトで作られた cloudflare 側の生成物で、取り込みの後に live_pages を作り直せば解ける種類（受け持ちは LVP。動画・タイトル戦の分は落ちていない）

### 手順2: 呼び出し漏れ
- `card_photo_html()` は generate_mtsuku_episodes.py 75行・generate_study_episodes.py 53行、`player_photo_html()` は wayhome.py の `build_player_links_html()` の2か所だけ。`photo_card_html()` は generate_title_pages.py 958行の `holder_card_html()` だけ。どれも新しい引数で呼んでいる
- `AVATAR_URL`・`AVATAR_PATH`・`AVATAR_FALLBACK`・`avatarFallback`・`data-avatar-fallback`・`data-avatar` を読む・書くものは、scripts・assets・workers・ルートの JS・生成物に残っていない（work/1219-srv-img の木と、cloudflare を取り込んだ木の両方で検索）。`img/avatar.svg`・`img/125_arr_hoso.png`・`img/twitter.svg` の名前が残るのはコメントと検査（「使っていない」ことを確かめる側）だけで、生成物では取り込み後の live/ の 10 ページだけ（上の検査の段）
- ほかのページ: pro/・top/ の動画のサムネイルは `live_pages.THUMB_FALLBACK`（前から透明の GIF）で、wayhome の定数を読まない。`build_player_links_html()` は署名が変わらず、呼ぶのは帰り道の各話・Mつくの一覧と各話の3か所（動画のページだけ）。houou/ は PRP の受け持ちの別の関数
- `title.js` の `photo()` の呼び出しは `card()` の1か所で、頭の1字に `c[3].slice(0, 1)` を渡す。years.json に名前が空・「—」の行は無い
- 2つの JS の同じ関数: wayhome_episodes.js と video_wayhome.js の `replaceWithInitial()` から拾い上げの `forEach` まで（37行）が1字も違わない。scripts/tests/js/video_player_photo.test.js が両方のファイルに同じ検査をかけている
- 各話のカードの2つの形: 写真の無い人は生成の `<span>` の中身に字、読めない人は JS が `data-initial` を持つ空の `<span>` を作り CSS の `::before` が字を出す。形は違うが、下の見え方の段で同じ大きさ・色になることを確かめた

### 手順3: 読めないときの見え方（Playwright、本番には要求を出さない）
- 方法: work/1219-srv-img の木を手元の http.server（127.0.0.1）で出し、外への要求は `page.route` で止めた。決めた写真・サムネイルの URL だけ abort し、ほかの画像は 12×12 の PNG に差し替えた（1×1 だと倍率3 で naturalWidth が 0 になる罠を避けた）。UA は mj-internal-check
  - 実行前の失敗: ページの JS（video_wayhome.js・wayhome_episodes.js・assets/title.js）の応答を 1.5 秒遅らせ、画面の高さを 8000px にして lazy の画像も先に読ませた。DOMContentLoaded より前に error が起きたことを init script で数えて確かめた（pre の数）
  - 後からの失敗: 写真・サムネイルの abort を 1.5 秒遅らせた（post の数）
  - 8つの場合（帰り道の一覧のサムネイル2・帰り道の各話の見出しの丸と前後の動画・Mつくの各話のカード・女流勉強会の各話のカード・プロテストの一覧のサムネイル全部・タイトル戦の入口のカード・年の一覧〈?year=2026〉のカード・期ページの行の丸）× 失敗の時機2 × 明暗2 × 倍率 1・3 の 64 回
- 結果: 64 回すべてで、読み込み済みで壊れた画像（complete かつ naturalWidth 0）は0。倍率 1 と 3 の結果は同じ

| 場所 | 失敗したとき | 写真の無い人（生成） |
|---|---|---|
| 動画の一覧・前後の動画のサムネイル | data URI の透明の GIF、地 rgb(72,72,74) | — |
| 帰り道の各話の見出しの丸 | span.is-initial、::before「橘」、role=img・aria-label「橘来奈さんの連盟プロのページ」、28×28 | （同じ形を生成する） |
| Mつくの各話のカード | span.is-initial、::before「前」、aria-label「1巡目 前田直哉（連盟）」、172×172、字 68.6px、地 rgb(72,72,74)・字 rgb(245,245,245) | 「高」は中身の字、同じ 172×172・68.6px・同じ色 |
| 女流勉強会の各話のカード | ::before「滝」、aria-label「講師 滝沢和典」、Mつくと同じ値 | — |
| タイトル戦の入口のカード | span.is-initial「石」、aria-label「王位戦 石川正明」、175×175・字 70px。明: 地 rgb(209,209,214)・字 rgb(29,29,31)、暗: 地 rgb(72,72,74)・字 rgb(245,245,247) | 「森」（達人戦 森山茂和）が同じ値 |
| 年の一覧のカード（JS が組む） | 入口と同じ値（aria-label「第51期王位戦 石川正明」） | 「森」（第3期達人戦 森山茂和）が同じ値 |
| 期ページの行の丸 | span.is-initial「石」、aria-hidden、40×40・16px | — |

- 動画のページは明暗どちらの配色でも暗い面（--mj-n-avatar が #48484a）で出る。タイトル戦は配色に従って地と字が入れ替わる。どちらも字は読める
- 修正前のコードで通らないこと: 同じ方法で origin/cloudflare の木を出し、実行前の失敗の場合を流すと、帰り道の一覧のサムネイル2枚と Mつくのカードの写真1枚が壊れたまま残った（SRV-67 の判断5 の取りこぼし）。確かめ方がこの違いを拾うことを確かめた
- 撮った画像（390px・倍率2）: CHAT-1220-VTR-01/ の下の9枚
  - wayhome-list-before-light.png（一覧の先頭2枚のサムネイルが灰色の地）
  - wayhome-ep-before-light.png（見出しの丸「橘」と、前後の動画の上が灰色の地）
  - mtsuku-ep-before-dark.png（読めない「前」と写真の無い「高」が同じ見え方）
  - study-ep-after-light.png、exam-list-after-dark.png
  - title-index-after-light.png、title-index-before-dark.png、title-year-after-dark.png（「石」のカード）
  - title-period-after-light.png（行の丸「石」）
- 見え方で気づいたこと（直してほしい点ではない）: タイトル戦の入口のカードの上の帯（大会名）は、写真の上では紺に見え、頭の1字のカードの上では灰色に見える（帯が半透明で下の地が透けるため。最強戦のカードと同じ形）

### 片付け
- 一時の worktree（work/1219-srv-img・取り込みの試し・origin/cloudflare）は消した。work/1219-srv-img・cloudflare のコード・生成物には手を入れていない。ワークフローは動かしていない

### マージ
- ログ（と画像9枚）だけの差を確かめ（`git diff --no-renames --name-only origin/cloudflare HEAD` がすべて docs/logs の下、`git merge-base --is-ancestor origin/cloudflare HEAD` が真）、`git push origin work/1220-vtr:cloudflare` で入れた。push の範囲は `e198a0004c..da5a96921b`（fast-forward）。この最終ログは同じ手順の追いの push で入れる

## 報告

### 返事の材料（SRV へ）: 動画（帰り道・Mつく・女流勉強会・プロテスト）
- **入れてよい**（直してほしい点は docs の文言1か所だけ。コードと生成物には無い）
- 直してほしい点: docs/notes/video-study.md 15行目「登録が無い・X ID が無い・写真が読めない人は名前だけ（代わりの絵）」は、今は名前の頭の1字（video-mtsuku.md 17行目と同じ書き方にそろえる）
- 確かめたこと: 呼び出し漏れなし（`card_photo_html()` 2か所・`player_photo_html()` 2か所、消した `AVATAR_URL` を読むものなし）。2つの JS の同じ関数は1字も違わない。一覧・各話のサムネイル・前後の動画・各話のカード・見出しの丸が、実行前の失敗でも後からの失敗でも、倍率 1・3、明暗のどちらでも代わりに替わる（壊れた画像0）。写真の無い人（生成の字）と読めない人（::before の字）は同じ大きさ・同じ色。女流勉強会は未公開のまま（noindex、サイトマップ・llms.txt・navbar に変化なし）、前後のエピソードの行き先も変わらない
- SRV がマージの前にすること: origin/cloudflare を取り込み直す（今は先端を含まない）。動画・タイトル戦のファイルは衝突しない。衝突するのは live/ の生成物 9・sitemap-live.xml・docs/decisions/site-review.md（末尾の節の足し合い）で、docs/notes/branch-operations.md「生成物を含む作業ブランチを取り込む・マージするとき」の規則で解ける。取り込みの後に live_pages を作り直す（作り直さないと live/ の 10 ページに img/avatar.svg が残り、`test_player_parts` の2件が落ちる。衝突しない live/tatsujin/4/f.html も含む）。動画の4番組は作り直さなくてよい（cloudflare 側に動画の生成物の変更が入ったときだけ）
- 確かめられなかった所: 本番・プレビューで本物の 404 が返ったときの見え方（手元の abort で試した）。iOS Safari など Chromium 以外での `::before` の字と `cqi` の大きさ

### 返事の材料（SRV へ）: タイトル戦（title/）
- **入れてよい**（直してほしい点は docs の文言1か所だけ）
- 直してほしい点: docs/notes/title-pages.md 19行目「画像の読み込み失敗は `assets/title.js` が `data-fallback`（アバター）へ差し替える」は、今は data-initial から名前の頭の1字（`handleImageError()`・`initialMark()`）
- 確かめたこと: `photo_card_html()` の呼び出しは1か所で新しい引数、`AVATAR_PATH`・`data-avatar-fallback`・`avatarFallback` を読むものなし。`photo()` の呼び出しは `card()` の1か所。入口のカード・年の一覧のカード・期ページの行の丸が、実行前・後の失敗、倍率 1・3、明暗のどちらでも頭の1字になる。写真の無い人（森山茂和）と読めない人（石川正明）は同じ大きさ・同じ色、カードは role=img と aria-label で名前を残し、行の丸は aria-hidden
- SRV がマージの前にすること: 上の動画と同じ取り込み直し。title/ は cloudflare 側の生成物 3 が自動で入り、衝突しない。作り直しは要らない（取り込み後の木で title/ に avatar.svg は無い）
- 確かめられなかった所: 動画と同じ（本物の 404・Chromium 以外）

- 状態: 完了
- ブランチ: work/1220-vtr
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1220-VTR-01.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1220-vtr
- 確認用URL: なし（調査だけ）
- マージ: 済（da5a96921b。ログのみ。fast-forward）
- issue: なし
- 判断が必要なこと: なし
- 未確認の項目: 本物の 404 での見え方と Chromium 以外のブラウザでの見え方（動画・タイトル戦とも）。SRV がプレビューで確かめるときに、手元の abort と同じ見え方かを見れば済む
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj e198a000）: https://github.com/retroeater/mj-logs/tree/main/guide/e198a000

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/e198a000/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/e198a000/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/e198a000/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/e198a000/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/e198a000/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/e198a000/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/e198a000.md
