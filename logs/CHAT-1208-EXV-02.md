# CHAT-1208-EXV-02

- 着手日時: 2026-12-08
- 対象issue: なし
- ブランチ: work/1208-exv
- 着手時HEAD: 8835cac052

## 指示

【Claude作成】Claude Code 向け指示：llms.txt のプロテストの行から本数を外し、CHAT-1208-EXV-01 の判断待ちへの回答を記録する
Chat-Ref: CHAT-1208-EXV-02
マージ: 承認済み（チャットで。2026-12-08 16:50、平野さん。条件つき: サイトのファイルの差分が llms.txt のプロテストの1行だけであること。外れたらマージせずに止まる）
作業ブランチ: クラウドセッションで実行する。work/1208-exv を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1208-exv の作成と push、cloudflare へのマージを許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1208-EXV-01 の「判断が必要なこと」2件に平野さんが答えた。llms.txt のプロテストの行を、動画を足しても古くならない形に直し、2件の回答を記録する。

### 決定（2026-12-08、平野さん）
- シート「プロテスト」の -PoeE0Bm2sE の出演者の並びを「部谷幸則、本田朋広」に変えたのは意図したもの。このままでよい（16:47）
- llms.txt のプロテストの行は、本数を書かない形（例「動画の一覧」）に直す（16:49）
- サイトのファイルの差分が llms.txt のその1行だけなら、確認なしで cloudflare へマージしてよい（16:50）

### 前提（チャット側。平野さんの決定ではない）
- llms.txt は手書き（CLAUDE.md の「`llms.txt`…は手書き」）。今のプロテストの行に「動画12本の一覧」とある（CHAT-1208-EXV-01 の報告から。要確認）
- 直した後の文面はチャット側の案（「…動画の一覧」）。ほかの番組の行の書き方にそろえてよい
- ほかの番組の行に本数が書かれていても、この指示では直さない（数えて報告だけする）

## 手順
1. llms.txt のプロテストの行を読み、本数（「12本」）を外した形に直す。ほかの行で動画・ページの本数を書いている行があれば、行と本数を表でログに書く（直さない）
2. CHAT-1208-EXV-01 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1208-EXV-02` を足す。上の「決定」を docs/decisions/exam.md に足す
3. 差分を確かめて、CLAUDE.md「ブランチ運用」のとおり cloudflare へマージする

## 止まる条件
- llms.txt にプロテストの行が無い、または「12本」の書き方が報告と違う（今の行を引用して止まる）
- サイトのファイル（docs/ の外）の差分が llms.txt のプロテストの1行以外にもある（マージせずに止まる）
- origin/cloudflare の取り込みで衝突した: `docs/decisions/*.md`・`docs/logs/` の末尾の追記どうしは docs/notes/branch-operations.md のとおり解く。両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる
- （未マージの work/ ブランチとの重なり）未マージの work/ ブランチが llms.txt の同じ行を変えている（確かめは `git branch -r --no-merged origin/cloudflare`。同じファイルの別の行なら止まらず、ログに書く）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1208-EXV-02.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: CHAT-1208-EXV-02 のコミットなし。`EXV` は EXV-01 の続きなので重複に当たらない。issue 指定なし。実装を含まない（llms.txt の1行・ログ・決定）。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）の欠けなし。手順0: ログの「指示」欄の末尾は指示文の最後の行と一致
- 作業ブランチ: origin/work/1208-exv は origin/cloudflare の祖先（EXV-01 でマージ済み）、ローカルの work/1208-exv も祖先 → `git checkout`（既に上にいた）のうえ `git merge --ff-only origin/cloudflare`（a544d4eefb..8835cac052）
- 前提の確かめ: llms.txt の59行目は「…受験したプロへのインタビューの動画12本の一覧。各話の個別ページを持つ。」で、報告のとおり（止まる条件に当たらない）
- 未マージの work/ ブランチとの重なり: `git branch -r --no-merged origin/cloudflare` の各 work/ ブランチのうち llms.txt を変えているのは origin/work/1205-top だけで、変えているのは3行目と12行目（`git diff -U0` の `@@ -3 +3 @@`・`@@ -12 +12 @@`）。59行目とは別の行なので止まらない
- 手順1: 59行目を「…受験したプロへのインタビューの動画の一覧。各話の個別ページを持つ。」に直した（帰り道の行「…密着インタビュー動画の一覧。」と同じく本数なし）。コミット 477d1db241
  - ほかの行で本数を書いているもの（直していない）:

    | 行 | 項目 | 本数 |
    |---|---|---|
    | 3 | サイトの説明 | 連盟所属プロ約1,100名 |
    | 16 | 連盟プロ | 麻雀プロ約1,100名 |
    | 57 | 放送対局 | 動画約3,700本（約960対局） |
    | 60 | Mつく | 動画61本 |
    | 64 | ログ | 飲食店1,740店（2,436件） |

- 手順2: CHAT-1208-EXV-01 の `## 報告` の状態を「判断待ち / 続き: CHAT-1208-EXV-02」にした。決定を docs/decisions/exam.md に足した
- テスト: `python3 -m unittest discover -s scripts/tests` → Ran 2836 tests、OK
- check-assets（`check`）: 69ee22bde6 で completed・success
- マージ: 再 fetch して `git merge-base --is-ancestor origin/cloudflare HEAD` が真、docs/ の外の差分は llms.txt の1ハンク（59行目）だけを確かめ、`git push origin work/1208-exv:cloudflare` → `8835cac052..69ee22bde6`
- 差分の自己レビュー（docs/notes/self-review.md）: llms.txt は手書きの文書で、対象（コード・生成物・ワークフロー・配信設定）に当たらないため行っていない

## 報告

- 状態: 完了
- ブランチ: work/1208-exv
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1208-EXV-02.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1208-exv
- 確認用URL: なし（llms.txt の1行の文言だけ）
- マージ: 済（69ee22bde6）
- issue: なし
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj b8d1f3c8）: https://github.com/retroeater/mj-logs/tree/main/guide/b8d1f3c8

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/b8d1f3c8/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/b8d1f3c8/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/b8d1f3c8/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/b8d1f3c8/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/b8d1f3c8/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/b8d1f3c8/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/fee69778.md
