# CHAT-1222-OPS-05

- 着手日時: 2026-12-22
- 対象issue: なし
- ブランチ: work/1222-ops-explore
- 着手時HEAD: 7cc371b997

## 指示

【Claude作成】Claude Code 向け指示：サブエージェント Explore の道具とモデルが今の環境で使えるかを確かめる（prompt-audit #6）
Chat-Ref: CHAT-1222-OPS-05
マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1222-ops-explore を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1222-ops-explore の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1222-ops-explore を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1222-OPS-01 の prompt-audit の指摘 #6（`.claude/agents/Explore.md` の `tools: Read, Grep, Glob` と `model: haiku` が今の環境で使えるか不明）を、実際に Explore を1回動かして確かめる。この指示では何も直さない（変わるのは docs/logs と docs/decisions だけ。`.claude/`・コード・issue は変えない）。
決定（2026-12-22、平野さん）

* prompt-audit（CHAT-1222-OPS-01）の残りの指摘 #6・#7・#8 は、3件とも対応する（#7 だけ直す案・#7 と #8 だけ直す案は採らない）。#6 は Explore を動かして確かめる。#7（朝の報告の skill の「Worker 2本」が古い）と #8（同じ skill の行数の上限）は、チャット側が skill の直しを出し、平野さんが保存する（mj のファイルは変わらない）

前提（チャット側。平野さんの決定ではない）

* `.claude/agents/Explore.md`（origin/cloudflare の 201a56acc8 で読んだ）の frontmatter は `tools: Read, Grep, Glob`・`model: haiku`。OPS-01 の指摘は「OPS-01 のセッションの道具に Grep・Glob が無く、Explore で使えるかは未確認。2026-10-05 の決定に『Haiku は考慮しない』とあるが、定型作業の話で Explore に及ぶかは不明」（確度は低）
* チャット側の判断: #7・#8 の skill の直しの文面は、#7 が「Worker 2本」を「Worker 4本〈ask・hit・pros-redirect・scheduler〉」に、#8 が行数の上限をやめて「1件1行。行数の上限は置かない」にする案（2026-12-22 にチャットでカードを出した。保存したかは平野さんに未確認）

手順

1. サブエージェント Explore を1回呼び、検索1件（例: `scripts/` の中で定数 `OUTPUT_OVERRIDES` を定義しているファイルと行番号）をさせる。結果と、同じ検索を自分で行った結果が合うかをログに書く。
2. その実行で、Explore が実際に使った道具（Grep・Glob を使えたか、使えずに Read や別の手段になったか、エラーが出たか）と、実際に動いたモデル（分かる範囲で。`haiku` がどのモデルに解決されたか）をログに書く。分からない項目は「分からない」と書き、推測で埋めない。
3. 直す必要があるか（道具の指定が効いていない・モデルが意図と違う・今のままで問題ない）を `## 報告` に分けて書く。直す必要があるなら、変えるファイルと変える行の案を「判断が必要なこと」に書く（直さない）。あわせて docs/decisions/operations.md の 2026-10-05 の「Haiku は考慮しない」の決定の文面を引用し、Explore のモデルに及ぶ決定かをどう読めるか書く。

止まる条件

* Explore を呼べない（呼べなかった事実とエラーを報告に書いて、判断待ちにする。別の手段で代わりの確かめを作らない）
* docs/logs と docs/decisions のほかを変える必要が出た（変えずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1222-OPS-05.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj fa8bf190）: https://github.com/retroeater/mj-logs/tree/main/guide/fa8bf190

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/fa8bf190/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/fa8bf190/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/fa8bf190/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/fa8bf190/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/fa8bf190/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/fa8bf190/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/74478906.md
