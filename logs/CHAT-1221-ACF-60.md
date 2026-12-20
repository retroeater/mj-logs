# CHAT-1221-ACF-60

- 着手日時: 2026-12-20
- 対象issue: #357
- ブランチ: work/1221-acf
- 着手時HEAD: 2e6591c00b

## 指示

【Claude作成】Claude Code 向け指示：完了のログでも「判断が必要なこと」へ書かせているガイド文書の記述を、_template.md の「完了なら『なし』だけ」にそろえる

Chat-Ref: CHAT-1221-ACF-60

マージ: 承認済み（チャットで。条件は下の「止まる条件」）

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1221-acf を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1221-acf の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1221-acf を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
#357 の 2026-12-21 の週次の通知で、②（完了なのに「判断が必要なこと」か「エラー」が「なし」でない）が 21件から 101件に増え、14 の系列にまたがった。ガイド文書の中に、完了のログでも「判断が必要なこと」へ書くよう求める記述があり、docs/logs/_template.md の「完了なら『なし』だけ。書きたいことは `## 経過` に書く」と食い違っている。食い違いを直し、新しく書かれるログで違反が出ないようにする。

### 決定（2026-12-21、平野さん）
- ②の約100件は、各系列の issue へ渡す前に、ガイド文書の食い違いを先に直す（チャットで示した案 B）。2026-11-23 の「判断待ちで終わる続きの列は担当の系列に渡す。ACF がまとめて棚卸しすることはしない」（docs/decisions/operations.md の CHAT-1123-ACF-55 の節）を、②（書き方の違反）について置き換える。①（判断待ち・中断）の扱いはこれまでどおり
- この指示のマージは、下の「止まる条件」を満たす限り承認済み（ほかの問いと分けてチャットで確かめた）

### 前提（チャット側。平野さんの決定ではない）
- チャット側が 2026-12-21 に mj-logs の guide/05a6269d で見た、食い違う記述（行番号は目安。実物で確かめ、食い違えば実物に従う）:
  - CLAUDE.md 44行目付近: 見つけた食い違いの残りを `## 報告` の「判断が必要なこと」に列挙する
  - CLAUDE.md 94行目付近: 指示文の冒頭の雛形の行の欠けを、止まらずに「判断が必要なこと」に書く
  - docs/notes/branch-operations.md 39行目付近: 続きの指示が4本目以降なら、本数と列を「判断が必要なこと」に書く
- チャット側の案（実物に合わせて変えてよい）: 完了のログでは、これらの書き先を `## 経過` にし、平野さんの判断が本当に要るものは判断待ちにするか issue へ移して「なし（#NNN に移した）」と書く。判断待ちのログでは今の書き方のままでよい
- チャット側が 2026-12-21 に読んだ②のログ（LVP-128、AIC-104、SRV-18、WKP-59、TOP-75）では、作業が済んだ後の報告・後回しにしたレビューの提案・解決済みのエラーを、「判断が必要なこと」「エラー」に書いていた
- 今ある②のログをどう直すか（まとめて直すか、待つか）は、この指示の後で平野さんに伺う。この指示では既存のログを直さない
- #357 の 2026-12-14 のコメントの候補 (1)（通知②で「先頭が『なし』＋子の行」を別に数える）は、この直しの後で入れるかを考え直す。この指示では cleanup_logs.py を変えない

## 手順
1. 同じ論点の open issue を検索する（クローズ済みも含めて確かめる。検索語の例: 「判断が必要なこと」「書き方の違反」「作業ログの寿命」）。#357 と #176 のほかに同じ論点の issue があれば止まって報告する。#357 に着手中のコメントを書く（本文・状態・ラベルは変えない）
2. 範囲（CLAUDE.md・docs/handover.md・docs/notes/・docs/instruction-template.md・docs/logs/_template.md）を「判断が必要なこと」「エラー」で洗い出し、完了のログでもこれらの欄へ書くよう求める記述を全部直して、_template.md の規則にそろえる（上の3か所のほかに見つけた分も含む）。直した箇所は、ファイル・節・直す前と後の文を表に全件で書く。CLAUDE.md・handover.md の上限は CLAUDE.md「CLAUDE.md / handover.md の更新ルール」に従う
3. 決定を docs/decisions/operations.md に記録し（置き換える 2026-11-23 の決定の節を添える）、#357 に、直したことと「既存の②のログの扱いは平野さんに伺う」をコメントする

## 止まる条件
- 手順1で、#357・#176 のほかに同じ論点の open issue がある
- 他のセッションの着手中のコメントが #357 にある
- 直す先の記述が _template.md の規則と矛盾していて、どちらが正かを平野さんかチャット側が決める必要がある（同じ趣旨の記述が重なっているだけなら止めずに、置き換え・統合してよい。処理を報告に書く）
- 範囲の外（scripts/・hook・ワークフロー）の食い違いは直さずに、報告か issue に書く。範囲の中の直しはマージしてよい。範囲の外のファイルを変える必要が出たら、マージせずに止まる
- 未マージの work/ ブランチが、変えるファイルの同じ行・節を変えている（`git branch -r --no-merged origin/cloudflare` で確かめる。同じファイルの別の箇所の変更では止まらず、ログに書く。対象が複数なら重なる対象だけ外して進め〈外したものと理由を報告に書く〉、全部が重なるときだけ止まる、#277）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1221-ACF-60.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 2e6591c0）: https://github.com/retroeater/mj-logs/tree/main/guide/2e6591c0

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/2e6591c0/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/2e6591c0/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/2e6591c0/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/2e6591c0/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/2e6591c0/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/2e6591c0/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/2e6591c0.md
