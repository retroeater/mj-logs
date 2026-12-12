# CHAT-1213-RSC-52

- 着手日時: 2026-12-13
- 対象issue: #388
- ブランチ: work/1213-rsc（調べのコードと実行。マージしない）・work/1213-rsc-log（ログと決定）
- 着手時HEAD: a8eabc62ca（work/1213-rsc に origin/cloudflare を取り込んだもの）

## 指示

【Claude作成】Claude Code 向け指示：CHAT-1213-RSC-51 の続き。ワークスペースの上限を上げたので、出演映画の調べの試し（30人、上限 $3）を回す Chat-Ref: CHAT-1213-RSC-52 マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい〈調査だけの指示〉（このログ・決定の記録・CHAT-1213-RSC-51 のログの直しだけを work/1213-rsc-log から入れる。work/1213-rsc のコードはマージしない） 作業ブランチ: クラウドセッションで実行する。未マージの work/1213-rsc を続けて使う（種別 M・N のコードがあるため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。ログと決定は work/1213-rsc-log を使い、マージ済みなら origin/cloudflare から作り直す（`checkout -B` は使わない） 作業ブランチの片付け: work/1213-rsc-log は削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）。work/1213-rsc はマージせず、削除もしない 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1213-rsc と work/1213-rsc-log の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1213-RSC-51 は、ワークスペース ryoei-pro-oneoff の利用の上限に届いていて、Claude API の要求が1回も通らずに中断した。平野さんが上限を上げたので、RSC-51 の手順2〜4（平野良栄の1人の試し → 30人 → 記録）をそのまま行う。
決定（2026-12-13、平野さん）

* ワークスペース ryoei-pro-oneoff の月の上限を $30 から $120 に上げた（01:02 のスクリーンショット: 使用済み $63.58・上限 $120。組織は使用済み $64.06・上限 $200）。12/17 に、調べものが終わっていれば $30 に戻すかを決める
* 試しと全員で、出演映画の調べに使う額は約 $45 までの見込み（この試しの上限は RSC-51 のとおり $3）
* RSC-51 の判断待ち1への回答: 上限を上げる（別のキー・1月まで待つ、は採らない）

前提（チャット側。平野さんの決定ではない）

* RSC-51 の「決定」「前提」「手順」「止まる条件」はそのまま生きる（CHAT-1213-RSC-51 のログの `## 指示`）。この指示はその続きで、違うのは次の点だけ
* RSC-51 で、種別 N の差分のレビュー（新しい文脈のサブエージェント）がまだ。回す前にレビューし、要修正は直してから回す
* HTTP 400 の本文を出す一時の直し（0230dad831）は、この一度きりのブランチでは残してよい

手順

1. CHAT-1213-RSC-51 のログの `## 報告` の状態の末尾に `/ 続き: CHAT-1213-RSC-52` を足す（手順4で work/1213-rsc-log から入れる）。種別 N の差分をレビューし、要修正を直す（テストが通ること）
2. RSC-51 の手順2・3のとおり、平野良栄の1人で試してから30人で回し、RSC-51 の手順3の項目と表をこのログの `## 経過` に書く。分岐:
   * また利用の上限・クレジット不足のエラーが返った → その応答の本文を書いて止まる（ほかのキーは試さない）
   * 平野良栄のマインドアスリート（Mind Games）が拾えない → 止まらず30人を回し、報告の「判断が必要なこと」に書く
3. RSC-51 の手順4のとおり、work/1213-rsc-log でこのログと RSC-51 のログの直しを入れ、上の「決定」を docs/decisions/pros.md の末尾に「## 2026-12-13（CHAT-1213-RSC-52、…、#388）」の節で書き、cloudflare へマージする。#388 に試しの人数・当たりの数・実額だけをコメントする（本文・状態・ラベルは変えない）

止まる条件

* RSC-51 の止まる条件のどれか（実額が $3 に届いた、シートへの書き込みが動いた、など）
* 手順2の分岐で止まるとき
* work/1213-rsc-log の差分が、このログ・CHAT-1213-RSC-51 のログ・docs/decisions/pros.md の外に出る
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり（work/1213-rsc-log だけ。work/1213-rsc はマージしない）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1213-RSC-52.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 4dca7c9e）: https://github.com/retroeater/mj-logs/tree/main/guide/4dca7c9e

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/4dca7c9e/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/4dca7c9e/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/4dca7c9e/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/4dca7c9e/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/4dca7c9e/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/4dca7c9e/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/8e08a9fa.md
