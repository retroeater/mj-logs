# CHAT-1212-WKP-62

- 着手日時: 2026-12-12
- 対象issue: #564
- ブランチ: work/1212-wkp-scope
- 着手時HEAD: 8ae581e320

## 指示

【Claude作成】Claude Code 向け指示：check-assets の push 向けの段とスクリプトを消し、CHAT-1212-WKP-60 のレビューの提案を直す
Chat-Ref: CHAT-1212-WKP-62
マージ: 承認済み（チャットで）
貼る時機: いつでも（0章で、origin/cloudflare の .github/workflows/check-assets.yml の起動が `workflow_dispatch` だけであることを確かめる。push が残っていれば何もせず止まる）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1212-wkp-scope を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1212-wkp-scope の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1212-wkp-scope を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。「貼る時機」の前提も確かめる。

## 目的
CHAT-1212-WKP-60 で check-assets.yml の起動を手動実行だけにした。push のときだけ意味のあった段・スクリプト・検査が使われないまま残っているので消す。あわせて、同じ指示のレビューの提案6件と、範囲の外で残した古いコメントを直す（#564）。動きは変えない。

### 決定（2026-12-12、平野さん）
- 使われなくなった push 向けの段・スクリプトを消す（CHAT-1211-WKP-54 の続きで「マージの後に別の指示で消す」と決めた分）
- CHAT-1212-WKP-60 のレビューの提案6件を直す
- .github/workflows/check-wayhome.yml の古いコメント1行を直す
- 下の「止まる条件」のマージの条件 (1)〜(5) をすべて満たせばマージしてよい

### 前提（チャット側。平野さんの決定ではない）
- 消すものと直すものの一覧は、CHAT-1212-WKP-60 のログ（docs/logs/CHAT-1212-WKP-60.md）の `## 報告`「判断が必要なこと」の1点目・3点目と、`## 経過`「自己レビュー」の表に従う（一覧はログの値。実物で確かめ、マージの後に増減があれば実物に合わせてログに書く）
- チャット側の案（実物に合わせて変えてよい。変えたらログに書く）:
  - check-assets.yml: 段「テストを回すかを決める」と、テストの3段の `if: steps.scope.outputs.tests == 'true'` を消す（手動実行では常に回る）。段「chat-side-operations.md の純増を確認」は比較元を merge-base だけにし、`github.event.before` の分岐を消す。チェックアウトの段と冒頭のコメントの before・push の記述を直す
  - scripts/check_assets_scope.py: push の判定（`decide`・`changed_paths`・`test_reads`・`SHOW_PATHS`・`main`）を消す。`TEST_DOCS`・`TEST_DOCS_SUFFIX` は、置き換えた検査（scripts/tests/test_git_guard.py）と「テストが読む docs は TEST_DOCS に入っている」検査が使うので、移し先を決めてから消す。移し先は、hook の「検査を求めないパス」の定義と突き合わせやすい場所にし、定数だけのために新しい層を作らない（スクリプトのファイルを残して定数だけにする形でもよい。選んだ形と理由をログに書く）
  - レビューの提案6件: docs/notes/self-review.md の古い記述、docs/notes/github-actions.md の「check_assets_scope.py は使われない」、hook が merge-base を取れないときの理由の文、revert にも手動実行が要ることの記述、hook の定数のコメント、手動実行の前に push しておくことの記述
- 文書の直しは、古い記述の置き換えで、規則は足さない・変えない（ガイド文に新しい規則が要ると分かったら、足さずに報告に書く）

## 手順
1. 同じ論点の open issue を検索し（クローズ済みも含めて確認）、あれば止まって報告する。#564 に着手中のコメントを書く（本文・状態・ラベルは変えない）。.claude/rules/workflows.md を読む。消す対象を参照する箇所を、ワークフロー・.github/actions/・scripts/・scripts/tests/・.claude/・CLAUDE.md・docs/handover.md・docs/notes/・docs/instruction-template.md・docs/logs/_template.md のすべてで洗い出し、一覧をログに書く。
2. 消す・直す（「前提」の案のとおり）。消した判定の検査は消し、`TEST_DOCS` を使う検査は移し先に合わせて残す。残した検査が、対象（hook の「検査を求めないパス」に docs/notes/ を足す、など）を外すと落ちることを確かめる。hook は、理由の文とコメントだけを変え、判定は変えない。
3. 確かめてマージする。`python3 -m unittest discover -s scripts/tests` と node のテスト。作業ブランチへ push し、`gh workflow run check-assets.yml --ref work/1212-wkp-scope` を1回実行して success を待つ。実行のログで、テストの3段が動いたこと、純増の確認の段が merge-base を比較元にしたことを確かめる。差分を新しい文脈のサブエージェントにレビューさせる（docs/notes/self-review.md。観点: 消した判定を参照する箇所が残っていないか・hook の判定が変わっていないか・文書と実物の食い違い）。条件を満たせば、その時点の CLAUDE.md・docs/notes/branch-operations.md の手順でマージする。

## 止まる条件
- マージの条件（1つでも満たさなければマージせずに止まる）:
  - (1) Python と node のテストがすべて通り、消した判定・段を参照する箇所が残らない（手順1の洗い出しと照らす）
  - (2) 作業ブランチでの check-assets の手動実行が success で、テストの段が動いている
  - (3) hook の判定（通す場合・止める場合）が変わらない（scripts/tests/test_git_guard.py の判定の検査を変えずに通る。変えてよいのは理由の文を見る検査だけ）
  - (4) origin/cloudflare との差分が、.github/workflows/check-assets.yml・scripts/check_assets_scope.py・scripts/tests/test_check_assets_scope.py・.claude/hooks/mj-git-guard.py・scripts/tests/test_git_guard.py・.github/workflows/check-wayhome.yml（コメントの1行だけ）・手順1で洗い出した文書・docs/logs/・docs/decisions/ だけ（定数の移し先に新しいファイルが要るときは、その1ファイルを含めてよい）
  - (5) 自己レビューで、直していない要修正が残らない（往復は2回まで。2回目の後に直したら、マージせずに止まる）
- 同じ論点の open issue がある、#564 に他セッションの着手中コメントがある
- 消す対象が、手動実行でも使われている・ほかのワークフローやスクリプトから使われている（消さずに止まって報告する）
- 純増の確認の段の比較元を merge-base だけにすると、手動実行で今と違う結果になる
- 手動実行の起動が 403、または failure（.claude/rules/workflows.md のとおり報告する。failure の原因がこの変更なら直して1回だけやり直してよい）
- 範囲の外を変える必要が出た（直さずに報告に書く）
- ガイド4文書が check-assets.yml の警告域に入る（上限は上げない）
- 追記先の記述と矛盾していて、どちらが正か判断が要る（同じ趣旨の記述があるだけなら止めず、既存の記述を置き換え・拡張して報告に書く）
- 未マージの work/ ブランチが、変えるファイルの同じ行・関数・節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。`git branch -r --no-merged origin/cloudflare` で確かめる）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる。hook が検査の無いことを理由に止めたときは、理由の文のとおりに検査を1回実行してやり直してよい）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。`## 経過` に、消したもの・直したものの一覧、定数の移し先と理由、手動実行の run の URL と所要（テストの段を含む）を書く
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1212-WKP-62.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 0章: ログの「指示」欄の末尾は指示文の最後の行（「不明な点があれば、…この行が指示文の最後の行です。」）と一致。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）はすべてある
- 貼る時機の前提: origin/cloudflare（8ae581e320）の .github/workflows/check-assets.yml の `on:` は `workflow_dispatch:` だけ。前提のとおり
- 同じ Chat-Ref のコミット: なし（`git log --all --grep`）
- 作業ブランチ: work/1212-wkp-scope はローカル・リモートとも無かったので `git checkout -b work/1212-wkp-scope origin/cloudflare`
- issue: `search/issues` で「check_assets_scope」「check-assets push」「check-assets 手動」を検索。同じ論点の open issue は無い（#170〈ゲートの検討〉・#564 は別の論点・親）。#564 に他セッションの着手中コメントは無い（最後は CHAT-1212-WKP-61 の完了）。着手中コメント: https://github.com/retroeater/mj/issues/564#issuecomment-7642874177
- .claude/rules/workflows.md を読んだ（check-assets.yml を変えるので、マージ前に作業ブランチで手動実行する）
- 未マージの work/ ブランチ: 変えるファイルに触れるのは origin/work/1103-ryo5 の docs/notes/github-actions.md だけ（fetch-x-posts.yml の行。この指示で変える check-assets.yml の行とは別の行）

### 手順1: 消す対象を参照する箇所（洗い出し）

`grep -rn -E 'check_assets_scope|steps\.scope|TEST_DOCS|test_reads|SHOW_PATHS|テストを回すかを決める|event\.before|BEFORE: |before・merge-base|on\.push'` を .github/（ワークフロー・actions）・scripts/・scripts/tests/・.claude/・CLAUDE.md・docs/handover.md・docs/notes/・docs/instruction-template.md・docs/logs/_template.md にかけた結果（関数名の一部に当たっただけのもの〈`test_reads_*` のテスト名など〉と、別のワークフローの `github.event.before`〈regenerate-page.yml・regenerate-sitemap.yml・sync_logs.py。push で起動する別の本〉は除いた）:

| 箇所 | 中身 | 扱い |
|---|---|---|
| .github/workflows/check-assets.yml 44〜45行 | チェックアウトのコメント「比較元のコミット(before・merge-base)」「テストを回すかを決める」 | 直す |
| 同 151〜183行 | 純増の段の `BEFORE: ${{ github.event.before }}`・ZERO・before の分岐・コメント・「before=」の出力 | merge-base だけにする |
| 同 192〜198行 | 段「テストを回すかを決める」（`id: scope`、`check_assets_scope.py --event`） | 消す |
| 同 202・208・213行 | テストの3段の `if: ${{ steps.scope.outputs.tests == 'true' }}` | 消す |
| scripts/check_assets_scope.py | `decide`・`changed_paths`・`test_reads`・`SHOW_PATHS`・`main`・`TEST_DOCS`・`TEST_DOCS_SUFFIX` | 消す（定数は移す） |
| scripts/tests/test_check_assets_scope.py | `TestReadsTest`（test_paths・test_decide・TEST_DOCS の網羅）・`ChangedPathsTest`・`CheckAssetsWorkflowTest.test_tests_follow_scope`・`TESTS_IF` | 判定の検査は消し、TEST_DOCS の網羅は移す |
| scripts/tests/test_git_guard.py 18行・499〜509行 | `import check_assets_scope as scope`、`test_テストの読むdocsは検査を求める` の `scope.TEST_DOCS`・`scope.TEST_DOCS_SUFFIX` | 移し先に合わせる |
| .claude/hooks/mj-git-guard.py 25・126行 | 定数・関数のコメント「サイズを見る3文書」「もとの on.push.paths と同じ」 | コメントを直す（レビューの提案） |
| docs/notes/github-actions.md 28行（check-assets.yml の行） | 「push のときだけ差分で回すかを決める `scripts/check_assets_scope.py`〈CHAT-1211-WKP-47〉は、push で起動しなくなって使われない」 | 直す（レビューの提案） |
| docs/notes/self-review.md 29行 | 「作業ブランチへの push のテスト〈check-assets.yml〉は bot の再生成のコミットでは走らない」 | 直す（レビューの提案） |
| docs/notes/branch-operations.md「マージするとき」129〜130行 | 手動実行の前に作業ブランチを push しておくことが書いていない | 直す（レビューの提案） |
| docs/notes/branch-operations.md「マージを戻すとき」3 | 戻しのコミットにも検査の手動実行が要ることが書いていない | 直す（レビューの提案） |
| .github/workflows/check-wayhome.yml 103行 | 「テストは作業ブランチへの push の check-assets.yml で回す」 | 直す（決定） |

- 当たりの無かった所: .github/actions/、CLAUDE.md、docs/handover.md、docs/instruction-template.md、docs/logs/_template.md、.claude/rules/、.claude/settings.json（check_assets_scope・steps.scope・TEST_DOCS への参照なし）。ほかのワークフロー・スクリプトから check_assets_scope.py を使う所は無い（`scripts/run_tests_parallel.py` も参照しない）
- 純増の段の比較元: 手動実行（workflow_dispatch）では `github.event.before` が空なので、今も merge-base を使っている。merge-base だけにしても手動実行の結果は変わらない
- レビューの提案6件のうち「merge-base が取れないときの理由の文」は hook の本体（理由の文）を直す

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj def87adf）: https://github.com/retroeater/mj-logs/tree/main/guide/def87adf

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/def87adf/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/def87adf/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/def87adf/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/def87adf/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/def87adf/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/def87adf/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/b0723ef8.md
