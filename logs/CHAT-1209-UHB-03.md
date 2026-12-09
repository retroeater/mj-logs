# CHAT-1209-UHB-03

- 着手日時: 2026-12-09
- 対象issue: なし
- ブランチ: work/1209-uhb
- 着手時HEAD: 9133c11b64

## 指示

【Claude作成】Claude Code 向け指示：ガイド文書の「`gh` の代わりに GitHub MCP」の記述を、クラウドセッションの実測に合わせて直す（docs のみ）
Chat-Ref: CHAT-1209-UHB-03
マージ: 承認済み（チャットで）
作業ブランチ: クラウドセッションで実行する。work/1209-uhb を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）
貼る時機: CHAT-1209-UHB-02 の完了または判断待ちの後（UHB-01・02 を実行したセッションとは別の、新しいクラウドセッションに貼る）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1209-uhb を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1209-uhb の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。あわせて、CHAT-1209-UHB-02 のログ（docs/logs/CHAT-1209-UHB-02.md）の `## 報告` があることを確かめ、無ければ何もせず止まる。

## 目的
ガイド文書は「クラウドセッションには `gh` が無く、GitHub MCP の道具で操作する」と書いているが、CHAT-1209-UHB-01・02 の実測は逆だった（`gh` は入っており REST は動く、GraphQL は 403、GitHub MCP の道具は無い）。記述を今の環境に合わせて直す。あわせて、`/code-review` を試し直す決定を docs/notes/self-review.md に1行足す。変えるのは文書だけ。CHAT-1209-UHB-02 の判断待ちへの回答の続き。

### 決定（2026-12-09、平野さん）
- A1（「`gh` の代わりに GitHub MCP」の記述）を直す
- この指示のマージは条件つきで承認する。条件は「止まる条件」の最初の3つ（別のセッションの実測が UHB-01 と同じ／直すのは UHB-02 の表の箇所とその節の置き換えだけ／書き込みの手段は実際に通った記録のあるものだけを書く）。1つでも外れたらマージせずに止まる
- B7（`/code-review` の試し直し）は、次にコードを変える指示で1回試す（2026-12-09 の案A の決定の一部。docs/decisions/ に記録済みのはず〈要確認〉）

### 前提（チャット側。平野さんの決定ではない）
- 直す箇所の一覧は、CHAT-1209-UHB-02 のログの `## 経過`「3.」の「ガイド文書で `gh`・GitHub MCP に触れる箇所（全件）」の表（archive の外 41件。分類 甲 22・乙 12・丙 9）。行番号はその時点のものなので、節と文で探す
- 直す中心は甲（「`gh` は無く GitHub MCP で行う」の前提）と、乙のうち GraphQL を使う3か所（CLAUDE.md「issueの着手ルール」の `gh issue list --state all --search`、CLAUDE.md「コミットのルール」の `gh issue close`、docs/handover.md「タスク管理」の `gh label list`）。docs/notes/cloud-sessions.md「gh の代わりに GitHub MCP」は節ごと置き換えになる見込みで、節の見出しを変えるときは、その見出しを参照している箇所（表の #6・#10 など）も同じコミットで直す
- 丙（過去の記録・Actions のランナーの中の `gh`・Cloudflare の MCP）と docs/notes/handover-archive-2026.md は直さない
- UHB-01・02 の実測（同じ1つのセッション）: `gh` 2.89.0 が入っている／`gh api`（REST）・`gh workflow list`・`gh run list` は動く／`gh issue list`・`gh label list`（GraphQL）は HTTP 403／`gh secret list` は HTTP 403／GitHub MCP の道具は無い
- チャット側が mj-logs の 2026-12-08〜09 のほかの系列のログ40本を grep した結果: GitHub MCP の道具名（`add_issue_comment`・`issue_write`・`issue_read`・`actions_run_trigger`）と「GitHub MCP」の語は0本。`gh api -X POST …/actions/workflows/<ファイル>/dispatches` でワークフローを起動した記録が複数ある（どのログかは、Code が docs/logs/ で確かめる）
- 今の節は「state の変更とコメントの作成は REST だと HTTP 405 になるため MCP で行う」と書いている（docs/notes/cloud-sessions.md「gh の代わりに GitHub MCP」）。MCP が無い今、issue のコメント・クローズがどの手段で通っているかは、チャット側は確かめていない（要確認）
- 書き込みの手段（issue のコメント・クローズ・ラベル・ワークフローの起動）は、確かめるためだけに issue やワークフローを動かさない。この指示の実測（読むだけのコマンド）と、直近7日の docs/logs/ のログに「通った」記録があるものだけを新しい記述に書く
- セッションによって GitHub MCP の道具がある場合に備え、新しい記述には「道具の一覧に GitHub MCP があるときは、MCP でもよい」を残す（UHB-01 の表の A1 の案）
- 規則の層（docs/notes/chat-routines.md「申送り」の検討順）:

| 知見 | 選んだ層 | 理由 |
|---|---|---|
| クラウドセッションの GitHub の操作は、`gh api`（REST）が動き、GraphQL を使う `gh` のコマンドは 403、GitHub MCP の道具は無い | ガイド文（既にある記述の置き換え。docs/notes/cloud-sessions.md の節と、そこを指す CLAUDE.md・handover.md・docs/notes/ の記述） | 環境の事実の記述で、新しい規則ではない。テスト・hook で確かめる対象が無い（道具の有無はセッションの外から検査できない）。誤った記述を残すと、受け手が無い道具を探す |
| `/code-review` を次にコードを変える指示で1回試す | ガイド文（docs/notes/self-review.md「`/code-review` を使わない理由」に1行） | 1回きりの予定で、検査にする対象ではない。試した後はその結果でこの行を置き換える |

## 手順
1. 同じ論点の open issue を検索し（クローズ済みも含めて確認。検索語に「GitHub MCP」「gh api」「cloud-sessions」を含める。GraphQL は使えないので REST の `search/issues`）、あれば止まって報告する。CHAT-1209-UHB-02 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1209-UHB-03` を足す。このセッションが UHB-01・02 を実行したセッションと別であることを確かめ（UHB-01・02 のコミットの `Claude-Session` と比べる）、このセッションで `which gh`・`gh --version`・`gh api`（REST の読み取り）・`gh issue list --limit 1`・道具の一覧の GitHub MCP の有無を実測して、UHB-01・02 の実測と並べた表をログに書く。
2. 直近7日の docs/logs/ のログから、issue のコメントの作成・state の変更（クローズ）・ラベルの付け外し・ワークフローの起動・ジョブのログの読み取りが、どの手段（コマンドの形）で通ったかの記録を探し、操作ごとに「手段／記録のあるログ（Chat-Ref）／結果」の表をログに書く（全件でなくてよいが、操作ごとに2件以上。無ければ「記録なし」）。
3. UHB-02 の表の甲と、乙のうち GraphQL を使う3か所を、手順1・2で確かめた事実に合わせて直す。追記先の今の内容を読んでから直し、古い記述は消して置き換える（追記型にしない）。同じ内容を2か所に書かず、手順の正は docs/notes/cloud-sessions.md の節に置いて、ほかは参照にする。手順2で「記録なし」だった操作は、今の記述を変えずに残し、`## 報告` の「判断が必要なこと」に挙げる。docs/notes/self-review.md「`/code-review` を使わない理由」の末尾に、上の表の2行目の内容を1行足す。直した箇所は「UHB-02 の表の # ／前の文／後の文」の表でログに書く（全件、略さない）。範囲は CLAUDE.md・docs/handover.md・docs/notes/・docs/instruction-template.md・docs/logs/_template.md・`.claude/rules/`・docs/decisions/・docs/logs/。

## 止まる条件
- （承認の条件1）このセッションが UHB-01・02 と同じセッションだった、または手順1の実測が UHB-01・02 と1つでも違う（`gh` が無い・REST が動かない・GraphQL が動く・GitHub MCP の道具がある）。文書を直さずに止まる
- （承認の条件2）UHB-02 の表の甲・乙の箇所と、その節の置き換え・その見出しへの参照の直し・self-review.md の1行のほかを変える必要が出た。範囲の外（スクリプト・hook・ワークフロー・`.claude/skills/`）の食い違いは直さずに報告に書き、範囲の内の直しはマージしてよい
- （承認の条件3）手順1の実測にも手順2の記録にも無い手段を、新しい記述に書く必要が出た（書かずに、その操作は今の記述のまま残して報告する。issue のコメント・クローズの両方が「記録なし」なら、マージせずに止まる）
- 同じ論点の open issue がある
- 追記先の今の内容と矛盾していて、どちらが正か平野さんかチャット側の判断が要る（同じ趣旨の記述があるだけなら止めず、置き換え・拡張してよい。処理を報告に書く）
- check-assets.yml の4文書の上限・純増の検知が警告した（作業ブランチの上で測る。上限を上げずに止まる）
- 未マージの work/ ブランチが、直すファイルの同じ節を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く。重なる箇所だけ外して進め、外したものと理由を報告に書く。全部が重なるときだけ止まる）。両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突は除く）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1209-UHB-03.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 72e0ac08）: https://github.com/retroeater/mj-logs/tree/main/guide/72e0ac08

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/72e0ac08/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/72e0ac08/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/72e0ac08/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/72e0ac08/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/72e0ac08/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/72e0ac08/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/9133c11b.md
