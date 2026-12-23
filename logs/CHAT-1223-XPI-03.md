# CHAT-1223-XPI-03

- 着手日時: 2026-12-23
- 対象issue: なし（手順1で起票する）
- ブランチ: work/1223-xpi-credits
- 着手時HEAD: e6c5b078a5df7dfcf155ed02a71cc7ebaa644f25

## 指示

【Claude作成】Claude Code 向け指示：X API の残高を毎日記録し、月に使った額とチャージした額を月次の費用の表に入れる
Chat-Ref: CHAT-1223-XPI-03
マージ: 条件つき承認
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-xpi-credits の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1223-xpi-credits を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
#304 の (18)（全サービスの費用を1つの表にまとめる）の X API の行を、画面を読まずに埋められるようにする。前月に使った額・チャージした額・残高を、月に1回 #304 のコメントに自動で出す。
決定（2026-12-23、平野さん）

* X API を使う改善案20個（docs/decisions/automation.md「2026-12-23（CHAT-1223-XPI-01、#803）」）の続き。番号は同じ
   * 6 X の費用を月1回の費用の表に自動で入れる: 採用（この指示で作る）
   * 9 リーグ別の X のリスト: 却下
   * 14 表示名・自己紹介の変化を月次で知らせる: 採用を取り消し、作らない

前提（チャット側。平野さんの決定ではない）

* 14 の取り消しを勧めた理由（チャット側）: X の開発者向けの規約が、同意なく利用者を見張ることと、変えられた内容の古い版を持ち続けることを認めていないと読めるため。アカウント名（@ID）の変更は今の月次の処理で追えている
* X の公式の文書（検索の結果で読んだ。原文の全体は未確認なので、手順1で確かめる）: `GET /2/usage/credits` が残高を USD で返す（`total_balance`・`prepaid_balance`・`free_balance`・`free_grants`）。使った額・チャージの履歴は返らない。`GET /2/usage/tweets` は投稿の件数だけで、額は返らない
* チャット側の判断:
   * 使った額は、毎日ほぼ同じ時刻に読んだ残高の差から出す。減った分を使った額、増えた分をチャージとして数え、同じ日に両方あった日は見込みと分かる印を付ける。前払いの分と無料の分を分けて扱い、無料の分の失効を使った額に数えない
   * クレジットの自動チャージはオン（docs/decisions/saikyo.md「2026-10-09〜10（CHAT-1010-XAP-02）」）なので、残高が増える日がある
   * 毎日の読み取りは、X API を毎朝呼んでいる今のジョブに載せる。残高が読めなくても、そのジョブのほかの取得と朝の報告を失敗にしない
   * 記録の置き場所（リポジトリの CSV・ジョブのログなど）と、月の集計をどのジョブで出すかは、Code が今ある形から選ぶ。新しいワークフロー・新しい Secret は足さない
   * 月の区切りは暦の月（JST）にし、記録の無い日があれば「◯日分の記録」と書く。2026-12 分は記録を始めた日からの分だけになる
* 残高の額は作業ログに書かない（取れたか・項目がそろっているかだけを書く）。`actions/morning.md` など公開の mj-logs に写る所にも出さない

手順

1. 同じ目的の issue と未マージの work/ ブランチが無いことを確かめ、無ければ issue を1件起票して（関係: #304）着手中のコメントを残す。X の公式の文書で `GET /2/usage/credits` の認証・応答の項目・課金の有無を確かめ、作業ブランチの手動実行で1回だけ呼び、今の Bearer Token で読めることを確かめる
2. 毎日の記録と、月の集計（使った額・チャージした額・月末の残高・記録の日数）を #304 にコメントする処理を足す。差の計算のテストを入れる（減っただけの日・チャージのあった日・両方あった日・無料の分の失効・記録の無い日・月またぎ）。確かめる対象を外すと落ちることも確かめる
3. 作業ブランチの手動実行（コメントは書かず、本文を実行サマリに出す）で動きを確かめ、マージ条件を満たせばマージする。#304 の (18) の X API の行の読み方を、自動のコメントを写す形に直し（本文のほかの箇所は変えない）、docs/notes/github-actions.md の説明を実物に合わせる

run-daily・run-monthly の呼び出しの組み方（`uses:`・`needs:`・`permissions:`・`if:`・`secrets:`）を変える必要があるときは、マージの前に止まる。平野さんが作業ブランチでその運行を手動実行するので、起動のリンクと、画面で選ぶ項目を「判断が必要なこと」に書く。変えずに済む形があれば、それを選ぶ。
止まる条件

* 同じ目的の issue・未マージの work/ ブランチ、または他セッションの着手中コメントがある
* `GET /2/usage/credits` が今の Bearer Token で読めない、または呼び出しに課金がある（額と理由を書いて止まる。画面を読む方法やほかの認証に切り替えない）
* 応答に前払いの残高と無料の残高を分ける項目が無い
* 新しい Secret・新しいワークフロー・新しい依存が要ると分かった
* #304 の本文を編集中の他セッションがある（本文の直しだけを外して進め、外したことを報告に書く）
* 未マージの work/ ブランチが、変えるファイルの同じ関数・節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）
* 外の API の一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-XPI-03.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 25f9fa35）: https://github.com/retroeater/mj-logs/tree/main/guide/25f9fa35

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/25f9fa35/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/25f9fa35/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/25f9fa35/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/25f9fa35/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/9e7e33f8.md
