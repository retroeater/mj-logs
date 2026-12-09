# CHAT-1209-UHB-07

- 着手日時: 2026-12-09
- 対象issue: なし
- ブランチ: work/1209-uhb
- 着手時HEAD: fb0c1b92f1

## 指示

【Claude作成】Claude Code 向け指示：UHB の申送りの続き（案1: 受け手側の「続きの指示の本数」にも1行足し、chat-routines.md の2行の拡張と振り返りの記録を入れる）
Chat-Ref: CHAT-1209-UHB-07
マージ: 承認済み（チャットで）
作業ブランチ: クラウドセッションで実行する。work/1209-uhb を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）
貼る時機: CHAT-1209-UHB-06 の完了または判断待ちの後
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1209-uhb を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1209-uhb の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。あわせて、CHAT-1209-UHB-06 のログ（docs/logs/CHAT-1209-UHB-06.md）の `## 報告` があることを確かめ、無ければ何もせず止まる。

## 目的
CHAT-1209-UHB-06（UHB のチャットの振り返りの申送り）は、足す規則 (ア) が受け手側の規則（docs/notes/branch-operations.md「続きの指示の本数」）と食い違うため、文書を変えずに判断待ちで止まった。平野さんが案1 を選んだので、受け手側にも1行足して両側をそろえ、UHB-06 でやり残した拡張と振り返りの記録を入れる。CHAT-1209-UHB-06 の判断待ちへの回答の続き（この論点の2本目）。

### 決定（2026-12-09、平野さん）
- CHAT-1209-UHB-06 の「判断が必要なこと」は案1 にする: docs/notes/branch-operations.md「続きの指示の本数」に、指示文の前提に本数の知らせへの回答があれば、本数と Chat-Ref の列は `## 経過` に書けば足り、「判断が必要なこと」には書かない、を足し、chat-routines.md の (ア)(イ) の拡張と一緒に入れる
- この指示を cloudflare へマージしてよい。条件は次の3つで、1つでも外れたらマージせずに止まる
  - 変わるのは docs/notes/chat-routines.md の既にある2行の拡張と、docs/notes/branch-operations.md「続きの指示の本数」の1行の追加、docs/decisions・ログだけ（docs/instruction-template.md は変えない）
  - 追記先と矛盾していれば止まる
  - check-assets.yml の上限・警告域・純増の検知が警告しない

### 前提（チャット側。平野さんの決定ではない）
- 足す内容・知見の表・振り返りの「うまくいかなかったこと」(i)〜(vi)・「書かないもの」・「次の振り返りで確かめる約束」は、CHAT-1209-UHB-06 のログの `## 指示` 欄の「前提」のとおり（そこから取る。ここには写さない）。(ア) の文面だけ、下の受け手側の1行に合わせて直す
- 拡張する2行（docs/notes/chat-routines.md「指示の種類ごとの確かめ」。チャット側が mj-logs の guide/0039877f で、UHB-06 の後も変わっていないことを読んだ）:
  - (ア)「同じ論点で続きの指示が3本を超えたとき（判断待ち・中断・差し替えが続く）: 次を書く前に進め方を見直す。…」
  - (イ)「設定の読み込みやセッションの状態に左右される検証は、チャット本文で『新しいセッションで貼る』と伝え、0章で『このセッションが新しく始めたものか』をログに書かせる…」
- 受け手側に足す1行の案（docs/notes/branch-operations.md「続きの指示の本数（止まらない）」。文面は今の文に合わせて直してよい）: 指示文の「前提」に、この知らせへの回答（進め方を見直すか・見直さない理由）が書かれているときは、本数とたどった Chat-Ref の列を `## 経過` に書けば足り、`## 報告` の「判断が必要なこと」には書かない（チャット側が先に答えているので、平野さんの判断を待つものが無い）。回答が無いときは今までどおり「判断が必要なこと」に書く
- (ア) に足す文の案: 4本目以降になる指示には、「前提」に、受け手の「続きの指示の本数」の知らせへの回答（進め方を見直すか・見直さない理由）を先に書く（回答があれば受け手は経過に書くだけで済み、状態を直すだけの指示が要らない）
- 知見 → 選んだ層 → 理由（UHB-06 の表の2行に、次の1行を足す）:

| 知見 | 選んだ層 | 理由 |
|---|---|---|
| 続きが4本目以降の指示で、チャット側が前提に回答を書いても、受け手は「判断が必要なこと」に本数を書く決まりで判断待ちになる（チャット側だけ直しても効かない） | ガイド文（branch-operations.md「続きの指示の本数」の1行。受け手が手順で確かめる推論的センサーの条件の追加） | 本数を数えて知らせるのは受け手の手順で、既にこの節にある。テスト・hook で確かめる対象ではない（指示文の前提の中身の判定）。知らせ自体は経過に残すので情報は減らない |

- 「続きの指示の本数」を参照する文書は、チャット側の grep では docs/notes/branch-operations.md・docs/notes/handover-archive-2026.md・docs/decisions/operations.md の3つ（guide/0039877f）。CLAUDE.md・docs/logs/_template.md に同じ趣旨・矛盾する記述が無いかは Code が確かめる（要確認）
- この指示はこの論点（申送り）の2本目で、4本目以降ではない。UHB-01〜05 とは別の論点（UHB-06 の `## 指示` 欄は前の Chat-Ref への回答・続きではない、と書いてある）
- 振り返りに足す1件（チャット側の振り返り。平野さんが1件ずつ承認したものではない）: (vii) 申送りの指示（CHAT-1209-UHB-06）で、足す規則を受け手側の規則（branch-operations.md「続きの指示の本数」）と突き合わせずに書き、止まって1往復増えた（受け手側の規則はチャット側も読んでいた）

## 手順
1. CHAT-1209-UHB-06 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1209-UHB-07` を足す。docs/notes/chat-routines.md「指示の種類ごとの確かめ」の (ア)(イ) の行と、docs/notes/branch-operations.md「続きの指示の本数」の今の内容を読み、UHB-06 のログの洗い出し（同じ趣旨・矛盾する記述）の結果が今も当てはまるかを確かめる（UHB-06 の後に変わった箇所があればログに書く）。
2. (ア)(イ) の行を拡張し、branch-operations.md「続きの指示の本数」に上の1行を足す（追記型にせず、節・行の中で置き換え・拡張する。規則と理由の一句だけ。出典としての Chat-Ref は書かない。docs/logs/_template.md の「判断が必要なこと」の書き方と矛盾しないことを確かめる）。3か所の前後の文をログに引用する。作業ブランチの上で check-assets.yml の上限・警告域・純増の検知に当たる値を測り、結果をログに書く。
3. docs/decisions/operations.md に、UHB のチャットの振り返りの申送りの節を書く（UHB-06 の手順3のとおり。形は同じファイルの直近の申送りの節に合わせる）。「直したもの」に上の3か所、「うまくいかなかったこと」に (i)〜(vii)、「決定（平野さん）」に UHB-06 とこの指示の決定を書く。UHB-06 が既に書いた節があれば、重ねずにその節を置き換え・拡張する。

## 止まる条件
- （承認の条件1）docs/notes/chat-routines.md の (ア)(イ) の行、docs/notes/branch-operations.md「続きの指示の本数」、docs/decisions・ログのほかを変える必要が出た（docs/instruction-template.md・CLAUDE.md・docs/logs/_template.md を含む。範囲の外の食い違いは直さずに報告に書く）
- （承認の条件2）(ア)(イ) の行や「続きの指示の本数」の節が無い・文が大きく違う、または足す内容がほかのガイド文書と矛盾していて、どちらが正か平野さんかチャット側の判断が要る（同じ趣旨の記述があるだけなら止めず、対象の行・節の中で置き換え・拡張してよい。処理を報告に書く）
- （承認の条件3）check-assets.yml の上限・警告域・純増の検知が警告した（上限を上げずに止まる）
- 未マージの work/ ブランチが、直す2つのファイルの同じ行・節を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く）。両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突は除く）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1209-UHB-07.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 4f768c9c）: https://github.com/retroeater/mj-logs/tree/main/guide/4f768c9c

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/4f768c9c/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/4f768c9c/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/4f768c9c/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/4f768c9c/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/4f768c9c/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/4f768c9c/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/9133c11b.md
