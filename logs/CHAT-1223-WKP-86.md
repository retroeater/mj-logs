# CHAT-1223-WKP-86

- 着手日時: 2026-12-23
- 対象issue: #564
- ブランチ: work/1223-wkp-table
- 着手時HEAD: d05af98a63

## 指示

【Claude作成】Claude Code 向け指示：docs/notes/github-actions.md「ワークフローの一覧」の表を、1行で読める長さに短くする（#564）
Chat-Ref: CHAT-1223-WKP-86
マージ: 条件つき承認
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-wkp-table を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-wkp-table の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1223-wkp-table を使う（origin/cloudflare から新しく作る）。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
「ワークフローの一覧」の表は、1つの行が長いもので約4,000字あり、一覧として読めない。どのワークフローが・いつ動き・何をするかを表で一目で分かるようにし、細かい仕様は1か所の詳しい説明へ移す。
決定（平野さん）

* docs/notes/github-actions.md の一覧表を短くする（2026-12-22 の回答。docs/decisions/automation.md「2026-12-23（CHAT-1223-WKP-81、#564）」の採用の12）

前提（チャット側。平野さんの決定ではない）

* 2026-12-23 08:45 ごろの cloudflare で、表の行の長さ（1行の全体の字数）は `fetch-cyber-forecast.yml` 4,271、`convert-x-posts.yml` 3,892、`regenerate-saikyo.yml` 2,455 が長い順の上位。1,000字を超える行が半分ほどある
* チャット側の案:
   * 表の1行は「いつ動くか（契機）」「何をするか」「詳しい説明の場所」だけにし、1行 200字以内を目安にする（列を増やすかは Code が決める）
   * 表から外した中身は消さない。移す先は、そのワークフローの説明が既にある文書（`docs/notes/` の各文書、github-actions.md の「regenerate-page.yml」「run-daily.yml」などの節）を先に選び、無いものだけ新しい置き場にまとめる。同じことが移す先に既に書いてあれば、足さずにそこを指す
   * 新しい文書を作るときは、mj-logs に写す対象（`scripts/sync_guides.py` の `ALLOWED_PATHS`）には足さない
* `scripts/tests/test_workflows_table.py`・`scripts/tests/test_weekly_jobs.py` がこの表を読む

手順

1. 表の各行を、文ごとに「表に残す・既にほかに書いてある・移す」に分け、移す先を決める。実物（`.github/workflows/`）と食い違う記述が見つかったら、実物に合わせて直し、直した所をログに書く。
2. 表を短くし、外した中身を移す。表の行や節の見出しを指しているほかの文書・注釈・テストの参照を洗い、行き先が変わるものを直す。
3. 表が再び長くならないように、行の長さの上限を既存のテスト（`test_workflows_table.py`）に1つ足す。上限を超える行があると落ちることを確かめる。

止まる条件

* 決まりの意味を変えないと短くできない記述がある（その行だけ今のままにして進め、報告に書く。ほかの行は続ける）
* 未マージの work/ ブランチが同じ行を変えている（その行だけ外して進め、外した行と理由を報告に書く。全部が重なるときだけ止まる）
* 変えるファイルが `docs/`・`scripts/tests/` と、参照の行き先だけを直す注釈・`.claude/rules/` の外に出る。CLAUDE.md・docs/handover.md・docs/notes/chat-side-operations.md・docs/instruction-template.md は変えない（参照が切れる場合は、見出しの名前を残して切れないようにする）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。相手が表の行に足した内容は、移した先に入れる。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* 新しい文脈のサブエージェントに、直す前の表の中身が「表・移した先・元からある記述」のどれかに残っているかを行ごとに確かめさせる（往復の上限は docs/notes/self-review.md のとおり）。抜けが0件になっている
* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。直す前と後の、表の全体の字数・いちばん長い行の字数・github-actions.md の大きさと、直した後の表の見本3行を書く
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-WKP-86.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj bbbc2f23）: https://github.com/retroeater/mj-logs/tree/main/guide/bbbc2f23

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbbc2f23/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbbc2f23/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbbc2f23/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbbc2f23/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/d05af98a.md
