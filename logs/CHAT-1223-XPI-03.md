# CHAT-1223-XPI-03

- 着手日時: 2026-12-23
- 対象issue: #817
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

## 経過

### 着手前の確認

- 同じ Chat-Ref のコミット 0件、同じ目的の issue・未マージの work/ ブランチは無し（検索語: X API 残高／usage/credits／費用 月次 表／クレジット X API）。#817 を起票し、着手中のコメントを書いた
- 重なり: 未マージの work/1223-aut-threat が `fetch-cyber-forecast.yml` を変えているので、残高はそこに載せず `update-sns-book.yml` に載せた。このファイルを変えている未マージのブランチは無い

### X API の確かめ

- 公式の OpenAPI: `GET /2/usage/credits` は Bearer Token で呼べる。応答は total_balance・prepaid_balance（マイナスあり）・free_balance・free_grants（失効していない分の残りの額と失効日）
- 課金: 料金のページの表に `usage/credits` の行は無い（課金するとの記載も、無料との記載も無い）
- 試しの1回（作業ブランチの手動実行 run 51274692270、mode check・dry_run）: 今の Bearer Token で読めた。前払いと無料を分ける項目がそろっていた。額は書かない
- 同じ実行で、job の出力に JSON を渡すと「Skip output 'credits' since it may contain secret」で落ちた。鍵の JSON の行「{」が伏せ字の対象になっているためとみて、波括弧の無い CSV の1行に替えたら渡った

### 形

- 読む: `update-sns-book.yml` の job `update`（毎朝、run-daily の `sns`）と job `metrics`（毎月1日 02:00、run-monthly の `xmetrics`。X の数値の取得より前）。読めなくても警告だけで終了コード 0
- 記録と集計: 新しい job `x_credits` が `docs/x-credits/balance.csv` に足し、月が替わって最初の回に前の月の集計を作る。新しい job `x_credits_comment` が #304 にコメントする。どちらも書くのは定期実行だけ
- run-daily.yml・run-monthly.yml は変えていない。新しいワークフロー・Secret・依存は無し
- 額の出る所: private の mj の CSV・#304・Actions の実行。`docs` は `.assetsignore` にあり、`sync_guides.py` の `ALLOWED_PATHS` に無く、`morning.md` にも出ない
- 使った額とチャージが同じ区間に重なったら、チャージを $10 単位とみなして見込みと書く。使った額がチャージ以上だと残高からは見分けられないので、その旨を毎回コメントに書く

### 検証

- テスト: Python 4,281件 OK（skip 1）、JS 471件 OK。新しい `test_x_credits.py` 23件（減っただけ・チャージ・両方・無料の失効・記録の無い日・月またぎなど）と `test_run_monthly.py` の1件
- 判定を外す確認: 18通りの書き換えがすべて落ちた
- `test_push_credentials.py` の push する job の一覧に `x_credits` を足した（push する job を増やしたため）
- 作業ブランチの手動実行（run 51275108896・51276154201）: 読む → 記録 → 集計の本文が実行サマリに出た。#304 には書いていない（dry-run）。記録が1件なので、差のある本文は作り物の値のテストだけで確かめた
- cloudflare の取り込み: docs/notes/github-actions.md で、用語の置き換え（GDI-09）と自分の追記が隣り合って衝突。cloudflare 側の文面に自分の追記を足して解いた。同じ行を両側が変えていた一覧の表の行は、自分の変更を先に戻してから取り込み、後で足し直した

### 自己レビュー

| 指摘 | 扱い |
|---|---|
| 1日 $0.005 以下の使用が数えられない | 直した（3d7a651425） |
| 使った額がチャージ以上の区間に印が付かない | 残高だけでは見分けられない。注意をコメントに毎回書く（3d7a651425） |
| 記録の push に失敗すると #304 に二重に書く | 直した（3d7a651425） |
| free_grants が無い応答で記録が止まる | 直した（3d7a651425） |
| 無料の残高と内訳が合わないときの扱いが無い | 直した（3d7a651425） |
| 丸1か月記録が無いと締めの注意が出ない | 直した（3d7a651425） |
| 新しい job の `if` の検査が無い | 足した（3d7a651425） |
| 2回目: 内訳が合わないとき、失効した分を使った額に数える | 直した（138d134314） |
| 2回目: 無料の残高が動かない日にも見込みの印が付く | 直した（138d134314） |
| 3回目（2回目の直しの差分だけ） | 要修正なし。内訳が合わない区間の分け方の近似が残る（見込みの印が付く） |

### 課金の有無の裏付け

- 6分あけた2回の読み取り（run 51275108896・51276154201）の応答は、時刻のほかは同じだった（額を出さずにハッシュで比べた）。呼び出しで残高は減っていないとみられる

### マージの可否

- 条件（テスト・check-assets run 51276504006 success・自己レビュー・予定の範囲）は満たした
- 新しい job に `contents: write`（`x_credits`）と `issues: write`（`x_credits_comment`）を付けている。「止めるもの」の「権限・鍵・Secret の変更」に当たるか迷うので、規則のとおり当たるとみなしてマージせずに止まる。run-daily・run-monthly がこのワークフローに渡す権限の範囲内で、呼び出し側と Secret は変えていない
- #304 の (18) の直しは、自動のコメントがマージの後に始まるので、マージの後に行う

### マージ

- 2026-12-23 16:39 JST: 平野さんから「マージ可 CHAT-1223-XPI-03」を受け取った。origin/cloudflare は作業ブランチの祖先で、取り込むものは無い。テストと検査をやり直す
- テスト: Python 4,281件 OK（skip 1）、JS 471件 OK。check-assets run 51278080037 success（3d014d9205）
- cloudflare へ push した。範囲 `368a5537f2..3d014d9205`
- #304 の (18) の「読む画面」の X API の行を、自動のコメントを写す形に直した。前後の差分は1行だけ。直した旨を #304 にコメントした

## 報告

- 状態: 完了
- ブランチ: work/1223-xpi-credits
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1223-XPI-03.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1223-xpi-credits
- 確認用URL: なし（ページは変えていない）
- マージ: 済（3d014d9205、範囲 `368a5537f2..3d014d9205`）
- issue: #817（起票、open。最初の朝の記録と、最初の月次のコメントの確かめを残した）。#304 の (18) の X API の行を直した
- 判断が必要なこと: なし（回答: マージ可）
- 未確認の項目:
  - 定期実行での記録の push と #304 へのコメント。最初の記録は 2026-12-24 の朝の運行、最初のコメントは 2027-01-01 02:00 JST の運行（12月分は記録を始めた日から）
  - `GET /2/usage/credits` が無料だという明記は公式の文書に無い（料金の表に行が無く、2回の読み取りの間で残高は同じだった）
  - 仮置き: チャージを $10 単位とみなす（自動チャージの額）／ほかの案: 領収書のメールから手で直す／戻し方: `scripts/x_credits.py` の `CHARGE_UNIT`
  - 使った額がチャージ以上だった区間は、残高からは見分けられず、両方が少なく出る（コメントに毎回その旨を書く）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 25f9fa35）: https://github.com/retroeater/mj-logs/tree/main/guide/25f9fa35

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/25f9fa35/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/25f9fa35/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/25f9fa35/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/25f9fa35/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/9e7e33f8.md
