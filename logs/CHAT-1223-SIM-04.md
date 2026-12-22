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

## 経過

### 着手前の確認
- 「指示」欄の末尾は、指示文の最後の行と一致。`CHAT-1223-SIM-04` のコミットは0件。雛形の行の欠けなし。work/1222-sim はリモートとローカルが同じ 79bfcf1407
- run-monthly の手動実行 51115544426 は 79bfcf1407 で success。`security / check` は success、`security / comment`・`gsc`・`inspect`・`xmetrics / metrics_pages` は skipped（REST で確かめた）
- `regenerate-page.yml` の push の `paths` は `scripts/generate_*.py`・`scripts/lib/**`・`*.js`（最上位）で、この差分には当たらない
- 作業中に cloudflare へ入った「条件つき承認」の決まり（docs/notes/branch-operations.md）でも、「承認済み（チャットで）」の扱いは変わらない

### 取り込みと検査
- cloudflare が検査の間に続けて進んだため、取り込みを5回行い、そのたびにテストと check-assets をやり直した。衝突は無し（最後の取り込みは 328c705fbf）
- 取り込みで `run-monthly.yml`・`security-check.yml` に cloudflare 側の変更は入っていないので、`security-check.yml` の手動実行はやり直していない（手元の履歴の走査は、1回目の取り込みの後で当たり5件・新規0）
- 328c705fbf で: `scripts/tests` 3919件 OK（4つに分けて並行に実行。550・1289・1055〈skipped 1〉・1025）、`scripts/tests/js` 415件 pass、`workers/*/test` 488件 pass、check-assets の手動実行 https://github.com/retroeater/mj/actions/runs/51121594724 は success
- cloudflare との差分は、SIM-01・SIM-03 の変更（`run-monthly.yml`・`security-check.yml`・`_headers`・`known-history-hits.txt`・`test_run_monthly.py`・`workers/ask`・`workers/hit`・`wrangler.jsonc`）と docs だけ
- 新しいコードを足していない（取り込みは衝突なし）ので、サブエージェントのレビューは SIM-01・SIM-03 で済んだものによる

### マージ
- `git push origin work/1222-sim:cloudflare`: `aa7e126fa3..328c705fbf`（2026-12-23 02:23 JST）
- 本番のビルドは見込みどおり `mj`・`mj-ask`・`mj-hit` の3つで、約30秒で success
- ページの再生成（`regenerate-page.yml`）は起動していない

### 本番の確かめ（02:24〜02:25 JST、UA に `mj-internal`）
| 確かめ | 結果 |
|---|---|
| `/`・`/pro/`・`/houou/`・`/live/`・`/pro/aiko.kashibayashi.35/`・`/style.css` | すべて 200。`x-robots-tag` は付いていない |
| 本番の workers.dev の URL（トップと `/pro/`） | 404（マージ前は 200） |
| 作業ブランチのプレビューの URL | 200、`x-robots-tag: noindex` |
| `/hit` の `Origin` なしの POST | 403 |
| `/api/ask` の `Origin` なしの POST | 403 |
| `GET /api/ask/status` | 200 |

- `/hit` は、`?v=` を付けて送ると 405 になる。ルートが `ryoei.pro/hit` の完全一致なので、クエリ付きは Worker に届かず、静的アセットの側が答えるとみられる。上の 403 は `?v=` を付けずに確かめた
- 本文の上限（413）は本番では試していない（SIM-01 でテストと workerd で確かめた）
- 戻し（`wrangler.jsonc` の2行）は要らなかった

## 報告

- 状態: 完了
- ブランチ: work/1222-sim
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1223-SIM-04.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1222-sim
- 確認用URL: なし（マージ済み。見た目の変更は無い）
- マージ: 済（328c705fbf。範囲 `aa7e126fa3..328c705fbf`）。本番のページは開き、本番の workers.dev の URL は 404 になった
- issue: なし
- 判断が必要なこと: なし
- 未確認の項目:
  - セキュリティ検査の予約の起動の初回: 2027-01-01 02:00 JST の run-monthly。その後にチャット側が #304 を見て、「セキュリティ検査(月次)」のコメントが付いていれば正しい
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 328c705f）: https://github.com/retroeater/mj-logs/tree/main/guide/328c705f

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/328c705f/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/328c705f/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/328c705f/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/328c705f/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/328c705f/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/328c705f/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/52785d34.md
