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

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj bb0764e5）: https://github.com/retroeater/mj-logs/tree/main/guide/bb0764e5

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/bb0764e5/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/bb0764e5/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/bb0764e5/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/bb0764e5/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/bb0764e5/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/bb0764e5/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/f6ef715e.md
