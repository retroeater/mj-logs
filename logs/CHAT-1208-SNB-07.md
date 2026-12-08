# CHAT-1208-SNB-07

- 着手日時: 2026-12-08
- 対象issue: #724
- ブランチ: work/1208-snb
- 着手時HEAD: e442f2dfa6（0ac179949d に origin/cloudflare 7514ac74b3 を取り込んだマージ）

## 指示

【Claude作成】Claude Code 向け指示：「最強戦に出場」に司会・実況・解説を含め、SNB-06 の残りのレビューを受けてマージする（Mつく・帰り道・プロテストで連盟プロ以外しか出ない回を検知する） Chat-Ref: CHAT-1208-SNB-07 マージ: 承認済み（チャットで。条件つき: 下の「止まる条件」のマージの4条件をすべて満たすときだけ。1つでも外れたらマージせずに止まる） 貼る時機: いつでも（CHAT-1208-SNB-06 は判断待ちで止まっている） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1208-snb の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。未マージの work/1208-snb を続けて使う（CHAT-1208-SNB-06 の実装の続きのため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」） 未マージの作業ブランチを続けるときの衝突: 両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突は除く）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1208-SNB-06（#724）の判断待ちへの回答。「最強戦に出場」に司会・実況・解説を含め、SNB-06 の2回目の後の直し（d2a57faf73）と合わせてレビューを受け、マージする。あわせて、Mつく・帰り道・プロテストで連盟プロ以外の人しか出ていない回を検知して報告する（ページは変えない）。SNB-04〜06 の判断待ちを閉じる。
決定（2026-12-08、平野さん）

* 「最強戦に出場あり」には、対局者に加えて司会・実況・解説も含める（ABEMA ブックの出演者も読む）
* Mつく・/live の出演者も決まりのとおり扱う（現役の他団体プロでなく最強戦に出ていない人は X を「-」）。番組の出演者を表示の対象に足す例外は作らない
* Mつく・帰り道・プロテストは、連盟プロ以外の人しか出ていない回は出さない方向。そうした回があるかを検知する（この指示では検知と報告だけで、ページは変えない）
* 放送対局（/live）は試合の記録なので、退会者だけの卓があっても許容する（検知の対象にしない）
* 入力済みの X は今までどおり上書きしない（SNB-06 で挙がった6人も、X は今のまま）
* マージは条件つきで承認する（下の4条件をすべて満たすとき）
* SNB-04・05・06 の判断待ちは、この指示で閉じる

前提（チャット側。平野さんの決定ではない）

* SNB-06 の実装は作業ブランチにあり、マージの4条件のうち 1・3・4 は満たし、2 は d2a57faf73 の差分がレビューを受けていないため満たしていない（SNB-06 の `## 報告`）。最強戦の判定は今「最強戦」シートの名前の列（対局者）だけ
* ABEMA ブックの司会・実況・解説は【2】最強戦の司会・実況・解説の列（【3】手動補正で上書き）にあり、名前の読み分けは `abema_book.cast_names()`（docs/notes/abema-book.md「司会・実況・解説の読み分け」「生成の読み方」）。この読み方をそのまま使い、名前は「別名」で現在名に直して照らす（要確認）。SNS ブックの更新のジョブから ABEMA ブックを読めるかは要確認（読めなければ止まる）
* SNB-06 の dry-run では、入力済みの X で「-」の対象に当たる人は6人で、うち5人は最強戦のページに司会・実況・解説として出る人（SNB-06 のログ・#724 のコメント）。この指示の後は1人前後になる見込み（要確認）
* 検知の対象と読み方（要確認）: Mつく（作る人・指名選手、docs/notes/video-mtsuku.md）・帰り道（docs/notes/video-wayhome.md の出演者）・プロテスト（「出演者」の列、docs/notes/video-exam.md）。各回の出演者を「別名」で現在名に直し、「プロ」（在籍）に1人もいない回を数える。出演者の無い回は別に数える。在籍でない連盟の元プロ（退会者）は「連盟プロ以外」として数える（案。分け方をログに書く）
* 検知の結果は、回の題名・URL と出演者の名前を issue #724 のコメントに表で書く（ログには数だけ）。既存の常設の検知（毎朝の運行など）に足すかは、この指示では決めない（「判断が必要なこと」に案を書く）

手順

1. CHAT-1208-SNB-04・05・06 のログの `## 報告` の状態を「完了」に、「判断が必要なこと」を「なし（回答: CHAT-1208-SNB-07）」に直す。#724 に着手中のコメントを書く。Mつく・帰り道・プロテストの検知を行い、結果を #724 のコメントに書く（読むだけ）
2. 最強戦の判定に ABEMA ブックの司会・実況・解説を足し、検査を `scripts/tests/` に足す。docs（sns-book.md）と決定を合わせる。d2a57faf73 とこの直しの差分を新しい文脈のサブエージェントにレビューさせる（docs/notes/self-review.md。往復は2回まで）
3. 作業ブランチで `update-sns-book.yml` の dry-run を手動実行し、件数を確かめる。マージの4条件がそろえばマージする

止まる条件

* マージの4条件（1つでも外れたらマージせずに止まり、外れた条件を報告に書く）:
   1. `python3 -m unittest discover -s scripts/tests` がすべて通る
   2. 2回目までのレビューで、直していない指摘が残らない（d2a57faf73 の差分を含む）
   3. dry-run の「-」にする件数（X・note・YouTube ごと）が、別に数えた件数と一致する（両方の数をログに書く）
   4. dry-run で書き換わるのが空欄→「-」だけで、対象は「現役の他団体プロ以外で、最強戦に対局者としても司会・実況・解説としても出ていない人」の X と、連盟プロ以外の note・YouTube だけ（連盟プロの行・入力済みのセルは0件）
* SNS ブックの更新のジョブから ABEMA ブックを読めない
* 前提の関数・決まりが実物と食い違う
* 未マージの work/ ブランチが、変えるファイルの同じ関数・節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
* 一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない
* 検知（手順1）で読めないページ・シートがあっても止まらない（読めなかったものを報告に書き、マージの判断には使わない）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。報告には次を数で書く（名前・アカウントはログに書かない）: 区分ごと（現役の他団体プロ・現役の他団体プロ以外で最強戦〈対局者〉あり・同じく司会・実況・解説だけあり・どちらもなし）の人数、空欄→「-」の数（X・note・YouTube ごと）、入力済みの X で対象に当たる人の数、マージの4条件のそれぞれの結果、検知の数（Mつく・帰り道・プロテストごとに、連盟プロ以外しか出ない回・出演者の無い回）と #724 のコメントの URL
* 決定を docs/decisions/ の分野のファイルに足す
* マージは冒頭の「マージ:」の行のとおり。マージ後の最初の本番の処理は翌朝 04:10 JST の更新で、この指示では待たない（「未確認の項目」に書く）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1208-SNB-07.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 0章ゲート: 「指示」欄の末尾は指示文の最後の行（「この行が指示文の最後の行です。」）と一致
- Chat-Ref: CHAT-1208-SNB-07 のコミットは無い（重複なし）。SNB は続きの7本目
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし
- 作業ブランチ: work/1208-snb はリモートにあり、ローカルと同じ 0ac179949d。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽だったので origin/cloudflare（7514ac74b3）を merge で取り込んだ（e442f2dfa6、衝突なし。取り込んだ差分はこの指示で触るファイルを変えていない）
- issue #724: open。他セッションの着手中なし。着手中のコメント: https://github.com/retroeater/mj/issues/724#issuecomment-7511836114 （ラベル「状況: 待ち」→「状況: 対応中」）
- 未マージの work/ ブランチ: `work/1115-rsc-autowrite` が `scripts/check_unused_names.py` の `NAME_RESOLVERS` に3行足している（`research_candidates.*`）。この指示で変える行（`update_sns_book.load_kinds`）とは別の行で、止まらずに記す。ほかに `scripts/update_sns_book.py`・`scripts/lib/sns_book.py`・`scripts/lib/abema_book.py`・`scripts/tests/test_sns_book.py`・`docs/notes/sns-book.md` を変えているブランチは無い

### 手順1

- SNB-04・05・06 のログの `## 報告` を、状態「完了」・判断が必要なこと「なし（回答: CHAT-1208-SNB-07）」に直した（コミット「docs: CHAT-1208-SNB-04・05・06 の報告を完了に直す」）
- 検知（読むだけ）: Mつく・帰り道・プロテストの各話で、在籍の連盟プロが1人も出ていない回を数えた
  - 読み方: 取り込んだ後の作業ブランチの生成済みの各話のページ（`mtsuku/`・`wayhome/`・`exam/` の `index.html` 以外。最後の生成のコミットは 7514ac74b3 の時点の版）から出演者を読んだ。Mつくはヒーローの作る人（`mj-video-hero-player`）と指名選手のカード（`mj-saikyo-name`）、帰り道はヒーローの見出しの選手（題の後ろの名前）、プロテストは出演者のカード。名前は生成のときに「別名」で現在名に直してある
  - 在籍の連盟プロは `pro/search.json`（在籍者の全員の索引、`lib/pro_search.load_members()`）の名前で見分けた。退会者・他団体・一般・登録の無い人は「連盟プロ以外」に数えた（指示の案のとおり）
  - スクリプトは scratchpad の一時のもの（リポジトリに入れていない。手順は上のとおりで再現できる）
  - シートにあってまだページに出ていない回は数えていない

| 番組 | 回の数 | 連盟プロ以外だけの回 | 出演者の無い回 |
|---|---|---|---|
| Mつく | 61 | 13 | 0 |
| 帰り道 | 46 | 1 | 0 |
| プロテスト | 13 | 0 | 2 |

- 回の題名・URL・出演者は #724 に書いた: https://github.com/retroeater/mj/issues/724#issuecomment-7511873533
- 読めなかったページ・シート: なし

### 手順2: 実装（ba6e79c1ab）

- 前提の確かめ: ABEMA ブックの司会・実況・解説は【2】最強戦の司会・実況・解説の列を【3】手動補正の空でないセルで上書きしたもの（`abema_book.table_cells()`）で、卓のページは `generate_saikyo_pages.load_videos()` で読み、`build_cast()` が `abema_book.cast_names()`（`known_cast_name()`）で人に分け、`NameBook.resolve()` で現在名に直す。指示の前提のとおり
- `update_sns_book.load_kinds()` に、`saikyo.load_videos()` の全卓の司会・実況・解説を `abema_book.cast_names()`・`saikyo.known_cast_name()`（卓のページと同じ）で人に分け、「別名」で直して数える処理を足した。区分「現役の他団体プロ以外・最強戦の司会・実況・解説だけ」（`KIND_SAIKYO_CAST`）を足し、X に「-」を入れない側に数える。表示する側に「-」がある人の一覧にも入れた
- ABEMA ブックが読めないとき（`AbemaBookError` を足した）は、ほかと同じく X に「-」を入れず警告を出して進める
- `check_unused_names.NAME_RESOLVERS` の `update_sns_book.load_kinds` の注記に ABEMA ブックを足した
- 検査: `OtherKindTest`（司会・実況・解説だけの区分、別名・飾り・「・」で分ける読み方、どの卓にもいない人）、`RunUpdateNoneTest`（司会・実況・解説だけの人の X に触れない）。`python3 -m unittest discover -s scripts/tests` 全件 OK
- docs: docs/notes/sns-book.md（【2】の「-」の意味、毎日の更新の区分の見分け方・読めない日・出力）

### 手順3: 作業ブランチの dry-run（run 48027178644、success、HEAD ba6e79c1ab）

- ABEMA ブックは SNS ブックの更新のジョブから読めた（動画URLのある卓 639・司会・実況・解説のある卓 625。警告なし）

| 区分 | 人数 | X 空欄 | X「-」 | X 入力済み | X 空欄→「-」 | note 空欄 | note「-」 | note 空欄→「-」 | YouTube 空欄 | YouTube「-」 | YouTube 空欄→「-」 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 連盟プロ | 1,098 | 234 | 6 | 858 | 0 | 893 | 0 | 0 | 1,016 | 0 | 0 |
| 現役の他団体プロ | 281 | 55 | 2 | 224 | 0 | 0 | 281 | 0 | 0 | 281 | 0 |
| 現役の他団体プロ以外・最強戦（対局者）あり | 137 | 90 | 0 | 47 | 0 | 0 | 137 | 0 | 0 | 137 | 0 |
| 同じく最強戦の司会・実況・解説だけ | 6 | 1 | 0 | 5 | 0 | 0 | 6 | 0 | 0 | 6 | 0 |
| 同じく最強戦なし | 371 | 368 | 2 | 1 | 368 | 0 | 371 | 0 | 0 | 371 | 0 |
| 一覧に無い | 6 | 5 | 0 | 1 | 0 | 1 | 5 | 0 | 1 | 5 | 0 |

- 割り切れない: 0人。連盟プロ以外 795人 = 281 + 137 + 6 + 371
- 「-」を入れる予定: 368件（X 368・note 0・YouTube 0）。表どうしの差: 空欄から値 368・入力済みの変化 0
- 入力済みの X で「-」の対象に当たる人: 1人（SNB-06 の6人のうち、SNB-05 の後に X が入った人。5人は司会・実況・解説だけの区分に移った）。名前と ID は SNB-06 の #724 のコメントにある
- X が「-」で区分が表示する側の人: 2（現役の他団体プロで、人が入れた「-」。SNB-06 と同じ）
- 「最強戦」の直せない名前 26・名前の辞書の警告 3（SNB-06 と同じ。どれも「表示」が Y でない行にだけ出る名前）
- 写さない（表示しない欄）: 4件（X 1・note 2・YouTube 1）

## 報告

- 状態: 対応中
- ブランチ: work/1208-snb
- ログ: https://github.com/retroeater/mj/blob/work/1208-snb/docs/logs/CHAT-1208-SNB-07.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1208-snb
- 確認用URL: なし
- マージ: 未
- issue: #724
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 08f7399b）: https://github.com/retroeater/mj-logs/tree/main/guide/08f7399b

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/08f7399b/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/08f7399b/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/08f7399b/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/08f7399b/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/08f7399b/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/08f7399b/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/fee69778.md
