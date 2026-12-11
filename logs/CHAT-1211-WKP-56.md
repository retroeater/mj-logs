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

## 経過

### 着手前の確認

- 0章: ログの「指示」欄の末尾は指示文の最後の行と一致。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）はすべてある
- 同じ Chat-Ref のコミット: なし。作業ブランチ work/1211-wkp-gsc はローカル・リモートとも無く、origin/cloudflare（afa933401d）から作った
- #564 に他セッションの着手中コメントは無し（最後は WKP-53 の完了）。着手中コメント: https://github.com/retroeater/mj/issues/564#issuecomment-7620477226
- 前提の実物（afa933401d）: `inspect_all` が順に `inspect_one` を呼ぶ、`MIN_INTERVAL_SECONDS = 0.11`・`RETRY_WAITS_SECONDS = (5, 15, 45)`・`DEFAULT_LIMIT = 1900`、呼ぶのは fetch-gsc.yml（task が inspect・inspect-monthly）、check_image_links.py の `ThreadPoolExecutor`（`MAX_WORKERS = 8`）: すべて前提のとおり
- API の上限: 公式の Usage Limits（developers.google.com/webmaster-tools/limits の「URL inspection」）は、サイト単位 2,000件/日・600件/分、プロジェクト単位 10,000,000件/日・15,000件/分。前提のとおり
- 未マージの work/ ブランチ: scripts/inspect_gsc_urls.py・scripts/tests/test_inspect_gsc_urls.py を変えるものは無し。docs/notes/github-actions.md を変えるのは work/1103-ryo5（一覧の表の fetch-x-posts の行）だけで、この指示で変える行（run-monthly の表の行・「run-weekly.yml・run-monthly.yml」の節の run-monthly の項）とは重ならない

### 今の所要（直近の月次の URL 検査）

- 2026-12-01 の run-monthly（46468363464）には URL 検査のジョブが無い（URL 検査を run-monthly から呼ぶのは 2027-01-01 から）。直近の inspect-monthly は同じ日の手動の fetch-gsc（https://github.com/retroeater/mj/actions/runs/46559361625 、cloudflare）
- ジョブ fetch: 2026-12-01T02:13:02Z〜05:31:16Z（198分）。手順「URL 検査」の出力: `サイトマップの URL: 2639件 / 対象: 2639件 / 今回: 1900件(上限 1900)`、`再試行: 0回 / 飛ばした URL: 0件`、`検査: 1900件 / 11837秒(1件あたり 6.23秒)`、`残り: 739件`
- 1件あたり 6.23秒のうち、間隔（0.11秒）は小さく、ほとんどが API の応答の待ち。順に呼ぶと約10件/分で、上限 600件/分から遠い。並行で縮む見込みがある（止まる条件の「縮む見込みが小さい」には当たらない）

### 実装（scripts/inspect_gsc_urls.py）

- `WORKERS = 8`（並行の本数）。根拠: 1件 約6秒なので 8本で約80件/分。8本は決定の範囲（4〜8）の上限で、check_image_links.py の `MAX_WORKERS = 8` と同じ
- `MIN_INTERVAL_SECONDS` を 0.11 → 0.2 に変えた（案から変えた点）。全スレッドで共有する間隔で、60 / 0.2 = 300件/分 = サイト単位の上限 600件/分の半分。本数を増やしても、応答が速くなっても、この間隔で 300件/分を超えない（0.11 のままだと約545件/分まで許すので、決定の「上限の半分以下」を本数だけでなく間隔でも守る）。8本・1件約6秒では間隔が律速にならない
- `Pacer`（新しいクラス）: 全スレッドで共有する。`wait()` は lock の中で「前の番から間隔の後・全体の待ちの後」の番を取り、その時刻まで待つ。`pause(seconds)` はほかのスレッドの呼び出しを止める
- `inspect_one`: 各回の呼び出しの前に `pacer.wait()`。429・上限超過の 403 を受けて取り直すときは、`pacer.pause(待ち)` で全体を止め、自分は今までどおり `RETRY_WAITS_SECONDS` だけ待って（`own_pause` で全体の待ちを重ねない）取り直す。時間切れ・5xx の待ちは自分だけ（ほかの件を止めない）
- `inspect_all(new_session, ...)`: `ThreadPoolExecutor(max_workers=WORKERS)` に対象を全部渡し、結果を対象の並び順に受け取って行を返す（CSV の行の並び・列は今までどおり。--resume・--monthly の選び方は変えていない）。止める失敗（権限の 403・続く 429 の `SystemExit`）は worker で起き、その URL の番で main に上がる。終わるとき（途中で止まったときを含む）は `shutdown(wait=True, cancel_futures=True)` で、始まっていない URL を呼ばない。`inspected_at` は応答を受けた時刻（今までは書く時刻。差は待ちの分の数秒）
- セッション: requests の `Session` はスレッドの間で共有してよいと保証されていない（requests の文書に thread-safe の保証が無い）ので、スレッドごとに `fetch_gsc._authorized_session()` で作る（`threading.local`）。--sitemaps は別に1つ作る
- ワークフロー・Secret・権限・依存は変えていない
- コミット: 6c61c9cec8

### 検査（scripts/tests/test_inspect_gsc_urls.py）

- 足した検査: `PacerTest`（本数が 4〜8・間隔が上限の半分以下、8本のスレッドで 50回ずつ番を取ると番が間隔ずつずれ 1分の呼び出しが 300件以下〈時計を止めて番の時刻を集める〉、全体の待ちはほかのスレッドに効き自分の取り直しには重ねない）、`ParallelTest`（WORKERS 本が同時に呼ぶ〈Barrier〉、1件の失敗と取り直しがほかの件を止めない〈u0 が u2 の呼び出しを待つ〉、429 の待ちが全体に効く、5xx の待ちはほかに効かせない、書く行の並びと中身が 1本のときと同じ〈先の URL ほど遅く返す〉、--resume で取った URL を呼ばない〈main を通す〉）
- 既存の検査の直し: `run()` の `inspect_all` に渡すものをセッションから「セッションを返す関数」にした（1行）
- 外すと落ちることの確かめ（scratchpad の mutate.py で1つずつ変えて流した。9通りすべてで足した検査のどれかが落ちた）: 並行を1本に → WORKERS本・失敗が止めない、本数を16に → 本数・1分の上限、間隔を 0.05 に → 同、番を共有しない → 1分の上限、429 の全体の待ちを外す → 429 の検査、own_pause を外す → 全体の待ちの検査・上限超過の 403、5xx にも全体の待ち → 5xx の検査、並びを完了の順に → 並びの検査・権限の 403、--resume の飛ばしを外す → resume の検査
- `python3 -m unittest scripts/tests/test_inspect_gsc_urls.py`: 38件 OK（5回流して安定、約2秒）。`python3 -m unittest discover -s scripts/tests`: OK（skipped=1）

### 作業ブランチでの試し

- fetch-gsc.yml を手動実行（task=inspect、inspect_limit=50、commit=false。ワークフローは変えていない）: https://github.com/retroeater/mj/actions/runs/48783832955 （6c61c9cec8、success、ジョブ 12:35:49Z〜12:37:28Z の約1.7分）
- 手順「URL 検査」の出力: `サイトマップの URL: 3747件 / 対象: 3747件 / 今回: 50件(上限 50)`、`再試行: 0回 / 飛ばした URL: 0件`、`検査: 50件 / 44秒(1件あたり 0.89秒)`。429 なし
- 結果の形: commit を外したので CSV は残らない。列は `COLUMNS`・`csv_row` を変えていないので同じ。行の並びは、出力の URL の行（行を書く順と同じ）50件が `sitemap_urls()` の先頭50件と同じ並び（diff で一致）
- 1件あたり 0.89秒は、8本 × 44秒 / 50件 ≒ 1件の応答 約7秒で、順に呼んだときの 6.23秒と同じくらい（並行で応答が遅くならない）

### 変更の後の見込み

- 月次の 1,900件: 1,900 × 0.89秒 ≒ 28分（今の 198分から約170分減。ジョブの準備とテスト 約1分を足して約30分）。月 約170分（約 $1.0）減
- run-monthly の終わり: 02:00 JST の起動・gsc の後に始まり、02:40 JST ごろの見込み
- 1日の上限（2,000件/日）は件数で決まり、並行にしても変わらない

### 文書

- docs/notes/github-actions.md: run-monthly の表の行の所要（約3.3時間 → 8本の並行で約30分の見込み）、「run-weekly.yml・run-monthly.yml」の run-monthly の項の所要・本数・間隔・試しの値と、06:00 JST の余裕の書き方を直した（84fda9bc73）
- 範囲の外で直していない記述: .github/workflows/run-monthly.yml の46行目のコメント（「1,900件で約3.3時間」）、.github/workflows/fetch-gsc.yml の147行目のコメント（「月次は約200分」）。止まる条件（ワークフローは変えない）のとおり直さず報告に書く
- 同じ項の「run-monthly の終わり（1日 05:30 ごろ）の24時間後（2日 05:30 ごろ）より余裕を見て2日 06:00 JST までは手動で URL 検査を起動しない」は、運用の決まり（手動の起動を控える時刻）なので変えずに残した（今より早く終わるので、控える時刻は安全側に残る）。1回目のレビューの指摘で、終わりの時刻の書き方だけ「順に呼んでいたころの 1日 05:30 ごろ。並行にした後は 02:40 ごろの見込みだが、2027-01-01 の実測まではこの幅を保つ」に直した（c7b194aacc）

### 自己レビュー（新しい文脈のサブエージェント、2回）

1回目（origin/cloudflare...84fda9bc73、docs/logs を除く）: 要修正2件・提案5件

| 指摘 | 扱い |
|---|---|
| 要修正1: 止める失敗（403・続く 429）の後も、ほかのスレッドが残りの URL を呼び続ける（待ちを縮めた模擬で 403 の後に 37件、続く 429 で 36回の呼び出し。前は1件で止まる）。docstring の「始まっていない URL は呼ばない」は言い過ぎ | 直した（b53f57463e。`Pacer.stopped` を共有し、worker が例外を受けたら立て、以後は `one` の始めと各回の呼び出しの前に見て呼ばない。検査を2本足した） |
| 要修正2: docs/notes/github-actions.md の同じ段落の終わりの時刻の食い違い（02:40 と 05:30）。87行目（FIXED_SLOW_SECONDS の説明の「約3.5時間」）も古い。docs/gsc/README.md 89行目も「約3.3時間」 | 直した（c7b194aacc。github-actions.md の2か所）。docs/gsc/README.md は差分の範囲（止まる条件 (3)）の外なので直さず、下の「判断が必要なこと」に書く |
| 範囲の外: run-monthly.yml 46行目・fetch-gsc.yml 147行目のコメントの所要、morning_report.py の `FIXED_SLOW_SECONDS`（270分） | 直さず「判断が必要なこと」に書く |
| 提案3: 止まる側の検査が無い。既存の 403 の検査は u3 の応答が無く、例外を捨てて通っている | 直した（b53f57463e・6925d6338d。止まった後に呼ぶ URL の数の検査、取り直しの検査を足し、u3 に応答を与えた） |
| 提案4: 429 の待ちがほかに効くことを inspect_all を通して見ていない | 見送り（own_pause と全体の待ちは PacerTest が直に確かめ、inspect_one が待ちを立てることは `paused_until` で見ている） |
| 提案5: `inspect_one` の `pacer` の既定は使われない | 直した（b53f57463e。必須にした） |
| 提案6: 止めたときの「再試行」の数に、出力していない future の分が入らない | 見送り（止める失敗の後は呼ばなくしたので差はほぼ無い。表示だけの数） |
| 提案7: 番を取って待っている間に別のスレッドが受けた 429 の待ちは効かない | 意図どおり（間隔 0.2秒で最大 WORKERS-1 件。`簡略化:` の1行を Pacer.wait に残した） |

2回目（84fda9bc73..c7b194aacc の scripts・docs/notes）: 要修正1件・提案2件

| 指摘 | 扱い |
|---|---|
| 要修正1: 呼ばずに終えた URL は失敗の URL より後ろの番、は成り立たない（後ろの番の例外で前の番がまだ呼ぶ前に打ち切られ、メインが「飛ばした」と数えて進む）。既存の 403 の検査が 40回中2回落ちる | 直した（6925d6338d。理由 `STOPPED_REASON` の結果はメインで行も数えもせずに進む、docstring を直す、検査を足す）。**2回目のレビューの後の直しなので、レビューを受けていない** |
| 提案1: 全体の待ちの後の呼び出しは止まらない | 直した（6925d6338d。待ちの後にも見る。検査を足した） |
| 提案2: メイン側の中断・書き込みの失敗では止めの印が立たない | 直した（6925d6338d。`finally` で立ててから shutdown。検査を足した） |

- 同じ不具合は CI でも出た: 直した後のコード（c7b194aacc）で回した2回目の試し https://github.com/retroeater/mj/actions/runs/48785299207 が、手順「テスト」の `test_権限の403はすぐ止め書いた行は残る`（`KeyError: 'u3'`）で failure。URL 検査の段は動いていない（API は呼んでいない）。原因は上の要修正1と同じ（並行で u3 が呼ばれ、u3 の例外で止めの印が立ち、u2 が打ち切られる）で、6925d6338d で直した
- 6925d6338d の後: 検査を 20回流して 20回 OK。RetryTest を 40回流して 40回 OK。外すと落ちることの確かめ（6925d6338d で、各3回流した）: 前の9通りはすべて落ちる。足した5通りのうち「worker で止めの印を立てない」「止めた後を数えずに進む、を外す」「待ちの後に見ない」「finally で立てない」は落ちる。「`inspect_one` で待ちの前に見る」を外しても落ちない（待ちの後の判定が同じ役目を持つようになり、待ちの前の判定は番を1つ取らないだけの重複になった）。`python3 -m unittest discover -s scripts/tests`: OK（skipped=1）
- 3回目の試し（6925d6338d）: https://github.com/retroeater/mj/actions/runs/48786606219 success。`検査: 50件 / 45秒(1件あたり 0.90秒)`、`再試行: 0回 / 飛ばした URL: 0件`、429 なし、出力の URL 50件の並びは `sitemap_urls()` の先頭50件と同じ。check-assets（6925d6338d）success
- 今日（12/11）の URL 検査の呼び出しは試しの 50件 × 2回 = 100件（1日の上限 2,000件の内。2027-01-01 の回とは重ならない）

### 止めた理由

- docs/notes/self-review.md「収束」のとおり、2回目のレビューの後にコードを直した（6925d6338d）ので、その直しはレビューを受けていない。マージの条件 (4)（自己レビューで直していない要修正が残らない）を満たしたと言えないため、マージせずに判断待ちで止める
- マージの条件のほかの項目: (1) テストはすべて通り、手順2の検査がある。(2) 試しで結果の形（列は変えず、並びはサイトマップの順）が同じで 429 なし。(3) `git diff --name-only origin/cloudflare...HEAD` は scripts/inspect_gsc_urls.py・scripts/tests/test_inspect_gsc_urls.py・docs/notes/github-actions.md・docs/logs/CHAT-1211-WKP-56.md・docs/decisions/automation.md（docs/gsc/ の下のファイルは無い。試しは commit を外した）
- 作業ブランチはコードを含むので cloudflare へは入れない（ログは未マージの work/ からも mj-logs へ写る）
- #564 に判断待ちのコメントを書く（下の issue の項）

## 報告

- 状態: 判断待ち / 続き: CHAT-1211-WKP-57
- ブランチ: work/1211-wkp-gsc
- ログ: https://github.com/retroeater/mj/blob/work/1211-wkp-gsc/docs/logs/CHAT-1211-WKP-56.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1211-wkp-gsc
- 確認用URL: なし（ページは変えていない）
- マージ: 未（平野さんの判断待ち。2回目のレビューの後にコードを直したため）
- issue: #564（判断待ちのコメント https://github.com/retroeater/mj/issues/564#issuecomment-7621178200 ）
- 判断が必要なこと:
  - 2回目の自己レビューの後の直し 6925d6338d（止めた後の URL を飛ばしに数えずに進む・全体の待ちの後と途中で閉じたときにも止める・検査を足す）がレビューを受けていない。続きの指示で、この差分（c7b194aacc..6925d6338d の scripts）だけのレビューを受け、要修正が無ければマージしてよいか。そのときに、`inspect_one` の待ちの前の止めの判定（待ちの後の判定と重複し、外しても検査が落ちない）を外すかも決める
  - 朝の報告の月次の遅れの閾値 `FIXED_SLOW_SECONDS`（scripts/morning_report.py、270分）は、URL 検査を含めて約205分の月次を前提にした値。並行にした後は約35分の見込みで、順に呼んでいたころの所要に戻っても知らせない。2027-01-01 の実測の後に見直すか（この指示では変えていない）
  - 範囲の外で古くなった所要の記述（直していない）: .github/workflows/run-monthly.yml 46行目のコメント「1,900件で約3.3時間」、.github/workflows/fetch-gsc.yml 147行目のコメント「月次は約200分」、docs/gsc/README.md 89行目「約3.3時間」「1日 05:30 ごろ」。直す指示を出すか
  - 手動で URL 検査を起動しない幅（月末日 02:00 から2日 06:00 JST まで）は、2027-01-01 の実測までは今のまま保つと書いた。実測の後に縮めるか
- 未確認の項目:
  - 2027-01-01 の予約の実行（run-monthly のジョブ `inspect`、02:00 JST 起動）で、全件（1,900件）の所要（見込み約30分）・429 の回数（再試行の数）・結果の件数（`検査: n件`・飛ばした URL）。マージの後に、mj の Actions の実行の画面か mj-logs の morning.md で見る
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj ed395887）: https://github.com/retroeater/mj-logs/tree/main/guide/ed395887

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/ed395887/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/ed395887/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/ed395887/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/ed395887/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/ed395887/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/ed395887/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/c6f543a3.md
