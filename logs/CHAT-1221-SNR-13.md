# CHAT-1221-SNR-13

- 着手日時: 2026-12-21
- 対象issue: #792
- ブランチ: work/1221-snr-history
- 着手時HEAD: b6b86a3bad

## 指示

【Claude作成】Claude Code 向け指示：X の数値の月ごとの履歴を SNS ブックに持ち、「ランキングに載せない」印を足す（12/21 の値を最初の月として写す。CHAT-1221-SNR-11 の続き）
Chat-Ref: CHAT-1221-SNR-13
マージ: 承認済み（チャットで。条件は「止まる条件」）
貼る時機: いつでも（CHAT-1221-SNR-11 の判断待ちの後。CHAT-1221-SNR-12 とは別のセッションで並行してよい）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1221-snr-history の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1221-snr-history を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
選手「SNS」ページ（#792）で「3か月・1年の増加」のランキングを出すために、連盟プロの X の数値を月ごとの履歴として SNS ブックに持つ。X の規約の削除の定めを満たす仕組みと、本人の求め・掲載を望まない人を外す印をあわせて入れる。
決定（2026-12-21、平野さん）

* CHAT-1221-SNR-11 の判断待ちへの回答: 履歴は案 B（SNS ブックに履歴のシートを足す）にする。保存期間の上限は定めない（保存し続ける）。本人から求められたら消す。2026-12-19 の「前回の値だけを持つ」（docs/decisions/sns.md の CHAT-1219-SNR-02 の節）を置き換える
* アカウントが消えた・非公開・凍結になったことに気づくのは、月1回の取得のときでよい（週1・毎日の確かめは足さない）
* 本人から削除を求められた人と、ランキングへの掲載を望まない人は、SNS ブックに足す「ランキングに載せない」列の印で扱う。印の付いた人は、取得・保存・ランキングのすべてから外し、履歴の行も消す。プロフィールの X のリンクは残す
* Developer Console のアプリ（retroeater-mj）の説明を、月1回の取得・月ごとの履歴・増加を含む上位のランキングの掲載・削除の扱いを書いた文（126字）に平野さんが更新した（2026-12-21 21時台。平野さんの申告と編集の画面のスクリーンショット）
* 12/21 に取った値（【5】の最新）を、X API を呼ばずに履歴の最初の月として写す
* この指示のマージは、次の4つをすべて満たすことを条件に承認する: (1) テストがすべて通る（履歴の追記、状態が変わった人・印の付いた人の行の削除、今の【5】の読み方が変わらないこと。確かめる対象を外すと落ちることも確かめる） (2) 作業ブランチの dry-run（X API を呼ばず、シートに書かない）が成功し、対象が 800〜900人の内。書く予定の履歴の行数を出す (3) ページの生成物に差分が出ない (4) 2027-01-01 02:00 JST の月次より前にマージが済む
* マージの後、12/21 の値の写し（シートへの書き込み。X API は呼ばない）を cloudflare で1回だけ行う

前提（チャット側。平野さんの決定ではない）

* X の規約の調べは CHAT-1221-SNR-11 のログの経過「2. X の規約」「3. 持つ場合の形の案」にある。要点: Developer Agreement IV.B により、消えた・非公開・凍結・差し止めになった X Content は、できるだけ早く（求められたら24時間以内に）消す。I.12 により、保存した値から作ったもの（過去の月の値・増加）も含めて、その人の行をすべて消す。Restricted uses「Redistribution of X content」により、取った値をそのまま公開しない（履歴のシートは非公開のまま。リポジトリに置かない）
* チャット側の案（実物に合わせて変えてよい）: 履歴のシートは1人1か月1行（取得日・名前・X数値ID・数の項目）。消すのは、その月の書く実行で値を書かない状態になった人（非公開・凍結・アカウントなし・数値 ID が前と違うなど。「取得済み(アカウント名の変更)」は値を書くので残す）、取得の対象から外れた人、「ランキングに載せない」の印の付いた人。12/21 の写しは、取得日が今日でも同じ日の行を重ねて足さない形にする
* 列・シートの置き場所と、平野さんのシートの手作業が要るかは、`docs/notes/sheet-instructions.md` と `docs/notes/sns-book.md` の決まりに従って Code が決める。手作業が要るなら、実装の前に止まって、どのシートのどの列に何を入れるかを1列1行の手順で報告する
* 今のコードの形は cloudflare（CHAT-1221-SNR-10 のマージ 1100c794ff 以降）の `scripts/fetch_x_metrics.py`（`HEADER`・`previous_rows()`・`build_rows()`・`targets()`）にある。CHAT-1221-SNR-12 は作業ブランチ work/1221-snr-agg だけで同じファイルに集計を足すが、マージしない
* 毎日の SNS ブックの更新（`update-sns-book.yml` の mode update）が、X が消えた人を見つけているかは、チャット側は確かめていない（要確認）

手順

1. 確かめ: SNR-11 のログの `## 報告` の状態の末尾に `/ 続き: CHAT-1221-SNR-13` を足す。#792 の state を REST で引く。上の「前提」のコードの形を実物で確かめる。`git branch -r --no-merged origin/cloudflare` の各ブランチと cloudflare の差に `scripts/fetch_x_metrics.py`・`docs/notes/sns-book.md` があるかを見る（work/1221-snr-agg の集計の分岐はログに書くだけでよい）。毎日の更新が X の「アカウントなし」「凍結」を見つけて SNS ブックのどこかに書いているかを、スクリプトとワークフローで調べ、ログに書く（変えない）
2. 実装と作業ブランチでの確かめ: 履歴のシートの読み書き・削除、「ランキングに載せない」列の読み取り（印の付いた人を取得の対象から外す）、12/21 の値の写しの入口（X API を呼ばない）を足す。テストを足す。`docs/notes/sns-book.md`「X の数値」に履歴のシートと印の列、消す決まりを書く。作業ブランチで `update-sns-book.yml` を mode `metrics`・`dry_run` 真で実行し、X API を呼ばない・シートに書かない・対象が 800〜900人の内・書く予定の履歴の行数を確かめる。ページの生成物の差分を確かめる
3. マージと12/21 の値の写し: 条件をすべて満たしたらマージし、本番に入ったことを確かめてから、cloudflare で写しを1回だけ行う。書いた履歴の行数・取得日・除いた人数（状態ごと・印ごと）をログに書く。#792 に、ログの `## 経過` の節を指してコメントする

スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる
止まる条件

* 前提のコードの形が実物と食い違う
* 平野さんのシートの手作業が要る（実装の前に止まり、手順を報告する）
* 未マージの work/ ブランチ（work/1221-snr-agg を除く）が `scripts/fetch_x_metrics.py` の `HEADER`・`previous_rows()`・`build_rows()`・`targets()` を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
* マージの条件（決定の (1)〜(4)）を1つでも満たさない（マージも写しもせずに止まる）
* dry-run や写しの実行が X API を呼ぶ道筋に入る（呼ぶ前に止まる）
* 写しの行数が、【5】の「取得済み」の人数（12/21 の取り直しで 853）から ±5 を超えて違う（書いた行は消さずに報告する）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1221-SNR-13.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj b221798f）: https://github.com/retroeater/mj-logs/tree/main/guide/b221798f

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/b221798f/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/b221798f/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/b221798f/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/b221798f/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/b221798f/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/b221798f/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/b221798f.md
