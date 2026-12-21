# CHAT-1221-SNR-10

- 着手日時: 2026-12-21
- 対象issue: #792
- ブランチ: work/1221-snr-xcols
- 着手時HEAD: 122874332c

## 指示

【Claude作成】Claude Code 向け指示：X の数値の取得に、今の権限で取れる項目をすべて足し、マージ後に本番で全件を1回取り直す（CHAT-1221-SNR-08 の続き）

Chat-Ref: CHAT-1221-SNR-10

マージ: 承認済み（チャットで。条件は「止まる条件」）

貼る時機: いつでも（CHAT-1221-SNR-08 の判断待ちの後。SNR-08 と同じセッションでよい）

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1221-snr-xcols の push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。未マージの work/1221-snr-xcols を続けて使う（CHAT-1221-SNR-08 の実装〈aee7b689db まで〉を土台にするため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
選手「SNS」ページ（#792）のために、今の X のアプリの権限で、同じ費用（1人 $0.010）で取れる項目をすべて【5】に持つ。取れる項目を1人だけの試しで確定してから、全件の取り直しを1回だけ行う。

### 決定（2026-12-21、平野さん）
- 今の権限で、同じ費用で取れるものはすべて取っておく
- CHAT-1221-SNR-08 の判断待ちへの回答: 認証済みのフォロワー数（`verified_followers_count`）は今の権限では読めないので外す。SNR-08 のマージの条件 (2)「3つの値が応答にあって読める」は、この指示の止まる条件の「1人だけの試し」の条件に置き換える
- この指示の形を承認する: (1) 作業ブランチで下の「試す項目」を全部付けて1人だけ取り（$0.01）、断られずに返った項目を確かめる (2) `media_count`・SNR-08 の2つ（リストに入っている数・いいねした数）・(1) で返った項目を、すべて【5】に足す（数の項目は「最新」「前回」の両方、文や印の項目は「最新」だけ） (3) 条件をすべて満たしたらマージし、cloudflare で全件を1回取り直す（約 $8.6、上限は `MAX_COST`）。途中で失敗しても再実行しない
- 文や印の項目も「最新」だけを持つので、2026-12-19 の「消えた・非公開になったアカウントの値は消す」（docs/decisions/sns.md の CHAT-1219-SNR-02 の節）のまま扱う

### 前提（チャット側。平野さんの決定ではない）
- 試す項目（`user.fields`）: `verified`・`verified_type`・`is_identity_verified`・`subscriber_count`・`subscription_type`・`description`・`entities`・`url`・`location`・`parody`・`withheld`・`profile_banner_url`。チャット側が docs.x.com の User Lookup の `user.fields` の一覧（28個）から、公開のプロフィールに出るもので今取っていないものを選んだ
- 試さない項目: `active_follower_count`（文書に、認証したユーザー本人の分だけ・アナリティクスが有効なときだけ返るとある）、`confirmed_email`・`connection_status`・`receives_your_dm`・`receives_your_chat`・`subscribes_to_you`・`subscription`・`org_only`（このアプリと相手の関係や本人だけの情報）、`verified_followers_count`（SNR-08 の試しで `not-authorized-for-field`）。`profile_image_url` は毎日の更新が別に扱っているので足さない（要確認。重なるなら足さない）
- `media_count` は SNR-08 の1人だけの取得（run 50758675634）の応答の `public_metrics` に入っていた。保存していないだけ
- 費用は返ったユーザー1人ごとで、項目では変わらない（SNR-08 のログの経過、docs.x.com の Pricing の「Read operations」）
- 断られた項目があっても、要求全体は 400 にならず errors に入る見込み（SNR-08 の `verified_followers_count` と同じ）。試しでは、断られた項目ごとの errors の `title`・`detail` もログに書く（SNR-08 では文を出していなかった）
- 文の項目（自己紹介文など）を【5】に書くときは、改行・長さで【5】の行が崩れないかを確かめる。値はログに書かない（件数だけ）
- 今日（JST）のうちに取り直すと、【5】の「前回」は空のままになる（SNR-08 のログの経過「前提との食い違い」）。1/1 の「前回」は取り直しの値になる

## 手順
1. SNR-08 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1221-SNR-10` を足す。work/1221-snr-xcols の今の状態（aee7b689db 以降のコミット・テストの成否）を確かめる。未マージの work/ ブランチと cloudflare の差に `scripts/fetch_x_metrics.py` があるかを見る
2. 試しと実装
   - 作業ブランチで、試す項目を全部付けて `update-sns-book.yml` を mode `metrics`・`dry_run` 偽・`limit` 1 で1回だけ実行する（$0.01。試す項目を付ける入口が無ければ、作業ブランチで一時的に `USER_FIELDS` に足して実行し、実装では返った項目だけを残す）。返った項目・断られた項目（errors の `title`・`detail`）を表で書く
   - `media_count`・リストに入っている数・いいねした数・返った項目を【5】に足す（数は「最新」「前回」、文や印は「最新」だけ）。SNR-08 の版の見出し・今の cloudflare の見出しの【5】を前回として読めるようにする。テストを足し、確かめる対象を外すと落ちることも確かめる。`docs/notes/sns-book.md`「X の数値」を直す
   - 足した版で、もう一度 `limit` 1 で1回だけ実行し（$0.01）、足した項目が全部読めることを確かめる。`dry_run` 真（`limit` なし）を1回実行し、X API を呼ばず対象が 800〜900人の内であることを確かめる。ページの生成物の差分を確かめる
3. マージと全件の取り直し
   - 条件をすべて満たしたらマージし、本番に入ったことを確かめてから、cloudflare で mode `metrics`・`dry_run` 偽・`limit` なしで1回だけ実行する
   - ログに書く（SNR-08 の手順3と同じもの）: run の URL、状態ごとの件数（取得済み以外は名前の一覧つき）、数値 ID で引き直した人数とアカウント名を書き換えた人の一覧（旧 → 新）、知らせの job が動いたか。数の項目ごとに上位20人（名前・X の ID・値）の表・0 の人数・中央値・最大値、フォロワー数の上位50位との重なりの人数。印の項目は値ごとの人数。文の項目は値のある人数だけ
   - #792 に、ログの `## 経過` の取り直しの節を指してコメントする

## 止まる条件
- work/1221-snr-xcols が SNR-08 の報告（aee7b689db まで）と食い違う
- 未マージの work/ ブランチが `scripts/fetch_x_metrics.py` の `USER_FIELDS`・`VALUES`・`HEADER`・`previous_rows()`・`build_rows()` を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
- 試しで、試す項目を付けた要求全体が失敗した（400 など）。断られた項目を外して1回だけ試し直してよい（$0.01）。それも失敗したら止まる
- マージの条件のどれかを満たさない（マージも取り直しもせずに止まる）: (1) テストがすべて通る (2) 足した版の1人だけの取得で、足した項目がすべて読める (3) dry-run の対象が 800〜900人の内 (4) ページの生成物に差分が出ない
- 認証・クレジット・レート制限・アプリの停止のエラーが出た（別の手段を試さずに止まる）
- 取り直しが途中で失敗した、または打ち切られた（再実行せず、起きたことと【5】X数値の状態を報告して止まる）
- 取り直しの後、「取得済み」が対象の9割に満たない（書かれた値は消さずに、状態ごとの件数を「判断が必要なこと」に書く）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1221-SNR-10.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj b179dd8e）: https://github.com/retroeater/mj-logs/tree/main/guide/b179dd8e

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/b179dd8e/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/b179dd8e/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/b179dd8e/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/b179dd8e/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/b179dd8e/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/b179dd8e/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/559e40eb.md
