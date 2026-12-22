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

## 経過

### 1. 着手前の確認

- Chat-Ref の重複: `git log --all --grep=CHAT-1222-SNR-20` は0件で、ログのファイルも履歴に無い
- 0章: ログの「指示」欄の末尾は指示文の最後の行と一致する。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）はすべてある
- 作業ブランチ: 未マージの work/1222-snr-lastpost を続けて使った。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽（SNR-19 のログを入れた 7447890630 が無い）だったので、`git merge --no-edit origin/cloudflare` で取り込んだ（衝突なし）
- #792: open。最後のコメントは CHAT-1222-SNR-19 の判断待ち（7933447117）で、他のセッションの着手中のコメントは無い
- SNR-19 のログの `## 報告` の状態に ` / 続き: CHAT-1222-SNR-20` を足した（09db12b168。「指示」欄が変わっていないことを確かめた）

### 2. 文書の調べ（docs.x.com、2026-12-22）

- `most_recent_tweet_id` の扱い:
  - API の文書（https://docs.x.com/x-api/users/get-users-by-usernames の OpenAPI）の `user.fields` の値の一覧には無い。User の項目と `expansions` の値には `most_recent_post_id` の名前で載っている
  - X の SDK の文書（https://docs.x.com/xdks/python/reference/clients/stream の `user_fields`）の値の一覧には `most_recent_tweet_id` がある
  - 変更履歴（https://docs.x.com/changelog ）: 2019年7月31日の項に「`most_recent_tweet_id` will expand a user’s most recent post through our user object expansion」（Labs の頃）。その後の Labs の版の項に「Remove the `most_recent_tweet_id` expansion in Users」もある
  - 文書の記述は揃っていないので、何が返るかは試しで確かめた（下の3.）
- ID から時刻を求める方法: https://docs.x.com/fundamentals/x-ids 「ID format」は、ID が Snowflake で、作った時刻（Timestamp）・サーバーの番号・同じミリ秒の中の連番を含み、おおむね時刻の順に並ぶ、とだけ書いている。ビットの並びと時刻の起点は X の文書に見つからなかった（docs.x.com の検索で `1288834974657`・「extract timestamp from Post ID」を探したが、該当の記述は無い）。試しでは、広く知られた形（ID を22ビット右に寄せた値に、起点 1288834974657 ミリ秒＝2010-11-04 UTC を足す）を使い、B-2 の `created_at` と照らした
- 1回で何人分の ID が返るか: `GET /2/users/by` は1回で100人まで（今の月次と同じ呼び出し）。ID はユーザーの項目なので、人数ぶん返る
- 費用: Pricing（https://docs.x.com/x-api/getting-started/pricing 「Read operations」）は「Charged per resource returned in the response」。B-1 は返るものがユーザーだけ（`includes` が無い）なので、文書の読みでは User: Read（$0.010/人）だけで追加は無い。実額は Developer Console の使用量で見る（このセッションからは見られない）。Pricing の「Monitoring usage」に使用量の API（`GET /2/usage/tweets`）があるが、指示に無い呼び出しなので使っていない

### 3. 1人の試し（作業ブランチだけ。cloudflare に入れない）

- 入口: SNR-19 の試しの入口（limit 1）を直した（5db5b521f2）。limit 1 のとき、同じ1人に `users/by` を2回呼ぶ。1回目は B-1 で、`user.fields` に `most_recent_tweet_id` を足すだけ（展開なし）。2回目は B-2 で、`expansions=most_recent_post_id`・`tweet.fields=created_at`。手元で、B-1 の ID と B-2 のポストの ID が同じか、ID から求めた時刻と B-2 の `created_at` が2秒以内か（`created_at` は秒まで）を照らし、合った・合わないの件数だけを出す。呼ぶ前の見込み $0.025（ユーザー 2回 × $0.010 ＋ ポスト 1件 × $0.005）が上限 $0.05 を超えれば止める。limit が 1 でなければ呼ぶ前に止める
- 呼ぶ人: SNR-19 と同じく対象の並びの先頭の1人（`limit_targets`）。SNR-19 の試しとこの試しの間に、【2】を書く SNS ブックの更新の実行は無い
- `scripts/tests` の LimitTest の2件が「fetch_batch が1回だけ呼ばれる」で落ちる。この試しが2回呼ぶようにした分で、作業ブランチだけの変更なので検査は直していない
- 起動の前に、進行中・待ちの実行は 47899610594（「候補の調べもの」、待ちのまま）だけだった
- 50956640997（limit 1・dry_run 真）: success。見込み $0.025（上限 $0.05）・呼ぶ ID 1件・X API 0回
- 50956796966（limit 1・dry_run 偽）: success。X API を2回、同じ1人だけ呼んだ
  - B-1: errors 0件。展開なしで `most_recent_tweet_id` が返った（1/1人、数字の形）。`includes` は無い（ポストは返っていない）
  - B-2: errors 0件。`includes.tweets` 1件
  - 照合: B-1 の ID と B-2 のポストの ID が同じ 1/1件。ID から求めた時刻と B-2 の `created_at` が2秒以内で合った 1/1件
  - 返った数からの費用: ユーザー 2人分 × $0.010 ＋ ポスト 1件 × $0.005 ＝ $0.025（同じ人を UTC の同じ日に読んだので、Pricing の「Deduplication」で SNR-19 の試しの分と重ねてかからない見込み。実額は Developer Console）
- 【2】【5】【6】には書いていない（ログに「【5】X数値には書かなかった」）

### 4. 月次に入れたときの費用の見込み（【5】の取得済み 853人）

| 場合 | 取り方 | 月の追加 | 今の月次（約 $8.6）との合計 | 1回の上限（`MAX_COST` $12.00） |
|---|---|---|---|---|
| B-1 が取れた（この試しの結果） | 今の `users/by` の `user.fields` に `most_recent_tweet_id` を足し、ID から日付を求める | $0（文書の読み。ユーザーの読み取りに含まれる。実額は未確認） | 約 $8.6 | 変えなくてよい |
| B-1 が取れなかった場合 | 今の `users/by` に `expansions=most_recent_post_id`・`tweet.fields=created_at` を足す（B-2） | 約 $4.27（853件 × $0.005） | 約 $12.8 | 超えるので、上限と見積もり（`plan`・`check_cost` はユーザーの分だけ数える）の直しが要る |

- どちらも今の月次と同じ呼び出しに足すので、呼び出しの回数とレート制限（`GET /2/users/by` はアプリで 300回/15分）は変わらない
- B-1 の「最新のポスト」は返信・引用・リポストも含む（決定のとおり、除かずに数える）
- 非公開・凍結などで値を取れない人は、ID も返らない見込み（試していない）。ポストが1件も無い人に項目が付くかも試していない

### 5. 自己レビュー（新しい文脈のサブエージェント、1回。5db5b521f2）

- limit が無いとき（月次・sync・dry-run）は `TRIAL_LAST_POST` が空のままで、URL は変わらない。呼ぶ ID は1件まで。シートに書く処理より前に終わる。出力は件数・項目名・費用だけ
- B-1 の URL は `user.fields` に `most_recent_tweet_id` を足しただけで、`expansions`・`tweet.fields` は付かない。照合は B-1 の ID と B-2 のポストの ID が文字列で一致したものだけを比べる。だから 1/1 は「展開なしで ID が返り、その ID から作った時刻を求められた」と読める。ただし件数は1件だけ
- LimitTest の2件の失敗は、2回呼ぶようにした分だけ（親のコミットでは通る）
- 指摘（直していない。マージしない一回きりの試しで、実行は終わっている）:
  - 例外で止まると `TRIAL_LAST_POST` が "b1"/"b2" のまま残る。本番はプロセスが終わるので害は無いが、同じプロセスのテストでは残る
  - 呼ぶ前の見込みに、5xx・接続の失敗での送り直しを含めていない。今回の実行のログに「再試行」の行は0件だった（送り直しは起きていない）
- 月次に入れる実装では、この試しのコードは使わず、新しい指示で書く（ID の照合・送り直し・テストはその指示で扱う）

### 6. ログと決定を cloudflare へ入れる

- 作業ブランチには試しのコード（3aceb309c8・5db5b521f2）がある。そのため SNR-19 と同じく、origin/cloudflare から作った `work/1222-snr-lastpost-log` に `docs/logs/CHAT-1222-SNR-20.md`・`docs/logs/CHAT-1222-SNR-19.md` を写し、docs/decisions/sns.md にはこの指示の節だけを足して push する
- 試しのコードは work/1222-snr-lastpost だけにあり、cloudflare には入れていない

## 報告

- 状態: 判断待ち / 続き: CHAT-1222-SNR-21
- ブランチ: work/1222-snr-lastpost（試しのコード）・work/1222-snr-lastpost-log（ログと決定を cloudflare へ入れるため）
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1222-SNR-20.md
- 比較URL: https://github.com/retroeater/mj/compare/7447890630...work/1222-snr-lastpost
- 確認用URL: なし（ページは変えていない）。試しの実行は 50956796966
- マージ: ログと決定のみ（試しのコードは入れない）
- issue: #792
- 判断が必要なこと:
  - B-1 を採ってよいか。1人の試しで、展開なしで `most_recent_tweet_id` が返り、ID から求めた時刻が B-2 の `created_at` と合った。決定に従えば B-1 になる。月の追加は文書の読みで $0
  - 費用の実額: 今日の試し（SNR-19 の 50946979225 と、この指示の 50956796966）の分を Developer Console（https://console.x.com の使用量）で見てほしい。B-1 の取得に Posts: Read がかかっていないか（見込みはユーザーの読み取り $0.010 だけ）を、そこで確かめられる
  - 次の指示（ページと月次の実装）で決めること: 最新のポストの日付を【5】【6】に列として持つか。ID が返らない人（ポストが無い・非公開など）を足切りでどう扱うか。メディアの数・割合を載せるか（未決定のまま）
- 未確認の項目:
  - B-1 の実額（このセッションからは使用量を見られない）
  - ID から時刻を求める形（ビットの並び・起点）は X の文書に見つからなかった。照らしたのは1人の1件だけ
  - ポストが1件も無い人・非公開の人に `most_recent_tweet_id` が付くか（試していない）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj b30219c9）: https://github.com/retroeater/mj-logs/tree/main/guide/b30219c9

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/b30219c9/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/b30219c9/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/b30219c9/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/b30219c9/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/b30219c9/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/b30219c9/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/74478906.md
