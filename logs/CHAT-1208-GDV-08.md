# CHAT-1208-GDV-08

- 着手日時: 2026-12-08
- 対象issue: #301・#311
- ブランチ: work/1208-gdv-rules
- 着手時HEAD: f0eea857e0（54cefb3dc6 に origin/cloudflare 3b157cd17e を取り込んだもの）

## 指示

【Claude作成】Claude Code 向け指示：CHAT-1208-GDV-07 の rule の1段目（workflows・guide-docs、mj-logs への写し、容量の検査）を cloudflare へマージする Chat-Ref: CHAT-1208-GDV-08 マージ: 承認済み（チャットで。この指示文を貼ることが承認） 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1208-gdv-rules の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。未マージの work/1208-gdv-rules を続けて使う（CHAT-1208-GDV-07 の差分をマージするため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1208-GDV-07（判断待ち）の差分を、新しい変更を足さずに cloudflare へマージする。起動時から置いてある rule が読み込まれるかは、マージの後に新しいセッションで確かめる（別の指示）。
決定（2026-12-08、平野さん）

* GDV-07 の差分（チャット側が 0d9b996d93 の時点の差分を全部読んだ）を cloudflare へマージしてよい（この指示文を貼ることが承認）。次の3点を含む:
   * `.claude/rules/*.md` の合計の警告域は 8,192・上限は 10,240 バイト（1段目の実測は 3,409）
   * Code が移さなかった箇所（CLAUDE.md「ブランチ運用」のマージ前の手動実行の文、「更新ルール」の「置き換え」「センサー化した規則」「issue・コメントからの参照」の項）は、CLAUDE.md に残したままでよい
   * docs/notes/chat-side-operations.md の「『マージしてよい』にスクリーンショットが添付されているとき」の項を docs/notes/chat-routines.md「指示の種類ごとの確かめ」へ移してよい

前提（チャット側。平野さんの決定ではない）

* チャット側が 2026-12-08 に読んだ差分（origin/cloudflare...work/1208-gdv-rules、先頭 0d9b996d93 の後のログのコミットまで）は14ファイル: `.claude/rules/workflows.md`・`.claude/rules/guide-docs.md`・`.github/workflows/check-assets.yml`・CLAUDE.md・docs/decisions/operations.md・docs/handover.md・docs/logs/CHAT-1208-GDV-05.md・docs/logs/CHAT-1208-GDV-07.md・docs/notes/chat-routines.md・docs/notes/chat-side-operations.md・docs/notes/github-actions.md・docs/notes/skills.md・`scripts/sync_guides.py`・`scripts/tests/test_sync_guides.py`（要確認）
* 起動時から置いてある rule が読み込まれなかった場合でも、CLAUDE.md には rule を指す文（「細目は `.claude/rules/workflows.md`。着手時に読む」「…を直すときの規則は `.claude/rules/guide-docs.md`」）が残るので、今の docs/notes への参照と同じ形で辿れる。この前提でマージを先にする
* マージで動く自動処理の見込み: スクリプトとワークフローを含むので本番のビルド（Workers Builds）は走る。配信されるファイルは変わらない見込み（`.claude`・`scripts`・`docs` は配信の対象外）。mj-logs の `guide/<SHA>/` に `.claude/rules/` の2本が写る見込み（GDV-07 の模擬では写った。実際に写ったかはチャット側が mj-logs で確かめるので、待たなくてよい）
* GDV-07 の報告の「範囲の外」の #311（Claude Code の応答言語を settings.json の `language` で固定する、open）は、CHAT-1208-GDV-06 で入れた `language` と同じ論点。この指示で #311 に GDV-06 の結果（入れたこと・クラウドセッションで反映されたこと・効き目は平野さんが画面で見ること）をコメントする。閉じるかは平野さんに別に伺うので、閉じない
* 変える範囲は、取り込みの merge・docs/logs/・docs/decisions/ と、#301・#311 へのコメントだけ。GDV-07 の差分の中身は変えない

手順

1. docs/logs/CHAT-1208-GDV-07.md の `## 報告` の状態の末尾に `/ 続き: CHAT-1208-GDV-08` を足す。#301 に着手中のコメントを書く（本文・状態・ラベルは変えない）。
2. origin/cloudflare を取り込み、再検証する: (a) `git diff --no-renames --name-only origin/cloudflare...HEAD` が前提の14ファイルとこの指示のログだけ (b) `python3 -m unittest discover -s scripts/tests` が通る (c) 作業ブランチで check-assets.yml を手動実行して success で、サイズの段に4文書と「.claude/rules/*.md の合計」の行が出て、警告が無い（毎回出る「鍵の形（AKIA）…docs/notes/leak.md」の注記は除く）。
3. 2 が全部通ったら cloudflare へマージする。docs/decisions/operations.md にこの指示の決定を足し、GDV-05・GDV-07 の節に「未マージ」の注記があれば直す。CHAT-1208-GDV-05・GDV-07 のログの状態を「完了」に、「判断が必要なこと」を「なし（回答: マージを承認。起動時の読み込みの確かめと2段目は別の指示）」に直す。#301 にマージの結果をコメントし（#301 は閉じない）、#311 に前提のコメントを書く（#311 は閉じない）。

止まる条件

* 0章の確認が一致しない、#301 にほかのセッションの着手中のコメントがある
* 手順2 の (a)〜(c) のどれかが通らない（マージせずに止まる）
* 取り込みで衝突した。両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突は除く）
* GDV-07 の差分の中身（rule・CLAUDE.md・スクリプト・ワークフロー・文書）を変える必要が出た（変えずに止まる）
* check-assets.yml の手動実行を起動できない（マージせずに止まり、平野さんに頼む画面のリンク https://github.com/retroeater/mj/actions/workflows/check-assets.yml を報告に書く）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1208-GDV-08.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 対応中
- ブランチ: work/1208-gdv-rules
- ログ: https://github.com/retroeater/mj/blob/work/1208-gdv-rules/docs/logs/CHAT-1208-GDV-08.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1208-gdv-rules
- 確認用URL: なし
- マージ: 未
- issue: #301・#311
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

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
