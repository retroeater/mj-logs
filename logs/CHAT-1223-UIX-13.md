# CHAT-1223-UIX-13

- 着手日時: 2026-12-23
- 対象issue: #818
- ブランチ: work/1223-uix-entry
- 着手時HEAD: b905718c0f

## 指示

【Claude作成】Claude Code 向け指示：トップの入口のタイルを中央揃えにし、数字を大きく・単位を灰色にする（CHAT-1223-UIX-12 の続き、プレビューで止まる）
Chat-Ref: CHAT-1223-UIX-13
マージ: 判断待ちで止まる
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-uix-entry を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-uix-entry の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。未マージの work/1223-uix-entry を続けて使う（CHAT-1223-UIX-12 の入口のタイルを直すため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1223-UIX-12 で作ったトップの入口のタイル（#818）を、平野さんがプレビューを見て選び直した形に直す。
決定（2026-12-23、平野さん）

* タイルの中は、見出し・数字と単位とも中央揃えにする（左揃えの A3 を置き換える）
* 大きさと色は、見本7通りの3番: 見出し 12px 灰色、数字 24px 太字（面の字の色）、単位 11px 灰色
* 採らなかったもの: 左揃えのまま／今の大きさのまま中央へ寄せる／数字だけを真ん中に置く／数字を青（紺）にする／名前を主役にして件数を小さくする／見出しを左上・数字を右下に置く

前提（チャット側。平野さんの決定ではない）

* 中央揃えは、数字と単位を1つのまとまりとして真ん中に置く（数字だけの中央ではない）。灰色は見出しと同じ色。見本の数字の行の高さは 1.15 で、タイルの高さは今とほぼ同じだった
* 3つのタイルの数字の下端と単位の下端は、横に見てそろえる
* タイルの幅・間・角（12px）・地の色・置き場所・数の元・計測は、CHAT-1223-UIX-12 のまま変えない
* CHAT-1223-UIX-12 の仮置き（お知らせの後で下がる動き・押した数は合計だけ・角 12px）は、平野さんに伝えてあり、異論は出ていない

手順

1. CHAT-1223-UIX-12 のログの `## 報告` の状態の末尾に `/ 続き: CHAT-1223-UIX-13` を足す。#818 に着手中のコメントを書く
2. タイルの見た目を決定のとおりに直し、docs/notes の記述と docs/decisions の記録を今の形にそろえる
3. スマホの幅（360px・390px）と PC の幅（1280px）、明るい配色と暗い配色で開き、次を確かめて結果をログに書く
   * 見出し・数字と単位が、それぞれタイルの中央にあること（左右の空きの差を数で）
   * 1行に収まり、折り返しもはみ出しも無いこと。端末の文字を 130%・150% に拡大したときに、数字が途中で割れないこと
   * 見出しと単位の灰色が、面の上で読めるコントラスト（4.5:1 以上）であること
   * タイルの高さと、下の面の位置が CHAT-1223-UIX-12 のプレビューから何 px 変わったか

止まる条件

* 他セッションの着手中コメントがある、または CHAT-1223-UIX-12 の変更がすでに cloudflare に入っている
* 360px の幅で、標準の文字の大きさのときに1行に収まらない（決定の大きさを変えず、数字と案を付けて報告する）
* 変えるものが、タイルの見た目とその検査・文書のほかに広がる
* 未マージの work/ ブランチが、入口のタイルの同じ行・規則を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く、#277）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare へはマージしない。作業ブランチを push し、プレビューで見られる状態にして止まる

完了条件

* `## 報告` の「判断が必要なこと」は、ほかに問いが無ければマージの可否だけにする
* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-UIX-13.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。


<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 7710c010）: https://github.com/retroeater/mj-logs/tree/main/guide/7710c010

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/7710c010/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/7710c010/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/7710c010/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/7710c010/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/9e7e33f8.md
