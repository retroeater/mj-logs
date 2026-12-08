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

## 報告

- 状態: 対応中
- ブランチ: work/1208-gdv-rules
- ログ: https://github.com/retroeater/mj/blob/work/1208-gdv-rules/docs/logs/CHAT-1208-GDV-07.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1208-gdv-rules
- 確認用URL: なし
- マージ: 未
- issue: #301
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 1ec67248）: https://github.com/retroeater/mj-logs/tree/main/guide/1ec67248

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/1ec67248/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/1ec67248/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/1ec67248/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/1ec67248/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/1ec67248/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/1ec67248/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/fc74a414.md
