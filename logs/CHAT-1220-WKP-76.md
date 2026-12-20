# CHAT-1220-WKP-76

- 着手日時: 2026-12-20
- 対象issue: #564
- ブランチ: work/1220-wkp
- 着手時HEAD: d3d8d39ca0

## 指示

【Claude作成】Claude Code 向け指示：check-assets で Worker のテストが回る回の目標を「2分の課金に収める」に改めた決定を記録する（WKP-75 の続き、記録だけ）

Chat-Ref: CHAT-1220-WKP-76

マージ: ドキュメントのみ（規則を変えない）なので cloudflare へ入れてよい

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1220-wkp を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1220-wkp の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1220-wkp を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1220-WKP-75（判断待ち）の続き。平野さんの回答を記録し、WKP-75 の判断待ちを閉じる。コード・ワークフローは変えない。

### 決定（2026-12-20、平野さん。WKP-75 の「判断が必要なこと」への回答）
- check-assets の「1回を60秒以下（課金1分）にそろえる」目標（WKP-74・75、案3）は、Worker のテストが回る回（12/12〜19 の約12%）だけ「2分の課金に収める」に改めて終える。Worker のテストが回らない回は60秒以下のまま
- 残りの案 (1) Worker 本体（src）で normalize・latestTerm・knownNames の結果を覚えておく、は入れない（本体を変えるため）

### 前提（チャット側。平野さんの決定ではない）
- チャット側の判断: 目標の言い回しを直すだけで、規則（手順・条件）は変えないので、マージの行は「ドキュメントのみ（規則を変えない）」にした
- 「60秒以下」の目標が書かれているのは、docs/decisions/automation.md の WKP-74・75 の節と、docs/notes/github-actions.md の check-assets の説明（WKP-74・75 で足した所）の見込み（要確認。`git grep -n "60秒" -- docs ':!docs/logs'` で数え直す）

## 手順
1. #564 に着手中のコメントを書く（本文・状態・ラベルは変えない）。CHAT-1220-WKP-75 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1220-WKP-76` を足して push する。上の grep で当たりを数え、場所をログに書く。
2. docs/decisions/automation.md に上の決定を足す。docs/notes/github-actions.md など、check-assets の目標を「全部60秒以下」と書いている所があれば、上の決定の言い回しに合わせて直す（経緯の記録〈docs/decisions の過去の節〉は変えない）。WKP-75 のログの `## 報告` の「判断が必要なこと」を「なし（回答: 目標を改めて終える。CHAT-1220-WKP-76 で記録した）」に直す。
3. cloudflare へ入れる（差分が docs だけのときのマージ前の検査の扱いは、その時点の docs/notes/branch-operations.md「マージするとき」に従う）。#564 に、案3 を終えたこと（目標を改めたこと）をコメントする。

## 止まる条件
- #564 に他セッションの着手中コメントがある
- 差分に docs/ 以外が入った
- 追記先と矛盾していて、どちらが正か平野さんかチャット側の判断が要る（同じ趣旨の記述があるだけなら止めず、既存の記述を置き換え・拡張してよい。処理を報告に書く）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる。hook が検査の無いことを理由に止めたときは、理由の文のとおりに検査を1回実行してやり直してよい）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。#564 のコメントの URL を書く
- マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1220-WKP-76.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 手順0・1

- 「指示」欄の末尾は指示文の最後の行と一致。冒頭の雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし。同じ Chat-Ref のコミット: なし。#564 は open
- 作業ブランチ work/1220-wkp は origin/cloudflare（d3d8d39ca0）と同じ先頭から始めた
- #564 の他セッションの着手中コメント: なし。着手中: https://github.com/retroeater/mj/issues/564#issuecomment-7882022777
- CHAT-1220-WKP-75 のログの状態に「/ 続き: CHAT-1220-WKP-76」を足した
- `git grep -n "60秒" -- docs ':!docs/logs'` の当たり: 21件。check-assets の目標に関わるのは docs/decisions/automation.md の5件だけ
  - 1454・1463・1464・1481行: CHAT-1211〜1212 の「1回を60秒未満」の節
  - 1751行: WKP-74 の節の「60秒以下にそろえる」
  - 残りの16件は告知動画の長さ・タイムアウトなど、別の話
- 指示文の前提「docs/notes/github-actions.md の check-assets の説明に60秒の目標がある見込み」は外れた。docs/notes 全体を「目標」「1分に」「課金1分」でも探したが、check-assets の目標を書いた所は無い（WKP-74・75 で docs/notes に足したのは、部品の同時に回す本数の説明と、検査の要らないパスでは手動実行しない旨だけ）。前提は「見込み（要確認）」と書かれていたので、止めずに進めた

### 手順2

- docs/decisions/automation.md に「2026-12-20（CHAT-1220-WKP-76、#564）」の節を足した（決定2つ・作業中の回答なし）。過去の節（上の5件）は経緯の記録なので変えていない
- docs/notes で直す所: なし（上のとおり、目標を書いた所が無い）
- WKP-75 のログの `## 報告` の「判断が必要なこと」を「なし（回答: 目標を改めて終える。CHAT-1220-WKP-76 で記録した）」に直した（残りの案の箇条は消した。中身は `## 経過` の「手順3」と本節の決定に残る）。WKP-75 のログの「指示」欄は、最初のコミット（a44ff959f2）と同じことを確かめた

### 手順3

- 送る差分は docs/logs・docs/decisions だけ。検査の要らないパスなので check-assets は手動実行しない（docs/notes/branch-operations.md「マージするとき」）
- cloudflare へ push した（`d3d8d39ca0..f6c82bea7c`）。push の直前に取り直して `git merge-base --is-ancestor origin/cloudflare HEAD` を確かめた。送った差分は docs/decisions/automation.md・docs/logs/CHAT-1220-WKP-75.md・docs/logs/CHAT-1220-WKP-76.md だけ
- #564 に結果を書いた: https://github.com/retroeater/mj/issues/564#issuecomment-7882033303

## 報告

- 状態: 完了
- 結果: check-assets の目標を改めた決定（Worker のテストが回る回だけ「2分の課金に収める」、src の覚えておく案は入れない）を docs/decisions/automation.md に記録した。CHAT-1220-WKP-75 の判断待ちを閉じた（「判断が必要なこと」をなしにした）。コード・ワークフロー・docs/notes は変えていない
- 「60秒」の当たり: 21件。check-assets の目標に関わるのは docs/decisions/automation.md の5件だけ（1454・1463・1464・1481・1751行。経緯の記録なので変えていない）。docs/notes には無かった（指示文の見込みは外れた）
- #564 のコメント:
  - 着手中: https://github.com/retroeater/mj/issues/564#issuecomment-7882022777
  - 結果: https://github.com/retroeater/mj/issues/564#issuecomment-7882033303
- 判断が必要なこと: なし
- 未確認の項目: なし
- 決定: docs/decisions/automation.md「2026-12-20（CHAT-1220-WKP-76、#564）」に足した

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 147e89e1）: https://github.com/retroeater/mj-logs/tree/main/guide/147e89e1

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/147e89e1/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/147e89e1/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/147e89e1/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/147e89e1/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/147e89e1/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/147e89e1/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/bbddff26.md
