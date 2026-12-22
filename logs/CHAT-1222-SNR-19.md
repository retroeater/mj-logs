# CHAT-1222-SNR-19

- 着手日時: 2026-12-22
- 対象issue: #792
- ブランチ: work/1222-snr-lastpost
- 着手時HEAD: 896e36c34c

## 指示

【Claude作成】Claude Code 向け指示：各人の最新のポストの日付を月次で取るときの費用と取り方を調べ、1人だけ試す（調査と1人の試しだけ。CHAT-1222-SNR-18 の続き。コードはマージしない）
Chat-Ref: CHAT-1222-SNR-19
マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい（試しのコードは作業ブランチだけに置き、cloudflare に入れない）
貼る時機: いつでも（CHAT-1222-SNR-18 の判断待ちの後。SNR-18 と同じセッションでよい）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1222-snr-lastpost の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1222-snr-lastpost を使う（cloudflare から新しく作る）。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない（マージしないブランチなので、平野さんの判断で後で片付ける）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
選手「SNS」ページ（#792）の継続期間のランキングを「最終ポストが1年以内の人（アクティブなアカウント）だけ」にするために、月次の取得で各人の最新のポストの日付を取る方法と、その月の費用を確かめる。
決定（2026-12-22、平野さん。CHAT-1222-SNR-18 の判断待ちへの回答）

* 継続期間（開設が古い順）のランキングに足切りを入れる。最終ポストが1年以内の人（アクティブなアカウント）だけを並べる
* 判定は、月次の取得で各人の最新のポスト1件の日付を取る方法（チャット側の案 B）で考える。先に費用を確かめ、月の費用を見て平野さんが最終的に決める（高ければ、履歴のポスト数の増え方で判定する案 A に切り替える）
* 費用の確かめのために、作業ブランチで1人だけ X API を呼ぶ試しをしてよい（数セントまで）

前提（チャット側。平野さんの決定ではない）

* 今の取得（`scripts/fetch_x_metrics.py`、ユーザーの情報の `user.fields`）には、最新のポストの日付や ID が無い（SNR-10 の試しの項目と docs.x.com の User Lookup の一覧）
* 候補の取り方（要確認）: ユーザーのポストの一覧（`GET /2/users/:id/tweets`、`max_results` の最小値は文書で確かめる）から最新の1件の `created_at` を取る。ほかに安い取り方（ユーザーの情報に最新のポストの ID が付く項目、1回で複数人の最新のポストを取る方法など）があれば、それも調べる
* 費用は X の Pricing の文書（docs.x.com、SNR-08 で読んだページ）と、試しの前後の使用量で確かめる。費用の実額は Developer Console でしか見られないので、平野さんに見てもらうなら画面のリンクを「判断が必要なこと」に書く
* 返信・リポストを「ポスト」に含めるかで、取り方や費用が変わるなら、その違いも書く
* 非公開・凍結のアカウントは今の取得で分かるので、対象は【5】の取得済みの人（853人前後）
* 試しで取った日付・ポストの中身はログに書かない（SNR-16 の決定「取った値を公開のリポジトリに出さない」）。日付が取れたかどうかと、応答の項目の名前だけを書く

手順

1. SNR-18 のログの `## 報告` の状態の末尾に `/ 続き: CHAT-1222-SNR-19` を足す。#792 の state を REST で引く
2. X の文書で、最新のポストの日付を取る方法を調べる（エンドポイント・`max_results` の最小値・1回で何人分取れるか・返信とリポストの除き方・レート制限）。Pricing の文書で、それぞれの単価と「返ったポスト1件ごと」か「呼び出し1回ごと」かを確かめ、条文・ページの場所をログに書く
3. 作業ブランチで、最も安い方法で1人だけ取る試しを1回だけ行う（`update-sns-book.yml` に試しの入口が無ければ、作業ブランチだけで一時の入口を足す）。日付が取れたか、返ったポストの件数を確かめる
4. 月次で全員（853人前後）に行ったときの月の費用の見込みを、方法ごとに表で書く（今の月次の約 $8.6 との合計も）。平野さんに伺うこと（方法と費用で採るか、案 A に切り替えるか）を「判断が必要なこと」に書く。#792 に、ログの `## 経過` の表の節を指してコメントする

止まる条件

* #792 が閉じている、または他のセッションの着手中のコメントがある
* 1人の試しの見込みの費用が $0.10 を超える（呼ぶ前に止まる）
* 認証・クレジット・レート制限・アプリの停止のエラーが出た（別の手段を試さずに止まる）
* 試しで2人以上を呼ぶ道筋に入る（呼ぶ前に止まる）
* 試しのコードを cloudflare に入れる必要が出た（入れずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（取った日付・ポストの中身は書かない）
* マージは冒頭の「マージ:」の行のとおり（ログと決定だけを入れ、試しのコードは入れない）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1222-SNR-19.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 1. 着手前の確認

- Chat-Ref の重複: `git log --all --grep=CHAT-1222-SNR-19` は0件、ログのファイルも履歴に無い。`SNR` は既存の系列の続き
- 0章: ログの「指示」欄の末尾は指示文の最後の行と一致。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）はすべてある
- 作業ブランチ: `work/1222-snr-lastpost` はローカルにもリモートにも無かったので `git checkout -b work/1222-snr-lastpost origin/cloudflare`（896e36c34c）
- #792: open。最後のコメントは CHAT-1222-SNR-18 の判断待ち（7932360771）で、他のセッションの着手中のコメントは無い
- 続きの指示の本数: CHAT-1221-SNR-08 → SNR-10 → SNR-12 → SNR-18 → SNR-19 の5本目（`## 報告` の「未確認の項目」に書いた）
- SNR-18 のログの `## 報告` の状態に ` / 続き: CHAT-1222-SNR-19` を足した（008dd51983。「指示」欄が変わっていないことを確かめた）

### 2. 文書の調べ（docs.x.com、2026-12-22 に `.md` の版を読んだ）

- **Pricing**（https://docs.x.com/x-api/getting-started/pricing 「Credit consumption details」→「Read operations」）: 読み取りは「Charged per resource returned in the response」。Posts: Read は $0.005 per resource、User: Read は $0.010 per resource。呼び出し1回ごとではなく、返ったもの1件ごと。「Deduplication」: 同じものは UTC の1日の中で2回目からかからない（soft guarantee）。「Owned Reads」の $0.001 は自分のアプリの持ち主自身のデータだけで、連盟プロのポストには当たらない。月の上限は Post の読み取り 300万件
- **ユーザーの情報に最新のポストを付ける**（https://docs.x.com/x-api/users/get-users-by-usernames 、今の月次が使う `GET /2/users/by`）: `expansions` の値に `most_recent_post_id`（ほかに `affiliation`・`pinned_post_id`）。User の項目の説明に「Unique identifier of this User's most recent Post」。1回で100人まで（今の月次と同じ呼び出しに足せる）。展開したポストは `includes.tweets` に入り、Posts: Read としてかかる
  - `user.fields` の値の一覧（同じページの OpenAPI）には `most_recent_tweet_id`・`most_recent_post_id` が無いが、X の SDK の文書（https://docs.x.com/xdks/python/reference/clients/stream の `user_fields`）の一覧には `most_recent_tweet_id` がある
  - ID と時刻: https://docs.x.com/fundamentals/x-ids 「ID format」は、ID（Snowflake）が作った時刻を含むとだけ書き、ビットの並びは書いていない
- **ポストの一覧**（https://docs.x.com/x-api/users/get-posts 、`GET /2/users/{id}/tweets`）: 1回に1人。`max_results` は最小 5・最大 100。`exclude` に `replies`・`retweets`（返信・リポストを除ける）。`start_time`・`since_id` もある
- **検索**: `GET /2/tweets/search/recent` は「Retrieves Posts from the last 7 days」（https://docs.x.com/x-api/posts/search-recent-posts ）なので「1年以内」の判定に使えない。全期間の検索も1件ごとにかかり、上の方法より安くならない
- **レート制限**（https://docs.x.com/x-api/fundamentals/rate-limits 「Rate limit tables」）: `GET /2/users/by` はアプリで 300回/15分、`GET /2/users/:id/tweets` はアプリで 10,000回/15分

### 3. 1人の試し（作業ブランチだけ。cloudflare に入れない）

- 入口: 今の `limit` の入口（呼ぶ ID の先頭の人数だけ呼び、応答の形を出し、【5】には書かない）を使い、`scripts/fetch_x_metrics.py` を作業ブランチだけで変えた（3aceb309c8）。limit が 1 のときだけ `users/by` に `expansions=most_recent_post_id` と `tweet.fields=created_at,referenced_tweets` を足す。limit が 1 でなければ呼ぶ前に止める。見込み（ユーザー $0.010 ＋ ポスト $0.005 ＝ $0.015）を出し、$0.10 を超えれば呼ぶ前に止める。応答の形（日付・ID・中身は出さない）を出す
- 起動の前に、進行中・待ちの実行は 47899610594（「候補の調べもの」、12-07 から待ちのまま）だけだった
- 50946836055（limit 1・dry_run 真）: success。見込み $0.015・呼ぶ ID 1件・X API 0回
- 50946979225（limit 1・dry_run 偽）: success。X API を1回、1人だけ呼んだ
  - 返ったユーザー 1人・errors 0件・状態「取得済み」1
  - ユーザーの項目に `most_recent_tweet_id` が返った（`most_recent_post_id` という名前ではない）
  - `includes.tweets` に1件。ポストの項目: `created_at`・`edit_history_tweet_ids`・`id`・`referenced_tweets`・`text`。`created_at` を読めた（最新のポストの日付が取れた）。`referenced_tweets` があったので、最新のポストには返信・引用・リポストも入る
  - 返った数からの費用: ユーザー 1人 × $0.010 ＋ ポスト 1件 × $0.005 ＝ $0.015
  - 試しのコードは `most_recent_post_id` を探していたので、「most_recent_post_id のあるユーザー 0/1人」「ID から求めた時刻と created_at が合うポスト 0件」と出た。どちらも項目の名前の違いで照合できなかったもの。ID から日付を求める形は確かめられていない（呼び直していない）
- 【2】【5】【6】には書いていない（limit の道筋は書かずに終わる。ログに「【5】X数値には書かなかった」）
- 費用の実額は Developer Console（https://console.x.com の使用量）でしか見られない

### 4. 月次で全員に行ったときの費用の見込み

表の B-1〜B-3 は、チャット側の案 B（各人の最新のポスト1件の日付を取る）の取り方の違い。

対象は【5】の取得済み 853人（今の月次の呼び出しは対象 857人で約 $8.57。引き直しがあればその分が足される）。

| 方法 | 1人あたり | 月の追加（853人） | 今の月次との合計 | 確かめたこと | 返信・リポスト |
|---|---|---|---|---|---|
| B-1. 今の `users/by` に `user.fields=most_recent_tweet_id` を足し、ID から日付を求める | $0（ユーザーの読み取りに含まれる見込み） | $0 | 約 $8.6 | 未確認（展開なしで ID が返るか、ID から日付を求める形が合うか）。SDK の文書に項目の名前があるだけ | 含む（除けない） |
| B-2. 今の `users/by` に `expansions=most_recent_post_id`・`tweet.fields=created_at` を足す | $0.005（ポスト1件） | 約 $4.27 | 約 $12.8 | この試しで日付が取れた（1人） | 含む（除けない） |
| B-3. `GET /2/users/{id}/tweets` を `max_results=5` で1人ずつ呼ぶ | 最大 $0.025（ポスト5件まで） | 最大 約 $21.3 | 最大 約 $29.9 | 試していない | `exclude=replies,retweets` で除ける（除いても最大5件） |

- B-2 を月次に入れると、今の1回の上限（`MAX_COST` $12.00）を超える。上限を上げるか、見積もりに含めない形にするかを、月次を直す指示で決める必要がある
- B-1・B-2 は今の月次と同じ呼び出しに足すので、呼び出しの回数（9回）とレート制限は変わらない。B-3 は 853回の呼び出しが増える（10,000回/15分の内）
- チャット側の前提にあった「案 A（履歴のポスト数の増え方で判定）」は費用 $0（【6】の投稿数の増え方を見る。2月の月次の後から判定できる）

### 5. 自己レビュー（新しい文脈のサブエージェント、1回。3aceb309c8）

- limit が 1 のときだけ試しの項目を足す（月次・sync・dry-run の呼び方は変わらない。limit 2〜100 は呼ぶ前に止まる）。2人以上を呼ぶ道筋・シートに書く道筋は無い（limit の道筋は1人に絞って1回だけ呼び、書く処理より前に終わる。数値 ID での引き直しも無い）
- 「0/1人」「0件」は項目の名前の違いで説明がつく（同じ出力で `includes.tweets` 1件・`created_at` を読めたポスト 1件なので、展開は効いた）。ID から時刻を求める式（`(id >> 22) + 1288834974657` ミリ秒）は正しいが、この試しでは照合されていない
- 費用は文書の「per resource returned」の読みで、展開で返ったポストが Posts: Read としてかかるかは実測していない（表の金額は見込み。実額は Developer Console で見る）
- B-2 を月次に入れると、1回の見積もり（`plan`・`check_cost` はユーザーの分だけを数える）と上限（`MAX_COST` $12.00）の両方を直す必要がある
- レビューの後にコードは変えていない

### 6. ログと決定を cloudflare へ入れる

- 作業ブランチの履歴には試しのコード（3aceb309c8）があるので、CHAT-1222-SNR-18 と同じく、origin/cloudflare から作った `work/1222-snr-lastpost-log` に `docs/logs/CHAT-1222-SNR-19.md`・`docs/logs/CHAT-1222-SNR-18.md` を写し、docs/decisions/sns.md はこの指示の節だけを足して push する（docs/notes/branch-operations.md「マージしない指示のログ」の形）
- 試しのコードは work/1222-snr-lastpost だけにあり、cloudflare には入れていない

## 報告

- 状態: 判断待ち / 続き: CHAT-1222-SNR-20
- ブランチ: work/1222-snr-lastpost（試しのコード）・work/1222-snr-lastpost-log（ログと決定を cloudflare へ入れるため）
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1222-SNR-19.md
- 比較URL: https://github.com/retroeater/mj/compare/896e36c34c...work/1222-snr-lastpost
- 確認用URL: なし（ページは変えていない）。試しの実行は 50946979225
- マージ: ログと決定のみ（試しのコードは入れない）
- issue: #792
- 判断が必要なこと:
  - 最新のポストの日付の取り方: B-2（今の月次の呼び出しに展開を足す。1人の試しで日付が取れた。月に約 $4.27 増え合計約 $12.8 の見込みで、1回の上限 $12.00 を上げる直しが要る）を採るか、B-1（ID だけを取り ID から日付を求める。追加 $0 の見込みだが未確認。確かめるにはもう1回 1人の試し〈約 $0.01〉が要る）を先に確かめるか、案 A（【6】の投稿数の増え方。$0、2月の月次の後から判定）に切り替えるか（経過「4.」の表）
  - B-1・B-2 の「最新のポスト」は返信・引用・リポストも含む。アクティブの判定にそれらを含めてよいか（除くなら B-3 で、最大 約 $21.3 増）
  - 試しの費用の実額は Developer Console（https://console.x.com の使用量）で見られる。見込みは $0.015
- 未確認の項目:
  - 続きの指示の本数: この指示は CHAT-1221-SNR-08 → SNR-10 → SNR-12 → SNR-18 → SNR-19 の5本目（docs/notes/branch-operations.md「続きの指示の本数」）
  - 展開で返ったポストが Posts: Read としてかかるか（実測していない）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj a08325a8）: https://github.com/retroeater/mj-logs/tree/main/guide/a08325a8

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/a08325a8/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/a08325a8/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/a08325a8/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/a08325a8/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/a08325a8/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/a08325a8/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/74478906.md
