# CHAT-1211-WKP-49

- 着手日時: 2026-12-11
- 対象issue: #564（#298 は経緯の参照）
- ブランチ: work/1211-wkp-test
- 着手時HEAD: 22cfe5d0d4

## 指示

【Claude作成】Claude Code 向け指示：check-assets のテストを速くする（node の実時間の待ちを mock.timers に、test_search_match の node 起動を1回に、Python のテストを2プロセスで並行に）してマージする（#564・#298） Chat-Ref: CHAT-1211-WKP-49 マージ: 承認済み（チャットで）。条件: (1) テスト（`python3 -m unittest discover -s scripts/tests`）と node のテストが通る。案4 で2つに分けて回したテストの件数の合計が、分ける前の件数（約3,020件）と一致する (2) 作業ブランチで `scripts/` を変えた push を起こし、check-assets が success。所要を変更の前と後で比べてログに書く (3) 案4 は、作業ブランチの実測で Python のテストの段が10秒以上縮んだときだけ入れる。縮まなければ案4 を外し、案1・2 だけでマージする (4) cloudflare との差分（`git diff --name-only origin/cloudflare...HEAD`）が、テストのファイル（live_status・ime_enter・calendar の各 test.js と test_search_match）・`.github/workflows/check-assets.yml`・案4 の分け方のスクリプト（とそのテスト）・docs/notes/github-actions.md の該当の項・CHAT-1211-WKP-48 と このログ・docs/decisions だけ (5) 自己レビューで直していない要修正が残らない。60秒を切れたかはマージの条件にしない。1つでも満たさなければマージせずに止まる 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1211-wkp-test の作成と push、cloudflare へのマージを許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1211-wkp-test を使う（work/1211-wkp-ci は CHAT-1211-WKP-48 でマージ済みのため、名前を分ける）。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
check-assets でテストを回す回（約8割、CI で約93〜97秒・課金2分）を縮め、できれば60秒未満（課金1分）にする。CHAT-1211-WKP-48 の遅いテストの洗い出しの案1・2・4 を入れる。
決定（2026-12-11、平野さん）

* WKP-48 の案1・2・4 を入れる。案3（node と Python を同じ段の中で並行に走らせる）は入れない（案1 で node が数秒になれば効きがほぼ無いため）
   * 案1: live_status.test.js と ime_enter.test.js の実時間の待ち（200ms ずつ）を node:test の組み込みの `mock.timers` に替える。WKP-48 で間欠的に1回落ちた calendar.test.js:112（5ms の `tick()` で待つ形）も同じ形に替える
   * 案2: test_search_match の `test_each_index_same_players_same_order` で、5つの索引ごとに node を起動している形を1回の起動にまとめる
   * 案4: Python のテストを標準ライブラリだけで2つのプロセスに分けて並行に回す（新しいパッケージは入れない）
* 上の「マージ:」の行の条件 (1)〜(5) をすべて満たしたら Code が cloudflare へマージしてよい（ほかの問いと分けて聞いた）。60秒を切れたかはマージの条件にしない

前提（チャット側。平野さんの決定ではない）

* WKP-48 の測定: Python は手元で約35秒（CI で50〜55秒）、上位10ファイルで76%、test_search_match の1件（6.4秒）で約2割。node は手元で13.6秒（CI で約20秒）で、live_status.test.js の実時間の待ち（13.5秒）でほぼ決まる。CI でテストを回す run は約93〜97秒（チェックアウト12秒・依存4秒を含む）
* private のリポジトリの GitHub ホストのランナーのコア数は、公式の記述と実物（`nproc`）で確かめてログに書く。2コアなら案4 の効きは限られる見込み
* 案4 の分け方は、discover の結果を件数か所要で二分する形など Code が選ぶ。片方のプロセスが落ちたらジョブが落ちること、2つの出力が読めることを確かめる。分けたせいで漏れたテストが無いことを、件数の一致（条件 (1)）で確かめる
* WKP-48 のマージ後の確かめ（ログ・決定だけの作業ブランチが cloudflare を取り込んだ push で、check-assets がテストを回さず課金1分）は、このセッションの push で起これば run の ID をログに書く。起こらなければ触れなくてよい（チャット側が朝の報告で確かめる）

手順

1. CHAT-1211-WKP-48 のログの `## 報告` の状態の末尾に `/ 続き: CHAT-1211-WKP-49` を足し、「判断が必要なこと」に回答（案1・2・4 を採り案3 は採らない、calendar.test.js は案1 と同じ形に替える）を書く。決定を docs/decisions/automation.md に足す
2. 案1・2 を入れる。案1 は変更の前に、実時間の待ちを mock.timers に替えてもテストが同じことを確かめているか（待ちの後の状態を見ているか）を確かめる。手元で node と Python のテストを回し、所要を測る
3. 案4 を入れ、作業ブランチで `scripts/` を変えた push を起こして check-assets の所要を測る（変更の前の run と比べる）。Python のテストの段が10秒以上縮まなければ案4 を外す（外した版で、もう一度 push して確かめる必要は無い。案1・2 の分の所要は手順2の手元の測定と、案4 を入れた run の node の段で見る）
4. 自己レビュー（docs/notes/self-review.md）。往復は2回まで。origin/cloudflare を取り込んで「マージ:」の行の条件を確かめ（確かめた一覧をログに書く）、`git push origin work/1211-wkp-test:cloudflare` でマージする。#564 にコメントする（本文・状態・ラベルは変えない）

止まる条件

* 「マージ:」の行の条件のどれかを満たさない（満たさなかった条件と中身を書く）
* 案1 で、実時間の待ちを替えるとテストが確かめていることが変わってしまう（変わる点を書いて、そのテストは替えずに残し、止まらず続ける。全部が当たるなら止まる）
* 案4 に新しいパッケージが要る（入れずに案4 を外して続ける）
* 未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare` で確かめる）が同じテストのファイルか check-assets.yml の同じ箇所を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く）
* 取り込みで docs/decisions・docs/logs の末尾の追記どうし以外の衝突が出た（docs/notes/branch-operations.md が解き方を決めている衝突は除く）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。check-assets のテストを回す回の所要（前・後）、60秒を切れたか、案4 を入れたか外したか、月あたりの見込みの減りを報告に書く
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1211-WKP-49.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認（2026-12-11 11:5x JST）

- 0章: ログの「指示」欄の末尾は指示文の最後の行と一致
- Chat-Ref: `git log --all --grep CHAT-1211-WKP-49` は0件。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は欠けなし
- issue: #564 は open。最後のコメントは WKP-48 のマージの報告で、ほかのセッションの着手中は無い。着手中のコメント https://github.com/retroeater/mj/issues/564#issuecomment-7608154472
- 作業ブランチ: work/1211-wkp-test はローカル・リモートとも無く、`git checkout -b work/1211-wkp-test origin/cloudflare`（22cfe5d0d4）。ログを単独で push（fb7e14d73a）
- 未マージの work/ ブランチで、変えるファイル（live_status・ime_enter・calendar の各 test.js、test_search_match.py、check-assets.yml）を変えているものは無い。docs/notes/github-actions.md は `work/1103-ryo5`・`work/1209-rsc`・`work/1210-fcs` が別の項を変えている

### 手順1（WKP-48 のログと決定）

- WKP-48 の `## 報告` の状態に「/ 続き: CHAT-1211-WKP-49」、「判断が必要なこと」に回答の行を足し、docs/decisions/automation.md に WKP-49 の節を足した（a912b8b869）

### 手順2（案1: node のテストの仮の時計）

- 変える前の確かめ: 3つのファイルとも、待ちの後で状態（文・候補の数・選ばれたか・書き換えの並び）を見ている。対象の JS（live.js・saikyo.js・league.js・pro.js・calendar.js と fake_dom.js）の時計は `setTimeout`・`clearTimeout` と、fake_dom の `requestAnimationFrame`（中身は `setTimeout(fn, 0)`）。Date は日付の文字を作るのに使うだけで、待ちには関わらない
- 形: `test.mock.timers.enable({ apis: ['setTimeout'] })` を各テストの前に入れ、後で `reset()`。待ちは、仮の時計を 10ms ずつ進め、その合間に `setImmediate` で Promise の続き（fetch など）を流す。実時間で待つのと同じ順で timer が動く。calendar.test.js の `tick()` は、Promise の続きを流してから 5ms 進める
- 確かめる中身が変わらないことの確かめ: assets の JS をわざと壊し、変える前（HEAD の版を写した一時のファイル）と後のテストに当てた。結果は次のとおりで、どれも同じだった（壊したコードは `git restore` で戻した）
  - live.js の描画の待ち 120→250ms: 前後とも 3件 fail
  - league.js の `e.isComposing ||` を外す: 前後とも 1件 fail
  - saikyo.js の候補の描画 120→300ms: 前後とも 3件 fail
  - calendar.js の状態の文 0→50ms: 前後とも 2件 fail
  - live.js の blur の close 150→260ms: 前後とも 0件。前からこのテストでは拾わない
- 所要（手元、ファイルごとに `node --test <file>`）: live_status 13.5秒 → 0.16秒、ime_enter 5.5秒 → 0.14秒、calendar 0.16秒 → 0.10秒。node のテスト全体は 13.6秒 → 0.18秒（111件 pass）。10回続けて流して fail 0
- 止まる条件の「確かめることが変わる」には当たらない。3つとも替えた

### 手順2（案2: test_search_match）は入れていない

- 測った結果: node の起動は 0.03秒（league.js・pro.js の require を含めても 0.03秒）。索引ごとの1回の所要は houou 1.78秒・ouka 0.16秒・jwrc 0.41秒・wrcr 0.17秒・pro 4.08秒で、ほとんどが node の中の計算
- pro の内訳: 基準の写しの照合 0.13秒・pro の基準 0.11秒。一方、`league.rank` に毎回 `league.keys(...)` を渡す部分が 1.92秒、`pro.searchKeys(p)` を語ごとに作る部分が 2.08秒。語ごとに全選手の引く語を作り直す計算が大半
- 起動を1回にまとめて減るのは 5回分の起動（約0.1秒）だけ。WKP-48 で書いた「起動と大きな JSON の受け渡しの分が減る」という見立ては誤り（私の見立てで、測っていなかった）。指示の手段（起動を1回に）では効かないので入れていない。代わりの手段は `## 報告`「判断が必要なこと」

### 手順3（案4: Python のテストを2プロセスで）

- `scripts/run_tests_parallel.py`（標準ライブラリだけ）: discover の結果をファイル（モジュール）ごとに分け、`multiprocessing.Pool(2)` の空いたプロセスへ1ファイルずつ渡す（`imap_unordered`）。子は `loadTestsFromName` で読んで回す。通ったファイルの出力は捨て、落ちたファイルの出力だけを出す。読み込めないファイル（discover の `_FailedTest`）は親で回して落とす。回した件数の合計が `suite.countTestCases()` と違えば失敗にする。最後にプロセスごとのファイル数・件数・秒を出す
- 検査 `test_run_tests_parallel.py`: 全部通る（終了コード 0・件数・通ったファイルの出力を出さない）、1つ落ちる（終了コード 1・落ちたファイルの出力）、読み込めないファイル（終了コード 1）、件数が違う（`summarize` が偽）。スクリプトは subprocess で起動する。並行に回した子のプロセス（daemon）の中では Pool を作れない（最初の版を並行に回したら3件落ちて分かった）
- 手元: 並行 19.2〜20.6秒（1回目 36.3秒の discover と同じ 3,030件）。CI の Python 3.14 の既定（forkserver）を `set_start_method('forkserver')` で真似ても 20.6秒で OK
- check-assets.yml の「Python のテスト」を `python3 scripts/run_tests_parallel.py` に替え、docs/notes/github-actions.md の一覧の行と「共通の部品」の全件の行を直した
- 成果物のコミット: 案1 は 2570547dc4、案4 は fb19b162a2（案4 を外すときに戻しやすいよう分けた）

### 作業ブランチの check-assets（`scripts/` を変えた push）

| run | 中身 | ジョブ | チェックアウト | node | 依存 | Python |
|---|---|---|---|---|---|---|
| 48694412338（前。WKP-48 の取り込みの push） | 変更前 | 96秒 | 13秒 | 19秒 | 5秒 | 52秒 |
| 48693962782（前。WKP-48 の `.html` の push） | 変更前 | 90秒 | 10秒 | 20秒 | 2秒 | 53秒 |
| 48702938604（後。fb19b162a2） | 案1・案4 | 53秒（03:03:42〜03:04:35 UTC） | 11秒 | 1秒（111件 pass、duration_ms 800） | 4秒 | 32秒 |

- 後の run の Python の段の出力: 「153 ファイル・3030 件を 2 プロセスで回す(CPU 2)」「プロセス1: 78 ファイル・1364 件・26.5秒」「プロセス2: 75 ファイル・1666 件・29.1秒」「Ran 3030 tests(discover は 3030 件)」「OK」「31.3秒」
- ランナー: Image ubuntu-26.04（Version 20261129.15.1）。`os.cpu_count()` は 2。公式の記述（GitHub ホストのランナーの性能の表）は、このセッションから docs.github.com に届かないので読めていない。実物で2コアと確かめた
- Python の段は 52〜53秒 → 32秒（約20秒減）で、条件 (3) の「10秒以上」を満たす。案4 は入れたままにする

### 手順4（自己レビュー）

1回目（新しい文脈のサブエージェント、`git diff a912b8b869 fb19b162a2`。観点は仮の時計で確かめる中身が変わらないか・並行の漏れと二重・失敗の出し方・文書・コード規約）:

| 指摘 | 扱い |
|---|---|
| 要修正: `multiprocessing.Pool` は、ワーカーが死ぬ（`os._exit`・クラッシュ・OOM）とそのタスクを失って永久に待つ。check-assets には `timeout-minutes` が無く、既定の6時間まで走る（レビュー側が `os._exit(3)` で再現） | 直した（5634e2daa0。`concurrent.futures.ProcessPoolExecutor` に替え、`BrokenProcessPool` で落ちる。検査 `test_dead_worker_fails_without_hanging`） |
| 提案: 件数を `testsRun` で比べると、setUpClass の SkipTest でクラスごと飛ばしたときに discover は OK なのに食い違いで落ちる | 直した（5634e2daa0。ファイルごとに読んだ件数〈`countTestCases`〉で比べる。検査 `test_class_skip_is_not_a_count_mismatch`） |
| 提案: 回すファイルをテストのクラスの `__module__` で決めると、別のファイルの TestCase を import するだけのファイルが回らない（件数の食い違いで落ちる側） | 直した（5634e2daa0。ファイル名〈`test*.py`〉から取る。検査 `test_file_that_only_imports_tests_is_run`） |
| 提案: `--workers` と、JS の待ちの関数の引数 `ms` は使われていない（変わらない値の設定化） | 直した（5634e2daa0） |
| 提案: live_status と ime_enter の、仮の時計を進める8行が重複する。fake_dom.js に置けば消える | 見送り（fake_dom.js はマージの条件 (4) の差分の範囲の外） |
| 確かめ: 仮の時計に入らない時計（Date・setInterval・window.setTimeout）は対象の経路に無い。テスト間の漏れは `reset()` で無い。forkserver・spawn で 3,030件一致。テストはリポジトリに書かず、固定の `/tmp` も使わない。古い node（20.4〜20.10、18）では黙って実時間で通らず、全件が落ちる見込み（記憶からの推定で、実行はしていない） | 意図どおり |

- 修正前の確かめ: 新しい検査3件を足して直す前のコードで流し、3件とも落ちた（死んだワーカーは60秒の打ち切りで TimeoutExpired、ほか2件は「回した件数 2 が discover の 4 件と違う」）。直した後は7件 OK。手元の並行は 18.9秒・3,033件で discover と一致、forkserver でも OK。`os._exit(3)` のテストを置いたディレクトリでは、0秒で BrokenProcessPool・rc=1
- 直した版の check-assets: run 48704220488、success、ジョブ 52秒（03:13:59〜03:14:51 UTC）。チェックアウト 12秒、node 2秒（duration_ms 860）、依存 2秒、Python 32秒（「プロセス1: 77 ファイル・1644 件・28.2秒」「プロセス2: 76 ファイル・1389 件・30.2秒」「Ran 3033 tests(discover は 3033 件)」）

2回目（新しい文脈のサブエージェント、5634e2daa0 の差分だけ）。要修正は無し:

| 指摘 | 扱い |
|---|---|
| 提案: ファイルの選び方が discover と違う。識別子として正しくない名前（`test-x.py` など）を discover は飛ばすが、このスクリプトは拾う。また下位のパッケージ（`__init__.py` のある下位ディレクトリ）を見ない。どちらも件数の食い違いで落ちる側で、黙って漏れることは無い。今の scripts/tests には該当なし | 見送り（2回目のレビューの後にコードを直すとレビューを受けていない変更になる。安全側に倒れるので #564 のコメントに移す） |
| 提案: 子のプロセスが死んだとき、どのファイルで死んだかが出ず、それまでに落ちたファイルの出力も捨てる | 見送り（同上。#564 のコメントに移す） |
| 確かめ: 読み込めないファイル（`_FailedTest`・`ModuleSkipped`）の除き方は件数も合う。forkserver・spawn の initializer は害なし。3.13 の forkserver と 3.14.6 で 3,033件が一致 | 意図どおり |

- 往復は2回で終わり。2回目の後にコードは直していない

### 手順4（取り込みとマージの条件）

- `git merge --no-edit origin/cloudflare`（2コミット。どちらも docs）。docs/decisions/automation.md の末尾の追記どうしが衝突した（CHAT-1211-CBL-06 の節とこの指示の節）。止まる条件の「末尾の追記どうし」に当たるので、cloudflare 側の節の後にこの指示の節を並べて解いた（9ea9fb66d3）
- 取り込み後の手元: `python3 -m unittest discover -s scripts/tests` は OK、`python3 scripts/run_tests_parallel.py` は「Ran 3033 tests(discover は 3033 件)」で OK、node のテストは 111件 pass
- 取り込みの push は docs だけなので check-assets は動かない。差にある検査対象のパスを最後に変えた push は 5634e2daa0 で、run 48704220488 が success
- マージの条件:
  - (1) Python と node のテストが通る。2プロセスに分けて回した件数の合計（3,033件）が discover の件数と一致する
  - (2) `scripts/` を変えた push の check-assets が success（48702938604・48704220488）。所要の前と後は `## 経過`「作業ブランチの check-assets」と「手順4（自己レビュー）」の表と行
  - (3) Python の段は 52〜53秒 → 32秒（約20秒減）なので、案4 は入れたまま
  - (4) `git diff --name-only origin/cloudflare...HEAD` は10ファイル: check-assets.yml・docs/decisions/automation.md・WKP-48 と WKP-49 のログ・docs/notes/github-actions.md・scripts/run_tests_parallel.py・calendar・ime_enter・live_status の各 test.js・scripts/tests/test_run_tests_parallel.py。test_search_match は変えていない（案2 は入れていない）
  - (5) 自己レビューで直していない要修正は無い
  - 止まる条件: 同じファイルの同じ箇所を変える未マージのブランチは無い。取り込みの衝突は末尾の追記どうしだけ。案4 に新しいパッケージは要らない

### マージ

- 再 fetch の後、`git merge-base --is-ancestor origin/cloudflare HEAD` が真であることを確かめ、`git push origin work/1211-wkp-test:cloudflare` を実行した。範囲は `98b33f4f96..2a2b83b2b5`
- 2a2b83b2b5 の check-runs: 「Workers Builds: mj」が success（ビルドの成否だけ。配信するファイルは変えていない）
- #564 にコメントし、2回目のレビューの提案2件と、見送った重複の件を移した（https://github.com/retroeater/mj/issues/564#issuecomment-7608618930 ）
- WKP-48 のマージ後の確かめ（ログ・決定だけの作業ブランチが cloudflare を取り込んだ push）は、このセッションでは起きなかった。このブランチは自身がテストの読むパスを変えている

### 月あたりの見込み

- CHAT-1211-WKP-47 の見積もりで、12/1〜10 の check-assets の push 940回のうち、テストを回す回は780回・1,449分だった。どれも1回1分になると780分、10日で約670分減、月で約2,000分減の見込み。WKP-47 のテストを回さない回の分（月 約400分）とは別
- 余裕は小さい。後の run は52〜53秒で、60秒まで7〜8秒。Worker のテストが回る回（`workers/` を変えたブランチ）と、ランナーが遅い回は60秒を超えて2分になりうる

## 報告

- 状態: 判断待ち / 続き: CHAT-1211-WKP-50
- ブランチ: work/1211-wkp-test
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1211-WKP-49.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1211-wkp-test
- 確認用URL: なし（ページ・生成物は変えていない。テスト・ワークフロー・scripts/ だけ）
- マージ: 済（2a2b83b2b5。範囲 98b33f4f96..2a2b83b2b5）
- issue: #564
- 判断が必要なこと:
  - 回答（2026-12-11、平野さん。CHAT-1211-WKP-50 の指示文の決定）: 案2'（テストの中で、選手ごとの引く語を1回だけ作って使い回す）を採る
  - check-assets でテストを回す回の所要:
    - 前: ジョブ 90〜96秒（課金2分）。node 19〜20秒、Python 52〜53秒（run 48693962782・48694412338）
    - 後: ジョブ 52〜53秒（課金1分）。node 1〜2秒、Python 32秒（run 48702938604・48704220488）。60秒は切れた
    - 案1 と案4 は入れた。案4 は Python の段が約20秒縮み、条件 (3) を満たした。ランナーは実物で2コア（`os.cpu_count()` が 2、ubuntu-26.04）。公式の記述は docs.github.com に届かず読めていない
    - 月あたりの見込みは約2,000分減（`## 経過`「月あたりの見込み」）。60秒までの余裕は7〜8秒しかない
  - 案2 は入れていない。決定の手段（node の起動を1回にまとめる）では、減るのが約0.1秒だった（起動は1回 0.03秒）。6.4秒の大半は、語ごとに全選手の引く語を作り直す計算（`league.keys`・`pro.searchKeys`。pro の索引で計約4秒）。WKP-48 の「起動と JSON の受け渡しの分が減る」は私の誤った見立てだった。代わりの案は次の1つ。採るかを決めてほしい:
    - 案2': テストの中で、選手ごとの引く語（`league.keys(...)`・`pro.searchKeys(p)`）を1回だけ作って使い回す。比べる結果は同じ。手元の見込みは 6.4秒 → 1秒前後（内訳からの推定で、作って測ってはいない）。2プロセスに分けた後のジョブでは約3秒の短縮の見込み
  - 自己レビューの提案（3件）は直さず #564 に移した: ファイルの選び方が discover と違う（件数の食い違いで落ちる側）、子のプロセスが死んだときのファイル名、仮の時計を進める処理の重複
- 未確認の項目:
  - WKP-48 のマージ後の確かめ（ログ・決定だけの作業ブランチが cloudflare を取り込んだ push で、check-assets がテストを回さずに課金1分）は、このセッションでは起きなかった。チャット側が朝の報告で確かめる
  - node の `mock.timers.enable({ apis })` は node 20.11 以降の形。CI では動いた（run 48702938604・48704220488）が、ランナーの node の版はログに出していない
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 2a2b83b2）: https://github.com/retroeater/mj-logs/tree/main/guide/2a2b83b2

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/2a2b83b2/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/2a2b83b2/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/2a2b83b2/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/2a2b83b2/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/2a2b83b2/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/2a2b83b2/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/758a4759.md
