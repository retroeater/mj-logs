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

## 経過

### 着手前の確認

- 同じ Chat-Ref のコミット・識別子の重複・指示文の切れ・#564 の state（open）は問題なし
- 着手時に表の同じ行を変えていた未マージのブランチ: `work/1103-ryo5`（`fetch-x-posts.yml` の行）・`work/1223-slm`（`research-candidates.yml` の行）。止まる条件のとおり2行を外して進めた。作業中に `work/1223-slm` が cloudflare に入ったので、`research-candidates.yml` の行は短くした

### したこと

- 表を4列（ワークフロー・いつ動くか・何をするか・説明）にした
- 外した中身の行き先
  - 説明が既にある文書: saikyo-page-design.md・abema-book.md・live-channel-write.md・yotei-sheet.md・sns-book.md・books-calendar.md・redirects.md・video-wayhome.md・video-study.md・ask-worker.md・security.md・sheets-reader.md・research-candidates.md・branch-operations.md・cloudflare.md・scheduler-worker.md と、github-actions.md の「regenerate-page.yml」「run-daily.yml」「run-weekly.yml・run-monthly.yml」の節
  - 説明が無かったもの（check-assets・check-meibo・cleanup-branches・convert-x-posts・fetch-cyber-forecast・fetch-gsc・fetch-youtube・import-houou-ampai・mark-issue-events）と起動の時刻の経緯: github-actions.md の新しい節「ワークフローごとの詳しい仕様」
- はじめは新しい文書 `docs/notes/workflow-details.md` にしたが、`test_handover_notes_table.py` が docs/handover.md の表への追記を求めて落ちた。handover.md はこの指示で変えないので、同じ文書の節に移した
- 参照の直し: cloudflare.md（確かめた run の番号を本文へ）・branch-operations.md・books-calendar.md・github-actions.md の「共通の部品」。見出し「ワークフローの一覧」は残したので、CLAUDE.md・handover.md・`.claude/rules/workflows.md`・static-generation.md からの参照は切れていない
- 1行200字の上限を `test_workflows_table.py` に足した。直す前の表では 34行のうち31行が落ちる（除いた2行と regenerate-sitemap を除く全部）。今の除外は `fetch-x-posts.yml` だけ

### 実物に合わせて直した記述

- import-houou-ampai: 入力 `source`（ampai / csv）が抜けていた
- update-live-channel: 作り直す対象に `top_page` が抜けていた。`sync-yotei.yml` を「最後に」呼ぶとあったが、再生成と並行
- convert-x-posts: 確かめる投稿の節「駅が駅の一覧に無い投稿」と、`all` も issue の本文を返すことが抜けていた
- regenerate-sitemap: 手動実行が抜けていた
- sns-book.md: 毎日の更新の起動が「Worker から 04:10」のままだった（2026-10-16 から run-daily）

### 取り込みの衝突

origin/cloudflare の取り込みで、github-actions.md の表が衝突した。相手が足したのは `research-candidates.yml` の行の「`ignore_hit_rate`（既定偽: 20件以上調べて当たりが 5% 未満なら止まる。真なら止めない）・」だけ。research-candidates.md に同じ説明（続けるときは入力 `ignore_hit_rate`）が入っていたので、表には足さずに行を短くした。

### 検証

- テスト: Python 4,104件・JS 439件が通った（取り込みの後）
- 表の大きさ（python の len）は `## 報告` の「表の前と後」
- 検査（check-assets.yml）: https://github.com/retroeater/mj/actions/runs/51213694576 success（fbae261d67）

### レビュー（作業の文脈を持たないサブエージェント。34行を行ごとに突き合わせた）

往復2回と追加の1回。**抜けは最後に0件。**

| 指摘 | 扱い |
|---|---|
| 1回目・抜け: sync-yotei の「#564 の段③-3」 | 直した（3b22951430） |
| 1回目・抜け: fetch-redirect-counts の対象の AI の一覧 | 直した（同） |
| 1回目・誤り: regenerate-sitemap の手動実行、`scheduled` が付く範囲、sync-yotei を呼ぶ順 | 直した（同） |
| 1回目・提案5件 | 4件を直した。表の行から節の中の見出しを直に指す案は、節の見出しがワークフロー名なので見送り |
| 2回目・誤り: 短くしていない行の注記の列の名前 | 直した（fbae261d67） |
| 追加の1回: research-candidates の行（取り込みの後に短くした分） | 抜け0件・指摘なし |

### マージ

- `git push origin work/1223-wkp-table:cloudflare`: ff09dafec9..046820991f

## 報告

- 状態: 完了
- ブランチ: work/1223-wkp-table
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1223-WKP-86.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1223-wkp-table
- 確認用URL: なし（文書とテストだけ）
- マージ: 済（046820991f）
- issue: #564（開いたまま）
- 判断が必要なこと: なし
- 未確認の項目: `fetch-x-posts.yml` の1行は長いまま。未マージの work/1103-ryo5 が同じ行を変えているため（止まる条件のとおり）。そのブランチが入るか取り下げになったら短くし、`test_workflows_table.py` の `LONG_ROWS` から外す
- エラー: なし

表の前と後（字数は表の34行の合計。ヘッダは含まない）:

| | 直す前 | 直した後 |
|---|---|---|
| 表の全体 | 26,381字 | 5,102字 |
| いちばん長い行 | 2,177字（fetch-cyber-forecast） | 161字（update-live-channel）。短くしていない fetch-x-posts は 1,068字 |
| github-actions.md の大きさ | 151,997 バイト | 134,355 バイト |

外した中身の抜けは、34行の突き合わせで0件。直した後の見本:

| ワークフロー | いつ動くか | 何をするか | 説明 |
|---|---|---|---|
| `sync-yotei.yml` | 毎朝 `update-live-channel.yml` から、手動 | 連盟の予定表を取り込み、放送対局の公開カレンダーへ同期する | `yotei-sheet.md` |
| `check-assets.yml` | 手動だけ（マージの前に作業ブランチで1回） | 公開対象の漏れ・ガイド文書の大きさ・配信の上限を調べ、全テストを回す | 下の「ワークフローごとの詳しい仕様」 |
| `run-daily.yml` | 毎日 04:00 JST に Worker `mj-scheduler` から、手動 | 毎朝の本をまとめて呼ぶ | 下の「run-daily.yml」 |

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 04682099）: https://github.com/retroeater/mj-logs/tree/main/guide/04682099

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/04682099/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/04682099/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/04682099/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/04682099/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/d05af98a.md
