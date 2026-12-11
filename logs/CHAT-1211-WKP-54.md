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

## 経過

### 着手前の確認

- 0章: ログの「指示」欄の末尾は指示文の最後の行と一致。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）はすべてある
- 貼る時機の前提: origin/cloudflare の docs/logs/CHAT-1211-WKP-53.md の `## 報告` は「状態: 完了」「マージ: 済（b78b37f543..b668db4d87）」。前提のとおり
- 同じ Chat-Ref のコミット: なし（`git log --all --grep=CHAT-1211-WKP-54` は空）
- 作業ブランチ: `git fetch --prune origin` の後、ローカル・リモートとも work/1211-wkp-gate は無し → `git checkout -b work/1211-wkp-gate origin/cloudflare`（3517839d11）
- #564: 他セッションの着手中コメントは無し（最後は CHAT-1211-WKP-58 の判断待ち 7623948431）。着手中コメント: https://github.com/retroeater/mj/issues/564#issuecomment-7637193509

### 手順1: issue・前提・洗い出し

- issue の検索（REST の search/issues、`is:issue`。「check-assets」「mj-git-guard」「ゲート cloudflare push」「check-assets 手動」）: #170（本番反映にゲートを設けるか検討する）は open。コメントは検査とデプロイが独立している実例の記録と、センサー3件（#290・#291 ほか）との関係の整理で、この指示と食い違う決定は無い。ほかに食い違う決定のある issue は見つからなかった（#643〈`-o <値>` の push で force の判定が素通り〉・#176・#492・#565 は別の論点）
- 前提の実物（origin/cloudflare 3517839d11）: check-assets.yml の起動は `push`（`work/**`、paths は `'**'`・`'!docs/**'`・handover.md・chat-side-operations.md・instruction-template.md・`docs/notes/**`・`docs/**/*.html`）と `workflow_dispatch`。.claude/settings.json の PreToolUse（matcher `Bash`）が mj-git-guard.py を `onFailure: block` で呼ぶ。cloudflare への push は `cloudflare_push_problem` が見分ける。branch-operations.md「マージするとき」に「cloudflare への push を検査の結果で止める仕組みは無い（#170）」。前提のとおり
- 未マージの work/ ブランチ（11本）で、変えるファイルに触れるもの: origin/work/1103-ryo5（docs/notes/github-actions.md の fetch-x-posts.yml の行）・origin/work/1211-wkp-gsc（同じファイルの run-monthly の行など、48・84・108行目付近）。どちらも check-assets の行・使用量の節とは別の箇所。check-assets.yml・mj-git-guard.py・test_git_guard.py・branch-operations.md・skills.md に触れるものは無い
- check-assets の push での起動に触れる箇所（`grep -rn -E 'check-assets|check_assets_scope|作業ブランチへの push'` を CLAUDE.md・docs/handover.md・docs/notes/・docs/instruction-template.md・docs/logs/_template.md・.claude/rules/・.github/・scripts/ にかけ、1件ずつ読んだ）:

| 箇所 | 記述 | push での起動に依るか |
|---|---|---|
| CLAUDE.md「判断・作業の原則」のテストの行 | `workers/<名前>/test/` は check-assets（`workers/` を変えた作業ブランチへの push）と毎朝の run-daily が回す | 依る（「作業ブランチへの push」） |
| docs/notes/github-actions.md「ワークフローの一覧」の check-assets.yml の行 | 起動は `work/**` への push（paths の説明）と手動。テストを回す判定も push の差分で説明 | 依る |
| docs/notes/github-actions.md「共通の部品」の upsert-issue の項 | `check-assets.yml` が作業ブランチへの push で回す | 依る |
| docs/notes/github-actions.md「Dependabot」 | `check-assets.yml` は `work/**` の push だけで動くので、PR では走らない | 依る |
| docs/notes/github-actions.md「Actions の使用量」 | 12月の見込みの記述は無い（11月まで） | 足す先 |
| docs/notes/branch-operations.md「マージするとき」 | 「cloudflare へ push する前に、検査の結果を見る」。push の paths・check-run の付き方・走っていないときの手元のテスト・止める仕組みは無い（#170） | 依る（hook が確かめる部分は参照にする） |
| docs/notes/skills.md「git の hook（mj-git-guard）」 | deny の表・通すものの一覧・限界。156行目「`.claude/` の変更を含む作業ブランチへの push では `check-assets.yml` が走る」 | 依る（表に足す・156行目を直す） |
| docs/notes/security.md の検査の表（Worker のテスト） | CI では毎朝の run-daily と、workers/ を変えた作業ブランチの check-assets | 依る |
| docs/notes/cloudflare.md「`.github/workflows/check-assets.yml`（旧 deploy.yml）」 | 「止めたい場合はゲート（#170）が必要」 | 依る（hook のゲートの参照に直す） |
| .github/workflows/check-assets.yml の冒頭のコメントと `on.push` | push の範囲と理由 | 変える対象 |
| .github/workflows/check-assets.yml の段「chat-side-operations.md の純増を確認」 | 比較元は push の before、手動実行は merge-base | push でだけ意味のある分岐（残す・一覧に入れる） |
| .github/workflows/check-assets.yml の段「テストを回すかを決める」と scripts/check_assets_scope.py | push のときだけ差分で判定、手動実行は常に回す | push でだけ意味のある分岐（残す・一覧に入れる） |
| scripts/tests/test_check_assets_scope.py `CheckAssetsWorkflowTest.test_push_paths_cover_test_docs` | check-assets.yml の `on.push.paths` を読み、テストが読む docs を含むことを確かめる | 依る（`on.push` を外すと落ちる。範囲の外） |
| .github/workflows/check-wayhome.yml 103行目のコメント | テストは作業ブランチへの push の check-assets.yml で回す | 依る（ほかのワークフロー。範囲の外） |
| .github/actions/worker-tests/action.yml 4行目のコメント | check-assets.yml は作業ブランチが workers/ を変えたときだけ fail を真にして呼ぶ | 依らない（手動実行でも merge-base で判定） |
| docs/notes/chat-side-operations.md 冒頭・.claude/rules/guide-docs.md・docs/notes/log-page.md・docs/notes/static-generation.md・scripts/run_tests_parallel.py・scripts/check_asset_limits.py・docs/notes/chat-routines.md・docs/notes/self-review.md など | check-assets の警告・サイズの値・テストの段への参照 | 依らない（手動実行でも同じ） |
| docs/handover.md・docs/instruction-template.md・docs/logs/_template.md | 該当なし | — |

### 手順2: hook（mj-git-guard.py）

- 判定の形（cloudflare への push〈refspec の行き先が cloudflare、refspec が無ければ現在ブランチ〉のときだけ動く。`--dry-run` も同じ。force は今までどおり先に止める）:
  - 送るコミット: refspec の左（無ければ HEAD）を `git rev-parse --verify` で解く。作業ブランチ名は左がローカルのブランチならそれ、ほかは現在ブランチ
  - 通す (c): `git diff --name-only --no-renames origin/cloudflare <送るコミット>` のパスがすべて検査の要らないパス（API を引かない）
  - 通す (a): `actions/workflows/check-assets.yml/runs?head_sha=<送るコミット>` に conclusion が success の実行がある（API 1回目）
  - 通す (b): `runs?branch=<作業ブランチ>&status=success`（API 2回目、20件）の実行のコミット S が送るコミットの祖先で、S から変わったパスのうち origin/cloudflare と違うもの（＝取り込んだ分を除いた作業ブランチ自身の変更）がすべて検査の要らないパス
  - 検査の要らないパス: `docs/` の下のうち、`docs/handover.md`・`docs/instruction-template.md`・`docs/notes/` の下・`.html` を除いたもの（もとの `on.push.paths` と同じ範囲。chat-side-operations.md は docs/notes/ に入る）
  - 止める: どれでもないとき、送るコミットを解けないとき、API を引けないとき（gh の失敗・時間切れ 15秒・応答を読めない）
- 止めた理由の文面:
  - success が無い: `cloudflare へ送るコミット <SHA10桁> に検査（check-assets.yml）の success の実行が無い（そのコミットの実行: <実行が無い｜failure｜in_progress など>）。検査の後に変えてよいのは docs/ のうち作業ログ・決定など検査の要らないパスだけ。直し方: `gh workflow run check-assets.yml --ref <作業ブランチ>` を1回実行し、success を待ってから push し直す（docs/notes/branch-operations.md「マージするとき」）`
  - API を引けない: `cloudflare への push の前の検査（check-assets.yml）の結果を GitHub の API で引けなかったため止めた（<gh のエラーの先頭200字>）。直し方: …（同じ）`
  - 送るコミットが分からない: `cloudflare へ送るコミット（<refspec の左>）が分からないため止めた。直し方: …（同じ）`
- API は `gh api -X GET repos/retroeater/mj/actions/workflows/check-assets.yml/runs -f …`（REST）。新しい依存なし。リポジトリ名は定数（クラウドセッションの remote の URL に頼らない）
- 所要（手元で hook を直接起動して `time`）: cloudflare への `--dry-run`（API 2回）0.72秒、作業ブランチへの push 0.04秒
- 検査（scripts/tests/test_git_guard.py `CheckAssetsGate`、11件。`git init` した一時リポジトリと偽の実行の一覧）: success は通す（API 1回）／failure・実行なし・実行中は止める（理由文に状態と直し方）／検査の後にログと決定を足しただけは通す（API 2回以内）／検査の後に cloudflare を取り込んだだけは通す／検査の後に scripts・docs/notes・handover.md・instruction-template.md・docs の下の .html・CLAUDE.md を変えたら止める／祖先でない success・手元に無い success・success 以外では通さない／(c) は API を引かずに通す／API を引けなければ止める／gh の失敗・時間切れ・gh が無い・読めない応答は API を引けないとみなす／送るコミットが分からなければ止める／`--dry-run` も同じ判定、cloudflare 以外への push は API を引かない。既存の `reasons()` は cloudflare への push の検査を通す形にした（構文の判定だけを見る既存の検査を保つため）
- 変異の確かめ（scratchpad に hook と検査を写し、1つずつ外して `python3 -m unittest`）: (a) を外す → 2件 FAIL／(b) のループを外す → 2件 FAIL／(c) を外す → 1件 FAIL／API を引けないときに通す → 1件 ERROR／cloudflare と違うパスに絞らない → 1件 FAIL／docs/notes を検査の要らない側にする → 1件 ERROR／`--dry-run` なら飛ばす → 1件 FAIL／success 以外も (b) に使う → 1件 ERROR／gh の終了コードを見ない → 1件 FAIL。初めは docs/notes の変異と gh の終了コードの変異が通った（subTest の間で変更が積み重なっていた・理由文を見ていなかった）ので、検査を直してから9件すべて落ちることを確かめた
- テスト: `python3 -m unittest discover -s scripts/tests` → `Ran 3177 tests … OK (skipped=1)`。node（`node --test .github/actions/upsert-issue/test/*.test.js .github/actions/worker-tests/test/*.test.js scripts/tests/js/*.test.js`）→ tests 130・pass 130・fail 0
- コミット: 9dec5edc3f（.claude/hooks/mj-git-guard.py・scripts/tests/test_git_guard.py）

### check-assets.yml（手順2の残り）: 止まる条件に当たった

- `on.push` を外すと、既存の検査 scripts/tests/test_check_assets_scope.py `CheckAssetsWorkflowTest.test_push_paths_cover_test_docs` が落ちる（check-assets.yml の `^    paths:` の一覧を正規表現で読み、`!docs/**`・テストが読む docs・`docs/**/*.html` を含むことを確かめている。`on.push` が無いと `re.search` が None になる）
- この検査を直す（消す、または hook の範囲との突き合わせに置き換える）には scripts/tests/test_check_assets_scope.py を変える必要があるが、マージの条件 (4) の差分の範囲（check-assets.yml・mj-git-guard.py・test_git_guard.py・手順1の文書・docs/logs・docs/decisions）に入っていない。止まる条件「範囲の外（settings.json・ほかのワークフロー・scripts/ の本体）を変える必要が出た」に当たるとみて、check-assets.yml は変えずに止めた（指示文の前提・チャット側の案では、この検査が `on.push.paths` を読むことに触れていない）
- そのため手順3（文書の直し）・手順4のうち手動実行・自己レビュー・マージは行っていない

### hook の確かめ（手順4の一部。副作用の無いものだけ行った）

- 1回目の `git push --dry-run origin work/1211-wkp-gate:cloudflare`（9dec5edc3f をコミットした後、作業ブランチへ push する前）: hook が止めた。理由は「cloudflare へ送るコミット 9dec5edc3f に検査（check-assets.yml）の success の実行が無い（そのコミットの実行: 実行が無い）。…」。「API で引けなかった」ではないので、hook のプロセスから GitHub の API を引けた（マージの条件 (3) を満たす）
- 作業ブランチへ push（9dec5edc3f）: `on.push` を残しているので check-assets が push で起動した（run 48891289434、success）。push で起動しないことの確かめは、`on.push` を外していないので行っていない
- 2回目の `--dry-run`（同じ 9dec5edc3f、上の success の後）: hook は通した（git が動き、cloudflare が先へ進んでいた〈8a7177715e〉ため `! [rejected] … (non-fast-forward)`）。success は手動実行ではなく push の実行なので、手順4の「手動実行の後に通る」の確かめとは別のもの
- 手動実行（`gh workflow run check-assets.yml --ref work/1211-wkp-gate`）は行っていない（run の URL なし）

### hook を通らない経路

- docs/notes/skills.md「git の hook」の限界のとおり: `sh -c`・`eval`・変数展開・git のエイリアス・スクリプトの中の git、`-C`・`-c` 以外の git 全体のオプションの後のサブコマンド
- git を使わない更新: GitHub MCP の `push_files`・`create_or_update_file`、REST の refs の更新（`gh api -X PATCH repos/…/git/refs/heads/cloudflare`）、GitHub の画面
- hook を読まない環境: `disableAllHooks`、settings を読まない実行環境、hook を書き換える前の版を持つ作業ツリー（ほかのセッションの作業ブランチは cloudflare を取り込むまで古い hook のまま）
- Actions の bot の cloudflare への push（再生成のコミット。マージではないので対象外）
- `git -C <別の場所> push`: 判定は hook の作業ディレクトリのリポジトリで行う（`簡略化:` のコメントに書いた）。同じコマンドの前の `git fetch` は hook の後に動くので、判定は fetch の前の origin/cloudflare で行う（古ければ (b)(c) で検査の要る側に倒れる）

### 自己レビュー（新しい文脈のサブエージェント、2回）

- 1回目（9dec5edc3f の hook と検査。観点: 目的・抜け道・誤って止める場合・誤って通す場合・例外で Bash がすべて止まる経路・検査の質）。レビュー側の証跡: `python3 -m unittest scripts/tests/test_git_guard.py` → 35件 OK、実際の API（GET のみ）で head_sha・branch・status の絞り込みが効くこと（1回 0.3〜0.45秒）、一時リポジトリでの場面の再現、変異8件のうち1件（祖先の判定を外す）が検査を通った。手元の origin/cloudflare を `git fetch` で進めた（作業ツリー・ブランチには触れていない）

| 指摘 | 扱い |
|---|---|
| 要修正: (b) で、検査の後にファイルを cloudflare の版へ丸ごと戻すと、`since & diff` から外れて検査なしで通る（S で a.py・b.py を変えて success → a.py だけ戻して push が PASS） | 直した（4921e35cf0。S で作業ブランチが変えていたパス `own`〈merge-base(S, origin/cloudflare) から S〉を足し、`since & (diff \| own)` で見る。検査 `test_検査の後にcloudflareの版へ戻したパスがあれば止める`） |
| 要修正（検査）: `test_祖先でないsuccess_…` が祖先の判定を外しても通る | 直した（4921e35cf0。祖先でない側も検査したコミットと同じ中身にして、祖先の判定だけで止まる形にした） |
| 提案: cloudflare をチェックアウトしたクローンでの `git push origin HEAD`・`@` が判定に入らない（force の判定も同じ） | 直した（4921e35cf0。行き先の HEAD・@ を現在ブランチに読み替える。検査を足した） |
| 提案: `git -C <別のクローン> push`・`cd <別のクローン> && git push` は hook の作業ディレクトリのリポジトリで判定される | 意図どおり（`簡略化:` のコメントに書いた。下の「hook を通らない経路」） |
| 提案: src を `refs/heads/work/x` と書くと、実行の一覧を現在ブランチで引く | 直した（4921e35cf0。`refs/heads/` を外してから名前を決める。検査を足した） |
| 提案: ヒアドキュメントの本文の行頭に `git push origin X:cloudflare` があると、検査の無いうちは止まり、行ごとに API を引く。`git push origin 'refs/heads/*:refs/heads/*'`・`git push --all origin` は判定に入らない | 見送り（前からある「改行で区切る」・refspec の解析の限界の延長。docs/notes/skills.md の限界に書く案を「判断が必要なこと」に書いた。文書は止まったので直していない） |
| 提案: docs/notes/skills.md の「cloudflare への通常の push は通す」が事実と合わなくなった | 見送り（手順3の文書の直しは止まる条件で行っていない） |

- 2回目（9dec5edc3f..4921e35cf0 だけ。1回目の指摘は再報告させない）。レビュー側の証跡: 37件 OK、4件の直しをそれぞれ戻すと対応する検査が落ちる、通常の流れ（取り込みだけ・ログと決定の後に取り込み・追いのログの push・cloudflare が同じ変更を持つ取り込み）は通る、S が変えたファイルを cloudflare も変えて自動マージで取り込むと止まる（取り込んだ後の中身は S で検査していないので、止めるのが正しいとの判定）、detached HEAD の `git push origin HEAD` は git 側が失敗する

| 指摘 | 扱い |
|---|---|
| 要修正: merge-base(S, origin/cloudflare) が取れない（浅いクローン・git の時間切れ）と `own` が空になり、1回目の穴がまた開く（`git clone --depth 2` で再現、PASS） | 直した（857010c033。取れなければその実行では通さない。検査 `test_merge_baseが取れなければ祖先のsuccessでは通さない`）。**2回目のレビューの後の直しなので、レビューを受けていない** |
| 提案: docstring の (b) の説明が `own` を足す前のまま | 直した（857010c033） |
| 提案: ヒアドキュメントの本文の push の行も判定する（範囲の外の既存の動き） | 見送り（1回目の同じ提案と同じ扱い） |

- 直した後の確かめ: `python3 -m unittest scripts/tests/test_git_guard.py` → 38件 OK（CheckAssetsGate は14件）。変異14件（1回目の9件に、`own` を外す・merge-base が取れないときに通す・祖先の判定を外す・HEAD/@ の読み替えを外す・`refs/heads/` を外さない、を足した）はすべて検査で落ちた。`python3 -m unittest discover -s scripts/tests` → OK (skipped=1)

### 決定の記録

- この指示の決定と、作業中の平野さんの回答（なし）を docs/decisions/automation.md に足した（未実施・未マージの旨を添えた）

## 報告

- 状態: 判断待ち / 続き: CHAT-1212-WKP-60
- ブランチ: work/1211-wkp-gate
- ログ: https://github.com/retroeater/mj/blob/work/1211-wkp-gate/docs/logs/CHAT-1211-WKP-54.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1211-wkp-gate
- 確認用URL: なし（ページは変えていない）
- マージ: 未（止まる条件に当たった）
- issue: #564（判断待ちのコメントを書いた）
- 判断が必要なこと:
  - check-assets.yml の `on.push` を外すと、既存の検査 scripts/tests/test_check_assets_scope.py の `test_push_paths_cover_test_docs`（`on.push.paths` がテストの読む docs を含むか）が落ちる。このファイルはマージの条件 (4) の範囲の外なので、外さずに止めた。次のどれにするか: (a) 範囲に scripts/tests/test_check_assets_scope.py を足す（この検査は、hook の「検査の要らないパス」が `scope.TEST_DOCS` と `.html` を含むことの検査に置き換えて、test_git_guard.py へ移す。案）、(b) この検査を消すだけ、(c) そのほか
  - 自己レビューは2回受けた。2回目で出た要修正（浅いクローンで merge-base が取れないと通す）は直した（857010c033）が、2回目の後の直しなのでレビューを受けていない。続きの指示でこの直しのレビューが要る
  - hook を通らない形・誤って止める形のうち直していないもの（`## 経過`「自己レビュー」の表）: ヒアドキュメントの本文の行頭の `git push origin X:cloudflare` も判定され、検査の無いうちは止まる（行ごとに API を引く）。`git push origin 'refs/heads/*:refs/heads/*'`・`git push --all origin` は判定に入らない。docs/notes/skills.md の限界に書く（文書の直しのときに）か、判定を直すか
  - hook（9dec5edc3f・4921e35cf0・857010c033）は作業ブランチにある。マージされるまで、ほかのセッションには効かない。このセッションの作業ツリーでは今も効いている（cloudflare への push は success が要る）
  - 使われなくなる push 向けの段・スクリプト（`on.push` を外した後。この指示では消さない）と消す案:
    - check-assets.yml の段「chat-side-operations.md の純増を確認」の `github.event.before` の分岐（`BEFORE` と全部 0 の判定）→ 手動実行の merge-base だけにする
    - check-assets.yml の段「テストを回すかを決める」と scripts/check_assets_scope.py の push の判定（`decide` の push の分岐・`changed_paths`・`test_reads`・`TEST_DOCS`）と、その検査（scripts/tests/test_check_assets_scope.py の該当分）→ 手動実行では常に回すので、段とスクリプトごと消し、テストの段の `if` を外す
    - check-assets.yml の冒頭のコメントの push の説明（「push では作業ブランチ(work/**)だけで走らせ…」「docs/ だけの push … では走らせない」）→ 手動実行の1回と hook の参照に書き換える（`on.push` を外すときに直す）
    - .github/workflows/check-wayhome.yml 103行目のコメント「テストは作業ブランチへの push の check-assets.yml で回す」→ 「マージ前の手動実行の check-assets.yml で回す」（ほかのワークフローなので範囲の外）
  - ほかのセッションでマージが止まったときの戻し方（この指示のマージの範囲。マージした後のこと）: hook が止めた理由の文のとおり `gh workflow run check-assets.yml --ref <作業ブランチ>` を1回実行して success を待ち、push し直す。API を引けないときや判定の誤りで止まり続けるときは、hook の変更を戻す（docs/notes/branch-operations.md「マージを戻すとき」で、このマージの範囲のうち .claude/hooks/mj-git-guard.py と scripts/tests/test_git_guard.py を戻す。hook は作業ツリーのファイルを毎回読むので、戻した版を取り込んだ作業ブランチではすぐ効かなくなる）。check-assets.yml の `on.push` も戻すと、push のたびの起動に戻る
- 未確認の項目:
  - `on.push` を外した後に、作業ブランチへの push で check-assets が起動しないこと（外していない）
  - 手動実行（`gh workflow run check-assets.yml --ref work/1211-wkp-gate`）の後に `--dry-run` が通ること（push の実行の success で通ることは確かめた）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 413fa8e1）: https://github.com/retroeater/mj-logs/tree/main/guide/413fa8e1

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/413fa8e1/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/413fa8e1/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/413fa8e1/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/413fa8e1/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/413fa8e1/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/413fa8e1/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/295ab2e5.md
