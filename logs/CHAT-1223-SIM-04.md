# CHAT-1223-SIM-04

- 着手日時: 2026-12-23（JST）
- 対象issue: なし（CHAT-1222-SIM-01・CHAT-1223-SIM-03 の続き）
- ブランチ: work/1222-sim
- 着手時HEAD: 79bfcf1407

## 指示

【Claude作成】Claude Code 向け指示：CHAT-1222-SIM-01・CHAT-1223-SIM-03 の直しを cloudflare へマージし、本番を確かめる

Chat-Ref: CHAT-1223-SIM-04

マージ: 承認済み（チャットで）。下の「マージの条件」をすべて満たすこと。1つでも満たさなければ、マージせずに止まる

貼る時機: いつでも（CHAT-1223-SIM-03 は判断待ちで止まっている）

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1222-sim を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のために作業ブランチ work/1222-sim を続けて使うことと push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。未マージの work/1222-sim を続けて使う（SIM-01・SIM-03 の直しをマージするため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
セキュリティの直し3件（セキュリティ検査の月1回の起動・本番の workers.dev の URL の停止・要求の本文を読む量の上限）を本番に入れ、サイトの配信に影響が無いことを確かめる。

### 決定（2026-12-23、平野さん）
- CHAT-1222-SIM-01 と CHAT-1223-SIM-03 の直しを cloudflare へマージしてよい。マージの直後に本番のページが開くかを確かめ、workers.dev の設定が原因で崩れたら、足した設定の2行を戻す

### 前提（チャット側。平野さんの決定ではない）
- run-monthly の手動実行（平野さんの操作、`scheduled` なし、work/1222-sim の 79bfcf1407）は success。https://github.com/retroeater/mj/actions/runs/51115544426 。チャット側が REST でジョブの一覧を読み、`security / check` が success、`security / comment`・`gsc`・`inspect` が skipped であることと、#304 に新しいコメントが無いことを確かめた
- マージで動く見込みの本番のビルドは、Worker `mj`・`mj-ask`・`mj-hit` の3つ（要確認。Build watch paths による）
- ページの再生成は、この差分では起動しない見込み（要確認。`regenerate-page.yml` の push の `paths`）。起動したら、変わった範囲を報告に書く

### マージの条件
- origin/cloudflare を取り込んだ後の、テスト（`scripts/tests`・`scripts/tests/js`・`workers/*/test`）がすべて通る
- 取り込んだ後の作業ブランチで check-assets の手動実行が success
- 取り込みの後も、cloudflare との差分が SIM-01・SIM-03 の変更と docs・ログだけ
- 取り込みで `.github/workflows/run-monthly.yml` か `security-check.yml` に cloudflare 側の変更が入ったときは、`security-check.yml` の手動実行をやり直して success（run-monthly の手動実行のやり直しが要る変わり方なら、マージせずに止まる）

## 手順
1. CHAT-1223-SIM-03 のログの状態の末尾に ` / 続き: CHAT-1223-SIM-04` を足す。上の「決定」を docs/decisions/security.md に足す。
2. マージの条件を確かめ、満たしたらマージする（docs/notes/branch-operations.md「マージするとき」）。
3. 本番のビルドの check-run が success になったら、次を確かめて結果をログに書く（UA に `mj-internal` を含める。URL に `?v=<未使用の値>` を付ける）。
   - ryoei.pro のトップ・`/pro/`・`/houou/`・`/live/`・選手の個別ページ1つが 200 で、`x-robots-tag: noindex` が付いていない
   - 本番の workers.dev の URL が開けない（URL はログに書かない）
   - 作業ブランチのプレビューの URL が開ける
   - `/hit` と `/api/ask` の `Origin` なしの POST が 403、`GET /api/ask/status` が 200。`/api/ask` に実際の質問は送らない（docs/notes/security.md「本番に送ってよい要求」）
4. ページが開けない・noindex が付いたときは、`wrangler.jsonc` に足した `workers_dev`・`preview_urls` の2行を消し、`_headers` のコメントも戻して、すぐに cloudflare へ入れ、ページが開くことを確かめてから報告する（この戻しは承認済み）。プレビューだけが開けないときは、戻さずに報告する。

## 止まる条件
- 前提が食い違う、他セッションの着手中コメントがある
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）
- 15分待っても本番のビルドが終わらない・本番が古いままのときは、判断待ちにせず「未確認の項目」に書いて完了にする（チャット側が後で確かめる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。予約の起動の初回（2027-01-01 02:00 JST の run-monthly。#304 に「セキュリティ検査(月次)」のコメントが付けば正しい）を「未確認の項目」に書く
- CHAT-1222-SIM-01・CHAT-1223-SIM-03 のログが、docs/notes/branch-operations.md「作業ログの寿命」のとおり片付く状態になっている
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-SIM-04.md?v=<SHA> だけ）で書く。プレビュー・workers.dev の URL はログに書かない

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 7b77a61b）: https://github.com/retroeater/mj-logs/tree/main/guide/7b77a61b

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/7b77a61b/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/7b77a61b/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/7b77a61b/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/7b77a61b/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/7b77a61b/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/7b77a61b/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/52785d34.md
