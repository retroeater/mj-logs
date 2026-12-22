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

## 経過

### 着手前の確認（手順0・1）

- 指示欄の末尾の行が指示文の最後の行（「不明な点があれば、…この行が指示文の最後の行です。」）と一致
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし
- 同じ Chat-Ref のコミット: なし（`git log --all --grep=CHAT-1221-SNR-10`）。`SNR` は既存の識別子の続き
- #792: open。着手中のコメント https://github.com/retroeater/mj/issues/792#issuecomment-7909366641
- work/1221-snr-xcols: リモートと同じ a0073f2cf2（aee7b689db の後は SNR-08 のログのコミットだけ）。SNR-08 の報告と食い違いなし。`origin/cloudflare` を merge で取り込んだ（23 コミット、衝突なし、この作業のファイルに触れるものなし）→ 122874332c
- 未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare`）で `scripts/fetch_x_metrics.py`・そのテスト・`docs/notes/sns-book.md`・`scripts/lib/sheets_write.py` を変えるもの: なし
- SNR-08 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1221-SNR-10` を足した（c8021fbabf）
- `profile_image_url` は `scripts/update_sns_book.py`（写真の取得）と `scripts/collect_saikyo_images.py` が使うので足さない（前提の「要確認」の答え: 重なる）

### 1人だけの試し（手順2の1つ目）

- 一時のコミット 3211332977 で `USER_FIELDS` に試す項目を全部付け、`describe_shape` に「ユーザーの項目」と「断られた項目など」（errors のうち `resource-not-found` 以外の title・detail）の行を足した
- run https://github.com/retroeater/mj/actions/runs/50782480450 （mode metrics・dry_run 偽・limit 1）: success。要求全体は 200（400 にならず）。費用 $0.01、【5】には書かない
- 出力（名前・ID は出ない）: 「返ったユーザー: 1人 / errors: 3件(not-authorized-for-field 3)」「状態ごと: 取得済み 1」

| 項目 | 結果 |
|---|---|
| `verified`・`verified_type`・`is_identity_verified`・`description`・`entities`・`url`・`profile_banner_url` | 返った |
| `subscriber_count` | 断られた: Field Authorization Error / Sorry, you are not authorized to access 'subscriber_count' on the user. |
| `subscription_type` | 断られた: Field Authorization Error / Sorry, you are not authorized to access 'subscription_type' on the user. |
| `parody` | 断られた: Field Authorization Error / Sorry, you are not authorized to access 'parody' on the user. |
| `location`・`withheld` | 断られず、この1人の応答に無かった（値が無い人には返らない項目。足さない。下の「判断」） |
| `public_metrics` | followers_count・following_count・like_count・listed_count・media_count・tweet_count |

### 実装（手順2の2つ目、9a9d61f7aa）

- `scripts/fetch_x_metrics.py`
  - `TEXTS`（列の名前, user.fields の名前）: 認証済み・認証の種類・本人確認済み・自己紹介・プロフィールのURL・entities・バナー画像のURL。`USER_FIELDS` は `created_at,protected,public_metrics` と `TEXTS` の項目（一時の試しの項目を置き換えた）
  - `VALUES` にメディア数（`media_count`）を足し7つ。`EXTRA_VALUES` はリスト数・いいね数・メディア数
  - `HEADER` = 名前・X・X数値ID・状態・最新（取得日と7つ）・前回（同じ組）・`TEXTS` の列（最新だけ。27列）
  - `Got` に `texts`。`parse_batch` が `text_value`（dict・list は JSON の文字列、無い・null は空、真偽値・文字列はそのまま）で読む
  - `build_rows`: 値を書かない行（非公開・凍結・アカウントなし・応答に無い・ID の形が不正など）は状態より後ろを全部空（文・印も消える。2026-12-19 の決定のまま）。取得済みの行は最新・前回・文・印
  - `describe_shape`: 「読めた人」にメディア数、「文・印の項目のある人」の行
- 前回として読む見出し: 今の【5】の見出しは 2026-12-21 の初回の見出し（`HEADER_20261221`、X数値ID の列が無い。SNR-05 の後に書く実行が無かった。下の dry-run で数値 ID を持つ人が【3】の分の 67人だけなのが裏付け）。cloudflare の版の見出しは `HEADER_20261221_ID`。どちらも `previous_rows` が読む（既存。無い列は空）。**SNR-08 の版の見出し（aee7b689db、6つの値）は【5】に一度も書かれていない**（SNR-08 は書く実行をしていない）ので、読む見出しの定数は足さない（実装が使わない「後のため」の定数を作らない）。新しい `HEADER` の行は次の月から前回として読む（テスト `test_three_values_are_written_and_carried`）
- 文の項目と【5】の行: `sheets_write.clear_and_write` は valueInputOption RAW で書くので、`=` で始まる文も式にならず、改行はセルの中に残る（行は崩れない）。自己紹介は X の上限 160 字、entities の JSON もセルの上限 50000 字より十分小さい（簡略化の印は要らない範囲）。`_ensure_grid` が列数（27）に合わせて広げる
- テスト（`scripts/tests/test_fetch_x_metrics.py`）: 既存の15件は列の並びの変更（メディア数・文・印の列）で落ちたので、期待値の列の位置と見出しの文字列を新しい形に合わせた（期待する値は変えていない。前回の切り出しを `[PREV:TEXT]` にし、全体の行の期待に文・印の空を足した）。足したもの: `test_listed_like_and_media_counts`（3つの値）、`test_texts`（真偽値・改行を含む文・entities の JSON・無い/null は空・非公開は None）、`test_texts_are_written_in_latest_only`（最新だけ・非公開は消す・前回の列が無い）、`test_describe_shape_three_values`、`test_describe_shape_texts_and_refused`（名前・値を出さない）、`test_call_urls` は `user.fields` の全体と断られた4項目が無いこと
- 確かめる対象を外すと落ちるか（scratchpad の写しで、7件すべて落ちた）: entities を `str` にする → 1件、null を "null" にする → 2件、文・印を書かない → 1件、media_count を listed_count で読む → 1件、bool を数として通す → 1件、断られた行の判定を外す → 1件、`parody` を TEXTS に足す → 4件
- `python3 -m unittest discover -s scripts/tests`: OK（skipped=1）。`node --test scripts/tests/js/*.test.js`: pass 363・fail 0
- `docs/notes/sns-book.md`「X の数値」: メディア数・文・印の項目・断られた項目・location/withheld・profile_image_url を頼まない理由・7つの値・`limit` の出力を直した（同じコミット）

### 足した版の確かめ（手順2の3つ目）

- 1人だけの取得 run https://github.com/retroeater/mj/actions/runs/50783603981 （9a9d61f7aa、limit 1、$0.01）: success
  - 「返ったユーザー: 1人 / errors: 0件」（断られた項目なし）
  - 「読めた人(取得済みのうち): リスト数 1/1人・いいね数 1/1人・メディア数 1/1人」
  - 「文・印の項目のある人: verified 1/1人・verified_type 1/1人・is_identity_verified 1/1人・description 1/1人・url 1/1人・entities 1/1人・profile_banner_url 1/1人」
  - 「状態ごと: 取得済み 1」「limit: 【5】X数値には書かなかった」
  - → マージの条件 (2) を満たす
- dry-run run https://github.com/retroeater/mj/actions/runs/50783616083 （limit なし）: success。「対象: 857人」「呼ぶ ID: 857件 / 形が不正で呼ばない ID: 0件」「リクエストの数: 9回 / 費用の見積もり: $8.57（上限 $12.00）」「【5】X数値: あり / 前回の値のある人: 858人」（今の見出しの行を前回として読めている）「数値 ID を持つ人: 67人 / 持たない人: 790人（引き直しは最大 67人・$0.67）」「dry-run: X API の呼び出し 0回」 → 条件 (3) を満たす
- ページの生成物 run https://github.com/retroeater/mj/actions/runs/50783619856 （regenerate-page、all・dry_run・compare_ref origin/cloudflare）: job regenerate success。「再生成で変わったファイル（0 件）」「両方の生成で変わったファイル 0 件のうち、中身の違うもの 0 件」 → 条件 (4) を満たす
- check-assets run https://github.com/retroeater/mj/actions/runs/50783623522 （9a9d61f7aa）: success → 条件 (1) は手元のテストと合わせて満たす

### 自己レビュー（docs/notes/self-review.md）

1回目（新しい文脈のサブエージェント、`git diff origin/cloudflare...HEAD -- scripts docs/notes`、9a9d61f7aa）: 要修正なし。レビュアーの検証: `python3 -m unittest discover -s scripts/tests` 3713件 OK（skipped 1）、写しでの変異7件（`HEADER_20261221_ID` を読まない・entities を `str`・TEXTS を書かない・`NOT_FOUND` で除かない・無い列の既定・media_count を `count` に通さない・None の分岐）がすべて落ちる、作業ブランチの run のログから【5】に SNR-08 の見出しが一度も書かれていないこと、【5】を読むのは `fetch_x_metrics.py` だけ（`git grep TAB_X_METRICS`）。

| 指摘 | 扱い |
|---|---|
| 意図1: 試しで返った `name`（表示名）の置き場が無い（`TEXTS`） | 直した（f8aa1d96c8。`TEXTS` の先頭に「表示名」。決定「(1) で返った項目をすべて足す」に当たる） |
| 意図2: `location`・`withheld` は断られていないので、ほかの人には返る見込み | 意図どおり（決定は「(1) で返った項目」。足すと条件 (2)「足した項目がすべて読める」を1人の試しで確かめられない。#792 にコメントで移した） |
| 意図3: SNR-08 の見出しを読まないのは手順の文言と違う | 意図どおり（SNR-08 の見出しは【5】に書かれていない。上の「実装」に書いた。報告にも書く） |
| 提案1: 見出しの定数のコメントと `previous_rows` の docstring の書き漏れ（メディア数・文・印） | 直した（f8aa1d96c8） |
| 提案2: module docstring に文・印は最新だけと書く | 直した（f8aa1d96c8） |
| 提案3: 「断られた項目など」の detail に ID が入りうる | 見送り（`--limit` は1〜数人の試しで使い、登録名と X の ID は公開の情報として扱う 2026-12-21 の決定がある。今の出力は title・detail だけ） |
| 提案4: sns-book.md に `media_count` も nullable と書く | 直した（f8aa1d96c8） |
| 提案5: sns-book.md の冒頭の1文が長い | 見送り（書き方の好み） |

- `name` を足した版の1人だけの取得はしていない（手順は「もう一度 `limit` 1 で1回だけ」）。`name` は既定で返る項目で、足した版の run 50783603981 の「ユーザーの項目」に `name` があった（user.fields に書いても返るものは同じ）。条件 (2) はこの run で満たすと判断した
- f8aa1d96c8 の後: `python3 -m unittest discover -s scripts/tests` OK（skipped=1）

2回目（新しい文脈のサブエージェント、`git diff 9a9d61f7aa f8aa1d96c8 -- scripts docs/notes`）: 要修正なし。レビュアーの検証: `python3 -m unittest discover -s scripts/tests` OK（skipped=1）、`fetch_x_metrics.py` だけを 9a9d61f7aa に戻した写しで新しいテストが5件落ちる、run 50783603981 の「ユーザーの項目」に `name` がある、`previous_rows` は見出しの文字列で引くので「名前」と「表示名」を取り違えない。

| 指摘 | 扱い |
|---|---|
| 意図: 条件 (2) を `name` を足す前の版（9a9d61f7aa）の run で満たすとした判断を、報告で平野さんに見えるようにするか | 報告の「未確認の項目」に書いた（(3) の dry-run・(4) の生成物も 9a9d61f7aa で確かめた。`TEXTS` の変更は対象の人数にもページにも関わらない） |
| 提案1: `TEXTS` のコメントに、`name` は既定で返る項目だと添える | 見送り（2回目の後にコードを直すとレビューを受けない版になる。decisions には書いた） |
| 提案2: テストの `user()` に `name` を足し実物の形に近づける | 見送り（同じ理由。今のテストで `name` の読み取りは `test_texts` が確かめる） |

### マージ

- マージ前に `origin/cloudflare` が進んでいた（0963823411、CHAT-1221-BTS-02 の docs のみ5コミット）。merge で取り込んだ（衝突なし）→ 1100c794ff
- check-assets run https://github.com/retroeater/mj/actions/runs/50785998140 （1100c794ff）: success
- push 直前に再 fetch し `git merge-base --is-ancestor origin/cloudflare HEAD` が真。`git push origin work/1221-snr-xcols:cloudflare`: 0963823411..1100c794ff
- 1100c794ff の check-runs: 「Workers Builds: mj」success・「Workers Builds: mj-ask」success・check success（ほかは skipped）。この変更は Actions で動くスクリプトで、ページの再生成の push の run は起きない（`scripts/fetch_x_metrics.py` は生成の入力でない。上の regenerate の比較でも差分 0）

### 全件の取り直し（手順3）

- run https://github.com/retroeater/mj/actions/runs/50786632833 （cloudflare 1100c794ff、mode metrics・dry_run 偽・limit なし、1回だけ）: success（job metrics success）
- 出力: 「対象: 857人」「呼ぶ ID: 857件 / 形が不正で呼ばない ID: 0件」「リクエストの数: 9回 / 費用の見積もり: $8.57（上限 $12.00）」「【5】X数値: あり / 前回の値のある人: 858人」「数値 ID を持つ人: 67人 / 持たない人: 790人」「数値 ID で引き直す人: 0人($0.00、見積もりとの合計 $8.57)」「【5】X数値に 857行を書いた(取得済み 853・非公開 4)」
- 状態ごとの件数: 取得済み 853・非公開 4（凍結・アカウントなし・応答に無い・ID の形が不正・取得できない・数値 ID が前と違う は 0）。取得済みは対象の 99.5%（9割を超える）
- 数値 ID で引き直した人数: 0人（「アカウントなし」が0人のため）。アカウント名を書き換えた人: なし
- 知らせの job（`metrics_notice`）: skipped（書き換えた人・書き換えなかった人・数値 ID が前と違う人が0人で `notify=false`）
- 費用: 返ったユーザー 857人 × $0.010 = 約 $8.57（実際の請求額は X の画面でしか見られない。ここからは検証できない）
- 前回: 今日（JST 2026-12-21）の取り直しなので、前の「前回」（空）のまま。1/1 の月次で今日の値が「前回」になる
- 【5】の見出しは新しい `HEADER`（28列）になったはず（書いた行数 857 + 見出し。シートの中身はセッションから読めない）

**書けなかったもの（前提との食い違い）:** 手順3の「取得済み以外は名前の一覧つき」「数の項目ごとに上位20人（名前・X の ID・値）の表・0 の人数・中央値・最大値、フォロワー数の上位50位との重なりの人数。印の項目は値ごとの人数。文の項目は値のある人数」は、人ごとの値が要る。スクリプトの出力は件数だけで、セッションは【5】を読めない（Sheets の鍵が無い。CHAT-1221-SNR-09 で止まったのと同じ）。非公開の4人の名前も出力に無い。値は【5】に書かれているので、読み方が決まれば後から出せる。取り直しは再実行しない
- #792 にコメント https://github.com/retroeater/mj/issues/792#issuecomment-7910042901 （取り直しの節を指す。`location`・`withheld` の論点を移した）

## 報告

- 状態: 判断待ち / 続き: CHAT-1221-SNR-12
- ブランチ: work/1221-snr-xcols
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1221-SNR-10.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1221-snr-xcols
- 確認用URL: なし（ページは変えていない。生成物の差分 0）
- マージ: 済（1100c794ff）
- issue: #792
- 判断が必要なこと:
  - 手順3の上位20人の表（数の項目ごと）・0 の人数・中央値・最大値・フォロワー数の上位50位との重なり、印の値ごとの人数、文の値のある人数、非公開の4人の名前は書けなかった。人ごとの値が要るが、スクリプトの出力は件数だけで、セッションは【5】を読めない。CHAT-1221-SNR-09 の (a) 作業ブランチだけの一回きりの集計を dry-run で出す (b) 集計の出力をテストつきでマージする (c) 平野さんが【5】を画面で見る、のどれで読むかの判断待ち（値は【5】に書かれている。取り直しはしない）
- 未確認の項目:
  - マージの条件 (2) は、`name`（表示名）を足す前の版 9a9d61f7aa の1人だけの取得（run 50783603981。足した項目はすべて読めた。`name` も「ユーザーの項目」にあった）で満たすと判断した。`name` を足した版 f8aa1d96c8 では取得していない（手順の「1回だけ」のため）。全件の取り直しの run は `errors` の件数を出さないので、`name` が断られていないことは【5】の「表示名」の列に値があるかで確かめる（平野さんが【5】を開いたとき、または上の判断のとき）
  - 【5】の見出しが28列の新しい形になったこと、自己紹介などの文が改行を含んでも1行に収まっていること（セッションから【5】を読めない。上と同じ機会に）
  - 実際の請求額（X の画面だけで見られる。見積もりは $8.57）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj fd0c618f）: https://github.com/retroeater/mj-logs/tree/main/guide/fd0c618f

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/fd0c618f/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/fd0c618f/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/fd0c618f/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/fd0c618f/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/fd0c618f/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/fd0c618f/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/fd0c618f.md
