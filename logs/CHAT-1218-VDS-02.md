# CHAT-1218-VDS-02

- 着手日時: 2026-12-17（セッションの日付。指示文の発行日は 2026-12-18）
- 対象issue: なし
- ブランチ: work/1218-vds
- 着手時HEAD: 48e41b3335

## 指示

【Claude作成】Claude Code 向け指示：番組の各話の紹介文（meta description・og:description・ヒーローの文）の書き出しを「YouTubeチャンネル「…」の…」にそろえる Chat-Ref: CHAT-1218-VDS-02 マージ: 承認済み（条件つき。下の「止まる条件」に1つも当たらなければ cloudflare へマージしてよい。2026-12-18 にチャットで承認） 貼る時機: いつでも（CHAT-1217-VDS-01 はマージ済み） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1218-vds の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1218-vds を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1217-VDS-01 で一覧の説明文を「YouTubeチャンネル「〈チャンネル名〉」の…」にそろえた。この指示では、各話の自動の紹介文（meta description・og:description・各話のヒーローの文。同じ文）の書き出しを同じ形にそろえる。
決定（2026-12-18、平野さん）

* 各話の自動の紹介文の書き出しを、次の形にそろえる（後ろの文は今のまま）
   * 帰り道: 「日本プロ麻雀連盟「帰り道ついていってイイっすか」。…」から「YouTubeチャンネル「日本プロ麻雀連盟」の企画「帰り道ついていってイイっすか」。…」へ
   * 女流勉強会: 「日本プロ麻雀連盟の「女流勉強会」。…」から「YouTubeチャンネル「日本プロ麻雀連盟」の「女流勉強会」。…」へ
   * プロテスト: 「日本プロ麻雀連盟のプロテストの動画「…」。…」から「YouTubeチャンネル「日本プロ麻雀連盟」のプロテストの動画「…」。…」へ
   * Mつく: すでにこの形（「YouTubeチャンネル「麻雀遊戯王」の企画「Mリーグチームを作ろう！」。…」）なので変えない
* 帰り道で、シートの「紹介文（補正用）」に平野さんが手で書いた回は、その文のまま（変えない）
* マージは条件つきで承認（下の「止まる条件」）

前提（チャット側。平野さんの決定ではない）

* チャット側が cloudflare の時点で見た場所（要確認、実物に合わせてよい）: `scripts/lib/wayhome.py` の `auto_description()`、`scripts/lib/study.py` の `auto_description()`、`scripts/lib/exam.py` の `auto_description()`。各モジュールの `CHANNEL_NAME`（いずれも「日本プロ麻雀連盟」）を使う。Mつくの `scripts/lib/mtsuku.py` の `auto_description()` の書き出しの組み立てが手本
* チャット側の見積もり: 書き出しが約9字増える。今の各話の meta description の最長はプロテストの88字で、`wayhome.DESCRIPTION_MAX_CHARS`（120字）に収まる見込み（要確認）
* 女流勉強会（/study/）は未公開（公開は #576、JBK の系列）。この指示で変えても公開の予定には関わらない
* 一覧の説明文・題・各話の題は CHAT-1217-VDS-01 で直し済み。この指示では変えない

手順

1. 前提の関数と `CHANNEL_NAME` を実物で確かめる（食い違えば止まる）。`git branch -r --no-merged origin/cloudflare` で、同じ関数を変えている work/ ブランチが無いかを確かめる
2. 3つの `auto_description()` の書き出しを「決定」の形に直し、テストを足し・直す（足した検査は直す前のコードで落ちることを確かめる）。`python3 scripts/regenerate.py` で wayhome_episodes・study_episodes・exam_episodes（一覧に同じ文を使う所があれば、その一覧も）を再生成し、`python3 -m unittest discover -s scripts/tests` と `node --test scripts/tests/js/*.test.js` を回す。docs/notes/video-wayhome.md・video-study.md・video-exam.md に紹介文の形の記述があれば同じコミットで直す。docs/notes/self-review.md のとおりサブエージェントに差分をレビューさせる
3. 決定を docs/decisions/wayhome.md・study.md・exam.md に足し、止まる条件に当たらなければマージする

止まる条件

* 前提の関数・定数が実物と食い違い、決定のとおりに直す方法が一つに決まらない
* 未マージの work/ ブランチが、同じ関数・行を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
* テストが1つでも落ちる
* 生成物で、紹介文の行（meta description・og:description・各話のヒーローの文、および同じ文を使う構造化データがあればその値）のほかに差が出る。各話のファイルが1つでも増える・消える
* 帰り道の「紹介文（補正用）」に値のある回の文が変わる
* 直した後の自動の紹介文が1件でも120字を超える
* 差分が次の範囲の外に出る: wayhome/・study/・exam/ の生成物、`scripts/lib/wayhome.py`・`study.py`・`exam.py`、`scripts/tests/`、sitemap-.xml の lastmod、docs/notes/video-.md、docs/decisions/、docs/logs/
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。経過に、帰り道・女流勉強会・プロテストの最新の各話1本ずつの meta description の変更前と変更後、各番組の最長の字数を表で書く
* マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1218-VDS-02.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認（2026-12-17）

- 0: このログの「指示」欄の末尾は指示文の最後の行と一致
- 同じ Chat-Ref: `git log --all --grep "CHAT-1218-VDS-02"`・ログの追加履歴とも0件。識別子 VDS はこのセッションの2本目（VDS-01 の続き）なので `XXX` の重複は見ない
- 雛形の行: Chat-Ref・マージ・貼る時機・共通手順の4行がそろう
- 続きの本数: 前の指示は CHAT-1217-VDS-01（完了）。この指示は2本目
- CLAUDE.md: `git log HEAD..origin/cloudflare -- CLAUDE.md` は0件
- 作業ブランチ: work/1218-vds はローカル・リモートとも無く、`git checkout -b work/1218-vds origin/cloudflare`（48e41b3335）
- 「マージ: 承認済み（条件つき）」の範囲: 変える範囲（`scripts/lib/`・生成物）は branch-operations.md の例外の外。着手前に平野さんに質問し、回答「承認済みとして進める」（2026-12-17、このセッション）
- 前提の場所: `auto_description()` は3つとも前提どおり。`CHANNEL_NAME` は study.py・exam.py にあり、wayhome.py には無い（文の中に「日本プロ麻雀連盟」を直書き）。wayhome.py に同じ値の `CHANNEL_NAME` を足して使う（出力は決定の文と同じ。上の質問で平野さんに伝えた）
- 未マージの work/ ブランチ: 変えるファイル（3つの lib・wayhome/・study/・exam/・docs/notes/video-*.md）に触れるのは work/1215-anl だけで、各ページの `<head>` に hit.js の `<script>` を1行足すもの。紹介文の行とは別の箇所なので止まらない
- 紹介文の読み手（`git grep`）: `exam.auto_description`・`study.auto_description` は各 lib の `build_episodes()`、`wayhome.auto_description` は `episode_descriptions()` だけが呼ぶ。生成で使うのは各話のヒーローの文と `PageMeta.description`（meta description・og:description）。一覧の生成（generate_video_wayhome.py・generate_study.py・generate_exam.py）は各話の紹介文を使わない。各話の構造化データ（BreadcrumbList だけ）に紹介文は入らない

### 実装（b7b6f53c93）

- `scripts/lib/wayhome.py`: `CHANNEL_NAME = "日本プロ麻雀連盟"` を足し、`auto_description()` の書き出しを「YouTubeチャンネル「{CHANNEL_NAME}」の企画「{SERIES_NAME}」。」に
- `scripts/lib/study.py`: 「YouTubeチャンネル「{CHANNEL_NAME}」の「{SERIES_NAME}」。」、`scripts/lib/exam.py`: 「YouTubeチャンネル「{CHANNEL_NAME}」のプロテストの動画「{title}」。」
- テスト: test_wayhome_links.py（`test_auto_without_episode_no`）・test_study.py・test_exam.py（`test_description`）の期待の文を直した。「紹介文（補正用）」の回はその文のまま、の検査は既存の `test_override`・`test_override_used_in_three_places`（変えていない）
- docs/notes/video-wayhome.md・video-study.md・video-exam.md の紹介文の形を直した
- テスト: `python3 -m unittest discover -s scripts/tests` → OK（skipped 1）、`node --test scripts/tests/js/*.test.js` → fail 0
- 直した検査が変更前のコードで落ちること: origin/cloudflare の worktree にテストの3ファイルを写して `-p "test_[esw]*.py"` → 3件 FAIL（test_exam・test_study の `test_description`、test_wayhome_links の `test_auto_without_episode_no`）
- 再生成: 手元はシートの鍵が無いので（VDS-01 と同じ）、`regenerate-page.yml` を作業ブランチで手動実行（`target_page=wayhome_episodes study_episodes exam_episodes`）
- run 50106866302: success。bot のコミット 9056226ecc

### 生成物の確かめ（9056226ecc）

- `git diff --name-status b7b6f53c93..9056226ecc`: 101ファイル、すべて M（増えた・消えたファイルは無い。wayhome/ は 47 ファイルで前後同じ）。wayhome 46・study 40・exam 13（各話。一覧は変わらない）、sitemap-wayhome.xml・sitemap-exam.xml
- 変わった行の種類（追加・削除の行の先頭のタグで数えた）: meta description 99・og:description 99・`<p class="mj-video-hero-desc">` 99・lastmod 59（wayhome 46・exam 13）。ほかの行の差は無い
- 各話の紹介文を変更前（origin/cloudflare 48e41b3335 の生成物の写し）と1本ずつ比べた（scratchpad の使い捨てのスクリプト）: 3か所（meta・og・ヒーロー）は前後とも同じ文。変更後は「変更前の文の書き出しを決定の形に置き換えただけ」と全99本で一致（食い違い0）
- 「紹介文（補正用）」: 変更前の帰り道の各話46本は、すべて自動の文の書き出し（「日本プロ麻雀連盟「帰り道ついていってイイっすか」。」）で始まり、手で書いた文の回は0本だった（変わった回はすべて自動の文）。シートはこのセッションから読めないので、列の値そのものは見ていない。手で書いた回がその文のままであることは既存のテスト `test_override`・`test_override_used_in_three_places` が確かめている
- 再生成の後のテスト: `python3 -m unittest discover -s scripts/tests` → OK（skipped 1）、node → fail 0

### 変更前と変更後（最新の各話の meta description、各番組の最長の字数）

| ページ | 変更前 | 変更後 |
|---|---|---|
| wayhome/bD_I1lc9uZE.html | 日本プロ麻雀連盟「帰り道ついていってイイっすか」。第7期WRC-Rリーグを終えた小川尚哉への密着インタビュー動画です。 | YouTubeチャンネル「日本プロ麻雀連盟」の企画「帰り道ついていってイイっすか」。第7期WRC-Rリーグを終えた小川尚哉への密着インタビュー動画です。 |
| study/rrBlY_X4lFA.html | 日本プロ麻雀連盟の「女流勉強会」。阿久津翔太プロ・藤島健二郎プロ・三浦智博プロが講師を務めた回です。 | YouTubeチャンネル「日本プロ麻雀連盟」の「女流勉強会」。阿久津翔太プロ・藤島健二郎プロ・三浦智博プロが講師を務めた回です。 |
| exam/bHrWitW4nCo.html | 日本プロ麻雀連盟のプロテストの動画「【2027年度後期プロテスト応募受付中！】Mリーガー白鳥翔プロにプロテストのことを聞きました！」。白鳥翔プロ・部谷幸則プロが出演しています。 | YouTubeチャンネル「日本プロ麻雀連盟」のプロテストの動画「【2027年度後期プロテスト応募受付中！】Mリーガー白鳥翔プロにプロテストのことを聞きました！」。白鳥翔プロ・部谷幸則プロが出演しています。 |

| 番組 | 各話の本数 | 最長（変更前） | 最長（変更後） | その回（同じ字数の回が複数あればその1つ） |
|---|---|---|---|---|
| 帰り道 | 46 | 70字 | 87字 | wayhome/kf3RaFtz8o8.html |
| 女流勉強会 | 40 | 50字 | 64字 | study/tahEI_Q93n4.html |
| プロテスト | 13 | 88字 | 102字 | exam/bHrWitW4nCo.html |

- 字数は Python の `len()`（HTML の実体参照を戻した後）。どれも 120字（`wayhome.DESCRIPTION_MAX_CHARS`）以下。書き出しは帰り道 +17字・女流勉強会 +14字・プロテスト +14字（チャット側の見積もり「約9字」より長いが、上限には収まる）

### 自己レビュー（1回目、general-purpose のサブエージェント。目的・決定・差分・コード規約を渡した）

要修正は0件。レビュー側でも生成物を変更前の写しと突き合わせ（不一致0）、テスト（3438件 OK・skipped 1、node fail 0）と、lib だけ変更前に戻すと直した3件が落ちることを確かめていた。

| 指摘 | 扱い |
|---|---|
| 提案: 帰り道の46回はすべて自動の文で、「補正用の文が変わらない」は生成物では確かめる対象が無い。ログにそう書く | 意図どおり（上の「生成物の確かめ」に書いた） |
| 提案: generate_video_wayhome.py の一覧の description は「日本プロ麻雀連盟」「帰り道ついていってイイっすか」を直書き。`wayhome.CHANNEL_NAME`・`SERIES_NAME` に寄せられる | 見送り（一覧はこの指示の範囲外。出力は変わらない） |
| 提案: 「約9字」の見積もりと実際（+17字・+14字）の違いをログに | 意図どおり（上の表の下に書いた） |
| 提案（既存）: `long_description_messages()` は自動の文が120字を超えても「「紹介文（補正用）」が…」と出す | 見送り（既存の動き。帰り道の最長は87字で当たらない） |
| 細かい点（既存）: video-wayhome.md「2か所で同じ文」は og:description を含めると3か所 | 見送り（この指示で直した行の外の既存の記述） |

### マージ

- check-assets.yml を作業ブランチで手動実行: run 50108192378、77bc829eaf で success
- push の直前の再 fetch で origin/cloudflare が進んでいた（EKS-03・TOP-105 のコミット。変えたファイルとの重なりは無い）。`git merge --no-edit origin/cloudflare`（衝突なし）、テストを流し直した（OK・skipped 1、node fail 0）
- `git merge-base --is-ancestor origin/cloudflare HEAD` が真を確かめ、`git push origin work/1218-vds:cloudflare` → `8abb8eec5e..cbe241b182`
- cbe241b182 の check-runs: Workers Builds: mj は success。cloudflare での regenerate はこの時点で in_progress（本番の表示はこのセッションからは確かめていない）

## 報告

- 状態: 完了
- ブランチ: work/1218-vds
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1218-VDS-02.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1218-vds
- 確認用URL: 本番に入れた（プレビューは見ていない）。この版で見える印: 帰り道の各話（例 /wayhome/bD_I1lc9uZE.html）のヒーローの紹介文が「YouTubeチャンネル「日本プロ麻雀連盟」の企画「帰り道ついていってイイっすか」。」で始まる
- マージ: 済（8abb8eec5e..cbe241b182）
- issue: なし
- 判断が必要なこと: なし
- 未確認の項目: 本番の表示（Workers Builds の check-run は success。ブラウザでの見え方はこのセッションから確かめられない。平野さんが帰り道・プロテストの各話のヒーローの紹介文を見れば済む）。帰り道の「紹介文（補正用）」は今は手で書いた回が無く、生成物では確かめる対象が無かった（既存のテストで確かめている）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj cbe241b1）: https://github.com/retroeater/mj-logs/tree/main/guide/cbe241b1

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/cbe241b1/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/cbe241b1/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/cbe241b1/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/cbe241b1/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/cbe241b1/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/cbe241b1/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/2c212c7a.md
