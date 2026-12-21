# CHAT-1221-SNR-11

- 着手日時: 2026-12-21
- 対象issue: #792
- ブランチ: work/1221-snr-terms
- 着手時HEAD: 628f4dba69

## 指示

【Claude作成】Claude Code 向け指示：X の規約で、連盟プロの X の数値の履歴（月ごと・13か月分）を持てるかを調べる（調査だけ。CHAT-1221-SNR-09 の続き。X API は呼ばない）
Chat-Ref: CHAT-1221-SNR-11
マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい
貼る時機: いつでも（CHAT-1221-SNR-09 の判断待ちの後。CHAT-1221-SNR-10 とは別のセッションで並行してよい。SNR-09 と同じセッションでよい）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1221-snr-terms の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1221-snr-terms を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
選手「SNS」ページ（#792）で「3か月・1年の増加」のランキングを載せるために、X の規約で連盟プロの数値の履歴を持てるか、持つならどの形がよいかを決める材料を出す。コード・ワークフロー・生成物・シートは変えない。
決定（2026-12-21、平野さん）

* CHAT-1221-SNR-09 の判断待ちへの回答: X の規約の調べ（SNR-09 の手順3）を、この指示で今すぐ行う。区分ごとの数字（SNR-09 の手順2）は、CHAT-1221-SNR-10 の全件の取り直しの後に、作業ブランチだけで dry-run に名前を出さない集計を足す形（SNR-09 のログの経過「読む手段の案」の (a)）で、別の指示で行う
* 3か月・1年の増加のランキングを載せる。そのために数値の履歴を持つ方向で検討する（SNR-09 の「決定」と同じ。2026-12-19 の「前回の値だけを持つ」〈docs/decisions/sns.md の CHAT-1219-SNR-02 の節〉は、この指示では置き換えない）

前提（チャット側。平野さんの決定ではない）

* チャット側の判断: X API は呼ばない（理由: 費用。規約の調べに呼ぶ必要が無い）。【5】も読まない（この指示では使わない）
* X の規約の既存の調べは CHAT-1219-SNR-01 のログの経過「(d) 規約」（Developer Agreement I.12・II.A、Developer Policy「Public display of Posts」「Content compliance」、Restricted uses の「Measuring the X service」「Surveillance, privacy, and user protection」）と、docs/decisions/sns.md の CHAT-1219-SNR-02 の節の「X の履歴」の行にある。そこで「月1回の値を履歴として持ち続けてよいかは条文から決まらない」とされた
* 【5】の今の形（最新と前回だけ）と、CHAT-1221-SNR-10 で足す列は `docs/notes/sns-book.md`「X の数値」と `scripts/fetch_x_metrics.py` にある（SNR-10 は実行中で、同じファイルを変えている。この指示では読むだけにする）

手順

1. SNR-09 のログの `## 報告` の状態の末尾に `/ 続き: CHAT-1221-SNR-11` を足す。#792 の state を REST で引く。SNR-01 のログの「(d) 規約」と docs/decisions/sns.md を読む
2. X の規約を読む: Developer Agreement、Developer Policy（Content compliance・保存と削除の義務・期間の定め）、Restricted uses（「tracking」「Individual profiling」「Measuring the X service」）、Developer Guidelines、Display requirements。次の問いごとに、条文の場所と原文（短く）を添えて、許される・許されない・条文からは決まらない、のどれかを書く
   * (i) 連盟プロの公開の数値（フォロワー数など）を月ごとに13か月分保存し続けること
   * (ii) 保存した過去の値から、3か月・1年の増加を出し、上位を公開のページに載せること
   * (iii) アカウントが消えた・非公開になった・凍結されたとき、過去の値をどうしなければならないか（消す義務の有無と期限）
   * (iv) 本人から削除を求められたときの扱い
3. 持つ場合の形の案を2〜3案、得・損を添えて書き、推奨を1つ選ぶ（置き場〈【5】に列を足す・別のシート・リポジトリ〉、持つ期間、(iii)(iv) のときの扱い、月次の取得の変更の大きさ）。「前回の値だけを持つ」のままにする案も1つ入れる。平野さんに伺うことを「判断が必要なこと」に書く。#792 に、ログの `## 経過` の2と3の節を指してコメントする（本文・状態・ラベルは変えない）

止まる条件

* #792 が閉じている、または他のセッションの着手中のコメントがある
* X の文書が取得できない（取得できたページだけで進め、取得できなかったページと理由を報告に書く。1つも取得できなければ止まる）
* コード・ワークフロー・生成物・シートを変える必要が出た（変えずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1221-SNR-11.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 447bf28c）: https://github.com/retroeater/mj-logs/tree/main/guide/447bf28c

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/447bf28c/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/447bf28c/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/447bf28c/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/447bf28c/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/447bf28c/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/447bf28c/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/559e40eb.md
