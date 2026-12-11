# CHAT-1211-WKP-54

- 着手日時: 2026-12-11
- 対象issue: #564
- ブランチ: work/1211-wkp-gate
- 着手時HEAD: 3517839d11

## 指示

【Claude作成】Claude Code 向け指示：check-assets を「作業ブランチへの push のたび」から「マージ前の手動実行の1回」に替え、mj-git-guard で success の無い cloudflare への push を止める
Chat-Ref: CHAT-1211-WKP-54
マージ: 承認済み（チャットで）
貼る時機: CHAT-1211-WKP-53 のマージの後（0章で、CHAT-1211-WKP-53 のログの `## 報告` の「マージ」がマージ済みであることを確かめる。マージ済みでなければ何もせず止まる）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1211-wkp-gate を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1211-wkp-gate の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1211-wkp-gate を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。「貼る時機」の前提も確かめる。

## 目的
check-assets.yml は 12/1〜10 に 940回走り、短縮の後も1回が課金1分なので、今のペースでは月 約3,800分になる。CHAT-1211-WKP-52 の調査（ログの `## 経過`「A. check-assets を『マージ前の1回』に替えられるか」）で、12/1〜11 の失敗39回のうち手元のテストで見つからなかった欠陥は0件（間欠的な失敗1件を除く）と分かった。作業ブランチへの push での起動をやめ、マージ前に手動実行を1回行う形に替える。見ないままのマージは mj-git-guard で止める。issue は #564（ゲートの検討は #170）。

### 決定（2026-12-11、平野さん）
- 案A を採る: check-assets を「マージ前の1回」（作業ブランチでの手動実行）にし、mj-git-guard で「success の実行が無ければ cloudflare への push を止める」
- この指示は、下の「止まる条件」のマージの条件 (1)〜(5) をすべて満たせばマージしてよい

### 前提（チャット側。平野さんの決定ではない）
- チャット側が origin/cloudflare（d89cba0a の時点）で読んだ実物:
  - .github/workflows/check-assets.yml の起動は `push`（`work/**`、paths で docs/ の大半を除く）と `workflow_dispatch`
  - .claude/settings.json の PreToolUse（Bash）が .claude/hooks/mj-git-guard.py を呼ぶ（`onFailure` は `block`）。cloudflare への push は `cloudflare_push_problem` が見分けている。hook は作業ツリーのファイルを毎回読む（docs/notes/skills.md「git の hook（mj-git-guard）」）
  - docs/notes/branch-operations.md「マージするとき」に「cloudflare へ push する前に、検査の結果を見る」の項があり、「止める仕組みは無い（#170）」と書いてある
  - 未マージの work/ ブランチで check-assets.yml・mj-git-guard・branch-operations.md を変えているものは、チャット側が見た時点では無い
- hook のプロセスに `GH_TOKEN` が渡るかは未確認（CHAT-1211-WKP-52 の「未確認の項目」）
- チャット側の案（実物に合わせて変えてよい。変えたらログに書く）:
  - check-assets.yml: `on.push` を外し、`workflow_dispatch` だけにする。冒頭のコメントを今の形に直す。push のときだけ意味のある段・分岐（最初の push を飛ばす・scripts/check_assets_scope.py の push の判定など）は、この指示では消さずに残し、使われなくなったものの一覧を `## 報告` の「判断が必要なこと」に書く（消すのは別の指示）
  - mj-git-guard: cloudflare への push（`--dry-run` を含む）のとき、次のどれかなら通し、どれでもなければ止める
    - (a) push するコミットで check-assets.yml の success の実行がある
    - (b) success の実行のコミットが push するコミットの祖先で、その後の作業ブランチ自身の変更が、今の `on.push.paths` で起動しない範囲（docs/ のうち handover.md・chat-side-operations.md・instruction-template.md・docs/notes/・.html を除く）だけ。検査の後に origin/cloudflare を取り込んだだけの差は、やり直しを求めない（scripts/check_assets_scope.py の「取り込みではテストを回さない」と同じ考え）
    - (c) origin/cloudflare から push するコミットまでの差の全体が、(b) の起動しない範囲だけ（ログと決定だけのマージ）
  - GitHub の API を引けない（トークンが無い・通信の失敗・時間切れ）ときは止める。止めた理由の文に、直し方（`gh workflow run check-assets.yml --ref <作業ブランチ>` を1回実行して success を待つ）と、API を引けなかったときはその旨を書く
  - API は `gh api`（REST）で引く形を先に試す（クラウドセッションのプロキシの設定が済んでいるため）。新しい依存は足さない
- 知見 → 選んだ層 → 理由:

| 知見 | 選んだ層 | 理由 |
| --- | --- | --- |
| 検査の失敗を見ないままマージした例がある（CHAT-1211-WKP-52 の A-5） | 計算的センサー（mj-git-guard） | push のコマンドと実行の一覧から判定できる |
| マージ前に手動実行を1回行う手順 | ガイド文（docs/notes/branch-operations.md「マージするとき」。CLAUDE.md は参照だけ） | hook が止めた後の直し方は手順で示す。hook が確かめる部分の規則は文書から消して参照にする |
| 手元のテストを流さずに push する | 足さない | 途中の push の検知をやめる代わりは hook の判定で足りる（マージ前に必ず1回走る） |

## 手順
1. 同じ論点の open issue を検索し（クローズ済みも含めて確認。#170 の state も見る）、この指示と食い違う決定があれば止まって報告する。#564 に着手中のコメントを書く（本文・状態・ラベルは変えない）。「前提」の実物を確かめ、食い違えば止まる。.claude/rules/workflows.md、docs/notes/skills.md「git の hook（mj-git-guard）」、docs/notes/branch-operations.md「マージするとき」の今の内容を読む。check-assets の push での起動に触れる箇所を、CLAUDE.md・docs/handover.md・docs/notes/・docs/instruction-template.md・docs/logs/_template.md・.claude/rules/・ワークフロー・scripts/ のすべてで洗い出し、一覧をログに書く。
2. 実装する（check-assets.yml、mj-git-guard.py）。scripts/tests/test_git_guard.py に検査を足す: success は通す／failure・実行なし・実行中は止める／(b) の「ログと決定を足しただけ」「cloudflare を取り込んだだけ」は通す／検査の後に docs/ の外を変えたら止める／(c) は通す／API を引けないときは止める／`--dry-run` も同じ判定／cloudflare 以外への push は今までどおり。足した検査は、確かめる対象を外すと落ちることを確かめる。
3. 文書を直す（手順1の一覧の箇所すべて。古い記述は消して置き換える）。hook が確かめるようにした規則はガイド文から消し、参照だけ残す。docs/notes/github-actions.md の一覧の行と、Actions の使用量の見込みの記述も直す。
4. 確かめてマージする。順に:
   - `python3 -m unittest discover -s scripts/tests` と node のテスト
   - 作業ブランチへ push し、その push で check-assets が起動しないことを確かめる
   - 手動実行の前に `git push --dry-run origin work/1211-wkp-gate:cloudflare` を Bash で打ち、hook が止めること、理由が「success の実行が無い」であること（＝ hook のプロセスから API を引けた）を確かめる
   - `gh workflow run check-assets.yml --ref work/1211-wkp-gate` を1回実行し、success を待つ
   - 同じ `--dry-run` の push が今度は通ることを確かめる
   - 差分を新しい文脈のサブエージェントにレビューさせる（docs/notes/self-review.md。hook の抜け道・誤って止める場合・誤って通す場合を観点に入れる）
   - 条件を満たせばマージする。マージの後、cloudflare への push で check-assets が起動していないことと、Workers Builds の check-run を確かめる

## 止まる条件
- マージの条件（1つでも満たさなければマージせずに止まる）:
  - (1) Python と node のテストがすべて通り、手順2の検査が足されている
  - (2) 手順4の `--dry-run` の push が、手動実行の前は止まり、success の後は通る
  - (3) hook のプロセスから GitHub の API を引ける（引けなければ、別の渡し方を試さずに止まって報告する。settings.json は変えない）
  - (4) origin/cloudflare との差分が、.github/workflows/check-assets.yml・.claude/hooks/mj-git-guard.py・scripts/tests/test_git_guard.py・手順1で洗い出した文書（CLAUDE.md・docs/handover.md・docs/notes/・docs/instruction-template.md・docs/logs/_template.md・.claude/rules/）・docs/logs/・docs/decisions/ だけ
  - (5) 自己レビューで、直していない要修正が残らない（往復は2回まで）
- 食い違う決定のある issue がある、#564 に他セッションの着手中コメントがある
- hook の判定が、API の呼び出し2回以内・数秒で終わる形にならない（Bash のたびに遅くなる形は入れない。判定は cloudflare への push のときだけ動かす）
- 手動実行の起動が 403、または failure（.claude/rules/workflows.md のとおり報告する。failure の原因がこの変更なら直して1回だけやり直してよい）
- 範囲の外（settings.json・ほかのワークフロー・scripts/ の本体）を変える必要が出た。範囲の外の食い違いは直さずに報告に書く
- ガイド4文書が check-assets.yml の警告域に入る（上限は上げない）
- 追記先の記述と矛盾していて、どちらが正か判断が要る（同じ趣旨の記述があるだけなら止めず、既存の記述を置き換え・拡張して報告に書く）
- 未マージの work/ ブランチが、変えるファイルの同じ行・関数・節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。`git branch -r --no-merged origin/cloudflare` で確かめる）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。`## 経過` に、洗い出した箇所の一覧、hook の判定の形（通す場合・止める場合・止めた理由の文面）、hook を通らない経路の一覧、`--dry-run` の2回の結果、手動実行の run の URL を書く。「判断が必要なこと」に、使われなくなった push 向けの段・スクリプトの一覧と消す案、ほかのセッションでマージが止まったときの戻し方（この指示のマージの範囲）を書く
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1211-WKP-54.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 15214e57）: https://github.com/retroeater/mj-logs/tree/main/guide/15214e57

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/15214e57/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/15214e57/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/15214e57/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/15214e57/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/15214e57/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/15214e57/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/8a717771.md
