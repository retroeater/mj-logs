# CHAT-1217-RDR-13

- 着手日時: 2026-12-18
- 対象issue: #304・#568
- ブランチ: work/1217-rdr
- 着手時HEAD: f6ef715e

## 指示

【Claude作成】Claude Code 向け指示：ics・RSS の取得回数を月次に数えて #304 に出し、404 の区分に「.html なし」を足す Chat-Ref: CHAT-1217-RDR-13 マージ: 判断待ちで止まる 貼る時機: CHAT-1217-RDR-12 のマージの後（cloudflare に `scripts/fetch_redirect_counts.py` の 404 の集計が入っていること。入っていなければ何もせず止まる） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1217-rdr の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1217-rdr を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない。RDR-12 でマージ済みの同名のブランチが残っていれば、その手順のとおりに扱う）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1217-RDR-11 の試し（ics・RSS の取得を同じデータで数えられる）を受けて、`/pro/*/plans.ics` と `/feed.xml` の取得回数を月次の集計に足し、#304 にコメントする。あわせて、#568 の 404 の区分に「今あるページ（`.html` なし）」を足す。
決定（2026-12-17、平野さん）

* ics・RSS の取得回数を毎月数える。出し先は #304。UA の種類ごと（Google カレンダー・Apple のカレンダー・集約サービス・ブラウザ など）の全体の件数で出す
* #568 の 404 の区分に「今あるページ（`.html` なし）」（例 `/resource_dictionary` で `/resource_dictionary.html` がある）を足し、「直せる見込みのある行」に出す。直す（301 を足す）かは件数を見てから別に決める
* この指示のマージは判断待ちで止まる（dry-run の #304 のコメントの見本を見てから決める）
* 以前からの決定（docs/decisions/cloudflare.md の CHAT-1217-RDR-11 の節）: 404 は今ある転送の月次の集計に足す（別のスクリプト・ワークフローは作らない）

前提（チャット側。平野さんの決定ではない）

* RDR-11 の試し（RDR-11 のログ `## 経過`「ics・RSS の取得の試し」と `## 報告`）: 32日の `/pro/*/plans.ics` は 6,110件（ボット以外 6,080件）。`OshiFeed/0.1 (server)` 2,620件、Google カレンダー 1,210件（うち 301 が660件）、Apple のカレンダー（`dataaccessd`）970件、ブラウザ約1,300件。`/feed.xml` は0件（本番は 200）
* チャット側の案（実物に合わせて変えてよい）:
   * 同じスクリプトに3つ目の問い合わせを足す（404 と同じく、失敗しても転送と 404 の分は書き、失敗はコメントに1行出す）
   * 選手ごとには分けない（`/pro/*/plans.ics` は全選手の合計）。UA の種類の分け方は RDR-11 の顔ぶれから決め、分類できなかった UA は「その他」。状態コード（200・304・301 など）の分かれも出す
   * 件数は「登録の人数」ではなく「取りに来ている先が残っているか」を表す（サーバーがまとめて取りに来るものがある）ことを、コメントに1行で書く
   * CSV は 404 と同じく `docs/redirect-counts/` に月ごとに書く（名前は Code が決める）
   * ボットを除く条件は変えない（RDR-11 の報告の見立てのとおり、全体の件数で見る）
* RDR-11 の未確認の項目: Google カレンダーの ics の 301 が http→https か。`clientRequestScheme` で分ければ確かめられる見込み（要確認。この指示で確かめてログに書く）
* #304 は月次の運用チェックの常設 issue で、ANL（#550）の月次のコメントも出る予定（`fetch-hit-counts.yml`、未マージの見込み。要確認）。この指示では `fetch-hit-counts.yml` を変えない

手順

1. ics・RSS の月次の集計。
   * `scripts/fetch_redirect_counts.py` に、前月（JST）の `/pro/*/plans.ics` と `/feed.xml` の件数を UA の種類と状態コードごとに数える問い合わせを足し、CSV に書き、#304 へのコメントの文面を作る。ワークフロー `fetch-redirect-counts.yml` に #304 へコメントする段を足す（今の #568 への段の形に合わせる）
   * テストを足す（UA の分け方・失敗で転送と 404 の分が止まらないこと）。足したテストは、確かめる対象を外すと落ちることを確かめる
   * docs/notes/redirects.md「流入の測り方」と docs/notes/github-actions.md「ワークフローの一覧」の `fetch-redirect-counts.yml` の行に足す（追記先の今の内容を読む）
2. 404 の区分に「今あるページ（`.html` なし）」を足す。 `<パス>.html` がリポジトリにある 404 のパスをこの区分にし、「直せる見込みのある行」に出す。テストを足す
3. dry-run で見本を作る。
   * 作業ブランチで `fetch-redirect-counts.yml` を `dry_run: true`・`month: 2026-11` で手動実行する
   * ログの `## 経過` に、#304 へのコメントの見本（全文）、#568 のコメントの 404 の節（全文）、`.html` なしの区分の行数と件数、Google カレンダーの 301 の `clientRequestScheme` の分かれを書く
   * 転送の 301 の件数と、404 の全体・ボット以外の件数が、足す前の cloudflare のコードの dry-run と同じことを確かめる（`.html` なしの区分へ移った分だけ区分ごとの合計が動くのはよい）

あわせて:

* #304 と #568 に着手中のコメントを書く（本文・状態・ラベルは変えない）

止まる条件

* 貼る時機の前提（cloudflare に RDR-11・12 の 404 の集計が入っている）が満たされない
* 他のセッションが #304 か #568 に着手中のコメントを書いている
* 未マージの work/ ブランチが `scripts/fetch_redirect_counts.py`・`.github/workflows/fetch-redirect-counts.yml`・docs/notes/redirects.md の同じ関数・同じ行・同じ節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。`git branch -r --no-merged origin/cloudflare` で確かめる）
* #304 へのコメントに、ワークフローに新しい権限（`issues: write` を持つ job の追加など、今の #568 への段に無いもの）が要る（足さずに止まり、要る権限を報告する）
* dry-run の手動実行が失敗し、1回の直しで通らない
* 転送の 301 の件数、404 の全体・ボット以外の件数が、足す前と変わる（外の API の数なので、食い違ったら同じ実行をもう1回行い、それでも食い違えば止まる）
* 差分が次の外に出る: `scripts/fetch_redirect_counts.py`、`scripts/tests/` の下、`.github/workflows/fetch-redirect-counts.yml`、docs/notes/redirects.md、docs/notes/github-actions.md、docs/logs/、docs/decisions/
* UA の表に人の名前・メールアドレス・トークンらしい文字列が入る（伏せて読めなくなるなら、表を書かずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり（判断待ちで止まる。ログと決定の記録だけを cloudflare に入れるかは docs/notes/branch-operations.md に従う）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1217-RDR-13.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 対応中
- ブランチ: work/1217-rdr
- ログ: https://github.com/retroeater/mj/blob/work/1217-rdr/docs/logs/CHAT-1217-RDR-13.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1217-rdr
- 確認用URL:
- マージ:
- issue: #304・#568
- 判断が必要なこと:
- 未確認の項目:
- エラー:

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
