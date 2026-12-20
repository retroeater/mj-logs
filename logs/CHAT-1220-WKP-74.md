# CHAT-1220-WKP-74

- 着手日時: 2026-12-20
- 対象issue: #564
- ブランチ: work/1220-wkp
- 着手時HEAD: 0b9b905316

## 指示

【Claude作成】Claude Code 向け指示：check-assets の1回を60秒以下にそろえる（調べてから直す。1月の Actions を月 $30 に収めるための案3）
Chat-Ref: CHAT-1220-WKP-74
マージ: 承認済み（チャットで）。ただし下の「マージの条件」をすべて満たすときだけ
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1220-wkp を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1220-wkp の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1220-wkp を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1219-WKP-71 の案3。check-assets（マージ前の手動実行）は1日 約38回あり、ジョブの所要が60秒を超えると課金が2分になる。1回の所要を調べ、60秒以下にそろえて課金を1分にする。確かめの範囲（テストの件数・見る対象）は減らさない。
決定（2026-12-20、平野さん）

* 案3 を入れる（WKP-71 の見込み: 約11〜17分/日・約 $2〜3/月）。調べてから直す
* この指示は下の「マージの条件」をすべて満たせばマージしてよい（テストの件数が減っていないことを条件に加える）
* CHAT-1220-WKP-73 の「判断が必要なこと」への回答: 並行の調べものが費用の上限の近くで手前で止まる場合（順に調べれば止まらない回でも、合計＋1要求の見込みが上限を超えると止まる）も、このままでよい（上限は必ず守る。docs に書いた境目のとおり）

前提（チャット側。平野さんの決定ではない）

* 2026-12-19 にチャット側が REST で数えた値（数え直すこと）: 12/12〜18 の check-assets は 277回（workflow_dispatch 265・push 12）、ジョブごとに1分へ切り上げて計 455分。1回あたり平均 約1.6分
* 12/11 の短縮（CHAT-1211-WKP-47〜51: 最初の push を飛ばす・関係のある変更のときだけテスト・浅いチェックアウト・mock.timers・Python の2プロセス並行・test_search_match の使い回し）は入っている。同じ手を重ねて書かない。所要のばらつき（約15秒差）が大きいことも 12/11 に分かっている
* WKP-72 で docs/notes/branch-operations.md に「差分が検査の要らないパスだけのときは check-assets を手動実行しない」を書いた（案2）。案2 の後の回数の変化はこの指示では見ない

手順

1. #564 に着手中のコメントを書く（本文・状態・ラベルは変えない）。`git branch -r --no-merged origin/cloudflare` の各ブランチと cloudflare の差に .github/workflows/check-assets.yml・それが呼ぶスクリプト・scripts/tests/ のうち直す候補のファイルがあるかを見る。`.claude/rules/workflows.md` を読む。
2. REST で 12/12〜19 の check-assets のジョブを、所要（秒）の分布と、段ごとの所要（チェックアウト・セットアップ・Python のテスト・JS のテスト・workers のテストなど）で集計し、60秒を超えた回の割合と、超えた分を何が占めるかを出す。所要の大きい段から、確かめの範囲を減らさずに縮める案を挙げる（例: 依存のキャッシュ、遅いテストの並行、要らない段の条件）。各案の縮む秒数の見込みをログに書く。
3. 縮める案のうち、確かめの範囲を減らさず、新しい依存も足さないものを直す。直す前と後のテストの件数（Python・JS・workers）が同じことを確かめる。新しい文脈のサブエージェントに差分をレビューさせる（docs/notes/self-review.md）。作業ブランチで check-assets を3回手動実行し、所要（秒）をログに書く。マージの条件をすべて満たせばマージし、#564 に、直したこと・3回の所要・60秒以下にそろったか・減る分の見込みをコメントする。60秒以下にそろわなければ、そろわない理由と残りの案を「判断が必要なこと」に書く（直した分はマージしてよい）。

マージの条件（すべて満たすときだけマージする。1つでも満たさなければマージせずに判断待ちで止まる）

1. `python3 -m unittest discover -s scripts/tests` が通る
2. 作業ブランチで check-assets を手動実行して success（3回とも）
3. テストの件数（Python・JS・workers のそれぞれ）が、直す前と同じか多い
4. レビュー（往復は2回まで）で、直していない要修正の指摘が残らない
5. 差分が check-assets.yml・それが呼ぶスクリプト・テストの実行のしかた・それに伴う文書・docs/logs/・docs/decisions/ の範囲だけ
6. `origin/cloudflare` の取り込みで衝突しない（両方の変更が両立する衝突〈追記どうし・隣り合う行〉は両方を残して解いてよい。解いた後の該当箇所をログに引用する）

止まる条件

* #564 に他セッションの着手中コメントがある
* 縮めるには確かめの範囲を減らす（テストを外す・対象を狭める）しかない（直さずに、案と減る範囲を「判断が必要なこと」に書いて止まる）
* 新しい依存（パッケージ・外部のアクション・CDN）が要る（足さずに止まる）
* 未マージの work/ ブランチが同じファイルの同じ行・段を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる。hook が検査の無いことを理由に止めたときは、理由の文のとおりに検査を1回実行してやり直してよい）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。マージの条件1〜6の結果を1行ずつ、直す前の所要の分布、直した後の3回の所要と run の URL、#564 のコメントの URL を書く
* 決定は docs/decisions/automation.md に足す（上の「決定」の全部）
* マージは冒頭の「マージ:」の行とマージの条件のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1220-WKP-74.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 手順0・1（着手前の確認）

- 「指示」欄の末尾は指示文の最後の行（「不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。」）と一致
- 冒頭の雛形の行: 欠けなし。同じ Chat-Ref のコミット: なし
- #564 の他セッションの着手中コメント: なし。着手中: https://github.com/retroeater/mj/issues/564#issuecomment-7879756843
- `.claude/rules/workflows.md` を読んだ（check-assets.yml は workflow_dispatch があるので、作業ブランチで手動実行して確かめる）
- 未マージの `work/` ブランチと cloudflare の差: check-assets.yml・それが呼ぶスクリプト（check_asset_limits.py・run_tests_parallel.py・requirements-google.txt・.github/actions/）を変えているものは無い。scripts/tests/ のファイルを変えているブランチはある（work/1103-ryo5・1115-rsc-autowrite・1204-prp-nenpyo・1218-rsc-78・1219-rsc-79・1219-srv-icon・1219-srv-img）が、どれもこの指示で直すファイル（test_trailing_slash_redirects.py・test_run_tests_parallel.py）ではない

### 手順2（直す前の所要の集計）

REST（runs の `created` で 12/12〜19 JST、ジョブと段の started_at・completed_at）で集めた。スクリプトは scratchpad（消える）

- 回数（前提の数え直し）: 12/12〜18 は 277回（workflow_dispatch 265・push 12）、ジョブごとに1分へ切り上げて 455分（1回 平均 1.64分）。前提の値と一致。12/19 を足すと 308回・519分
- 所要の分布（12/12〜19、308回、秒）: p10 50・p25 56・中央値 63・p75 69・p90 95・最大 158。10秒ごと: 10台 1・30台 2・40台 24・50台 75・60台 132・70台 35・80台 5・90台 6・100台 4・110台 2・120以上 22
- 60秒を超えた回: 191回（62%）。日ごとの中央値は 12/12 54秒 → 12/19 77秒と上がっている（テストが増えた）
- 段ごとの所要（全回の平均／中央値／p90、秒）: チェックアウト 10.0/10/12・Python のセットアップ 0.2・共通の部品のテスト（node）4.2/5/6・Python の依存 4.3/4/6・**Python のテスト 38.1/38/46**・Worker のテスト（回った 37回だけ）47.8/53/59・ジョブの前後（Set up job ほか）約3
- 超えた分を占めるもの: 60秒を超えた回と超えない回の差は、Python のテスト（41.8 対 32.1）が約10秒、node 1.6秒・依存 1.0秒・チェックアウト 0.7秒。Worker のテストが回った 37回は全部 60秒を超える（2分）
- Python のテストの中身（12/20 の run 50573073515 の出力）: 「178 ファイル・3619 件を 2 プロセスで回す(CPU 2)」「プロセス1: 34.2秒」「プロセス2: 43.9秒」「47.4秒」。ランナーは CPU 2（private のリポジトリ）。2つのプロセスの差が約10秒
- ファイルごとの所要（手元で1プロセス、壁時計／CPU）: test_trailing_slash_redirects 14.7/14.6秒（2件。1,249 ディレクトリ × 1,355 行で、行ごとの正規表現を毎回組み立てていた）。ほかは test_git_guard 6.4・test_top_page 6.1・test_stop_tests 5.5・test_title_js 4.3 秒など（壁時計に対して CPU は 0.3〜0.6秒。node・git の子のプロセスと sleep の待ち）。全体は壁時計 75秒・このプロセスの CPU 27秒
- workers のテスト: 手元で実時間 24秒・CPU 48秒（CPU を使い切る型）。workers/ask/test/variants.test.mjs が1本で 16.6秒

縮める案（確かめの範囲は減らさない）と縮む秒数の見込み:

| # | 案 | 見込み | 扱い |
|---|---|---|---|
| A | test_trailing_slash_redirects の照合で、行ごとの正規表現を1回だけ組み立てる（字面だけの行は文字列の一致） | Python のテストの段で 約10〜15秒（CPU 約15秒が 0.3秒に。重いファイルを引いたプロセスが最後まで残る偏りも消える） | 直す |
| B | Python のテストのプロセスを 2 → 4（CPU 2 でも待ちが重なる） | 手元の CPU 2 の測りで A の後 約34秒 → 約25〜29秒（約5〜9秒） | 直す |
| C | 共通の部品のテスト（node、約5秒）を Python のテストと同時に回す | 0〜4秒（CPU 2 を取り合うので不確か） | A・B の後の実測で足りなければ考える |
| D | Python の依存のキャッシュ（setup-python の `cache: pip`） | 0〜2秒（依存は 約4秒で、キャッシュの読み込みにも時間がかかる） | 入れない（見込みが小さい） |
| E | チェックアウト（約10秒）を浅くする | 約5〜8秒 | 入れない（merge-base が取れないと chat-side-operations.md の純増の確かめを飛ばす、確かめの範囲が減る） |
| F | workers のテストの重いファイル（variants.test.mjs、16.6秒）を速くする | Worker のテストが回る回（12%）で 約10〜20秒 | この指示では直さない（workers/ を変えると、この作業ブランチの check-assets で Worker のテストが回り、3回の測りが60秒を超えて案 A・B の確かめにならない。差分の範囲〈条件5〉にも入るかが曖昧）。「判断が必要なこと」に書く |

- 条件5の「テストの実行のしかた」に、test_trailing_slash_redirects.py の照合の作り（検査する内容は同じ）を含めた。変える前と後で、全ディレクトリの道・末尾 / 付き・index.html 付き・各行の転送元と動的な行の当て方・git の追跡ファイル 3,000本、計 10,646 本の道で `resolve()` の結果が同じことを確かめた
- 直す前のテストの件数: Python 3,619（discover）・JS 374（共通の部品とページの JS）・workers 446

### 手順3（直す・CI での測り）

- 案A・B を直した（9ab9db2718）
  - scripts/tests/test_trailing_slash_redirects.py: `source_pattern()`（`functools.lru_cache`）で行ごとの正規表現を1回だけ組み立て、`:名前`・`*` の無い行は文字列の一致で当てる。`resolve(rules, path)` の形は同じ（test_quiz_pages.py も使う）。手元で 14.7秒 → 0.36秒
  - scripts/run_tests_parallel.py: `WORKERS` 2 → 4。check-assets.yml のコメント・docs/notes/github-actions.md の2か所・test_run_tests_parallel.py の docstring の「2つのプロセス」を直した
  - 手元の CPU 2（`taskset -c 0,1`、git worktree の直す前の版と比べた）: 直す前 52.7・47.5秒 → A の後 35.2・33.1秒 → A・B の後 28.4・29.6・28.6秒
- 測りの run（作業ブランチ、9ab9db2718）: https://github.com/retroeater/mj/actions/runs/50578373757 success、ジョブ 52秒（チェックアウト 12・node 5・依存 3・Python 29秒。「4 プロセスで回す(CPU 2)」「プロセス1〜4: 25.7・25.2・26.5・25.3秒」「28.4秒」）
- 案C（node のテストを Python のテストと同時に回す、52fb5d707a）を試した: https://github.com/retroeater/mj/actions/runs/50578859098 success だが、ジョブ 59秒（依存 5・まとめた段 37秒。Python 36.6秒）で、入れる前より遅い（手元の CPU 2 では約4秒縮んだが、ランナーでは CPU を取り合う）。取り消した（a32cac4665。check-assets.yml・test_check_assets_scope.py・docs の記述は cloudflare と同じに戻した）

### レビュー（docs/notes/self-review.md、新しい文脈のサブエージェント）

1回目（差分 `origin/cloudflare...52fb5d707a`。途中で案C を取り消したので、案A・B に絞ってもらった）:

| 指摘 | 扱い |
|---|---|
| 必須: なし（resolve() は実際の _redirects の 3,795 本の道で新旧が同じ。理屈の上でも同じ。4プロセスで共有のファイル・ポート・本体の git の書き込みは無い） | — |
| 提案: 転送元にバックスラッシュの直後の `:` がある行だけ、新旧の当て方が違う（_redirects にバックスラッシュは無い） | docstring に1行添えた（c941c555c7） |
| 提案: test_inspect_gsc_urls.py の sleep の差で順を決めるテスト（505〜560行付近）・Barrier の timeout は、4プロセスで CPU の取り合いが増えると余裕を越える見込みがわずかに上がる | 直さない（数 ms の遅れでは越えない）。CI で落ちたらまずここを見る、と記録する |
| 提案: WORKERS のコメントの値が手元の測り | CI の値（段 47.4秒 → 28.4秒、run 50573073515 → 50578373757）を併記した |

往復は1回（1回目の後の変更はコメントだけ）

### 作業ブランチでの3回（c941c555c7）

| run | 結果 | ジョブ | チェックアウト | node | 依存 | Python のテスト（段／run_tests_parallel の出力） |
|---|---|---|---|---|---|---|
| https://github.com/retroeater/mj/actions/runs/50580316297 | success | 48秒 | 10 | 4 | 2 | 28秒／27.9秒（プロセス 23.3・23.1・24.3・25.7秒） |
| https://github.com/retroeater/mj/actions/runs/50580322553 | success | 52秒 | 11 | 5 | 4 | 28秒／28.2秒 |
| https://github.com/retroeater/mj/actions/runs/50580328669 | success | 75秒 | 10 | 5 | 5 | 50秒／49.7秒（プロセス 41.4・44.8・42.4・46.7秒） |

- 3回目は4つのプロセスがそろって約1.8倍遅い（特定のテストではない。ランナーのイメージは3回とも ubuntu-26.04 20261214.36.1）。ランナーの速さの違いと見る（12/11 に分かっていた所要のばらつき）
- テストの件数: Python 3,619（discover と一致）・JS 374（3回とも `ℹ tests 374`）。workers は変えていないので回らない（手元で 446、直す前と同じ）
- 減る分の見込み: 12/12〜18 の 277回に、Python のテストの段の縮み（同じ速さのランナーで 47.4 → 28.2秒、約0.6倍）を当てはめると、60秒以下が 112回 → 248回（90%）、課金が 455分 → 307分（週 148分・1日 約21分・1月 約 $3.9）。遅いランナーに当たった回と Worker のテストが回る回（12%）は2分のまま。見込みで、実測ではない

### マージ

- cloudflare へ `0b9b905316..33c60b3725`（push 直前に再 fetch して `git merge-base --is-ancestor origin/cloudflare HEAD` を確かめた。cloudflare は進んでおらず取り込みは要らなかった）
- #564 に結果: https://github.com/retroeater/mj/issues/564#issuecomment-7880436598


## 報告

- 状態: 判断待ち（直した分はマージ済み。60秒以下にはそろっていない） / 続き: CHAT-1220-WKP-75
- ブランチ: work/1220-wkp
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1220-WKP-74.md
- 比較URL: https://github.com/retroeater/mj/compare/0b9b905316...33c60b3725
- 確認用URL: なし（ページの見た目・生成物を変えない作業）
- マージ: 済み（cloudflare、0b9b905316..33c60b3725）
  - 条件1: `python3 -m unittest discover -s scripts/tests` 3,619件 OK（skipped 1）
  - 条件2: 作業ブランチの check-assets 3回とも success（50580316297・50580322553・50580328669）
  - 条件3: テストの件数は Python 3,619 → 3,619・JS 374 → 374・workers 446 → 446（workers は変えていない。手元で数えた）
  - 条件4: レビュー1回で必須なし。提案2件はコメントを直し、1件は記録だけにした
  - 条件5: 差分は check-assets.yml（コメント1行）・scripts/run_tests_parallel.py・scripts/tests/test_run_tests_parallel.py（docstring）・scripts/tests/test_trailing_slash_redirects.py・docs/notes/github-actions.md・docs/logs・docs/decisions だけ（test_trailing_slash_redirects.py は check-assets が回すテストの照合の作りで、検査の内容は同じ。「それが呼ぶスクリプト・テストの実行のしかた」と読んだ）
  - 条件6: origin/cloudflare は作業ブランチの祖先のまま（取り込みが要らず、衝突なし）
- 直す前の所要の分布: 12/12〜18 277回（手動 265・push 12、455分）。12/12〜19 308回で中央値 63秒・p90 95秒・60秒超 62%。超えた分の大半は Python のテスト（中央値 38秒、CPU 2 で2つのプロセスが約10秒ずれる）。Worker のテストが回る回（12%）は全部2分
- 直した後の3回: https://github.com/retroeater/mj/actions/runs/50580316297 48秒・https://github.com/retroeater/mj/actions/runs/50580322553 52秒・https://github.com/retroeater/mj/actions/runs/50580328669 75秒（3回目は4プロセスがそろって約1.8倍遅いランナー）
- issue: #564（着手中 https://github.com/retroeater/mj/issues/564#issuecomment-7879756843 ・結果 https://github.com/retroeater/mj/issues/564#issuecomment-7880436598 ）
- 判断が必要なこと:
  - 60秒以下にそろっていない: 3回中2回は60秒以下で、遅いランナーに当たった回（75秒）は超えた。見込みは60秒以下が 40% → 90%、課金 1日 約21分・1月 約 $3.9 減（12/12〜18 の回に縮みを当てはめた見込み）。残りの案: (a) workers/ask/test/variants.test.mjs（16.6秒）などの Worker のテストを速くする（Worker のテストが回る回だけ効く。workers/ を変えるのでこの指示の範囲外にした）、(b) node・git を起動する Python のテスト（test_git_guard・test_top_page・test_stop_tests・test_title_js、各 4〜7秒）の起動を減らす（遅いランナーの分に効く。テストごとに作りを変える）。どちらを入れるか、このままにするか
  - 案C（node のテストを Python のテストと同時に回す）は、ランナーで遅くなった（52秒 → 59秒）ので入れていない
- 未確認の項目: 減る分は見込みで、マージ後の check-assets の回数・所要での確かめはしていない。CPU 2 で4プロセスにしたことで、時間にきわどいテスト（test_inspect_gsc_urls.py の sleep の差で順を決めるもの）が落ちる見込みがわずかに上がる（レビューの提案。落ちたらまずここを見る）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj bbddff26）: https://github.com/retroeater/mj-logs/tree/main/guide/bbddff26

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbddff26/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbddff26/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbddff26/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbddff26/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbddff26/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbddff26/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/fda591de.md
