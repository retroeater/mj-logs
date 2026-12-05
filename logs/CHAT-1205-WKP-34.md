# CHAT-1205-WKP-34

- 着手日時: 2026-12-05
- 対象issue: #564・#713
- ブランチ: work/1205-wkp
- 着手時HEAD: 925916d6e

## 指示

【Claude作成】Claude Code 向け指示：check-assets の Worker のテストを「作業ブランチが workers/ を変えたときだけ」に絞る（CHAT-1205-WKP-33 の続き） Chat-Ref: CHAT-1205-WKP-34 マージ: 判断待ちで止まる 貼る時機: CHAT-1205-WKP-33 の判断待ちの後 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1205-wkp の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。未マージの work/1205-wkp を続けて使う（CHAT-1205-WKP-33 の変更の上に直すため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。取り込みで生成物でない文書が衝突したときは、両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解いてよい（解いた後の該当箇所をログに引用する）。それ以外の衝突は解かずに止まる

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。CHAT-1205-WKP-33 のログの `## 報告` が「判断待ち」であることを確かめ、違えば止まる。

目的
CHAT-1205-WKP-33 の報告で、check-assets で毎回 Worker のテストを回すと月 約 +350分になること、データが進んで cloudflare の上の Worker のテストが落ちた日は全系列の作業ブランチの check-assets が落ちることが分かった。check-assets の側を、作業ブランチ自身が workers/ を変えたときだけに絞る。
決定（2026-12-05、平野さん）

* check-assets で Worker のテストを回すのは、作業ブランチが workers/ を変えたときだけにする（WKP-33 の報告の使用量と、全系列のマージが止まる欠点を見て決めた）
* run-daily のジョブと #713 への知らせは WKP-33 のまま
* マージは判断待ちで止める（平野さんの run-daily の手動実行の後に、チャット側がマージの指示を出す）

前提（チャット側。平野さんの決定ではない）

* 「workers/ を変えた」は、push の差分ではなく作業ブランチ自身の差分（例: `git diff --name-only origin/cloudflare...HEAD -- workers/`）で見る案。push の差分（`paths:`）で見ると、cloudflare を取り込んだ merge のコミットに bot のデータの変更（workers/ask/data*.json）が入り、全系列で動いてしまう（要確認。実物の check-assets の作りに合わせて方法を選び、選んだ理由をログに書く）。checkout の深さで差分が取れないなら、その分の取得も含めて決める
* docs/notes/security.md の道具の表の「Worker のテスト」の行（ask と scheduler だけ・1秒未満）を実物（3つの Worker・CI での所要）に直す（WKP-33 の報告の「判断が必要なこと」）
* WKP-33 で直した文書（docs/notes/github-actions.md・CLAUDE.md・docs/decisions/automation.md・#713 の本文など）の check-assets の説明が、絞った後の形と合うように直す。#713 の本文は run-daily の知らせ先なので、check-assets の記述があれば直す（本文の更新は可。状態・ラベルは変えない）

手順

1. CHAT-1205-WKP-33 のログの `## 報告` に、状態の末尾 `/ 続き: CHAT-1205-WKP-34` を足す。`git branch -r --no-merged origin/cloudflare` の各ブランチと cloudflare の差に check-assets.yml があるかを見てログに書く。check-assets の今の Worker のテストの段を読み、上の「前提」の方法を実物で1回試してからログに書く
2. check-assets の Worker のテストを、作業ブランチが workers/ を変えたときだけ動く形にする。上の「前提」の文書・#713 の本文を直す。決定を docs/decisions/automation.md に記録する（WKP-33 の記録を置き換える形でよい）。Python・node のテストを全部回す
3. 確かめ: (a) workers/ を変えない push で、check-assets の Worker のテストが動かない（skip）ことを run で確かめる (b) workers/ を変える一時のコミット（コメント1行など）で動いて success、戻すコミットの差分がその分だけ (c) cloudflare を取り込んだだけの状態（作業ブランチ自身に workers/ の変更が無い）で動かないこと（取り込むものが無ければ、方法の上でそうなる理由をログに書く）(d) Actions の使用量の見込みを WKP-33 と同じ数え方で出し直す（check-assets の分、run-daily の分、合計）。#564 に、絞ったことと、平野さんに頼む run-daily の手動実行は WKP-33 のコメントのとおりで変わらないことを短くコメントする（本文・状態・ラベルは変えない）。そこで判断待ちで止まる

止まる条件

* CHAT-1205-WKP-33 のログが判断待ちでない
* 未マージの work/ ブランチが check-assets.yml の同じ段を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く）
* 確かめ (a)〜(c) のどれかが通らない（一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない）
* 差分に、WKP-33 の差分の範囲・docs/notes/security.md の該当の行・このログ以外が入った

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1205-WKP-34.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 対応中
- ブランチ: work/1205-wkp
- ログ: https://github.com/retroeater/mj/blob/work/1205-wkp/docs/logs/CHAT-1205-WKP-34.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1205-wkp
- 確認用URL: なし
- マージ: 未
- issue: #564・#713
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj a64d340e）: https://github.com/retroeater/mj-logs/tree/main/guide/a64d340e

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/a64d340e/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/a64d340e/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/a64d340e/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/a64d340e/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/a64d340e/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/a64d340e/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/5001d2a1.md
