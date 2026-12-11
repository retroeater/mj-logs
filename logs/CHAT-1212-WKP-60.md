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

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 1c8f38c9）: https://github.com/retroeater/mj-logs/tree/main/guide/1c8f38c9

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/1c8f38c9/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/1c8f38c9/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/1c8f38c9/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/1c8f38c9/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/1c8f38c9/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/1c8f38c9/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/295ab2e5.md
