# CHAT-1225-OKK-03

- 着手日時: 2026-12-25
- 対象issue: #234
- ブランチ: work/1225-okk-rank
- 着手時HEAD: e509c339c6

## 指示

【Claude作成】Claude Code 向け指示：順位の動きの「初」を記録の部門だけ「新」に替え、CHAT-1225-OKK-02 の変更をマージする
Chat-Ref: CHAT-1225-OKK-03
マージ: 承認済み（チャットで）
貼る時機: いつでも（CHAT-1225-OKK-02 は判断待ちで止まっている）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1225-okk-rank を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1225-okk-rank の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。未マージの work/1225-okk-rank を続けて使う（CHAT-1225-OKK-02 の変更をマージするため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1225-OKK-02 で作った、個人成績の「優勝」・ランキングの優勝回数・順位の動きを、紛らわしい「初」を直したうえで本番に入れる。
決定（2026-12-25、平野さん）

* CHAT-1225-OKK-02 の変更は、見た目の画像を見たうえで、下の「新」への直しを入れてマージしてよい
* 1人が何行も載る記録の部門（期最高・節最高・連続の部門）で、前の期に無かった新しい記録の行に付く「初」を「新」に替える。初めて順位が付いた選手の「初」（通算など）は今のまま
* AI 検索で期の結果を答えるときも、優勝した期を「優勝」にそろえる（CHAT-1225-OKK-02 の「判断が必要なこと」への答え）。採らなかった案: 今のまま。作るのはマージの後の別の指示

前提（チャット側。平野さんの決定ではない）

* この指示では AI 検索を直さない。決定の記録だけを書く
* 2026-12-25 11時台に平野さんに伝えた、このままにする点: 文字だけを2倍にした WebKit の幅 360px で、期浮き率の表が 22px、通算が 4px 横にはみ出す
* 読み上げの「新しい記録」は今のままで「新」と合う

手順

1. origin/cloudflare を取り込み、「初」を「新」に替えてテストを直す。記録の部門だけが「新」、ほかの部門が「初」になることをテストで確かめる
2. 関係するページを再生成し、テスト・検査・自己レビューを通す。幅 360px の期最高のページ（女流桜花・WRC-Rリーグ）で、「新」の行が崩れないことをブラウザで確かめる
3. `docs/logs/CHAT-1225-OKK-02/` の画像を消し、CHAT-1225-OKK-02 のログの状態の末尾に「 / 続き: CHAT-1225-OKK-03」を足し、決定を docs/decisions に足してからマージする。マージの後、本番の女流桜花の優勝回数のページが開けることと、通算ランキングに順位の動きが出ることを確かめ（15分で本番が古いままなら「未確認の項目」に回して完了にする）、#234 に、女流桜花・WRCリーグ・WRC-Rリーグに入ったことをコメントする（#234 は閉じない）

止まる条件

* 自己レビューで、決定に無い形を選ばないと直せない要修正が出た（ほかの要修正は直して、docs/notes/self-review.md「収束」の上限の内で再レビューする）
* 取り込んだ後の cloudflare との差分に、次のほかの変化がある: CHAT-1225-OKK-02 とこの指示のコード・テスト・docs・ログ・`llms.txt`、女流桜花の個人成績・ランキングと AI 検索のデータ、WRCリーグ・WRC-Rリーグのランキング、サイトマップへの優勝回数のページの1行、`*.min.js`・`style.min.css`、sitemap の lastmod、アセットの版など再生成のたびに変わる既知の行、シートの変更で説明できる行（第21期女流桜花の成績〈#744〉が入っていれば、女流桜花の全ページと連盟プロの変化を含む）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* 未マージの work/ ブランチが同じ関数の同じ行を変えていて、試しに合わせると（`git merge-tree`）コードが衝突するか、検査が落ちる（自動で合わさって検査が通るなら止まらず、ログに書く。docs/decisions・docs/logs の追記どうしの衝突と、CHAT-1225-OKK-02 で確かめた work/1225-jwi との docs 3件の衝突は数えない）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1225-OKK-03.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 365cc33f）: https://github.com/retroeater/mj-logs/tree/main/guide/365cc33f

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/365cc33f/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/365cc33f/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/365cc33f/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/365cc33f/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/9cd44950.md
