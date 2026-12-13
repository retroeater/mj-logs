# CHAT-1213-SUG-05

- 着手日時: 2026-12-13
- 対象issue: #752
- ブランチ: work/1213-sug
- 着手時HEAD: 09dbd27cec（origin/cloudflare を取り込んだ後 539f336b48）

## 指示

【Claude作成】Claude Code 向け指示：SUG-04 の続き。pro/compare の読み込み前に打ったときの要修正を直し、全ページを再生成して確かめてからマージする（段2の仕上げ。#752）
Chat-Ref: CHAT-1213-SUG-05
マージ: 承認済み（チャットで）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1213-sug の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。未マージの work/1213-sug を続けて使う（CHAT-1213-SUG-04 の成果物を直してマージするため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1213-SUG-04（houou 系の search.json の旧名の列、pro/compare とナビの AI 検索の部品への移行）の判断待ちに答え、2回目のレビューの要修正を直して cloudflare へマージする。

### 決定（2026-12-13、平野さん）
- SUG-04 のプレビューを iPhone の Safari で、SUG-04 の `## 報告` の操作①〜⑧（pro/compare/・ナビの AI 検索〈pro/ で開く〉・houou/players/ の旧名）で確かめ、「全部よい」（10:46）。移して変わった動き（pro/compare で選手の入った欄へ戻ったとき、次の字を打つまで候補が出ない）も、この確かめの中で見てもらった
- この指示のマージは条件つきで承認済み（10:50）。条件は下の「止まる条件」のとおり（テストがすべて通る・全ページの再生成の差分が見込みの範囲・打つたびの重さが SUG-04 と同じ水準・直しのレビューに要修正が無い）。1つでも外れたらマージせずに止まる

### 前提（チャット側。平野さんの決定ではない）
- チャット側の判断（SUG-04 の「判断が必要なこと」への答え）:
  - 2: 2回目のレビューの要修正（pro/compare を `?a=` で開き、読み込みの前に a の欄へ打つと、読み込み後に a の欄が隠れ、状態の文に「該当する選手はいません」が出る）は、SUG-04 の報告の直し方の案（隠れた側も、読み込めなかったときと同じく終わらない Promise を返して何も出さない）で直し、検査を1本足す。直しのレビューを受ける
  - 3: 移して変わった動きはそのままでよい（平野さんが iPhone で確かめた形）
  - 5: 見送った提案（`PRO_OLDS`・`load_old_names` を scripts/lib/pro_search.py へ）は #752 のコメントのまま。この指示では扱わない
  - 写真の srcset の関数のまとめる案（SUG-04 の `## 経過`「写真の srcset の関数のまとめる案」）は、段4の後に別の指示で扱う。この指示では扱わない
- 重さの「同じ水準」の判定: SUG-03 と同じ測り方（同じ手元のサーバで、origin/cloudflare の worktree とこのブランチを交互に8回。pro/compare/「佐」「な」とナビの AI 検索〈pro/ で開く〉「佐」「なつめ」）で、部品と移したページのスクリプトの時間の中央値が移す前より 5ms を超えて増えない、かつフレームの最大の中央値が移す前より 15% を超えて増えないこと
- 全ページの再生成の差分の見込み: ナビを読み込む全ページで `assets/suggest.js` の `<script>` の行が増えるか変わる、pro/compare の `<script>` の行、houou 系（houou・ouka・jwrc・wrcr）の search.json に旧名の列が増える（行数・既存の列の値は変わらない）。それ以外のページ・行に差が出たら見込みの外（再生成の時点のシートの変更による差は、ページ名と行数を書いて見込みの内とする）
- 未マージの作業ブランチ（チャット側が mj-logs から見たもの。要確認）: work/1213-fcs-csv（CHAT-1213-FCS-17〜19、generate_houou_pages.py の昇降級予測の部分。FCS-19 でマージの途中の見込み。search.json を書く部分とは別の見込み）

## 手順
1. 着手前の確かめ（食い違いはログに書いて進め、止まるのは「止まる条件」に当たったときだけ）:
   - CHAT-1213-SUG-04 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1213-SUG-05` を足す
   - #752 の状態とコメントを確かめ、着手中のコメントを書く
   - `git branch -r --no-merged origin/cloudflare` の各ブランチと cloudflare の差に、assets/suggest.js・pro.js・top_ask.js・nav.js・scripts/generate_houou_pages.py・scripts/tests/ が入っているかを表にする（前提の1本の扱いを含む）
2. 直す:
   - 前提の 2 の直しと検査。検査は、直しを外すと落ちることを確かめる
   - 新しい文脈のサブエージェントに、この指示の差分（SUG-04 の後の新しい差分）をレビューさせる（docs/notes/self-review.md。往復は「収束」の上限まで。生成物・画面・データを変えない要修正は直して上限内で再レビューし、変えるものと上限超えは直さずに止まる）
3. 確かめてマージする:
   - テスト: `node --test scripts/tests/js/*.test.js` と `python3 -m unittest discover -s scripts/tests` がすべて通る
   - ヘッドレス Chromium（390×844・hasTouch）で、pro/compare/ を `?a=` 付きで開き、読み込みの前に a の欄へ打ったとき、欄が隠れず「該当する選手はいません」が出ないことを確かめる。SUG-04 で確かめた操作（pro/compare/・ナビの AI 検索・houou/players/ の旧名）を回し直し、SUG-04 と同じ結果になること
   - 重さ: 前提の「同じ水準」の測り方で測り、表にする
   - 作業ブランチで regenerate-page.yml を all で1回手動実行し（docs/notes/github-actions.md「ワークフローを手動実行するとき」）、差分が前提の見込みの範囲か確かめる
   - docs/decisions に、この指示の「決定」と、SUG-04 の判断への答え（前提のチャット側の判断）を足す
   - 止まる条件に当たらなければ、docs/notes/branch-operations.md「マージするとき」のとおり cloudflare へマージする。マージ後に本番で pro/compare/ とナビの AI 検索（pro/ で開く）の候補の行の id が `mj_suggest_` の形になっていること、houou/players/ で旧名「今里之彦」から今の名前が候補に出ることを確かめる

## 止まる条件
- #752 が閉じている、または他のセッションの着手中のコメントがある
- 未マージの work/ ブランチが assets/suggest.js・pro.js の `initCompare`・top_ask.js の候補の部分・nav.js の欄のキー・generate_houou_pages.py の search.json を書く部分を変えている（同じファイルの別の箇所なら止まらずログに書く）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- テストが1つでも落ちる
- 重さが前提の「同じ水準」を超えた（ページ・文字・値を書いて止まる）
- 全ページの再生成の差分が前提の見込みの外に出た
- 直しのレビューの要修正が生成物・画面・データを変える、または往復の上限を超えた
- 変える範囲が、assets/pro.js（`initCompare` の候補の部分）・scripts/tests/・再生成されたページと search.json・docs/notes の当たる文書・docs/decisions・docs/logs の外に出た
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。重さの表は全件で書く
- #752 に状態のコメントを書く（段2を終えたこと・残りの段。本文・状態・ラベルは変えない。#752 は閉じない）
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1213-SUG-05.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 9628bde1）: https://github.com/retroeater/mj-logs/tree/main/guide/9628bde1

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/9628bde1/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/9628bde1/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/9628bde1/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/9628bde1/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/9628bde1/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/9628bde1/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/20e7812b.md
