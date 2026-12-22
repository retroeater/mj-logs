# CHAT-1222-SNR-18

- 着手日時: 2026-12-22
- 対象issue: #792
- ブランチ: work/1221-snr-agg
- 着手時HEAD: 1546f8d268

## 指示

【Claude作成】Claude Code 向け指示：【5】X数値の集計を作業ブランチの dry-run で1回出し、値は private の Actions の実行の出力だけに残す（CHAT-1221-SNR-12 の続き。X API は呼ばない。コードはマージしない）

Chat-Ref: CHAT-1222-SNR-18

マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい（集計のコードは作業ブランチだけに置き、cloudflare に入れない）

貼る時機: いつでも（CHAT-1221-SNR-12 の判断待ちの後。SNR-12 と同じセッションでよい）

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1221-snr-agg の push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。未マージの work/1221-snr-agg を続けて使う。今の cloudflare（SNR-13〜17 の変更を含む）を merge で取り込んでから集計を足す（rebase しない）。リモートに無ければ新しく作る（手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）

作業ブランチの片付け: 作業ブランチは削除しない（マージしないブランチなので、平野さんの判断で後で片付ける）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
選手「SNS」ページ（#792）の足切りと、区分ごとのランキングの採否を決める材料を出す。X の値は公開の場所に出さない。

### 決定（2026-12-22、平野さん）
- CHAT-1221-SNR-12 の判断待ちへの回答: 集計の値（上位の名前・X の ID・値、区分ごとの数字）は private の Actions の実行の出力（Summary か run のログ）だけに残し、ログ（公開の mj-logs に写る）には要約と実行の番号だけを書く。SNR-16 の決定「取った値を公開のリポジトリに出さない」に合わせる
- スクリプトが SNR-10 の後に変わった（SNR-13〜16）ことは、【5】を読むだけの集計に影響しないので、そのまま進めてよい
- ページの形（ここまでの決定。docs/decisions/sns.md に記録する）: 1月上旬（1/1 の月次の後）に公開し、1月の間は未公開で作って確かめる。1月は増加のランキング（月の増加・増加率・節目を超えた人）を出さず、2月の月次から出す。1月に出すのは、総数（フォロワー・フォロー・ポスト）・継続期間・1日あたりのポスト数・開設が新しい順。X の数値であることは、表の上の文と各行の @ID へのリンクで示し、ロゴの要否はページの指示で Brand Guidelines を読ませて決める

### 前提（チャット側。平野さんの決定ではない）
- 集計の中身は CHAT-1221-SNR-12 の指示の手順2の (A)〜(F) のとおり（ログの `## 指示` にある）。(F)（非公開の4人の名前と X の ID）も実行の出力だけに出す
- チャット側は、private の実行の出力を REST（`gh api` の Actions のログ）で読めるかを試す（要確認）。読めなければ平野さんに実行の画面を開いてもらう。そのために、ログには実行の番号と、Summary・ログのどちらに出したかを書く
- 要約の例（実行の出力から Code が書く。値・名前・ID は書かない）: 各ランキングで、上位50位（総数）・20位（派生）を埋められる人数がいるか、0 や極端な値の人が上位を占めるか（足切りが要るか）、区分ごとに上位が全体と変わるか、取得済みが5人未満の区分の値の数
- 区分の値（性別・入会期・所属）の読み方は SNR-09 のログの経過「手順1: 区分の値の読み方」

## 手順
1. SNR-12 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1222-SNR-18` を足す。#792 の state を REST で引く。work/1221-snr-agg に cloudflare を取り込む
2. 作業ブランチで、mode `metrics`・`dry_run` 真のときだけ動く一回きりの集計を足し（X API を呼ばない道筋のまま）、`update-sns-book.yml` を mode `metrics`・`dry_run` 真で1回実行する。集計は SNR-12 の (A)〜(F)。値は実行の出力だけに出す
3. ログの `## 経過` に、実行の番号・出力の場所と、値を含まない要約を書く。docs/decisions/sns.md に、この指示の決定を記録する。平野さんに伺うこと（足切りが要るランキング、区分ごとのランキングで上位が全体と変わるか）を「判断が必要なこと」に書く。#792 に、ログの `## 経過` の要約の節を指してコメントする（値は書かない。本文・状態・ラベルは変えない）

スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる

## 止まる条件
- #792 が閉じている、または他のセッションの着手中のコメントがある
- 【5】X数値が読めない、または行の数が 857 から ±5 を超えて違う
- 集計の実行が X API を呼ぶ道筋に入る、またはシートに書く（呼ぶ前・書く前に止まる）
- 集計のコードを cloudflare に入れる必要が出た（入れずに止まる）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（値・名前・X の ID は書かない）
- マージは冒頭の「マージ:」の行のとおり（ログと決定だけを入れ、集計のコードは入れない）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1222-SNR-18.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 1546f8d2）: https://github.com/retroeater/mj-logs/tree/main/guide/1546f8d2

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/1546f8d2/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/1546f8d2/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/1546f8d2/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/1546f8d2/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/1546f8d2/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/1546f8d2/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/fd0c618f.md
