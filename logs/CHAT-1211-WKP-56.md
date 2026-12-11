# CHAT-1211-WKP-56

- 着手日時: 2026-12-11
- 対象issue: #564
- ブランチ: work/1211-wkp-gsc
- 着手時HEAD: afa933401d

## 指示

【Claude作成】Claude Code 向け指示：URL 検査（scripts/inspect_gsc_urls.py）を並行にして、月次の運行の所要を縮める
Chat-Ref: CHAT-1211-WKP-56
マージ: 承認済み（チャットで）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1211-wkp-gsc を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1211-wkp-gsc の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1211-wkp-gsc を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
月次の運行（run-monthly.yml）の URL 検査は、1件ずつ順に API を呼ぶため長くかかる（CHAT-1211-WKP-52 のログの `## 経過`「C-3」）。並行にして所要を縮め、Actions の使用量を減らす（#564）。次の予約の実行は 2027-01-01 で、その前に入れる。

### 決定（2026-12-11、平野さん）
- 案C3-a を採る: URL 検査を4〜8本の並行にする
- この指示は、下の「止まる条件」のマージの条件 (1)〜(4) をすべて満たせばマージしてよい

### 前提（チャット側。平野さんの決定ではない）
- チャット側が origin/cloudflare（cbe954b7 の時点）で読んだ実物:
  - scripts/inspect_gsc_urls.py の `inspect_all` が対象を順に回し、`inspect_one` を1件ずつ呼ぶ。間隔は `MIN_INTERVAL_SECONDS = 0.11`、再試行の待ちは `RETRY_WAITS_SECONDS = (5, 15, 45)`、1回の上限は `DEFAULT_LIMIT = 1900`
  - 呼ぶのは .github/workflows/fetch-gsc.yml（入力 task が inspect・inspect-monthly）。テストは scripts/tests/test_inspect_gsc_urls.py（ネットワークには出ない）
  - 並行の既存の形は scripts/check_image_links.py の `ThreadPoolExecutor`（標準ライブラリ）
- API の上限は「サイトあたり 600件/分・2,000件/日」（CHAT-1211-WKP-52 のログの値。出どころの公式の文書を確かめ、違えば止まる）（要確認）
- チャット側の案（実物に合わせて変えてよい。変えたらログに書く）:
  - 標準ライブラリの `ThreadPoolExecutor` で並行にする。本数は定数にし、4〜8 の中で、1分あたりの上限の半分以下に収まる値を選ぶ
  - 全体の呼び出しの間隔（上限を守る仕組み）は、並行にしても全スレッドで共有する。1件の失敗・再試行がほかの件を止めない。429 のときの待ちは全体に効かせる
  - 書き出す CSV の行の並び・列・途中から続ける動き（`--resume`）・月次の選び方（`--monthly`）は変えない
  - `requests.Session` をスレッドで共有してよいかを確かめ、だめならスレッドごとに持つ

## 手順
1. #564 に着手中のコメントを書く（本文・状態・ラベルは変えない）。「前提」の実物と API の上限を確かめ、食い違えば止まる。直近の月次の実行（2026-12-01 の run-monthly。無ければ直近の inspect-monthly の実行）のログから、今の所要（URL 検査の段の分・件数・再試行の回数）を取り、ログに書く。
2. 実装し、scripts/tests/test_inspect_gsc_urls.py に検査を足す: 並行の本数、1分あたりの呼び出しが上限を超えない（時計を差し替えて確かめる）、1件の失敗がほかを止めない、429 の待ちが全体に効く、書き出す行の並びと中身が順に呼んだときと同じ、`--resume` で済んだ URL を呼ばない。足した検査は、確かめる対象を外すと落ちることを確かめる。
3. 確かめてマージする。`python3 -m unittest discover -s scripts/tests`。作業ブランチで fetch-gsc.yml を手動実行する（task は inspect。件数は少なく〈50件以下〉、コミットしない入力があればそれを使う。無ければ、書いたファイルをマージに含めない方法を先に決める）。結果の形が今と同じこと、所要、429 の有無を確かめる。docs/notes/github-actions.md の URL 検査の記述（所要・並行の本数）を直す。差分を新しい文脈のサブエージェントにレビューさせる（docs/notes/self-review.md）。条件を満たせばマージする。

## 止まる条件
- マージの条件（1つでも満たさなければマージせずに止まる）:
  - (1) Python のテストがすべて通り、手順2の検査が足されている
  - (2) 作業ブランチでの試しで、結果の形（列・並び）が今と同じで、429 が続かない（1回の再試行で通る範囲はよい）
  - (3) origin/cloudflare との差分が、scripts/inspect_gsc_urls.py・scripts/tests/test_inspect_gsc_urls.py・docs/notes/・docs/logs/・docs/decisions/ だけ（試しで書かれた docs/gsc/ の下のファイルは含めない）
  - (4) 自己レビューで、直していない要修正が残らない（往復は2回まで）
- #564 に他セッションの着手中コメントがある
- API の上限が前提と違い、並行にしても縮む見込みが小さい（今の間隔 0.11秒がすでに上限に近い、など）。その場合は実装せず、見込みを報告する
- ワークフロー（fetch-gsc.yml・run-monthly.yml）・Secret・権限を変える必要が出た（範囲の外は直さずに報告に書く）
- 新しい依存を足す必要が出た
- 作業ブランチでの試しが 403・認証の失敗で動かない（別の鍵・別の経路を試さずに止まる）
- 未マージの work/ ブランチが、変えるファイルの同じ行・関数・節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。`git branch -r --no-merged origin/cloudflare` で確かめる）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。`## 経過` に、今の所要と変更の後の見込み（月次の全件での分）、選んだ本数と間隔の根拠、試しの run の URL と所要を書く。「未確認の項目」に、2027-01-01 の予約の実行で確かめること（全件の所要・429 の回数・結果の件数）を書く。朝の報告の月次の遅れの閾値（scripts/morning_report.py の `FIXED_SLOW_SECONDS`）を見直す余地があれば、変えずに「判断が必要なこと」に書く
- マージは冒頭の「マージ:」の行のとおり（マージの手順は、その時点の CLAUDE.md・docs/notes/branch-operations.md に従う）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1211-WKP-56.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj afa93340）: https://github.com/retroeater/mj-logs/tree/main/guide/afa93340

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/afa93340/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/afa93340/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/afa93340/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/afa93340/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/afa93340/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/afa93340/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/c6f543a3.md
