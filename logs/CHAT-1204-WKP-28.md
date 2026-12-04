# CHAT-1204-WKP-28

- 着手日時: 2026-12-04
- 対象issue: #711
- ブランチ: work/1204-wkp
- 着手時HEAD: a5e148115

## 指示

【Claude作成】Claude Code 向け指示：#711 の見回りのジョブの続き（自己レビュー2回目の提案 (2-1)〜(2-3) を直し、条件を満たせばマージする） Chat-Ref: CHAT-1204-WKP-28 マージ: 承認済み（チャットで。下の「止まる条件」の機械的な条件をすべて満たすときだけ。1つでも満たさなければマージせず止まる） 作業ブランチ: クラウドセッションで実行する。未マージの work/1204-wkp を続けて使う（CHAT-1204-WKP-27 の判断待ちの続きのため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。取り込みで生成物でない文書が衝突したとき、両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」） 貼る時機: いつでも（できれば 2026-12-05 03:30 JST までにマージを終える。04:00 JST の run-daily から効かせるため） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1204-wkp の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確かめ、一致しなければ作業せず報告する。 （続きの指示）CHAT-1204-WKP-27 のログの `## 報告` の状態の末尾に `/ 続き: CHAT-1204-WKP-28` を足す（docs/logs/CHAT-1204-WKP-27.md。この指示の最初のコミットで）。

目的
CHAT-1204-WKP-27 で作った見回り（#711）の、自己レビュー2回目の提案のうち (2-1)〜(2-3) を直し、マージする。
決定（2026-12-04、平野さん）

* WKP-26・27 の「決定」はそのまま
* run-daily を作業ブランチで手動実行して経路を確かめた（平野さんが GitHub の画面から起動。下の前提）。マージの前の確かめはこれで済みとする
* 自己レビュー2回目の (2-1)〜(2-3) は、この続きの指示で直してから、同じ指示でマージする（下の条件で承認）

前提（チャット側。平野さんの決定ではない）

* 平野さんの手動実行: run-daily の run 47328415701（workflow_dispatch、work/1204-wkp の a5e148115、2026-12-04 11:47〜12:00 UTC）は success。`builds / patrol` success・`builds / notify` skipped・`logs` はその後に success。作業ブランチに bot のコミットは入っていない（チャット側が 2026-12-04 に REST で確かめた）
* 直すもの（WKP-27 のログ「自己レビュー」の2回目の表）:
   * (2-1) 猶予（30分）の判定を見回りの開始の時刻に固定し、境目（開始の25分前の push など）のテストを足す
   * (2-2) スクリプトの説明に残る「毎朝の運行の最後に」の語を、今の置き場所に合わせて直す
   * (2-3) `http.client.IncompleteRead` で「確かめられず」になるテストを足す
   * (2-4) は直さない（actions_status.py と共通の `retryable` の挙動で、この差分で生じたものではない）
* 直しは判定のスクリプトとテスト（と説明の文書）だけで、ワークフロー（run-daily.yml・見回りのワークフロー）は変えない見込み。ワークフローを変える必要が出たら止まる（上の手動実行の確かめが効かなくなるため）

手順

1. #711 に他セッションの着手中コメントが無いことを確かめ、着手中のコメントを書く。WKP-27 のログ `## 経過` の「自己レビュー」「最終のコード（44dee9b34）での手動実行」「マージ後の最初の予約の起動で見えるはずの形」を読む
2. (2-1)〜(2-3) を直し、テストを足す。直した差分だけで docs/notes/self-review.md の自己レビューを受け、指摘の扱いを表にする
3. 作業ブランチで見回りだけを手動実行（dry_run 真）し、WKP-26・27 と同じ2つの確かめ（2026-12-02 18:00〜12-03 06:00 UTC で check-run 143701871485・143723500387 の2件をちょうど見つける／失敗の無い直近の期間で0件）をする。止まる条件に当たらなければマージする。#711 に経過のコメント（入れたもの・マージのコミット・最初の予約の起動）を書き、閉じない。マージ後の最初の予約の起動（run-daily）の日時と、そこで見回りがどう見えるかを報告に書く（WKP-27 の「見えるはずの形」から変わった点があれば書く）

止まる条件

* 他セッションの着手中コメントが #711 にある、または #711 が closed
* 直しにワークフロー（.github/）の変更が要る
* 次のマージの条件のどれかを満たさない（満たさなければマージせず止まり、結果をログに書く）:
   * テスト（`python3 -m unittest discover -s scripts/tests`）がすべて通る
   * 手順3の2つの確かめ（2件をちょうど見つける／0件）
   * 直した差分（44dee9b34 の後）に、自己レビューで「要修正」の指摘が残っていない
   * WKP-27 の後の差分が、見回りのスクリプトとテスト・scripts/check_build_failure.py（使うときの関数の切り出し）・見回りを説明する文書（docs/notes/github-actions.md・docs/notes/cloudflare.md の該当の項）・docs/decisions/automation.md・作業ログに収まる
* 手動実行で外の API の一時的な失敗（時間切れ・5xx）が出たら、失敗したジョブだけを1回再実行し、success なら止まらない
* 取り込みで、上の範囲の外の衝突が出る
* マージ後の check-run の失敗: 今回の変更による失敗なら止まる。書く時点の mj-logs の actions/morning.md の1節に出ている失敗と同じジョブ・同じメッセージの失敗は無関係として止まらない。無関係と判断した失敗は原因を報告に書いて残りの手順を進める
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1204-WKP-28.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 対応中
- ブランチ: work/1204-wkp
- ログ: https://github.com/retroeater/mj/blob/work/1204-wkp/docs/logs/CHAT-1204-WKP-28.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1204-wkp
- 確認用URL: なし
- マージ: 未
- issue: #711
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 686ccf2d）: https://github.com/retroeater/mj-logs/tree/main/guide/686ccf2d

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/686ccf2d/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/686ccf2d/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/686ccf2d/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/686ccf2d/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/686ccf2d/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/686ccf2d/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/23d19364.md
