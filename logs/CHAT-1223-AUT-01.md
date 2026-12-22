# CHAT-1223-AUT-01

- 着手日時: 2026-12-23
- 対象issue: #790・#659・#699
- ブランチ: work/1223-aut
- 着手時HEAD: 43ce22ebfd

## 指示

【Claude作成】Claude Code 向け指示：朝の報告の誤検知3種類を直し、YouTube Data API の 5xx を再試行する

Chat-Ref: CHAT-1223-AUT-01

マージ: 判断待ちで止まる

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-aut を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-aut の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1223-aut を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
朝の報告（mj-logs の actions/morning.md）に出る誤検知をなくし、読み手が本当の異常だけを見られるようにする。あわせて、YouTube Data API の一時的な 5xx の1回で毎朝の /live の取り込みが止まらないようにする。

### 決定（2026-12-23、平野さん）
- データ取得・更新の自動化の改善案20個のうち、1番「朝の報告の誤検知を直す（#790・#659。9/7 の古い実行が所要の異常・初回成功に出る件を含む）」と2番「YouTube の一時エラー（5xx）を再試行する（#699）」を採用する

### 前提（チャット側。平野さんの決定ではない）
事実（2026-12-23 に cloudflare の 183fb8427f と REST で確かめた）:
- #790: `scripts/morning_report.py` の `unreported_logs()` は、`## ` で始まる行をコードブロックの中も含めて集め、最後が `## 報告` かで見る。`scripts/cleanup_logs.py` に、コードブロックの外の行だけを返す `outside_fences()` がある。2026-12-22 23:11 JST の5節にも CHAT-1218-BPR-05・CHAT-1218-BPR-06 が出ている
- 9/7 の実行: 2026-12-22 23:11 JST の3節・4節に check-image-links.yml の run 34120434179・34123040103 が出た。REST では、どちらも開始は 2026-09-07、ジョブ `check` の completed_at も 2026-09-07（開始の約3分後）だが、run の updated_at が 2026-12-21T17:32:49Z・17:49:39Z に動いている。`ended()` と `seconds()` が updated_at を終了時刻とみなすのが原因。`ended()` の `簡略化:` のコメントに、この場合の次の一手（completed_at 相当をジョブから取る）が書いてある。updated_at が動いた理由は未確認（調べなくてよい）
- #659: `last_due()` は今の `workers/scheduler/schedule.json` を過去の日にも当てるので、起動の表の時刻を変えた後、変更前の日を「未実行」と出しうる
- #699: `scripts/fetch_live_channel_raw.py` の `call()` は `scripts/lib/net_retry.py` の `call()` を通すが、`is_transient()` は HTTPError を再試行の対象にしない。`scripts/fetch_youtube_channels.py`・`scripts/fetch_youtube_meta.py` も同じ形で YouTube Data API を呼ぶ
- #790・#659・#699 は open でコメント0件

チャット側の案（同じ目的なら実物に合わせて別の形を選んでよい。選んだ理由をログに書く）:
- 未報告の判定は `outside_fences()` を使う。モジュールをまたぐ import で差し支えがあれば、共通の置き場へ移すより小さい形を選ぶ
- 古い実行: 開始が窓よりずっと前なのに updated_at だけが窓の中にある completed の実行だけ、ジョブの completed_at の最大を終了時刻に使う。ジョブを引く回数を増やしすぎないよう、当たる実行だけに限る。1節（失敗など）も同じ窓の判定を使うので、同じ終了時刻で見る。日をまたいで終わった run-monthly が今までどおり載ることを保つ（#564）
- 起動の表: 予定の時刻が、`schedule.json` のその行を変えたコミットが cloudflare に入る前なら、今の表を当てずに「未実行」と出さない。変更の時刻を取れないときは今のままの判定にする（異常を隠す側に倒さない）。表の別の行を変えただけで、変えていない行の未実行を見落とす形にはしない
- 5xx の再試行: `net_retry` の既定の動き（HTTP の応答は再試行しない）は変えず、YouTube Data API を呼ぶ上の3本だけが 500・502・503・504 を再試行の対象に足せる形にする。回数と待ちは今の `RETRIES`・`WAIT_SECONDS` のまま。4xx（割り当て超過の 403 を含む）は再試行しない。例外の文に API キーを含む URL を出さない今の形を保つ
- 朝の報告の3番目の採用案（入力待ちの件数を出す、#700）は、この指示に含めない
- Actions の WKP 系列が、同じ `scripts/morning_report.py` の6節（使用量）を変える指示（CHAT-1223-WKP-80）を並行して持っている。触る関数は違う見込み（要確認）

## 手順
1. #790・#659・#699 の state と着手中コメント、未マージの work/ ブランチとの重なりを確かめ、着手中のコメントを残す
2. `scripts/morning_report.py` の誤検知3種類を直す。それぞれ、修正前のコードでは落ち、修正後に通るテストを `scripts/tests/test_morning_report.py` に足す。次の「当てない側」もテストにする
   - 本当に `## 報告` が無いログは、コードブロックがあっても「未報告」に出る
   - 前日から日をまたいで終わった実行・窓の中の本当に長い実行は、今までどおり載る
   - 表を変えていない行の未実行は、今までどおり「未実行」に出る
3. YouTube Data API の 5xx の再試行を入れ、`scripts/tests/test_net_retry.py` か各スクリプトのテストに足す: 5xx の後に成功すれば続く／5xx が続けば今までと同じ例外で終わる／4xx は1回で終わる／ほかの読み取り（net_retry の既定）の動きは変わらない
4. 確かめ: 全テストを回す。実データ（REST で取った実行と、mj-logs のログ）で直す前と後の morning.md の1〜5節を手元で作り、消えた行・増えた行を全件、ログに表で書く（mj-logs には push しない）。説明や規則を書いた文書・モジュールの説明が変わった動きと食い違えば直す
5. 自己レビュー（docs/notes/self-review.md）を行い、check-assets を作業ブランチで手動実行して結果を書く。#790・#659・#699 に結果をコメントする（閉じない。本文・ラベルは変えない）。閉じてよいかはマージの可否と一緒に「判断が必要なこと」に書く

## 止まる条件
- 上の「事実」と実物が食い違う。ただし、ほかの項目が独立して進められるときは、食い違った項目だけ外して進め、外したものと理由を報告に書く
- #790・#659・#699 のどれかに他セッションの着手中コメントがある（その項目だけ外して進め、全部にあれば止まる）
- 未マージの work/ ブランチが `scripts/morning_report.py`・`scripts/lib/net_retry.py`・YouTube の3本の同じ関数を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。重なる対象だけ外して進め〈外したものと理由を報告に書く〉、全部が重なるときだけ止まる、#277）
- 差分が、`scripts/morning_report.py`・`scripts/cleanup_logs.py`・`scripts/lib/`・YouTube の3本・`scripts/tests/`・説明の文書（docs/notes/）・docs/logs/・docs/decisions/ の外に及ぶ
- 手順4の比べで、上の誤検知3種類で説明できない行が消える・増える（比べる間に新しく終わった実行によるものは除く）
- 起動の表の直しに、新しいトークン・権限・ワークフローの変更が要る（この項目だけ外し、必要なものを報告に書いて残りを進める）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-AUT-01.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 指示欄の末尾は指示文の最後の行と一致。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）の欠けなし
- 識別子 `AUT`・同じ Chat-Ref: 全ブランチのコミットと `docs/logs/` の履歴に0件（`git fetch --unshallow` の後）
- #790・#659・#699: open・コメント0件。着手中のコメントを残した
- 未マージの work/ ブランチ12本に、`scripts/morning_report.py`・`scripts/lib/net_retry.py`・YouTube の3本を変えたものは無い。`docs/notes/github-actions.md`（work/1103-ryo5）と `docs/notes/static-generation.md`（work/1221-top・work/1222-pfm）は別の箇所。CHAT-1223-WKP-80 のブランチはまだ無かった
- 事実の実物: run 34120434179・34123040103 は、開始 2026-09-07、ジョブ `check` の completed_at 2026-09-07T12:13:35Z・12:42:24Z、run の updated_at 2026-12-21T17:32:49Z・17:49:39Z で、指示文のとおり

### 直した形と選んだ理由

- 未報告（#790）: `unreported_logs()` の見出しを `cleanup_logs.outside_fences()` に通した。`cleanup_logs` は標準ライブラリだけを読み、import で何も動かないので、移さずに import した
- 古い実行: `settle_runs()` を足し、窓の前に始まって updated_at が窓の中にある completed の実行だけ、updated_at をジョブの completed_at の最大に置き換えた写しで1〜4節を見る。`ended()`・`seconds()`・1節の一覧がどれも同じ値を使う。「ずっと前」の時間のしきい値は置かない（窓の境をまたぐ実行は数件で、正しい終了時刻に直しても載り方は変わらないため）。ジョブを引けない・終了時刻が無い実行は今までどおり載せる。元の dict は変えないので status.md・運行表・使用量は変わらない
- 起動の表（#659）: 2節に行が出そうなときだけ `table_versions()` で `schedule.json` の版を git の履歴から読み、予定の時刻に cloudflare にあった版の行を当て直す（`last_due_by_versions()`）。「変更の前なら出さない」だけにせず前の表を当てたのは、変更前の表での本当の未実行を隠さないため
  - cloudflare に入った時刻は git に無いので、版のコミットの時刻と、その版を含まない cloudflare の実行（既に引いてある一覧の `created_at`・`head_sha`）の最後の時刻の遅い方を使う。リポジトリの活動の API なら push の時刻そのものが取れるが、1ページ100件が約1日半分で、続きを引くには応答ヘッダのカーソルが要り `scripts/actions_status.py`（この指示の範囲の外）を変えることになるため使わなかった
  - 新しいトークン・権限・ワークフローの変更は無い。mj-logs の sync-from-mj.yml は全履歴の blobless のクローンの中で動く（実物を読んで確かめた）。履歴を読めない・浅いクローンのときは今の表だけで見る
- 5xx（#699）: `net_retry.call()` に `retry_statuses`（既定は空）を足し、YouTube の3本だけが `SERVER_ERRORS`（500・502・503・504）を渡す。回数・待ちは今のまま。再試行の表示と最後の例外に URL は出ない（テストで確かめた）
- 文書: docs/notes/github-actions.md（morning.md の2節・3節の項）と docs/notes/static-generation.md（再試行の項）を動きに合わせた

### 検証

- 新しいテストを直す前のコード（origin/cloudflare の scripts）で回すと、誤検知3種類と 5xx のテストが落ちる（未報告2・古い実行2・起動の表3・5xx 2）。「当てない側」（変えていない行の未実行、窓の中の長い実行、終了時刻が取れない実行、表の変更の後の未実行、履歴が無いとき、4xx、net_retry の既定）は直す前も通る。日をまたいだ実行のテストは、はじめ所要の期待値がジョブの終了時刻（279分50秒）で直す前は落ちたため、行が載ることだけを見る形にした
- 全テスト: `python3 scripts/run_tests_parallel.py` → `Ran 3846 tests`・`OK`。`node --test scripts/tests/js/*.test.js` → pass 375・fail 0
- 実データの比べ: 2026-12-23 00:45 JST に REST で取った39ワークフロー・1,657件の実行と、mj-logs のログを、直す前と後の `morning_report.write()` に同じ時刻で渡した（使い捨てのスクリプト。飛ばしたページの添え書きは前後とも引いていない）。増えた行は「なし」だけ

| 時刻 | 節 | 消えた行 | 理由 |
|---|---|---|---|
| 2026-12-23 00:45 JST | 3 | 2026-09-07 21:10 check-image-links.yml 所要 151522分17秒（run 34120434179） | 古い実行 |
| 同 | 3 | 2026-09-07 21:39 check-image-links.yml 所要 151510分20秒（run 34123040103） | 古い実行 |
| 同 | 4 | 2026-09-07 21:10 check-image-links.yml（run 34120434179）→「なし」 | 古い実行 |
| 同 | 5 | CHAT-1218-BPR-05.md | #790 |
| 同 | 5 | CHAT-1218-BPR-06.md | #790 |
| 2026-11-03 04:30 JST（#659 の朝の再現） | 2 | 未実行: run-weekly.yml 予定 2026-11-02 03:00 →「なし」 | #659 |

  - 1節は前後で同じ。3節の本当に長い実行2件（regenerate-page.yml 10分00秒・12分35秒）と、5節の実行中のログ2件（CHAT-1222-SLM-01・CHAT-1222-UIX-01）は残った
  - 11/3 の再現は今ある実行・ログを使うため、3〜5節では上の表の12/23 と同じ行（run 2件・BPR 2本）が消えただけで、ほかの差は無い
  - ジョブを引いた実行は 10件 → 12件（増えたのは古い実行の2件）。12/23 は2節に出る行が無く、起動の表の履歴は読まれない。11/3 の再現では読み取りに約1.6秒

### 自己レビュー（サブエージェント）

1回目（32a007dcaa まで）: マージを止める不具合なし、指摘2件・提案2件。

| 指摘 | 扱い |
|---|---|
| updated_at が動いた古い実行が、窓を過ぎた後も3節の中央値の基準に約105日の所要で残り、長い実行を隠しうる（変更前からある。原因は今回の誤検知と同じ） | 直した（6b469ed4ec）。所要が1日以上（`BASE_MAX_SECONDS`）の実行を基準から外す |
| 指示欄に閉じ忘れ・入れ子のコードブロックがあると、後ろの見出しが中とみなされ、未報告のログが隠れる（今回増えた経路） | 直した（6b469ed4ec）。閉じていないログは中の見出しも数える |
| 提案: `git()`・`table_versions()` の使っていない引数 `root` | 直した（6b469ed4ec） |
| 提案: `jobs_of` を `write()` の下の2か所にも使う | 見送り（既存の行は動きが変わらないので触らない） |

直した後: 足したテスト2本は直す前（32a007dcaa）で落ち、直した後に通る。全テスト `Ran 3848 tests`・`OK`。実データの比べ（上の2つの時刻）の1〜5節は 32a007dcaa と同じ。

### 並行の作業との重なり

- 着手後に `work/1222-slm`（CHAT-1222-SLM-01）が `scripts/morning_report.py` の6節の見出し1行を変えた（a0b4cc231b、2026-12-23 00:41 JST）。同じ `render()` の中だが、この指示が変えた2節・3節とは別の箇所で、`git merge-tree` では自動で合わさる
- `docs/notes/github-actions.md` は、morning.md の「2.」の項（この指示）と「6.」の項（SLM-01）が隣り合う行なので衝突する。後からマージする側は、「2.」の項はこの指示の版、「6.」の項は SLM-01 の版を採れば両立する

2回目（6b469ed4ec だけ）: 挙動の指摘なし・提案なし。

### check-assets（作業ブランチで手動実行）

- 32a007dcaa: run 51100214559 success（1分10秒）
- 6b469ed4ec: run 51101241736 success。この後のコミットはログと決定だけ

### マージ（2026-12-23、平野さんの承認）

- origin/cloudflare を2回取り込んだ（衝突なし）。CHAT-1222-SLM-01 はまだ cloudflare に入っておらず、docs/notes/github-actions.md の衝突は起きなかった。後からマージする SLM-01 の側で起きる見込み（解き方は上の「並行の作業との重なり」）
- 1回目の取り込みの後の e9ac9ca547: 全テスト `Ran 3854 tests`・`OK`、JS pass 388・fail 0、check-assets run 51106444239 success
- 全ページの再生成（dry_run、run 51106450975）success。変わったファイル33件は、同じ時刻の cloudflare の再生成（2df2b86aab）の差と同じファイル・行数（終わった予定・新しい日のクイズ）で、この変更による差は無い
- push の範囲: `75ad7ee90a..f7e53e0cb4`。f7e53e0cb4 の check-run「Workers Builds: mj」・ページの再生成は success
- #790・#659・#699 をコメントして閉じた
- 01:19 JST の morning.md には誤検知がまだ出ていたが、マージ前の版（75ad7ee9）で動いた同期の書き出しだった
- マージ後の版で動いた同期（mj 04cc1878）の 01:30 JST の morning.md で、9/7 の実行2件（3節・4節）と CHAT-1218-BPR-05・06（5節）が消え、本当に長い実行2件と実行中のログは残ったことを確かめた
- 続けて CHAT-1222-SLM-01 が cloudflare に入り、docs/notes/github-actions.md に両方の行（「2.」「3.」の項のこの指示の文と、「6.」の項の ubuntu-slim の文）が残っていることを確かめた

## 報告

- 状態: 完了
- ブランチ: work/1223-aut
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1223-AUT-01.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1223-aut
- 確認用URL: なし（ページ・生成物は変えていない）
- マージ: 済（f7e53e0cb4）
- issue: #790・#659・#699（クローズ）
- 判断が必要なこと: なし
- 未確認の項目:
  - YouTube Data API の本物の 5xx での再試行（起きた朝の run-daily のログに「再試行 1/2: YouTube Data API …」が出る）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 52785d34）: https://github.com/retroeater/mj-logs/tree/main/guide/52785d34

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/52785d34/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/52785d34/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/52785d34/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/52785d34/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/52785d34/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/52785d34/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/52785d34.md
