# CHAT-1209-TOP-60

- 着手日時: 2026-12-09
- 対象issue: #101
- ブランチ: work/1209-top-4
- 着手時HEAD: e08b399fc1

## 指示

【Claude作成】Claude Code 向け指示：TOP のチャット（CHAT-1209-TOP-53〜59）の振り返りの申送りを docs に書き残す
Chat-Ref: CHAT-1209-TOP-60
マージ: 判断待ちで止まる
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1209-top-4 を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1209-top-4 の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1209-top-4 を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
TOP のチャット（2026-12-09、CHAT-1209-TOP-53〜59。新しいトップの公開・AI 検索の `section`・入力欄の例文）の振り返りの知見のうち、手順に落とせるものを docs に書き残す。あわせて、記録の漏れ1件を足し、残っているログとブランチの状態を確かめる。

### 決定（2026-12-09、平野さん）
- 振り返り（チャット側）と Fable 5.2 のレビューを受けて「申送り」を指示した（中身と層はチャット側の案）
- CHAT-1209-TOP-58 の成果物を cloudflare へマージしてよい（CHAT-1209-TOP-59 の「決定」に書いた承認。docs/decisions/top.md に節が無いので、この指示で足す）

### 前提（チャット側。平野さんの決定ではない）
- 知見 → 選んだ層 → 理由:

| 知見 | 選んだ層 | 理由 |
|---|---|---|
| (i) 公開の切り替えと、それと独立した小さい直しを1本の指示にしたため、直しのレビューの要修正が公開を止めた（CHAT-1209-TOP-54。1往復増えた） | ガイド文（docs/notes/chat-routines.md「指示の種類ごとの確かめ」に1項） | チャット側が指示を組むときと選択肢を出すときの判断で、テスト・hook・ワークフローでは確かめられない。Code の着手前の確認にも落とせない（指示文が届いた時点で組み方は決まっている） |
| (ii) 未マージの work/ ブランチとの重なりを見ないまま指示を出し、着手前に中断した（CHAT-1209-TOP-53） | 足さない（規則は既にある: chat-side-operations.md「指示文の書き方・渡し方」の「書き始める前に REST で未マージの work/ と変えるファイルの重なりを見る」） | 規則の内容でなく、チャット側の手順の順序の問題。チャット側の skill（指示文の型）の「読む」の手順に入れる（skill の直しはチャット側が行い、この指示の範囲の外） |
| (iii) 前のチャットの提案（楽天のクレジットの span を `<a>` の中へ）を、2026-09-21 の決定と照らさずに指示に入れた（CHAT-1209-TOP-53。CHAT-1209-TOP-56 で Code が止まった） | 足さない（規則は既にある: 同「平野さんの判断とマージの許可」の「平野さんに選択肢を出す前に docs/decisions/ の分野のファイルを読み…」と「決定は…分野のファイルを読んで確かめ」） | (ii) と同じ |

- 足す項の文面の案（実物の書き方に合わせて直してよい。規則と理由の一句だけにし、事例は書かない）:
  「公開・切り替えと、それと独立した直しを1本にまとめる指示: 平野さんに選択肢を出すときは、比較に『1本にすると、直しのレビューの要修正が公開を止める』を書く。1本にすると決まったら、止まる条件に『直しのレビューが要修正なら、その直しだけ取り消して公開の側を進める（取り消した直しと理由を報告に書く）』を書く」
- docs/notes/chat-routines.md には容量の上限が無い（同じ文書の冒頭の記述）
- うまくいかなかったこと（チャット側の振り返り。平野さんが1件ずつ承認したものではない）: 上の表の (i)(ii)(iii) と、(iv) 判断を伺う質問で事象の説明が足りず、平野さんから説明を求められた（CHAT-1209-TOP-54 の小さい直し (a)）。「レビューの提案4件」を中身を並べずに数で伝え、数え方も1件誤った (v) 60秒のアニメーションの第2版を、全編の再生と音を確かめないまま渡した（要所のコマだけ確かめた）
- 前回の約束（docs/decisions/operations.md の CHAT-1209-TOP-52 の節）の結果: (a) 守った（CHAT-1209-TOP-54 に直しのレビューの段を入れ、要修正で直さずに止まった） (b) 該当する指示なし（ただし (iii) が同じ根） (c) 該当する指示なし (d) 守った（CHAT-1209-TOP-55・57・59 のマージの承認を単独で聞いた）
- 書かないもの（心得）: 質問には事象の説明と中身の一覧を付ける（「選択肢には比較と推奨を付ける」に含まれる）
- 次の TOP（またはこのチャットを継ぐ系列）の振り返りで確かめる約束: (a) 指示を書く前に、未マージの work/ との重なりを見た結果を指示の「前提」に書いたか (b) 前のチャット・レビューの提案を指示に入れる前に、対象の関数・定数のコメントと docs/decisions を見たか (c) 公開と独立した直しを1本にした指示に、直しだけ取り消して進む条件を書いたか
- mj-logs の logs/ に TOP のログが36本ある（CHAT-1130-TOP-24〜CHAT-1209-TOP-59、2026-12-09 18:50 ごろ）。続きが完了したログ（CHAT-1209-TOP-53・54・56・58 など）が「作業ログの寿命」のとおりに消えるはずのものか、残るのが正しいのかは、チャット側は確かめていない（要確認）
- `git branch -r --no-merged origin/cloudflare` に work/1205-top・work/1209-top が出る（2026-12-09 18:50 ごろ）。差がログと決定だけか、成果物が残っているかは確かめていない（要確認）

## 手順
1. 同じ論点の open issue を検索し（クローズ済みも含めて確認）、あれば止まって報告する。#101 が Open で他のセッションの着手中のコメントが無いことを確かめ、着手中のコメントを書く（本文・状態・ラベルは変えない）
2. docs/notes/chat-routines.md「指示の種類ごとの確かめ」の今の内容を読み、(i) の項を足す（同じ趣旨の記述があれば、足さずに置き換え・拡張し、処理を報告に書く）。足した後、check-assets の上限・警告域に当たらないことを作業ブランチの上で確かめる
3. 記録: docs/decisions/top.md に CHAT-1209-TOP-59 の節（マージの承認）を足す。docs/decisions/operations.md に、この指示の節（振り返りの申送り。決定・直したもの・うまくいかなかったこと・書かないもの・前回の約束の結果・次の約束）を、CHAT-1209-TOP-52 の節と同じ形で足す
4. 確かめ（直さない。結果を報告に書く）:
   - logs/ に残っている TOP のログのうち、docs/notes/branch-operations.md「作業ログの寿命」で消えるはずのものが残っていないか。残っていれば、Chat-Ref の一覧と、消えない理由（状態の書き方・続きの行の有無など）を表に書く
   - work/1205-top・work/1209-top の `origin/cloudflare` との差（ファイル名の一覧）。ログと決定だけか、成果物があるか、cleanup-branches.yml が消す対象か
5. ログの「## 報告」を書いて push し、マージせずに止まる（差がログと決定だけになる分の扱いは CLAUDE.md「作業ログ」のとおり）

## 止まる条件
- 手順1で同じ論点の open issue がある、#101 が Closed、他のセッションの着手中のコメントがある
- 足す項が、追記先の今の記述と矛盾していて、どちらが正か平野さんかチャット側の判断が要る（同じ趣旨の記述があるだけなら止めず、既存の記述を置き換え・拡張してよい）
- 直しが CLAUDE.md・docs/handover.md・docs/notes/・docs/instruction-template.md・docs/logs/_template.md・docs/decisions/・docs/logs/ のほかに及ぶ。範囲の外（スクリプト・hook・ワークフロー）の食い違いは直さずに報告か issue に書き、範囲の内の直しは進めてよい
- 手順4で、ログ・ブランチを消す・直す必要が見つかった（消さず・直さずに報告する）
- 未マージの work/ ブランチが docs/notes/chat-routines.md の同じ節・docs/decisions/top.md・operations.md の同じ節を変えている、または取り込みで衝突する。ただし、両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突は除く）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（判断待ちで止まる。規則を足すので、マージの可否はチャットから平野さんに単独で伺う）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1209-TOP-60.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 作業中
- ブランチ: work/1209-top-4
- ログ: https://github.com/retroeater/mj/blob/work/1209-top-4/docs/logs/CHAT-1209-TOP-60.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1209-top-4
- 確認用URL: なし
- マージ: 未
- issue: #101
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj e08b399f）: https://github.com/retroeater/mj-logs/tree/main/guide/e08b399f

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/e08b399f/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/e08b399f/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/e08b399f/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/e08b399f/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/e08b399f/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/e08b399f/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/d1387058.md
