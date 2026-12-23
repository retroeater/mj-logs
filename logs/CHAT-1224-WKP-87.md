# CHAT-1224-WKP-87

- 着手日時: 2026-12-24
- 対象issue: #564
- ブランチ: work/1224-wkp
- 着手時HEAD: f5eb609419

## 指示

【Claude作成】Claude Code 向け指示：毎朝の見回り（builds / patrol）が、本番ビルドの動かないコミットを10分待つのを直す（#564）

Chat-Ref: CHAT-1224-WKP-87

マージ: 条件つき承認

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1224-wkp を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1224-wkp の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1224-wkp を使う（origin/cloudflare から新しく作る）。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
run-daily のジョブ `builds / patrol` が、本番のビルドが動かないコミット（docs だけの変更）の check-run を上限の10分まで待っている。待たないようにして、毎朝の運行の遅れと Actions の無駄な分を無くす。

### 決定（平野さん）
- Actions のワークフローの改善案20個の9「全ページの dry_run を関係するページに絞る入力」は取り下げる（2026-12-23、平野さん。docs/decisions/automation.md「2026-12-23（CHAT-1223-WKP-81、#564）」の採用の9を置き換える）

### 前提（チャット側。平野さんの決定ではない）
- 2026-12-24 04:00 JST の run-daily（51413361502）で、`builds / patrol` は 769秒かかった（前の7日は 40〜96秒）。ログの「未完」に、コミット a05624ab1f が「check-run なし・queued」で残った
- a05624ab1f は bot が `docs/x-credits/balance.csv` だけを変えたコミット（X API の残高の記録、`update-sns-book.yml` の job x_credits、#817）。このファイルのコミットはこれが初めて。毎朝書くなら、毎朝同じ待ちが起きる見込み（要確認）
- docs/notes/cloudflare.md の表では、本番のトリガーの Build watch paths の Exclude に `docs/**` がある（申告値）。このため check-run は付かない
- `scripts/check_bot_builds.py` の `unfinished()` は、check-run が1件も無い新しい push を未完として待つ
- 9 の取り下げの理由（チャット側の試算）: 直近4日の全ページの手動実行38回の多くは34ページ中27ページが関係し、1回の生成 約221秒のうち約12秒しか減らない
- チャット側の判断: `workers/**` だけの変更は、Worker ごとの別のビルドがあるので、この直しの対象に入れない

## 手順
1. 前提を実物で確かめる（食い違えば止まる）。push の範囲（before から after まで）の変更が `docs/` の下だけなら、check-run が無くても待たず、「未完」にも数えないようにする。変更したファイルを引けないとき・一覧が途中で切れるときは、今までどおり待つ側に倒す。check-run があるコミットの失敗の検知は変えない。
2. 検査を足す: docs だけの push は待たない／docs とほかのファイルが混ざる push は待つ／範囲の途中のコミットがほかのファイルを変えている push は待つ／ファイルを引けないときは待つ／docs だけの push でも失敗の check-run があれば知らせる。直す前のコードで、1つ目が落ちることを確かめる。
3. docs/notes/github-actions.md の見回りの説明を直す。docs/decisions/automation.md の改善案の9に、取り下げの印と理由を付ける。

## 止まる条件
- docs/ だけの push でも本番のビルドが動いた例が見つかった
- 権限（`permissions`）か Secret を増やさないとできない
- 変えるファイルが `scripts/check_bot_builds.py`・そのテスト・`.github/workflows/check-build-failure.yml`・`docs/` の外に出る
- 未マージの work/ ブランチが `scripts/check_bot_builds.py` の同じ関数を変えている
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- 作業ブランチで `check-build-failure.yml` の見回りを、書かない形（dry_run）で a05624ab1f を含む期間について手動実行し、待たずに終わることと、期間に入る失敗（4197281bb3 など）を今までどおり見つけることを確かめる。期間から外れて確かめられなければ、記録した応答を使う検査で代え、その旨を書く
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。直す前と後の所要を書く
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1224-WKP-87.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj a0e053f9）: https://github.com/retroeater/mj-logs/tree/main/guide/a0e053f9

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/a0e053f9/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/a0e053f9/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/a0e053f9/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/a0e053f9/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/dde8ba6e.md
