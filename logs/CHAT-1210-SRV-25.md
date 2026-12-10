# CHAT-1210-SRV-25

- 着手日時: 2026-12-10
- 対象issue: #734（段3②の続き）
- ブランチ: work/1210-srv
- 着手時HEAD: e4bec08d5e（CHAT-1210-SRV-24 の判断待ちの最後。origin/cloudflare を含む）

## 指示

【Claude作成】Claude Code 向け指示：CHAT-1210-SRV-24 の続き（印刷では帯を出さない・辞書の CSS の `media` を外す）を直し、SRV-23・24 と合わせて cloudflare へマージする
Chat-Ref: CHAT-1210-SRV-25
マージ: 承認済み（チャットで）
作業ブランチ: クラウドセッションで実行する。未マージの work/1210-srv を続けて使う（CHAT-1210-SRV-23・24 の判断待ちの直しに続けてマージするため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1210-srv を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1210-srv の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確かめ、一致しなければ作業せず報告する。work/1210-srv に CHAT-1210-SRV-23・24 の直しが入っていなければ止まる。

## 目的

CHAT-1210-SRV-24 の「判断が必要なこと」2件に平野さんが答えたので、その答えのとおりに直し、SRV-23（Bootstrap の CSS を外す）・SRV-24（印刷にも `style.css` を当てる・クレジットの行）と合わせて cloudflare へマージする。

### 決定（2026-12-10、平野さん）

- 印刷では、どのページでも帯（ナビ）を出さない（案B。`@media print` で帯を隠す。表のページだけ帯の固定を外す案A は採らない。紙ではナビが働かないため）
- `scripts/generate_resource_dictionary.py` が `resource_dictionary.css` を読む `<link>` の `media="screen"` を外す（案A。変えるのはその属性だけ。今回は触らない案B は採らない。印刷で画面と同じものが隠れるよう、`style.css` とそろえるため）
- マージは、CHAT-1210-SRV-23 と同じ「止まる条件」に当たらなければ承認済みとする（SRV-23 のマージを承認済みとした 2026-12-10 の答えと、上の2件の答えによる）

### 前提（チャット側。平野さんの決定ではない）

- チャット側の判断: 変えるのは、(1) `style.css` の `@media print` に帯を隠す規則を足す（対象は帯の `<nav>`。古いナビと帯の両方に当たる選び方にし、画面の規則には触れない） (2) `scripts/generate_resource_dictionary.py` の `media` の削除と、辞書のページの再生成 (3) それらを名指しするテストの直し (4) docs/decisions/site-review.md への記録。印刷で帯を隠したことで上の余白が不自然になるページがあれば、`@media print` の中で余白を直してよい（足した規則は報告に書く）
- 辞書のページの受け持ちの系列のファイルは、`media` の属性を消すことのほかは変えない

## 手順

1. 未マージの work/1210-srv を用意し、origin/cloudflare を取り込む（「作業ブランチ」の行のとおり）。取り込みで生成物でない文書が衝突したとき、両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突は除く）。生成物の衝突は、取り込んだ後に再生成して解く。
2. 「前提」の (1)〜(4) を行い、要るページを再生成する。`python3 -m unittest discover -s scripts/tests` を回す。docs/logs/CHAT-1210-SRV-24.md の `## 報告` の状態の末尾に ` / 続き: CHAT-1210-SRV-25` を足す（`## 指示` 欄は変えない）。
3. CHAT-1210-SRV-23 と同じ代表13ページ・幅・配色・フォーカスで画面を撮り、SRV-24 の after と比べる（画面は変わらないはず。ノイズの扱いは SRV-23 と同じ）。印刷の表示で、SRV-24 の5ページに表の2ページ（`rh_results.html`・`rh_results_detail.html`）と辞書のページを足した8ページを撮り、どのページの印刷にも帯・隠し文字・スキップリンク・辞書の案内文が出ていないことを確かめて、画像の要点をログに書く。差分をサブエージェントに1回レビューさせる（docs/notes/self-review.md。観点: 印刷の崩れ・画面への影響・受け持ちの外の変更）。要修正が出たら、直さずに止まる。
4. 確かめる: (a) テストがすべて通る (b) 画面の撮り比べでノイズのほかに違いが無い (c) 8ページの印刷で、帯・隠し文字・スキップリンク・辞書の案内文が出ていない (d) コンソールに新しいエラーが無い (e) 差分が SRV-23・24 の範囲と「前提」の (1)〜(4)、再生成の生成物、docs/logs・docs/decisions だけ。すべて満たしたら、docs/decisions/site-review.md に `## 2026-12-10（CHAT-1210-SRV-25）` の節で「決定」を書き、CLAUDE.md「ブランチ運用」の手順で cloudflare へマージする。マージの後に、本番の `/` と `/pro/` で bootstrap.min.css を読んでいないこと・そのファイルが 404 になること・`style.css` の `<link>` に `media` が無いことを確かめる。#734 に段3②の完了をコメントする。

## 止まる条件

- 「指示」欄の末尾がこの指示文の末尾と一致しない。work/1210-srv がリモートに無い、または SRV-23・24 の直しを含まない
- 手順3のレビューで要修正が出た。手順4の (a)〜(e) のどれかを満たさない
- ほかの系列の受け持ちのファイルを、`media` の属性を消すほかに変える必要が出た（変えずに止まる）
- 取り込みで、上の手順1で解き方を決めていない衝突が出た
- 再生成で、Sheets API の 429 などによりページが欠けた
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件

- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（画面と印刷の撮り比べの結果の表、`style.css` に足したバイト数、ページあたりの読み込みの減りを含める）
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1210-SRV-25.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 0章: 指示欄の末尾が指示文の最後の行と一致。同じ Chat-Ref のコミットなし。雛形の行の欠けなし。work/1210-srv はリモートにあり、SRV-23（b38b0c374e）・SRV-24（b6ef3f3815）の直しを含む。origin/cloudflare は HEAD の祖先で、取り込みは要らなかった

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj cb742044）: https://github.com/retroeater/mj-logs/tree/main/guide/cb742044

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/cb742044/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/cb742044/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/cb742044/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/cb742044/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/cb742044/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/cb742044/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/2abef613.md
