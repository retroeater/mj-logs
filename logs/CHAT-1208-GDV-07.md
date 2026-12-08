# CHAT-1208-GDV-07

- 着手日時: 2026-12-08
- 対象issue: #301
- ブランチ: work/1208-gdv-rules
- 着手時HEAD: 0880b75513（fb34f58bfe に origin/cloudflare 1ec67248d9 を取り込んだもの）

## 指示

【Claude作成】Claude Code 向け指示：パスで絞る rule の1段目（workflows・guide-docs の2本）を入れ、mj-logs への写しと容量の検査に rules を足す（マージしない）
Chat-Ref: CHAT-1208-GDV-07
マージ: 判断待ちで止まる
貼る時機: CHAT-1208-GDV-06 の完了または判断待ちの後（docs/notes/skills.md を両方が変えるため。GDV-06 の結果そのものは使わない）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1208-gdv-rules の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。未マージの work/1208-gdv-rules を続けて使う（CHAT-1208-GDV-05 で置いた rule の続きのため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1208-GDV-05 で、クラウドセッションでもパスで絞る rule（`.claude/rules/`）が読み込まれることが確かめられた。#301（要る場面でだけ読み込まれる形に切り出す）の1段目として、影響の小さい2本（ワークフローを変えるとき・ガイド文書を直すとき）を rule に移し、チャット側が rule を読めるようにする仕組み（mj-logs への写し）と容量の検査を足す。判断待ちで止まり、チャット側が差分を読んでからマージの指示を出す。

### 決定（2026-12-08、平野さん）
- rule への移行は2段に分ける（案A）。1段目は workflows と guide-docs の2本と、mj-logs への写し・容量の検査・文書への記録。判断待ちで止め、差分を読んでからマージする。新しいセッションで「起動時から置いてある rule」が読み込まれることを確かめた後、2段目で code と site-files を移す（4本を一度に移す案B、移さない案C は採らない）

### 前提（チャット側。平野さんの決定ではない）
- GDV-05 の結果（logs/CHAT-1208-GDV-05.md の `## 報告`）: Claude Code 2.1.339 のクラウドセッションで、`.claude/rules/workflows.md`（`paths: .github/workflows/**`）が、当たるファイルの Read の直後に読み込まれた。未確認は、起動時から置いてある rule の動き・Bash の `cat` での読み込み・圧縮の後の読み込み直し
- rule は当たるファイルを読んだ直後に現れる。ファイルを開いてから直す場面の規則は移せるが、コマンドを打つ場面・新しいファイルを作る場面の規則は現れるのが遅れるので移さない
- 移すもの（チャット側の案。規則の意味は変えず、文は今の文をそのまま移す。実物と食い違えば実物に合わせ、対応表に書く）:
  - `.claude/rules/workflows.md`（作成済み。`paths: .github/workflows/**`）: CLAUDE.md「ブランチ運用」の `.github/workflows/` の項と、docs/notes/github-actions.md「ワークフローを変更したとき」の本文。移した元は、見出しを残して rule への参照の1行にする（見出しはほかの文書・スクリプトが名指ししている。`git grep "ワークフローを変更したとき"` で参照を洗い、参照が切れないことを確かめる）。新しいワークフローのファイルを作る場面では rule が遅れるので、CLAUDE.md「ブランチ運用」には「`.github/workflows/` を追加・変更するときの規則は `.claude/rules/workflows.md`（ワークフローのファイルを開くと読み込まれる。新しく作るときは先に読む）」の趣旨の1行を残す
  - `.claude/rules/guide-docs.md`（新規。`paths:` は `CLAUDE.md`・`docs/handover.md`・`docs/notes/chat-side-operations.md`・`docs/instruction-template.md`）: CLAUDE.md「CLAUDE.md / handover.md の更新ルール」のうち、最初の項（ページの移行・追加・削除のときの `static-generation.md`・`llms.txt` の更新、新しいページは未公開で入れる、ページを列挙しない）を除く全部。CLAUDE.md の節には、見出し・最初の項・rule への参照の1行を残す（見出しは check-assets.yml・docs/handover.md・docs/notes/chat-side-operations.md・docs/notes/branch-operations.md が名指ししている。チャット側が `git grep "更新ルール"` で見た）
- チャット側は mj-logs の `guide/<SHA>/` でガイドを読む。`scripts/sync_guides.py` の `ALLOWED_PATTERNS`（19〜24行目あたり。CLAUDE.md・docs/handover.md・docs/instruction-template.md・docs/new-page-checklist.md・docs/logs/_template.md・docs/notes/*.md・docs/decisions/*.md）に `.claude/rules/*.md` が無いので、今のままでは rule がチャット側から読めない。`.claude/rules/[^/]+\.md` を足す（鍵の走査など今の仕組みはそのまま通す。`scripts/tests/test_sync_guides.py` を合わせる）
- 容量の検査（`.github/workflows/check-assets.yml`「ガイド文書のサイズを確認」の段。4文書をファイルごとに `wc -c` で見ている）に、`.claude/rules/*.md` の合計を足す。値はチャット側の案で、合計の警告域 8,192・上限 10,240 バイト（1段目の実測と2段目の見込み〈code 約1.6KB・site-files 約0.9KB〉を経過に書き、値が合わなければ案を「判断が必要なこと」に書く。値は平野さんがマージの前に決める）。CLAUDE.md の上限・警告域はこの指示では変えない（2段目の後に見直す）
- check-assets.yml を呼ぶのは、作業ブランチへの push（docs/ だけの push では走らない）と手動実行（要確認。`git grep check-assets -- .github workers` では、ほかのワークフローからの `uses:` は見当たらなかった）。呼ばれ方ごとの振る舞いは今のまま（足すのは rules の合計の1行の検査だけ）
- 文書への記録（チャット側の案）:
  - docs/notes/skills.md に「rules（.claude/rules/）」の節を足す: 何か・読み込まれる時機・GDV-05 で確かめたことと未確認の点・rule を足すときの決まり（ファイルを開いてから直す場面の規則だけ／元の文書には見出しと参照を残す／合計の上限）・一覧（rule・paths・移した元）
  - docs/notes/chat-side-operations.md「場面ごとに読む文書」の表に1行: ガイド4文書を直す指示・ワークフローを変える指示を書く前に、mj-logs の `guide/<SHA>/.claude/rules/` の当たる rule を読む（文面は表のほかの行に合わせる。この文書の冒頭の「純増したら同じ量を移す」に従う）
  - docs/handover.md の3章「skill と hook」の1行に rules を足す（work/1205-top が変える行〈「最終更新」の #101 の行・2章の系統の行・4章の「新サイトの第一弾」の段落・6章の top-page.md の行〉は中身を変えない）
- 規則を足す指示ではなく置き場所を変える指示だが、ガイド文書に rule への参照を足すので表を付ける:

  | 知見 | 選んだ層 | 理由 |
  | --- | --- | --- |
  | 特定のファイルを触るときにしか要らない規則が CLAUDE.md に常時読み込まれ、docs/notes を読むかどうかはセッション任せ（#301）。GDV-05 で、パスで絞る rule がクラウドセッションで読み込まれると確かめられた | パスで絞る rule（`.claude/rules/`）。元の文書には見出しと参照だけ残す | 計算的センサー: 「直す前に規則を読んだか」は hook・テストで見分けにくい。推論的センサー: 自己レビューは差分を見るが、着手時に読むべきものは拾えない。rule は当たるファイルを開くと機械的に読み込まれるので読み忘れが無くなる。影響の小さい2本から入れ、起動時の動きを次のセッションで確かめる |

- 変える範囲: `.claude/rules/`・CLAUDE.md・docs/handover.md・docs/notes/・docs/instruction-template.md・docs/logs/_template.md・`scripts/sync_guides.py`・`scripts/tests/test_sync_guides.py`・`.github/workflows/check-assets.yml`・docs/decisions/・docs/logs/（ほかに rules を写し・検査の対象に足すのに要る箇所があれば、その箇所も。範囲に挙げていない文書の参照の直しは docs/notes/ の内なら直してよい）

## 手順
1. docs/logs/CHAT-1208-GDV-05.md の `## 報告` の状態の末尾に ` / 続き: CHAT-1208-GDV-07` を足す。#301 に着手中のコメントを書く（本文・状態・ラベルは変えない）。同じ論点の open issue を検索し（クローズ済みも含めて確認）、#301 のほかに進行中のものがあれば止まって報告する。移す元の今の内容（CLAUDE.md の2か所・github-actions.md「ワークフローを変更したとき」）と、名指しの参照（`git grep` で「更新ルール」「ワークフローを変更したとき」）を読み、参照の一覧を経過に書く。
2. rule 2本を整え、移した元を見出しと参照にする。対応表（移した文 → 移した先 → 元に残したもの → 参照が切れていないこと）と、4文書と rules の前後のサイズ（`wc -c`、作業ブランチの上で）を経過に書く。移した後、この同じセッションで CLAUDE.md を Read して guide-docs の rule が現れるかを確かめ、結果を書く（現れなくても止まらない。起動時から置いてある場合の確かめは次の指示）。
3. `sync_guides.py`・テスト・check-assets.yml・文書（skills.md・chat-side-operations.md・handover.md）を直す。`python3 -m unittest discover -s scripts/tests` を通し、docs/notes/github-actions.md のワークフローを変えるときの手順（今回 rule に移すもの）に従って作業ブランチで check-assets.yml を手動実行して、rules の合計の行が出ることを確かめる。CLAUDE.md「判断・作業の原則」の差分のレビューを行い、整理後の CLAUDE.md の2つの節・rule 2本・skills.md に足した節の全文をログの `## 経過` に貼って、判断待ちで止まる。

## 止まる条件
- 0章の確認が一致しない、「貼る時機」の前提が満たされていない、#301 にほかのセッションの着手中のコメントがある、同じ論点の進行中の issue がある
- 規則の意味を変えないと移せない、移すと名指しの参照が切れる（その箇所は移さず「判断が必要なこと」に書き、ほかは進める）
- `sync_guides.py` の鍵の走査が rule を写さないと判定する、rules を写すと mj-logs の側の仕組み（ガイドの版・リンク）が壊れる見込みがある（直さずに報告する）
- check-assets.yml の手動実行を起動できない（マージしない指示なので止まらずに進め、平野さんに頼む画面のリンク https://github.com/retroeater/mj/actions/workflows/check-assets.yml を報告に書く）
- 範囲の外（上の範囲に無いスクリプト・hook・ワークフロー）の食い違いは直さずに報告に書く
- 未マージの work/ ブランチが、移す元の同じ行・節（CLAUDE.md の2か所・github-actions.md の節・skills.md の同じ箇所）を変えている、または取り込みで衝突する。両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突は除く）。docs/handover.md の work/1205-top との重なりは、上の4か所の中身を変えなければ止まらない

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（「判断が必要なこと」に、rules の合計の上限の値の案・移さなかった箇所・未確認の点を書く）
- マージは冒頭の「マージ:」の行のとおり（マージしない）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1208-GDV-07.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認（2026-12-08）

- 0章: ログの「指示」欄の最後の行は指示文の最後の行と一致
- 同じ Chat-Ref のコミット: なし。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし
- 貼る時機: CHAT-1208-GDV-06 は完了（cloudflare へマージ済み、1ec67248d9）→ 満たす
- 作業ブランチ: work/1208-gdv-rules はリモートにあり未マージ、ローカルは origin と一致（fb34f58bfe）→ `git checkout work/1208-gdv-rules`。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽だったので `git merge origin/cloudflare`（1ec67248d9）。`docs/decisions/operations.md` の末尾の追記どうしが衝突したので、両方を残して解いた（0880b75513）。解いた後の該当箇所（見出しの並び）:

  ```
  ## 2026-12-08（CHAT-1208-MWG-01）
  ## 2026-12-08（CHAT-1208-GDV-05）
  ## 2026-12-08（CHAT-1208-MAP-07）
  ## 2026-12-08（CHAT-1208-AIC-87）
  ## 2026-12-08（CHAT-1208-MWG-02）
  ## 2026-12-08（CHAT-1208-GDV-06）
  ```

  `git diff origin/cloudflare -- docs/decisions/operations.md` に削除の行は無い（足したのは GDV-05 の節だけ）

### 手順1（2026-12-08）

- docs/logs/CHAT-1208-GDV-05.md の `## 報告` の状態を「判断待ち / 続き: CHAT-1208-GDV-07」にした
- #301 のコメントは GDV-05 の自分の2件だけ（ほかのセッションの着手中は無い）。着手中のコメントを書いた
- 同じ論点の open issue の検索（REST の search/issues、`is:issue is:open` で「rules」「.claude」「paths 読み込み」。クローズ済みは GDV-05 で確認済み）: `.claude/rules/` を論点にするものは #301 のほかに無い → 止まらない。範囲の外で気づいたもの: #311「Claude Code の応答言語を settings.json の language で固定する」（open）は GDV-06 で入れた `language` と同じ論点（この指示では触れない）
- 未マージの work/ ブランチで、変える範囲のファイルを変えているもの:
  - origin/work/1103-ryo5: docs/notes/github-actions.md の「ワークフローの一覧」の表の `fetch-x-posts.yml` の行だけ（「ワークフローを変更したとき」の節ではない）→ 止まらない
  - origin/work/1205-top: `.github/workflows/check-assets.yml` の配信対象の許可の `top)` のコメントの1行（95行目あたり。サイズの段ではない）と docs/handover.md → 止まらない。handover.md で変えたのは3章「skill と hook」の1行だけで、work/1205-top の4か所（「最終更新」の #101 の行・2章の系統の行・4章の「新サイトの第一弾」の段落・6章の top-page.md の行）には触れていない
  - `.claude/rules/`・`scripts/sync_guides.py`・テスト・CLAUDE.md・skills.md・chat-side-operations.md を変えているもの: なし
- 公式の文書（code.claude.com/docs/en/memory）は GDV-05 で読んだ（前提と食い違いなし）
- 移す元の今の内容: CLAUDE.md「ブランチ運用」78行目の `.github/workflows/` の項、CLAUDE.md「CLAUDE.md / handover.md の更新ルール」（168行目〜末尾、項は8つ）、docs/notes/github-actions.md「ワークフローを変更したとき」（228〜239行目、項は4つ）
- 名指しの参照（`git grep`、docs/logs・docs/decisions を除く）:

  | 文字列 | 参照している場所 | 移した後 |
  | --- | --- | --- |
  | 「ワークフローを変更したとき」 | `.github/workflows/check-build-failure.yml` 61行目（新規ワークフローの扱い）・`.github/workflows/cleanup-branches.yml` 51行目のコメント | github-actions.md の見出しは残し、rule への参照の1行にした → 辿れる |
  | 同上 | docs/notes/branch-operations.md 81〜83行目（「github-actions.md へ移した」）・docs/notes/cloud-sessions.md 80行目（起動できるのは既定ブランチのワークフローだけ） | 同上 → 辿れる（2段で辿る。直していない） |
  | 同上 | CLAUDE.md 78行目・`.claude/rules/workflows.md`（GDV-05 の版） | 両方とも書き換えた |
  | 「更新ルール」 | `.github/workflows/check-assets.yml` 120・132行目（ガイド文書の肥大化・RULE の文）・docs/handover.md 7・20行目・docs/notes/branch-operations.md 48行目・docs/notes/chat-side-operations.md 4行目（どれも書き方・容量・警告域の参照） | CLAUDE.md の見出しは残し、節の最後に guide-docs.md への参照の1行を置いた → 辿れる |
  | 同上 | docs/notes/handover-archive-2026.md（記録）・docs/review-followup-instructions.md（記録） | 記録なので直していない |

### 手順2（2026-12-08）

- rule 2本を書いた（`.claude/rules/workflows.md` は書き換え、`.claude/rules/guide-docs.md` は新規）。移した文が元と一致するかを Python で行ごとに照らした（違うのは下の表の「変えた」だけ）
- 対応表:

  | 移した文 | 移した先 | 元に残したもの | 参照 |
  | --- | --- | --- | --- |
  | CLAUDE.md「ブランチ運用」の `.github/workflows/` の項 | workflows.md の1項目め。「着手時にdocs/notes/github-actions.md「ワークフローを変更したとき」を読み、」は除いた（読む先が rule 自身になるため） | 「`.github/workflows/`を追加・変更するときの規則は`.claude/rules/workflows.md`（ワークフローのファイルを開くと読み込まれる。新しく作るときは先に読む）」 | — |
  | github-actions.md「ワークフローを変更したとき」の4項 | workflows.md の2〜5項目め。そのまま（4項目めの「上の「ワークフローの一覧」」だけ、移した先から指せるよう「docs/notes/github-actions.md「ワークフローの一覧」」にした） | 見出しと「`.claude/rules/workflows.md` へ移した（…mj-logs では `guide/<SHA>/.claude/rules/workflows.md`、#301）」 | 辿れる（上の表） |
  | 更新ルールの「docs/handover.md は…のみを書く」「記述を更新するときは…置き換える」「最終更新」「4文書の上限と警告域」「出典としての Chat-Ref」の5項 | guide-docs.md。そのまま | 節の最後の参照の1行 | 辿れる |
  | 更新ルールの「ページの移行・追加・削除」の項 | 移さない（指示どおり） | そのまま | — |
  | 更新ルールの「テスト・hook・ワークフローで確かめるようにした規則は、同じコミットでガイド文から消し」の項 | **移さない**（指示は「最初の項を除く全部」） | そのまま | — |
  | 更新ルールの「handover.md / CLAUDE.md をissueやコメントから参照するときは…見出しで書く」の項 | **移さない**（同上） | そのまま | — |

  移さなかった2項の理由: 指示文の前提の「ファイルを開いてから直す場面の規則は移せるが、コマンドを打つ場面・新しいファイルを作る場面の規則は…移さない」に当たる。issue・コメントからの参照の項は issue やコメントを書く場面で要り、4文書を開かないので rule が現れない。センサー化した規則の項は、テスト・hook・ワークフローを足す場面で要り、ガイド文書を開く前に要る。指示文の記述同士（個別の「最初の項を除く全部」と前提の基準）が食い違ったので、CLAUDE.md「Chat-Ref」節のとおり前提の側を優先した

- サイズ（`wc -c`、作業ブランチの上）:

  | 文書 | 前（0880b75513） | 後（9f5cfabbe7） |
  | --- | --- | --- |
  | CLAUDE.md | 22,690 | 21,396 |
  | docs/handover.md | 22,360 | 22,478 |
  | docs/notes/chat-side-operations.md | 20,988 | 20,982 |
  | docs/instruction-template.md | 10,599 | 10,599 |
  | `.claude/rules/*.md` の合計 | 322（workflows.md だけ） | 3,692（workflows.md 1,944・guide-docs.md 1,748） |

- 同じセッションでの読み込みの確かめ（rule を書いた後）:

  | したこと | 現れたか |
  | --- | --- |
  | CLAUDE.md を Read（160行目から末尾） | 現れなかった |
  | docs/instruction-template.md を Read（先頭5行。もう1回だけの別の触れ方） | 現れなかった |
  | （参考）check-assets.yml を Read（編集のため、118〜153行目） | workflows.md も再び現れなかった（GDV-05 で一度読み込まれた rule。その後に中身を書き換えている） |

  見込み: 同じセッションでは、一度読み込んだ rule は再び出さず、途中で足した2本めの rule は見つけていない（rules のディレクトリを最初に読んだときの一覧を使っている、などの理由が考えられるが、確かめていない）。新しいセッションで確かめる（次の指示）

### 手順3（2026-12-08）

- `scripts/sync_guides.py` の `ALLOWED_PATTERNS` に `^\.claude/rules/[^/]+\.md$` を足した。`scripts/tests/test_sync_guides.py` に、写すもの（`.claude/rules/workflows.md`）と写さないもの（`.claude/rules/sub/a.md`・`.claude/rules/a.json`・`.claude/settings.json`・`.claude/hooks/mj-git-guard.py`・`.claude/skills/grilling/SKILL.md`）を足した
  - 直す前のコードでテストを流して落ちることを確かめた（`AssertionError: False is not true : .claude/rules/workflows.md`）→ 直した後は OK
  - 鍵の走査（`secret_kinds`）: rule 2本とも当たりなし
  - mj-logs 側: `guide/<SHA>/` へは `copy_guides` が `mkdir(parents=True)` で写し、`guides_differ` は `rglob('*')`（ドット始まりのディレクトリも含む）で比べ、mj-logs の `sync-from-mj.yml` は `git add -A` でコミットする → ドット始まりの `.claude/` でも写る。模擬（mj-logs の `guide/` の写しに 9f5cfabbe7 で `copy_guides`）: 90件を写し、`.claude/rules/` に2本、写した後の `guides_differ` は偽。ガイドの版の数え方・ログの末尾のリンク（`LINKED_DOCS`）は変えていない
- `.github/workflows/check-assets.yml`「ガイド文書のサイズを確認」に `RULES=$(find .claude/rules -maxdepth 1 -type f -name '*.md' -exec cat {} + 2>/dev/null | wc -c)` と `check ".claude/rules/*.md の合計" "$RULES" 8192 10240` を足した（ディレクトリが無いときは 0）。`-maxdepth 1` は sync_guides.py の写す範囲（直下の `.md` だけ）に合わせた。呼ばれ方: push（`work/**`、`paths` の `'**'` に `.claude/` も含まれる）と `workflow_dispatch`。ほかのワークフローからの `uses:` は無い（`git grep check-assets -- .github workers`）。check-assets.yml を読むテストは無い
- 文書:
  - docs/notes/skills.md に「## rules（.claude/rules/）」の節を足した（全文は下）
  - docs/notes/chat-side-operations.md「場面ごとに読む文書」の表に1行（「ガイド4文書を直す・ワークフローを変える指示 | mj-logs の `guide/<SHA>/.claude/rules/` の当たる rule（一覧は `docs/notes/skills.md`「rules（.claude/rules/）」）」）。純増しないよう、「「マージしてよい」にスクリーンショットが添付されているときは…」の行（場面限定）を docs/notes/chat-routines.md「指示の種類ごとの確かめ」の「マージ・クローズの指示」の項へ移した（20,988 → 20,982）
  - docs/handover.md 3章「skill と hook」の1行に「パスで絞る rule は `.claude/rules/`（当たるファイルを開くと読み込まれる）」と「rule の一覧」を足した
- `python3 -m unittest discover -s scripts/tests`: 2794件 OK
- check-assets.yml の手動実行（REST の dispatches、ref work/1208-gdv-rules）: run 47960055168（9f5cfabbe7）success。サイズの段の出力:

  ```
  CLAUDE.md: 21396 bytes (警告域 25600 / 上限 27648)
  docs/handover.md: 22478 bytes (警告域 25600 / 上限 27648)
  docs/notes/chat-side-operations.md: 20982 bytes (警告域 25600 / 上限 27648)
  docs/instruction-template.md: 10599 bytes (警告域 12288 / 上限 14336)
  .claude/rules/*.md の合計: 3692 bytes (警告域 8192 / 上限 10240)
  ```

  push の check（9f5cfabbe7）も success。check の注記はどちらも1件で、`test_sync_all_logs.py` の入力による「鍵の形（AKIA）…docs/notes/leak.md」（毎回出るもの、今回の差分と無関係）。Workers Builds: mj も success
- rules の合計の上限: 1段目の実測 3,692。2段目の見込み（code 約1.6KB・site-files 約0.9KB、チャット側の見積もり）を足すと約6.2KB → 警告域 8,192 の下に約2KB の余裕。案の値（警告域 8,192・上限 10,240）で合う
- 自分の誤り: コマンドの末尾に `git stash`・`git stash list` を誤って混ぜ、2回 mj-git-guard に止められた（理由の文「git stash は使わない（CLAUDE.md 禁止事項）」）。どちらもコマンド全体が実行されず、作業ツリーは変わっていない（直後の `git diff --stat` で確かめた）


### 差分のレビュー（docs/notes/self-review.md、2回）

| 回 | 指摘 | 扱い |
| --- | --- | --- |
| 1 | 直すべき: 「マージ前に作業ブランチで手動実行して確かめる。実行できなければ報告して判断を仰ぐ」はマージだけを行うセッション（ワークフローのファイルを開かない）でも要るのに rule へ移していた | 直した（83176f1de5）。CLAUDE.md「ブランチ運用」に元の文を残し、括弧で rule を指す。rule からその項を消した |
| 1 | 直すべき: 「記述を更新するときは古い記述を消して置き換える…同じ内容を2箇所に書かず」は docs/notes を直すときにも効いていたのに、4文書だけを paths にする rule へ移していた | 直した（83176f1de5）。CLAUDE.md の元の位置に戻し、guide-docs.md から消した |
| 1 | 参考: skills.md の「Bash の `cat`・`head` でも」が事実の書き方で、「未確認」と食い違う | 直した（「公式の記述では」にした） |
| 1 | 参考: 下位のディレクトリの rule は合計にも写しにも入らない | 直した（skills.md に「直下に置く」を1行） |
| 1 | 参考: check-assets.yml の段の冒頭のコメント「4つをファイルごとに見る」と合計の検査が食い違う | 直した（コメントを1行足した）が、2回目に係り先のずれを指摘され消した（下） |
| 1 | 参考: workflows.md の中の「マージ前に手動実行」の重なり（元の CLAUDE.md と notes の重なり）・`git rm`／`git mv` では rule が読み込まれない（表の行は `test_workflows_table.py` が検知）・参照が2段になった箇所・`RULE` の文言の流用・chat-side から移した項の効き目 | 直していない（重なりは指摘1の直しで消えた。ほかは「判断が必要なこと」と経過に書いた） |
| 2 | 直すべき: CLAUDE.md の参照の括弧が「新しく作るときは先に読む」だけで、元の「着手時に読む」より狭い（マージだけのセッションに 404・403 の細目が届かない） | 直した（0d9b996d93）。括弧を「細目は`.claude/rules/workflows.md`。着手時に読む。ワークフローのファイルを開くと読み込まれる」にした |
| 2 | 直すべき: check-assets.yml の段の冒頭に足したコメントが、次の行の理由の文（#297）の係り先をずらし、run の中のコメントと重なる | 直した（0d9b996d93）。足したコメントを消した |
| 2 | 参考: CLAUDE.md 78行目と workflows.md の2項目めの「マージ前に手動実行」の重なりは元からあり、rule の冒頭に意図を書いてある・「更新ルール」を指す参照は1段先で辿れる | 直していない |

往復は2回まで（CLAUDE.md「判断・作業の原則」）なので、2回目の直しの後は再レビューしていない。2回目の直しの後に、テスト（2794件 OK）と check-assets.yml の手動実行（run 47961636059、0d9b996d93、success）を流した

### 直しの後の対応表とサイズ（手順2の表を置き換える）

| 移した文 | 移した先 | 元に残したもの |
| --- | --- | --- |
| CLAUDE.md「ブランチ運用」の `.github/workflows/` の項 | 移さない（要の文は CLAUDE.md に残し、「着手時に docs/notes/github-actions.md「…」を読み」を rule を指す括弧にした） | 元の文と「（細目は`.claude/rules/workflows.md`。着手時に読む。ワークフローのファイルを開くと読み込まれる）」 |
| github-actions.md「ワークフローを変更したとき」の4項 | workflows.md。そのまま（「上の「ワークフローの一覧」」だけ「docs/notes/github-actions.md「ワークフローの一覧」」） | 見出しと参照の1行 |
| 更新ルールの「handover.md に書くもの」「最終更新」「4文書の上限と警告域」「出典の Chat-Ref」の4項 | guide-docs.md。そのまま | 節の最後の参照の1行 |
| 更新ルールの「ページの移行」「置き換え」「センサー化した規則」「issue・コメントからの参照」の4項 | 移さない | そのまま |

| 文書 | 前（0880b75513） | 後（0d9b996d93） |
| --- | --- | --- |
| CLAUDE.md | 22,690 | 21,655 |
| docs/handover.md | 22,360 | 22,478 |
| docs/notes/chat-side-operations.md | 20,988 | 20,982 |
| docs/instruction-template.md | 10,599 | 10,599 |
| `.claude/rules/*.md` の合計 | 322 | 3,409（workflows.md 1,824・guide-docs.md 1,585） |

check の手動実行（run 47961636059）と push の check（0d9b996d93）は success。注記はどちらも「鍵の形（AKIA）…docs/notes/leak.md」の1件だけ。Workers Builds: mj も success

### 整理後の全文（0d9b996d93）

CLAUDE.md「ブランチ運用」:

````markdown
## ブランチ運用

複数セッションが並行編集するため、セッションごとに作業ブランチを分ける（#198）。場面ごとの手順はdocs/notes/branch-operations.md。
**チャット側の指示文がこの節と食い違う（`cloudflare`上での直接作業など古い前提を含む）ときは、指示文には従わずこの節に従うこと**（#205）。

- **`cloudflare`: 統合・デプロイ専用。セッションはここへ直接pushしない**（マージ＝本番反映）
- **`work/<識別子>`: セッションの作業ブランチ。** 識別子は Chat-Ref から取る（`CHAT-0913-QMX-02`なら`work/0913-qmx`）。指示文に指定が無くても切る。
  複数issueを1ブランチで扱ってよいが、作業に関係しない独立した変更（ルール追記・ドキュメントのみの修正等）は別ブランチに分ける
- **Code はクラウドセッションで実行する。ブランチの用意・`gh` の代わり（GitHub MCP）などの手順はdocs/notes/cloud-sessions.md**
- **成果物の`cloudflare`へのマージは、指示文に「マージ: 承認済み（チャットで）」があるときだけ行う。** 無ければ完了を報告し、判断待ちで止まる。
  承認は処理中に求めない。ドキュメントのみの変更は承認の行が無くてもマージしてよい。承認済みでも、確認が1つでも通らない・止まる条件に当たった・
  前提が崩れたときはマージせずに報告する（細目は docs/notes/branch-operations.md「マージするとき」）
- **マージは`git push origin <作業ブランチ>:cloudflare`で行い、push直前に再fetchして`git merge-base --is-ancestor origin/cloudflare HEAD`を確かめる**（docs/notes/branch-operations.md「マージするとき」）
- **`.github/workflows/`を追加・変更する作業では、マージ前に作業ブランチで手動実行して確かめる。実行できなければ報告して判断を仰ぐ**（細目は`.claude/rules/workflows.md`。着手時に読む。ワークフローのファイルを開くと読み込まれる）
- 長期間マージされないブランチは、定期的に`cloudflare`を取り込んで乖離を小さく保つ
- **`origin/cloudflare`の取り込みで衝突したら、docs/notes/branch-operations.md「生成物を含む作業ブランチを取り込む・マージするとき」に従う**（そこに挙げた衝突のほかは止まる）
- リモートのブランチは削除しない（消す push は mj-git-guard が止める。マージ済みの `work/*` は `cleanup-branches.yml` が消す。docs/notes/branch-operations.md「ブランチを削除するとき」）
- **このブランチ運用ルールに反した作業（自他を問わない）は#176にコメントで記録する**（記録対象と書式は#176の「スコープ変更」節）
````

CLAUDE.md「CLAUDE.md / handover.md の更新ルール」:

````markdown
## CLAUDE.md / handover.md の更新ルール
- ページの移行・追加・削除を行ったときは、同じコミットで docs/notes/static-generation.md「ページの一覧」の件数・ページ列挙と`llms.txt`を更新する。
  **新しいページは未公開で入れ、`llms.txt`・navbar・サイトマップには公開の issue で載せる**（docs/new-page-checklist.md、#243）。
  CLAUDE.md にはページを列挙しない。型が増えたときだけ「データの流れ」を直す（#136）
- 記述を更新するときは古い記述を消して置き換える（追記型にしない）。同じ内容を2箇所に書かず、片方は参照にする
- **テスト・hook・ワークフローで確かめるようにした規則は、同じコミットでガイド文から消し、参照だけ残す**（#492）
- handover.md / CLAUDE.md をissueやコメントから参照するときは、行番号ではなく節・項目の見出しで書く
- ガイド4文書（CLAUDE.md・handover.md・chat-side-operations.md・instruction-template.md）を直すときの規則（handover に書くもの・「最終更新」・上限・Chat-Ref）は`.claude/rules/guide-docs.md`（4文書のどれかを開くと読み込まれる）
````

`.claude/rules/workflows.md`:

````markdown
---
paths:
  - ".github/workflows/**"
---

# ワークフローを変更するとき

元は docs/notes/github-actions.md「ワークフローを変更したとき」（マージ前に手動実行する決まりの要は CLAUDE.md「ブランチ運用」にも残す）。

- **着手時に、同種の既存ファイルの履歴（`git log -- .github/workflows/<file>`）と関連する過去のログ・issueを見て、
  GitHubの仕様で初回だけ手順が違う点が無いか確かめる**（CHAT-0918-HT-06）
- **`.github/workflows/`配下を変更したら、マージ前に作業ブランチでワークフローを手動実行し結果を確認すること。**
  `gh workflow run <ファイル名> --ref <作業ブランチ>`で起動し、`gh run list --workflow=<ファイル名>`で
  runを特定して`gh run view <run-id> --log`を見る。省くと一度も実行されていないワークフローがマージされる。
  セッションのトークンで起動が403になる場合は、平野さんにGitHub画面の「Run workflow」を依頼する。
  **`workflow_dispatch`を持たないワークフローはマージ前に検証できないため、その旨を報告し判断を仰ぐこと**
- 新規追加のワークフローは既定ブランチに無いため`gh workflow run --ref <作業ブランチ>`が404になり、マージ前に実行できない。
  その場合は副作用の無い状態（dry-run 既定、schedule も dry-run で走る等）でマージし、`cloudflare`で手動実行して確認してから有効化する（CHAT-0918-HT-06/08）
- ワークフローを足す・消す・名前を変えるときは、docs/notes/github-actions.md「ワークフローの一覧」の表の行も同じコミットで直す（`scripts/tests/test_workflows_table.py`）
````

`.claude/rules/guide-docs.md`:

````markdown
---
paths:
  - "CLAUDE.md"
  - "docs/handover.md"
  - "docs/notes/chat-side-operations.md"
  - "docs/instruction-template.md"
---

# ガイド4文書を直すとき

元は CLAUDE.md「CLAUDE.md / handover.md の更新ルール」。

- **docs/handover.md は「現状・ルール・次にやること」のみを書く。** 期日（日付）は書かない（カレンダー「ryoei.pro」が正。チャット側が作る）。 実装の詳細は issue のコメントか `docs/notes/<topic>.md` へ、handover には結論1〜2行と参照だけ
- 「最終更新」は日付＋直近の変更3行以内。外した行は archive へ移さず消してよい
- 4文書（CLAUDE.md・handover.md・chat-side-operations.md・instruction-template.md）の上限と警告域は `check-assets.yml` が検査する（値の正はそこ。**作業ブランチの上で測る**）。
  警告域に近づいたら、足す前に `docs/notes/` へ移す。**警告が出たら、上限を上げずに4文書とも整理する**（同じ趣旨の記述をまとめ、
  事例は `docs/notes/handover-archive-2026.md` へ、場面限定の手順は `docs/notes/` へ。退避先には上限を置かない、#421）。
  上限は下げる方向にだけ動かし、上げるのは平野さんの判断。最終目標は CLAUDE.md 20KB・handover.md 24KB 前後（#292・#301 が進んだ時点で見直す、#492）
- **CLAUDE.md・handover.md・chat-side-operations.md には出典としてのChat-Refを書かない**（ログは定期削除で消える。issue番号は書いてよい）
````

docs/notes/skills.md「rules（.claude/rules/）」:

````markdown
## rules（.claude/rules/）

パスで絞る rule（#301）。frontmatter の `paths:` に当たるファイルを Claude が Read・Write・Edit したときに、本文がコンテキストに入る（公式の code.claude.com/docs/en/memory。公式の記述では Bash の `cat`・`head` で1ファイルを読んだときも）。
`paths:` の無い rule は起動時に読み込まれる（mj では置かない）。mj-logs には `guide/<SHA>/.claude/rules/` へ写る（`scripts/sync_guides.py`）。

- 確かめたこと（Claude Code 2.1.339、クラウドセッション、2026-12-08）: セッションの途中に置いた `workflows.md` が、当たるファイルの Read の直後に読み込まれた（中身を見ずに書いた確かめの語が一致）
- 同じセッションで後から足した `guide-docs.md` は、当たるファイル（CLAUDE.md・docs/instruction-template.md）を Read しても現れなかった。一度読み込まれた `workflows.md` も、書き換えた後にワークフローのファイルを Read して再び現れなかった
- 未確認: 起動時から置いてある rule の動き・Bash の `cat` での読み込み・圧縮の後の読み込み直し

rule を足すときの決まり:

- ファイルを開いてから直す場面の規則だけを移す（コマンドを打つ場面・新しいファイルを作る場面・issue やコメントを書く場面の規則は、rule が遅れて現れるか現れないので移さない）
- 移した元の文書には見出しと rule への参照を残す（ほかの文書・スクリプトが見出しを名指ししている）
- `.claude/rules/` の直下に置く（下位のディレクトリの rule は `check-assets.yml` の合計にも mj-logs への写しにも入らない）
- 合計の上限は `check-assets.yml`「ガイド文書のサイズを確認」が検査する（値の正はそこ）

| rule | paths | 移した元 |
| --- | --- | --- |
| `workflows.md` | `.github/workflows/**` | docs/notes/github-actions.md「ワークフローを変更したとき」（CLAUDE.md「ブランチ運用」の `.github/workflows/` の項は要を残し、細目を rule へ） |
| `guide-docs.md` | `CLAUDE.md`・`docs/handover.md`・`docs/notes/chat-side-operations.md`・`docs/instruction-template.md` | CLAUDE.md「CLAUDE.md / handover.md の更新ルール」（ページの移行の項・置き換えの項・センサー化した規則の項・issue やコメントからの参照の項は CLAUDE.md に残す） |
````

## 報告

- 状態: 判断待ち / 続き: CHAT-1208-GDV-08
- ブランチ: work/1208-gdv-rules
- ログ: https://github.com/retroeater/mj/blob/work/1208-gdv-rules/docs/logs/CHAT-1208-GDV-07.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1208-gdv-rules
- 確認用URL: なし
- マージ: 未（指示どおり判断待ち。ログと決定も、未マージのコードが残るので cloudflare へは入れていない）
- issue: #301
- 判断が必要なこと:
  - マージするか（差分の全文は経過の「整理後の全文」）
  - rules の合計の上限: 案（警告域 8,192・上限 10,240 バイト）のままでよいか。1段目の実測は 3,409。2段目の見込み（code 約1.6KB・site-files 約0.9KB）を足しても約5.9KB で、警告域の下に約2.3KB の余裕がある
  - 移さなかった箇所（指示は CLAUDE.md の2か所の「全部」を移す指定だったが、指示の前提の「ファイルを開いてから直す場面の規則だけ移す」を優先した。指示文の記述同士の食い違い）:
    - CLAUDE.md「ブランチ運用」の `.github/workflows/` の項の要（マージ前の手動実行）。マージだけを行うセッションでも要るため（1回目のレビューの指摘）
    - 更新ルールの「置き換え」の項（docs/notes を直すときも要る）・「センサー化した規則」の項（テスト・hook を足す場面で要る）・「issue・コメントからの参照」の項（issue を書く場面で要る）
  - chat-side-operations.md の純増を避けるため、スクリーンショットの項（「マージしてよい」にスクリーンショットが添付されているとき）を docs/notes/chat-routines.md「指示の種類ごとの確かめ」の「マージ・クローズの指示」の項へ移した。毎回読む文書から外れてよいか
  - 次の確かめ: 新しいセッションで、起動時から置いてある rule が読み込まれるか。この指示の中では、同じセッションで後から足した guide-docs.md は当たるファイルを2回 Read しても現れず、一度読み込まれた workflows.md も書き換えた後に再び現れなかった。新しいセッションで確かめるには rule が作業ブランチか cloudflare に要る（作業ブランチのまま確かめるなら、新しいセッションで work/1208-gdv-rules を用意して当たるファイルを Read する）
  - 範囲の外: #311（Claude Code の応答言語を settings.json の language で固定する、open）は GDV-06 で入れた `language` と同じ論点。閉じるか・GDV-06 の結果を書くかは触れていない
- 未確認の項目:
  - 起動時から置いてある rule が読み込まれるか
  - Bash の `cat`・`head`、Write（新しいファイル）、`git rm`・`git mv` で読み込まれるか
  - 圧縮の後に読み込み直されるか
  - mj-logs に `guide/<SHA>/.claude/rules/` が実際に出るか（マージの後に確かめる。模擬では写った）
- エラー: なし（自分のコマンドに `git stash` を混ぜ、mj-git-guard に2回止められた。どちらもコマンドは実行されていない）

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 3b157cd1）: https://github.com/retroeater/mj-logs/tree/main/guide/3b157cd1

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/3b157cd1/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/3b157cd1/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/3b157cd1/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/3b157cd1/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/3b157cd1/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/3b157cd1/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/3b157cd1.md
