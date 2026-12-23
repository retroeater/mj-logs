# CHAT-1223-CFU-04

- 着手日時: 2026-12-23
- 対象issue: なし
- ブランチ: work/1223-cfu-ask
- 着手時HEAD: 3704567f522683dc4b64a21c16f10d0c9cf51aba

## 指示

【Claude作成】Claude Code 向け指示：質問欄が1日の上限に達したら、GitHub の失敗通知メールで知らせる
Chat-Ref: CHAT-1223-CFU-04
マージ: 条件つき承認
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-cfu-ask の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1223-cfu-ask を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
質問欄（`/api/ask`）は、サイト全体で1日の上限に達すると翌0時（JST）まで受付を止める。誰かが使い切ってもいまは知らせが無いので、`mj-scheduler` の見張り（CHAT-1223-CFU-03）に確認を1つ足し、メールで気づけるようにする。
決定（2026-12-23、平野さん）

* 案21: 質問欄が1日の上限に達したら知らせる（採用）。知らせ方は、本番ページの停止の見張りと同じ GitHub の失敗通知メール
* 案22: WAF のマネージドルールが「Block」のままかを毎月確かめる（採用）
* 案23: 鍵の棚卸しで「最後に使われた日」も見る（採用）
* 案24: プレビュー URL にログインを付ける案は、いまは行わず、ログイン機能を付けるときの issue（#29）に申し送る
* 案10: 写真の配信元への先行接続を `_headers` の `Link` で出す案は見送る（速度の改善案〈PFM〉の案8に一本化する）。docs/decisions/cloudflare.md「2026-12-23（CHAT-1223-CFU-01、…）」の「未回答」の案10 への回答

前提（チャット側。平野さんの決定ではない）

* 案21〜24 は、Cloudflare の記事 https://blog.cloudflare.com/defending-against-ai-powered-cyber-attacks/ （2026-12-22）から出した
* 案22・23・24 は、チャット側が 2026-12-23 に #555・#601・#29 へコメントで伝えた。この指示では決定の記録だけを行い、実装しない。3つの issue には書かない
* 知らせるのは全体の上限（`/api/ask/status` の `scope` が `daily`）だけにする。IP ごとの上限（`ip`）では知らせない
* 上限に達した日の知らせは1日1通まで（0時 JST に戻るため）
* `mj-ask` は Route の Worker なので、`mj-scheduler` から `https://ryoei.pro/api/ask/status` を普通の `fetch` で読むと error 1042 になる（docs/notes/scheduler-worker.md「本番ページの見張り」）。読み方の第一候補は、`mj-scheduler` の `wrangler.jsonc` に `mj-ask` への service binding を足し、それを通して `/api/ask/status` を読む形（質問は送らないので Claude API の費用はかからない）。D1 を直接読む形は、書き込みもできる結び付きになるので第二候補にする
* 新しい鍵・Secret・トークン・新しいワークフローは足さない。知らせは `check-site-down.yml` を使い回す
* service binding は同じアカウントの Worker どうしの結び付きで、鍵も公開の入口も増えないため、チャット側は「止めるもの」の「権限・鍵・Secret の変更」に当たらないとみている。Code が当たると判断したら、マージせずに止まってよい
* これまでに全体の上限に達した日があるかは確かめていない

手順

1. service binding の公式文書で、次を確かめてログに書く: Route の Worker を呼べるか、費用が増えないか、`mj-scheduler` のデプロイ（Workers Builds）が今の設定のまま通る見込みか。第一候補が使えなければ、第二候補の可否を調べ、変更せずに止まって報告する
2. 見張りの5分ごとの回に、質問欄の確認を足す。次を満たす形にする
   * 全体の上限に達していたら `check-site-down.yml` を起動して失敗させる。メールから開いた実行で「質問欄が1日の上限に達した」と分かる文面にし、「本番のページが開けません」とは出さない
   * 同じ日（JST）に知らせていれば送らない。一覧を引けないときの扱いは今の見張りにそろえる
   * ページの停止の知らせと間引きを分ける（質問欄の知らせが、その後の1時間のページの停止の知らせを止めない。逆も同じ）。実行の題の目印で見分けるなら、今の `[scheduled]` の判定に当たらない目印にする
   * 状態を読めない・`unavailable`・形が違うときは、上限とみなさず知らせない（`console.error` に書く）
   * 質問欄の確認の失敗が、起動・同期・朝の確かめ・ページの見張りに影響しない
   * テストを足す: 全体の上限で1回だけ起動する、`open`・`ip`・読めないときは起動しない、間引きが互いに独立している、例外が外へ出ない
3. 文書を同じ変更で直す: docs/notes/scheduler-worker.md「本番ページの見張り」、docs/notes/github-actions.md の `check-site-down.yml` の行、docs/notes/recovery.md「まず見分ける」（質問欄の上限のメールが届いたときに見る所。翌0時に自動で戻ること、続くなら Security Events で `/api/ask` への要求の送り元を見ること）。あわせて「決定」節を docs/decisions/cloudflare.md に記録し、CFU-01 の節の「未回答」の案10 から、この指示の節が分かるようにする

確かめ方

* ワークフローは、マージ前に作業ブランチで `dry_run` ありの手動実行をし、質問欄の知らせの文面を確かめる。`dry_run` なしでは実行しない（平野さんにメールが届くため）
* Worker は CFU-03 と同じ2段でマージする。1段目は、本番の `mj-scheduler` から質問欄の状態を読めたことを `dry_run` の起動で1〜2回だけ確かめる形にし、2段目で試しの起動を外して、上限のときだけ `dry_run` なしで起動する形にする
* 2段目の後、見張りの回を2回以上過ぎて、余分な起動が増えていないことを確かめる
* 実際の上限には到達させない。`/api/ask` に質問を送らない

止まる条件

* 同じ目的の issue・未マージの work/ ブランチがある
* 未マージの work/ ブランチが `workers/scheduler/src/watch.mjs`・`workers/scheduler/src/index.mjs`・`workers/scheduler/wrangler.jsonc`・`check-site-down.yml` の同じ行・関数を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
* 差分が、`workers/scheduler/`・`.github/workflows/check-site-down.yml`・`scripts/tests/`・手順3の docs・docs/decisions/・docs/logs/ から出る。`workers/ask/` を変えないとできない場合も止まる
* 新しい鍵・Secret・トークン・ワークフロー・費用が要ると分かった
* 1段目の後、本番から状態を読めない、または `Workers Builds: mj-scheduler` が失敗した: 1段目の変更を戻すコミットを入れて（戻すマージもこの指示の範囲）、戻った後のビルドの成功を確かめてから報告する
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-CFU-04.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 指示欄の末尾は一致。同じ Chat-Ref のコミット・`work/1223-cfu-ask` は無し。雛形の行の欠けは無し。同じ目的の issue は無し（質問欄の上限・知らせで検索。#543 は Turnstile、#654 は週次の運用）。未マージの work/ で `workers/scheduler/`・`check-site-down.yml` を変えるものは無し。`docs/notes/github-actions.md`（1103-ryo5・1223-aut-sheets）と `docs/decisions/cloudflare.md`（1223-abt）を変えるものはあるが、別の箇所
- 手順1（公式の文書、2026-12-23 に読んだ）
  - Route の Worker を呼べるか: 呼べる。service binding は「公開の URL を通らずに」同じアカウントの Worker を呼ぶ仕組みで、Route の有無の条件は無い。普通の `fetch` では同じゾーンの Worker は error 1042（ https://developers.cloudflare.com/workers/runtime-apis/bindings/service-bindings/ ・ https://developers.cloudflare.com/workers/observability/errors/ ）。`fetch` にはホスト名つきの完全な URL を渡す
  - 費用: 追加の要求の料金は無い。CPU 時間は両方の合計で数える（ https://developers.cloudflare.com/workers/platform/pricing/ 「Service bindings」）。1日 288 回の D1 の読み取り2本ずつ
  - デプロイ: `wrangler.jsonc` に `services` を足すだけで、先の Worker（`mj-ask`）は同じアカウントに既にある。Secret・ダッシュボードの設定は要らず、今の設定のまま通る見込み
- 「止めるもの」に当たるか: service binding は鍵・公開の入口・トークンの権限を増やさず、`mj-ask` の入口は元から誰でも呼べるので、「権限・鍵・Secret の変更」に当たらないとみて進める
- 作業ブランチでの `check-site-down.yml` の手動実行（どちらも `dry_run` あり、success）
  - `kind` が ask（51235651466）: ジョブ名「質問欄が1日の上限に達した」、「質問欄: /api/ask の受付は 2026-12-24T00:00:00+09:00 に再開」「知らせの文: 質問欄が1日の上限に達しました」
  - 既定の page（51235655074）: ジョブ名「本番のページが開けない」、「ページ: /pro/ HTTP 500」「知らせの文: 本番のページが開けません」
- テスト: Python 4170件 OK、`workers/scheduler` 62件 pass。入口のテストは、質問欄の確認が足されたので呼び出しの並びに質問欄を加えた（ページの見張り・起動の期待は変えていない）
- 自己レビュー1回目（新しい文脈のサブエージェント）: 要修正 0 件

| 提案 | 扱い |
|---|---|
| 結び付く先が無いとデプロイできない、は公式の文書に書いてある | 2段目で直す |
| binding の名前が `wrangler.jsonc` と `index.mjs` でそろっているかのテスト | 2段目で足す |
| 入口から全体の上限で本当に起動するかのテスト（試しの消し忘れを見つける） | 2段目で足す |
| 試しは1回目を確かめたらすぐ2段目へ | そうする（試しは10分ごとの回だけにしてある） |

- check-assets: success（実行 51235647781）
- 1段目のマージ: `3704567f52..8331a07b3d`（12:16 JST）。`Workers Builds: mj-scheduler` は success（service binding つきのデプロイは今の設定のまま通った）
- 本番からの試し（1回、12:20 JST の回、`dry_run`、実行 51236664406）: 「質問欄: 試し {"status":"open","remaining":10,"max":200}」。`mj-scheduler` から service binding で受付の状態を読めた
- 2段目: 試しを消し、全体の上限のときだけ `dry_run` なしで起動する。1回目の提案3件（文書の1文・binding の名前のテスト・入口からの起動のテスト）を反映した。テストは Python 4170件 OK、`workers/scheduler` 63件 pass
- 自己レビュー2回目（2段目の差分だけ）: 要修正 0 件・提案 0 件
- check-assets（2段目）: success（実行 51236184664、`e8afc1a096`）
- 2段目のマージ: `c0c9ed65eb..691d6a23a5`（12:21 JST）。`Workers Builds: mj-scheduler` は success（12:22:16 JST）
- 2段目の後: 見張りの回（12:25・12:30・12:35 JST）を過ぎた 12:36 の時点で、`check-site-down.yml` の新しい実行は 0 件。試しは消えている（12:30 の回に出ていない）
- 判断待ちになったもの・仮置き: なし

## 報告

- 状態: 完了
- ブランチ: work/1223-cfu-ask
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1223-CFU-04.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1223-cfu-ask
- 確認用URL: なし
- マージ: 済（1段目 8331a07b3d、2段目 691d6a23a5）
- issue: なし
- 判断が必要なこと: なし
- 未確認の項目:
  - 実際に上限に達したときの知らせは、上限に到達させて試していない（判定・1日1通・ページの停止との独立はテスト、本番から状態を読めることは試しの実行、文面は `dry_run` の手動実行で確かめた）
  - 失敗のメールが届くかは、CFU-03 の「未確認の項目」の手順（平野さんが1回行う）と同じ仕組みなので、そちらの確かめで足りる
  - これまでに全体の上限に達した日があるかは、Code からは D1 を読めず確かめていない
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 548232be）: https://github.com/retroeater/mj-logs/tree/main/guide/548232be

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/548232be/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/548232be/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/548232be/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/548232be/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/548232be.md
