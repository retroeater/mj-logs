# CHAT-1208-SNB-05

- 着手日時: 2026-12-08
- 対象issue: #724
- ブランチ: work/1208-snb
- 着手時HEAD: 8d24318ead

## 指示

【Claude作成】Claude Code 向け指示：連盟プロ以外の note・YouTube と一般の人の X を「-」にそろえ、毎朝の更新で空欄に「-」を入れる（例外の一覧を #724 に書く・「保留」の扱いを記録する） Chat-Ref: CHAT-1208-SNB-05 マージ: 承認済み（チャットで。条件つき: 下の「止まる条件」のマージの4条件をすべて満たすときだけ。1つでも外れたらマージせずに止まる） 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1208-snb の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1208-snb を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」） 未マージの作業ブランチを続けるときの衝突: 両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突は除く）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
#724 の続き。SNS ブックで、連盟プロ以外は X だけを扱い、一般（プロ団体に属さない人）は X も原則「-」とする決まりにそろえる。毎朝の SNS ブックの更新で空欄に「-」を入れる形にし、今の値も一度だけ「-」にそろえる。例外（一般で今 X が入っている人）の一覧は、非公開の issue #724 に書く。あわせて CHAT-1208-SNB-04 の判断待ちを閉じる。
決定（2026-12-08、平野さん）

* 連盟プロ以外の note・YouTube は扱わない。【2】では「-」にする。今入っている値も含めてすべて「-」にそろえる
* 連盟プロ以外のうち一般（プロ団体に属さない人）は、X も原則「-」にする。例外的に X を設定する人もいる（入力済みの X は例外として残す）
* これから加わる人も、毎朝の SNS ブックの更新で、連盟プロ以外の note・YouTube の空欄と、一般の人の X の空欄に「-」を入れる。例外にしたい一般の人は、平野さんが「-」を X の ID に書き換える（入力済みは上書きしない）
* 例外（一般で今 X が入っている人）の一覧を、X のリンク付きで出す
* R_候補 の「候補」タブの状態「保留」は、「真偽は未判定。掲載したいときに改めて判定する」の意味。「却下」（間違っている）とは違う。「保留」の行は【2】に写さず、調べ直し（入力 `recheck`）の対象にもしない
* マージは条件つきで承認する（下の4条件をすべて満たすとき）
* CHAT-1208-SNB-04 の判断待ち（続きの指示が4本）は、続ける指示は要らない、として閉じる

前提（チャット側。平野さんの決定ではない）

* 「一般」の判定: 「連盟プロ以外」の所属団体・所属補足の列で決まるはず（`scripts/tests/test_unused_names.py` の例では所属団体「-」・所属補足「一般」の形。要確認）。判定の仕方を実データで確かめてログに書き、どちらとも割り切れない行（所属団体も補足も空など）は「-」にせず、数と、割り切れない形ごとの数を報告する
* 【2】の「-」の意味は「アカウントなし（確認済み）」（docs/notes/sns-book.md「タブ」、`sns_book.NONE_MARK`）。この指示で「アカウントなし、または扱わない（連盟プロ以外の note・YouTube と、一般の人の X）」に広げ、docs/notes/sns-book.md と docs/decisions を直す
* 【2】の書き込みの確かめ（`run_update()` の `check_inputs_kept()` と、SNB-04 で足した写しの許し方）に、「-」を入れる（空欄→「-」）だけを許す形を足す。今回だけ入力済みの note・YouTube を「-」にする書き換えは、毎朝の処理と分け、一度きりの手段（入力 mode を足すか、一度きりのスクリプト）で行う（どちらにするかは Code が決める。一度きりの手段は使った後に外す）
* 毎朝の写し（SNB-04）と「-」の入れ方の順: 写しを先にすると、一般の人の X の「採用」が空欄に写った後は入力済みになり「-」で上書きされない。「-」を先にすると写せなくなる。写しを先にする形を案とする（要確認。どちらの順でも、平野さんが「採用」にした X は残る形にする）。連盟プロ以外の note・YouTube の「採用」は写さない
* 「保留」の扱いは、SNB-04 の写し（「採用」だけを写す）と `research_candidates.py` の `recheck`（「却下」か「見つからない」の組だけを調べ直す、docs/notes/research-candidates.md「候補タブ」）で、すでにそうなっているはず（要確認）。コードがそうなっていれば docs の記録だけ、なっていなければ直す
* 例外の一覧は、公開の mj-logs に写るログには書かない（名前と X の組。ログには数だけ）。issue #724 のコメントに、名前・X の ID・X のプロフィールのリンク（`https://x.com/<ID>`）の表で書く
* 連盟プロ以外で今 note・YouTube に入っている値は、SNB-03 の時点で採用した試しの分（note 2・YouTube 1）が含まれるはず。消す前の値は、ログに書かず数だけ出す（R_候補 の行に元の値が残る）

手順

1. CHAT-1208-SNB-04 のログの `## 報告` の状態を「完了」に、「判断が必要なこと」を「なし（回答: 続ける指示は要らない、CHAT-1208-SNB-05）」に直す。同じ目的の未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare`）が `scripts/update_sns_book.py`・`scripts/lib/sns_book.py`・`update-sns-book.yml`・`scripts/research_candidates.py` を変えていないかを確かめる。#724 に着手中のコメントを書く。「一般」の判定を実データで確かめ、例外の一覧を #724 のコメントに書く
2. 毎朝の「-」の入れ方、今回だけの書き換え、「保留」の扱いを実装し、検査を `scripts/tests/` に足す（連盟プロの行に触れない・入力済みの X を上書きしない・一般でない連盟プロ以外の X に触れない・「保留」を写さず調べ直さない）。docs（sns-book.md・research-candidates.md）と決定を合わせ、新しい文脈のサブエージェントに差分をレビューさせる（docs/notes/self-review.md。往復は2回まで）
3. 作業ブランチで `update-sns-book.yml` の dry-run（毎朝の処理と、今回だけの書き換えの両方）を手動実行し、件数を確かめる。マージの4条件がそろえばマージし、続けて今回だけの書き換えを本番で1回行い、読み直して件数を確かめる

止まる条件

* マージの4条件（1つでも外れたらマージせずに止まり、外れた条件を報告に書く）:
   1. `python3 -m unittest discover -s scripts/tests` がすべて通る
   2. 2回目までのレビューで、直していない指摘が残らない
   3. dry-run の「-」にする件数（毎朝の処理の空欄→「-」と、今回だけの入力済み→「-」を分けて）が、別に数えた件数と一致する（両方の数をログに書く）
   4. dry-run で書き換わるのが、連盟プロ以外の note・YouTube と、一般の人の空欄の X だけ（連盟プロの行・入力済みの X・一般でない連盟プロ以外の X は0件）
* 「一般」の判定が実データで割り切れない行が、連盟プロ以外の行数の5%を超える（判定の案と数を報告して止まる）
* 前提の関数・決まりが実物と食い違う
* 未マージの work/ ブランチが、変えるファイルの同じ関数・節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
* 一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない
* 本番の今回だけの書き換えの後に読み直した件数が dry-run と合わない（そこで止め、差を報告する。直しは次の指示で）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。報告には次を数で書く（名前・アカウントはログに書かない）: 「一般」の判定の仕方と、連盟プロ以外の行の区分（一般・一般でない・割り切れない）ごとの数、例外（一般で X が入っている人）の数と #724 のコメントの URL、空欄→「-」の数（SNS ごと）、入力済み→「-」の数（SNS ごと）、マージの4条件のそれぞれの結果、本番の書き換えの後の読み直しの数
* 決定を docs/decisions/ の分野のファイルに足す
* マージは冒頭の「マージ:」の行のとおり。マージ後の最初の毎朝の処理は翌朝 04:10 JST で、この指示では待たない（「未確認の項目」に書く）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1208-SNB-05.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 対応中
- ブランチ: work/1208-snb
- ログ: https://github.com/retroeater/mj/blob/work/1208-snb/docs/logs/CHAT-1208-SNB-05.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1208-snb
- 確認用URL: なし
- マージ: 未
- issue: #724
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 8d24318e）: https://github.com/retroeater/mj-logs/tree/main/guide/8d24318e

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/8d24318e/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/8d24318e/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/8d24318e/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/8d24318e/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/8d24318e/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/8d24318e/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/fee69778.md
