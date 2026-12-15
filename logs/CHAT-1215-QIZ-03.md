# CHAT-1215-QIZ-03

- 着手日時: 2026-12-15
- 対象issue: #279、#220
- ブランチ: work/1215-qiz-build
- 着手時HEAD: 3fe148732b

## 指示

【Claude作成】Claude Code 向け指示：「今日の一問」/quiz/ を未公開で作る（#279、QIZ-02 の続き）
Chat-Ref: CHAT-1215-QIZ-03
マージ: 承認済み（チャットで。2026-12-15、下の「止まる条件」に当たらなければマージしてよい。変わるのが未公開のページ〈noindex・メニュー未掲載〉なので、プレビューの確認の前の承認）。範囲は quiz/ の生成物・生成スクリプト・OGP 画像・新しいファイル（assets/quiz.js・assets/quiz.css）・テスト（scripts/tests/）・docs（docs/decisions・docs/notes・docs/handover.md・docs/new-page-checklist.md）と、下の決定12の「quiz の行を足すだけ」の変更
貼る時機: いつでも（CHAT-1215-TOP-99 は 2026-12-15 にマージ済み）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1215-qiz-build の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1215-qiz-build を使う（QIZ-01・02 の作業ブランチはログと決定だけでマージ済みのため、新しく作る）。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1215-QIZ-02（判断待ち）の続き。止まった2つの理由に答え、「今日の一問」/quiz/ を未公開（段1）で作ってマージする。同じ形の理由でもう止まらないよう、新しい最上位のページに要る追加をまとめて認めた。

### 決定（2026-12-15、平野さん）
- docs/decisions/quiz.md の決定1〜11 はそのまま
12. 新しい最上位のページに要る追加は、既存の about/・calendar/・start/ と同じ形で `quiz` の行や新しいファイルを足すだけなら、まとめて認める。少なくとも次を含む: `_redirects` の3行（`/quiz  /quiz/  301`・`/quiz/  /quiz/index.html  200`・`/quiz/:slug/  /quiz/:slug/index.html  200`）とコメント1行、それを確かめるテスト（test_about_page.py の test_redirects に当たるもの）／ページの JS・CSS を新しいファイル `assets/quiz.js`・`assets/quiz.css` で足す／OGP 画像は `quiz/ogp/<日付>-<ハッシュ8桁>.png` に置く（ワークフローを変えない）／決定8・9 の共通の一覧と check-assets.yml への追加。既存の行を変える・消す必要が出たときだけ止まる

### 前提（チャット側。平野さんの決定ではない）
- QIZ-02 の止まった理由2（work/1215-top との重なり）は、CHAT-1215-TOP-99 のマージで解消した（チャット側が 2026-12-15 に cloudflare の check-assets.yml に `start) return 0 ;;` があること、work/1215-top が cloudflare より先に進んでいないことを REST で見た）。quiz の行は `start` の行の後ろなど、既存の行を変えない位置に足す
- 通し番号の初日は、未公開で本番に入れた日（JST）を #1（チャット側の仮置き。公開の issue で平野さんに伺う）
- 日ごとのページは「初日〜再生成の日の先14日」を作り、過去は消さない（QIZ-02 の案と決定11）
- QIZ-01・02 の指示文の前提（localStorage の規約の置き換え、共有は外部スクリプトを足さない形、制限時間なし、og:title、仮置きは報告に並べる、期の数はシートで数え直す、1日1組の容量の測り方）は、そのまま使う

## 手順
1. CHAT-1215-QIZ-02 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1215-QIZ-03` を足す。#279・#220 の状態と docs/decisions/quiz.md の今の内容を読み、決定12 を quiz.md に足す。`git branch -r --no-merged origin/cloudflare` で重なりを見直す
2. 作る: docs/decisions/quiz.md の決定2〜12 のとおり、/quiz/ と日ごとのページ・出題の JSON・OGP 画像を作り、docs/new-page-checklist.md の段1（noindex・navbar・サイトマップ・llms.txt に載せない・既存のページからリンクしない・static-generation.md の「ページの一覧」に書く）を満たす。並びが日付から毎回同じに決まること・JST の0時の切り替え・端の日（月末・年末・うるう日）・通し番号・localStorage の印・月の日数・過去の日のページを消さないこと・共有の投稿文の形・_redirects の3行をテストに入れる。スマホの幅と PC の幅（1920×1080 を含む）で見え方を確かめ、画面写真の要点をログに書く。作業ブランチで check-assets.yml を手動実行し success を確かめる
3. 記録とマージ: #279 に作ったページの説明と、#220 への依存を外したことをコメントし、「状況: 保留」のラベルを外す。#220 に、#279 が依存しなくなったことをコメントする（#220 の状態・ラベルは変えない）。公開の issue を起票する（本文は docs/new-page-checklist.md の段2を写し、公開の条件「平野さんの実機での確かめ」・トップの入口〈決定4〉・通し番号の初日の扱い・「#279 を待つ」を書く）。#279 と check-assets.yml・_redirects のコメントに公開の issue の番号を書く。self-review（docs/notes/self-review.md）の後、止まる条件に当たらなければマージする

## 止まる条件
- #279・#220 の状態が前提と食い違う、同じ論点の open issue がある、他セッションの着手中コメントがある
- テストのどれかが落ちる、作業ブランチでの check-assets.yml の手動実行が success にならない
- quiz/ 以外の生成物に差分が出る（変更前の origin/cloudflare と比べて、決定とシートの変化で説明できる差分は除く。説明できない差分は全部ログに書いて止まる）
- 決定12 の「quiz の行・新しいファイルを足すだけ」に収まらない変更（既存の行を変える・消す、ワークフローの手順を変える）が要る
- 出題できる期が 100 を下回る
- 未公開の印（noindex・サイトマップ・llms.txt・navbar に載らない・既存のページからのリンクが無い）のどれかが欠ける
- 1日1組の大きさから見た1年分の見込みが 50MB を超える（作らずに測った数を報告する）
- 未マージの work/ ブランチが、変えるファイルの同じ行・関数・節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- self-review の要修正で、生成物・画面・データを変えるもの、または上限（self-review.md「収束」）を超えるもの
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。「判断が必要なこと」に、仮置きした点の一覧と、平野さんに見てもらう本番の未公開の URL（/quiz/ と今日の日ごとのページ）と、操作ごとの「正しいときに見える形」（答える前・正解・不正解・答え済みで開き直したとき・共有の投稿文・月の日数）を書く
- マージは冒頭の「マージ:」の行のとおり。マージ後の本番の反映（Workers Builds の mj-ask を含む）を確かめ、15分で本番が古いままなら判断待ちにせず「未確認の項目」に回して完了にする
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1215-QIZ-03.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認（2026-12-15）

- 0: ログの「指示」欄の末尾は指示文の最後の行と一致した。雛形の行: 欠けなし。同じ Chat-Ref のコミット: 0件。CLAUDE.md は起動時から変わっていない
- 続きの指示の本数: QIZ-01 → 02 → 03 の3本目
- 作業ブランチ: origin/work/1215-qiz-build は無し → `git checkout -b work/1215-qiz-build origin/cloudflare`（3fe148732b。work/1215-top の先頭と同じで、TOP-99 はマージ済み）
- QIZ-02 のログの状態に「 / 続き: CHAT-1215-QIZ-03」を足した
- #279: open・「状況: 保留」「分野: UI/UX」、他セッションの着手中コメントなし。#220: open・「状況: 保留」。前提どおり。#279 に着手中のコメントを書いた
- 未マージの work/（1103-ryo5・1115-rsc-autowrite・1130-prp-pre・1204-prp-nenpyo・1209-aic-fail・1215-aic・1215-anl・1215-prp・1215-rsc・1215-rsc-en・1215-srv）のうち、変える予定のファイルに触れるのは work/1215-prp（CHAT-1215-PRP-184）の docs/new-page-checklist.md だけ。
  変えているのは「localStorage の規約」の「保存する項目」の行（`mj:ics-prompted` を足す）で、QIZ-01 の前提の「クイズの自己最高点 #279 の行を置き換える」と同じ行。
  **この行はこの指示では変えない**（止まる条件「同じ行」を避けるため。置き換えの中身は docs/decisions/quiz.md の決定6 にあり、規約の文の直しは PRP-184 のマージの後に回す。報告の「判断が必要なこと」）
- docs/decisions/quiz.md に決定12 を足した

### 実装（2026-12-15〜16）

- 足したファイル: `scripts/generate_quiz_pages.py`・`assets/quiz.js`・`assets/quiz.css`・`scripts/tests/test_quiz_pages.py`（14件）・`scripts/tests/js/quiz.test.js`（13件）・`quiz/`（生成物）
- 決定12 の「quiz の行を足すだけ」の変更（どれも start の行の後ろか一覧の末尾に足し、既存の要素・行の中身は変えていない）:
  - `_redirects`: コメント1行と `/quiz  /quiz/  301`・`/quiz/  /quiz/index.html  200`（静的行。`/start/` の行の後）、`/quiz/:slug/  /quiz/:slug/index.html  200`（動的行の末尾。静的行が動的行より前の規則〈test_pro_pages〉に合わせた）
  - `.github/workflows/check-assets.yml`: `quiz) return 0 ;;` とコメント1行
  - `navbar.js`: `/quiz/` の分岐（`newNavCurrent = '今日の一問'`）と `NAV_RACE_PAGES` の末尾。メニュー（≡）の項目には足していない
  - AI 検索の系統の一覧: `assets/nav.js` の `ASK_SECTION_DIRS`・`workers/ask/src/ask.mjs` の `SECTIONS`・`docs/notes/ask-worker.md` の表・`scripts/tests/test_top_page.py` の dirs の末尾に `quiz`（配列の末尾に要素を足すため行の文字は変わる。start の追加と同じ形）
  - `scripts/regenerate.py`: `OUTPUT_OVERRIDES["quiz_pages"] = "quiz/"`、`SHARED_GENERATORS["quiz_pages"] = ("title_pages",)`
  - `scripts/check_unused_names.py` の `NAME_RESOLVERS` に `generate_quiz_pages.load_pool` の1行（`build_aliases` を呼ぶ関数は表に載せる決まり。test_name_resolvers が2件落ちたので足した。利用先は generate_title_pages.prepare と同じ「タイトル」の名前）
  - `scripts/tests/test_og_image.py`: quiz/ogp/ の画像はその日のページだけが指す検査
  - docs: `docs/notes/static-generation.md`「ページの一覧」（列挙の末尾と表の行）、`docs/notes/ogp.md`（置き場所の例外 `quiz/ogp/` と表の行）
- `docs/new-page-checklist.md`「localStorage の規約」の「クイズの自己最高点 #279」の行は変えていない（着手前の確認のとおり、work/1215-prp が同じ行を変えている。#772 の段2に置き換えを書いた）
- テスト: `python3 -m unittest discover -s scripts/tests` → Ran 3373 tests, OK (skipped=1)。`node --test scripts/tests/js/*.test.js` → pass 253 / fail 0

### 実データでの生成（2026-12-16 JST）

- 成果物を push（ea63d25218）し、作業ブランチで regenerate-page.yml を手動実行（target_page: quiz_pages、run 49570234857）→ success。bot のコミット 8bc3267751「chore: regenerate quiz/ via GitHub Actions」は quiz/ の16ファイルだけ（日ごとのページ 15・days.json）。quiz/ 以外の生成物とサイトマップの差分なし
- 出題できる期（シート）: **345** / 出題できない期 21（王位戦 第1〜8・19・25・26期、麻雀マスターズ 第1〜9期、新人王戦 第10期。名前のある1位がちょうど1人、2〜4位に1位と違う名前が3人以上、を満たさない期）。100 以上なので止まる条件に当たらない
- days.json: 366日（2026-12-16〜2027-12-16）。日ごとのページ 15（2026-12-16〜30）。「決勝の結果を見る」のリンク先 366件はすべてリポジトリにある（`title/houou/11.html` など）
- quiz_pages 単独の実行は字体を取らない（OGP_FONT）ので、画像は手元で描いた: Pillow 13.0.0・NotoSansJP-Bold.otf（sha256 確認済み）で `write_all(days, 2026-12-16, render=ogp_renderer)` → 「描いた 15枚」。ページの og:image が既定の画像から `quiz/ogp/<日付>-<ハッシュ8桁>.png` に変わった（9323afd1d4）
- 容量（実測）: 画像 1枚 平均 18.5KB・最大 19.6KB、日ごとのページ 平均 3.2KB、days.json 69.5KB、/quiz/ 2.8KB。1日1組（最大の画像＋ページ）×365 = **約 8.3MB**（50MB 未満）

### 画面の確かめ（Playwright、時計を 2026-12-16 09:00 JST に固定、http.server でリポジトリ直下を配信）

- 幅: iPhone 13（390px）・1920×1080・1280×800。どれも横のはみ出しなし（scrollWidth = 画面幅）。コンソールのエラーは Cloudflare Insights の読み込み失敗（セッションの網で止まる）だけ
- 答える前（/quiz/）: 見出し「今日の一問」、説明、カードに「#1 ・ 12月16日（水）」「第11期鳳凰戦の優勝者は？」と4択
- 正解（8秒後に正解を押す）: 正解の選択肢が緑の枠、「🟩 正解（8秒）」、「決勝の結果を見る」、投稿文「ryoei.pro 今日の一問 #1 / 🟩 正解 8秒 · 今月 1日目 / https://ryoei.pro/quiz/2026-12-16/」、「X に投稿」「コピー」、カードの下に「12月に答えた日数: 1日」
- 先の日（12-16 に /quiz/2026-12-17/）: 選択肢を出さず「この問題は 12月17日（木） に出ます。」
- 不正解（時計を 12-17 21:00 に進め、/quiz/2026-12-17/ で3秒後に誤答）: 選んだ誤答が赤の枠と打ち消し線、正解が緑、「🟥 不正解（3秒）」「正解は 灘麻太郎」、投稿文「… #2 / 🟥 不正解 3秒 · 今月 2日目 / …」、「12月に答えた日数: 2日」、「今日の一問へ」のリンク
- 答え済みで開き直し（/quiz/2026-12-16/）: 結果の面がそのまま出る（押し直せない）
- **見つけた不具合**: 開き直した #1 の投稿文が「今月 2日目」になった（同じ月の答えた日をすべて数えていた）。その日までに答えた日の数（`dayInMonth`）に直した（6b9028ab13）。修正前の quiz.js で新しい検査が落ちる（pass 12 / fail 1）ことを確かめ、修正後は pass 13。撮り直して「今月 1日目」を確かめた

### 重なりの見直し（2026-12-16 JST）

- 未マージの work/ のうち、この指示で変えたファイルに触れるもの: work/1215-aic（`workers/ask/src/ask.mjs` の別の関数〈finish・logAsk など〉と `docs/notes/ask-worker.md` の別の節）、work/1115-rsc-autowrite（`scripts/check_unused_names.py` の `NAME_RESOLVERS` の research_candidates の行の後〈この指示は generate_title_pages の行の後〉）。どちらも同じ行・関数・節ではない
- work/1215-prp は未マージのまま（docs/new-page-checklist.md の行は変えていない）

### issue（2026-12-16 JST）

- 公開の issue を検索（「今日の一問」「クイズ」「quiz」）→ 同じ主題の issue は #279 だけ。**#772「「今日の一問」/quiz/ を公開する」**を起票（状況: 待ち・分野: UI/UX。段2の写し、公開の条件「平野さんの実機での確かめ」、トップの入口〈決定4〉、通し番号の初日、「#279 を待つ」）
- `#NNN` を #772 に置き換えた（check-assets.yml・_redirects・navbar.js・regenerate.py・generate_quiz_pages.py・static-generation.md）
- #279 に作ったページの説明・#220 への依存を外したこと・公開は #772 をコメントし、「状況: 保留」を外した（残りは「分野: UI/UX」）。#220 に #279 が依存しなくなったことをコメント（状態・ラベルは変えていない）

### self-review（1回目、新しい文脈のサブエージェント、origin/cloudflare...aeb79896ee）

レビュアーの検証: unittest 3373件 OK・node 253 pass、生成物が render_index()・render_day() の出力と一致、days.json 366日・選択肢4つ・a は 0〜3。

| 指摘 | 扱い |
|---|---|
| 要修正: 期が1つ増えて並びの中で今日より前に入ると、先の日が1つずつずれて明日が今日と同じ問題になる（模擬: 期300・151日目で 30/50 回）。`generate_quiz_pages.py` の `question_for`・`schedule` | 直した（0a8e3d4371）。先の日は、その巡目でまだ出していない期の先頭を出す。検査 `test_added_question_does_not_repeat_today_tomorrow`・`test_unchanged_pool_gives_the_same_schedule` を足し、修正前のコードで 2件落ちる（FAILED failures=2）ことを確かめた。巡目の境で同じ期が続く場合（1/期の数）は `簡略化:` を残した。**生成物は変わらない**: 作業ブランチで regenerate-page.yml（quiz_pages、run 49572752286）→ 「書き直した 0」「変更なし」 |
| 要修正（docs）: docs/new-page-checklist.md の「クイズの自己最高点 #279」が残る | 意図どおり（work/1215-prp が同じ行を変えていて未マージ。止まる条件「同じ行」を避けた。#772 の段2に置き換えを書いた。報告の「判断が必要なこと」） |
| 要修正: `window.localStorage` を読むだけで例外になる端末（cookie を拒む Safari など）で /quiz/ が「読み込み中…」のまま・日ごとのページで押しても何も起きない | 直した（0a8e3d4371）。`storageOf(win)` で try に入れた。検査を足し、修正前の quiz.js で落ちる（pass 13 / fail 1）ことを確かめた |
| 提案: 通し番号の初日を後で変えると残した日の番号と食い違う | #772 の「通し番号の初日」に、作り直してよいか（決定11 の例外にするか）を一緒に決める旨を足した |
| 提案: quiz_pages だけの実行では画像を描かないことを docs に | 直した（0a8e3d4371、static-generation.md の quiz の行） |
| 提案: quiz.js の `'https://ryoei.pro/quiz/'` を定数に | 直した（0a8e3d4371、`QUIZ_URL`） |
| 提案: navbar.js の `NAV_RACE_PAGES` の行の末尾に足したのは「既存の行を変える」形 | 意図どおり（start/ の「はじめての方へ」と同じ形で、決定8・12 の共通の一覧への追加と読んだ。報告の「判断が必要なこと」に書く） |
| 提案: 前の月の日ごとのページの投稿文「M月 N日目」は決定10 を広げた解釈 | 報告の仮置きの一覧に入れる |

### self-review（2回目、新しい文脈のサブエージェント、0a8e3d4371 だけ）

レビュアーの検証: unittest Ran 3375 OK（skipped=1）・node pass 254 / fail 0。コミット済みの days.json から期を組み直して新しい schedule で作ると、today=2026-12-15・16・2027-03-01 のどれも days.json と一致（期の一覧が変わらなければ同じ出題）。期を足す（1・30）・減らす（1・45）・前の日を3割抜く、を today=10〜360日目で試して StopIteration なし。旧のコードに差し替えると足した検査が落ちる（py 2件・js 1件）。

| 指摘 | 扱い |
|---|---|
| 要修正: 2巡目に入った後（346日目＝2027-11-26 以降）に期が増えると、巡目の境が後ろへずれ、前の巡目の終わりの「残した日」が新しい巡目の used に入らない。新しい巡目の先頭は旧の巡目の先頭（数日前に出した期）になり、today=346日目で期が1つ増えると明日が今日と同じ問題（最短の間隔: 1つ足して today=346 で 1日、347 で 2日。足さなければ最短 14日。5つ足すと 5日）。`簡略化:` の「1/期の数」はこのときに当てはまらない。`generate_quiz_pages.py` の `schedule` | **見送り（判断待ち）**。2回目の後にコードを直すとレビューを受けていない直しになり、どちらにしてもマージできないため直していない（docs/notes/self-review.md「収束」）。起きるのは 2027-11-26 以降で、今の出題（〜2027-12-16 の days.json のうち今日までの分）は変わらない。報告の「判断が必要なこと」 |
| 提案: 上の場合（today を2巡目の中に置く）の検査を足す | 上の直しと一緒に（判断待ち） |
| 提案: localStorage の例外の検査を /quiz/ の流れ（fetch してから play）にも | 上の直しと一緒に（判断待ち）。コードは同じ storageOf を通る（レビュアーが読んで確かめた） |

### 最後の確かめ

- check-assets.yml の手動実行: 0a8e3d4371 で run 49572957729 → success（その前の 6b9028ab13 でも run 49571200275 → success。workers/ask のテストも回った）
- マージはしない（self-review が2回で収まらなかった。止まる条件「self-review の要修正で……上限超え」）

## 報告

- 状態: 判断待ち / 続き: CHAT-1215-QIZ-04
- ブランチ: work/1215-qiz-build
- ログ: https://github.com/retroeater/mj/blob/work/1215-qiz-build/docs/logs/CHAT-1215-QIZ-03.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1215-qiz-build
- 確認用URL: なし（本番はマージ後。手元の Playwright で確かめた。経過の「画面の確かめ」）
- マージ: しない（self-review の2回目に要修正1件が残った）。check-assets.yml の手動実行は 0a8e3d4371 で success
- issue: #279（ページの説明・#220 への依存を外した旨をコメントし「状況: 保留」を外した）、#220（#279 が依存しなくなった旨をコメント。状態・ラベルは変えていない）、#772（公開の issue を起票）
- 判断が必要なこと:
  - **止まった理由（self-review の2回目の要修正）**: `schedule()` は、2巡目に入った後（346日目＝2027-11-26 以降）に出題できる期が増えると、数日前に出した期を先の日にまた出す（today=346日目で期が1つ増えると明日が今日と同じ）。1回目の指摘（1巡目の中で期が増えるとずれる）は直したが、巡目の境が後ろへずれる場合が残った。直し方の案:
    - 案A: その巡目で出した期に加えて、直近の決まった日数（例: 14日）に出した期も除き、巡目の並びの先頭から出す。today を2巡目の中に置いた検査を足す。2027-11-26 以降の先の日の出題は変わることがあるが、今日までの日と日ごとのページは変わらない（`test_unchanged_pool_gives_the_same_schedule` の後半の形は直す）
    - 案B: 起きるのは 2027-11-26 以降なので、`簡略化:` の文を「期が増えたとき、2巡目以降は数日前の期が出ることがある」に直してマージし、直しは別の issue にする
    - 続きの指示で、差分のレビューと一緒に直すのを勧める（案A）。今日までの出題と日ごとのページはどちらの案でも変わらない
  - 決定12 の読み: `navbar.js` の `NAV_RACE_PAGES`・`assets/nav.js` の `ASK_SECTION_DIRS`・`workers/ask/src/ask.mjs` の `SECTIONS`・`test_top_page.py` の dirs・`docs/notes/ask-worker.md` の表の行は、1行の配列・表の行の末尾に `quiz` を足したので、行の文字は変わる（start/ と同じ形）。「quiz の行を足すだけ」に入れて読んだ。`scripts/check_unused_names.py` の `NAME_RESOLVERS` への1行（テストが求める）も同じく「quiz の行」と読んだ
  - `docs/new-page-checklist.md`「localStorage の規約」の「クイズの自己最高点 #279」は置き換えていない（work/1215-prp〈PRP-184〉が同じ行を変えて未マージ）。#772 の段2に置き換えを書いた。PRP-184 のマージの後に直す
  - 仮置き（平野さんの決定ではない。続きの指示か #772 で伺う）:
    - 通し番号の初日 2026-12-16 を #1（`FIRST_DAY`。未公開で本番に入れる日。マージが 12-17 以降になっても #1 は 12-16 のまま。合わせるなら続きの指示で）
    - 日ごとのページの日数: 初日〜再生成の日の先14日。出題の JSON は先365日
    - 記録のキー `mj:quiz-days`（`{日付: {ok, s, p}}`）・上限 400日。/quiz/ に「この端末の記録を消す」ボタン（印があるときだけ出す）
    - 投稿文: 「ryoei.pro 今日の一問 #N」「🟩 正解 8秒 · 今月 N日目」「URL」の3行。前の月の日ごとのページで答えたときは「M月 N日目」（決定10 の「今月」を広げた解釈）。N はその日までにその月に答えた日の数
    - 共有のボタン: 「X に投稿」（x.com の投稿画面へのリンク）・「コピー」・端末にあれば「共有」
    - 出題: 名前のある1位がちょうど1人で、2〜4位に1位と違う名前が3人以上いる期（345期）。誤答は 2〜4位の先頭3人
    - OGP 画像: 白地に4行（「今日の一問 #N ・ M月D日（曜）」・期名・「の優勝者は？」・ryoei.pro）、32色 PNG（1枚 約18KB）。og:title「今日の一問 #N」、`<title>`「今日の一問 #N（M月D日（曜）） | プロ雀士クイズ | ryoei.pro」
    - 文言・見た目（見出し「今日の一問」、説明「プロ雀士クイズ。タイトル戦の優勝者を4択で答えます。1日1問、日本時間の0時に変わります。」、緑 #1b7f3b・赤 #b42318 の枠、「決勝の結果を見る」は title/ の期のページ）
  - マージした後の本番の未公開の URL: https://ryoei.pro/quiz/ と、その日の日ごとのページ（例 https://ryoei.pro/quiz/2026-12-16/）。操作ごとの正しい見え方:
    - 答える前: 「#N ・ M月D日（曜）」「第N期〇〇の優勝者は？」と4択のボタン
    - 正解: 押した選択肢が緑の枠、「🟩 正解（N秒）」、「決勝の結果を見る」、投稿文の3行、「X に投稿」「コピー」（端末によって「共有」）
    - 不正解: 押した選択肢が赤の枠と打ち消し線、正解が緑の枠、「🟥 不正解（N秒）」「正解は 〇〇」、ほかは正解と同じ
    - 答え済みで開き直す: 同じ結果の面がそのまま出て、押し直せない
    - 先の日の日ごとのページ: 選択肢を出さず「この問題は M月D日（曜） に出ます。」
    - 月の日数: カードの下に「M月に答えた日数: N日」（答えた日があるときだけ）
- 未確認の項目: 本番での見え方と Workers Builds（mj・mj-ask）の反映（マージしていないため）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 310e7726）: https://github.com/retroeater/mj-logs/tree/main/guide/310e7726

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/310e7726/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/310e7726/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/310e7726/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/310e7726/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/310e7726/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/310e7726/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/f238d325.md
