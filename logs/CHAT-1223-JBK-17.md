# CHAT-1223-JBK-17

- 着手日時: 2026-12-23
- 対象issue: #576
- ブランチ: work/1223-jbk
- 着手時HEAD: d05af98a63

## 指示

【Claude作成】Claude Code 向け指示：女流勉強会 /study/ を公開する（#576。noindex を外し、メニュー「番組」・サイトマップ・llms.txt に載せ、プレビューで止まる）
Chat-Ref: CHAT-1223-JBK-17
マージ: 判断待ちで止まる
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-jbk の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1223-jbk を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
未公開の女流勉強会（一覧 study/index.html・各話 study/）を、docs/new-page-checklist.md の「段2 公開する」の手順で公開できる形にし、プレビューで止める（#576）。マージは、チャット側がプレビューを見て平野さんに別に聞いた後の指示で行う。
決定（2026-12-23、平野さん）

* 一覧の冒頭の紹介文（`scripts/generate_study.py` の `HERO_DESC` の「最新話から講師の名前で振り返れます。」）も「講師の名前等で」に直す
* 女流勉強会の公開は、`navbar.js` を変える未マージの work/1221-top（「はじめての方へ」）・work/1223-abt（「このサイトについて」）より先に行ってよい（後から入るほうが衝突を解く）

決定（以前の日付、平野さん。docs/decisions に記録済み。ここでは写すだけで、記録し直さない）

* 公開の日は 2026-12-23。生徒の名前がそろうのを待たず、名前は入った回から順に出す／メニュー「番組」での位置は「Mつく」の下（docs/decisions/study.md「2026-12-09（CHAT-1209-JBK-14）」）
* 一覧の説明文と検索欄の読み上げを「講師の名前で検索できます」から「講師の名前等で検索できます」にする（この公開の指示で変える）／メニュー「番組」に足すのはこの指示で行い、トップの「番組」の面（`scripts/generate_top_page.py`・`index.html`・`top/`）は変えない（公開のマージの後に TOP の系列が足す）（docs/decisions/study.md「2026-12-09（CHAT-1209-JBK-15）」）
* 一覧の meta description（og:description も）の「講師の名前で検索できます」も、この公開の指示で「講師の名前等で」に変える（docs/decisions/study.md「2026-12-17（CHAT-1217-VDS-01）」）

前提（チャット側。平野さんの決定ではない）

* 変えるファイルの一覧は、#576 のコメント（CHAT-1209-JBK-15 が写したもの）にある。それを読んで出発点にし、行番号・今の文言は実物で確かめる（12/9 以降に CHAT-1217-VDS-01・CHAT-1218-VDS-02・CHAT-1223-WKP-81 などが study の周りを変えている。食い違いは止まらずに経過に書き、実物に従う）
* 12/23 の朝の時点で、未マージの work/ のうち study の周りのファイルに触れるものとして、work/1221-top・work/1223-abt（`navbar.js`・`llms.txt`・`sitemap-pages.xml`・`docs/notes/static-generation.md`・`scripts/tests/test_navbar.py`）、work/1223-gmf（`docs/notes/video-study.md`）、work/1223-mbf（`docs/notes/redirects.md`）、work/1221-eks（`sitemap-wayhome.xml`）をチャット側が REST で見た（要確認。着手時に `git branch -r --no-merged origin/cloudflare` で確かめ直す）。上の決定のとおり、navbar.js などの同じファイルの別の箇所の重なりでは止まらない
* 生徒の名前は、ログ・issue・指示文に書かない（件数だけ）。docs/notes/video-study.md のとおり
* チャット側の判断: 効果の見方（段2の「着手前」の2つ目）は、ほかの番組（帰り道・Mつく・プロテスト）の今の扱いに合わせる（計測の名前を足しているか、Search Console の数字を残しているか）。合わせ方を仮置きで決め、「未確認の項目」に書く
* チャット側の判断: 最上位のフォルダ `study` が、`navbar.js` の分岐と AI 検索の系統の一覧（docs/new-page-checklist.md「作る段の確かめ」の最上位のフォルダの行）に入っているかを確かめる（要確認）。入っていなければ足すのは止めずに、差分の形を経過に書き、判断が必要なことに挙げる（受け持ちは TOP・AIC）

手順

1. #576 の本文とコメント、#580・#564 の状態（Open/Closed）を読み、経過に書く。#576 に着手中のコメントを書く（本文・状態・ラベルは変えない）。段2の「着手前」の `regenerate-page.yml` の手動実行（作業ブランチの ref・入力 `check`・`target_page` は一覧と各話）を行い、生成が止まらないことと、生徒の名前の入った回の件数（全回の数との比）を経過に書く。
2. 段2の「変更」の項目を、1つの作業ブランチで行う。上の「決定」の文言の変更（説明文・検索欄の読み上げ・meta description・og:description・紹介文）を含める。メニュー「番組」に女流勉強会を「Mつく」の下へ足す。ワークフロー（`regenerate-page.yml`・`regenerate-sitemap.yml` など）を変えたら、マージの前に作業ブランチで手動実行して確かめる（CLAUDE.md「ブランチ運用」）。テストを回し、自己レビュー（docs/notes/self-review.md）を受ける。
3. プレビューで、一覧・各話（生徒の名前の入った回と入っていない回の両方、メンバー限定の回があればそれも）と、どのページでもメニュー「番組」に女流勉強会が出ることを確かめ、確認用 URL を最終報告に書いて止まる。段2の「公開後の確かめ」はマージの後の指示で行うので、ここでは行わない。#576 に結果をコメントする（本文・状態は変えない）。

止まる条件

* #576 が閉じている、他セッションの着手中コメントがある
* 未マージの work/ ブランチが、変えるファイルの同じ行・同じ関数・同じ節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。`navbar.js` のメニュー「番組」の並びの行そのものが重なるときだけ止まる）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* 手順1の手動実行で生成が止まった（直さずに止まり、止まった理由を書く）
* 決定に無い文言・位置を選ぶ必要が出た、トップの「番組」の面（`scripts/generate_top_page.py`・`index.html`・`top/`）を変える必要が出た
* 差分が、段2の「変更」の項目と上の決定から予定できる範囲の外に出た
* 公開される生成物の全部の文字（HTML・JSON・サイトマップ・llms.txt）とログに、生徒の名前が出る形になった（生成物のページの生徒の節は除く）
* マージはしない（「マージ:」の行のとおり）。cloudflare への push が要る場面が出たら、別の手段を試さずに止まる

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-JBK-17.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 0章: 指示欄の末尾が指示文の最後の行と一致することを確かめた。Chat-Ref の重複なし（コミット・ログとも）。冒頭の雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は揃っている。`XXX`（JBK）は既存の系列の続き
- 作業ブランチ: work/1223-jbk はローカル・リモートとも無かったので `git checkout -b work/1223-jbk origin/cloudflare` で作った
- 手順1:
  - #576: Open（ラベル「分野: UI/UX」）。他のセッションの着手中のコメントは無い（直近は 2026-12-16 の CHAT-1217-VDS-01 の結果）。本文の「段2のチェックリスト」は docs/new-page-checklist.md の今の段2より古い形（効果の見方・共有ボタン・canonical の基準の行が無い）。進め方は今の new-page-checklist.md に従う。着手中のコメントを書いた
  - #580（新しい回の知らせ）: Closed。#564（Actions の整理）: Open
  - 公開で変えるファイルの出発点は #576 の 2026-12-09 のコメント（CHAT-1209-JBK-15 が写したもの）
  - 未マージの work/ で study の周りのファイルに触れるもの（`git branch -r --no-merged origin/cloudflare` で確かめ直した）:
    - work/1221-top: `assets/nav.js`・`docs/notes/static-generation.md`・`llms.txt`・`navbar.js`・`scripts/tests/test_navbar.py`・`sitemap-pages.xml`
    - work/1223-abt: 上と同じに加えて `_redirects`・`scripts/regenerate.py`
    - work/1223-gmf: `docs/notes/video-study.md`（と自分のログのフォルダの画像）
    - work/1221-eks: `sitemap-mtsuku.xml`・`sitemap-wayhome.xml`（`sitemap-study.xml` は無い）
    - work/1223-mbf: 今は `docs/notes/redirects.md` を変えていない（前提の「要確認」と食い違い。止まる条件には当たらない）
    - navbar.js: work/1221-top・work/1223-abt の差分は、NAV_ITEMS の末尾（「良栄」の後）に1行足すことと、コメントの1行・分岐のコメントの書き換え。「番組」の並びの行には触れていない（止まらない）
  - 最上位のフォルダ `study`: `navbar.js` の分岐（`/^\/(wayhome|exam|mtsuku|study|live)\//`）、`assets/nav.js` の `ASK_SECTION_DIRS`、`workers/ask/src/ask.mjs` の `SECTIONS`、`docs/notes/ask-worker.md` の表に入っている。足すものは無い
  - `regenerate-page.yml` の手動実行: run 51212038540（ref は work/1223-jbk、`check: true`、`target_page: study study_episodes`）が success。`check: 止まるページなし`。study・study_episodes とも「検査: 通りました（40回）」、警告は各3件（「別名」の行で変換後がシートに無い3件。生成は止まらない。名前はログに写さない）
  - 生徒の名前の入った回: 0/40（ジョブのログ「生徒の写真: 生徒の名前を入れた回はありません」）。名前は入った回から順に出す決定（2026-12-09）のとおり、0回でも進める

## 報告

- 状態: 対応中

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj bbbc2f23）: https://github.com/retroeater/mj-logs/tree/main/guide/bbbc2f23

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbbc2f23/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbbc2f23/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbbc2f23/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbbc2f23/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/d05af98a.md
