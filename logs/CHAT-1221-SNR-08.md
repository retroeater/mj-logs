# CHAT-1221-SNR-08

- 着手日時: 2026-12-21
- 対象issue: #792
- ブランチ: work/1221-snr-xcols
- 着手時HEAD: 85eca8e81d

## 指示

【Claude作成】Claude Code 向け指示：X の数値の取得に3つの値（リストに入っている数・いいねした数・認証済みのフォロワー数）を足し、マージ後に本番で全件を1回取り直す（約 $8.6）
Chat-Ref: CHAT-1221-SNR-08
マージ: 承認済み（チャットで。条件は「止まる条件」）
貼る時機: いつでも（CHAT-1221-SNR-09 とは別のセッションで並行してよい）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1221-snr-xcols の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1221-snr-xcols を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
選手「SNS」ページ（#792）のランキングの候補を、実際の数字を見て決める。そのために、X の月次の取得に3つの値を足し、今日のうちに全件を1回取り直して値を出す。
決定（2026-12-21、平野さん）

* ページの URL は `/pro/sns/`。後で足す YouTube・note も同じ `sns/` の下に置く
* 載せるランキング（X）: フォロワー数・フォロー数・ポスト数（総数、上位50位）、フォロワーの月の増加・ポストの月の増加・継続期間（開設が古い順）・1日あたりのポスト数（派生、上位20位）の7種類すべて。加えて、開設が新しい順・フォロワーの月の増加率（%）・節目（1,000・5,000・1万人など）を超えた人の3種類を載せる
* リストに入っている数（`listed_count`）・いいねした数（`like_count`）・認証済みのフォロワー数（`verified_followers_count`）は、載せる方向で、実際の数字を見てから決める
* この3つの値を【5】に足し、今日のうちに全件を1回取り直す（約 $8.6、上限は `MAX_COST`）。1/1 の月次を待たない
* この指示のマージは、次の4つをすべて満たすことを条件に承認する: (1) テストがすべて通る（旧い見出しの【5】から前回の値を読めること・新しい3列を書くことのテストを含む） (2) 作業ブランチで1人だけの取得が成功し、3つの値が応答にあって読める (3) 作業ブランチの dry-run の対象が 800〜900人の内 (4) ページの生成物に差分が出ない
* 取り直しは、マージの後に cloudflare で1回だけ行う。途中で失敗しても再実行しない

前提（チャット側。平野さんの決定ではない）

* チャット側の判断: 3つの値は「最新」「前回」の両方に足す（月の増加を後で作れるように）。1人だけの取得で値が応答に無かったものは、列を足さずに報告する
* チャット側が mj の実物（cloudflare 661a473602）で読んだこと: `scripts/fetch_x_metrics.py` の `USER_FIELDS = "created_at,protected,public_metrics"`（44行目）、`VALUES = ("フォロワー数", "フォロー数", "投稿数", "開設日")`（65行目付近）、`HEADER`（68行目）・`HEADER_20261221`（70行目）、`previous_rows()`（264行目。見出しが HEADER・HEADER_20261221 のどちらでもなければ前回を捨てる。コメント「列を足すときは HEADER と一緒に直し、今の見出しも読めるようにする」）、`post_count()`（184行目）、`MAX_COST = 12.0`、`COST_PER_USER = 0.010`。食い違えば止まる
* X の文書（docs.x.com の User Lookup）では、`public_metrics` に `listed_count`・`like_count`・`media_count` が並び、`verified_followers_count` はユーザーの項目（`user.fields`）の1つとして載っている（チャット側は検索の要約で見た。`GET /2/users/by` と `GET /2/users` の両方で受け付けるか、費用が1人単位のまま変わらないかは（要確認）。公式の文書で確かめる）
* 今朝の取得（CHAT-1221-SNR-03）と同じ日に取り直すので、【5】の「前回」は今朝の値になる。1/1 の月の増加の計算への影響は小さい見込み
* 取り直しでは、アカウント名の変更を数値 ID で追う道筋（CHAT-1221-SNR-05）が本番で初めて通る見込み（【3】に X数値ID がある人の分）
* 1/1 06:00 の確かめ（カレンダーの予定）には、チャット側が新しい3列の確かめを足す

手順

1. 確かめ
   * 上の「前提」のコードの事実を実物で確かめる。`git branch -r --no-merged origin/cloudflare` の各ブランチと cloudflare の差に `scripts/fetch_x_metrics.py`・そのテスト・`docs/notes/sns-book.md` があるかを見る
   * X の公式文書で、`verified_followers_count` を `user.fields` に足せるか（`users/by`・`users` の両方）、`public_metrics` の `listed_count`・`like_count` の名前、費用が1人単位で変わらないことを確かめ、条文・ページの場所をログに書く
2. 実装と作業ブランチでの確かめ
   * `scripts/fetch_x_metrics.py` に3つの値を「最新」「前回」の両方に足す。今の `HEADER`（3列を足す前）の【5】を前回として読めるようにする（`HEADER_20261221` と同じ扱い）
   * テストを足す（旧い見出しの【5】から前回を読む・新しい3列を書く・値が応答に無いときの扱い）。確かめる対象を外すと落ちることも確かめる
   * `docs/notes/sns-book.md`「X の数値」の列の説明を直す
   * 作業ブランチで `update-sns-book.yml` を mode `metrics`・`dry_run` 偽・`limit` 1 で1回だけ実行し（$0.01）、3つの値が応答にあることを確かめる。mode `metrics`・`dry_run` 真（`limit` なし）も1回実行し、X API を呼ばず対象が 800〜900人の内であることを確かめる。ページの生成物の差分も確かめる
3. マージと全件の取り直し
   * 条件をすべて満たしたらマージし、本番に入ったことを確かめてから、cloudflare で `update-sns-book.yml` を mode `metrics`・`dry_run` 偽・`limit` なしで1回だけ実行する
   * ログに書く: run の URL、状態ごとの件数（名前の一覧つき。取得済みは件数だけでよい）、数値 ID で引き直した人数とアカウント名を書き換えた人の一覧（旧 → 新）、知らせの job が動いたか。3つの値ごとに、上位20人（名前・X の ID・値）の表、0 の人数、中央値、最大値。フォロワー数の上位50位と、3つの値それぞれの上位20位の重なりの人数
   * #792 に、ログの `## 経過` の取り直しの節を指してコメントする

止まる条件

* 前提のコードの事実が実物と食い違う
* `verified_followers_count` を足すと費用が変わる、または `users/by` か `users` のどちらかが受け付けない（その値だけ外して進め、外したものと理由を報告に書く。3つとも外れるときは実装せずに止まる）
* 未マージの work/ ブランチが `scripts/fetch_x_metrics.py` の `VALUES`・`HEADER`・`previous_rows()`・`build_rows()` を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
* マージの条件（決定の (1)〜(4)）を1つでも満たさない（マージも取り直しもせずに止まる）
* 認証・クレジット・レート制限・アプリの停止のエラーが出た（別の手段を試さずに止まる）
* 取り直しが途中で失敗した、または打ち切られた（再実行せず、起きたことと【5】X数値の状態を報告して止まる）
* 取り直しの後、「取得済み」が対象の9割に満たない（書かれた値は消さずに、状態ごとの件数を「判断が必要なこと」に書く）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1221-SNR-08.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 85eca8e8）: https://github.com/retroeater/mj-logs/tree/main/guide/85eca8e8

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/85eca8e8/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/85eca8e8/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/85eca8e8/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/85eca8e8/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/85eca8e8/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/85eca8e8/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/eea34e83.md
