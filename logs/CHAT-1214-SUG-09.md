# CHAT-1214-SUG-09

- 着手日時: 2026-12-14
- 対象issue: #752
- ブランチ: work/1214-sug
- 着手時HEAD: dc829a1285

## 指示

【Claude作成】Claude Code 向け指示：SUG-08 の続き。saikyo/vs の「戻る」で「変更」の途中のまま残る件を直し、全ページを再生成して確かめてから cloudflare へマージし、#752 を閉じる（段4の仕上げ）
Chat-Ref: CHAT-1214-SUG-09
マージ: 承認済み（チャットで）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1214-sug の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。未マージの work/1214-sug を続けて使う（CHAT-1214-SUG-08 の成果物を直してマージするため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1214-SUG-08（saikyo/vs の部品への移行、log/・calendar/ の消すボタンの手当、写さない検査の許可リストを空にする）の判断待ちに答え、残りの直しを足して cloudflare へマージし、候補の部品を1つにまとめる issue #752 を閉じる。

### 決定（2026-12-14、平野さん）
- SUG-08 のプレビューを iPhone の Safari で、SUG-08 の `## 報告` の操作①〜⑦（saikyo/vs/・log/・calendar/）で確かめ、問題なし（18:47）
- この指示のマージは条件つきで承認済み（18:47）。条件は下の「止まる条件」のとおり（テストがすべて通る・全ページの再生成の差分が見込みの範囲・打つたびの重さが SUG-08 と同じ水準・直しのレビューに要修正が無い）。1つでも外れたらマージせずに止まる

### 前提（チャット側。平野さんの決定ではない）
- チャット側の判断（SUG-08 の「判断が必要なこと」への答え）:
  - レビューの提案 (a)（「戻る」で戻ったとき、カードが「変更」の途中〈検索欄〉のまま残る）は直す。部品の pageshow（persisted のとき）で、「変更」の途中なら元の選手に戻す。saikyo.md「2026-10-23（CHAT-1023-HTH-09）」の「変更は欄の外へ移ると元に戻る」に合う形として扱う。検査を1本足す
  - レビューの提案 (b)（値の入った欄に戻っても候補を出さない）は直さない。ほかのページと同じ形（部品は空欄のときだけ focus で描く）
  - 移して変わった動き（2件以上で選ばずに Enter を押しても先頭を選ばない・Tab は候補へ移らない・候補を長押しで新しいタブに開けない）はそのままでよい（平野さんが iPhone で確かめた形）
- 重さの「同じ水準」の判定: SUG-03 と同じ測り方（同じ手元のサーバで、origin/cloudflare の worktree とこのブランチを交互に8回。saikyo/vs/「佐」「さとう」）で、部品と saikyo.js のスクリプトの時間の中央値が移す前より 5ms を超えて増えない、かつフレームの最大の中央値が移す前より 15% を超えて増えないこと
- 全ページの再生成の差分の見込み: saikyo/vs のページの `<script>` の行と、書籍の節（「書籍」シートを平野さんが 2026-12-14 に元に戻したので、トップと pro/ の個別ページで書籍の節が戻る見込み。SUG-07・SUG-08 の報告のとおり）。それ以外のページ・行に差が出たら見込みの外（再生成の時点のシートの変更による差は、ページ名と行数を書いて見込みの内とする）
- 未マージの作業ブランチ（2026-12-14 夕方、チャット側が mj-logs から見たもの。要確認）: work/1214-srv（CHAT-1214-SRV-57、style.css の saikyo/ の系統の整理。SUG-08 の `.mj-saikyo-n-suggest-item` の4規則を知ったうえで進めている）、work/1213-top（TOP-86〜、style.css）。style.css で衝突したときは、止まる条件の解き方に従う。SUG-08 で足した saikyo/vs の候補の規則が消える形の解き方は選ばない

## 手順
1. 着手前の確かめ（食い違いはログに書いて進め、止まるのは「止まる条件」に当たったときだけ）:
   - CHAT-1214-SUG-08 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1214-SUG-09` を足す
   - #752 の状態とコメントを確かめ、着手中のコメントを書く
   - `git branch -r --no-merged origin/cloudflare` の各ブランチと cloudflare の差に、assets/suggest.js・saikyo.js・log.js・calendar.js・style.css・scripts/tests/ が入っているかを表にする（前提の2本の扱いを含む）
2. 直す:
   - 前提の (a) の直しと検査。検査は、直しを外すと落ちることを確かめる
   - 新しい文脈のサブエージェントに、この指示の差分（SUG-08 の後の新しい差分）をレビューさせる（docs/notes/self-review.md。往復は「収束」の上限まで。生成物・画面・データを変えない要修正は直して上限内で再レビューし、変えるものと上限超えは直さずに止まる）
3. 確かめてマージする:
   - origin/cloudflare を取り込む（衝突は止まる条件のとおり）
   - テスト: `node --test scripts/tests/js/*.test.js` と `python3 -m unittest discover -s scripts/tests` がすべて通る。写さない検査の許可リストが空のまま通ること
   - ヘッドレス Chromium（390×844・hasTouch）で、saikyo/vs/ の「変更」を押して候補を出したまま別のページへ移り、「戻る」（bfcache をまねる。SRV-42 の `## 経過` の方法）でカードが元の選手に戻ることを確かめる。SUG-08 で確かめた操作（saikyo/vs/・log/・calendar/）を回し直し、SUG-08 と同じ結果になること
   - 重さ: 前提の「同じ水準」の測り方で測り、表にする
   - 作業ブランチで regenerate-page.yml を all で1回手動実行し（docs/notes/github-actions.md「ワークフローを手動実行するとき」）、差分が前提の見込みの範囲か確かめる。書籍の節が戻ったかを書く（戻っていなくても止まらない。run と時刻を書く）
   - docs/decisions に、この指示の「決定」と前提のチャット側の判断を足す
   - 止まる条件に当たらなければ、docs/notes/branch-operations.md「マージするとき」のとおり cloudflare へマージする。マージ後に本番で saikyo/vs/ の候補の行の id が `mj_suggest_` の形になっていること、トップと pro/ の個別ページ（書籍のある選手を1人）で書籍の節が出ていることを確かめる
   - #752 に、4つの段のまとめ（各段の Chat-Ref とマージの SHA・部品に移したページ・消えた差〈SRV-32 の (b)13・24〜33〉・残したもの〈写真の srcset の関数のまとめは別の指示で扱う〉）をコメントして閉じる

## 止まる条件
- #752 が閉じている、または他のセッションの着手中のコメントがある
- 未マージの work/ ブランチが assets/suggest.js・saikyo.js の vs の部分・log.js と calendar.js の欄の部分を変えている（style.css だけなら止まらずログに書く）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- テストが1つでも落ちる
- 重さが前提の「同じ水準」を超えた（ページ・文字・値を書いて止まる）
- 全ページの再生成の差分が前提の見込みの外に出た
- 直しのレビューの要修正が生成物・画面・データを変える、または往復の上限を超えた
- 変える範囲が、assets/suggest.js（pageshow の直しだけ）・saikyo.js（vs の「変更」を元に戻す部分だけ）・scripts/tests/・取り込みの衝突を解いた箇所・再生成されたページ・docs/notes の当たる文書・docs/decisions・docs/logs の外に出た
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。重さの表は全件で書く
- #752 は、マージと本番の確かめが済んだら、手順3 のまとめをコメントして閉じる（止まったときは閉じず、状態のコメントだけ書く）
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1214-SUG-09.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 955c830b）: https://github.com/retroeater/mj-logs/tree/main/guide/955c830b

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/955c830b/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/955c830b/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/955c830b/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/955c830b/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/955c830b/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/955c830b/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/db5848b7.md
