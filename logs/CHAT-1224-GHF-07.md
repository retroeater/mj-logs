# CHAT-1224-GHF-07

- 着手日時: 2026-12-24
- 対象issue: #564
- ブランチ: work/1224-ghf-priority
- 着手時HEAD: 74d7dcb32bb49cff17529f65838db6ca43795a9b

## 指示

【Claude作成】Claude Code 向け指示：issue の優先順位のラベルを作って付け、古いブランチ work/1130-prp-pre を取り込む

Chat-Ref: CHAT-1224-GHF-07

マージ: 条件つき承認

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1224-ghf-priority を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1224-ghf-priority の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1224-ghf-priority を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
開いている issue に優先順位のラベルを付け、Code とチャットが次にやるものを選べるようにする（#564）。あわせて、CHAT-1223-GHF-06 で残った古いブランチの決定の記録を cloudflare に入れ、ブランチが自動で消える形にする。

### 決定（2026-12-24、平野さん）
- 優先順位はラベル「優先: 高・中・低」で表す。docs/decisions/operations.md「2026-12-23（CHAT-1223-GHF-03）」の「優先順位は issue の Priority 欄で表す」を置き換える（CHAT-1223-GHF-03 の「判断が必要なこと」2 への回答）

### 前提（チャット側。平野さんの決定ではない）
- 置き換えの理由: Priority 欄はまだ1つも作られておらず（平野さんの画面で「Add fields」だけが出ている）、平野さんは issue を見ないので、欄の利点（画面での並べ替え）が効かない
- 「高」は、Code が候補を出し、平野さんが確かめてから付ける（平野さんに伝えてある）。「中」「低」は Code が付けてよい
- チャット側の判断（分け方）: 高 = やると決まっていて、期日が近い、ほかの作業が待っている、または公開中のページの誤り・止まりに関わるもの。低 = 「状況: 保留」のもの、優先度が低いと書いてあるもの、再開のきっかけを待つもの。中 = 残り。「種類: 常設」には付けない。高の候補は10件まで
- 他セッションの着手中コメントがある issue も、ラベルは付けてよい（本文・状態・ほかのラベルは変えない）
- docs/handover.md「タスク管理」の書き換えは、上の決定の記録で、「止めるもの」の「規則を変える・足す変更」には当たらない
- CHAT-1223-GHF-06 の報告の案A（平野さんが work/1130-prp-pre を消す）は採らない。未マージのコミット 5155e28c94 には、ログのほかに docs/decisions/pros.md の「2026-12-01（CHAT-1201-PRP-32）」の節（決定3行）があり、cloudflare に無い（2026-12-23 にチャット側が compare で確かめた）
- チャット側の判断: 写しではなくマージで取り込む。マージ済みになれば cleanup-branches.yml が消す。CHAT-1201-PRP-32 のログは cloudflare で寿命により消えているので、消えたままにする

| 知見 | 選んだ層 | 理由 |
| --- | --- | --- |
| 優先順位の置き場所が変わった | docs/handover.md「タスク管理」のラベルの一覧（3系統 → 4系統） | ラベルの系統の正がそこにあり、1行足すだけで済む。分け方の細目は docs/notes へ置き、参照にする |

## 手順
1. work/1130-prp-pre を作業ブランチへマージする。決定の節は日付の順に合う場所に残し、ログの「変更と削除」の衝突は削除を採る。マージの後、このブランチの未マージのコミットが0件になったことを確かめる
2. ラベル「優先: 高」「優先: 中」「優先: 低」を作り、開いている issue を読んで分ける。「中」「低」を付け、「高」の候補は付けずに、番号・平野さんに通じる題・理由を1行ずつの表で `## 報告` の「判断が必要なこと」に出す。1件に2つ付いていないこと、付け漏れ（常設と高の候補を除く）が0件であることを確かめる
3. docs/handover.md「タスク管理」を直し、決定を docs/decisions に書く。CHAT-1223-GHF-03 と CHAT-1223-GHF-06 のログの `## 報告` に回答と続きを書き、残る論点が無ければ状態を完了にする

## 止まる条件
- 「優先:」で始まるラベルか、優先順位の付け方を決める同じ論点の issue・未マージのブランチがもうある
- work/1130-prp-pre に、上の1コミットのほかの未マージのコミットか、docs/decisions/pros.md・docs/logs の外の差分がある
- 未マージの work/ ブランチが docs/handover.md「タスク管理」の同じ行を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く、#277）
- docs/handover.md が検査の上限を超える
- 差分が docs/handover.md・docs/notes・docs/decisions・docs/logs の外に出る
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。「高」の候補が残るので、状態は判断待ちでよい（作業とマージは済ませる）
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1224-GHF-07.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 4961e20a）: https://github.com/retroeater/mj-logs/tree/main/guide/4961e20a

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/4961e20a/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/4961e20a/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/4961e20a/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/4961e20a/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/9874d967.md
