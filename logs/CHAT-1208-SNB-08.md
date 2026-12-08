# CHAT-1208-SNB-08

- 着手日時: 2026-12-08
- 対象issue: #724
- ブランチ: work/1208-snb
- 着手時HEAD: 1ea3081bda（マージ済みの work/1208-snb を origin/cloudflare へ fast-forward）

## 指示

【Claude作成】Claude Code 向け指示：Mつくの出演者も X の表示の対象にし、帰り道で連盟プロ以外しか出ない新しい回を知らせる（例外の一覧つき） Chat-Ref: CHAT-1208-SNB-08 マージ: 承認済み（チャットで。条件つき: 下の「止まる条件」のマージの4条件をすべて満たすときだけ。1つでも外れたらマージせずに止まる） 貼る時機: いつでも（CHAT-1208-SNB-07 は実装をマージ済みで、判断待ちで止まっている） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1208-snb の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1208-snb を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」） 未マージの作業ブランチを続けるときの衝突: 両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突は除く）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1208-SNB-07（#724）の判断待ちへの回答。Mつくは最強戦と同じく連盟と直接関係のない番組なので、出演者も X の表示の対象にする。帰り道は、連盟プロ以外しか出ない新しい回を知らせ、平野さんが認めた回は例外の一覧で知らせから外す。2026-12-09 04:10 JST の SNS ブックの更新より前にマージできるのが望ましい（間に合わなければ下の扱い）。
決定（2026-12-08、平野さん）

* Mつくは、最強戦と同じく連盟と直接関係のない番組。出演者が誰でも問題ない（連盟プロ以外しか出ない回の検知はしない）
* X の表示の決まりの「最強戦に出場あり」と同じく、Mつくの出演者（作る人・指名選手）も X を表示する（現役の他団体プロでなくても「-」にしない）
* 帰り道: 連盟プロ以外しか出ていない回を検知して知らせ、平野さんが例外として認めた回は出す。今ある「ワールド・リーチ・プロ タマシュ・エルドス」の回（o28svvuVI0M）は例外として認めた
* プロテスト: 出演者のいない2回を含め、今のままでよい（検知しない）
* 例外の一覧はリポジトリに置き、足すときは平野さんがチャットで認め、チャット側が Code への指示にして足す（シートの手作業は増やさない）
* SNB-07 の「マージの条件2の読み方」（2回目のレビューの任意の指摘を直さずに #724 に移してマージした）は、docs/notes/self-review.md「収束」のとおりでよい
* マージは条件つきで承認する（下の4条件をすべて満たすとき）

前提（チャット側。平野さんの決定ではない）

* SNB-07 の検知の読み方（#724 のコメント 7511873533）: 帰り道は見出しの選手を出演者とし、在籍の連盟プロは `pro/search.json` の名前で見分けた。常設の検知では、生成のデータ（シートを「別名」で直した値）から同じ判定をする形を案とする（要確認）
* 知らせ方は既存の仕組みに合わせる（帰り道の生成・再生成の知らせ〈`regenerate-page.yml` の wayhome_notice など〉、または毎朝の運行の検知の issue。どれを使うかは Code が決め、理由をログに書く。新しいワークフローは足さない）
* 例外の一覧の置き場所（`data/` の小さなファイルか、生成スクリプトの定数）は Code が決める。一覧には動画の ID と、認めた日・Chat-Ref を残す
* Mつくの出演者の読み方は `generate_mtsuku` の `resolve_people()`（作る人と指名選手、「別名」で現在名に直す。docs/notes/video-mtsuku.md）と同じにする（要確認）。SNS ブックの更新のジョブから Mつくのシートを読めるかは要確認（読めなければ止まる）
* 2026-12-09 04:10 JST の更新より前にマージできなかったときは、その更新で Mつくの出演者の X の空欄に「-」が入る。その場合は、入った「-」の人数と名前を #724 のコメントに書き（ログには数だけ）、消すかは平野さんの判断にする（この指示では【2】を直さない）

手順

1. CHAT-1208-SNB-07 のログの `## 報告` の状態を「完了」に、「判断が必要なこと」を「なし（回答: CHAT-1208-SNB-08）」に直す。#724 に着手中のコメントを書く。未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare`）が `scripts/update_sns_book.py`・`scripts/lib/sns_book.py`・`update-sns-book.yml`・帰り道の生成のスクリプトを変えていないかを確かめる
2. SNS ブックの「最強戦に出場あり」の判定に Mつくの出演者を足す。帰り道の検知と例外の一覧（最初は o28svvuVI0M の1件）を実装する。検査を `scripts/tests/` に足す（Mつくの出演者は「-」にしない・例外の回は知らせない・新しい該当の回は知らせる）。docs（sns-book.md・video-wayhome.md・video-mtsuku.md の該当の節）と決定を合わせ、新しい文脈のサブエージェントに差分をレビューさせる（docs/notes/self-review.md。往復は2回まで）
3. 作業ブランチで `update-sns-book.yml` の dry-run と、帰り道の検知を動かすワークフローの手動実行を行い、件数を確かめる。マージの4条件がそろえばマージする

止まる条件

* マージの4条件（1つでも外れたらマージせずに止まり、外れた条件を報告に書く）:
   1. `python3 -m unittest discover -s scripts/tests` がすべて通る
   2. 2回目までのレビューで、要修正の指摘が残らない（書き方の提案は docs/notes/self-review.md「収束」のとおり #724 に移してよい）
   3. dry-run の「-」にする件数（X・note・YouTube ごと）が、別に数えた件数と一致し、SNB-07 の dry-run（X 368）から、Mつくにだけ出ている人の数だけ減っている（両方の数と差をログに書く）
   4. 帰り道の検知が、今の回で0件（例外の o28svvuVI0M を除いて）
* SNS ブックの更新のジョブから Mつくのシートを読めない
* 前提の関数・決まりが実物と食い違う
* 未マージの work/ ブランチが、変えるファイルの同じ関数・節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
* 一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。報告には次を数で書く（名前・アカウントはログに書かない）: 区分ごと（現役の他団体プロ・最強戦〈対局者〉あり・最強戦の司会・実況・解説だけ・Mつくだけ・どれもなし）の人数、空欄→「-」の数（X・note・YouTube ごと）、入力済みの X で対象に当たる人の数、帰り道の検知の数と例外の数、知らせ方に選んだ仕組み、マージの4条件のそれぞれの結果、マージが 2026-12-09 04:10 JST の前か後か（後なら入った「-」の数と #724 のコメントの URL）
* 決定を docs/decisions/ の分野のファイルに足す
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1208-SNB-08.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 対応中
- ブランチ: work/1208-snb
- ログ: https://github.com/retroeater/mj/blob/work/1208-snb/docs/logs/CHAT-1208-SNB-08.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1208-snb
- 確認用URL: なし
- マージ: 未
- issue: #724
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 1ea3081b）: https://github.com/retroeater/mj-logs/tree/main/guide/1ea3081b

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/1ea3081b/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/1ea3081b/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/1ea3081b/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/1ea3081b/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/1ea3081b/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/1ea3081b/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/fee69778.md
