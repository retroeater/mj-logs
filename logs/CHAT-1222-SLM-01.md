# CHAT-1222-SLM-01

- 着手日時: 2026-12-22
- 対象issue: #564
- ブランチ: work/1222-slm
- 着手時HEAD: 183fb8427f

## 指示

【Claude作成】Claude Code 向け指示：Actions の短いジョブを ubuntu-slim で動かせるか試し、動くものを作業ブランチで切り替える（#564）

Chat-Ref: CHAT-1222-SLM-01

マージ: 判断待ちで止まる

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1222-slm を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1222-slm の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1222-slm を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
Actions の費用を減らすため、短いジョブの `runs-on` を `ubuntu-latest`（2 CPU）から、単価が3分の1の `ubuntu-slim`（1 CPU）に替える。ジョブはまとめず、権限の分け方も変えない。

### 決定（2026-12-22、平野さん）
- 費用の改善案20件のうち、案2「短いジョブを `ubuntu-slim` へ移す」を検討する。その指示文を作る
- ほかの案への回答:
  - 採用: 案6（朝の報告に月末の着地見込み〈$〉を出す）・案7（調べものを当たり率で自動停止する）・案12（費用を月1回、1つの表にまとめる）
  - 却下: 案4（X の数値の取得を隔月か四半期にする。毎月必要）・案16（Claude の新機能の試用を月1回にまとめる。すぐ試したい）
  - 保留: 案1（Cloudflare Pro の要否を決める）
  - 案3（Claude API の上限をクレジットの範囲に戻す）は、すでに対応中の認識
  - 検討する（採否は未決定）: 案5（作業ブランチでの2回目の all を止める）・案8（待ち時間が主体の長いジョブを `ubuntu-slim` へ移す）・案9（記録だけの指示を次の指示に相乗りさせる）・案10（判断待ちの往復を減らす）・案11（docs/decisions/operations.md を分割する）・案13（check-assets を arm64 へ移す）・案14（定期運行のジョブを四半期ごとに棚卸しする）・案15（#304 の月次の確認を減らす）・案17（長く残る未マージのブランチを畳む）・案18（使われないページを計測で見つけて廃止する）・案19（mj-logs のガイドの保持を減らす）・案20（AI 検索の月の上限を下げる）

### 前提（チャット側。平野さんの決定ではない）
- 上の「ほかの案への回答」は記録だけ行い、この指示では実装しない。記録先は docs/decisions/automation.md でよい
- 単価（GitHub の公式の料金のページ https://docs.github.com/en/billing/reference/actions-runner-pricing 、2026-12-22 にチャット側が WebFetch の要約で確認）: Linux 1-core（SKU `actions_linux_slim`）$0.002/分、Linux 2-core x64 $0.006/分。1分への切り上げは同じなので、所要が3倍を超えなければ安くなる（1分が2分になっても $0.004）
- 仕様（公式 https://docs.github.com/en/actions/reference/runners/github-hosted-runners 、同じく要約で確認）: private リポジトリでも使え、含まれる分から引かれる。1 CPU・メモリー 5 GB。VM ではなく非特権のコンテナで動く。**1ジョブ15分で打ち切られて失敗になる**。入っている道具は最小限
- 未確認（手順1で確かめる）: 入っている道具（git・gh・jq・gzip・base64・curl・openssl・node）、`actions/setup-python` で `.github/.python-version` の版が入るか、pip の `--require-hashes` の導入が通るか、OS の版
- チャット側が cloudflare 183fb8427f の `.github/workflows/` で確かめた事実: すべてのジョブの `runs-on` は `ubuntu-latest`。REST の search/issues で `ubuntu-slim` に当たる issue は0件、mj-logs のガイド文書とログにも `ubuntu-slim` の記述は無い
- 所要は、2026-12-12 より後に作られた実行のジョブを REST で引いた値（12/22 23時台に集計。秒、中央値 / 最大）
- 候補A（Python を入れない、知らせと前回の値のジョブ）:

| ワークフロー / ジョブ | 中央値 | 最大 |
|---|---|---|
| regenerate-page / houou_seat_issue | 24 | 32 |
| update-live-channel / unused_prev | 7 | 8 |
| update-live-channel / notice | 25 | 31 |
| sync-yotei / notice | 6 | 7 |
| sync-dojo-calendar / notice | 4 | 6 |
| check-wayhome / prev | 20 | 26 |
| check-image-links / saikyo_issue | 20 | 25 |
| update-sns-book / updates_json | 13 | 15 |

- 候補B（Python を入れる短いジョブ）:

| ワークフロー / ジョブ | 中央値 | 最大 |
|---|---|---|
| mark-issue-events / mark | 19 | 31 |
| regenerate-sitemap / sync | 36 | 74 |
| check-image-links / check_issue | 33 | 40 |
| fetch-x-posts / fetch | 26 | 29 |
| fetch-cyber-forecast / fetch | 18 | 24 |
| sync-books-calendar / sync | 22 | 86 |
| update-sns-book / note | 29 | 47 |
| update-sns-book / updates | 30 | 33 |
| regenerate-saikyo / abema | 29 | 42 |

- 見込み: 候補A・B を合わせて1日 約26回。1回 $0.004 減で、月 約$3。どれも1分に収まる場合の概算
- 対象に入れないもの:
  - run-daily.yml に直接書かれたジョブ（`logs`・`xconvert-issue`・`workers`・`workers_notice`）。マージ前の確かめに毎朝の運行の手動実行が要り、`logs` が落ちると朝の報告が欠けるため、この指示の結果を見て別に決める
  - `timeout-minutes` が15分を超えるジョブ（research-candidates・convert-x-posts・regenerate-page の regenerate など）と、待ち時間が主体の長いジョブ（案8）、check-assets（案13）
  - めったに動かない知らせのジョブ（wayhome / notice など）と週次・月次の本。効果が小さいので、確かめが済んでから別に決める
- 切り替えると、`scripts/actions_usage.py` の `job_minutes()` は `ubuntu-slim` の1分も1分と数え、morning.md の6節の分数が請求より多く出る。単価の比（3分の1）で重みを付けるのがチャット側の案。含まれる 3,000分は 2-core の分で数えた値なので、そのままでよい見込み（要確認）

## 手順
1. 確かめ（切り替えの前）: #564 が open で、他セッションの着手中コメントが無いことを確かめて着手中コメントを残す。`.claude/rules/workflows.md` を読む。`ubuntu-slim` の仕様と道具の一覧を公式の文書と actions/runner-images の README で確かめ、候補A・B の各ジョブが使うコマンドと action を洗い出して、足りないものがあるジョブを候補から外す。公式の文書に届かなければ、手順2の手動実行の中で確かめる（確かめ用の新しいワークフローは足さない）
2. 切り替えと試し: work/1222-slm で、まず check-wayhome の prev と mark-issue-events の mark の2つだけを `ubuntu-slim` に替え、手動実行（どちらも書かない既定の入力。mark の入力 `issue` は閉じた issue の番号）で、起動・Python の導入・pip・`upsert-issue` が動くかを確かめる。動いたら残りの候補を替え、書かない入力で手動実行できるワークフローを1回ずつ動かす。手動実行では動かないジョブは、同じ action とコマンドが別のジョブの `ubuntu-slim` で成功していることを確かめに代える。それも無いジョブは `ubuntu-latest` に戻し、一覧で報告する
3. 数え方と記録: `job_minutes()` に、ジョブの `labels` に `ubuntu-slim` があれば単価の比で数える処理を足し、検査を1本足す（今までの数え方が変わらないことも確かめる）。docs/notes/github-actions.md に、`ubuntu-slim` を使う条件（15分の上限・道具・1 CPU）と使っているジョブが分かる記述を足す。決定を docs/decisions/automation.md に記録する。作業ブランチで check-assets を手動実行する

報告には、替えた全ジョブの表（ワークフロー / ジョブ・前の所要の中央値・`ubuntu-slim` での所要・課金の分・確かめ方〈実行の URL か、代えた根拠〉）、替えなかったジョブと理由、月の削減の見込みの計算を書く。マージの判断に要る点として、マージの後に最初に見る実行（どの運行のどのジョブか）と、戻し方（`runs-on` を戻すだけか）も書く。

## 止まる条件
- #564 に他セッションの着手中コメントがある、または同じ論点（ランナーの種類の変更）の issue・未マージの work/ ブランチがある
- 手順2の最初の2つのどちらかが `ubuntu-slim` で動かず、原因が道具の不足や権限で、依存や action を足さないと直らない（足さずに、分かった原因と案を報告する）
- 手動実行で issue・カレンダー・スプレッドシート・cloudflare に書き込む道筋しか無い（その実行はせず、そのジョブを候補から外して進める）
- 毎朝・毎週・毎月の運行（run-daily・run-weekly・run-monthly）を手動実行しないと確かめられない（そのジョブを候補から外して進める）
- 外のサイト・API の一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない。変更と無関係な失敗は、原因を報告に書いて残りを進めてよい
- 差分が次の範囲を超える: `.github/workflows/` の候補のジョブの `runs-on`（と、それを説明するコメント）・`scripts/actions_usage.py`・それを読む `scripts/morning_report.py` の6節の文言・`scripts/tests/`・docs/notes/github-actions.md・docs/decisions/・docs/logs/。権限・Secret・`needs`・`if`・起動の契機は変えない
- 未マージの work/ ブランチが、候補のジョブの `runs-on` の行か `job_minutes()` を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。対象が複数なら重なる対象だけ外して進め、外したものと理由を報告に書く。全部が重なるときだけ止まる、#277）
- origin/cloudflare の取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1222-SLM-01.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 43ce22eb）: https://github.com/retroeater/mj-logs/tree/main/guide/43ce22eb

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/43ce22eb/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/43ce22eb/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/43ce22eb/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/43ce22eb/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/43ce22eb/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/43ce22eb/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/43ce22eb.md
