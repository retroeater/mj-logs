# CHAT-1220-QIZ-10

- 着手日時: 2026-12-20
- 対象issue: #279、#772
- ブランチ: work/1219-qiz-pre
- 着手時HEAD: 320cd93b23

## 指示

【Claude作成】Claude Code 向け指示：今日の一問の公開の準備の残り（レビュー・トップの枠・月次の要約）を済ませてマージする（#279・#772、未公開のまま）

Chat-Ref: CHAT-1220-QIZ-10

マージ: 承認済み（チャットで。2026-12-20、下の「止まる条件」に当たらなければマージしてよい。CHAT-1219-QIZ-09 の作業を含む。公開〈LAUNCH_DAY を書く〉はこの指示ではしない）。範囲は QIZ-09 の範囲（指示文の「マージ:」の行）に、トップの生成の今日の一問の枠の部分と scripts/fetch_hit_counts.py の summarize（今日の一問の行を足す部分だけ）とそのテストを足したもの

貼る時機: いつでも（CHAT-1219-QIZ-09 は判断待ちで止まっている）

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1219-qiz-pre の push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。未マージの work/1219-qiz-pre を続けて使う（QIZ-09 の作業を含めてマージするため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1219-QIZ-09（判断待ち）の続き。平野さんが報告の「判断が必要なこと」に答えた（2026-12-20）。残りの直しのレビュー、トップの枠、月次の要約を済ませ、公開の日の指示が `LAUNCH_DAY` を書いて生成し、公開の手順を行うだけになる形でマージする。

### 決定（2026-12-20、平野さん）
36. QIZ-09 の残りの直し（`4f20cac303..90995413c0`）を新しい文脈でレビューし、要修正が無ければ QIZ-09 の作業とあわせてマージする
37. 公開後にトップの今日の一問のカードが後から差し込まれて下の欄がずれないよう、公開されている間はトップの HTML に見出しとカード1枚分の高さの枠を最初から入れておき、中身（#N・ヒント①・答えのマス）だけを後から入れる（#780 の方針どおり）。未公開の間は今のとおり何も出さない
38. 月次で #304 に付く計測のコメントの要約（scripts/fetch_hit_counts.py の summarize）に、今日の一問の行を足す: 答えた数（月の合計）、当てた割合、前の日も答えた割合、トップの今日の一問のカードが押された数（`top-quiz`）

### 前提（チャット側。平野さんの決定ではない）
- 決定37 の作り方（チャット側の案。実物に合わせて変えてよい）: トップの生成が、生成の時点で quiz/json/top.json の `open` を読み、公開されていれば枠を焼き込む（トップの生成を quiz の生成に依存させない今の形〈QIZ-09〉を保ち、ファイルを読むだけにする）。公開の日の手順は「quiz の生成 → トップの生成」の順になる。docs/notes/static-generation.md「今日の一問の公開の切り替え」の手順を、これに合わせて直す（QIZ-09 の報告の「top_page の再生成は要らない」を置き換える）。top.json が読めない・その日の値が無いときは、枠を消して詰める（空の枠を残さない）
- 決定37 の確かめ: LAUNCH_DAY を仮に入れた生成で、トップを開いてからカードが入るまでの間に下の欄が動かないこと（CLS が 0、または Playwright で「道場部ゲスト」の見出しの位置が読み込みの前後で同じ）を、390×844 と 1920×1080 で確かめる。未公開の生成では、トップの HTML が今の cloudflare と同じ（QIZ-09 の hidden の要素を除く）こと
- 決定38 は計測の仕組み（ANL の系列の持ち物）に行を足すだけ。数え方・名前・送る側は変えない。work/1215-anl・work/1215-anl-404-log が fetch_hit_counts.py の同じ関数を変えていれば止まる
- 計測の系列（ANL）のチャットへの知らせは、チャット側が伝言で渡す（この指示ではしない）
- QIZ-09 の仮置き（quiz/json/・top.json・計測の名前・`/quiz/index.html` の 301）はそのまま

## 手順
1. 前提の確かめ: work/1219-qiz-pre の先頭が 90995413c0 を含むこと、QIZ-09 のログの報告が「判断待ち」であることを確かめ、食い違えば止まる。QIZ-09 のログの報告の状態の末尾に「 / 続き: CHAT-1220-QIZ-10」を足す。origin/cloudflare を取り込み、未マージの work/ ブランチと変えるファイルの重なりを見る
2. 決定36: `git diff 4f20cac303..90995413c0` を、新しい文脈のサブエージェントでレビューする（docs/notes/self-review.md）。決定37・38 を入れ、テストを直す・足す（直しを外すと落ちる検査を1本以上ずつ。公開の生成でトップに枠があり高さが決まっていること、未公開の生成で無いこと、top.json が無いときに枠が消えること、summarize の今日の一問の行）。全体の self-review の後、止まる条件に当たらなければマージし、本番で /quiz/ が noindex のまま動くこと・トップに今日の一問の節が出ていないこと・`/quiz/2026-12-18` の 301 を確かめる
3. 記録: 決定36〜38 を docs/decisions/quiz.md に、公開の日の手順の直しを docs/notes/static-generation.md に書く。#279・#772 にコメントする

## 止まる条件
- 手順1の前提が食い違う。#279・#772 にほかのセッションの着手中コメントがある
- 決定36 のレビューに要修正がある（生成物・画面・データを変えないものでも、直した差分は次のレビューに回すので止まる）。決定37・38 の差分の self-review の要修正で、生成物・画面・データを変えるもの、または上限（self-review.md「収束」）を超えるもの
- 未公開の生成で、トップ・/about/ の見た目が変わる。トップの HTML が QIZ-09 の hidden の要素のほかに変わる
- 公開の生成で、トップの下の欄が読み込みの前後で動く
- テストのどれかが落ちる、作業ブランチでの check-assets.yml の手動実行が success にならない
- 上の「マージ:」の行の範囲の外の生成物に差分が出る（変更前の origin/cloudflare と比べて、シートの変化で説明できる差分は除く。説明できない差分は全部ログに書いて止まる）
- 直しに、範囲の外（ほかのページ・共通の部品・ワークフロー・_headers・robots.txt・サイトマップ・llms.txt・navbar・計測の送る側と Worker）を変える必要が出る
- 未マージの work/ ブランチが、変えるファイルの同じ行・関数・節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。対象が複数なら重なる対象だけ外して進め〈外したものと理由を報告に書く〉、全部が重なるときだけ止まる、#277）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。「判断が必要なこと」に、公開の日の指示で変える箇所（ファイルと行）と、直した後の公開の日の手順の一覧、公開の生成で見たトップの枠の形（読み込みの前と後）を書く
- マージは冒頭の「マージ:」の行のとおり。マージ後の本番の反映を確かめ、15分で本番が古いままなら判断待ちにせず「未確認の項目」に回して完了にする
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1220-QIZ-10.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- Chat-Ref の重複: CHAT-1220-QIZ-10 のコミットなし。QIZ は既存の続き
- 0章: ログの指示欄の末尾が指示文の最後の行と一致
- 冒頭の雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし
- #279・#772: どちらも open。ほかのセッションの着手中コメントなし（直前は自分の QIZ-09 の判断待ちのコメント）。両方に着手中コメント
- 手順1: work/1219-qiz-pre（320cd93b23）は 90995413c0 を含む。QIZ-09 の報告は「判断待ち」→ 状態の末尾に「 / 続き: CHAT-1220-QIZ-10」を足した
- origin/cloudflare の取り込み（50コミット先行）: 衝突なしで merge（55f554a604）。cloudflare の定期の再生成が前の生成スクリプトで quiz/days.json を更新し quiz/2027-01-03/ を足していた。days.json の更新は git の名前の変更の検出で quiz/json/days.json に入った。2027-01-03 のページは候補の索引を `/quiz/players.json`（前の置き場所）で指していたので、この枝の生成で作り直した（2e8045b9bd）。作り直した後の quiz/json/days.json は `git show origin/cloudflare:quiz/days.json` と cmp で一致
- 未マージの work/ ブランチとの重なり（変えるファイル: generate_top_page.py・top.js・top.css・fetch_hit_counts.py と各テスト・index.html・docs）: work/1219-srv-icon が index.html の `<head>` のアイコンの行を変える（こちらは今日の一問の節の行だけで、別の行）。work/1215-anl・work/1215-anl-404-log は cloudflare にマージ済みで、fetch_hit_counts.py を変えている未マージの枝は無い

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 9e3993e3）: https://github.com/retroeater/mj-logs/tree/main/guide/9e3993e3

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/9e3993e3/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/9e3993e3/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/9e3993e3/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/9e3993e3/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/9e3993e3/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/9e3993e3/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/620a1e5e.md
