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

## 経過

### 0. 着手前の確認

- 指示欄の末尾の行は指示文の最後の行（「不明な点があれば、…この行が指示文の最後の行です。」）と一致
- docs/logs/CHAT-1209-UHB-02.md に `## 報告` あり（224行、状態「判断待ち」）
- 同じ Chat-Ref のコミット: 0件。`UHB` は UHB-01・02 の続き（最初の指示ではない）
- 雛形の行: Chat-Ref・マージ・貼る時機・共通手順の4行とも有り
- 指示文の対象 issue: なし（state の確かめは不要）
- 作業ブランチ: origin/work/1209-uhb は cloudflare に入り済み（`merge-base --is-ancestor` 真）、ローカルに無し → `git checkout -b work/1209-uhb origin/cloudflare`（9133c11b64）
- 続きの本数: UHB-01 → 02 → 03 の3本目（4本目以降でないので書かない）
- 決定の欄: 3行とも平野さんの判断と読める。3行目の「docs/decisions/ に記録済みのはず〈要確認〉」は docs/decisions/operations.md の 2026-12-09 の節に「B7（`/code-review` の試し直し）は、次にコードを変える指示で1回試す」があることを確かめた

### 1. 同じ論点の issue・セッションの区別・実測

同じ論点の issue（REST の `search/issues`、`repo:retroeater/mj is:issue` に語を足す。open・closed とも）:

| 検索語 | 件数 | 判定 |
|---|---|---|
| "GitHub MCP" | 10（open #458・#304） | 同じ論点なし（#458 は URL 検査 API、#304 は月次チェック） |
| "gh api" | 11（open #296） | 同じ論点なし |
| cloud-sessions | 10（open #493・#176・#601・#492・#565） | 同じ論点なし（分類器・運用監視・鍵の棚卸し・事後処理・参照の検査） |
| GraphQL | 7（open #555・#568・#230・#554・#296） | 同じ論点なし |
| MCP gh | 6（open なし） | 同じ論点なし |

- UHB-01・02 のコミット6件の `Claude-Session` は `session_01DckxMa5dAadeaLEzwG7mCR`。このセッションは `session_01DckxMdLsmsKr67sNj6tMWz` で別
- UHB-02 のログの状態に ` / 続き: CHAT-1209-UHB-03` を足した

実測（2026-12-09、このセッション。読むだけのコマンド）:

| 確かめたこと | このセッション | UHB-01・02 | 同じか |
|---|---|---|---|
| `which gh`・`gh --version` | `/usr/local/bin/gh`、2.89.0 | 同じ | 同じ |
| `gh api repos/retroeater/mj`（REST） | 動く | 動く（`search/issues`） | 同じ |
| `gh api -X GET search/issues -f q='repo:retroeater/mj is:issue …'` | 動く（`is:issue` が無いと HTTP 422） | 動く | 同じ |
| `gh issue list --limit 1`（GraphQL） | HTTP 403「GitHub GraphQL is not available from Claude Code sessions; use the REST API」 | 同じ | 同じ |
| `gh label list --limit 1`（GraphQL） | HTTP 403（同じ文言） | 同じ（UHB-02） | 同じ |
| `gh api 'repos/retroeater/mj/labels?per_page=100'`（REST） | 動く（39件） | 試していない | — |
| `gh workflow list`・`gh run list` | 動く | 動く（UHB-02） | 同じ |
| `gh run view <id>`・`gh run view <id> --log` | 動く | 試していない | — |
| `gh api repos/retroeater/mj/actions/jobs/<id>/logs` | 動く（完了したジョブ） | 動く（UHB-02） | 同じ |
| 道具の一覧の GitHub MCP | 無い（`mcp__github__` の道具も、GitHub の MCP サーバも無い。遅延読み込みの一覧にも無い） | 無い | 同じ |

→ 承認の条件1に当たらない（別のセッションで、4点とも UHB-01・02 と同じ）。

### 2. 書き込みの手段の記録（直近7日: docs/logs/ の CHAT-1202〜1209。UHB-01〜03 を除く298本と未マージの work/ ブランチのログ）

探し方: `gh issue (close|comment|edit)`・`state=closed`・`-X POST`・`dispatches`・`body=@`・`/comments`・`labels`・`/logs`・`gh workflow run`・`gh run view` と MCP の道具名（`add_issue_comment`・`issue_write`・`actions_run_trigger`・`get_job_logs`）で grep し、該当の行を読んだ。MCP の道具名は0本。

| 操作 | 手段 | 記録のあるログ（Chat-Ref） | 結果 |
|---|---|---|---|
| issue のコメントの作成 | `gh api`（REST）に本文をファイルで渡す（`-F body=@<ファイル>`） | CHAT-1208-AIC-87（#726・#654 の2件） | 通った |
| 同上（補足。手段の記録ではない） | コメントの作成元を REST で読んだ（`gh api repos/retroeater/mj/issues/<n>/comments`）: CHAT-1202-BIL-14・1204-AIC-67〜69・1207-FLT-06・FLT-09・1208-TOP-48・AIC-96・1209-TOP-51・SRV-01 のコメントは、どれも `performed_via_github_app` が `claude`（このセッションの `gh` と同じ）。MCP の道具が無いセッションで書かれた | — | — |
| issue の state の変更（クローズ） | `gh api -X PATCH repos/retroeater/mj/issues/<n> -f state=closed`（`state_reason=completed`） | CHAT-1202-BIL-14・1203-BIL-15・1205-PRP-85・1205-PRP-86・1205-PRP-89・1206-PRP-110・1207-FLT-09・1209-SRV-01 | 通った（どのログも「`gh issue close` は GraphQL〈porcelain〉で使えない」と書く） |
| ラベルの付け外し | 記録なし（CHAT-1205-PRP-85・PRP-86・1206-PRP-110・1209-SRV-01 で「状況:」ラベルを外したとあるが、手段の記録が無い） | — | — |
| ラベルの一覧の読み取り | `gh api 'repos/retroeater/mj/labels?per_page=100'`（この指示の実測） | — | 通った |
| ワークフローの起動 | `gh api -X POST repos/retroeater/mj/actions/workflows/<ファイル>/dispatches -f ref=<ブランチ> -f 'inputs[<名前>]=<値>'` | CHAT-1204-WKP-27（check-build-failure.yml、ref work/1204-wkp）・1208-BKS-06（sync-books-calendar.yml、ref work/1208-bks）・1208-GDV-15（check-assets.yml）・1208-WKP-43（regenerate-page.yml） | 通った |
| 同上（拒否された記録） | 同じ形（run-daily.yml） | CHAT-1205-WKP-30 | Claude Code の自動の権限判定で拒否 |
| ジョブのログの読み取り | `gh api repos/retroeater/mj/actions/jobs/<job_id>/logs` | CHAT-1206-MCE-01・1209-UHB-02 | 通った |
| `gh workflow run`・`gh run view --log` | 記録なし（CHAT-1208-GDV-07 は .claude/rules/workflows.md の文の引用で、実行の記録ではない） | — | `gh run view --log` はこの指示で動いた（読むだけ） |

- issue のコメント・クローズの両方に記録あり → 承認の条件3の「両方が記録なし」に当たらない
- コメントの作成は手段を書いた記録が1本（2件）だけ。ほかのログはコメントの URL・id だけを書いている

### 3. 直した箇所（コミット da22fd42a8）

重なりの確かめ（`git branch -r --no-merged origin/cloudflare` の各ブランチと `git diff --stat origin/cloudflare...<branch> -- <直すファイル>`）:

- work/1209-aic-reach: docs/notes/github-actions.md「regenerate-page.yml」節（59行・67行の後）を変えている → 同じ節の #7（69行）を外した
- work/1205-top（ログの状態は判断待ち）: docs/handover.md の「最終更新」（10〜14行）と「6. 関連文書」（224行）を変えている → 同じ節の #5（190行）と「最終更新」の更新を外した
- work/1209-rsc: docs/notes/research-candidates.md の 27行（候補の種類の表）と github-actions.md の一覧の表 → 直した #37（「動かし方」節）・#6（冒頭）とは別の節なので進めた
- work/1103-ryo5: github-actions.md の一覧の表（35行）→ #6 とは別の節
- 取り込みの衝突: なし（作業ブランチは origin/cloudflare から作った）

| UHB-02 の表の # | 前の文 | 後の文 |
|---|---|---|
| 1（CLAUDE.md「ブランチ運用」） | ブランチの用意・`gh` の代わり（GitHub MCP）などの手順はdocs/notes/cloud-sessions.md | ブランチの用意・GitHub の操作（`gh` は REST だけ）などの手順はdocs/notes/cloud-sessions.md |
| 2（CLAUDE.md「issueの着手ルール」） | （`gh issue list --state all --search "<キーワード>"`） | （REST の `search/issues`。docs/notes/cloud-sessions.md「GitHub の操作（gh は REST だけ）」） |
| 3（CLAUDE.md「コミットのルール」） | issue を閉じるのは `gh issue close` | issue を閉じるのは REST の `PATCH`（state=closed。docs/notes/cloud-sessions.md「GitHub の操作（gh は REST だけ）」）。前半の「hook が見ない経路（GitHub MCP のコミット・PR の本文）」は hook の限界の記述で今も正しいので変えていない |
| 4（docs/handover.md「タスク管理」） | 正は`gh label list` | 正は`gh api 'repos/retroeater/mj/labels?per_page=100'`（ラベルは39件で、既定の30件では切れる） |
| 5（docs/handover.md「6. 関連文書」） | （変えていない。work/1205-top が同じ節を変えているため外した） | — |
| 6（docs/notes/github-actions.md 冒頭） | - クラウドセッションでの起動（GitHub MCP の `actions_run_trigger`）: `docs/notes/cloud-sessions.md`「gh の代わりに GitHub MCP」 | - クラウドセッションでの起動（`gh api` の `dispatches`）: `docs/notes/cloud-sessions.md`「GitHub の操作（gh は REST だけ）」 |
| 7（docs/notes/github-actions.md「regenerate-page.yml」） | （変えていない。work/1209-aic-reach が同じ節を変えているため外した） | — |
| 9（docs/notes/branch-operations.md「指示文の issue の state」） | （GitHub MCP の `issue_read` など） | （`gh api repos/retroeater/mj/issues/<n>` の `state`） |
| 10（docs/notes/branch-operations.md「文章をコマンドに渡すとき」） | - issue の本文・コメントは `gh` なら `--body-file`（クラウドセッションの GitHub MCP は引数の文字列で渡す。docs/notes/cloud-sessions.md「gh の代わりに GitHub MCP」） | - issue の本文・コメントは Write で書いたファイルで渡す（`gh api` の `-F body=@<ファイル>`。docs/notes/cloud-sessions.md「GitHub の操作（gh は REST だけ）」） |
| 13（docs/notes/skills.md「git の hook」） | （変えていない。「見るのは Bash の git だけで、GitHub MCP のコミット…は見ない」は hook の限界の記述で、MCP を使う前提ではないため） | — |
| 21（docs/notes/chat-side-operations.md「読み方」） | ほかは Claude Code に `gh`（クラウドは GitHub MCP）/ `git` で確かめさせ | ほかは Claude Code に `gh api`（REST）/ `git` で確かめさせ |
| 22（docs/notes/chat-side-operations.md「場面ごとに読む文書」） | （変えていない。参照先 cloud-sessions.md は今も `gh` の節を持つ） | — |
| 24（cloud-sessions.md 見出し） | ## gh の代わりに GitHub MCP | ## GitHub の操作（gh は REST だけ） |
| 25（同 冒頭） | `gh` は入っていない。issue・Actions の操作はセッションの GitHub MCP ツールで行う。CLAUDE.md の `gh` のコマンドは、同じ操作の MCP ツールに読み替える。 | `gh` は入っている。REST の `gh api` と、REST を使う `gh workflow list`・`gh run list`・`gh run view`（`--log` を含む）は動く。GraphQL を使うコマンド（`gh issue list`・`gh issue close`・`gh label list` など）は HTTP 403 になるので、下の REST の形に読み替える。GitHub MCP の道具は無い（2026-12-09 に別の2つのセッションで実測）。道具の一覧に GitHub MCP があるときは、MCP でもよい |
| 26（同 issue） | - issue: `issue_read`（本文・コメント）、`search_issues`・`list_issues`（検索。クローズ済みも見る）、`add_issue_comment`、`issue_write`。本文は引数の文字列で渡す（`--body-file` の代わり。シェルを通らないので展開の心配は無い）。 | - issue: 読み取りは `gh api repos/retroeater/mj/issues/<n>`（本文・state）と `…/issues/<n>/comments`。検索は `gh api -X GET search/issues -f q='repo:retroeater/mj is:issue <語>'`（`is:issue` が無いと HTTP 422。クローズ済みも出る）。コメントは `gh api repos/retroeater/mj/issues/<n>/comments -F body=@<ファイル>`（本文は Write で書いたファイルで渡す）。閉じるのは `gh api -X PATCH repos/retroeater/mj/issues/<n> -f state=closed -f state_reason=completed`。ラベルの一覧は `gh api 'repos/retroeater/mj/labels?per_page=100'` |
| 27（同 署名） | `issue_write` で本文を書き換えると、本文の末尾の署名（`---` と `_Generated by …_`）が消える。足し直しても残らないので、消えたままにして止まらない（経過に書く。2026-11-15、平野さんの決定） | 冒頭の「MCP でもよい」の括弧に移した（`issue_write` で本文を書き換えると、本文の末尾の署名〈`---` と `_Generated by …_`〉が消える。足し直しても残らないので、消えたままにして止まらない。経過に書く。2026-11-15、平野さんの決定） |
| 28（同 check-run） | - check-run・コミット: `get_commit`、`get_check_run`、`actions_list`・`actions_get`。**コミットの check-run の一覧を引く MCP ツールは無い。** 環境変数のトークンで `curl -sS -H "Authorization: Bearer $GITHUB_TOKEN" https://api.github.com/repos/retroeater/mj/commits/<SHA>/check-runs` を引く（名前・状態・成否・ID と `.output.summary`。SH-02・SH-03 で実測。トークンの値は出力しない） | - check-run・コミット: `gh api repos/retroeater/mj/commits/<SHA>/check-runs`（名前・状態・成否・ID と `.output.summary`）（この指示で実測: 9133c11b64 の check-run 16件） |
| 29（同 起動） | - ワークフローの起動: `actions_run_trigger`（method `run_workflow`、ref は既定ブランチ `cloudflare`）。**入力はすべて文字列で渡す**（`{"dry_run": "true"}`）。起動できるのは既定ブランチにあるワークフローだけ（docs/notes/github-actions.md「ワークフローを変更したとき」） | - ワークフローの起動: `gh api -X POST repos/retroeater/mj/actions/workflows/<ファイル>/dispatches -f ref=<ブランチ> -f 'inputs[<名前>]=<値>'`。起動できるのは既定ブランチにあるワークフローだけ（docs/notes/github-actions.md「ワークフローを変更したとき」）。Claude Code の自動の権限判定で拒まれることがある（`run-daily.yml` で起きた） |
| 30（同 ジョブのログ） | - ジョブのログ（`get_job_logs`）は**ジョブの完了後に読む**。実行中は HTTP 404 になる | - ジョブのログ（`gh api repos/retroeater/mj/actions/jobs/<job_id>/logs`）は**ジョブの完了後に読む**。実行中は HTTP 404 になる（「実行中は 404」は MCP の時の記述をそのまま残した。REST では確かめていない） |
| 31（同 複数の issue） | 本文・題の部分置換とラベルの付け外しは REST（`PATCH /issues/{n}`・`/labels`）で通るが、state の変更とコメントの作成は REST だと HTTP 405 になるため MCP（`issue_write`・`add_issue_comment`）で行う（#304 の月次の棚卸しにも当てはまる） | 本文・題の部分置換とラベルの付け外しは REST（`PATCH /issues/{n}`・`/labels`）で通る（#304 の月次の棚卸しにも当てはまる）。ラベルの付け外しは記録なしのため今の文のまま |
| 32（cloud-sessions.md「鍵」） | **GitHub Actions のシークレットにだけ置き、鍵の要る処理はワークフローを `actions_run_trigger` で起動して行う。** | **GitHub Actions のシークレットにだけ置き、鍵の要る処理はワークフローを起動して行う**（起動の形は上の「GitHub の操作（gh は REST だけ）」）。 |
| 36（docs/notes/security.md） | セッションから `actions_run_trigger` で起動し、Job summary を読む。 | セッションから起動し（docs/notes/cloud-sessions.md「GitHub の操作（gh は REST だけ）」）、Job summary を読む。 |
| 37（docs/notes/research-candidates.md「動かし方」） | Claude Code は `actions_run_trigger` | Claude Code の起動は docs/notes/cloud-sessions.md「GitHub の操作（gh は REST だけ）」 |
| 38（docs/notes/sheets-reader.md） | Claude Code は `actions_run_trigger`（method `run_workflow`、ref `cloudflare`）。 | Claude Code の起動は docs/notes/cloud-sessions.md「GitHub の操作（gh は REST だけ）」（ref `cloudflare`）。 |
| （self-review.md「`/code-review` を使わない理由」） | （末尾に足した） | 2026-12-09 の決定で、次にコードを変える指示で1回試す（試した後はその結果でこの行を置き換える）。 |

- 変えていない乙・丙: #8・#11・#12・#14〜#20・#23・#33〜#35（丙・REST の例・チャット側の記述）、#39〜#41（.claude/rules/workflows.md の `gh workflow run`・`gh run view --log`。GraphQL ではなく、範囲の中心の外。`gh workflow run` は記録なし）
- 見出しの参照: 旧見出し「gh の代わりに GitHub MCP」を指すのは github-actions.md・branch-operations.md（直した）と docs/decisions/operations.md の 2026-11 の決定の記録（過去の記録なので直さない）
- 4文書のサイズ（作業ブランチ）: CLAUDE.md 21655 → 21804 bytes（警告域 25600）、docs/handover.md 22478 → 22513（警告域 25600）、chat-side-operations.md 22727 → 22709（純増なし）
- `python3 -m unittest discover -s scripts/tests`: 2890件 OK
- 自己レビュー: docs のみの変更なので CLAUDE.md「判断・作業の原則」のサブエージェントのレビューの対象外
- 決定: docs/decisions/operations.md に「2026-12-09（CHAT-1209-UHB-03）」の節を足した

### 4. マージ

- 承認の条件: 1（別のセッションで実測が同じ）・2（範囲の内だけを変えた。外したのは重なりのため）・3（新しい記述の手段はどれも実測か直近7日の記録にある。コメント・クローズとも記録あり）を満たす
- check-assets（da22fd42a8 の check-run `check`）: success。4文書は警告域の下、chat-side-operations.md の純増なし
- 再 fetch 後に `git merge-base --is-ancestor origin/cloudflare HEAD` 真 → `git push origin work/1209-uhb:cloudflare`: `9133c11b64..5f6fc0a98c`
- docs/ だけの変更なので Workers Builds は走らない（本番の表示は変わらない）

## 報告

- 状態: 判断待ち / 続き: CHAT-1209-UHB-04
- ブランチ: work/1209-uhb
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1209-UHB-03.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1209-uhb
- 確認用URL: なし
- マージ: 済（5f6fc0a98c。範囲 9133c11b64..5f6fc0a98c）
- issue: なし
- 判断が必要なこと:
  - ラベルの付け外しの手段: 直近7日のログに手段の記録が無い（外した記録はある）。cloud-sessions.md の「ラベルの付け外しは REST（`PATCH /issues/{n}`・`/labels`）で通る」は今の文のまま残した。次にラベルを外す指示で、使ったコマンドの形をログに書かせれば確かめられる
  - issue のコメントの作成は、手段を書いた記録が CHAT-1208-AIC-87 の1本（2件）だけ（`gh api -F body=@`）。新しい記述に書いた。ほかのセッションのコメントも作成元は `claude` のアプリで同じだが、手段の記録ではない
  - 重なりで外した3か所（未マージのブランチが同じ節を変えているため）: docs/handover.md「6. 関連文書」の cloud-sessions.md の行の「GitHub MCP」（work/1205-top）、docs/handover.md の「最終更新」（work/1205-top）、docs/notes/github-actions.md「regenerate-page.yml」の「GitHub MCP の `get_job_logs`」（work/1209-aic-reach）。それぞれのブランチがマージされた後に直す指示が要る
  - 範囲の外の食い違い（直していない）: .claude/rules/workflows.md の `gh workflow run`・`gh run view --log` は範囲の中心（GraphQL の3か所）の外で残した。`gh run view --log` はこの指示で動いたが、`gh workflow run` は記録なし
- 未確認の項目:
  - ジョブのログを実行中に REST で読むと HTTP 404 になるか（MCP の時の記述をそのまま残した）。次にワークフローを起動する指示で、実行中に `gh api .../actions/jobs/<id>/logs` を1回読めば確かめられる
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj c6194ee5）: https://github.com/retroeater/mj-logs/tree/main/guide/c6194ee5

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/c6194ee5/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/c6194ee5/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/c6194ee5/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/c6194ee5/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/c6194ee5/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/c6194ee5/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/9133c11b.md
