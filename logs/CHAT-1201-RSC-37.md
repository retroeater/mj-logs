# CHAT-1201-RSC-37

- 着手日時: 2026-12-01
- 対象issue: なし
- ブランチ: work/1201-rsc
- 着手時HEAD: 3f9ebd3e6

## 指示

【Claude作成】Claude Code 向け指示：Default のワークスペースに月の支出上限 $5 を付けたことを記録する（ドキュメントのみ） Chat-Ref: CHAT-1201-RSC-37 マージ: ドキュメントのみ（ログ・docs/decisions・docs/notes）なので完了報告のうえ cloudflare へ入れてよい 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1201-rsc の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1201-rsc を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1201-rsc origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」） 取り込みの衝突: 両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1123-RSC-36 の節で「別に決める」とした、Default のワークスペース（キー `mj-dojo-guest`）の月の支出上限を、平野さんが Console で付けた。決定と設定を記録する。あわせて、判断待ちのまま残っている RSC の前のログの状態を直す。
決定（2026-11-23、平野さん）

* Default のワークスペースに、2026-12-01 から月間支出上限 $5 を付ける（11月は既に $130 を使っていたため、リセットの後に設定する）

前提（チャット側。平野さんの決定ではない）

* （報告）平野さんが 2026-12-01 09:05 JST ごろに Console で設定した（スクリーンショット）: Default のワークスペースの月間支出上限 $5、$3 でワークスペースの管理者にメール通知、今月の使用 $0.00、2027-01-01（UTC）にリセット。メール通知の額 $3 はチャット側の目安を平野さんが採ったもの
* Default のワークスペースのキーは道場部ゲスト（sync-dojo-calendar）と X 投稿の変換（convert-x-posts）だけが使う（docs/notes/github-actions.md 138行付近。要確認）。ふだんの使用は月 $1 未満（CHAT-1123-RSC-35 の調べ）
* 書き場所の案: docs/decisions/automation.md の RSC の節の末尾に「## 2026-12-01（CHAT-1201-RSC-37）」、docs/notes/github-actions.md の「Claude API のキーの Secret」の項に Default の上限 $5 を足す（今の内容を読んでから。同じ趣旨の記述があれば置き換え・拡張してよい）
* RSC の前のログ: CHAT-1123-RSC-35 の状態は「判断待ち / 続き: CHAT-1123-RSC-36」（RSC-36 は完了）。CHAT-1115-RSC-31（未マージの work/1115-rsc-autowrite 上）の状態は「判断待ち / 続き: CHAT-1115-RSC-32 / 続き: CHAT-1115-RSC-33」で、RSC-33 で取り下げと答えた（作業は残っていない）。どちらも mj-logs の logs/ に残っている（チャット側が 2026-12-01 に見た。要確認）

手順

1. 上の決定と前提の（報告）を、docs/decisions/automation.md と docs/notes/github-actions.md に書く。CHAT-1123-RSC-36 の節の「上限を付けるかは別に決める」の行には「（2026-12-01 に $5 を付けた。CHAT-1201-RSC-37 の節）」の注記を足す（節の本文は書き換えない）
2. CHAT-1123-RSC-35 のログがまだあれば、状態を「完了」に、「判断が必要なこと」を「なし（回答: CHAT-1123-RSC-36・CHAT-1201-RSC-37）」に直す。CHAT-1115-RSC-31 のログ（work/1115-rsc-autowrite 上）の状態を「完了」に、「判断が必要なこと」を「なし（回答: CHAT-1115-RSC-33 で取り下げ。作業ブランチはマージしない）」に直し、そのファイルの2行だけを変えて work/1115-rsc-autowrite に push する（ほかのファイル・コミットは変えない。ブランチをマージしない）
3. 差分を見直し、決定の文と（報告）の値が前提と一致していることを確かめる

止まる条件

* 差分がこのログ・docs/decisions・docs/notes・手順2の2つのログの状態の行以外に出る
* docs に、Default のワークスペースの上限についてこの指示と矛盾する、より新しい記述（2026-12-01 以降）がある
* work/1115-rsc-autowrite に、RSC-31 のログ以外の新しいコミット（2026-11-15 より後）がある（ほかのセッションが使っている見込み。止まる）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）
* コミットの件名・本文に、閉じるキーワード（close・fix・resolve とその活用形）の直後の `#番号` を書かない（push の前に確かめる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、行が無くても完了報告のうえマージしてよい）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1201-RSC-37.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 436b4d0d）: https://github.com/retroeater/mj-logs/tree/main/guide/436b4d0d

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/436b4d0d/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/436b4d0d/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/436b4d0d/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/436b4d0d/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/436b4d0d/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/436b4d0d/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/3f9ebd3e.md
