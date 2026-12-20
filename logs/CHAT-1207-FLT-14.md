# CHAT-1207-FLT-14

- 着手日時: 2026-12-07
- 対象issue: #722（閉じたまま）
- ブランチ: work/1207-flt-deps（CHAT-1207-FLT-13 の続き）
- 着手時HEAD: 7da64c01f

## 指示

【Claude作成】Claude Code 向け指示：ask_data・ask_data_schedule の直接の依存を表に足し、条件を満たせば作り直しの判定の変更（CHAT-1207-FLT-13）を cloudflare へマージする
Chat-Ref: CHAT-1207-FLT-14
マージ: 承認済み（チャットで。下の「止まる条件」をすべて満たすときだけ。2026-12-07 19:16 に平野さんが、この条件でのマージをほかの問いと分けて認めた）
貼る時機: いつでも（CHAT-1207-FLT-13 は判断待ちで止まっている。FLT-12・FLT-13 と同じセッションでよい）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1207-flt-deps の作成と push、cloudflare へのマージを許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。未マージの work/1207-flt-deps を続けて使う（CHAT-1207-FLT-13 の変更の続きのため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1207-FLT-13 の判断待ちへの回答。`ask_data`・`ask_data_schedule` が直接読んでいる元を `SHARED_GENERATORS` に足し、作り直しの判定の変更をまとめて cloudflare へマージする。

### 決定（2026-12-07、平野さん）
- FLT-13 の判断待ち1は (d): `ask_data`（houou_pages・live_pages）と `ask_data_schedule`（pro_pages・saikyo_pages）の直接の依存を両方足す。`generate_houou_pages.py` の変更で 30 ページ中 15 ページが選ばれるのは認める（19:13。FLT-13 の止まる条件「半分以上のページが選ばれる」はチャット側が置いた基準で、平野さんの決定ではなかった。この基準は外す）
- FLT-13 の判断待ち2は A: Code の形のまま（top_page の houou_pages は `generate_top_page.py` で直接 import しているので残し、ask_data_saikyo の間接の houou_pages は外す。表には直接 import している元だけを書く。FLT-13 の前提の例はチャット側の誤り）（19:14）
- 下の止まる条件をすべて満たせばマージしてよい（19:16）

### 前提（チャット側。平野さんの決定ではない）
- 作り直し（regenerate-page.yml・`scripts/regenerate.py`）は選んだページを順に作り直し、並走しないので、15 ページになっても Sheets API の1分あたりの読み取り上限（#662）に当たらない見込み（要確認。ワークフローの `concurrency`・スクリプトの実行の順序と、#662 で入れた待ちや再試行の仕組みを読んで確かめ、根拠の行を報告に引用する）
- FLT-13 のレビュー後のコメントの直し（d9c726b76）は未レビュー。今回の追加と合わせて、差分全体を新しい文脈のサブエージェントにレビューさせる（docs/notes/self-review.md）

## 手順
1. CHAT-1207-FLT-13 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1207-FLT-14` を足す。#722 に着手をコメントする。`ask_data`・`ask_data_schedule` の直接の依存を表に足し、検査を直す。docs/notes/static-generation.md の該当の記述を直す
2. 確かめ: テスト。変更の前（origin/cloudflare）と後の前後の表を作り直し、後が前を必ず含むことを見る（ログに載せる）。上の前提の「順に動く・#662 に当たらない」を確かめる。差分全体（d9c726b76 を含む）を自己レビューする
3. 止まる条件に当たらなければ、スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから、CLAUDE.md「ブランチ運用」のとおり cloudflare へマージする（読み書きするかどうかは Code がワークフローとスクリプトで確かめる）。マージ後、#722 に SHA と `Chat-Ref: CHAT-1207-FLT-14` をコメントする（閉じたまま）

## 止まる条件（1つでも当たればマージせずに止まる）
- 前後の表で、変更の後に選ばれなくなるページが1つでもある
- 作り直しが並走する、または 15 ページの作り直しで #662 の読み取り上限に当たる恐れがあると分かった（根拠と選択肢を報告に書く）
- 自己レビューで直す必要のある指摘が出て、2回の往復で解けない
- 差分に、`scripts/regenerate.py`・`scripts/tests/test_regenerate.py`・`scripts/generate_pro_pages.py` の `簡略化:` コメントの削除・docs・テスト以外が入る
- 決定に無い形を選ぶ必要が出た
- テストが通らない（変更と無関係な失敗は、原因を報告に書いて止まらない）
- （未マージの work/ ブランチとの重なり）未マージの work/ ブランチが `scripts/regenerate.py` の同じ行・関数を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く）
- origin/cloudflare の取り込みで衝突した: `docs/decisions/*.md`・`docs/logs/` の末尾の追記どうしは docs/notes/branch-operations.md のとおり解く。両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる。取り込んだ後はテストと前後の表の確かめをやり直す
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1207-FLT-14.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 0. 指示欄の末尾は指示文の最後の行と一致
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし
- Chat-Ref の重複: `CHAT-1207-FLT-14` のコミットは無し
- 作業ブランチ: `work/1207-flt-deps` はリモートにあり、ローカルと同じ 7da64c01f。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽（cloudflare が c1128f4be に進んでいた。docs だけの4コミット）ので、ログを push した後に `git merge origin/cloudflare`（衝突なし、6d4d0783e）
- 未マージの work/ ブランチとの重なり: FLT-13 と同じ（work/1205-top は `scripts/regenerate.py` の `OUTPUT_OVERRIDES` の `top_page` の行、work/1204-prp-nenpyo は `scripts/generate_pro_pages.py` の 195 行目以降。どちらも本ブランチの変えた行・関数とは別）
- #722（閉じたまま）に着手をコメントした。FLT-13 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1207-FLT-14` を足した

### 直したこと

- `scripts/regenerate.py`: `SHARED_GENERATORS` に `"ask_data": ("houou_pages", "live_pages")`（`generate_ask_data.py:21-22` の import）と `"ask_data_schedule": ("pro_pages", "saikyo_pages")`（`generate_ask_data_schedule.py:26-27`）を足し、FLT-13 で置いた `簡略化:` コメント（足していない理由）を消した
- `scripts/tests/test_regenerate.py`: `test_shared_generator_change_selects_contest_pages` の houou の変更の期待値に `ask_data` を足した（ask_data も houou/ を直接読む）。`test_ask_data_pages_follow_what_they_import` を足した（live・saikyo の変更で ask_data・ask_data_schedule が選ばれる）
- docs/notes/static-generation.md は FLT-13 で足した「元の元まで最後までたどる」の1句のままで、直すところは無かった（ask_data・ask_data_schedule を個別に説明した箇所は無い）
- 手順の外れ: このコミット（ef035698e）に FLT-13 のログの状態の1行の直しを一緒に入れた（CLAUDE.md「ログは成果物と別のコミット」に反する）。push 済みなので、そのままにした

### テスト

- `python3 -m unittest discover -s scripts/tests`: OK

### 前後の表（各生成スクリプトだけが変わったときに `--changed` が選ぶページ）

前は origin/cloudflare（c1128f4be）の作業ツリー、後は作業ブランチ（FLT-13 の変更と今回の追加を含む）。全 `scripts/generate_*.py`（30本）で、減ったページは無い。最大は `generate_houou_pages.py` の 15（30 ページ中）。

| 変えた生成スクリプト | 前の件数 | 後の件数 | 後に選ぶページ（**太字**＝増えたページ） | 減ったページ |
|---|---|---|---|---|
| `generate_ask_data.py` | 4 | 4 | ask_data, ask_data_jwrc, ask_data_ouka, ask_data_wrcr | なし |
| `generate_ask_data_jwrc.py` | 1 | 1 | ask_data_jwrc | なし |
| `generate_ask_data_ouka.py` | 1 | 1 | ask_data_ouka | なし |
| `generate_ask_data_saikyo.py` | 1 | 1 | ask_data_saikyo | なし |
| `generate_ask_data_schedule.py` | 1 | 1 | ask_data_schedule | なし |
| `generate_ask_data_wrcr.py` | 1 | 1 | ask_data_wrcr | なし |
| `generate_books_pages.py` | 0 | 9 | **ask_data**, **ask_data_jwrc**, **ask_data_ouka**, **ask_data_schedule**, **ask_data_wrcr**, **live_pages**, **pro_pages**, **title_pages**, **top_page** | なし |
| `generate_exam.py` | 2 | 2 | exam, top_page | なし |
| `generate_exam_episodes.py` | 1 | 1 | exam_episodes | なし |
| `generate_houou_pages.py` | 11 | 15 | **ask_data**, ask_data_jwrc, ask_data_ouka, ask_data_saikyo, **ask_data_schedule**, ask_data_wrcr, houou_pages, jwrc_pages, **live_pages**, ouka_pages, pro_pages, saikyo_pages, **title_pages**, top_page, wrcr_pages | なし |
| `generate_jwrc_pages.py` | 1 | 1 | jwrc_pages | なし |
| `generate_live_pages.py` | 2 | 9 | **ask_data**, **ask_data_jwrc**, **ask_data_ouka**, **ask_data_schedule**, **ask_data_wrcr**, live_pages, pro_pages, **title_pages**, **top_page** | なし |
| `generate_log_pages.py` | 1 | 1 | log_pages | なし |
| `generate_mtsuku.py` | 2 | 2 | mtsuku, top_page | なし |
| `generate_mtsuku_episodes.py` | 1 | 1 | mtsuku_episodes | なし |
| `generate_ouka_pages.py` | 1 | 1 | ouka_pages | なし |
| `generate_pro_pages.py` | 4 | 9 | **ask_data**, **ask_data_jwrc**, **ask_data_ouka**, **ask_data_schedule**, **ask_data_wrcr**, live_pages, pro_pages, title_pages, top_page | なし |
| `generate_resource_dictionary.py` | 1 | 1 | resource_dictionary | なし |
| `generate_resource_efficiency.py` | 1 | 1 | resource_efficiency | なし |
| `generate_rh_results.py` | 1 | 1 | rh_results | なし |
| `generate_rh_results_detail.py` | 1 | 1 | rh_results_detail | なし |
| `generate_ryoei_pages.py` | 1 | 1 | ryoei_pages | なし |
| `generate_saikyo_pages.py` | 5 | 11 | **ask_data**, **ask_data_jwrc**, **ask_data_ouka**, ask_data_saikyo, **ask_data_schedule**, **ask_data_wrcr**, live_pages, pro_pages, saikyo_pages, title_pages, **top_page** | なし |
| `generate_study.py` | 1 | 1 | study | なし |
| `generate_study_episodes.py` | 2 | 2 | exam_episodes, study_episodes | なし |
| `generate_title_pages.py` | 1 | 1 | title_pages | なし |
| `generate_top_page.py` | 1 | 1 | top_page | なし |
| `generate_video_wayhome.py` | 2 | 2 | top_page, video_wayhome | なし |
| `generate_wayhome_episodes.py` | 1 | 1 | wayhome_episodes | なし |
| `generate_wrcr_pages.py` | 1 | 1 | wrcr_pages | なし |


### 作り直しが並走しないこと・#662 の読み取り上限

- 1回の実行の中は1ページずつ: `scripts/regenerate.py` の `main()` が `for page in targets:` → `code, reason = run_page(page)`、`run_page()` は `subprocess.Popen(...)` の出力を読み切って `return proc.wait(), ...`。次のページは前のページのプロセスが終わってから動く
- 実行どうしも並走しない: `.github/workflows/regenerate-page.yml` の作り直しのジョブに `concurrency: group: regenerate-page-${{ github.ref }}`・`cancel-in-progress: false`・`queue: max`（134〜137 行目）
- 読み取りの共有と待ち（#662）: `sheets_cache()`「この実行の間だけ、生成スクリプト(別のプロセス)の間で Sheets API の読み取りを共有する(#662)」。`scripts/lib/sheets.py` は 429・403（rateLimitExceeded）・5xx を `MAX_RETRIES = 7` 回まで、`min(2 ** attempt + random.random(), MAX_WAIT_SECONDS)`（`MAX_WAIT_SECONDS = 64`）だけ待って繰り返す
- 15 ページより多い実行がすでに動いている: `regenerate.py all`（30 ページから凍結の books_pages を除いた 29 ページ）を `.github/workflows/fetch-youtube.yml:103`（`target_page: all`）が呼ぶ。今回の変更で1回の実行のページ数がそれを超えることは無い
- 以上から、並走せず、15 ページの作り直しで #662 の上限に当たる恐れは今の `all` より小さいと判断した

### 自己レビュー（新しい文脈のサブエージェント、1回目。FLT-13 の d9c726b76 を含む差分全体）

要修正の指摘なし。全 30 ページの `scripts/generate_<p>.py`・`<p>.js`・`scripts/lib/` の1ファイルずつの変更で新旧を比べて減ったページ 0 件、表の全行が import と一致、追加・書き換えたテスト6件が変える前のコードで失敗またはエラー、`discover` 2743 件 OK、を確かめた。

| 指摘 | 扱い |
|---|---|
| `generate_ask_data.py` は title_pages の生成物 `title/search.json`（29・241 行目）を読むが、`run_order()` では ask_data*（RUN_LAST に無い）が title_pages より先に動く。今も `all`・`lib/` の変更で起きているずれで、今回 houou・live・pro・saikyo・books の変更でも ask_data と title_pages が一緒に選ばれるようになり、ずれる場面が `--changed` に広がる。影響は1回の遅れ（次の生成で追いつく）（提案） | 見送り（241 行目の読み込みと `RUN_LAST = ("pro_pages", "ask_data_schedule", "top_page")` を確かめた。今からある順のずれで、直すと RUN_LAST〈実行の順〉を変えることになり指示の範囲の外。#722 にコメントし、判断が必要なことに書いた） |
| 全生成スクリプトで選ぶページが減らないことを見るテストは無い（整理した2行だけ）（提案） | 見送り（FLT-13 と同じ理由。前後の表はこのログで全件比べた） |
| `generate_ask_data_schedule.py`・`generate_pro_pages.py` は生成スクリプトでない `sync_live_calendar`・`sync_dojo_calendar`・`check_asset_limits` も import し、それらの変更では読む側のページが選ばれない（範囲外の提案。sync_live_calendar の件は generate_pro_pages.py に既に `簡略化:` がある） | 見送り（表は generate_* だけが対象で、範囲の外） |

レビューの後にコード・テストは直していない

### 決定

docs/decisions/automation.md に足した

### マージと本番

- マージの直前（19:23 JST）: 実行中・待ちの Actions は無し。スプレッドシートを読み書きする定期の実行（workers/scheduler の 02:00〜04:00 JST）の時刻でもない。ef035698e の check-runs は check・Workers Builds: mj とも success
- `git merge-base --is-ancestor origin/cloudflare HEAD` を確かめて `git push origin work/1207-flt-deps:cloudflare`（c1128f4be..1aa47712f）。cloudflare との差は `scripts/regenerate.py`・`scripts/tests/test_regenerate.py`・`scripts/generate_pro_pages.py`（`簡略化:` コメント2行の削除だけ）・docs/notes/static-generation.md・docs/decisions/automation.md・FLT-13・FLT-14 のログ
- 1aa47712f の check-runs: Workers Builds: mj success、regenerate success
- マージの後の自動の作り直し（regenerate-page.yml、run 47799615480）: `対象: ask_data, ask_data_jwrc, ask_data_ouka, ask_data_wrcr, live_pages, title_pages, pro_pages, ask_data_schedule, top_page`（generate_pro_pages.py の変更で選ばれた9ページ）。各ページの Sheets API の要約はどれも「上限(429・403)の待ち 0 回」（ほかの待ち 1 回・1.4 秒が1ページ）。差分は無く、コミットは無かった（作り直しの差分は今回の変更によるものも無い）

### issue

- #722（閉じたまま）に本番の SHA（1aa47712f）・足した依存・前後の表の結果・自動の作り直しの結果・残しておくこと（ask_data と title_pages の順）と `Chat-Ref: CHAT-1207-FLT-14` をコメントした

### 報告から移した項目（CHAT-1221-ACF-61）

- 判断が必要なこと: `generate_ask_data.py` が読む `title/search.json`（title_pages の生成物）より先に ask_data*（RUN_LAST に無い）が動く順のずれ（今からある。今回の変更で `--changed` でも起きる場面が増えた。1回遅れて次の生成で追いつく）。直すなら RUN_LAST の並びを変える指示が要る（#722 にコメント済み）

## 報告

- 状態: 完了（作り直しの判定が依存を最後までたどる形と、ask_data・ask_data_schedule を含む直接の依存の追加を cloudflare へマージ、本番の Workers Builds: mj success）
- ブランチ: work/1207-flt-deps
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1207-FLT-14.md
- 比較URL: https://github.com/retroeater/mj/compare/c1128f4be...1aa47712f
- 確認用URL: なし（生成物が変わらない変更のため、プレビューは見ない決定）
- マージ: 済（1aa47712f）
- issue: #722（閉じたまま。着手と結果をコメント）
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj ac3ea45f）: https://github.com/retroeater/mj-logs/tree/main/guide/ac3ea45f

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/2e6591c0.md
