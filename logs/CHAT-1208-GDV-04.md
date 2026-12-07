# CHAT-1208-GDV-04

- 着手日時: 2026-12-08
- 対象issue: #492
- ブランチ: work/1208-gdv-refs
- 着手時HEAD: 96d6367f88

## 指示

【Claude作成】Claude Code 向け指示：cleanup_logs.py・cleanup-logs.yml が指す無い項「CLAUDE.md「作業ログ」節「ログの寿命」」を、実在する節への参照に直す
Chat-Ref: CHAT-1208-GDV-04
マージ: 承認済み（チャットで）
貼る時機: いつでも（CHAT-1208-GDV-02・03 とは変えるファイルが重ならない。同じセッションに貼るなら、前の指示が終わってから）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1208-gdv-refs の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1208-gdv-refs を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1208-GDV-01 が「範囲の外の食い違い」として報告した、行き先の無い参照を直す。CLAUDE.md「作業ログ」節に「ログの寿命」の項は無く、正は docs/notes/branch-operations.md「作業ログの寿命」。動きは変えず、文字列とコメントだけを直す。

### 決定（2026-12-08、平野さん）
- 3か所の参照を docs/notes/branch-operations.md「作業ログの寿命」に直す（案A。issue に書いて後で直す案B、直さない案C は採らない）
- マージは条件つきで承認する。条件: (1) 差分が、その参照を直した行（と、その文字列を確かめるテストがあればその行）と docs/decisions・docs/logs だけ (2) `python3 -m unittest discover -s scripts/tests` が通る（`test_cleanup_logs.py` を含む） (3) 作業ブランチで `cleanup-logs.yml` を `dry_run: true` で手動実行して success (4) サブエージェントの差分のレビュー（docs/notes/self-review.md）で直すべき指摘が残っていない。1つでも外れたらマージせずに止まる
- 呼ばれ方ごとの振る舞い: 手動実行（`workflow_dispatch`）・週次（`run-weekly.yml` の `uses:`）のどちらも、今と同じ動きのまま（判定・削除・通知の条件は変えない。変わるのは #357 の通知の文の参照先だけ）

### 前提（チャット側。平野さんの決定ではない）
- チャット側が 2026-12-08 に origin/cloudflare（dbc0886d の時点）を `git grep "ログの寿命"` で読んだ結果（`scripts/`・`.github/`・`.claude/`・`workers/`）:
  - `.github/workflows/cleanup-logs.yml` 11行目（コメント）: 「規則は CLAUDE.md「作業ログ」節「ログの寿命」、判定は scripts/cleanup_logs.py。」
  - `scripts/cleanup_logs.py` 17行目（docstring）: 「規則は CLAUDE.md「作業ログ」節「ログの寿命」、判定の正は docs/notes/branch-operations.md「作業ログの寿命」。」
  - `scripts/cleanup_logs.py` 393行目（通知の文）: 「…手順は CLAUDE.md「作業ログ」節「ログの寿命」。」
- docs/notes/branch-operations.md に「## 作業ログの寿命（cleanup-logs.yml）」の節がある（185行目）。393行目の「/ 続き: CHAT-…」を書く手順がこの節（または docs/instruction-template.md の続きの指示の行）にあるか（要確認）。無ければ、手順が実際に書かれている節を指す
- `cleanup-logs.yml` を呼ぶのは `run-weekly.yml` 38行目の `uses:` と `workflow_dispatch`（`dry_run` の既定は true）だけ（`git grep cleanup-logs` で `.github/`・`workers/` を見た。要確認）
- `scripts/tests/test_cleanup_logs.py` がある。通知の文を確かめているか（要確認）
- `scripts/` は `.assetsignore` で配信の対象外。マージで本番のビルドは走るが、配信されるファイルは変わらない見込み
- 文面の案（チャット側の案）: 「CLAUDE.md「作業ログ」節「ログの寿命」」→「docs/notes/branch-operations.md「作業ログの寿命」」。17行目は同じ文書を2回指す形になるので1つにまとめてよい

## 手順
1. 同じ論点の open issue を検索し（クローズ済みも含めて確認）、あれば止まって報告する。#492 に着手中のコメントを書く（本文・状態・ラベルは変えない）。リポジトリ全体を `git grep "ログの寿命"` で洗い、無い項を指す箇所の一覧（ファイル・行・文）を経過に書く（前提の3か所と食い違えば、実物に従って一覧に書く）。
2. 一覧の箇所を、実在する節への参照に直す。先に「直す前のコードでもテストが通るか」を確かめ、通知の文を確かめるテストがあれば合わせて直す。docs/notes/github-actions.md「ワークフローを変更したとき」を読み、作業ブランチで `cleanup-logs.yml` を `dry_run: true` で手動実行して結果を確かめる（起動できなければマージせずに止まり、平野さんに頼む画面のリンク https://github.com/retroeater/mj/actions/workflows/cleanup-logs.yml を報告に書く）。
3. 決定の条件 (1)〜(4) を確かめ、全部通ったら cloudflare へマージする。#492 に完了のコメントを書く（#492 は閉じない）。

## 止まる条件
- 0章の確認が一致しない、同じ論点の issue がある、#492 にほかのセッションの着手中のコメントがある
- 決定の条件が1つでも外れた（マージせずに止まる）
- 範囲は「無い項『CLAUDE.md「作業ログ」節「ログの寿命」』を参照する箇所すべて（ワークフロー・スクリプト・テスト・文書）」と docs/decisions・docs/logs。判定・削除・通知の条件など、参照の文字列のほかを変える必要が出たら、変えずに止まる
- `dry_run: true` の手動実行が、削除・コミット・issue へのコメントをした（した内容を報告して止まる）
- 未マージの work/ ブランチが `scripts/cleanup_logs.py`・`.github/workflows/cleanup-logs.yml` の同じ行を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（直した箇所の前後の文と、手動実行の run の結果を経過に書く）
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1208-GDV-04.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 対応中
- ブランチ: work/1208-gdv-refs
- ログ: https://github.com/retroeater/mj/blob/work/1208-gdv-refs/docs/logs/CHAT-1208-GDV-04.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1208-gdv-refs
- 確認用URL: なし
- マージ: 未
- issue: #492
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 96d6367f）: https://github.com/retroeater/mj-logs/tree/main/guide/96d6367f

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/96d6367f/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/96d6367f/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/96d6367f/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/96d6367f/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/96d6367f/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/96d6367f/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/7ee18d97.md
