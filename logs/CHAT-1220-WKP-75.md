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

### レビュー（1回目、新しい文脈のサブエージェント。対象 c0f40e21ba の差分〈action.yml・github-actions.md・variants.test.mjs〉）

- 観点: (a) 新しい `hitsOf`・`narrowFold` が古いものと同じ結果を返すか (b) ファイルを同時に回して結果が変わる・不安定になることはないか、report.js が落ちたテストを拾えるか (c) `$(nproc)` がランナーで正しく動くか (d) 文書が正確か (e) CLAUDE.md「コード規約」
- 結果: 直さないといけない点なし。レビュー側も別に確かめた。
  - 同値: 5大会 × 30,525 の問い、944字、わざと崩した名簿で違い 0
  - 同時に回す本数: 1・2・4本で446件すべて通り、テスト名の集合は同じ
  - report.js: 4本同時に回した TAP から落ちたテスト24件を正しく拾った
  - ランナー: check-assets・run-daily とも ubuntu-latest（CPU 2）、Node v24.24.0。既定の本数は「CPU の数 − 1」で、コメントの説明は正しい
- 細かい提案と扱い:

| # | 提案 | 扱い |
|---|---|---|
| 1 | action.yml のコメントの「約40秒 → 約26秒」は手元の taskset の値で、ランナーの値（32.7〜45.0秒）と取り違えられる | 直した。「手元の CPU 2 で」と書いた（68afb85d25。コメントだけの変更なので、check-assets を1回回し直した〈下〉） |
| 2 | variants.test.mjs の既存の `簡略化:` のコメント「広げるなら名前の索引を問いごとに作り直さない形にしてから」は、テスト側では満たされたので書き直すべき | 直さない。広げたときに遅くなるのは問いごとに呼ぶ本体の `result`（src の照らし）でもあり、テスト側だけで条件が満たされたとは言えない。自分が書いていない行のため触らない（コード規約） |
| 3 | テスト側の WeakMap のコメントに「書き換えるなら写し直したデータで引く」まで書く | 直さない（データを書き換えるテストは今は無い。変更行を増やさない） |

- 2回目のレビュー: しない（直さないといけない点が無く、直したのはコメントの一語だけのため）

### レビューの提案1を直した後の手動実行（68afb85d25、4回目）

- https://github.com/retroeater/mj/actions/runs/50587265991: 成功。ジョブ 76秒（チェックアウト 11・共通の部品 5・Python の依存 2・Python のテスト 29・Worker のテスト 24〈duration_ms 23,839〉）。`ℹ tests 446`・`ℹ tests 374`・`Ran 3619 tests` を確かめた
- 速いランナーに当たった回。Worker ÷ Python は 0.83（直す前の中央値 1.22）。上の見込み（Worker 約25秒・ジョブ約75秒）どおりで、課金は2分（60秒を16秒超える）

### マージ

- origin/cloudflare は 6a1e34d036 へ進んでいた（CHAT-1220-MCK-53 の docs だけ: docs/decisions/operations.md・docs/logs/CHAT-1220-MCK-53.md・docs/notes/hit-worker.md）。この差分と重なるファイルは無い。取り込んでから cloudflare へ push する
- cloudflare へ push した（`6a1e34d036..bc23e85050`）。push の直前に取り直して `git merge-base --is-ancestor origin/cloudflare HEAD` を確かめた
- #564 に結果を書いた: https://github.com/retroeater/mj/issues/564#issuecomment-7881394210

## 報告

- 状態: 判断待ち（直した分はマージ済み。60秒以下にはそろっていない）
- 結果:
  - Worker のテストの段を約25〜30%短くした。直したのは2つ。
    - ファイルを CPU の数だけ同時に回す（CPU 2 のランナーでは1本ずつ回っていた）
    - variants.test.mjs のテスト側の照らしを大会ごとに1回だけ作る
  - 同じジョブの「Worker ÷ Python」は、直す前の中央値 1.22 → 直した後 0.83〜0.92
  - ジョブは 76〜120秒。直す前は 65〜158秒、中央値 122秒で、37回のうち20回が3分の課金だった
  - 件数は変わっていない。src・wrangler の設定は変えていない
- マージの条件:
  1. unittest と Worker のテスト: 通る（Python 3,619 OK・workers 446 pass・JS 374 pass）
  2. テストの件数: workers 446（ask 376・hit 16・pros-redirect 7・scheduler 47）・Python 3,619・JS 374。直す前と同じ
  3. 差分の範囲: .github/actions/worker-tests/action.yml・workers/ask/test/variants.test.mjs・docs/notes/github-actions.md・docs/logs/・docs/decisions/ だけ（src・wrangler の設定は変えていない）
  4. Worker のテストが回る手動実行: c0f40e21ba で3回成功。コメントだけ直した 68afb85d25 でも1回成功
  5. レビュー（1回）: 直さないといけない点なし。提案3つのうち1つを直した（`## 経過`「レビュー」の表）
  6. origin/cloudflare の取り込み: 衝突なし（進んでいたのは CHAT-1220-MCK-53 の docs だけ）
- 直す前の重いもの（手元、1ファイルずつ）:

| ファイル | 秒 | 主な理由 |
|---|---|---|
| ask/test/variants.test.mjs | 16.6 | テスト側の照らしが問いごとに名前と読みを正規化し直していた |
| ask/test/direct.test.mjs | 6.2 | 本体の normalize・foldBy |
| ask/test/members.test.mjs | 3.2 | 本体の normalize |
| ask/test/count.test.mjs | 3.0 | 本体の latestTerm・knownNames |
| ask/test/player.test.mjs | 2.9 | 本体の latestTerm・knownNames |
| 段全体（CPU 2） | 39.8 | ファイルを1本ずつ回していた（既定の本数が CPU の数 − 1） |

- 直した後の手動実行（Worker のテストが回った回）:
  - https://github.com/retroeater/mj/actions/runs/50586719246: ジョブ 111秒・Worker のテスト 39秒
  - https://github.com/retroeater/mj/actions/runs/50586724952: ジョブ 114秒・Worker のテスト 33秒
  - https://github.com/retroeater/mj/actions/runs/50586730613: ジョブ 120秒・Worker のテスト 45秒
  - （コメントを直した後の4回目）https://github.com/retroeater/mj/actions/runs/50587265991: ジョブ 76秒・Worker のテスト 24秒
- #564 のコメント:
  - 着手中: https://github.com/retroeater/mj/issues/564#issuecomment-7881130319
  - 結果: https://github.com/retroeater/mj/issues/564#issuecomment-7881394210
- 判断が必要なこと:
  - 60秒以下にそろっていない。速いランナーでも76秒で、課金は2分。
    - 残りの内訳はチェックアウト 約11秒・Python のテスト 約29秒・Worker のテスト 約24秒。
    - Worker のテストの残りの重さは本体（src）の normalize・latestTerm・knownNames。src を変えない範囲では、これ以上縮める手が見つからない。
    - 残りの案:
      - (1) 本体で normalize・latestTerm・knownNames の結果を覚えておく（src を変える。ask の挙動は変えない形で、テストは約10秒短くなる見込み）
      - (2) 60秒の目標を、Worker のテストが回る回だけ「2分の課金に収める」に改める
      - (3) このままにする
      - Worker のテストを別のジョブに分ける案は、課金が 1分 + 1分 で変わらない。1プロセスで回す案（`--test-isolation=none`）は、モジュールの状態がファイルをまたいで残り、確かめの条件が変わる。どちらも入れない
  - 指示文の冒頭の雛形の行: 欠けなし
- 未確認の項目:
  - 節約は見込み（Worker のテストが回る回の3分が2分になる）。直した後の4回はすべて2分だったが、遅いランナーでも2分に収まり続けるかは回数を重ねないと分からない
- 決定: docs/decisions/automation.md「2026-12-20（CHAT-1220-WKP-75、#564）」に足した

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj bc23e850）: https://github.com/retroeater/mj-logs/tree/main/guide/bc23e850

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/bc23e850/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/bc23e850/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/bc23e850/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/bc23e850/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/bc23e850/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/bc23e850/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/bbddff26.md
