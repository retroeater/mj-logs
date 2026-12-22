# CHAT-1222-SNR-20

- 着手日時: 2026-12-22
- 対象issue: #792
- ブランチ: work/1222-snr-lastpost
- 着手時HEAD: 7447890630（origin/cloudflare。work/1222-snr-lastpost に merge で取り込んだ）

## 指示

【Claude作成】Claude Code 向け指示：今のユーザーの取得に最新のポストの ID を足し、ID から日付を求められるかを1人だけ試す（CHAT-1222-SNR-19 の続き。コードはマージしない）
Chat-Ref: CHAT-1222-SNR-20
マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい（試しのコードは作業ブランチだけに置き、cloudflare に入れない）
貼る時機: いつでも（CHAT-1222-SNR-19 の判断待ちの後。SNR-19 と同じセッションでよい）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1222-snr-lastpost の push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。未マージの work/1222-snr-lastpost を続けて使う（SNR-19 の試しの入口を土台にするため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）
作業ブランチの片付け: 作業ブランチは削除しない（マージしないブランチなので、平野さんの判断で後で片付ける）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
継続期間のランキングの足切り（最終ポストが1年以内）を、追加の費用なしで判定できるかを確かめる。
決定（2026-12-22、平野さん。CHAT-1222-SNR-19 の判断待ちへの回答）

* 最新のポストの日付は、まず B-1（今の `users/by` に `user.fields=most_recent_tweet_id` を足し、ID から日付を求める）を1人で試す（約 $0.01）。取れれば B-1 を採る。取れなければ B-2（展開で最新のポスト1件の `created_at` を取る。月に約 $4.27 増）を採る
* 返信・引用・リポストも、アクティブ（最終ポストが1年以内）の判定に数える（B-1・B-2 で除けないまま使う）
* ページのランキングの決定（docs/decisions/sns.md に記録する）: 総数（上位50位）はフォロワー数・フォロー数・ポスト数・いいねした数（見出しに「交流の多さ」と添える）。派生（上位20位）は継続期間（最終ポストが1年以内の人だけ）・1日あたりのポスト数・開設が新しい順。区分ごとは所属ごとと入会期ごと（取得済みが5人以上の期だけ）。リストに入っている数のランキングと性別ごとのランキングは載せない（値は持ち続ける）。メディアの数・割合は未決定

前提（チャット側。平野さんの決定ではない）

* 続きの指示の本数への回答: この指示は SNR-08 から数えて6本目になる。論点はそれぞれ別（取る項目 → 集計 → 最新のポストの取り方）で、同じ直しの繰り返しではないので進め方は変えない。B-1 か B-2 が決まれば、次はページと月次の実装の新しい指示に移る
* SNR-19 のログの経過「4.」の表の B-1: 展開なしで `most_recent_tweet_id` が返るかは未確認（SDK の文書に項目の名前があるだけ）。ID はスノーフレーク形式なら作成時刻を含む見込み（要確認。X の文書で ID から時刻を求める方法を確かめる）
* 試しで取った ID・日付・ポストの中身はログに書かない（SNR-16 の決定）。返ったかどうか、ID から求めた日付と B-2 の `created_at` が合ったか（合った・合わないだけ）を書く。合うかを比べるために、同じ1人に B-2 も1回呼んでよい（約 $0.005）
* 1回で何人分の ID が返るか・費用がユーザーの読み取りに含まれるかを、X の文書（Pricing）と使用量で確かめる

手順

1. SNR-19 のログの `## 報告` の状態の末尾に `/ 続き: CHAT-1222-SNR-20` を足す。#792 の state を REST で引く。X の文書で `most_recent_tweet_id` の扱いと、ID から時刻を求める方法を確かめ、ページの場所をログに書く
2. 作業ブランチで、SNR-19 と同じ1人に B-1 の取得を1回だけ行う（試しの入口で `user.fields` に足す）。ID が返ったか、ID から求めた日付が B-2 の `created_at` と合うかを確かめる（B-2 は同じ1人に1回だけ）
3. 結果と、月次に入れたときの費用の見込み（B-1 が取れた場合・取れなかった場合）を表で書く。平野さんに伺うことを「判断が必要なこと」に書く。docs/decisions/sns.md にこの指示の決定を記録する。#792 にログの `## 経過` を指してコメントする

止まる条件

* #792 が閉じている、または他のセッションの着手中のコメントがある
* 試しの見込みの費用が合わせて $0.05 を超える（呼ぶ前に止まる）
* 認証・クレジット・レート制限・アプリの停止のエラーが出た（別の手段を試さずに止まる）
* 試しで2人以上を呼ぶ道筋に入る（呼ぶ前に止まる）
* 試しのコードを cloudflare に入れる必要が出た（入れずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（取った ID・日付・ポストの中身は書かない）
* マージは冒頭の「マージ:」の行のとおり（ログと決定だけを入れ、試しのコードは入れない）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1222-SNR-20.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 1d61e55d）: https://github.com/retroeater/mj-logs/tree/main/guide/1d61e55d

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/1d61e55d/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/1d61e55d/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/1d61e55d/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/1d61e55d/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/1d61e55d/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/1d61e55d/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/74478906.md
