# CHAT-1219-WKP-68

- 着手日時: 2026-12-19
- 対象issue: #789
- ブランチ: work/1219-wkp
- 着手時HEAD: 87cba5b5da

## 指示

【Claude作成】Claude Code 向け指示：#789 一部が失敗しても success で終わるワークフロー・スクリプトの洗い出し（調査だけ）
Chat-Ref: CHAT-1219-WKP-68
マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1219-wkp を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1219-wkp の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1219-wkp を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
#789 の「洗い出す範囲」のとおり、一部の読み込み・要求が失敗しても終了コード0（success）で終わるワークフロー・スクリプトを全部洗い出し、#789 の「決めること」を平野さんが1件ずつ決められる一覧にする。この指示ではコード・ワークフロー・文書は変えない。
決定（2026-12-19、平野さん）

* #789 は WKP の系列で扱う（ITJ のチャットから伝言を受けた）
* 進め方は、洗い出しの調査を今1本で行う（ほかの整理とは合わせない）。直す・通知にする・今のままにするは、一覧が出てから1件ずつ決める

前提（チャット側。平野さんの決定ではない）

* 2026-12-19 00:5x にチャット側が REST で確かめたこと: #789 は open。ラベルは「分野: 自動化」「分野: 整理・保守」で、コメントは0件。本文の「関連」に #415・#564 がある。origin/cloudflare の .github/workflows/ のファイルは 33（数え直すこと）
* ITJ のチャットからの伝言（チャット側は実物で確かめていない。要確認）: scripts/check_sheets_reader.py は、`--variants` のときだけ 429・5xx を読み直し、読めないものが残れば終了コード1で終わる（CHAT-1216-ITJ-09）。入力なしのふだんの確かめは、今も結果にかかわらず success で終わる（表を人が読む前提）。事例の経過は CHAT-1215-ITJ-08・CHAT-1216-ITJ-09 のログ
* 意図して success にしている例として、#789 の本文にページの再生成の dry_run（#635）と、R_候補が読めない日も SNS ブックの更新を進める作りが挙がっている。ほかにも、docs/decisions の決定で意図して続けているものがありうる（例: 見回り〈builds / patrol〉の「未完」を失敗にしない、retryable が IncompleteRead・RemoteDisconnected を取り直さない、は 2026-12-04 の決定。要確認）
* チャット側の判断: 一覧の各行に「案」（失敗で終わらせる・通知にする・今のまま）と理由を書いてもらう。平野さんに1件ずつ伺うときの推奨の材料にするためで、決めるのは平野さん

手順

1. #789 に着手中のコメントを書く（本文・状態・ラベルは変えない）。#789 の本文と、CHAT-1215-ITJ-08・CHAT-1216-ITJ-09 のログ（docs/logs に無ければ mj-logs）を読む。同じ論点の issue（クローズ済みも含む。検索語に「success」「終了コード」「continue-on-error」「|| true」を入れる）を REST の search/issues で探し、#789 のほかにあれば一覧をログに書く（止まらない）。`git branch -r --no-merged origin/cloudflare` の各ブランチと cloudflare の差に .github/workflows/・scripts/ があるかを見て、ブランチ名とファイルをログに書く（止まらない。一覧の各行に「未マージの変更あり」を添える）。
2. origin/cloudflare の .github/workflows/ の全ファイルと、そこから呼ぶ scripts/（workers/ の cron が呼ぶものは除く）を洗い出す。見る形は #789 の「洗い出す範囲」の例（例外を握って件数だけ出す・`continue-on-error`・`|| true`・注釈〈`::warning`〉だけ・失敗した項目を飛ばして続ける）と、`set +e`・`if: always()` の後で結果を見ないもの・終了コードを捨てるパイプ（`| tee` など pipefail の無いもの）。grep に使った語と、語ごとの当たりの件数をログに書く。当たったものは実物を読んで、本当に「失敗しても success」かを確かめる。
3. ログの `## 経過` に、見つけたものを全件の表で書く（略さない）。列: 番号・ワークフローとジョブ（と段）・スクリプトと関数（行は目安）・形（上の例のどれか）・何が失敗しうるか（429・5xx・読めないタブなど）・失敗がどこに出るか（表・注釈・実行サマリ・issue・どこにも出ない）・意図か（根拠のコメント・docs/decisions の節・issue。根拠が無ければ「根拠なし」）・最近の実例（直近30日の run で失敗が出ていたのに success だった例があれば run の番号。探した範囲を書く）・案（失敗で終わらせる・通知にする・今のまま）と理由。あわせて、同じ形が新しく入るのをテスト・hook で止められるかを、形ごとに「止められる・一部・止められない」と理由で書く。表の件数と、形ごとの件数・「根拠なし」の件数を `## 報告` に書き、#789 に一覧の要約（件数と、根拠なしで案が「失敗で終わらせる」か「通知にする」のもの）とログの URL をコメントする（本文・状態・ラベルは変えない）。

止まる条件

* #789 に他セッションの着手中コメントがある
* #789 が閉じている、または本文の「洗い出す範囲」「決めること」が上の前提と食い違う
* 差分に docs/logs/・docs/decisions/ 以外が入った（コード・ワークフロー・文書の直しは、すぐ直せそうでも行わず、表の案に書く）
* 調べのためにワークフローを手動実行しようとした（実行しない。run の結果は REST で過去の分を読む）
* 個人情報（氏名と結びつく属性）が表に入りそうになった（ワークフロー・関数・件数で書き、名前は書かない）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる。hook が検査の無いことを理由に止めたときは、理由の文のとおりに検査を1回実行してやり直してよい）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。#789 のコメントの URL を書く。平野さんに1件ずつ伺うことは「判断が必要なこと」に書く（「根拠なし」の行を先に、案の強い順）
* マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1219-WKP-68.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- Chat-Ref: `git log --all --grep=CHAT-1219-WKP-68` は0件。WKP は既存の系列（最後は CHAT-1213-WKP-67）で、最初の指示ではないので識別子の重複の確かめは対象外
- 0章: このログの「指示」欄の末尾は指示文の最後の行「不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。」と一致
- 0章ゲート: 調査だけ（実装を含まない）なので対象外
- #789: open、ラベル「分野: 自動化」「分野: 整理・保守」、コメント0件（他セッションの着手中なし）。「洗い出す範囲」「決めること」は指示文の前提と一致
- 「マージ:」の行は「ドキュメントのみ（ログ）なので cloudflare へ入れてよい」で、条件つきの承認ではない
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）の欠けなし
- 作業ブランチ: origin/work/1219-wkp・ローカルとも無し → `git checkout -b work/1219-wkp origin/cloudflare`（着手時 HEAD 87cba5b5da）
- origin/cloudflare の .github/workflows/ のファイルは 33（数え直して一致）

### 手順1: 着手中のコメント・読んだもの・同じ論点の issue・未マージのブランチ

- #789 の着手中: https://github.com/retroeater/mj/issues/789#issuecomment-7845687038
- 読んだもの: #789 の本文、docs/logs/CHAT-1215-ITJ-08.md・CHAT-1216-ITJ-09.md の `## 報告`、docs/decisions/site-review.md の 2026-12-17（CHAT-1216-ITJ-09）、automation.md の 2026-12-04（CHAT-1204-WKP-28）・2026-12-05（CHAT-1205-WKP-29）・2026-10-27（CHAT-1027-NTF-02）
- ITJ の伝言の確かめ（実物）: `scripts/check_sheets_reader.py` の main の最後は `return 1 if scan and unread else 0`（414行あたり）。`scan` は `--variants` のときだけ作る。読み直しは 429・5xx だけ（`get_with_retry`、65秒あけて2回）。入力なしは読み直さず、読めないブックがあっても 0。伝言どおり
- 指示文の前提の「2026-12-04 の決定」の確かめ: automation.md の 2026-12-04（CHAT-1204-WKP-28）に「(2-4)（`retryable` の挙動）は直さない」、2026-12-05（CHAT-1205-WKP-29）に「見回りの未完は今までどおり失敗にせず実行サマリに出す（WKP-26 の前提のまま）」。未完の扱いは 12-05 の決定（前提の日付と1日ずれる。中身は前提どおり）
- 同じ論点の issue（REST の search/issues。語: 「success 終了コード」「continue-on-error」「"|| true"」「success 失敗」「終了コード」「exit code」「握りつぶ」）。#789 のほかで論点が重なるもの:
  - #330（closed）fetch_youtube_channels.py の取得失敗時の挙動を検証する
  - #533（closed）regenerate.py: 1ページの生成の失敗で、残りのページの再生成と push まで止まる（今の「飛ばして続け、最後に失敗」の出典）
  - #635（closed）ページの再生成の dry_run で失敗通知を出さない（意図して success の出典）
  - #662（closed）Sheets API の1分あたりの読み取り上限（429）で、並走する再生成がページを飛ばす
  - #699（open）run-daily の live / update が YouTube Data API の HTTP 500 で落ちる（fetch_live_channel_raw.py は 5xx を再試行しない。逆向き: 落ちる側）
  - #503（open）道場部の同期: 連盟サイトのタイムアウトへの対処
  - #564（open）GitHub Actions の整理（#789 の関連）
  - ほかの当たり（#514・#625・#711・#777 など）は語が当たっただけで、部分的な失敗を success にする論点ではない
- 未マージのブランチ（`git branch -r --no-merged origin/cloudflare` のうち、cloudflare との差〈三点〉に .github/workflows/・scripts/ があるもの）:
  - origin/work/1103-ryo5: .github/workflows/fetch-x-posts.yml、scripts/survey_ryoei_photos.py、scripts/tests/test_survey_ryoei_photos.py
  - origin/work/1115-rsc-autowrite: .github/workflows/research-candidates.yml、.github/workflows/run-daily.yml、scripts/check_unused_names.py、scripts/lib/candidates_book.py、scripts/lib/sheets_write.py、scripts/research_candidates.py、scripts/tests/test_research_candidates.py
  - origin/work/1204-prp-nenpyo: scripts/generate_pro_pages.py、scripts/tests/test_pro_pages.py
  - origin/work/1215-prp: scripts/generate_pro_pages.py、scripts/tests/js/pro_ics_prompt.test.js、scripts/tests/test_pro_ics.py
  - origin/work/1218-eks: scripts/tests/ の下だけ（js 3本・test_pro_pages.py）
  - origin/work/1218-rsc-78: .github/workflows/research-candidates.yml、scripts/oneoff_rsc78_titles.py、scripts/tests/test_oneoff_rsc78_titles.py
  - origin/work/1218-top: scripts/tests/ の下だけ
  - origin/work/1219-rsc-79: .github/workflows/research-candidates.yml、scripts/oneoff_rsc79_check.py、scripts/tests/test_oneoff_rsc79_check.py
  - 表の行に当たるファイル（generate_pro_pages.py・check_unused_names.py・run-daily.yml）には、表の「意図か」の列に「未マージの変更あり」を添えた

### 手順2: 洗い出しの方法と grep の当たり

対象: origin/cloudflare（87cba5b5da）の .github/workflows/*.yml 33本と .github/actions/*/action.yml、そこから呼ぶ scripts/ 57本（`grep -ohE 'scripts/…\.(py|sh|js|mjs)'` で集めた。tests を除く）、regenerate.py が呼ぶ scripts/generate_*.py の全部と scripts/lib/*.py。合わせて 139 ファイル。workers/ の cron が呼ぶものは除いた。

ワークフロー（.github/workflows/*.yml）の語ごとの当たり（行数）:

| 語 | 当たり | 実物を読んだ結果 |
|---|---|---|
| `continue-on-error` | 13 | 表の行: regenerate-page の pro_ogp（後で結果を見ない）、sync-yotei 2段、update-live-channel 5段。後で `outcome` を見て最後に失敗にするもの（regenerate-page の楽天・note・帰り道の OGP、fetch-youtube の2段）は該当しない |
| `\|\| true` | 4 | 表の行: security-check の zizmor 2行。check-assets の2行（grep の不一致・merge-base の取れない）は次の行で扱いを決めており、該当は「純増の確かめ」の1行（表） |
| `\|\| echo` | 20 | すべて実行サマリへの表示の代わりの文か、真偽の値の出し分け。該当なし |
| `::warning` | 4 | check-assets の大きさの警告2行（検査の対象そのもの。該当なし）、regenerate-page の dry_run の注釈（表）、sync-books-calendar の比べる段（表） |
| `::error` | 19 | どれも直後に `exit 1`。該当なし |
| `set +e` | 1（ほかに .github/actions/worker-tests に1） | sync-books-calendar の比べる段（表）、worker-tests（run-daily の workers。表） |
| `always()` | 26 | サマリ・知らせの段。前の段の失敗はジョブの失敗のまま残る。`continue-on-error` と組んだもの（sync-yotei）だけ表 |
| `cancelled()` | 48 | 同上。該当なし（組みは上の行で扱った） |
| `failure()` | 0 | — |
| `\| tee` | 50 | 既定の shell（`bash -e`）は pipefail が無い。tee の行を全部見て、同じ段に `set -o pipefail` があるか、`shell: bash`（`-eo pipefail`）か、前が echo・cat だけかを確かめた。該当なし（security-check の履歴の鍵の走査は `shell: bash`） |
| `pipefail` | 40 | 上の確かめに使った |
| `$?` | 7 | regenerate-page の RC（3 は飛ばしたページで、最後の段で失敗にする。dry_run の比べは表）、sync-books-calendar（表） |
| `outcome` | 13 | continue-on-error の後の報告の確かめに使った |

スクリプト（上の139ファイル）の語ごとの当たり（行数・ファイル数）:

| 語 | 当たり | ファイル |
|---|---|---|
| `except Exception` | 37 | 16 |
| `except:`（素の except） | 0 | 0 |
| `except <名前>Error/Exception` | 167 | 57 |
| `except (` | 36 | 28 |
| `HTTPError` | 24 | 19 |
| `URLError` | 11 | 11 |
| `status_code` | 34 | 10 |
| `429` | 39 | 14 |
| 行末の `continue` | 390 | 76 |
| `warn` | 398 | 45 |
| `失敗` | 200 | 56 |
| `sys.exit(0)` | 0 | 0 |
| 行末の `return 0` | 57 | 29 |
| `GITHUB_STEP_SUMMARY` か `summary` | 145 | 38 |
| `::warning` | 20 | 10 |
| `::error` | 10 | 4 |

`except Exception` と、HTTP・Sheets・OSError の例外の後に continue・print・warn・空の戻り値が続く箇所は全部、実物を読んだ。数が多い `continue`・`warn` は、読み込み・要求の失敗の except に続くものだけを追った（データの形の検査〈ValueError で1値を飛ばす〉は外部の読み込みの失敗ではないので除いた。生成スクリプトで除いたのは16か所）。
スクリプトは3つに分け（取得系20本・更新と同期と検査系34本・生成系〈regenerate.py・generate_*.py・lib/〉）、新しい文脈のサブエージェント（読み取りのみ）に main の戻り値まで追わせ、要の箇所（check_sheets_reader.py 414行、generate_pro_pages.py の load_books・load_plans、generate_log_pages.py の closed_place_ids、regenerate.py の main、fetch_redirect_counts.py の main、check_image_links.py の main の最後）は自分で読み直して一致を確かめた。

### 手順2: 直近30日の run（実例の探し方）

- 範囲: 2026-11-18 以降に作られ success で終わった run を、ワークフローごとに REST（`actions/workflows/<file>/runs?created=>=2026-11-18&status=success`）で集めた。29本・870 run（check-assets は除いた。regenerate-page は 300 で打ち切り）
- 870 run の job（2090件）の check-run の注釈を全部読んだ（`check-runs/<job id>/annotations`）。`continue-on-error` の段が落ちると「Process completed with exit code」の注釈が残るが、0件。つまりこの30日に、表の continue-on-error の段が落ちた success の run は無い
- 246 run（regenerate-page・research-candidates・regenerate-sitemap・check-build-failure・mark-issue-events を除いたもの）のログ（`actions/runs/<id>/logs`）を落として「失敗:」「取得できず」「読めません」「429」「timed out」などで grep した。timed out・HTTP 5xx の多くは単体テストの出力（`example.invalid` など）で、実際の失敗ではない
- 見つかった実例は表の「最近の実例」の列に書いた
- 付記（表の外）: success の job に、error の注釈「鍵の形（AKIA）を含むため mj-logs へ写さない」「『R_昇降級予測』のブックが未設定です」が毎朝の運行などで計 230 件出ている。これは各段の「テスト」（`python3 -m unittest discover`）の出力に、テストが確かめる `::error::` の文が出て、GitHub が注釈にしたもの（出どころは scripts/tests/test_sync_all_logs.py 303・314行と、テストから呼ぶ scripts/import_houou_ampai.py 337行）。本物の失敗の注釈が埋もれる。直すかは表の外の論点として「判断が必要なこと」に書いた
- 付記: 作業ブランチの手動実行 2本（run 47717385209・47717387183、work/1207-pcr、12-06）で「Skip output 'notice' since it may contain secret.」の警告が出て、知らせの中身がジョブの出力から落ちた（success）。cloudflare の run には無い

### 手順3: 一覧（全件）

形の記号: A=例外を握って件数・1行だけ出す / B=`continue-on-error`（後で結果を見ない）/ C=`|| true`・`set +e` で終了コードを捨てる / D=注釈（`::warning`）・実行サマリだけ / E=失敗した項目を飛ばして続ける。
`if: always()` の後で結果を見ないもの・終了コードを捨てる `| tee` は、手順2のとおり単独では0件（B と組んだものは B に入れた）。
「出る先」の「ログだけ」は、ジョブのログの `警告:` の行で、注釈にも実行サマリにもならない（生成スクリプトの `warn` は `print_warning` で標準出力に出す。regenerate.py はふだんの生成で警告を集めない。regenerate.py の main〈444-470行〉）。
「最近の実例」の範囲は手順2の「直近30日の run」のとおり（注釈は 870 run、ログは 246 run。regenerate-page の単独の run のログは読んでいない）。実例が無いものは「なし」。
「未マージの変更あり」はそのファイルを変える未マージのブランチがあるもの（手順1）。

| 番号 | ワークフローとジョブ（と段） | スクリプトと関数（行は目安） | 形 | 何が失敗しうるか | 失敗がどこに出るか | 意図か | 最近の実例 | 案と理由 |
|---|---|---|---|---|---|---|---|---|
| 1 | regenerate-page / regenerate / 「選手別のOGP画像の字体とPillowを取る」 | （段の run）と generate_pro_pages.py ogp_renderer（2001-2011）・warn_missing_ogp（2062-2066） | B | 字体の取得（raw.githubusercontent.com の 5xx・タイムアウト・sha256 の不一致）、pip install | ログだけ（「選手別の OGP 画像が無い選手 N名」の警告） | 根拠なし（「取れなくても生成は止めない」はコメントにある〈CHAT-1211-PRP-163〉が、最後に失敗にしない理由は無い）。未マージの変更あり（generate_pro_pages.py） | なし | 失敗で終わらせる: 同じジョブの楽天・note の取得と同じく、生成は続けて最後の段で失敗にする。取れない間は新しい選手の画像が描かれないまま続く |
| 2 | sync-yotei / sync / 「予定表の変化をissueに知らせる」（run-daily の live / yotei も同じ） | — | B | issue の API の 5xx・権限 | 段のエラーの注釈だけ（run は success、メールなし） | 根拠なし（コメントは「知らせの失敗で run を失敗にしない(今までと同じ)」だけで理由が無い） | なし（探した範囲で exit code の注釈 0件） | 失敗で終わらせる: 知らせそのものが落ちると、ほかに届く経路が無い。段は続け、最後に失敗にしてメールを出す |
| 3 | sync-yotei / sync / 「カレンダーの作成が止まった所をissueに残す」（#450） | — | B | 同上 | 同上 | 根拠なし（理由のコメントなし） | なし | 失敗で終わらせる: 2 と同じ |
| 4 | update-live-channel / unused_prev / 「前回の一覧を読む」 | — | B | issue の API の失敗 | 読めない日は 5 が失敗し、知らせに「検査できなかった」の1行 | 意図: コメント「job が失敗すると、後の regenerate・yotei が飛ばされる」 | なし | 今のまま: 知らせ（issue）に出る |
| 5 | update-live-channel / update / 「層2 使われていない登録を調べる」 | check_unused_names.py main（268-272）→ lib/unused_names.py decide（133-137） | A | シートの読み込み・前回の一覧が無い | 知らせ（#475 の issue のコメント）に「検査できなかった」1行（続く間は初回の日だけ） | 意図: コメント「どの読み込みの失敗でも、知らせには1行だけ書いて止めない」。未マージの変更あり（check_unused_names.py） | なし | 今のまま: issue に出る。続く日は初回だけなので、続いていることは issue の前のコメントで分かる |
| 6 | update-live-channel / notice / 「層2 未登録の名前をissueに知らせる」 | — | B | issue の API の失敗 | 段のエラーの注釈だけ | 根拠なし（「今までと同じ」だけ） | なし | 失敗で終わらせる: 2 と同じ |
| 7 | update-live-channel / notice / 「層3 掲載の保留を常設issueに書く」 | —（.github/actions/upsert-issue） | B | 同上 | 同上 | 根拠なし（「今までと同じ」だけ） | なし | 失敗で終わらせる: 2 と同じ |
| 8 | update-live-channel / notice / 「層3 今日の保留をコメントする」 | —（同上） | B | 同上 | 同上 | 根拠なし（理由のコメントなし） | なし | 失敗で終わらせる: 2 と同じ |
| 9 | security-check / check / 「ワークフローの設定の検査(zizmor)」 | — | C | 検査の当たり（失敗ではない） | 実行サマリの件数の表 | 意図: ワークフロー冒頭「zizmor と pip-audit は見つかっても失敗にしない」（#598） | なし | 今のまま: 手動の点検でサマリを読む作り |
| 10 | security-check / check / 「CI の Python の依存の検査(pip-audit)」 | ci_requirements.py と pip-audit | C | pip-audit の通信の失敗（PyPI・脆弱性のデータベース）を、脆弱性ありと区別しない | 実行サマリ | 意図: 同上（見つかっても失敗にしない）。通信の失敗の扱いはコメントなし | なし | 今のまま: 手動の点検。通信の失敗を別の行に書き分けるかは小さな直しとして別に決める |
| 11 | regenerate-page / regenerate / 「対象ページを再生成」の check・「生成物の差を実行サマリに出す」・「飛ばしたページを報告」の dry_run | regen_annotations.py（check_annotation・compare_annotation） | D | 生成で止まるページ・compare_ref の生成の失敗 | 注釈（::warning・::notice） | 意図: #635、docs/decisions/automation.md 2026-10-27（CHAT-1027-NTF-02） | 注釈は 30日で warning 5件・notice 38件（意図どおり） | 今のまま: 確かめ用の実行で失敗通知を出さない決定 |
| 12 | sync-books-calendar / sync / 「前回の同期と比べる」 | sync_books_calendar.py --check-state | C | シートの読み込み | 注釈（::warning）。同期の段が同じシートを読むので、読めなければそこで失敗する | 意図: コメント「比べる段が失敗したとき…は同期する側に倒す」 | なし | 今のまま: 安全側に倒れ、本当の失敗は次の段で出る |
| 13 | check-assets / check / 「chat-side-operations.md の純増を確認」 | — | A | merge-base が取れない・contents の API の失敗 | ログの1行（「比較元が取れないため純増は確かめない」） | 意図: コメント「比較元が取れないときは警告を出さず、その旨を1行出す」 | なし | 今のまま: 警告だけの検査で、確かめない日があっても害が小さい |
| 14 | run-daily / workers（.github/actions/worker-tests） | — | C | Worker のテストの失敗（読み込みではない） | #713 へのコメント（予約の起動）・実行サマリ（手動） | 意図: docs/decisions/automation.md 2026-12-05（CHAT-1205-WKP-33 のまま） | なし | 今のまま: 決定どおり |
| 15 | check-sheets-reader / check（入力なし） | check_sheets_reader.py main（414 `return 1 if scan and unread else 0`）・check_book（297-328） | A | 429・5xx（入力なしは読み直さない）・403・404・接続の失敗 | 実行サマリの表（「失敗: …」） | 意図: docs/decisions/site-review.md 2026-12-17（CHAT-1216-ITJ-09）「入力なしのふだんの確かめの動きは変えない」 | run 49435998995（cloudflare、12-15、variants。直しの前。5ブック・3タブが 429）、run 47939667772（work/1208-pcr、12-07、429） | 失敗で終わらせる: 表を人が読む前提で読み落とした事例が #789 の出発点。読めないものが残れば1にし、表は今のまま出す（12-16 の決定を変えることになる） |
| 16 | check-image-links / check（run-daily の images / check） | check_image_links.py check（105-126）→ main（292 `return 0`） | E | タイムアウト・429・5xx を、リンク切れと区別せず一覧に入れる | 常設 issue（#352）の本文の「ステータス別」・実行サマリ | 意図: コメント「リンク切れがあっても異常終了はしない。通知はissueで行う」。通信の失敗を区別しない点はコメントなし | 「失敗: 1件」は 2件とも作業ブランチの run（46952342801・47939656088）で、中身は通信の失敗か未確認 | 今のまま: issue に出る。通信の失敗を別の欄に分けるかは小さな直しとして別に決める |
| 17 | check-image-links / check | check_image_links.py write_gone_file（211-223） | D | 前回の一覧が読めない・「無い」の急増 | 注釈（::warning） | 意図: docstring（2026-12-03 の決定） | なし | 今のまま: 急増は保留する安全装置 |
| 18 | check-image-links / saikyo（run-daily の images / saikyo） | collect_saikyo_images.py is_reachable（90-99）・broken_urls（110-117）・main（375 `return 0`） | E | タイムアウト・429・5xx（例外名だけ返す） | issue の本文の「取得できなかったURL」・実行サマリ | 根拠なし | run 49367127716（cloudflare、12-14、予約の毎朝の運行）の「取得できず: HTTP 404」は対象そのもの（リンク切れ）で、通信の失敗の実例はなし | 今のまま: issue に出る（通知済み）。理由をコメントに残すだけでよい |
| 19 | check-image-links / saikyo（手動の入力 saikyo_resolve_test） | collect_saikyo_images.py resolve_test（307-315） | A | X API の接続の失敗・401・402・429・クレジット切れ | 実行サマリ（標準エラー） | 根拠なし（トークンが無いときだけ1） | なし | 失敗で終わらせる: 手動の診断で、表を読み落とすと 15 と同じことになる |
| 20 | check-image-links / sns_book（run-daily の images / sns_book） | check_sns_book_images.py main（90-106） | E | 接続・タイムアウトを含む 200 以外 | 表・JSON → issue | 意図: コメント「リンク切れがあっても異常終了はしない。通知は issue で行う」 | なし | 今のまま: issue に出る |
| 21 | convert-x-posts / convert（run-daily の xconvert） | convert_x_posts.py photo_bytes（280-291）・judge_photo（294-321）・run_all（772-851） | E | 写真の取得（429・5xx・タイムアウトを区別しない） | 【2】の「要確認の理由」・実行サマリ・常設 issue（xconvert-issue） | 意図: docstring（2026-10-27・2026-11-11 の決定、CHAT-1111-LGV-30。安全側で載せない） | なし | 今のまま: 載せずに理由を残し、issue に出る |
| 22 | convert-x-posts / convert | convert_x_posts.py convert（198-212）・build_row（569-） | E | Claude の拒否・応答切れ・JSON でない | 同上 | 意図: 同上 | なし | 今のまま: 同上 |
| 23 | convert-x-posts / convert（手動の入力 resolve、#723） | convert_x_posts.py run_resolve（1284-1308 `return 0`） | A | Resolution API の項目ごとの失敗（API 全体の失敗は1） | 実行サマリの表（「解決しない（code）」） | 根拠なし | なし | 失敗で終わらせる: 手動の照会で、1件でも解決しなければ1にする（表は今のまま） |
| 24 | fetch-x-posts / fetch（dry-run） | fetch_x_posts.py preflight（420-435）・main（475-477） | A | 書き込み先のブックを開けない（403・404） | 標準出力の1行 | 根拠なし（--apply では1）。未マージの変更あり（fetch-x-posts.yml） | なし | 失敗で終わらせる: 書く実行なら止まる状態を、確かめの実行で success にする理由が無い |
| 25 | run-monthly の redirects（fetch-redirect-counts / fetch） | fetch_redirect_counts.py not_found_section（542-558） | A | Cloudflare の GraphQL の 409・429・5xx・タイムアウト | #568 へのコメントに1行（「取れなかった（…）」） | 意図: docstring「転送の分を止めない」 | run 50108427010（work/1217-rdr、12-17、HTTP 409 error code 1001 で success） | 今のまま: コメント（通知）に出る |
| 26 | 同上 | fetch_redirect_counts.py feed_section（659-670） | A | ics・RSS の件数の取得の失敗 | #304 へのコメントに1行 | 意図: docstring「転送・404 の分を止めない」 | なし | 今のまま: 同上 |
| 27 | 同上 | fetch_redirect_counts.py main（773-777、ボットらしい UA を除く集計） | A | 同上 | 標準エラーだけ（コメントでは非ボットの欄が出ないだけ） | 根拠なし | なし | 通知にする: コメントに「除く集計は取れなかった」の1行を足す。月の集計は止めない |
| 28 | regenerate-page / regenerate / 「note の見出し画像を取得」 | fetch_note_thumbs.py collect（63-82） | E | 記事ページの 429・5xx・タイムアウト・切断 | ログ（「警告: 記事ページを読めません」）と JSON の missing | 根拠なし（取れなかった記事は次の回に取り直す作り） | なし | 今のまま: 次の週次で取り直す。理由をコメントに残すだけでよい |
| 29 | 同上 | fetch_note_thumbs.py main（86-92） | A | 「記事」シートが読めない（見出し・形） | ログの1行（「取りません」）。JSON は前のまま | 根拠なし | なし | 失敗で終わらせる: 段は continue-on-error で、最後の段が失敗にする形が既にある（「note の見出し画像の取得失敗を報告」） |
| 30 | regenerate-page / regenerate / 「楽天の書影を取得」 | fetch_rakuten_books.py load_cd_records（151-159） | A | 「CD」シートが無い・見出しが欠ける | ログの1行。data/rakuten_cds.json は前のまま | 意図: docstring「「CD」シートが無い・見出しが欠けるときは警告して CD を飛ばす」 | なし | 今のまま: 意図どおり |
| 31 | 同上 | fetch_rakuten_books.py fetch_all（162-179） | E | 楽天に商品が無い（200 でエラー本文が返る場合も同じ経路か未確認） | ログの件数・JSON の missing | 意図: コメント「楽天に無い…画像なしで続ける」 | なし | 今のまま: 意図どおり |
| 32 | run-weekly の youtube（fetch-youtube / fetch / 「YouTubeチャンネル情報を取得」） | fetch_youtube_channels.py main（126-169） | E | API の応答にチャンネルが無い（削除・停止・ID の誤り）。前回の値は引き継がない | 標準エラー・実行サマリ・JSON の missing_channel_ids | 根拠なし | なし | 通知にする: そのチャンネルの画像が SNS ブックから消えるのに、サマリを見ないと分からない |
| 33 | 同上 / 「帰り道のYouTube情報を取得」 | fetch_youtube_meta.py main（163-201）・merge_videos（145-160） | E | API の応答に動画が無い（削除・非公開） | 標準エラー・JSON の missing_video_ids（帰り道の知らせが issue に出す） | 意図: コメント（#194 の決定4「ページは消さず知らせるだけ」） | なし | 今のまま: 決定どおり |
| 34 | update-live-channel / update / 「層1 新着と配信予定・配信中の取り直し」 | fetch_live_channel_raw.py run_new（268-282）・plan_new（188-203） | E | videos.list が返さない新着 | 標準エラー（「翌日に取り直します」） | 意図: 文言「翌日に取り直します」 | なし | 今のまま: 翌日に取り直す |
| 35 | update-live-channel / update / 「層1 配信終了日時の取り直し(1回だけ)」（手動の backfill、#450） | fetch_live_channel_raw.py run_backfill（306-321） | E | videos.list が返さない動画 | 標準出力（「取れなかった N本」） | 根拠なし | なし | 今のまま: 手動の1回だけの取り直しで、件数が出る |
| 36 | update-live-channel / update / 「層1 見えなくなった動画・値が変わった動画の確認」 | fetch_live_channel_raw.py plan_verify（228-246）・fetch_videos（122-134） | E | 応答の一部の欠けと、削除・非公開の区別がつかない | JSONL の「取得不可」の行（件数が上限を超えれば1） | 意図: 「見えなくなった動画」の仕組み（コメント）。欠けの扱いはコメントなし | なし | 今のまま: 上限で止まる安全装置がある |
| 37 | fetch-gsc / fetch（run-monthly の gsc） | fetch_gsc.py _save_robots（258-282） | A | robots.txt の 200 以外 | 標準エラー（「このまま続ける」） | 意図: 文言「このまま続ける」 | なし | 今のまま: 添えの保存 |
| 38 | 同上 | fetch_gsc.py update_history（191-215） | A | docs/gsc/README.md・「履歴」の見出しが無い（手元のファイル） | 標準エラー | 意図: 文言「履歴の追記をスキップします」 | なし | 今のまま: 外の読み込みではない |
| 39 | fetch-gsc / fetch（URL 検査） | inspect_gsc_urls.py inspect_one（401-437）・inspect_all（382-390）・main（329 `return 0`） | E | 時間切れ・接続・本文の途中切れ・5xx・429（取り直しの後） | 標準出力「飛ばした URL: N件」・実行サマリ | 意図: コメント（取り直してもだめな URL は飛ばす。#458） | 探した範囲の「飛ばした URL」は 3回とも0件 | 今のまま: 件数がサマリに出る |
| 40 | update-sns-book / note | feed_note_articles.py main（354-359） | D | note の robots.txt・RSS の 429・5xx・タイムアウト | 注釈（::warning）だけ。issue は立たない | 意図: 文言「今日は足さない。明日また見る」 | なし | 今のまま: 翌日に見る |
| 41 | 同上 | feed_note_articles.py article_kind（169-179） | D | 記事ページの取得の失敗 | 注釈。シートの「種別」は空 | 意図: docstring「種別が空でも行は足せるので止めない」 | なし | 今のまま: 意図どおり |
| 42 | 同上 | feed_note_articles.py run（287-335）・parse_rss（127-144） | E（知らせに回す） | robots.txt が禁じる・RSS が0件・XML が読めない・見出しが無い・新着が上限を超えた | 常設 issue のコメント | 意図: 各理由の文 | 作業ブランチの run 48265167116・48266116165（work/1209-prp-feed、12-09）で「新着が 16件で上限(10件)を超えた（書かない）」の注釈 | 今のまま: 知らせ（通知）に出る |
| 43 | update-sns-book / updates | feed_updates.py collect（73-83）→ generate_top_page.py guarded（413-419）・load_new_episodes（204-213） | D | シート・生成物が読めない・形が違う | 注釈（::warning）・実行サマリ | 意図: docstring（添えの面。トップの毎朝の更新を止めない） | なし | 今のまま: 注釈に出る |
| 44 | 同上 | feed_updates.py main（264-266・274-275・292-293） | D | 日時が読めない行・書いた後の読み直しの食い違い | 注釈 | 意図: 文言（「シートを確かめる」） | なし | 今のまま |
| 45 | update-sns-book / update（run-daily の sns / update） | update_sns_book.py run_update（538-545、区分の読み） | A | 「連盟プロ以外」「別名」「最強戦」・ABEMA ブック・「Mつく」の読み取り | 実行サマリ（「- 警告: …」） | 意図: コメント（翌朝に回る）、CHAT-1208-SNB-06 | なし | 今のまま: 翌朝に回る |
| 46 | 同上 | update_sns_book.py run_update（547-553、R_候補 の読み） | A | R_候補 の読み取り | 実行サマリ（「- 警告: R_候補 を読めないので…」） | 意図: コメント「1 にするとジョブ regenerate が飛ばされ…」、#789 の本文の例、CHAT-1208-SNB-04 | なし | 今のまま: 意図どおり（続く日があれば通知を考える） |
| 47 | 同上 | update_sns_book.py XFetcher.get（315-339） | E | X API の 4xx・5xx・接続（停止〈認証・クレジット・レート〉以外） | 【3】の状態列・実行サマリ | 根拠なし | なし | 今のまま: 前の値を残し、翌朝に取り直す。理由をコメントに残すだけでよい |
| 48 | check-build-failure / patrol（run-daily の builds） | check_bot_builds.py patrol（189-193、待つ間の取り直し） | A | IncompleteRead・RemoteDisconnected（actions_status.retryable が取り直さない） | 標準エラー（ログだけ）。残れば未完の表 | 意図: docs/decisions/automation.md 2026-12-04（CHAT-1204-WKP-28「retryable の挙動は直さない」） | 探した範囲で未完は0件 | 今のまま: 決定どおり |
| 49 | 同上 | check_bot_builds.py patrol の未完（139-144・186-199）・render（217-221）・exit_code（231-234） | D | 待つ上限（600秒）を過ぎても完了しない check-run | 実行サマリ | 意図: docs/decisions/automation.md 2026-12-05（CHAT-1205-WKP-29） | 同上 | 今のまま: 決定どおり |
| 50 | regenerate-saikyo / abema（run-daily の saikyo / abema） | update_abema_book.py thumb_status（112-122）・run_detect（131-161） | D | 接続・タイムアウト・200 と 404 以外 | 注釈（::warning）・#572 の本文 | 意図: コメント「届かない…は分からないとして知らせる」、#572、CHAT-1025-SKV-08 | なし | 今のまま: 知らせに出る |
| 51 | sync-books-calendar / sync と、regenerate-page / regenerate（pro_pages） | generate_pro_pages.py load_covers（675-685。sync_books_calendar.py main からも呼ぶ） | D | 楽天の表紙のデータの保存期限切れ（週次の取得が止まった） | ログ・同期の「### 警告」・予定の説明 | 意図: docstring「保存の期限の日からは使わず警告する」。未マージの変更あり（generate_pro_pages.py） | なし | 今のまま: 取得の失敗は regenerate-page が先に失敗にするので、期限切れまで気づかないことは少ない |
| 52 | import-houou-ampai / import | import_houou_ampai.py csv_main（290-298）・main（380-387） | A | 「プロ」シートの読み取り | 標準出力の「警告:」 | 意図: コメント「照合は目安なので、読めなくても止めない」 | なし | 今のまま: 意図どおり |
| 53 | cleanup-logs / cleanup | cleanup_logs.py judge（169・213）→ main（466-483） | E（知らせに回す） | ログの状態・続き先が読めない | #357 へのコメント | 意図: docstring（#357 の表） | なし | 今のまま: 消さずに知らせる |
| 54 | 同上 | cleanup_logs.py logs_only_branches（298-316） | A | git の失敗（浅い履歴など） | #357 へのコメントに1行 | 意図: コメント（#716） | なし | 今のまま: 知らせに出る |
| 55 | cleanup-branches / delete | delete_merged_branches.py is_ancestor（22-23）・main（40-46） | E | merge-base のエラーを「未マージ（残す）」と同じに扱う | 標準出力だけ | 根拠なし | なし | 今のまま: 消さない側に倒れる。理由をコメントに残すだけでよい |
| 56 | regenerate-page / regenerate・regenerate-sitemap | update_sitemap_lastmod.py sync_from_git（157-171）・git_lastmod（143-150） | E | ファイルが無い・git の履歴が無い | 標準エラーだけ | 根拠なし | なし | 今のまま: lastmod が変わらないだけ。理由をコメントに残すだけでよい |
| 57 | research-candidates / research（run-daily の sokuho） | research_candidates.py x_verdict（661-672）・AccountCheck.x（774-782）・main（1755） | E | X API の 4xx（停止以外）・404・5xx・接続 | 候補タブの備考「照合できず」・標準出力の表 | 意図: コメント（741-742）。未マージの変更あり（research_candidates.py・research-candidates.yml） | なし | 今のまま: 候補の行に残る |
| 58 | 同上 | research_candidates.py youtube_get（726-736）・AccountCheck.youtube（784-794） | E | YouTube Data API の 429・5xx・404・接続（400・403 は停止） | 同上 | 意図: 定数 YOUTUBE_STOP_ERRORS とコメント | なし | 今のまま: 同上 |
| 59 | regenerate-page / regenerate（pro_pages。run-daily の sns・live・saikyo の regenerate も） | generate_pro_pages.py load_posts（559-569） | A | 「役職」シートが無い・見出しが欠ける（ValueError） | ログだけ | 意図: docstring「役職の無いページを出すだけなので止めない」。未マージの変更あり | なし | 通知にする: 警告を注釈（::warning）にする。今はログの行で、注釈にもサマリにも出ない |
| 60 | 同上 | generate_pro_pages.py load_teams（589-599） | A | 「Mリーグ」シート、同上 | ログだけ | 意図: docstring（役職・書籍と同じ扱い）。未マージの変更あり | なし | 通知にする: 59 と同じ |
| 61 | 同上 | generate_pro_pages.py load_books（652-662） | A | 「書籍」シート、同上 | ログだけ | 意図: docstring「書籍の面を出さないだけなので止めない」。未マージの変更あり | run 47180183380（cloudflare、12-03、予約の毎朝の運行。sns・live・saikyo の regenerate の3 job）で「「書籍」シートの見出しが不正です(欠けている: ['著者等'])」→ 書籍を出さずに success。注釈なし | 通知にする: 59 と同じ。実例があり、注釈が無いので誰も気づかない形だった |
| 62 | 同上 | generate_pro_pages.py load_cds（759-768） | A | 「CD」シート、同上 | ログだけ | 意図: docstring（load_books と同じ）。未マージの変更あり | なし | 通知にする: 59 と同じ |
| 63 | 同上 | generate_pro_pages.py load_articles（843-853） | A | 「記事」シート、同上 | ログだけ | 意図: docstring。未マージの変更あり | なし | 通知にする: 59 と同じ |
| 64 | 同上 | generate_pro_pages.py load_plans（946-957、道場部ゲスト） | A | 鍵が無い・Calendar の HTTP の失敗（再試行の後） | ログだけ | 意図: docstring「道場部ゲストだけは、読めなければ出さずに警告して続ける」。未マージの変更あり | なし | 通知にする: 59 と同じ |
| 65 | 同上 | lib/broken_images.py load_gone（60-78。generate_pro_pages.py 1031 から） | A | リンク切れの一覧のファイルが壊れている・日付が未来・古い | ログだけ | 意図: docstring、#257、2026-12-03 の決定 | なし | 今のまま: 置き換えをしないだけ（リンク切れの検知は 16 が issue に出す） |
| 66 | regenerate-page / regenerate（top_page） | generate_top_page.py load_new_episodes（204-213） | A | 3番組（帰り道・プロテスト・Mつく）の読み取りの例外すべて | ログだけ | 意図: docstring「番組は添えの面。トップの毎朝の更新を止めない」 | なし | 通知にする: 59 と同じ |
| 67 | 同上 | generate_top_page.py guarded（413-419。pro/plans.json・profiles・道場部・名前の辞書・書籍） | A | シート・生成物の読み取りの例外すべて | ログだけ | 意図: docstring（添えの面） | なし | 通知にする: 59 と同じ |
| 68 | 同上 | generate_top_page.py title_events（317-339）・read_page（312-314） | E | title/ の期ページの HTML が無い・日付が読めない | どこにも出ない | 根拠なし（「簡略化:」のコメントは読み方の説明だけ） | なし | 通知にする: 警告を1行出す（今は無言で出来事が消える） |
| 69 | regenerate-page / regenerate（live_pages） | generate_live_pages.py head_status（618-627）・resolve_hero_thumbs（583-609） | E | HEAD の通信の失敗・404 以外の HTTP | 標準出力の件数（「未確定」） | 意図: docstring「確かめられなかったものだけ次回また確かめる」 | なし | 今のまま: 次回に確かめ直す |
| 70 | regenerate-page / regenerate（log_pages。run-daily の logpage） | generate_log_pages.py closed_place_ids（321-327） | A | 「閉業」シートが無い | どこにも出ない | 意図: docstring「シートが無ければ空(生成を止めない)」 | なし | 通知にする: 警告を1行出す（閉業の店がページに残っても気づかない） |
| 71 | regenerate-page / regenerate（live_pages など層3を読むページ） | lib/live_layer3.py fetch_layer2（75-87） | E | 【2】に「掲載（自動）」列が無い | どこにも出ない | 意図: docstring と「簡略化:」（列を足した後の最初の書き込みの前だけ。通らなくなったら消す） | なし | 今のまま: 外す時機が簡略化のコメントで決まっている |
| 72 | regenerate-page / regenerate（houou_pages など） | lib/houou_live.py fetch_rows（105-123） | A | R_昇降級予測のブック ID が未設定・タブが無い・空 | ログ（「警告:」） | 意図: docstring（取り込みを一度もしていない期） | なし | 今のまま: 取り込みの前の期は出さない作り |
| 73 | regenerate-page / regenerate（study・exam など） | lib/study.py student_photo_reasons（259-272） | E | 生徒の X の写真の HEAD の 4xx・5xx | ログの件数の要約 | 意図: docstring | なし | 今のまま: 代わりの絵にして理由を残す |
| 74 | regenerate-page / regenerate（video_wayhome・wayhome_episodes・title_pages） | lib/wayhome.py load_episodes（142-153） | D | data/youtube_meta.json に無い動画（取得の失敗の後など） | 注釈（::warning） | 意図: docstring（#194 の決定3） | なし | 今のまま: 決定どおり |
| 75 | regenerate-page / regenerate（quiz_pages） | generate_quiz_pages.py ogp_renderer（386-396） | A | Pillow・字体が無い | ログだけ | 意図: docstring（描かずに共通の画像を指す） | なし | 今のまま: 共通の画像で足りる |

範囲外（数えない）: mj-logs の sync-from-mj.yml が呼ぶ scripts/actions_status.py・morning_report.py・actions_usage.py・actions_dashboard.py は、mj の .github/workflows/ から呼ばれないので表に入れなかった（#789 の範囲は mj のワークフローから呼ぶもの）。同じ形が9か所ある（morning_report.py の7・9・10・11・12節の「取得できず」〈#689・#564・#743・#749・#757〉、fetch_skip_notes〈#563〉、actions_status.py の使用量・運行表〈#298・#564〉、actions_usage.py の残量不足）。すべてコメントに理由があり、朝の報告の本文に「取得できず」と出る。

除いたもの: データの形の検査（ValueError で1値を飛ばす）16か所（生成）、楽天の ISBN・JAN の13桁の検査、誕生日・名簿の行の警告（sync_birthday_calendar.py・lib/birthdays.py・lib/meibo.py）、鳳凰位の進行中の期の行が無い・予測の計算の上限（generate_houou_pages.py）、帰り道の写真の pending・ID 検索の失敗（lib/wayhome.py）。どれも読み込み・要求の失敗ではなく、データの中身の警告。check_wayhome.py の fail は週次の regenerate-page が最後に失敗にする（該当なし）。

### 同じ形が新しく入るのをテスト・hook で止められるか

| 形 | 判定 | 理由 |
|---|---|---|
| B `continue-on-error` | 止められる | scripts/tests/ に YAML を読む検査（test_workflows_table.py と同じ置き場所、標準ライブラリだけ）を足し、`continue-on-error: true` の段に `id` があって後の段が `steps.<id>.outcome` を見ているか、無ければ理由のコメント（決定・issue）が同じ段にあるかを確かめられる。今の13段のうち、後で結果を見ないもの（表の1〜4・6〜8）が当たる |
| C `\|\| true`・`set +e` | 一部 | `run:` の中の `\|\| true`・`set +e` を数え、許す行を一覧にした検査は書ける。ただし、捨てた終了コードを後で見ているか（12 の `code=$?` など）は機械では判定しにくい |
| 終了コードを捨てる `\| tee` | 止められる | `run:` に `\| tee` がある段で、`set -o pipefail` か `shell: bash` があるかを確かめる検査は書ける（今は0件なので、入るのを止めるだけ） |
| D 注釈・実行サマリだけ | 止められない | 警告は正しい使い方が多く、失敗を警告にしたのかデータの警告なのかを形で見分けられない |
| A 例外を握って1行だけ | 一部 | `except Exception` に理由のコメント（今も `noqa: BLE001` と理由を書く慣行がある）が無いものを ast で見つける検査は書ける（依存なし）。`except ValueError` などで握って警告にする形（表の59〜63）は、データの検査と見分けられない |
| E 失敗した項目を飛ばして続ける | 止められない | ループの `continue` は正しい使い方が大半で、形では見分けられない |

### 件数

- 表の件数: 75
- 形ごと: A 30・B 7・C 4・D 10・E 24（表の「形」の列をスクリプトで数えた。42・53 の「E（知らせに回す）」は E に数えた）
- 根拠なし: 19（1・2・3・6・7・8・18・19・23・24・27・28・29・32・35・47・55・56・68）
  - 案「失敗で終わらせる」: 1・2・3・6・7・8・19・23・24・29（10件）
  - 案「通知にする」: 27・32・68（3件）
  - 案「今のまま」: 18・28・35・47・55・56（6件。理由のコメントを残すだけでよい）
- 根拠ありで案が「失敗で終わらせる」か「通知にする」: 15（失敗。12-16 の決定を変える）、59〜64・66・67・70（通知。生成の警告を注釈にする）

### 完了の処理

- #789 への一覧の要約のコメント: https://github.com/retroeater/mj/issues/789#issuecomment-7846087086 （本文・状態・ラベルは変えていない）
- docs/decisions/automation.md に 2026-12-19（CHAT-1219-WKP-68）の節を足した（指示文の「決定」2項目。作業中の回答なし）
- 差分は docs/logs/ と docs/decisions/ だけ。ワークフローの手動実行はしていない（run は REST で過去の分を読んだ）
- cloudflare への取り込み: 進んでいた origin/cloudflare を `git merge` で取り込み（衝突なし、6272c8cb6d）、祖先を確かめて `git push origin work/1219-wkp:cloudflare`。範囲 e1d02c2976..6272c8cb6d。この行を足した最終ログは追いの push で入れる
- 新しい文脈のサブエージェントによる差分のレビューは、コード・生成物・ワークフロー・配信設定を変えていないので行っていない（CLAUDE.md「判断・作業の原則」）。スクリプトの読みを3つのサブエージェント（読み取りのみ）に分けた点と、自分で読み直した箇所は手順2に書いた

## 報告

- 状態: 判断待ち / 続き: CHAT-1219-WKP-69
- ブランチ: work/1219-wkp
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1219-WKP-68.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1219-wkp
- 確認用URL: なし（docs のみ）
- マージ: ログと決定のみ（調査だけの指示。cloudflare へ e1d02c2976..6272c8cb6d、最終ログは追いの push）
- issue: #789（開いたまま。着手中は issuecomment-7845687038、一覧の要約は https://github.com/retroeater/mj/issues/789#issuecomment-7846087086 ）
- 表の件数: 75（形ごと: A 例外を握って1行だけ出す 30・B continue-on-error 7・C `|| true`・`set +e` 4・D 注釈・実行サマリだけ 10・E 失敗した項目を飛ばして続ける 24）。根拠なし 19
- 判断が必要なこと（番号は `## 経過`「手順3: 一覧（全件）」の表。根拠なしを先に、案の強い順）:
  - 根拠なし・案「失敗で終わらせる」: 1（regenerate-page の OGP の字体の段）、2・3（sync-yotei の issue への知らせ2段）、6・7・8（update-live-channel の notice の3段）、19（check-image-links の saikyo_resolve_test）、23（convert-x-posts の resolve）、24（fetch-x-posts の dry-run）、29（note の見出し画像の「記事」シートが読めない）
  - 根拠なし・案「通知にする」: 27（転送の件数のボットを除く集計）、32（YouTube の応答に無いチャンネル）、68（トップの title_events）
  - 根拠なし・案「今のまま」（理由のコメントを残すだけ）: 18・28・35・47・55・56
  - 根拠あり・案「失敗で終わらせる」: 15（check-sheets-reader の入力なし。2026-12-16 の決定を変えることになる）
  - 根拠あり・案「通知にする」: 59〜64・66・67・70（生成スクリプトがシートを読めずに面を出さないときの警告を注釈にする。12-03 の予約の毎朝の運行で pro/ の書籍を出さないまま success だった実例）
  - 根拠あり・案「今のまま」: 4・5・9〜14・16・17・20〜22・25・26・30・31・33・34・36〜46・48〜54・57・58・65・69・71〜75（意図どおり。まとめて「今のまま」でよいか）
  - 検査で止めるか: 「止められる」は continue-on-error（後で outcome を見ない段）と pipefail の無い `| tee`、「一部」は `|| true`・`set +e` と `except Exception` の理由のコメント。足すか（新しい依存は無し、scripts/tests/ に標準ライブラリで足せる）
  - 表の外: 単体テストの出力の `::error::` の文が、success の job に error の注釈として毎朝出ている（30日で230件。scripts/tests/test_sync_all_logs.py ほか）。本物の失敗の注釈が埋もれるので、テストの出力を抑えるかを #789 で扱うか
- 未確認の項目:
  - regenerate-page の単独の run（300件）・research-candidates（161件）のログは読んでいない（注釈は読んだ）。生成の警告はログの行だけなので、59〜64・66・67・70 の実例は run-daily の regenerate の job の分しか探していない
  - 16 の作業ブランチの「失敗: 1件」（run 46952342801・47939656088）が通信の失敗かリンク切れか
  - 31 の楽天の API が 200 でエラー本文を返すことがあるか
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 01f53152）: https://github.com/retroeater/mj-logs/tree/main/guide/01f53152

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/01f53152/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/01f53152/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/01f53152/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/01f53152/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/01f53152/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/01f53152/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/bac48687.md
