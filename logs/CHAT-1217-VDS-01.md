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

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 278029ea）: https://github.com/retroeater/mj-logs/tree/main/guide/278029ea

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/278029ea/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/278029ea/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/278029ea/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/278029ea/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/278029ea/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/278029ea/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/73442110.md
