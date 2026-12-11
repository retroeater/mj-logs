# CHAT-1211-WKP-52

- 着手日時: 2026-12-11
- 対象issue: #564（#298 は経緯の参照）
- ブランチ: work/1211-wkp-survey
- 着手時HEAD: a9c25bb799

## 指示

【Claude作成】Claude Code 向け指示：check-assets を「マージ前の1回」に替えられるかと、毎朝・毎週・毎月の運行の本ごとの内訳・削減の余地を調べる（調査だけ、#564・#298） Chat-Ref: CHAT-1211-WKP-52 マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1211-wkp-survey の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1211-wkp-survey を使う（今日の WKP のほかの作業ブランチはマージ済みのため、名前を分ける）。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
Actions の使用量の残りの大きい余地を、2026-12-19 の実測（12/12〜18）と合わせて平野さんが選べるように、材料をそろえる。コード・ワークフロー・docs/notes は変えない（読むだけ。Actions の手動実行もしない）。
決定（2026-12-11、平野さん）

* 案H（check-assets に concurrency を入れて古い実行を取り消す）は取り下げる（1回が課金1分になったので、取り消しても分がほぼ減らないため）
* 作業ブランチでの全ページの再生成（all）はマージ前の1回に限り、途中は対象ページを指定した dry_run で確かめる（案E）。守らせ方は、まず雛形の1行と朝の報告での見える化だけを入れ、12/19 の実測で all の回数が減っていなければ、force が無い2回目の all をワークフローが止める仕組みを足す（実装は別の指示）
* check-assets を「作業ブランチへの push のたび」から「マージ前の1回」に替えられるかを、今調べる（替えるかは結果を見て決める）
* 毎朝・毎週・毎月の運行の深掘りを同じ調査に入れる。表は全部の本で作り、案は「周期を変えられる本」「4〜5分かかる本に変更の検知を入れた場合」「待ち時間が主体の本の並行化」に絞る。Cloudflare の Worker へ移す案は、表に「移せるか」の列を作るだけにして案は作らない
* 平野さんが手で更新するシートを読む再生成は、毎朝の運行から外して更新したときに依頼する形か、変更を検知したときだけ動かす形を検討する（平野さんの希望。どちらにするかは未決定）
* 毎朝の運行だけを別の public のリポジトリに分ける案は見合わせる。URL 検査を Worker へ移す案は保留（優先度低）

前提（チャット側。平野さんの決定ではない）

* 単価は1分 約 $0.006（CHAT-1211-WKP-46）。目標の案は「12月の作業のペースでも月の請求が $30 に収まる」（チャット側の案。平野さんの決定ではない）
* A. check-assets を「マージ前の1回」に替える案（チャット側の案）: push のたびの起動をやめ、マージの前に手動実行（または先頭のコミットへの1回）で検査し、cloudflare への push を見ている hook（mj-git-guard）で「先頭のコミットの check-assets が success でなければ止める」形にする。見込みは月 約2,600分 → 約800分（12/1〜10 の172ブランチ × 1〜2回から。要確認）。調べてほしいこと:
   1. 2026-12-01 以降の作業ブランチの check-assets の失敗（conclusion が failure）の件数と、そのうち Code の手元のテスト（`python3 -m unittest discover -s scripts/tests`、node のテスト、4文書の上限の検査など）では見つからないはずのもの（CI でだけ分かる検査）の件数と中身。失敗の段の名前で分ける
   2. check-assets の各段のうち、クラウドセッションの手元では回せない・回していない検査があるか（あれば一覧）
   3. マージの手順（docs/notes/branch-operations.md「マージするとき」）と各指示のログが、check-assets の結果をどこで見ているか（見ていないなら、その旨）
   4. mj-git-guard（.claude/hooks/）が cloudflare への push の前に REST で先頭のコミットの check-runs を読む形にできるか（クラウドセッションの `gh` の権限、hook の今の作り、失敗時の振る舞い）。hook を通らない経路（GitHub MCP の push など）が残るか
   5. 替えた場合の見込みの分数（12/1〜10 の実績から）と、失うもの
* B. 運行の本ごとの表（run-daily・run-weekly・run-monthly が呼ぶ本と、単独で予約実行される本）: 本（ジョブ）の名前、12/1〜10 の1回あたりの課金の分と実際の所要（CHAT-1211-WKP-46 の集計を使えるなら使う。足りない分だけ REST で取る）、月あたりの分、今の周期、何をする本か、データの出どころ（平野さんが手で更新するシート／外から自動で取る／リポジトリの中だけ）、コミットするか、書き込む先（シート・issue・カレンダー・リポジトリ）、Worker へ移せるか（コミットが要らず API を呼ぶだけか。○・△・×と一言）
* C. 案（B の表から、次の3種だけ）:
   1. 周期を変えられる本（毎日→毎週・毎月・手動）。変えたときに遅れるもの・失うものを書く
   2. 1回が4〜5分かかる本に、変更の検知（例: Drive の API でスプレッドシートの更新時刻を見る、取った中身のハッシュを前回と比べる）を同じジョブの最初の段に入れた場合の減り。1分のジョブは検知を入れても1分のままなので対象にしない。平野さんが手で更新するシートを読む本については、「毎朝の運行から外して依頼のときだけ動かす」形と「変更を検知したときだけ動かす」形を比べる（検知の漏れで古いページが残る場合の気付き方も書く）
   3. 待ち時間が主体の本の並行化: scripts/inspect_gsc_urls.py（URL 検査、月 約200分。1件ずつ順に呼んでいる）と scripts/research_candidates.py（SNS ブックの調べもの、区分1で 約540分の見込み）を、標準ライブラリの並行実行で同時に数件ずつ呼ぶ形にした場合の見込み。相手の API の上限（Search Console の URL Inspection の1分・1日の上限、Anthropic の API のレート制限・ワークスペースの上限）を公式の記述で確かめ、出典を書く。届かない出典は「未確認の項目」に書く
* 報告は、平野さんに選んでもらう形（案ごとに月の減る分数と金額・失うもの・推奨）で `## 報告` の「判断が必要なこと」に1案1行で並べ、月 50分（約 $0.3）に満たない案は「小さい案」として1行にまとめる。詳細と表は `## 経過` に書く
* REST の呼び出しが多くなる。API の残りが 1,000回を切りそうなら、A を先に仕上げる

手順

1. A を調べる
2. B の表を作り、C の案を出す
3. ログを仕上げて cloudflare へ入れる（ログと決定だけ）。上の決定を docs/decisions/automation.md に足す。#564 に要約をコメントする（本文・状態・ラベルは変えない）

止まる条件

* コード・ワークフロー・docs/notes を変える必要が出た（変えずに `## 報告` に書いて止まる）
* 差分が docs/logs/CHAT-1211-WKP-52.md と docs/decisions/automation.md の外に出る
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1211-WKP-52.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 手順0: このログの「指示」欄の末尾は、指示文の最後の行と一致した
- 同じ Chat-Ref のコミット: なし。`WKP` は既存の識別子（WKP-51 の続き）
- #564 は open。着手中のコメントを書いた（https://github.com/retroeater/mj/issues/564#issuecomment-7612559052）
- 冒頭の雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし
- work/1211-wkp-survey はローカル・リモートとも無く、`git checkout -b work/1211-wkp-survey origin/cloudflare`（a9c25bb799）
- 調査だけ。コード・ワークフロー・docs/notes は変えていない。Actions の手動実行もしていない
- 取得: WKP-46 の使い捨てのデータ（scratchpad の `wkp/rows.json`。11/11〜12/10 の全ジョブ）を使い、足りない分（check-assets の 12/1〜11 の実行と失敗の段、12/11 の所要、今朝の run-daily の段）だけ REST で取った。API の残りは 13,255 → 12,283 回で、1,000回を切らなかった。使い捨てのスクリプトは scratchpad の `w52/`（コミットしない）

### A. check-assets を「マージ前の1回」に替えられるか

#### A-1. 12/1 以降の失敗（JST 2026-12-01〜12-11 の 1,022回。日ごとに取った。1回の問い合わせは1,000件で切れるため）

- 失敗は39回（push 38・手動 1）。段ごとの内訳は Python のテスト 37回・共通の部品のテスト（node）1回・Worker のテスト 1回。公開対象の最上位・ガイド文書のサイズ・配信の上限との比の段の失敗は0回
- 39回のコミットを手元の worktree に出し、落ちたテストだけを流した（Python は `python3 -m unittest <落ちたテスト>`、node は共通の部品のテスト全部）:

| 段 | 回数 | 手元で同じテストが落ちたか | CI でだけ分かったもの |
|---|---|---|---|
| Python のテスト | 37 | 37回すべて落ちた（終了コード1） | 0 |
| 共通の部品のテスト（node） | 1（12/11 01:51、work/1211-wkp-ci） | 落ちなかった（111件 pass） | 1: calendar.test.js の時間待ち（5ms の tick）の間欠的な失敗。WKP-49 で mock timers に替えた |
| Worker のテスト | 1（12/5、work/1205-wkp） | 対象外 | 0: 知らせの経路を確かめるため、わざと落とした回（コミットの題「temporarily fail a Worker test」） |

- CI でだけ分かる検査で見つかった欠陥は0件（間欠的な失敗の1件を除く）。ただし、手元のテストを流さずに push・マージした例がある:
  - CHAT-1207-AIC-84: マージ（074bfdbfb3）の後に、作業ブランチの check-assets の失敗（handover.md の表）に気づいた。ログには「ドキュメントだけの変更と見てテストを流さなかった」とある。このあと cloudflare を取り込んだ work/1207-flt-css も同じテストで落ちた
  - work/1101-prp-pub: 12/1〜12/3 に同じテスト（`test_og_image`）で14回続けて落ちた。CHAT-1202-PRP-45 のログでは、取り込み直後から落ちていて、ページの作り直しで直ったとある（cloudflare 側の状態で落ちた型。Code の読み）
- 落ちたテストの多くはページ全体を読む型（`test_theme_color`・`test_live_pages`・`test_top_page`・`test_page_body` など）。cloudflare を取り込んだ後に落ちる型も含め、どれも手元で同じコミットを流せば落ちる

#### A-2. check-assets の段のうち、手元で回せない・回していない検査

| 段 | 手元で | 補足 |
|---|---|---|
| 公開対象の最上位を確認 | 回していない | 許可リストはワークフローの中のシェル（`allowed()`）にだけある。スクリプトもテストも無い。12/1〜11 の失敗は0回 |
| ガイド文書のサイズを確認 | 回していない（`wc -c` で測る指示はある） | 上限・警告域の値はワークフローの中だけ。失敗0回。警告（警告域）の回数は数えていない |
| chat-side-operations.md の純増を確認 | 回していない | 警告だけ（ジョブは成功のまま）。比較元は push の before（手動実行では merge-base） |
| 配信の上限との比を確認 | 回せる（`scripts/check_asset_limits.py`）が、手順に無い | 失敗0回 |
| 共通の部品のテスト（node） | 回せる。手順の必須ではない | 手元は node v22.23.5 |
| Python のテスト | 回せる。手順にある（check-assets が走らない差のとき） | CI は Python 3.14（`.github/.python-version`）、手元は 3.13.18。git の履歴を読むテストが11ファイル（CI は `filter: blob:none` の部分クローン） |
| Worker のテスト | 回せる（`node --test workers/*/test/*.test.mjs`、依存なし）。手順に無い | |

#### A-3. マージの手順とログが check-assets の結果を見ているか

- docs/notes/branch-operations.md「マージするとき」は「cloudflare へ push する前に、検査の結果を見る」としている。失敗ならマージしない、実行中なら待つ、走っていない（差が docs/logs・docs/decisions だけ）なら手元で `python3 -m unittest discover -s scripts/tests` を流す。「cloudflare への push を検査の結果で止める仕組みは無い（#170）」とも書いてある
- 12月のログ（CHAT-12*、495本）のうち、`## 報告` が「マージ: 済」の295本では、`## 経過` で check-assets（「公開対象の検査」・run の番号）に触れるものが212本、触れないものが83本。触れない83本にはドキュメントだけのマージが多い（中身は1本ずつ見ていない）
- 朝の報告（`scripts/morning_report.py`）は check-assets を読んでいない

#### A-4. mj-git-guard で「先頭のコミットの check-assets が success でなければ止める」形にできるか

- hook の今の作り: `.claude/settings.json` の PreToolUse（Bash）が `.claude/hooks/mj-git-guard.py` を呼ぶ。コマンドの文字列を解析して deny だけを返す（ask は出さない）。cloudflare への push はすでに見分けている（force push を止める `cloudflare_push_problem`）。落ちたときは止める（`"onFailure": "block"`、2026-11-30 の決定）
- 足す判定の形（案）: cloudflare への push のとき、送る SHA から「check-assets が success の実行のあるコミット X で、X から送る SHA までの差が docs/logs・docs/decisions だけのもの」を探す。見つからず、cloudflare との差が docs だけでもなければ deny する。読むのは `actions/workflows/check-assets.yml/runs?head_sha=` か `commits/<sha>/check-runs`。どちらもこのセッションの `gh api` で読めている（WKP-49〜51 で使った）
- 権限: このセッションの環境には `GH_TOKEN` がある（値は見ていない）。hook のプロセスに同じ環境が渡るかは、hook を書き換えないと確かめられない（未確認）。REST の1回は約1秒で、hook の時間切れ（既定 600 秒）には届かない
- 失敗時の振る舞い: REST が答えないときに止めるか通すかを決める必要がある。今の方針（落ちたら止める）に合わせるなら止める側。GitHub の API が止まるとマージも止まる
- hook を通らない経路は残る:
  - docs/notes/skills.md の限界のとおり、`sh -c`・`eval`・スクリプトの中の git・git のエイリアス
  - git を使わない push（GitHub MCP の `push_files`・`create_or_update_file`、REST の refs の更新）。このセッションには GitHub MCP の道具は無いが、ほかの環境にはありうる
  - hook を読まない環境（`disableAllHooks`、settings を読まない実行環境）
  - Actions の bot の cloudflare への push（再生成のコミット。マージではないので対象外でよい）
- 「マージ前の1回」の起動は、作業ブランチでの手動実行（`workflow_dispatch`）で足りる。12/1〜11 に作業ブランチでの手動実行が14回あり、セッションから起動できている。`check_assets_scope.py` は push 以外では常にテストを回す

#### A-5. 替えた場合の見込みと、失うもの

- 今の1回の課金（WKP-49 を含むコミットの 12/11 の実行）: テストを回す回は17回で中央値60秒（43〜69秒）、課金は計24分（7回が2分、平均 約1.4分）。テストを回さない回は6回で15〜19秒、各1分
- 今のまま（12/1〜10 のペース）: push 940回のうちテストを回すのは780回（WKP-47 の判定を当てた値）、回さないのは160回。780×1.4分＋160×1分 ≒ 10日 1,250分、月 約3,800分
- マージ前の1回: マージ1回につき1回。12/1〜11 のログでマージしたもののうち check-assets に触れるのは212本（10日に直すと約190回）。失敗の後のやり直しを1割足して 約210回×1.4分 ≒ 10日 約300分、月 約900分。減りは月 約2,900分（約 $17）。ペースが 11月後半（1日 約22回の push）に戻ると、どちらも4分の1ほど
- 失うもの:
  - 途中の push での早めの検知。12/1〜11 の失敗39回のうち、手元のテストで見つからなかった欠陥は0件。ただし、手元のテストを省いた例（AIC-84）・失敗のまま push を続けた例（1101-prp-pub）がある。hook で止める形にすれば、AIC-84 の型（失敗を見ないままのマージ）は今より止まる
  - マージのたびの待ち: 手動実行を起こして終わるまで（今は約1分、テストを回す回）。指示ごとに1〜2分延びる
  - 警告（ガイド文書の警告域・chat-side-operations.md の純増）がマージの時にしか出ない
  - workers/ を変えたブランチの Worker のテストもマージの時だけになる
  - 手順の書き換え: check-assets.yml の `push` の契機、mj-git-guard の判定とテスト（`scripts/tests/test_git_guard.py`）、branch-operations.md「マージするとき」、雛形・チャット側の文書。docs/notes を変えるのでこの指示ではやらない

### B. 運行の本ごとの表

- 数字は 12/1〜10 の定期実行（cloudflare の `[scheduled]`）から。1回の課金は分の切り上げの平均、実所要はジョブの中央値。月は10日の計×3（毎日でない本は実際の回数）。今朝（12/11）の run-daily は41ジョブ・58分
- 単価は1分 $0.006（WKP-46）
- 「Worker へ移せるか」: ○＝コミットが要らず、API を呼んで書くだけ。△＝コミットは要らないが、Python の大きいスクリプト・Google の鍵・Claude の API・朝の報告の読み先などの作り直しが要る。×＝リポジトリへのコミットかリポジトリの中身が要る

#### run-daily（毎朝 04:00 JST、Worker `mj-scheduler` から）

| 本（ジョブ） | 1回の課金（分） | 実所要（秒） | 月（分） | 何をする | データの出どころ | コミット | 書き込む先 | Worker |
|---|---|---|---|---|---|---|---|---|
| live: update | 4.7 | 244 | 141 | 連盟ch（YouTube）の新着・配信予定を取り、/live の3層を書く。段「テスト」36秒を含む | 外から自動（YouTube）・3層のシート | する（層1） | シート・リポジトリ | × |
| live: regenerate | 3.0 | 133 | 81 | live・title・pro・r・top・ask の予定を毎朝作り直す（変更の有無を見ない） | 3層・「タイトル」「プロ」「R_良栄」ほか（手で更新するシートを含む） | する | リポジトリ | × |
| live: yotei / sync・notice・unused_prev | 1.0 | 6〜48 | 63 | 連盟の予定表の取り込み・公開カレンダーへの同期・知らせ | 外から自動（予定表） | しない | シート・カレンダー・issue | △ |
| wayhome: check・prev | 1.0 | 20〜30 | 36 | 帰り道の新しい回を知らせる | 層1（リポジトリ）・帰り道シート | しない | issue | △ |
| sns: update | 1.5 | 60 | 45 | SNS ブックの【1】〜【3】を書く | 外から自動（X・note・YouTube の URL）＋手で更新する【3】 | しない | シート | △ |
| sns: regenerate | 3.6 | 189 | 87 | ページが使う ID・画像 URL が変わった日だけ `all`（10日のうち8日動いた） | 全シート | する | リポジトリ | × |
| sns: note | 1〜2 | 25〜68 | 約30 | 連盟公式 note の新着記事を「記事」シートに足す | 外から自動（note） | しない | シート・issue | △ |
| images: check | 4.0 | 200 | 120 | pro/ の在籍者の X の画像のリンク切れ（並行8本・同じホスト0.2秒間隔） | 「プロ」・SNS ブックの値＋外の画像 | しない（gone_list がする） | issue | △ |
| images: saikyo | 1.6 | 66 | 48 | 最強戦の選手写真のリンク切れ | 「最強戦」＋外の画像 | しない | issue | △ |
| images: sns_book | 5.5 | 300 | 165 | SNS ブックの画像のリンク切れ（並行） | SNS ブック＋外の画像 | しない | issue | △ |
| images: *_issue・gone_list | 1.0 | 11〜36 | 30 | 上の3本の知らせを書く・404 の一覧を書く | 上の出力 | gone_list はする | issue・リポジトリ | ○（issue）・×（gone_list） |
| saikyo: abema | 1.0 | 26 | 30 | ABEMA ブックの【2】最強戦を作り直す | 「最強戦」（手で更新、週1・月〜火が多い） | しない | シート | △ |
| saikyo: regenerate | 1.9 | 92 | 57 | saikyo・pro・ask の予定を毎朝作り直す（変更の有無を見ない。差分が無ければコミットしない） | 「最強戦」（手で更新）ほか | する（差分があれば） | リポジトリ | × |
| dojo: sync・notice | 1.4＋1.0 | 56 | 51 | 道場部ゲストの告知画像を読み、カレンダーを直して知らせる | 外から自動（告知画像、Claude の API） | しない | カレンダー・issue | △ |
| branches: delete | 1.2 | 52 | 36 | マージ済みの work/* を消す | リポジトリ（GitHub の API） | しない（ブランチの削除） | リポジトリ | ○ |
| meibo: meibo・ampai・*_issue | 1.6・1.0・1.0 | 33〜62 | 96 | 名簿と「プロ」の不一致、Ampai の URL の漏れを知らせる | 名簿（外）・「プロ」（手で更新） | しない | issue | △ |
| birthday: sync | 1.6 | 63 | 48 | 名簿の誕生日をカレンダーへ | 名簿（外）・シート | しない | カレンダー | △ |
| books: sync | 2〜2.5 | 75〜127 | 約70（12/9 から毎日） | 「書籍」の発売日をカレンダーへ | 「書籍」（手で更新） | しない | カレンダー | △ |
| unregistered: check・check_issue | 1.0 | 32 | 39 | 最強戦の出場者の登録漏れを知らせる | 「最強戦」「プロ」「連盟プロ以外」（手で更新） | しない | issue | △ |
| xfetch: fetch | 1.0 | 24 | 30 | 2人の X の写真付き投稿を【1】に足す | 外から自動（X） | しない | シート | △ |
| xconvert: convert・xconvert-issue | 1.3＋1.0 | 37・18 | 69 | 【1】→【2】（Claude・Places）と知らせ | 【1】 | しない | シート・issue | △ |
| logpage: regenerate | 1.5 | 60 | 45 | log/ を作り直す（公開済み、#640） | 3層の log のシート | する | リポジトリ | × |
| sokuho: research | 1.0 | 24 | 30 | キンマweb の最強戦の速報から候補（種別 D） | 外から自動（キンマweb） | しない | シート（R_候補） | △ |
| xcyber: fetch | 1.0 | 11 | 30 | サイバー統括室・Claude 公式の X、changelog をログに出す（朝の報告が読む） | 外から自動（X・changelog） | しない | ジョブのログ | △（朝の報告の読み先の作り直し） |
| builds: patrol | 1.7 | 59 | 30 | bot のコミットの本番のビルドの失敗を見回る | GitHub・Cloudflare の API | しない | ジョブの失敗（メール） | ○ |
| workers | 1.0 | 33 | 30 | Worker のテスト（失敗は #713） | リポジトリ | しない | issue（workers_notice） | × |
| logs | 1.0 | 5 | 30 | mj-logs の同期を起動する | — | しない | — | ○ |

run-daily の計: 12/1〜10 は1日 約49分（月 約1,480分）、今朝は58分（月 約1,740分の見込み）

#### run-weekly（月曜 03:00 JST）・run-monthly（1日 02:00 JST）

| 本（ジョブ） | 1回の課金（分） | 実所要（秒） | 月（分） | 何をする | データの出どころ | コミット | 書き込む先 | Worker |
|---|---|---|---|---|---|---|---|---|
| weekly logs: cleanup | 1.0 | 33〜55 | 4 | 7日を過ぎた作業ログの片付けと #357 への通知 | リポジトリ | する | リポジトリ・issue | × |
| weekly youtube: fetch | 1.0 | 18〜24 | 4 | YouTube のチャンネル・帰り道の動画の情報 | 外から自動 | する | リポジトリ | × |
| weekly youtube: regenerate（all） | 4〜6 | 190〜322 | 22 | 全ページの作り直し（楽天の書影の取得を含む） | 全シート | する | リポジトリ | × |
| weekly webanalytics | 1.0 | 23 | 4 | Web Analytics の計測の停止を見る | Cloudflare の API | しない | issue（#304） | ○ |
| monthly gsc: fetch | 1.0 | 40 | 1 | Search Console の検索パフォーマンス | 外から自動 | する（docs/gsc） | リポジトリ・issue | × |
| monthly inspect | 約200 | 11,837 | 約200（2027-01 から） | URL 検査 1,900件（1件ずつ順に、1件 6.23秒。12/1 は手動で3回に分けた） | Search Console の API | する（CSV） | リポジトリ | ×（保留の決定） |
| monthly redirects: fetch | 1.0 | 45 | 1 | 転送元ごとの件数 | Cloudflare の API | する（CSV） | リポジトリ・issue | × |
| monthly closed: convert・closed-issue | 7＋1 | 369・19 | 8 | log/ の店の閉業を Places で見る | log の【2】 | しない | シート・issue | △ |

### C. 案（3種だけ）

#### C-1. 周期を変えられる本（毎日 → 週1）

週1は 30÷7 ≒ 4.3回/月。run-weekly へ移すのではなく、run-daily の中で曜日の条件を付ける形を想定した（11/5〜11/10 に画像の検知を run-weekly へ移したとき、SNS ブックの更新の前の値を見て #352 を誤って開いたため）。

| 本 | 今の月 | 週1の月 | 減 | 遅れる・失うもの |
|---|---|---|---|---|
| images: sns_book（＋issue） | 約175分 | 約25分 | 約150分 | SNS ブックの画像のリンク切れの知らせが最大7日遅れる |
| images の3本すべて（check・saikyo・sns_book・issue・gone_list） | 363分 | 52分 | 約310分 | 上に加え、pro/ の写真のリンク切れの一覧（`data/broken_images.json`。pro/ の生成が画像を外す）が週1になる。リンク切れの写真が最大7日 pro/ に出る |
| X の投稿 → log/（xfetch・xconvert・xconvert-issue・logpage） | 約145分 | 約20分 | 約125分 | log/ への新しい投稿の反映が最大7日遅れる（log/ は公開済み） |
| meibo（meibo・ampai・issue） | 96分 | 14分 | 約80分 | 名簿の不一致・Ampai の URL の漏れの知らせが最大7日遅れる |
| books | 約70分 | 約10分 | 約60分 | 「書籍」の発売日のカレンダーへの反映が最大7日遅れる（下の C-2 の「依頼のときだけ」も同じ量） |
| dojo | 51分 | 7分 | 約44分 | 書き込み済みの月の画像の差し替えの直しが遅れる |
| birthday | 48分 | 7分 | 約41分 | 名簿の誕生日の追加の反映が遅れる |
| unregistered | 39分 | 6分 | 約33分 | 最強戦の登録漏れの知らせが遅れる |
| branches | 36分 | 5分 | 約31分 | マージ済みの work/* が最大7日残る |
| wayhome | 36分 | 6分 | 約30分 | 帰り道の新しい回の知らせが遅れる（2026-11-30 の「1日1分以内なら日次にする」で毎日にした本） |
| sokuho | 30分 | — | 約26分（最強戦の時期の外で止めた場合） | 時期の中は毎日が要る |

- 毎日のままがよい本: live（予定・配信中）・sns: update・xcyber（朝の報告）・builds・workers・logs
- 2026-11-02 に、週次の5本（check-meibo・sync-birthday-calendar・check-saikyo-unregistered・fetch-x-posts → convert-x-posts）を run-daily へ移した（WKP-09・10、週次の中身を減らす案B）。週1に戻すと、その決定を覆す

#### C-2. 4〜5分の本に変更の検知を入れた場合

- 4〜5分の本は images: sns_book（5.5分）・live: update（4.7分）・images: check（4.0分）・sns: regenerate（3.6分）・weekly youtube: regenerate（4〜6分）・monthly closed: convert（7分）
  - images の2本: 外の画像が見られるかを調べる本で、入力（シート）が変わらなくても結果が変わる。入力の検知では飛ばせない（周期の C-1 で扱う）。どちらもすでに並行で、時間は同じホストへの間隔（0.2秒）で決まっている
  - live: update: 連盟ch（YouTube）の新着が毎日あるので、検知で飛ばせる日がほぼ無い
  - sns: regenerate: すでに検知がある（ページが使う ID・画像 URL が変わった人がいれば `all`）。それでも10日のうち8日動いた（画像 URL が日々誰かしら変わる）
  - weekly youtube: regenerate（月 約22分）・monthly closed（月 約8分）: もとが小さい
  - どの本も、検知で月50分以上は減らない
- 平野さんが手で更新するシートを読む再生成（最強戦の再生成。決定の検討の対象）:

| 形 | 減（月） | 失うもの・漏れたときの気付き方 |
|---|---|---|
| 毎朝の運行から外し、依頼のときだけ動かす | 約70分（saikyo 87分 − 依頼 月4回 約12分） | シートを直しても、依頼しないと saikyo/・pro/ の最強戦の予定・AI 検索の予定が古いまま。依頼し忘れの気付き方は、週1の `all`（月曜の youtube: regenerate）が最大7日で拾う。ABEMA ブックの【2】最強戦（abema の段）も依頼のときだけになる |
| 変更を検知したときだけ動かす（同じジョブの最初の段で、ブックの更新時刻〈Drive の API〉か読んだ値のハッシュを前回と比べる） | 約20分（regenerate 1.9分 → 変わらない日 1分。週1回ほどの更新とみて月 約22日） | 検知の段の分は残る（ジョブの立ち上がり 約20秒で1分）。Drive の API はブック単位で、ほかのシートの変更でも動く。Drive の API の有効化と鍵の権限は確かめていない。漏れたら古いページが残るが、週1の `all` が最大7日で拾う |

- books（「書籍」を読む。手で更新）も同じ形で、依頼のときだけなら月 約60分減、検知なら月 約35分減（2.5分 → 1分、月 約25日）
- live: regenerate（月81分）も「タイトル」「プロ」などの手で更新するシートを読むが、同じ回に層1（YouTube、毎日変わる）を読むので、検知で飛ばせる日がほぼ無い

#### C-3. 待ち時間が主体の本の並行化

- 上限の出典（2026-12-11 に読んだ）:
  - Search Console: https://developers.google.com/webmaster-tools/limits （Last updated 2025-08-28）。URL 検査はサイトあたり 2,000件/日・600件/分、プロジェクトあたり 10,000,000件/日・15,000件/分。スクリプトの定数（`DEFAULT_LIMIT = 1900`、`MIN_INTERVAL_SECONDS = 0.11`）と合う
  - Anthropic: https://platform.claude.com/docs/en/api/rate-limits （docs.claude.com の転送先）。上限は組織単位で、モデルごとの RPM・ITPM（キャッシュしていない入力）・OTPM。いちばん下の Start tier で Claude Haiku 5.5（research_candidates の既定のモデル）は 4,000 RPM・2,000,000 ITPM・400,000 OTPM。ワークスペースごとに上限を下げて設定できる（組織の上限は常にかかる）。急に増やすと上限の下でも 429 を返す Ramp limits がある
- inspect_gsc_urls.py（月 約200分、2027-01 から）: 12/1 の実績は 1,900件・11,837秒（1件 6.23秒、取り直し0回）。待ちのほとんどが API の応答。4本並行なら 約50分＋立ち上がり、8本なら 約25分（8本で 約77件/分。600件/分の内。1日 2,000件は件数が同じなので変わらない）。減は月 約150〜175分（約 $0.9〜1.1）。1本ごとの間隔の代わりに、全体で 600件/分を超えない間隔を持たせる作りが要る
- research_candidates.py（種別 G）: 区分2 は 663人で 339分（35回に分けて実行。1人 約31秒、大半が Claude の API の Web 検索の待ち）。区分1（1,060人）は順に回すと 約540分の見込み。4本並行なら1回あたりの時間は 約4分の1で、立ち上がり（35回分 約35分）を残して 約170分。減は 約370分（約 $2.2）、一度きり。1人の入力は最大 120,000 トークンの見込み（`EST_MAX_INPUT_TOKENS`）で、4本で 1分に 約8人とすると 約96万 ITPM。Start tier の上限の内だが、ワークスペースの上限と Ramp limits の当たり方は確かめていない。G は X の user lookup・YouTube Data API も呼ぶ（その上限は確かめていない）
- 画像の2本（images: check・sns_book）はすでに並行（`MAX_WORKERS = 8`）で、対象外

### 範囲の外の気付き（案にしていない）

- 今朝の run-daily で、meibo（62秒）・books（60秒）・birthday（37秒）の「Pythonをセットアップ」が長く、1分の本が2分の課金になっている。12/1〜10 の中央値も 62〜127秒。原因は見ていない
- live: update はジョブの中で Python のテスト（段「テスト」36秒）を毎朝回している

### 決定・コメント・cloudflare

- 指示文の「決定（2026-12-11、平野さん）」を docs/decisions/automation.md に足した
- #564 に要約をコメントした（https://github.com/retroeater/mj/issues/564#issuecomment-7612851893）。本文・状態・ラベルは変えていない
- cloudflare へ: origin/cloudflare が祖先でなかったので取り込み（衝突なし、ほかのセッションのログ2件）、作業ブランチへ push してから確かめ直して `git push origin work/1211-wkp-survey:cloudflare`（d07f91c2bc..0f084ccbd1）。送った差は docs/decisions/automation.md と このログだけ

## 報告

- 状態: 判断待ち
- ブランチ: work/1211-wkp-survey
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1211-WKP-52.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1211-wkp-survey
- 確認用URL: なし（調査だけ）
- マージ: ログと決定だけを cloudflare へ入れた（d07f91c2bc..0f084ccbd1。取り込みは衝突なし。この最終ログは docs/logs だけの追いの push）
- issue: #564
- 判断が必要なこと（月の分は 12/1〜10 のペース、$ は1分 $0.006。詳細は `## 経過`）:
  - 案A: check-assets を「マージ前の1回」（作業ブランチでの手動実行）にし、mj-git-guard で「success の実行が無ければ cloudflare への push を止める」: 月 約2,900分減（約 $17）。失うものは途中の push での検知・マージのたびの1〜2分の待ち・警告がマージの時だけになること。12/1〜11 の失敗39回のうち、手元のテストで見つからなかった欠陥は0件（間欠的な失敗1件を除く）。hook を通らない経路（`sh -c`・GitHub MCP の push など）は残る。推奨: 採る。失敗を見ないままのマージ（CHAT-1207-AIC-84 の型）も今より止まる。実装はワークフロー・hook・branch-operations.md を変える別の指示
  - 案C1-a: 画像のリンク切れの検知のうち SNS ブック（images: sns_book）を週1に: 月 約150分減（約 $0.9）。失うものは知らせが最大7日遅れること。推奨: 採る
  - 案C1-b: 画像の検知の3本すべてを週1に: 月 約310分減（約 $1.9）。上に加え、pro/ のリンク切れの写真が最大7日出る。推奨: C1-a だけにする（pro/ の写真は毎日のまま）
  - 案C1-c: X の投稿 → log/ の4本（xfetch・xconvert・xconvert-issue・logpage）を週1に: 月 約125分減（約 $0.75）。失うものは log/ の新しい投稿の反映が最大7日遅れること（公開済み）。推奨: 平野さんの判断（ページの鮮度の価値による）
  - 案C1-d: meibo（名簿の不一致・Ampai）を週1に: 月 約80分減（約 $0.5）。失うものは知らせが最大7日遅れること、2026-11-02 の run-daily へ移した決定を覆すこと。推奨: 採る
  - 案C2-a: 最強戦の再生成を毎朝の運行から外し、依頼のときだけにする: 月 約70分減（約 $0.4）。失うものは、依頼し忘れると saikyo/・pro/ の予定が古いまま（月曜の `all` が最大7日で拾う）。変更を検知したときだけ動かす形は月 約20分減で、Drive の API の権限を確かめる手間が残る。推奨: 依頼のときだけ（シートの更新は週1ほど）
  - 案C2-b: books（「書籍」→ カレンダー）を依頼のときだけか週1に: 月 約60分減（約 $0.36）。検知なら月 約35分減。推奨: 週1（発売日は先の日付なので遅れの影響が小さい）
  - 案C3-a: URL 検査（inspect_gsc_urls.py）を4〜8本の並行に: 2027-01 から月 約150〜175分減（約 $1）。上限（サイトあたり 600件/分・2,000件/日）の内。推奨: 採る（1月の初回の前に）
  - 案C3-b: 調べもの（research_candidates.py の種別 G）を4本の並行に: 区分1 の一度きりで 約370分減（約 $2.2）。推奨: 区分1 を回す前に入れるなら採る。ワークスペースの上限と Ramp limits は確かめていない
  - 小さい案（どれも月50分未満）: dojo（約44分）・birthday（約41分）・unregistered（約33分）・branches（約31分）・wayhome（約30分）を週1、sokuho を最強戦の時期の外で止める（約26分）。計 月 約200分（約 $1.2）。推奨: 平野さんの判断（まとめて入れるなら1本の指示）
- 未確認の項目:
  - hook のプロセスに `GH_TOKEN` が渡るか（hook を書き換えないと確かめられない）
  - 12月のログで check-assets に触れない83本の中身（ドキュメントだけのマージが多いとみたが1本ずつ見ていない）
  - check-assets の警告（ガイド文書の警告域・純増）の回数（全実行のログを読んでいない）
  - Anthropic のワークスペース（`ANTHROPIC_API_KEY_ONEOFF` の専用のワークスペース）に設定した上限と、今の組織の tier。X の user lookup・YouTube Data API の上限
  - Drive の API で更新時刻を読めるか（API の有効化と鍵の権限）
  - 「Pythonをセットアップ」が 37〜62秒かかる本がある原因（`## 経過`「範囲の外の気付き」）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 62fc4219）: https://github.com/retroeater/mj-logs/tree/main/guide/62fc4219

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/62fc4219/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/62fc4219/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/62fc4219/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/62fc4219/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/62fc4219/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/62fc4219/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/4c5b8a07.md
