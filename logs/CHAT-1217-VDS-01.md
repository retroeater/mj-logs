# CHAT-1217-VDS-01

- 着手日時: 2026-12-16（セッションの日付。指示文の発行日は 2026-12-17）
- 対象issue: #576
- ブランチ: work/1217-vds
- 着手時HEAD: 73442110

## 指示

【Claude作成】Claude Code 向け指示：番組の一覧・各話の英語名・題・説明文の平仄をそろえる（プロテスト・女流勉強会・帰り道・Mつく）
Chat-Ref: CHAT-1217-VDS-01
マージ: 承認済み（条件つき。下の「止まる条件」に1つも当たらなければ cloudflare へマージしてよい。2026-12-17 にチャットで承認）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1217-vds の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1217-vds を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
「番組」の4つ（/exam/・/study/・/wayhome/・/mtsuku/）の一覧と各話で、h1・題（`<title>`・og:title）・説明文の形をそろえる。きっかけは、平野さんがプロテストの一覧の「Pro Test」は要らないと言ったこと。

### 決定（2026-12-16〜17、平野さん）
- 2026-12-16: プロテストの一覧の h1 の英語名「Pro Test」は要らない（docs/decisions/exam.md 2026-10-19〈CHAT-1019-EXM-02〉の (4)「英語名は Pro Test のまま」を置き換える）
- 2026-12-16: 女流勉強会の一覧の h1 の英語名「Lady’s Mahjong Workshop」も外す（docs/decisions/study.md 2026-10-15〈CHAT-1015-JBK-02〉の「英語名は Lady’s Mahjong Workshop」を置き換える）
- 2026-12-17: 番組の一覧の題（`<title>`・og:title）は「〈番組名〉 | 番組 | ryoei.pro」にそろえる。変わるのは帰り道（「帰り道ついていってイイっすか | 番組 | ryoei.pro」）と Mつく（「Mリーグチームを作ろう！ | 番組 | ryoei.pro」）。放送対局の「放送対局 | ryoei.pro」（docs/decisions/live.md 2026-11-04〈CHAT-1104-LVP-16〉）は変えない
- 2026-12-17: 各話の題を「〈回〉 | 〈番組名〉 | ryoei.pro」の形にそろえる。女流勉強会とプロテストの各話に「| 〈番組名〉 |」の段を足す。女流勉強会は先頭の「女流勉強会 」を外して末尾の段へ移す（例「part73 阿久津翔太・藤島健二郎・三浦智博 | 女流勉強会 | ryoei.pro」「〈動画の見出し〉 白鳥翔・部谷幸則 | プロテスト | ryoei.pro」）
- 2026-12-17: 一覧の meta description（og:description も）の書き出しを、帰り道・Mつくと同じ「YouTubeチャンネル「〈チャンネル名〉」の…」の形にそろえる（女流勉強会: 「YouTubeチャンネル「日本プロ麻雀連盟」の「女流勉強会」の動画N本を、最新話から講師の名前で検索できます。」、プロテスト: 「YouTubeチャンネル「日本プロ麻雀連盟」のプロテストの動画N本を、最新の動画から出演者の名前で検索できます。」）
- 2026-12-17: プロテストの言い方「最新」「動画（全N本）」「次の動画／前の動画」は今のまま（docs/decisions/exam.md 2026-10-19〈CHAT-1019-EXM-02〉の (7) を維持）
- 2026-12-17: プロテストの一覧のヒーローの説明文を「連盟のプロテストの案内と、受験したプロへのインタビューの動画。最新の動画から出演者の名前で振り返れます。」にする。検索欄の表示（placeholder）を「選手名で検索」から「出演者の名前で検索」にし、読み上げ（aria-label）と合わせる
- 2026-12-17: 一覧の og:image を番組ごとの専用の画像にそろえる件は、別の issue に起票して後で行う（この指示では起票だけ）
- 2026-12-17: マージは条件つきで承認（下の「止まる条件」）

### 前提（チャット側。平野さんの決定ではない）
- チャット側が cloudflare（ac9e1c0 の時点、要確認）の生成物とコードで見た場所（要確認、実物に合わせてよい）:
  - 英語名: `scripts/lib/exam.py` の `SERIES_NAME_EN`、`scripts/lib/study.py` の `SERIES_NAME_EN`、`scripts/generate_exam.py`・`scripts/generate_study.py` のヒーローの h1 の `<span class="mj-exam-en">`・`<span class="mj-study-en">`、`style.css`（と `style.min.css`）の `.mj-study-en, .mj-exam-en` の規則、`scripts/tests/test_study.py` の英語名の検査。英語名の定数・CSS の規則は、ほかに参照が無ければ消す（使わない部品を残さない）
  - 一覧の題: `scripts/lib/wayhome.py` の一覧の題の関数（`{SERIES_NAME} | {SERIES_SHORT} | ryoei.pro`）、`scripts/lib/mtsuku.py` の同じ形の関数
  - 各話の題: `scripts/lib/study.py`・`scripts/lib/exam.py` の各話の `<title>`・og:title の関数。og:title も帰り道・Mつくの各話と同じく「| 〈番組名〉 |」の段を持つ形にする（チャット側の案。帰り道・Mつくの各話の og:title の組み立てに合わせる）
  - 説明文: `scripts/generate_exam.py`・`scripts/generate_study.py` の description、プロテストのヒーローの説明文と `build_filterbar_html` の引数
- 女流勉強会（/study/）は未公開（noindex）。公開は #576（2026-12-23 の予定、JBK の系列）。女流勉強会の説明文・検索欄の「講師の名前等」への変更は docs/decisions/study.md の決定どおり公開の指示で行うので、この指示では「講師の名前で」のままにする
- パンくず（画面と BreadcrumbList）の名前、各話の h1、帰り道・Mつくの各話の題は変えない（平野さんの判断の範囲外）
- チャット側が見た範囲では、未マージの work/ ブランチに 4番組のページ・生成スクリプト・`style.css` を変えるものは無かった（要確認。手順1で確かめる）

## 手順
1. 前提の場所を実物で確かめる（食い違えば止まる）。`git branch -r --no-merged origin/cloudflare` で、変えるファイルの同じ関数・行を変えている work/ ブランチが無いかを確かめる。#576 に他セッションの着手中コメントがあれば、女流勉強会の分を外して進め、外したことを報告に書く
2. 「決定」のとおりにコードとテストを直し、`python3 scripts/regenerate.py` で exam・exam_episodes・study・study_episodes・video_wayhome・mtsuku を再生成する。テスト（`python3 -m unittest discover -s scripts/tests` と `node --test scripts/tests/js/*.test.js`）を回す。直した箇所に合わせてテストを足し・直し、足した検査は直す前のコードで落ちることを確かめる。docs/notes/video-exam.md・video-study.md・video-wayhome.md・video-mtsuku.md に英語名・題の形の記述があれば同じコミットで直す。docs/notes/self-review.md のとおりサブエージェントに差分をレビューさせる
3. og:image を番組ごとの専用の画像にそろえる issue を起票する（同じ主題の issue をクローズ済みも含めて検索し、あれば起票せずにそこへコメント）。本文には、今の og:image（帰り道は専用の画像、Mつく・女流勉強会・プロテストは最新回の YouTube サムネイル）と、2026-12-17 に「後で行う」と決めたことを書く。#576 には、この指示で女流勉強会の英語名・題・説明文の書き出しを変えたこと（「講師の名前等」は公開の指示に残したこと）をコメントする。決定を docs/decisions/exam.md・study.md（一覧の題の形は page-release.md の「ページの題の『動画』」の項の置き換えも）に足し、止まる条件に当たらなければマージする

## 止まる条件
- 前提の場所・形が実物と食い違い、決定のとおりに直す方法が一つに決まらない
- 未マージの work/ ブランチが、変えるファイルの同じ関数・行を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
- テストが1つでも落ちる
- 差分が次の範囲の外に出る: exam/・study/・wayhome/index.html・mtsuku/index.html、4番組の生成スクリプトと `scripts/lib/` の該当モジュール、`scripts/tests/`、`style.css`・`style.min.css` の該当の規則、sitemap-*.xml の lastmod、docs/notes/video-*.md、docs/decisions/、docs/logs/
- 生成物で、題・h1・説明文・検索欄・英語名の行のほかに差が出る（各話の本数・リンク・カード・日付・サムネイルが変わる）。各話のファイルが1つでも消える
- 生成物の 4つの一覧の `<title>`・og:title が「決定」の形と1つでも違う
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。報告の経過に、4つの一覧と、各番組の最新の各話1本ずつの `<title>`・og:title・meta description・h1 の変更前と変更後を表で全件書く
- マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1217-VDS-01.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認（2026-12-16）

- 0: このログの「指示」欄の末尾は指示文の最後の行（「不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。」）と一致
- 同じ Chat-Ref・識別子 VDS: `git log --all -E --grep 'CHAT-[0-9]{4}-VDS-'` と `docs/logs/CHAT-*-VDS-*.md` の追加履歴ともに0件（`git fetch --unshallow` の後）
- 雛形の行: Chat-Ref・マージ・貼る時機・共通手順の4行がそろう
- 作業ブランチ: work/1217-vds はローカル・リモートとも無く、`git checkout -b work/1217-vds origin/cloudflare`（73442110）で作った
- CLAUDE.md: HEAD と origin/cloudflare が同じで、起動時に読み込んだものが最新
- issue #576: open。最後のコメントは JBK-16 のマージの報告で、他セッションの着手中は無い → 女流勉強会の分も進める
- 「マージ: 承認済み（条件つき）」の範囲: 変える範囲（生成スクリプト・`scripts/lib/`・`style.css`・生成物）は branch-operations.md の例外（pro/ の中だけの文言・見た目、`scripts/tests/` とコメントだけ）のどちらにも当たらない。規則では着手せず止まる場合なので、着手前に平野さんに質問した。回答「承認済みとして進める」（2026-12-16、このセッション）。この回答を決定に記録する
- 未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare`）と変えるファイルの重なり（`git diff --stat origin/cloudflare...<branch> -- <ファイル>`）:
  - work/1215-anl: exam/・study/・wayhome/・mtsuku/ の全ページの `<head>` に `<script defer src="../assets/hit.js"></script>` を1行足す（生成物）。題・説明文・h1 の行とは別の箇所なので止まらない
  - work/1204-prp-nenpyo（`style.css` 5506 行付近の `.mj-pro-timeline`）・work/1215-prp（`style.css` 4755 行付近と `style.min.css`）: `.mj-study-en, .mj-exam-en`（1212 行）とは別の規則
  - そのほか（1103-ryo5・1115-rsc-autowrite・1215-rsc-en・1216-rsc-72/73/74・1217-itj-nits）は `scripts/tests/` の別のファイルだけ
- 前提の場所: 英語名（`SERIES_NAME_EN`・h1 の span・CSS・test_study.py）、一覧の題（wayhome.py・mtsuku.py の `list_page_title`）、各話の題（study.py・exam.py の `episode_page_title`・`episode_og_title`）、説明文（generate_exam.py・generate_study.py の `META.description`、`HERO_DESC`、`build_filterbar_html` の引数）は前提どおり
  - 前提との違い: 帰り道・Mつくの各話の og:title の段は番組名でなく短い名前（`SERIES_SHORT`、「| 帰り道 |」「| Mつく |」）。女流勉強会・プロテストには短い名前が無いので、og:title の段は番組名（「| 女流勉強会 |」「| プロテスト |」）にする。og:title は今の形（講師・出演者を付けない）に段を足すだけにする（「段を足す」の決定どおり。`<title>` と og:title の中身の違いは変えない）
  - プロテストの検索欄の読み上げ（aria-label）は今「出演者の名前で絞り込み」。ほかの番組も placeholder「〜で検索」・aria-label「〜で絞り込み」の組なので、「合わせる」は placeholder を「出演者の名前で検索」にして語をそろえることと読み、aria-label は変えない

### 実装（05e1302dd2）

- 変えたもの:
  - `scripts/lib/exam.py`・`scripts/lib/study.py`: `SERIES_NAME_EN` を消した。各話の `episode_page_title`・`episode_og_title` を「〈見出し〉（`<title>` は講師・出演者も） | 〈番組名〉 | ryoei.pro」にした（女流勉強会は `episode.name`〈「女流勉強会 part73」〉から `episode.title`〈「part73」〉へ）。docstring・コメントの「<title> はシリーズ名つき」の記述を直した
  - `scripts/generate_exam.py`・`scripts/generate_study.py`: h1 の英語名の span を外した。description の書き出しを「YouTubeチャンネル「日本プロ麻雀連盟」の…」に。プロテストは `HERO_DESC` と placeholder「出演者の名前で検索」も
  - `scripts/lib/wayhome.py`・`scripts/lib/mtsuku.py`: `list_page_title` を「〈番組名〉 | 番組 | ryoei.pro」に。`SERIES_SHORT` は各話の og:title とトップのチップ（generate_top_page.py）で使い続けるので残した
  - `style.css`: `.mj-study-en, .mj-exam-en` の規則を消し、`python3 scripts/build_style_min.py` で `style.min.css` を書き直した（参照は `git grep` でほかに無い）
  - docs/notes/video-exam.md・video-study.md の英語名・題の形・検索欄の記述を直した（video-wayhome.md・video-mtsuku.md には一覧の題の形の記述が無かった）
  - テスト: test_exam.py（`test_list_page_texts` を足し、各話の `<title>`・og:title を直した）、test_study.py（英語名の検査を「無い」に、`test_description` を足し、各話の題を直した）、test_mtsuku.py（`test_page_title`）、test_wayhome_url.py（`test_list_title`）
- 変える関数の参照: `list_page_title`・`episode_page_title`・`episode_og_title` の呼び出しは、それぞれの番組の generate_*.py の `META`・`PageMeta` だけ（`git grep`）。全ページの再生成は要らないと判断した
- 足した検査が変更前のコードで落ちること: origin/cloudflare の worktree にテストの4ファイルだけを写して `python3 -m unittest discover -s scripts/tests -p "test_[emsw]*.py"` → 815件中 9件 FAIL（test_exam 4・test_mtsuku 1・test_study 3・test_wayhome_url 1。すべて今回足した・直した検査）
- 最初の全体のテストで `test_doc_selectors` が落ちた（docs/notes の `.mj-exam-en`・`.mj-study-en`）。docs/notes を直して通った

### 再生成（2c18e23816）

- 手元の `python3 scripts/regenerate.py ...` はシートの鍵（`SHEETS_READER_SA_KEY`）が無く6ページとも飛ばした（出力は戻った）。`regenerate-page.yml` を作業ブランチで手動実行した（REST の dispatches、`target_page=exam exam_episodes study study_episodes video_wayhome mtsuku`）。run 49923215507: success。bot のコミット 2c18e23816
- 生成物の差（`git diff 05e1302dd2..2c18e23816`）: 60ファイル、すべて M（消えたファイル・増えたファイルは無い）。exam/ 14（一覧＋各話13）、study/ 41（一覧＋各話40）、wayhome/index.html、mtsuku/index.html、sitemap-exam.xml・sitemap-mtsuku.xml・sitemap-wayhome.xml
- 変わった行の種類（追加・削除の行の先頭のタグで数えた）: `<title>` 55・og:title 55（一覧2＋各話53）、meta description 2・og:description 2・`<p class="mj-lead">` 2（一覧の末尾の説明文。description と同じ文を使う）・h1 2・ヒーローの説明文 1・検索欄 1・lastmod 16（exam 14・mtsuku 1・wayhome 1）。カード・リンク・日付・サムネイル・本数の行は変わっていない
- 再生成の後に `python3 -m unittest discover -s scripts/tests` → 3390件 OK（skipped 1）、`node --test scripts/tests/js/*.test.js` → pass 268・fail 0

### 変更前と変更後（4つの一覧と、各番組の最新の各話）

| ページ | 項目 | 変更前 | 変更後 |
|---|---|---|---|
| /exam/ | `<title>` | プロテスト \| 番組 \| ryoei.pro | （変わらない） |
| /exam/ | og:title | プロテスト \| 番組 \| ryoei.pro | （変わらない） |
| /exam/ | description | 日本プロ麻雀連盟のYouTubeチャンネルのプロテストの動画13本を、最新の動画から出演者の名前で検索できます。 | YouTubeチャンネル「日本プロ麻雀連盟」のプロテストの動画13本を、最新の動画から出演者の名前で検索できます。 |
| /exam/ | h1 | プロテスト Pro Test | プロテスト |
| /study/ | `<title>` | 女流勉強会 \| 番組 \| ryoei.pro | （変わらない） |
| /study/ | og:title | 女流勉強会 \| 番組 \| ryoei.pro | （変わらない） |
| /study/ | description | 日本プロ麻雀連盟のYouTubeチャンネルの「女流勉強会」の動画40本を、最新話から講師の名前で検索できます。 | YouTubeチャンネル「日本プロ麻雀連盟」の「女流勉強会」の動画40本を、最新話から講師の名前で検索できます。 |
| /study/ | h1 | 女流勉強会 Lady’s Mahjong Workshop | 女流勉強会 |
| /wayhome/ | `<title>` | 帰り道ついていってイイっすか \| 帰り道 \| ryoei.pro | 帰り道ついていってイイっすか \| 番組 \| ryoei.pro |
| /wayhome/ | og:title | 帰り道ついていってイイっすか \| 帰り道 \| ryoei.pro | 帰り道ついていってイイっすか \| 番組 \| ryoei.pro |
| /wayhome/ | description | YouTubeチャンネル「日本プロ麻雀連盟」の企画「帰り道ついていってイイっすか」。タイトル戦を終えた選手への密着インタビュー動画46本を、最新話から選手名・タイトル戦名で検索できます。 | （変わらない） |
| /wayhome/ | h1 | 帰り道ついていってイイっすか | （変わらない） |
| /mtsuku/ | `<title>` | Mリーグチームを作ろう！ \| Mつく \| ryoei.pro | Mリーグチームを作ろう！ \| 番組 \| ryoei.pro |
| /mtsuku/ | og:title | Mリーグチームを作ろう！ \| Mつく \| ryoei.pro | Mリーグチームを作ろう！ \| 番組 \| ryoei.pro |
| /mtsuku/ | description | YouTubeチャンネル「麻雀遊戯王」の企画「Mリーグチームを作ろう！」の動画61本を、最新話から選手名・チーム名で検索できます。 | （変わらない） |
| /mtsuku/ | h1 | Mリーグチームを作ろう！ | （変わらない） |
| exam/bHrWitW4nCo.html | `<title>` | 【2027年度後期プロテスト応募受付中！】Mリーガー白鳥翔プロにプロテストのことを聞きました！ 白鳥翔・部谷幸則 \| ryoei.pro | 【2027年度後期プロテスト応募受付中！】Mリーガー白鳥翔プロにプロテストのことを聞きました！ 白鳥翔・部谷幸則 \| プロテスト \| ryoei.pro |
| exam/bHrWitW4nCo.html | og:title | 【2027年度後期プロテスト応募受付中！】Mリーガー白鳥翔プロにプロテストのことを聞きました！ \| ryoei.pro | 【2027年度後期プロテスト応募受付中！】Mリーガー白鳥翔プロにプロテストのことを聞きました！ \| プロテスト \| ryoei.pro |
| exam/bHrWitW4nCo.html | description | 日本プロ麻雀連盟のプロテストの動画「【2027年度後期プロテスト応募受付中！】Mリーガー白鳥翔プロにプロテストのことを聞きました！」。白鳥翔プロ・部谷幸則プロが出演しています。 | （変わらない） |
| exam/bHrWitW4nCo.html | h1 | 【2027年度後期プロテスト応募受付中！】Mリーガー白鳥翔プロにプロテストのことを聞きました！ | （変わらない） |
| study/rrBlY_X4lFA.html | `<title>` | 女流勉強会 part73 阿久津翔太・藤島健二郎・三浦智博 \| ryoei.pro | part73 阿久津翔太・藤島健二郎・三浦智博 \| 女流勉強会 \| ryoei.pro |
| study/rrBlY_X4lFA.html | og:title | 女流勉強会 part73 \| ryoei.pro | part73 \| 女流勉強会 \| ryoei.pro |
| study/rrBlY_X4lFA.html | description | 日本プロ麻雀連盟の「女流勉強会」。阿久津翔太プロ・藤島健二郎プロ・三浦智博プロが講師を務めた回です。 | （変わらない） |
| study/rrBlY_X4lFA.html | h1 | part73 | （変わらない） |
| wayhome/bD_I1lc9uZE.html | `<title>` | 第7期WRC-Rリーグ 小川尚哉 \| 帰り道ついていってイイっすか \| ryoei.pro | （変わらない） |
| wayhome/bD_I1lc9uZE.html | og:title | 第7期WRC-Rリーグ 小川尚哉 \| 帰り道 \| ryoei.pro | （変わらない） |
| wayhome/bD_I1lc9uZE.html | description | 日本プロ麻雀連盟「帰り道ついていってイイっすか」。第7期WRC-Rリーグを終えた小川尚哉への密着インタビュー動画です。 | （変わらない） |
| wayhome/bD_I1lc9uZE.html | h1 | 第7期WRC-Rリーグ 小川尚哉 | （変わらない） |
| mtsuku/ZeFtFG2ov_Q.html | `<title>` | 「どこでも行けます。」 和泉由希子 \| Mリーグチームを作ろう！ \| ryoei.pro | （変わらない） |
| mtsuku/ZeFtFG2ov_Q.html | og:title | 「どこでも行けます。」 和泉由希子 \| Mつく \| ryoei.pro | （変わらない） |
| mtsuku/ZeFtFG2ov_Q.html | description | YouTubeチャンネル「麻雀遊戯王」の企画「Mリーグチームを作ろう！」。和泉由希子プロの第2回です。 | （変わらない） |
| mtsuku/ZeFtFG2ov_Q.html | h1 | 和泉由希子 | （変わらない） |

- og:description は4つの一覧・4本の各話とも meta description と同じ文（変更の前後とも）。プロテストの一覧の検索欄は placeholder「選手名で検索」→「出演者の名前で検索」（aria-label「出演者の名前で絞り込み」はそのまま）、ヒーローの説明文は「…インタビューの動画。出演者の名前で振り返れます。」→「…インタビューの動画。最新の動画から出演者の名前で振り返れます。」
- 抜き出しは scratchpad の使い捨てのスクリプト（`<title>`・og:title・description・og:description・最初の h1 を正規表現で読む）。変更前は origin/cloudflare（73442110）の生成物

### 自己レビュー（1回目、general-purpose のサブエージェント。目的・決定・差分・コード規約を渡した）

要修正は0件。

| 指摘 | 扱い |
|---|---|
| 提案: `scripts/lib/study.py` の docstring「<title>・og:title は回の部分の後ろに「\| 女流勉強会 \|」の段を置く」は、`<title>` では間に講師が入る | 意図どおり（段の位置を言う文。`<title>` の講師は `episode_page_title` の docstring と video-study.md に書いてある） |
| 提案: `scripts/lib/mtsuku.py` の `SERIES_SHORT` のコメントにトップのチップでの使用が無い | 意図どおり（前のコメントにも無かった。この指示の範囲外） |
| 提案: 「番組」が4つの `list_page_title()` に直書き | 意図どおり（exam・study の既存の形に合わせた） |
| 補足: 一覧の末尾の `<p class="mj-lead">` も description と同じ文に変わる | 意図どおり（帰り道・Mつくと同じ作り。上の「再生成」に書いた） |
| 気づき: レビュー中に docs/decisions の未コミットの変更が現れた | 意図どおり（決定の記録をこのセッションで書いていた） |

- issue: #778 を起票した（番組の一覧の og:image を番組ごとの専用の画像にそろえる。「状況: 保留」。検索 `search/issues` で og:image・OGP と番組・一覧・Mつく・女流勉強会・プロテストの組み合わせ8通りを見て、同じ主題は無かった。近いのは #339〈帰り道の OGP、closed〉）

### マージ

- check-assets.yml を作業ブランチで手動実行: run 49924472849、24d8663fd6 で success
- push の直前の再 fetch で origin/cloudflare が進んでいた（CBL-10・ITJ-11 のコミット。変えたファイルとの重なりは無い）。`git merge --no-edit origin/cloudflare` で取り込み（衝突なし）、テストを流し直した（3390件 OK・skipped 1、node fail 0）
- `git merge-base --is-ancestor origin/cloudflare HEAD` が真を確かめ、`git push origin work/1217-vds:cloudflare` → `96d6bcda0b..ef57ee715d`
- ef57ee715d の check-runs: Workers Builds: mj は success。cloudflare での regenerate はこの時点で in_progress（本番の表示はこのセッションからは確かめていない）
- #576 にコメント 7788341574（女流勉強会の英語名・題・説明文の書き出しを変えたこと、「講師の名前等」は公開の指示に残したこと）

## 報告

- 状態: 完了
- ブランチ: work/1217-vds
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1217-VDS-01.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1217-vds
- 確認用URL: 本番に入れた（プレビューは見ていない）。この版で見える印: /exam/ の大見出しが「プロテスト」だけ（「Pro Test」が無い）、/wayhome/ のタブの題が「帰り道ついていってイイっすか | 番組 | ryoei.pro」
- マージ: 済（96d6bcda0b..ef57ee715d）
- issue: #778（起票。番組の一覧の og:image を番組ごとの専用の画像にそろえる、状況: 保留）、#576（コメント 7788341574）
- 判断が必要なこと: なし
- 未確認の項目: 本番の表示（Workers Builds の check-run は success。ブラウザでの見え方はこのセッションから確かめられない。平野さんが /exam/・/wayhome/ のタブの題と大見出しを見れば済む）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 6f51a5e9）: https://github.com/retroeater/mj-logs/tree/main/guide/6f51a5e9

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/6f51a5e9/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/6f51a5e9/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/6f51a5e9/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/6f51a5e9/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/6f51a5e9/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/6f51a5e9/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/73442110.md
