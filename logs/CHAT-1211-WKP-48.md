# CHAT-1211-WKP-48

- 着手日時: 2026-12-11
- 対象issue: #564（#298 は経緯の参照）
- ブランチ: work/1211-wkp-ci
- 着手時HEAD: edf1c0bce5

## 指示

【Claude作成】Claude Code 向け指示：CHAT-1211-WKP-47 の続き。check-assets の paths に docs/ の .html を足してもう一度レビューし、マージする。遅いテストを手元で測って洗い出す（#564・#298） Chat-Ref: CHAT-1211-WKP-48 マージ: 承認済み（チャットで）。条件: (1) テスト（`python3 -m unittest discover -s scripts/tests`）が通る (2) 作業ブランチの確かめは、WKP-47 で済んだ3点（新しいブランチの最初の push で起動しない〈WKP-47 の確かめ〉・`scripts/` を変えた push でテストが回って success〈run 48680792124〉・手動の all〈dry_run〉で楽天・note の取得の段が動かず success〈run 48680809741〉）に加えて、`docs/` の `.html` だけを変えた push で check-assets が起動してテストが回り success になることを実物で確かめる。「ログ・決定だけの push で60秒未満の success」はマージ後の確かめに回す (3) cloudflare との差分（`git diff --name-only origin/cloudflare...HEAD`）が `.github/workflows/check-assets.yml`・`.github/workflows/regenerate-page.yml`・判定のスクリプトとそのテスト・docs/notes/github-actions.md の該当の項・CHAT-1211-WKP-46〜48 のログ・docs/decisions だけ (4) `.html` を直した後の差分を新しい文脈のサブエージェントにもう一度レビューさせ、直していない要修正が残らない。1つでも満たさなければマージせずに止まる 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1211-wkp-ci への push、作業ブランチでのワークフローの手動実行、cloudflare へのマージを許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。CHAT-1211-WKP-47 の work/1211-wkp-ci を続けて使う（未マージ）。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1211-WKP-47 の判断待ちに答えが出たので、`docs/` の `.html` の穴を直してマージする。あわせて、check-assets のテストを回す回（約8割）が課金2分のままなので、遅いテストを手元で測って洗い出す（報告だけ）。
決定（2026-12-11、平野さん）

* WKP-47 の自己レビューの要修正（`docs/` の下の `.html` だけを変えた push で check-assets が起動しない）を直す。paths に `'docs/**/*.html'` を足し、冒頭のコメントと docs/notes/github-actions.md の一覧の行も直す。直した後にもう一度レビューを受ける
* マージの条件 (2) の「ログ・決定だけの push で60秒未満の success」は、マージ後の確かめに読み替える（マージの前には構造上起こせないため。外れてもテストを回す側に倒れる作りで、害は課金が少し多くなるだけ）。マージ後、ログ・決定だけの作業ブランチが cloudflare を取り込んで push したときの check-assets の run で、「テストを回さない」と所要（課金1分）を確かめる
* 「1回を60秒未満」をさらに追うため、遅いテストを手元で測って洗い出す（Actions の分は使わない）。テストのコードは変えず、直すかどうかは結果を見て決める（回すテストをパスごとにさらに絞る案・ここで止める案は採らない）
* 上の「マージ:」の行の条件 (1)〜(4) をすべて満たしたら Code が cloudflare へマージしてよい（ほかの問いと分けて聞いた）

前提（チャット側。平野さんの決定ではない）

* WKP-47 の `## 報告` の「判断が必要なこと」の残りは、チャット側が次のように扱う（平野さんの判断を要しないもの）: docs/notes/books-covers.md と docs/notes/pro-pages.md の「週次と手動の all のときだけ取得」の記述は、案D と食い違うなら同じ指示で直してよい（差分の範囲 (3) に `docs/notes/books-covers.md`・`docs/notes/pro-pages.md` を足す。食い違わなければ直さない）。`--no-renames` の検査の当たり方・引用符付きのパスの件は、安全側に倒れるので見送りのまま
* 遅いテストの洗い出し: `python3 -m unittest discover -s scripts/tests` を手元で回し、テストのファイル（またはクラス）ごとの所要を測る（標準ライブラリだけで測る。新しいパッケージは入れない。測り方はログに書く）。上位10件と全体に占める割合、node のテスト（約20秒）の内訳も同じように。所要の大半を占めるものがあれば、速くする案（例: 実データ・大きなファイルを読むテストの共有、重複する生成の省略）を1案1行で `## 報告` の「判断が必要なこと」に並べる。全体に少しずつ遅いだけなら、その旨を書く
* WKP-47 の見込み: 月 約400分減（テストを回さない回が 940回中 152回）。案D は dry_run の all の1回で約2.5分減

手順

1. CHAT-1211-WKP-47 のログの `## 報告` の状態の末尾に `/ 続き: CHAT-1211-WKP-48` を足し、「判断が必要なこと」に回答（`.html` は直す、(2) の2点目はマージ後の確かめに読み替え、60秒未満は遅いテストの洗い出しから、レビューの提案の見送り3件の扱いは上の前提のとおり）を書く。決定を docs/decisions/automation.md に足す
2. `.html` の穴を直し、必要なら docs/notes/books-covers.md・pro-pages.md を直す。新しい文脈のサブエージェントに差分をレビューさせる（往復は2回まで）。`docs/` の `.html` だけを変えた push を起こし、check-assets が起動してテストが回り success になることを確かめる（run の ID をログに書く。確かめの push の中身は後で戻してよいが、戻しの push も check-assets を動かすので回数を最小にする）
3. 遅いテストを手元で測り、洗い出す
4. origin/cloudflare を取り込んで「マージ:」の行の条件を確かめ（確かめた一覧をログに書く）、`git push origin work/1211-wkp-ci:cloudflare` でマージする。#564 にコメントする（本文・状態・ラベルは変えない）。マージ後の確かめ（ログ・決定だけの作業ブランチの push）は、このセッションで起こせれば起こし、起こせなければ「未確認の項目」に書く

止まる条件

* 「マージ:」の行の条件のどれかを満たさない（満たさなかった条件と中身を書く）
* 未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare` で確かめる）が check-assets.yml か regenerate-page.yml の同じ箇所を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く）
* 取り込みで docs/decisions・docs/logs の末尾の追記どうし以外の衝突が出た（docs/notes/branch-operations.md が解き方を決めている衝突は除く）
* 遅いテストを測るのに新しいパッケージが要る（入れずに止まる）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。遅いテストの洗い出しの結果（上位と割合・案）を報告に書く
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1211-WKP-48.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj b1931a0c）: https://github.com/retroeater/mj-logs/tree/main/guide/b1931a0c

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/b1931a0c/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/b1931a0c/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/b1931a0c/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/b1931a0c/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/b1931a0c/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/b1931a0c/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/758a4759.md
