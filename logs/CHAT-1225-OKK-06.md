# CHAT-1225-OKK-06

- 着手日時: 2026-12-25
- 対象issue: #234
- ブランチ: work/1225-okk-top
- 着手時HEAD: 63bace2fb8

## 指示

【Claude作成】Claude Code 向け指示：WRCリーグ・WRC-Rリーグのトップの保持者の行の文字を短くし、CHAT-1225-OKK-04・OKK-05 の変更をマージする
Chat-Ref: CHAT-1225-OKK-06
マージ: 承認済み（チャットで）
貼る時機: いつでも（CHAT-1225-OKK-05 は判断待ちで止まっている）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1225-okk-top を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1225-okk-top の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。未マージの work/1225-okk-top を続けて使う（CHAT-1225-OKK-04・CHAT-1225-OKK-05 の変更をマージするため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1225-OKK-05 で止まった文字の折り返しを直し、4大会のトップと、個人成績・AI 検索の決定戦の結果の直しを本番に入れる。
決定（2026-12-25、平野さん）

* WRCリーグ・WRC-Rリーグの保持者の行の小さい字は「現タイトルホルダー・第19期の結果」の形にする（期は大会ごとの最新）。採らなかった案: 「現タイトルホルダー・第19期 決勝の結果」のまま、幅の狭いスマホで3行に折れるのを許す
* CHAT-1225-OKK-04・CHAT-1225-OKK-05 の変更は、この直しを入れてマージしてよい

前提（チャット側。平野さんの決定ではない）

* 鳳凰戦・女流桜花の行の文字は「…決定戦の結果」のまま変えない（360px で2行に収まっている）
* シートの「結果」が「残留」なのに決勝に名前がある2件（CHAT-1225-OKK-05 の仮置き）は、シートの値のままマージしてよい
* 2026-12-25 19時台にチャット側が試したところ、work/1225-okk-top と cloudflare は衝突なしで合わさった

手順

1. origin/cloudflare を取り込み、WRCリーグ・WRC-Rリーグの文字とテストを直し、関係するページを再生成する
2. テスト・検査・自己レビュー（この指示の差分だけ）を通し、ブラウザで WRCリーグ・WRC-Rリーグのトップが 360px・明と暗で2行に収まることを確かめる
3. `docs/logs/CHAT-1225-OKK-05/` の画像を消し、CHAT-1225-OKK-04・CHAT-1225-OKK-05 のログの状態の末尾に「 / 続き: CHAT-1225-OKK-06」を足し（既に続きの番号があれば、それを残す）、決定を docs/decisions に足してからマージする。マージの後、本番の4大会のトップと、仲田加南（女流桜花 第14期「決定戦」）・佐々木寿人（鳳凰戦 第41期「決定戦」）・白鳥翔（鳳凰戦 第42期「優勝」）の成績のデータを確かめ（15分で本番が古いままなら「未確認の項目」に回して完了にする）、#234 にコメントする（閉じない）

止まる条件

* 自己レビューで、決定に無い形を選ばないと直せない要修正が出た（ほかの要修正は直して、docs/notes/self-review.md「収束」の上限の内で再レビューする）
* 取り込んだ後の cloudflare との差分に、次のほかの変化がある: CHAT-1225-OKK-04・CHAT-1225-OKK-05 とこの指示のコード・テスト・docs・ログ、4大会のトップ、女流桜花と鳳凰戦の個人成績のデータのうち優勝・決定戦の期の結果、両大会の AI 検索のデータ、`*.min.js`・`style.min.css`、sitemap の lastmod、アセットの版など再生成のたびに変わる既知の行、シートの変更で説明できる行（第21期女流桜花の成績〈#744〉を含む）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* 未マージの work/ ブランチが同じ関数の同じ行を変えていて、試しに合わせると（`git merge-tree`）コードが衝突するか、検査が落ちる（自動で合わさって検査が通るなら止まらず、ログに書く。docs の衝突は数えない）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1225-OKK-06.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 5b193500）: https://github.com/retroeater/mj-logs/tree/main/guide/5b193500

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/5b193500/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/5b193500/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/5b193500/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/5b193500/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/5b193500.md
