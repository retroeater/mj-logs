# CHAT-1212-WKP-60

- 着手日時: 2026-12-12
- 対象issue: #564
- ブランチ: work/1211-wkp-gate
- 着手時HEAD: 7a55254c5e

## 指示

【Claude作成】Claude Code 向け指示：CHAT-1211-WKP-54 の続き。落ちる検査を置き換えて check-assets の push の起動を外し、残りの手順を済ませてマージする
Chat-Ref: CHAT-1212-WKP-60
マージ: 承認済み（チャットで）
貼る時機: CHAT-1211-WKP-54 の完了または判断待ちの後（0章で、CHAT-1211-WKP-54 のログの `## 報告` の状態が「判断待ち」で、マージが「未」であることを確かめる。違えば何もせず止まる）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1211-wkp-gate を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1211-wkp-gate への push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。未マージの work/1211-wkp-gate を続けて使う（CHAT-1211-WKP-54 の実装をマージするため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。「貼る時機」の前提も確かめる。

## 目的
CHAT-1211-WKP-54（check-assets を「マージ前の手動実行の1回」に替え、mj-git-guard で success の無い cloudflare への push を止める）は、`on.push` を外すと範囲の外の検査（scripts/tests/test_check_assets_scope.py の `test_push_paths_cover_test_docs`）が落ちるため、外さずに止まった。範囲を足して残りを済ませ、マージする（#564）。

### 決定（2026-12-12、平野さん）
- 案 (a): マージの条件の範囲に scripts/tests/test_check_assets_scope.py を足す。落ちる検査は、「hook が検査を求めないパスに、テストの読む docs（`scope.TEST_DOCS` と docs/ の下の `.html`）が入っていない」ことの検査に置き換える（置き場所は test_git_guard.py でよい）
- 使われなくなる push 向けの段・スクリプト（CHAT-1211-WKP-54 の報告の一覧）は、この指示では消さない。マージの後に別の指示で消す
- 下の「止まる条件」のマージの条件 (1)〜(5) をすべて満たせばマージしてよい

### 前提（チャット側。平野さんの決定ではない）
- CHAT-1211-WKP-54 の指示文（docs/logs/CHAT-1211-WKP-54.md の `## 指示`）の「決定」「前提」「知見 → 選んだ層 → 理由」の表と手順は、下で変える点のほかはそのまま有効。済んでいない手順（`on.push` を外す、文書の直し、手順4の確かめ）をこの指示で行う
- 2回目の自己レビューの後の直し（857010c033。浅いクローンで merge-base が取れないときの扱い）はレビューを受けていない（ログの値。実物で確かめる）
- チャット側の判断（hook の限界の扱い）: 次の2つは判定を直さず、docs/notes/skills.md「git の hook（mj-git-guard）」の限界に書く
  - ヒアドキュメントの本文の行頭に `git push origin X:cloudflare` があると判定され、検査の無いうちは止まる
  - `git push --all origin` と、ワイルドカードの refspec（`refs/heads/*:refs/heads/*`）は判定に入らない

## 手順
1. #564 に着手中のコメントを書く（本文・状態・ラベルは変えない）。CHAT-1211-WKP-54 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1212-WKP-60` を足す（`## 指示` 欄は変えない）。CHAT-1211-WKP-54 のログの `## 経過` で、済んだ手順と残りを確かめる。
2. check-assets.yml の `on.push` を外し、冒頭のコメントを今の形に直す（push の説明を、手動実行の1回と hook の参照に書き換える）。落ちる検査を「決定」のとおり置き換え、置き換えた検査が、hook の「検査を求めないパス」に `docs/notes/` などを足すと落ちることを確かめる。CHAT-1211-WKP-54 の手順3の文書の直し（洗い出した箇所すべて。hook が確かめるようにした規則はガイド文から消して参照だけ残す）と、「前提」の hook の限界の2点を入れる。
3. CHAT-1211-WKP-54 の手順4の確かめのうち残り（テスト、push で check-assets が起動しないこと、手動実行の success の後に `--dry-run` の push が通ること）を行う。未レビューの差分（857010c033 と、この指示の変更）を、新しい文脈のサブエージェントにレビューさせる（1回。docs/notes/self-review.md。観点: 誤って通す場合・誤って止める場合・浅いクローン・置き換えた検査が対象を外すと落ちるか・文書と hook の食い違い）。**この指示の差分と 857010c033 に要修正が出たら、直さずに止まる。** それより前のレビュー済みの部分への指摘は、提案として報告に書き、マージは止めない。要修正が無ければマージし、マージの後、cloudflare への push で check-assets が起動していないことと Workers Builds の check-run を確かめる。

## 止まる条件
- マージの条件（1つでも満たさなければマージせずに止まる）:
  - (1) Python と node のテストがすべて通る（origin/cloudflare を取り込んだ後も）
  - (2) `git push --dry-run origin work/1211-wkp-gate:cloudflare` が、success の実行が無い状態では止まり、手動実行の success の後は通る（止まる側は CHAT-1211-WKP-54 で確かめた結果を使ってよい）
  - (3) hook のプロセスから GitHub の API を引ける（CHAT-1211-WKP-54 で確かめた結果を使ってよい）
  - (4) origin/cloudflare との差分が、.github/workflows/check-assets.yml・.claude/hooks/mj-git-guard.py・scripts/tests/test_git_guard.py・scripts/tests/test_check_assets_scope.py・洗い出した文書（CLAUDE.md・docs/handover.md・docs/notes/・docs/instruction-template.md・docs/logs/_template.md・.claude/rules/）・docs/logs/・docs/decisions/ だけ
  - (5) この指示の差分と 857010c033 に、レビューの要修正が出ない
- CHAT-1211-WKP-54 のログの状態・マージが前提と違う、#564 に他セッションの着手中コメントがある（CHAT-1211-WKP-54 の判断待ちのコメントは除く）
- `on.push` を外すと、ほかにも範囲の外の検査・スクリプトが落ちる（直さずに止まって、落ちるものの一覧を報告する）
- 手動実行の起動が 403、または failure（.claude/rules/workflows.md のとおり報告する。failure の原因がこの変更なら直して1回だけやり直してよい）
- 範囲の外（settings.json・ほかのワークフロー・scripts/ の本体）を変える必要が出た。範囲の外の食い違い（.github/workflows/check-wayhome.yml のコメントなど）は直さずに報告に書く
- ガイド4文書が check-assets.yml の警告域に入る（上限は上げない）
- 追記先の記述と矛盾していて、どちらが正か判断が要る（同じ趣旨の記述があるだけなら止めず、既存の記述を置き換え・拡張して報告に書く）
- 未マージの work/ ブランチが、変えるファイルの同じ行・関数・節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。`git branch -r --no-merged origin/cloudflare` で確かめる）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる。hook が検査の無いことを理由に止めたときは、理由の文のとおりに検査を1回実行してやり直してよい）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。「判断が必要なこと」に、使われなくなった push 向けの段・スクリプトの一覧と消す案（CHAT-1211-WKP-54 の報告の一覧を、マージした後の実物に合わせて直したもの）、ほかのセッションでマージが止まったときの戻し方を書く。`## 経過` に、置き換えた検査の中身、`--dry-run` の結果、手動実行の run の URL、マージの後の確かめを書く
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1212-WKP-60.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 0章: ログの「指示」欄の末尾は指示文の最後の行と一致。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）はすべてある
- 貼る時機の前提: origin/work/1211-wkp-gate の docs/logs/CHAT-1211-WKP-54.md の `## 報告` は「状態: 判断待ち」「マージ: 未（止まる条件に当たった）」。前提のとおり
- 同じ Chat-Ref のコミット: なし
- 作業ブランチ: ローカルの work/1211-wkp-gate は origin/work/1211-wkp-gate と同じ（7a55254c5e）。origin/cloudflare は祖先でなかったので `git merge origin/cloudflare` で取り込んだ（c85ebd91dd、衝突なし）
- #564: 他セッションの着手中コメントは無し（最後は CHAT-1211-WKP-54 の判断待ち 7637908761）。着手中コメント: https://github.com/retroeater/mj/issues/564#issuecomment-7638803747
- CHAT-1211-WKP-54 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1212-WKP-60` を足した（753bdd6978。`## 指示` 欄が変わらないことを diff で確かめた）
- CHAT-1211-WKP-54 の `## 経過` で済んだ手順: hook と検査（9dec5edc3f・4921e35cf0・857010c033）、洗い出しの一覧、`--dry-run` の止まる側（hook のプロセスから API を引けた）、自己レビュー2回。残り: `on.push` を外す、文書の直し、手動実行の後の `--dry-run`、push で起動しないことの確かめ、857010c033 のレビュー、マージ。857010c033 は2回目のレビュー（9dec5edc3f..4921e35cf0）の後のコミットで、レビューを受けていないことを `git log` で確かめた
- 未マージの work/ ブランチ: 変えるファイルに触れるのは origin/work/1103-ryo5・origin/work/1211-wkp-gsc の docs/notes/github-actions.md だけ（fetch-x-posts.yml の行・run-monthly の行など。この指示で変える check-assets の行・共通の部品・Dependabot・使用量の節とは別の箇所）

### check-assets.yml と置き換えた検査（手順2）

- check-assets.yml: `on.push`（`work/**`・paths）を外し、`on: workflow_dispatch:` だけにした。冒頭のコメントの push の段落を「マージの前に作業ブランチで手動実行を1回。push では走らせない。success の無いコミットの cloudflare への push は hook が止める（検査の要らない docs だけの差は通す）。手順は branch-operations.md、判定と通らない経路は skills.md。hook を通らない push は止まらない」に書き換え、先頭の「止めたい場合はゲートが別途必要(#170で検討中)」を hook の参照に直した。push 向けの段（純増の比較元の before・テストを回すかの判定）は消していない（決定のとおり）
- `on.push` を外した後の `python3 -m unittest discover -s scripts/tests`: 落ちたのは `test_check_assets_scope.CheckAssetsWorkflowTest.test_push_paths_cover_test_docs` の1件だけ（`Ran 3189 tests` `FAILED (errors=1, skipped=1)`）。ほかに範囲の外で落ちる検査・スクリプトは無い
- 置き換え: scripts/tests/test_check_assets_scope.py から `test_push_paths_cover_test_docs` を消し、scripts/tests/test_git_guard.py に `CheckAssetsGate.test_テストの読むdocsは検査を求める` を足した。中身: `check_assets_scope.TEST_DOCS` の各項（`docs/handover.md`、`docs/notes/` は `docs/notes/x.md`）と `docs/x/y` + `TEST_DOCS_SUFFIX`（.html）が hook の `check_triggering` で真（検査を求める）、`docs/logs/CHAT-x.md`・`docs/decisions/automation.md` が偽。`re` はほかの検査が使うので import は残した
- 変異の確かめ（scratchpad に hook と検査を写し、1つずつ変えて流した）: `CHECK_DOCS` から handover.md を外す → 置き換えた検査が FAIL（ほかに1件 ERROR）／`.html` を外す → 同じ／`docs/notes/` を検査の要らない側にする → 同じ／`docs/logs` を検査の要る側にする → 置き換えた検査ほか6件が FAIL
- コミット: 1bafd12177（check-assets.yml・test_check_assets_scope.py・test_git_guard.py）

### 文書の直し（CHAT-1211-WKP-54 の手順3）

CHAT-1211-WKP-54 の洗い出しの一覧のうち、push での起動に依る箇所をすべて直した（1467061189）:

| 箇所 | 直した内容 |
|---|---|
| CLAUDE.md「判断・作業の原則」のテストの行 | 「`workers/`を変えた作業ブランチへの push」→「`workers/`を変えた作業ブランチのマージ前の手動実行」 |
| docs/notes/branch-operations.md「マージするとき」 | 「検査の結果を見る」の項（push の paths・check-run の付き方・走っていないときの手元のテスト・止める仕組みは無い）を、「作業ブランチで1回手動実行し success を待つ。失敗ならマージしない。success の無い push は hook が止め、通す場合と判定は skills.md」に置き換えた（hook が確かめる部分は参照だけ） |
| docs/notes/skills.md「git の hook（mj-git-guard）」 | deny の表に検査の success の行（通す (a)(b)(c)・検査の要らないパス・API 2回まで・止める場合・理由の文）を足した。「それ以外（cloudflare への通常の push …）は通す」を「検査の success のある cloudflare への push」に直した。試験の説明に検査の success の判定を足した。限界に、git を使わない更新・bot の push、`git push --all`・ワイルドカードの refspec、ヒアドキュメントの本文の行頭の push（前提のチャット側の判断の2点）、`git -C`・`cd` の先、手元の origin/cloudflare と同じコマンドの fetch、ほかのセッションの古い hook を足した |
| docs/notes/skills.md の `.claude/` の項 | 「`.claude/` の変更を含む作業ブランチへの push では check-assets が走る（`paths: '**'`）」→「`.claude/` を変えたブランチもマージ前の手動実行が要る（hook の検査の要らないパスに入らない）」 |
| docs/notes/github-actions.md「ワークフローの一覧」の check-assets.yml の行 | 起動を「手動実行だけ（マージの前に作業ブランチで1回。push では走らない。hook が止める）」に、純増の比較元を merge-base だけに、テストの段の説明を「手動実行では常に回す。check_assets_scope.py は使われない」に直した |
| docs/notes/github-actions.md「共通の部品」の upsert-issue の項 | 「作業ブランチへの push で回す」→「マージ前の手動実行で回す」 |
| docs/notes/github-actions.md「Dependabot」 | 「`work/**` の push だけで動く」→「手動実行だけで動く」 |
| docs/notes/github-actions.md「Actions の使用量」 | 2026-12 の check-assets の見込み（12/1〜10 の push 940回、今のままなら月 約3,800分、マージ前の1回で月 約900分、減り 約2,900分。WKP-52 の A-5 の見積もり）を足した |
| docs/notes/security.md の検査の表（Worker のテスト） | 「workers/ を変えた作業ブランチの check-assets」→「workers/ を変えた作業ブランチのマージ前の check-assets（手動実行）」 |
| docs/notes/cloudflare.md「`.github/workflows/check-assets.yml`（旧 deploy.yml）」 | 「止めたい場合はゲート（#170）が必要」→「Claude Code のセッションの cloudflare への push は success が無ければ hook が止める。hook を通らない経路は止まらない（skills.md）」 |

- 範囲の外で直していないもの: .github/workflows/check-wayhome.yml 103行目のコメント「テストは作業ブランチへの push の check-assets.yml で回す」（ほかのワークフロー）
- 直した後の取り残しの確かめ: `grep -rn -E '止める仕組みは無い|作業ブランチへの push.*check-assets|check-assets.*作業ブランチへの push|on\.push\.paths|work/\*\*.*check-assets'` の当たりは、hook の「もとの on.push.paths」の説明2か所・check-wayhome.yml・regenerate-page の all の行（別の論点）だけ
- ガイド4文書の大きさ: CLAUDE.md 21528・handover.md 22120・chat-side-operations.md 23547・instruction-template.md 11837・rules 合計 3409 bytes。どれも警告域より下（手動実行のログの「ガイド文書のサイズを確認」と同じ値）

### 確かめ（手順3）

- テスト: `python3 -m unittest discover -s scripts/tests` → OK (skipped=1)。node（共通の部品・worker-tests・scripts/tests/js）→ pass 132・fail 0
- push で起動しないこと: 1467061189 を作業ブランチへ push した後、100秒待って `actions/workflows/check-assets.yml/runs?branch=work/1211-wkp-gate` の最新は 857010c033 の push の実行（2026-12-11T22:58:41Z）のまま。`actions/runs?head_sha=1467061189` は0件
- `--dry-run`（手動実行の前、1467061189）: hook が止めた。理由「cloudflare へ送るコミット 1467061189 に検査（check-assets.yml）の success の実行が無い（そのコミットの実行: 実行が無い）。…直し方: `gh workflow run check-assets.yml --ref work/1211-wkp-gate` …」（祖先の 857010c033 には success があるが、その後に check-assets.yml・検査を変えているので (b) で通らない）
- 手動実行: `gh workflow run check-assets.yml --ref work/1211-wkp-gate` → https://github.com/retroeater/mj/actions/runs/48899733440 （head 1467061189、success、ジョブ check 39秒。全段 success、Worker のテストは workers/ を変えていないので skipped）
- `--dry-run`（success の後、同じ 1467061189）: hook は通した（git が動き、cloudflare が先へ進んでいたため `non-fast-forward` で拒否。マージの前に取り込む）

### 自己レビュー（新しい文脈のサブエージェント、1回）

- 対象: 857010c033（hook・検査）と、取り込みの後の c85ebd91dd..1467061189（ワークフロー・検査・文書）。観点: 誤って通す場合・誤って止める場合・浅いクローン・置き換えた検査が対象を外すと落ちるか・文書と hook の食い違い・ワークフローの形
- レビュー側の証跡: `python3 -m unittest scripts/tests/test_git_guard.py scripts/tests/test_check_assets_scope.py` → 51件 OK、全件 3189件 OK（skipped=1）。hook を `857010c033^` の版に戻すと `test_merge_baseが取れなければ祖先のsuccessでは通さない` が ERROR（修正前を検出できる）。`--depth 2` の本物の浅いクローンで、S は祖先なのに merge-base が取れない状態を作り、今の hook は止め、`git fetch --unshallow` の後は通した。置き換えた検査は `docs/notes/`・handover.md・`.html` を1つずつ外すと3通りとも FAIL。`yaml.safe_load` で `on` は `{'workflow_dispatch': None}` だけ。`workflow_run` で check-assets に依るワークフローは無い
- 結果: **要修正なし**。提案6件（docs/notes/self-review.md「差分の自己レビュー」の「要修正が無ければマージへ進む。書き方の提案は直さず issue に移す」のとおり、直さずに #564 のコメントと `## 報告` に移した）:

| 指摘 | 扱い |
|---|---|
| 提案: docs/notes/self-review.md の観点の項に「作業ブランチへの push のテスト〈check-assets.yml〉は bot の再生成のコミットでは走らない」が残る（push では走らなくなった。検査の後の bot の再生成のコミットは hook が (b) で止め、手動実行のやり直しを求める） | 見送り（#564 にコメント。手順1の洗い出しの grep の語に当たらず漏れた） |
| 提案: github-actions.md の check-assets の行の「check_assets_scope.py は使われない」は正確でない（段は毎回動き、`TEST_DOCS` は置き換えた検査が import している） | 見送り（#564 にコメント。push 向けの段を消す指示で、`TEST_DOCS` の移し先と一緒に直す） |
| 提案: merge-base が取れずに止めたときの理由の文が浅いクローンを示さない（`git fetch --unshallow` で済む場合も手動実行し直すことになる） | 見送り（#564 にコメント） |
| 提案: 「マージを戻すとき」の revert にも手動実行が要り、検査が落ちると戻しも止まる。その場合の扱いを1行足す | 見送り（#564 にコメント。`## 報告` の戻し方にも書いた） |
| 提案: hook の定数のコメント「サイズを見る3文書」（`CHECK_DOCS` は2件）と「もとの on.push.paths と同じ」が古い | 見送り（#564 にコメント） |
| 提案: branch-operations.md「マージするとき」に、手動実行の前に作業ブランチへ push しておくことを書く（手動実行は GitHub 上の先頭で走る） | 見送り（#564 にコメント） |

### マージ

- 決定（この指示の決定とチャット側の判断、作業中の回答なし）を docs/decisions/automation.md に足した（マージより前のコミット）
- `git fetch origin cloudflare` の後、`git merge origin/cloudflare`（3d701e32a8、衝突なし）。取り込んだ後のテスト: `python3 -m unittest discover -s scripts/tests` → OK (skipped=1)、node → pass 133・fail 0
- 差分の範囲（`git diff --no-renames --name-only origin/cloudflare...HEAD`）: .claude/hooks/mj-git-guard.py・.github/workflows/check-assets.yml・CLAUDE.md・docs/decisions/automation.md・docs/logs/CHAT-1211-WKP-54.md・docs/logs/CHAT-1212-WKP-60.md・docs/notes/{branch-operations,cloudflare,github-actions,security,skills}.md・scripts/tests/test_check_assets_scope.py・scripts/tests/test_git_guard.py。マージの条件 (4) の範囲のとおり
- マージの条件: (1) テストは取り込みの後も通る／(2) `--dry-run` は手動実行の前に止まり、success の後に通った（上の「確かめ」）／(3) hook のプロセスから API を引けた（CHAT-1211-WKP-54 と、この指示の `--dry-run` の理由が「実行が無い」）／(4) 上のとおり／(5) 要修正なし
- push の直前に再 fetch し、`git merge-base --is-ancestor origin/cloudflare HEAD` が真 → `git push origin work/1211-wkp-gate:cloudflare` → `6aea7994c2..3d701e32a8  work/1211-wkp-gate -> cloudflare`。hook は通した（手動実行の success の 1467061189 が祖先で、その後の作業ブランチ自身の変更はログと決定だけのため (b)）
- マージの後の確かめ:
  - 3d701e32a8 の Actions の実行（`actions/runs?head_sha=`）は「本番ビルド失敗の検知」（check_run、skipped）だけ。check-assets は起動していない
  - check-run「Workers Builds: mj」は completed・success（check-run の成功で、本番の見え方はセッションからは確かめていない）

### 報告から移した項目（CHAT-1221-ACF-61）

- 判断が必要なこと:
  - 使われなくなった push 向けの段・スクリプト（マージした後の実物）と消す案（別の指示で消す決定のとおり、消していない）:
    - check-assets.yml の段「chat-side-operations.md の純増を確認」の `BEFORE: ${{ github.event.before }}` と、before を比較元にする分岐（全部 0 の判定を含む）→ merge-base だけにする
    - check-assets.yml の段「テストを回すかを決める」（`id: scope`、`--event "$EVENT"`）と、テストの3段（共通の部品のテスト・Python の依存をインストール・Python のテスト）の `if: steps.scope.outputs.tests == 'true'` → 段と `if` を消す
    - scripts/check_assets_scope.py の push の判定（`decide` の push の分岐・`changed_paths`・`test_reads`・`SHOW_PATHS`・`main`）と scripts/tests/test_check_assets_scope.py の該当の検査 → 消す。ただし `TEST_DOCS`・`TEST_DOCS_SUFFIX` は置き換えた検査（test_git_guard.py `test_テストの読むdocsは検査を求める`）と test_check_assets_scope.py の「テストが読む docs は TEST_DOCS に入っている」検査が使うので、移し先を決めてから消す
    - チェックアウトの段のコメント「比較元のコミット(before・merge-base)」の before の部分
    - docs/notes/github-actions.md の check-assets の行の「check_assets_scope.py は使われない」（レビューの提案のとおり、段は毎回動く。段を消すときに直す）
    - 範囲の外で直していない: .github/workflows/check-wayhome.yml 103行目のコメント「テストは作業ブランチへの push の check-assets.yml で回す」
  - ほかのセッションでマージが止まったときの戻し方: hook が止めた理由の文のとおり、作業ブランチを push してから `gh workflow run check-assets.yml --ref <作業ブランチ>` を1回実行し、success を待って push し直す。浅いクローンで merge-base が取れずに止まるときは、`git fetch --unshallow origin` の後にやり直す（docs/notes/cloud-sessions.md「作業ブランチの用意」の最初の手順）。API を引けない・判定の誤りで止まり続けるときは、hook を戻す: docs/notes/branch-operations.md「マージを戻すとき」の手順で、このマージの範囲 6aea7994c2..3d701e32a8 のうち .claude/hooks/mj-git-guard.py と scripts/tests/test_git_guard.py を戻す（hook は作業ツリーのファイルを毎回読むので、戻した版を取り込んだ作業ブランチで効かなくなる）。ただし戻しの push にも hook がかかるので、戻しのコミットで手動実行が要る（検査が cloudflare 側の要因で落ちて戻しも止まるときは、平野さんに判断を伺う）。check-assets.yml の `on:` に push を戻すと、push のたびの起動に戻る
  - レビューの提案6件（`## 経過`「自己レビュー」の表。#564 にコメントした）: self-review.md の古い記述、github-actions.md の「使われない」、merge-base が取れないときの理由の文、revert にも手動実行が要ることの記述、hook の定数のコメント、手動実行の前に push しておくことの記述

## 報告

- 状態: 完了
- ブランチ: work/1211-wkp-gate
- ログ: https://github.com/retroeater/mj/blob/work/1211-wkp-gate/docs/logs/CHAT-1212-WKP-60.md
- 比較URL: https://github.com/retroeater/mj/compare/6aea7994c2...3d701e32a8
- 確認用URL: なし（ページは変えていない）
- マージ: 済（6aea7994c2..3d701e32a8。CHAT-1211-WKP-54 の hook と検査を含む）
- issue: #564（完了のコメントに、レビューの提案6件を移した）
- 判断が必要なこと: なし
- 未確認の項目:
  - 本番の見え方（check-run「Workers Builds: mj」は success。ページは変えていない）
  - ほかのセッションの作業ブランチが cloudflare を取り込んだ後、hook の判定で誤って止まる・通る例が無いか（このセッションの流れでは、止まる側・通る側とも意図どおりだった）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj ac3ea45f）: https://github.com/retroeater/mj-logs/tree/main/guide/ac3ea45f

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/2e6591c0.md
