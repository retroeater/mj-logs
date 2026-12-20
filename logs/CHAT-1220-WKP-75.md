# CHAT-1220-WKP-75

- 着手日時: 2026-12-20
- 対象issue: #564
- ブランチ: work/1220-wkp
- 着手時HEAD: bbddff26b0

## 指示

【Claude作成】Claude Code 向け指示：check-assets で回る Worker のテストを、確かめの範囲を減らさずに速くする（WKP-74 の残りの案(a)）
Chat-Ref: CHAT-1220-WKP-75
マージ: 承認済み（チャットで）。ただし下の「マージの条件」をすべて満たすときだけ
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1220-wkp を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1220-wkp の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1220-wkp を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1220-WKP-74（判断待ち）の続き。check-assets のうち Worker のテストが回る回（12/12〜19 の約12%）は、すべて課金2分だった。Worker のテストを速くして、その回も60秒以下（課金1分）に近づける。確かめの範囲（テストの件数・見る対象）は減らさず、Worker 本体（src）の動きは変えない。
決定（2026-12-20、平野さん。WKP-74 の「判断が必要なこと」への回答）

* 残りの案のうち (a) Worker のテストを速くする、を入れる。(b) node・git を起動する Python のテストを軽くする、は入れない
* 案C（node のテストを Python のテストと同時に回す）は WKP-74 で遅くなったので入れていない（そのまま）
* この指示は下の「マージの条件」をすべて満たせばマージしてよい

前提（チャット側。平野さんの決定ではない）

* WKP-74 の値（数え直すこと）: 直した後の check-assets は 48・52・75秒（75秒は遅いランナー）。Worker のテストが回る回は全部2分。遅いテストの例は workers/ask/test/variants.test.mjs（16.6秒）。テストの件数は workers 446
* 遅い原因の見当（sleep・タイマー・大きな読み込み・毎回の起動など）は、実物で測ってから決める。2026-12-11 に mock.timers を入れた直し（CHAT-1211-WKP-47〜51 のどれか）があるので、同じ手を重ねて書かない
* 時間にきわどいテスト（test_inspect_gsc_urls.py の sleep の差で順を決めるもの）は WKP-74 のレビューで挙がった。この指示では触らないが、落ちたらまずそこを見る

手順

1. #564 に着手中のコメントを書く（本文・状態・ラベルは変えない）。CHAT-1220-WKP-74 のログの `## 報告` の状態の末尾に `/ 続き: CHAT-1220-WKP-75` を足して push する。`git branch -r --no-merged origin/cloudflare` の各ブランチと cloudflare の差に workers/*/test/・check-assets.yml・scripts/run_tests_parallel.py があるかを見る。
2. Worker のテストをファイルごと・テストごとに所要を測り、上位を表にしてログに書く。遅い理由を実物で確かめ、確かめの範囲を減らさずに縮める案（例: 実時間の待ちをモックの時計に替える、共有できる準備を一度にまとめる、ファイルを並行で回す）を、縮む秒数の見込みつきで挙げる。
3. 範囲を減らさず、新しい依存も足さない案を直す。直す前と後の件数（workers の各 Worker・合計）が同じことを確かめる。新しい文脈のサブエージェントに差分をレビューさせる（docs/notes/self-review.md）。作業ブランチで、Worker のテストが回る形で check-assets を3回手動実行し、所要（秒）をログに書く。マージの条件をすべて満たせばマージし、#564 に、直したこと・3回の所要・減る分の見込みをコメントする。60秒以下にそろわなければ、理由と残りの案を「判断が必要なこと」に書く（直した分はマージしてよい）。

マージの条件（すべて満たすときだけマージする。1つでも満たさなければマージせずに判断待ちで止まる）

1. `python3 -m unittest discover -s scripts/tests` と、Worker のテストが通る
2. テストの件数（workers の合計・Python・JS）が、直す前と同じか多い
3. 差分が workers//test/・Worker のテストの実行のしかた（check-assets.yml・scripts/run_tests_parallel.py など）・それに伴う文書・docs/logs/・docs/decisions/ だけ（workers//src/ と wrangler の設定は変えない）
4. 作業ブランチで check-assets（Worker のテストが回る形）を手動実行して success（3回とも）
5. レビュー（往復は2回まで）で、直していない要修正の指摘が残らない
6. `origin/cloudflare` の取り込みで衝突しない（両方の変更が両立する衝突〈追記どうし・隣り合う行〉は両方を残して解いてよい。解いた後の該当箇所をログに引用する）

止まる条件

* #564 に他セッションの着手中コメントがある
* 縮めるには確かめの範囲を減らす（テストを外す・対象を狭める）か、Worker 本体（src）を変えるしかない（直さずに、案と影響を「判断が必要なこと」に書いて止まる）
* 新しい依存（npm のパッケージ・外部のアクション）が要る（足さずに止まる）
* 未マージの work/ ブランチが同じファイルの同じ行・テストを変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる。hook が検査の無いことを理由に止めたときは、理由の文のとおりに検査を1回実行してやり直してよい）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。マージの条件1〜6の結果を1行ずつ、直す前の上位の表、直した後の3回の所要と run の URL、#564 のコメントの URL を書く
* 決定は docs/decisions/automation.md に足す（上の「決定」の全部）
* マージは冒頭の「マージ:」の行とマージの条件のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1220-WKP-75.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 手順0・1（着手前の確認）

- 「指示」欄の末尾は指示文の最後の行と一致。冒頭の雛形の行: 欠けなし。同じ Chat-Ref のコミット: なし
- 作業ブランチ work/1220-wkp は origin/cloudflare（bbddff26b0、ほかの系列の docs だけが進んでいた）へ早送りしてから始めた
- #564 の他セッションの着手中コメント: なし。着手中: https://github.com/retroeater/mj/issues/564#issuecomment-7881130319
- CHAT-1220-WKP-74 のログの状態に「/ 続き: CHAT-1220-WKP-75」を足した（450974b6c8）
- 未マージの `work/` ブランチと cloudflare の差に、workers/*/test/・check-assets.yml・scripts/run_tests_parallel.py・.github/actions/worker-tests/ を変えるものは無い

### 手順2（直す前の測り）

- 件数（数え直し）: workers 446（ask 376・hit 16・pros-redirect 7・scheduler 47、39ファイル）。前提の値と一致。Python 3,619・JS 374
- 12/12〜19 の check-assets で Worker のテストが回った 37回（WKP-74 の集計の元データ）: ジョブの中央値 122秒（65〜158秒）、Worker のテストの段の平均 47.8秒・中央値 53秒。課金は 3分 20回・2分 17回（計 94分）
- 遅い理由1（いちばん大きい）: `node --test` がファイルを同時に回す本数の既定は「CPU の数 − 1」で、CPU 2 のランナーでは1本ずつ順に回っていた（ローカルで `taskset -c 0,1` にすると `os.availableParallelism()` は 2、既定の実行は 39.6秒で `--test-concurrency=1` の 39.8秒と同じ）。本数ごと（CPU 2）: 1本 39.8秒・2本 25.9秒・3本 30.2秒・4本 30.5秒
- 遅い理由2: ファイルごとの所要（手元、1ファイルずつ、秒）

| ファイル | 所要 | 重いテスト（ミリ秒） | CPU の大半 |
|---|---|---|---|
| ask/test/variants.test.mjs | 16.6 | 実データ(5大会と名簿を結ぶ) 6,625・表の字を含む名前 3,162・データに無い名前の旧字体 1,407・連盟の外の人 688 | テスト側の照らし `plain` 26%・`narrowFold` 12%・テストから毎回呼ぶ `knownNames` 12%（本体の `normalize` 24%） |
| ask/test/direct.test.mjs | 6.2 | 出身地の問い 3,025〜3,668 | 本体（`normalize` 33%・`foldBy` 11%） |
| ask/test/members.test.mjs | 3.2 | 記録のある選手と読みが同じ在籍者 1,464〜1,723 | 本体（`normalize` 41%） |
| ask/test/count.test.mjs | 3.0 | 全選手の出場の期数 991〜1,472 | 本体（`latestTerm` 22%・`knownNames` 21%） |
| ask/test/player.test.mjs | 2.9 | 直近の期の書き方 1,731〜1,871 | 本体（`latestTerm` 37%・`knownNames` 35%） |
| ask/test/titles.test.mjs | 1.8 | — | — |
| ask/test/cross.test.mjs | 1.7 | — | — |

縮める案（確かめの範囲は減らさない）と見込み:

| # | 案 | 見込み | 扱い |
|---|---|---|---|
| A | worker-tests の部品で `--test-concurrency="$(nproc)"`（CPU 2 で2本ずつ） | CPU 2 で 39.8 → 25.9秒（約14秒） | 直す |
| B | variants.test.mjs のテスト側の照らし（`hitsOf`）で、大会のデータごとに名前とそろえない正規化を1回だけ作る（WeakMap。本体の索引と同じ「データは読み込んだ後に変えない」前提）。`narrowFold` は狭い字の Set で引く | variants が 約12秒 → 約5秒（テストの中の合計）。A と合わせて CPU 2 で 約21秒 | 直す |
| C | 本体の `normalize`・`latestTerm`・`knownNames` を覚えておく形にする | direct・members・count・player の 約10秒（1プロセスの合計） | 入れない（src を変える。止まる条件）。「判断が必要なこと」に書く |
| D | ファイルを1つのプロセスで回す（`--test-isolation=none`） | ファイルごとの起動（約0.3〜0.5秒 × 39） | 入れない（`useVariants`・`linkVariants` のようなモジュールの状態がファイルをまたいで残り、確かめの条件が変わる） |
| E | Worker のテストを別のジョブに分ける | 課金は 1分 + 1分 で今の2分と同じ | 入れない（減らない） |

### 手順3（直す・確かめる）

- 直したもの（c0f40e21ba）: 案 A（.github/actions/worker-tests/action.yml。run-daily.yml も同じ部品を使うので両方に効く）と案 B（workers/ask/test/variants.test.mjs のテスト側の関数だけ）、docs/notes/github-actions.md の部品の説明。workers/*/src/・wrangler の設定は変えていない
- 案 B の同値の確かめ: 古い `hitsOf`・`narrowFold` と新しいものを、実データの5大会と名簿で 5,269 の問い（名前・読み・表の字を変えたもの）と表のすべての字にかけて比べ、違い 0
- 同時に回したときの失敗の拾い: わざと落ちるテストを3ファイルに置いて `--test-concurrency=3` で回し、report.js が failed=true と3件の名前をすべて出すことを確かめた（確かめた後に消した）
- Worker のテストにファイルの書き出し・ポートを開くもの（writeFile・mkdtemp・tmpdir・listen）は無い（同時に回しても取り合わない）
- 手元（CPU 2、`taskset -c 0,1`）: 直す前 39.6〜39.8秒 → 直した後 21.8秒・20.5秒。1ファイルずつの合計は 35.3秒（variants 6.7・direct 5.3・count 2.8・members 2.7・player 2.4）
- 件数: workers 446（ask 376・hit 16・pros-redirect 7・scheduler 47、すべて通る）・JS 374・Python 3,619（OK、skipped 1）。直す前と同じ
- check-assets を作業ブランチ（c0f40e21ba）で3回（いずれも Worker のテストが回り、成功）:

| 実行 | ジョブ | チェックアウト | 共通の部品 | Python の依存 | Python のテスト | Worker のテスト（node の duration_ms） |
|---|---|---|---|---|---|---|
| https://github.com/retroeater/mj/actions/runs/50586719246 | 111秒 | 13 | 6 | 4 | 43 | 39（39,320） |
| https://github.com/retroeater/mj/actions/runs/50586724952 | 114秒 | 17 | 9 | 6 | 40 | 33（32,655） |
| https://github.com/retroeater/mj/actions/runs/50586730613 | 120秒 | 12 | 6 | 4 | 49 | 45（44,977） |

  - 3回とも `ℹ tests 446`・`ℹ tests 374`・`Ran 3619 tests` を確かめた。ログに `--test-concurrency="$(nproc)"` の行が出ている
  - ランナーの速さは回ごとに約1.8倍ばらつくため、同じジョブの中の「Worker のテスト ÷ Python のテスト」で比べた: 直す前（12/12〜19 の 36回、Worker が20秒を超えた回）中央値 1.22 → 直した後 0.91・0.83・0.92（約25〜30%短い）
  - 3回の Python のテストは 40〜49秒で遅いランナーだった。速いランナー（Python 約28秒）なら Worker のテストは約25秒・ジョブは約75秒の見込み（見込み。確かめていない）
  - 課金: 3回とも2分。直す前は37回のうち20回が3分だったので、Worker のテストが回る回の3分が2分になる見込み
- 60秒以下にならない理由: ジョブの残りはチェックアウト 12〜17秒・Python のテスト 28〜49秒・Worker のテスト 25〜45秒で、Python と Worker の両方が直列に回る。Worker のテストの残りの重さは本体（src）の `normalize`・`latestTerm`・`knownNames` で、src を変えない範囲では縮められない（止まる条件「範囲を減らすか src を変えるほかに縮める手が無い」に当たるので、ここで止めて「判断が必要なこと」に書く）

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 6a1e34d0）: https://github.com/retroeater/mj-logs/tree/main/guide/6a1e34d0

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/6a1e34d0/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/6a1e34d0/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/6a1e34d0/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/6a1e34d0/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/6a1e34d0/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/6a1e34d0/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/bbddff26.md
