# CHAT-1221-SNR-12

- 着手日時: 2026-12-22
- 対象issue: #792
- ブランチ: work/1221-snr-agg
- 着手時HEAD: d0c8ed8535

## 指示

【Claude作成】Claude Code 向け指示：【5】X数値の値を、作業ブランチだけに足した集計で1回出す（上位の表・区分ごとの数字。X API は呼ばない。コードはマージしない。CHAT-1221-SNR-10 の続き）

Chat-Ref: CHAT-1221-SNR-12

マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい（集計のコードは作業ブランチだけに置き、cloudflare に入れない）

貼る時機: いつでも（CHAT-1221-SNR-10 の判断待ちの後。CHAT-1221-SNR-11 とは別のセッションで並行してよい。SNR-10 と同じセッションでよい）

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1221-snr-agg の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1221-snr-agg を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
選手「SNS」ページ（#792）で、どのランキング・区分を載せるかを決めるための数字を出す。【5】X数値（CHAT-1221-SNR-10 の 2026-12-21 の取り直しの値）を、作業ブランチだけに足した一回きりの集計で読む。

### 決定（2026-12-21、平野さん）
- 区分ごとの数字（性別・入会期・所属）は、作業ブランチだけで dry-run に名前を出さない集計を足す形で出す（CHAT-1221-SNR-11 の「決定」に書いたもの。SNR-09 のログの経過「読む手段の案」の (a)）
- プロの登録名・SNS のアカウントは公開情報なので、ログに書いてよい（docs/decisions/sns.md の CHAT-1221-SNR-05 の節）

### 前提（チャット側。平野さんの決定ではない）
- チャット側の判断: SNR-10 の判断待ち（上位20人の表などをどの方法で読むか）にも、区分ごとの数字と同じ (a) の方法を使う（平野さんが区分ごとの数字で選んだ方法を、同じ【5】の読み取りに当てた）。X API は呼ばない（理由: 費用。値は【5】に書かれている）。集計のコードはマージしない（理由: どのランキングを載せるかが決まる前なので、ページの生成の形に合わせて後で作る）
- チャット側の判断: 上位の表（名前・X の ID・値）と、区分ごとの数字（名前を出さない）は、別の表に分け、1つの表で名前と性別・入会期・所属を結びつけない
- 区分の値は生成済みの `pro/index.html` の各行の `data-place`・`data-joined`・`data-gender` から名前で【5】の行と突き合わせられる（SNR-09 のログの経過「手順1: 区分の値の読み方」）。集計の中で `pro/index.html` を読むか、`scripts/generate_pro_pages.py` と同じ読み方でシートから読むかは Code が既存の形に合わせて決める
- 【5】は SNR-10 で 28列の新しい見出しになったはず（SNR-10 の「未確認の項目」）。表示名（`name`）の列に値があるか、文の項目が改行を含んでも1行に収まっているかも、この集計で確かめられる
- 実行の出力（run のログ・Summary）は private のリポジトリの Actions に残る。ログ（公開の mj-logs に写る）には、下の手順で決めたものだけを写す

## 手順
1. SNR-10 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1221-SNR-12` を足す。#792 の state を REST で引く。cloudflare の `scripts/fetch_x_metrics.py` の `HEADER` と、SNR-10 で足した列を確かめる
2. 作業ブランチで、mode `metrics`・`dry_run` 真のときだけ動く一回きりの集計を足し（X API を呼ばない道筋のまま）、`update-sns-book.yml` を mode `metrics`・`dry_run` 真で1回実行する。集計の中身:
   - (A) 【5】の形: 見出しの列の数と名前、行の数、表示名の列に値のある人数、文の項目で改行を含む値の人数と、そのうち1つのセルに収まっていない行の数
   - (B) 数の項目（フォロワー数・フォロー数・投稿数・リストに入っている数・いいねした数・メディアの数）と派生（継続日数・1日あたりの投稿数・メディアの割合・リストに入っている数 ÷ フォロワー数）ごとに: 上位20人（名前・X の ID・値）の表、0 の人数、中央値、最大値、フォロワー数の上位50位との重なりの人数
   - (C) 開設が新しい順の上位20人（名前・X の ID・開設日）
   - (D) 印の項目（`verified`・`verified_type`・`is_identity_verified`）の値ごとの人数。文の項目（自己紹介・URL など）は値のある人数と、自己紹介に「連盟」を含む人数（文そのものは出さない）
   - (E) 区分ごとの数字（名前を出さない）: 性別・入会期・所属の値ごとに、取得済みの人数、フォロワー数の上位5人の値、中央値、全体の上位50位に入る人数。入会期は、取得済みが5人未満の期の数も。全体の上位50位に1人も入らない区分の値の数
   - (F) 非公開の4人の名前と X の ID（SNR-10 で書けなかったもの）
3. run の出力から、(A)〜(F) をログの `## 経過` に表で写す（(E) には名前を書かない）。平野さんに伺うことを「判断が必要なこと」に書く（どのランキングに数が足りないか、区分ごとのランキングで上位が全体と変わるか、を材料として添える）。#792 に、ログの `## 経過` の集計の節を指してコメントする（本文・状態・ラベルは変えない）

## 止まる条件
- #792 が閉じている、または他のセッションの着手中のコメントがある
- cloudflare の `scripts/fetch_x_metrics.py` が SNR-10 の報告（マージ 1100c794ff）と食い違う
- 【5】X数値が読めない、または行の数が 857 から ±5 を超えて違う
- 集計の実行が X API を呼ぶ道筋に入る（呼ぶ前に止まる）。dry-run の実行で SNS ブックに書き込みが起きる
- 集計のコードを cloudflare に入れる必要が出た（入れずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（ログと決定だけを入れ、集計のコードは入れない）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1221-SNR-12.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 53a0bee1）: https://github.com/retroeater/mj-logs/tree/main/guide/53a0bee1

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/53a0bee1/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/53a0bee1/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/53a0bee1/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/53a0bee1/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/53a0bee1/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/53a0bee1/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/58527901.md
