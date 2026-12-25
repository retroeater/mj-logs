# CHAT-1225-TTK-06

- 着手日時: 2026-12-25
- 対象issue: #748
- ブランチ: work/1225-ttk
- 着手時HEAD: e9b708e1ce

## 指示

【Claude作成】Claude Code 向け指示：TTK-05 の続き。トップの「新着」から書籍を外し、優勝者の丸い写真を 64px にする（プレビューで止まる）
Chat-Ref: CHAT-1225-TTK-06
マージ: 判断待ちで止まる（公開済みのトップの見た目が変わるため）
貼る時機: いつでも（CHAT-1225-TTK-05 は判断待ちで終わっている。同じセッションの続きでよい）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1225-ttk を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1225-ttk の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。未マージの work/1225-ttk を続けて使う（TTK-05 の「新着」の面が入っているため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1225-TTK-05 の「新着」の面をプレビューで見た平野さんの直しを入れる（#748）。
決定（2026-12-25、平野さん）

* 優勝者の写真は、丸のまま直径 64px に大きくする（枠を狭める案・動画と同じ横長に切り抜く案・84px の丸は選ばなかった）。左の枠の幅は今のまま
* 「書籍」は新着から外す。記事の「新刊紹介」と重複するため。新刊紹介の記事が無い本が、トップのどこにも出なくなるのは、その仕様でよい

前提（チャット側。平野さんの決定ではない）

* 次は、チャット側の形として平野さんに示し、異論の無かったもの:
   * 購読用のフィード（/feed.xml）からも書籍を外す
   * 「R_更新情報」への書籍の自動の書き足しを止める。シートに今ある書籍の行は消さずに残す
   * 「今日は何の日？」の書籍の発売日と、連盟プロの個別ページの書籍は変えない
* チャット側の判断:
   * 種類「書籍」の行は、シートで「表示」が Y でも新着・JSON・フィードに出さない。今ある Y の行のために毎朝の警告が増えないようにする
   * 書籍を外して使わなくなった部品・データの読み込み・検査は残さず消す（ほかの面が使うものは残す）。楽天のクレジットは、今の決まり（docs/notes/top-page.md「書籍」）に照らして、要るときだけ出す
   * 写真の無い・読めないときの頭の1字の丸も 64px にそろえる。優勝者が2人以上の期で、枠からはみ出さず字の左端がそろう形は Code が決める
   * ほかの面（道場部ゲスト・今日は何の日？）の丸い写真は 40px のまま

手順

1. CHAT-1225-TTK-05 のログの状態の末尾に「/ 続き: CHAT-1225-TTK-06」を足す。上の2点を直し、docs/notes（updates-feed.md・top-page.md）の説明もそろえる
2. 幅 390px と PC の幅、明るい・暗い配色で、崩れ・粗い写真が無いこと、1行の高さが TTK-05 の形から大きく変わらないことを確かめる（前後の高さを報告に書く）
3. 作業ブランチのプレビューで見られるようにして、判断待ちで止まる

止まる条件

* トップの、「新着」のほかの面の中身・並びが変わる
* 未マージの work/ ブランチが同じ行・関数・節を変えていて、試しに合わせると（`git merge-tree`）コードが衝突する、または検査が落ちる場合: work/1221-top との衝突だけなら止まらずに進める。ほかのブランチとの衝突なら止まる（自動で合わさって検査が通るなら止まらず、ログに書く。docs/decisions・docs/logs の追記どうしの衝突は数えない。試すのは着手前、#277）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。「新着」に出る行の全件（日付・種類・題）を書く
* 「判断が必要なこと」は、この形でマージしてよいかの1つにする
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1225-TTK-06.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 03d8ec13）: https://github.com/retroeater/mj-logs/tree/main/guide/03d8ec13

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/03d8ec13/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/03d8ec13/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/03d8ec13/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/03d8ec13/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/9cd44950.md
