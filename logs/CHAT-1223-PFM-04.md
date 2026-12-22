# CHAT-1223-PFM-04

- 着手日時: 2026-12-23
- 対象issue: #798
- ブランチ: work/1223-pfm
- 着手時HEAD: 3bb7055187

## 指示

【Claude作成】Claude Code 向け指示：CHAT-1223-PFM-03 の成果物（ページの重さの警告・検索データの先読み）をマージする

Chat-Ref: CHAT-1223-PFM-04

マージ: 承認済み（チャットで）

貼る時機: いつでも（CHAT-1223-PFM-03 は判断待ちで止まっている）

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → 下の作業ブランチを用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-pfm への push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。未マージの work/1223-pfm を続けて使う（PFM-03 の成果物がここにあるため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1223-PFM-03 で作った案4（ページの重さの警告）と案9（検索データの先読み）を本番に入れ、本番で効いていることを確かめる。新しい変更は足さない。

### 決定（2026-12-23、平野さん）
- 案4 と案9 を両方 cloudflare へマージする。チャットで示した中身: 欄に触れてすぐ1字打ってから結果が出るまで（中央値）が title/ 478 → 209ms、calendar/ 609 → 100ms、quiz/ 445 → 78ms、houou/forecast/ 664 → 101ms。検索しない人も1回 29〜59KB を余分に読む。開いてすぐ打つと縮むのは約30〜110ms。今の警告は0件。iPhone の実機では未確認

### 前提（チャット側。平野さんの決定ではない）
- チャット側の判断: 共通ナビの AI 検索には先読みを入れない。案4 の警告は朝の報告に出さず、見落としが起きたら足す。目安の値と、先読みを入れる4ページは PFM-03 のまま。前の2つは、PFM-03 の推奨どおりに進めると平野さんに伝えてある（返事は「A」だけで、個別の言及は無い）
- 2026-12-23 02:10 JST ごろの origin/cloudflare（a1afbe0e13）で試した取り込みの衝突は3ファイルで、どれも追記どうし: `scripts/tests/js/quiz.test.js`（末尾の検査。QIZ の検査と先読みの検査）、`docs/decisions/site-review.md`（UIX-04 の節と PFM-03 の節）、`docs/decisions/pros.md`（AIV-01 の節と PFM-03 の節）
- PFM-03 の後に、`assets/title.js`（UIX-04 の、0件のときの文言と「入力を消す」）と `assets/quiz.js`（QIZ の、過去の問題の一覧・次の問題までの残り）が cloudflare 側で変わった。自動で取り込めるが、先読みと合わせた動きは誰も確かめていない
- マージの後の自動再生成の見込み: この差分は regenerate-page.yml の push の対象（`scripts/generate_*.py`・`scripts/lib/**`・最上位の `*.js`）に当たらないので、動かない

## 手順
1. 取り込みと確かめ:
   - origin/cloudflare を取り込み、衝突は両方を残して解く
   - 取り込んだ後の title/ と quiz/ で、次を手元のブラウザ（headless）で確かめる。title/: 先読みが成功したとき・失敗したときの両方で、打つ前は何も知らせないこと、当たらない語で「該当する選手・タイトル戦はありません」と「入力を消す」が出て、押すと欄が空になること。quiz/: 先読みがあっても、過去の問題の一覧・答えの候補・答え終えた後の「次の問題まで」が今までどおり出ること
   - Python と JS のテストをすべて流す。取り込みの後の `assets/title.js`・`assets/quiz.js` を対象に、新しい文脈のサブエージェントのレビューを1回受ける（docs/notes/self-review.md）
   - 前のログ（CHAT-1223-PFM-03）の `## 報告` の状態の末尾に ` / 続き: CHAT-1223-PFM-04` を足す。docs/decisions の PFM-03 の節の「未マージ（判断待ち）」を、マージの結果に合う書き方に直す
   - 作業ブランチで check-assets を手動実行して success を確かめる。案4 の警告が出たら、ページ名とバイト数をログに書く（警告だけなら止まらない）
2. マージし、本番を確かめる（本番への要求は UA に `mj-internal` を含め、URL に `?v=<未使用の値>` を付ける）:
   - Workers Builds の結果と、本番の `assets/search_match.js` に `prefetch` があること
   - title/・calendar/・quiz/・houou/forecast/ の4ページで、欄に触れなくても検索のデータが読まれること、その後に1字打って結果が出ること、コンソールにエラーが出ないこと（headless のブラウザ）
   - 15分で本番が古いままなら判断待ちにせず、「未確認の項目」に回して完了にする（チャット側が後で確かめる）
3. issue: #798 の表の案4・案9 をマージ済みに直し、結果をコメントする。閉じない

## 止まる条件
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- 手順1の確かめかレビューで、先読みと cloudflare 側の変更が合わない所が見つかり、`assets/` のコードの変更が要る（直さずに止まり、直し方の案を報告に書く）
- テスト・check-assets が、この変更が原因で落ちた（無関係な一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない）
- マージの後に本番で4ページのどれかの検索が動かない: 直しを足さず、状況をログに書いて止まり、戻すかを報告の「判断が必要なこと」に書く
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。iPhone の Safari の実機での先読みは「未確認の項目」に残す
- 決定を docs/decisions の分野のファイルに足す（マージより前のコミットに入れる）
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-PFM-04.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 対応中

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 08fe82ca）: https://github.com/retroeater/mj-logs/tree/main/guide/08fe82ca

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/08fe82ca/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/08fe82ca/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/08fe82ca/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/08fe82ca/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/08fe82ca/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/08fe82ca/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/52785d34.md
