# CHAT-1214-ITJ-02

- 着手日時: 2026-12-14
- 対象issue: #415
- ブランチ: work/1214-itj-scan
- 着手時HEAD: 9079356bbd

## 指示

【Claude作成】Claude Code 向け指示：全ブックから字体違いの表記ゆれ（同じ名前の別表記）を洗い出す入力を check-sheets-reader に足し、手動実行で一覧を取ってマージする（#415） Chat-Ref: CHAT-1214-ITJ-02 マージ: 承認済み（チャットで）。ただし「止まる条件」のマージの条件を1つでも満たさなければマージせずに止まる（平野さんがこの条件でのマージを単独の問いで認めた。docs/notes/chat-side-operations.md「平野さんの判断とマージの許可」の #372 の例外） 貼る時機: いつでも（CHAT-1214-ITJ-01 は完了しマージ済み） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1214-itj-scan を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1214-itj-scan の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1214-itj-scan を使う（同じチャットの次の指示〈Worker〉と並行しうるため分ける）。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1214-ITJ-01 で入れた字体の表（`assets/search_match.js` の `VARIANTS`）でそろえると同じになる、シート上の別表記（例: 「髙橋健次」と「高橋健次」）を、全ブック・全タブから行番号つきで洗い出す。平野さんがその一覧でシートを直し、直した後にもう一度走らせて0件を確かめられるよう、仕組みを `check-sheets-reader.yml` に残す。
決定（2026-12-14、平野さん）

* 「髙橋健次」（鳳凰戦の成績）と「高橋健次」（第9期新人王戦）は同じ人。シート上の出現の多い方の表記に寄せる（直すのは平野さんのシートの手作業。この指示では直さない）
* 全ブックを走査して、表の字すべてについて表記ゆれの組を洗い出す（高橋健次だけに限らない）
* 走査の仕組みは `check-sheets-reader.yml` の入力として残し、cloudflare にマージする（下の条件つき）

前提（チャット側。平野さんの決定ではない）

* チャット側の判断: 出すのは「字体の表でそろえると同じになるが、元の表記が違うセルの組」だけ。表の字を含むだけのセルは、タブごとの件数だけを出す（値は出さない）。名前でない文（備考・質問文など）を公開のログに出さないため
* チャット側の判断: 走査から外すブック: `ryoei.pro_AIボット`（質問文が入っている）・`R_検証_sheets-reader`・`20210430_「孤立牌」と「1メンツ+1」の比較`。ほかの `BOOKS` は対象（`scripts/check_sheets_reader.py` の `BOOKS`、36行）
* チャット側の判断: 値は、空白を含まない20文字以下のときだけ出す。それより長いセルが組に入ったら、場所（ブック・タブ・セル）だけを出して値を伏せる
* 今の作り（チャット側が cloudflare 9079356 で読んだ。着手時に確かめ直し、食い違えば止まる）: `check-sheets-reader.yml` は `workflow_dispatch` だけ（入力 `headers`）。`check_book()`（179行）が各タブの全セルを values.get で読み、行数・列数だけを出している。今の出力は値を出さない（`--headers` のときの見出しと「表示」の値だけ）
* 表の読み方: `scripts/lib/results.py` の `load_variants()` が `search_match.js` の `VARIANTS` を読む（ITJ-01）。そろえ方は `results.py` の `normalize()` と同じものを使う（印〈狭い／旧字体・簡体字〉は分けずに、表全体でそろえる）
* 組はブック・タブをまたいで作る（「鳳凰」タブと、タイトルの結果のタブの組のように）。同じ表記どうしは組にしない
* 生成物から見た高橋健次の出現（チャット側が mj で見た。シートの全部ではない）: 「髙橋健次」は `workers/ask/data.json`（鳳凰戦 17期後期 C2）、「高橋健次」は `title/search.json`・`workers/ask/data-profile.json`（第9期新人王戦）。生成に使われないタブ・「表示」が N の行は見えていない
* 説明の文書: `docs/notes/github-actions.md`「ワークフローの一覧」の check-sheets-reader.yml の行と、`docs/notes/sheets-reader.md` の起動の項（111〜113行）。入力を足すので両方を直す。呼ぶ側は手動だけのはず（`git grep check-sheets-reader` で確かめる）

手順

1. #415 にこの指示の着手中のコメントを残す（本文・状態・ラベルは変えない）。`.claude/rules/workflows.md` を読み、`git grep check-sheets-reader` で呼ぶ側を洗う。「前提」の今の作りを確かめる。
2. `check-sheets-reader.yml` に入力（名前は既存に合わせて決めてよい。既定は偽）を足し、真のときだけ `scripts/check_sheets_reader.py` が表記ゆれの組を出すようにする（組ごとに、そろえた後の表記・元の表記ごとの出現数・各出現のブック・タブ・セル〈A1 の形。行番号はシートの行番号と一致させる〉）。テストを足す（作り物の値で、組が出る・同じ表記どうしは組にならない・長いセルは伏せる・外すブックは読まない・入力が偽なら出力が今と同じ）。足したテストは、変更前のコードでは落ちることを確かめる。docs の2か所を直す。
3. 作業ブランチで手動実行を2回（入力なし・入力あり）行い、結果をログの `## 経過` に表で全部書く（組の一覧は略さない）。「高橋健次」の組は、表記ごとの出現数と全セルを別に書く。CLAUDE.md の自己レビューの後、下の条件を満たせばマージする。#415 に組の数とログへのリンクをコメントする。

止まる条件

* 「前提」の今の作り（入力・`check_book()` の読み方・`load_variants()`）が実物と違う
* `check-sheets-reader.yml` が手動のほかの経路（schedule・push・`workflow_call`）で呼ばれている
* 未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare` で確かめる）が、`check_sheets_reader.py`・`check-sheets-reader.yml` の同じ関数・同じ行を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く、#277）
* スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる
* セッションからの手動実行が 403 で拒まれた: 平野さんに https://github.com/retroeater/mj/actions/workflows/check-sheets-reader.yml の「Run workflow」（ブランチは work/1214-itj-scan、入力は手順3の2通り）を頼む文を報告に書いて止まる
* 一時的な接続の失敗は、失敗したジョブだけを1回再実行して成功なら止まらない
* マージの条件（1つでも外れたらマージせずに止まる）:
   * テストがすべて通る
   * 入力なしの手動実行の出力が、変更前の出力と同じ形（タブごとの行数が2回の実行で食い違ったら、件数を書いて止まる）
   * 入力ありの出力に、題・タブ名・セルの位置・組に入った名前（20文字以下）・件数のほかの値が出ていない。外すブックが読まれていない
   * 差分の範囲が `check-sheets-reader.yml`・`scripts/check_sheets_reader.py`・`scripts/tests/`・`docs/notes/github-actions.md`・`docs/notes/sheets-reader.md`・`docs/decisions/`・`docs/logs/` に収まる
* シートの値を直す必要が出た（直さない。シートは読むだけ）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）
* マージ後の check-run の失敗は、今回の変更によるものなら止まる。無関係なら原因を報告に書いて残りを進めてよい

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（決定は docs/decisions の分野のファイルへ）
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1214-ITJ-02.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 手順0・着手前の確認（2026-12-14）

- 「指示」欄の末尾は指示文の最後の行（「不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。」）と一致した
- 同じ Chat-Ref のコミットは無く、`ITJ` は CHAT-1214-ITJ-01 と同じチャット（続きの番号）。0章ゲートは指示文の手順0のとおり。#415 は open
- 冒頭の雛形の行（Chat-Ref・マージ・貼る時機・共通手順）はすべてある
- 「マージ: 承認済み（チャットで）」の条件は「止まる条件」のマージの条件（テスト・入力なしの出力の形・入力ありの出力の値・外すブック・差分の範囲）
- 作業ブランチ work/1214-itj-scan を origin/cloudflare（9079356bbd）から作った。#415 に着手中のコメントを残した

### 手順1・前提と呼ぶ側の確かめ

- `.claude/rules/workflows.md` を読んだ（マージ前に作業ブランチで手動実行する。表の行は `scripts/tests/test_workflows_table.py` が確かめる）
- 前提の今の作り: 指示文のとおりだった
  - `check-sheets-reader.yml` は `workflow_dispatch` だけで、入力は `headers`（boolean、既定 false）だけ
  - `check_book()` は179行。spreadsheets.get でタブの一覧を取り、タブごとに values.get（範囲はタブ名だけ）で全セルを読み、行数・列数だけを返す（`headers` のときだけ見出しと「表示」の件数）
  - `scripts/lib/results.py` の `load_variants()`（58行）が `assets/search_match.js` の `VARIANTS` を読み、`normalize()` は NFKC・空白なし・小文字・カタカナをひらがな・`FOLD`（表全体、33字）でそろえる
- `git grep check-sheets-reader` の呼ぶ側: ワークフロー自身・docs・`scripts/tests/test_check_sheets_reader.py` だけ。schedule・push・`workflow_call` は無い（手動だけ）
- 未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare`）で、対象のファイル（`check_sheets_reader.py`・`check-sheets-reader.yml`・`test_check_sheets_reader.py`・`github-actions.md`・`sheets-reader.md`）を変えているのは `origin/work/1103-ryo5` の `docs/notes/github-actions.md` だけ。変えているのは表の `fetch-x-posts.yml` の行で、`check-sheets-reader.yml` の行（44行）とは別の行（同じファイルの別の箇所なので止まらない、#277）
- 差分の範囲の制約により、`scripts/lib/results.py` は変えない（そろえ方は `results.normalize()`・`results.FOLD` をそのまま使う）

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 9079356b）: https://github.com/retroeater/mj-logs/tree/main/guide/9079356b

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/9079356b/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/9079356b/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/9079356b/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/9079356b/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/9079356b/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/9079356b/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/a06857d1.md
