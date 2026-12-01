# CHAT-1201-WHD-01

- 着手日時: 2026-12-01（UTC）
- 対象issue: #545
- ブランチ: work/1201-whd
- 着手時HEAD: 3f9ebd3（origin/cloudflare。初めの fetch では 436b4d0 で、`--unshallow` の fetch で進んだ先から作った）

## 指示

【Claude作成】Claude Code 向け指示：帰り道の新しい回チェックを切り出し、毎朝の運行（run-daily）に1ジョブとして足す Chat-Ref: CHAT-1201-WHD-01 マージ: 承認済み（チャットで。下の「止まる条件」をすべて満たさないときは止まる） 貼る時機: CHAT-1201-WHN-04 の完了または判断待ちの後（手順2の見込みに、その取り込みの結果を使う） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1201-whd の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1201-whd を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1201-whd origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確かめ、一致しなければ作業せず報告する。続けて CHAT-1201-WHN-04 のログの `## 報告` を読み、状態が完了または判断待ちでなければ何もせず止まる。

目的
帰り道の新しい回の知らせ（常設 issue #545）は、今は週次の再生成（run-weekly → fetch-youtube.yml → regenerate-page.yml の `all`）の最後でだけ出る。知らせまで最長1週間かかるので、知らせを出す部分だけを切り出して毎朝の運行で回す。Actions の使用量（#298）の増加は1日1分以内に抑える。
決定（2026-12-01、平野さん）

* 新しい回チェックを毎日にする。重い処理（YouTube の情報の取得・全ページの再生成）は毎日にせず、チェックだけを切り出して毎朝の運行（run-daily）に1ジョブ足す形を採る（2026-11-30 の「1日1分以内なら日次にする」による）
* マージは条件付きで承認（条件は下の「止まる条件」。1つでも満たさなければ止まる）

前提（チャット側。平野さんの決定ではない）

* 今の仕組み（docs/notes/video-wayhome.md「新しい回を追加する手順」で読んだもの）: `regenerate-page.yml` の「帰り道の取り込みを調べる」（`scripts/check_wayhome.py`）が、/live の層1 `data/live_channel_raw.jsonl` の題名と帰り道タブを突き合わせ、#545 にコメントする。前回の状態はコメントの末尾の `<!-- wayhome-state: … -->`、知らせは前回と変わったときだけ。知らせの種類は「新しい回」（成功）・「シートにあって YouTube の情報が無い回」（失敗）・「YouTube で見られなくなった回」（成功）の3つ（要確認。実物で確かめ、食い違えば止まる）
* 層1は毎朝の運行の `live`（update-live-channel）で更新されるので、毎朝の新しいジョブは `live` の後に `needs` で置き、`!cancelled()` で動かす案（チャット側の案。実物の並びに合わせて変えてよい）
* 毎日回すのは「新しい回」の知らせだけにする案。残り2種類は YouTube の情報（`data/youtube_meta.json`）に依るので、毎日回すと「シートに貼った後、次の週次まで毎朝失敗する」ことになる。この2種類は今までどおり週次の再生成に残す（チャット側の案）。前回の状態の注記を週次と毎朝で共有するときに、知らせの重複・取りこぼしが起きないことを確かめる。今の作りのままではできない場合は、作らずに案を並べて止まる
* 新しいジョブは YouTube の情報の取得・Pillow・再生成・コミットをしない。要るのはチェックアウト・Python・帰り道タブの読み取り（Secret `SHEETS_READER_SA_KEY`）・issue への書き込み（`issues: write`）だけの見込み（要確認）
* 呼ばれ方（チャット側が docs/notes/github-actions.md で読んだもの。`git grep` で洗い直してログに表で書く）: run-daily.yml は毎日 04:00 JST に Worker `mj-scheduler` から（入力 `scheduled`）と手動（書かない道筋）。手動実行の run-daily では、新しいジョブも書かない道筋（issue に書かず、書くはずの本文を実行サマリに出す）にする。Secret と権限は docs/notes/github-actions.md の呼び出しの表の手順（上の段の `secrets:`・`permissions` まで足す）に従う
* 使用量: 請求はジョブごとに分単位へ切り上げなので、ジョブの所要時間が60秒以内なら1日1分（月に約30分）の見込み。#298 の数え方と食い違えば、実物の数え方で書く
* 差分に入れてよいファイル: 新しいワークフロー（またはジョブ）、run-daily.yml、regenerate-page.yml（週次の知らせを3種類から2種類へ減らす分）、`scripts/check_wayhome.py`・そのテスト、docs/notes/github-actions.md・docs/notes/video-wayhome.md、docs/decisions/（wayhome.md・automation.md など分野のファイル）、docs/logs/。運行表（mj-logs の actions/index.html）は同期で起こし直されるので触らない（要確認）

手順

1. #545 と、論点の open issue（「帰り道」「check_wayhome」「#545」「run-daily」で検索。クローズ済みも見る）を確かめ、同じ論点で着手中のものがあれば止まる。上の「前提」の今の仕組み・呼ばれ方を実物（ワークフロー・`check_wayhome.py` の関数名と行番号）で確かめ、表でログに書く。食い違えば止まる
2. 「前提」の案で作る。テストは既存の置き場所に足し（毎日の知らせが「新しい回」だけであること、週次が残り2種類を出すこと、状態の注記を共有して重複・取りこぼしが無いことを含める）、全部通す。新しいジョブを作業ブランチで書かない道筋で手動実行し、ジョブの所要時間（開始〜終了の秒）・書くはずの本文・判定をログに書く。同じ手動実行をもう1回行い、2回の秒を両方書く。見込みは、CHAT-1201-WHN-04 で bD_I1lc9uZE が取り込まれていれば「新しい回なし（書かない）」、取り込まれていなければ「bD_I1lc9uZE の1件（前回の知らせと同じなので書かない）」
3. 止まる条件に当たらなければ cloudflare へマージする。docs/notes/github-actions.md（run-daily の並び・新しいジョブの項）・docs/notes/video-wayhome.md（「新しい回を追加する手順」の 1. の「週次の再生成が知らせる」を毎朝に）・docs/decisions/ を直す。今の内容を読んでから直し、同じ趣旨の記述は置き換え・拡張してよい（処理を報告に書く）。矛盾してどちらが正か判断が要るときは止まる

スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる。
止まる条件

* 前提（今の仕組み・呼ばれ方・知らせの3種類）が実物と食い違う、または同じ論点の issue・他セッションの着手中コメントがある
* 前回の状態の注記を週次と毎朝で共有すると、知らせの重複・取りこぼしが起きる（作らずに案を並べて止まる）
* テストが1件でも通らない
* 手動実行2回のどちらかで、新しいジョブの所要時間が60秒を超えた（ジョブの手順ごとの秒を書いて止まる。マージしない）
* 書かない道筋の手動実行で、issue への書き込み・コミット・push のどれかが起きた、または書くはずの本文が手順2の見込みと違う
* 外の API の一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない
* 未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare` の一覧で確かめる）が run-daily.yml・regenerate-page.yml・`scripts/check_wayhome.py` の同じジョブ・同じ関数を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く）。docs の衝突で、両方の変更が両立するもの（追記どうし・隣り合う行）は両方を残して解いてよい（解いた後の該当箇所をログに引用する）。それ以外の衝突は解かずに止まる
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。翌朝（マージ後の最初の run-daily）の新しいジョブの結果は確かめなくてよい（チャット側が mj-logs の actions/status.md で見る）。報告に、新しいジョブの名前・run-daily でのジョブ名・手動実行2回の秒・使用量の見込み（1日あたり・月あたりの分）を書く
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1201-WHD-01.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認（2026-12-01 00:0x UTC）

- 識別子: `git log --all -E --grep 'CHAT-[0-9]{4}-WHD-'`・`docs/logs/CHAT-*-WHD-*.md` の履歴ともに0件。`work/1201-whd` はローカル・リモートとも無し → `git checkout -b work/1201-whd origin/cloudflare`
- 雛形の行: Chat-Ref・マージ・貼る時機・共通手順の4行とも有る（指示文の冒頭の1段落にまとまって貼られている）
- 手順0: 指示欄の末尾は指示文の最後の行「不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。」と一致。CHAT-1201-WHN-04 の `## 報告` の状態は「完了」（bD_I1lc9uZE は取り込み済み。#545 の最後の bot のコメント〈2026-12-01T00:03Z、run 46541405752〉の注記は `{"missing_json": [], "new": [], "unavailable": []}`）→ 手順2の見込みは「新しい回なし（書かない）」
- #545: open（ラベル 種類: 常設・分野: 自動化・対象: video_wayhome）。着手中のコメントを書いた（issuecomment-7296028260）
- 同じ論点の issue: `is:issue` で「帰り道」「check_wayhome」「"#545"」「run-daily」を検索（クローズ済みを含む）。新しい回のチェックを毎日にする論点のものは無し。近い論点の #298（使用量）・#564（Actions の整理）・#699（run-daily の live の HTTP 500）・#572 の最後のコメントに、この論点の着手中は無し
- 未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare`）で触るファイルが重なるもの: work/1101-prp-pub（regenerate-page.yml のサイトマップの確認の行・github-actions.md）、work/1103-ryo5（github-actions.md）、work/1115-rsc-autowrite（run-daily.yml の冒頭のコメントの sokuho の行・saikyo の needs・sokuho の権限、automation.md）。いずれも別のジョブ・別の箇所なので止まらない（同じジョブ・同じ関数の変更は無し）。この作業は cloudflare に入れるだけなので、取り込みの衝突は起きない

### 前提と実物の照合（origin/cloudflare 3f9ebd3）

| 前提 | 実物 | 一致 |
|---|---|---|
| regenerate-page.yml の「帰り道の取り込みを調べる」が check_wayhome.py を呼ぶ | regenerate-page.yml 374〜381行のステップ `wayhome_check`（`python3 scripts/check_wayhome.py --prev /tmp/wayhome_prev.md --out-dir /tmp/wayhome`）。前の 352行「帰り道の前回の知らせを読む」・後の 383行「帰り道の知らせを書く」・407行「帰り道の取り込みの失敗を報告」 | 一致 |
| 層1 `data/live_channel_raw.jsonl` の題名と帰り道タブを突き合わせる | check_wayhome.py の `LAYER1_PATH`（30行）、`main`（94行〜）が `intake.new_episodes(intake.latest_layer1(...), sheet_ids)`。題名の語は wayhome_intake.py の `is_wayhome_title`（67行）・`new_episodes`（71行） | 一致 |
| 前回の状態はコメント末尾の `<!-- wayhome-state: … -->`、変わったときだけ知らせる | wayhome_intake.py の `STATE_MARK`（43行）・`read_state`（120行）・`state_marker`（131行）・`should_notify`（140行、3種類のどれかが違えば）。check_wayhome.py 116行 `notify = should_notify(...) or not previous` | 一致 |
| 知らせは3種類。新しい回=成功、YouTube の情報が無い回=失敗、見られなくなった回=成功 | `STATE_KEYS = ("new", "missing_json", "unavailable")`（23行）。`should_fail`（135行）は `missing_json` だけ真 | 一致 |
| 層1は run-daily の `live`（update-live-channel）が更新 | update-live-channel.yml の「層1」（191〜241行）が `data/live_channel_raw.jsonl` をコミットし `HEAD:$GITHUB_REF_NAME` へ push | 一致 |
| 要るのはチェックアウト・Python・帰り道タブの読み取り（`SHEETS_READER_SA_KEY`）・`issues: write` | check_wayhome.py は `lib.sheets`（Sheets API、`SHEETS_READER_SA_KEY`）で帰り道タブを読み、新しい回があるときだけ「プロ」シートの名前（`sns.fetch_pros`）と見出しを読む。YouTube の情報は `data/youtube_meta.json`（リポジトリのファイル）を読むだけで、毎朝の種類には要らない | 一致（読み取りは帰り道タブ・プロのシート。書き込みは無し） |

呼ばれ方（`git grep -n 'run-daily.yml'`、`workers/scheduler/schedule.json`）:

| 呼ぶ側 | 契機 | 入力 | 新しいジョブの動き |
|---|---|---|---|
| Worker `mj-scheduler`（`workers/scheduler/schedule.json` の1行目 `run-daily.yml` 04:00） | 毎日 04:00 JST | `scheduled: true` | issue に書く（前回と変わったときだけ） |
| 手動実行（`workflow_dispatch`、`scheduled` なし） | 人 | なし | 書かない（`dry_run` 真。本文は実行サマリ） |
| 新しい `check-wayhome.yml` の手動実行 | 人 | `dry_run`（既定真） | 既定は書かない |

run-daily.yml を呼ぶワークフローはほかに無い（`.github/workflows/` で `uses: ./.github/workflows/run-daily.yml` は0件。テスト・morning_report.py・actions_dashboard.py は読むだけ）。

### 状態の注記の共有の検討

- 毎朝（`--scope daily`）は `new` だけ、週次（`--scope weekly`）は `missing_json`・`unavailable` だけを計算して前回と比べる。注記には、自分の種類は今の値、ほかの種類は前回の注記の値をそのまま書き写す（`merge_state`）。
  失敗の判定（`should_fail`）は自分の種類だけで行う（毎朝は前回の `missing_json` を写しても失敗にしない）
- 重複: 相手の種類は比べないので、相手の知らせを繰り返さない。自分の種類は自分の前回の値（相手が書き写したものを含む）と比べるので、同じものを2度知らせない
- 取りこぼし: 自分の種類の値は、相手のコメントでも前回の値のまま残るので、変わったら必ず知らせる
- 残る隙: 毎朝（04:00 JST）と週次（月曜 03:00 JST の run-weekly）が同時に読み書きすると、後に書いた側が相手の値を前回のまま戻し、相手の次の回で同じ知らせがもう一度出る（取りこぼしは起きない）。1時間ずれているので `簡略化:` のコメントに残した（`wayhome_intake.merge_state`）
- 旧形式（3種類を全部持つ注記）はそのまま読める。今の注記は全部空なので、マージ後の初回は毎朝・週次とも書かない見込み

### 実装（ace03111c）

- `scripts/check_wayhome.py`: `--scope daily|weekly`（必須）。daily は `youtube_meta.json` を読まない。題を「（日付 の毎朝の確かめ）」と「（日付 の再生成）」で分ける。層1を読んだファイルを閉じる形に直した（`read_text().splitlines()`。テストで ResourceWarning が出たため）。issue を作るときの本文（`ISSUE_BODY`）に毎朝の知らせを書いた（#545 の今の本文は変えていない）
- `scripts/lib/wayhome_intake.py`: `should_notify` に `keys`（既定は3種類、今までどおり）、`merge_state` を新設
- `.github/workflows/check-wayhome.yml`（新規）: workflow_call と手動（`dry_run` 既定真）。checkout（`ref: github.ref`、`live` の後の層1を見るため）→ resolve-mode → setup-python（`google-auth requests`、テストは回さない）→ upsert-issue `read`（marker `<!-- wayhome-state:`）→ `check_wayhome.py --scope daily` → 変わったときだけ upsert-issue `notice`（dry-run は実行サマリ）。`timeout-minutes: 5`、権限 `contents: read`・`issues: write`
- `.github/workflows/run-daily.yml`: ジョブ `wayhome`（`needs: live`、`if: !cancelled()`、`dry_run: !inputs.scheduled`、Secret `SHEETS_READER_SA_KEY`）。`logs` の needs に足した。冒頭のコメントに1行
- `.github/workflows/regenerate-page.yml`: 呼び出しに `--scope weekly` とコメント1行
- テスト `scripts/tests/test_wayhome_intake.py` の `ScopeTest`（4件）: 毎朝は新しい回だけ・週次は2種類だけ・毎朝と週次を交互に9回動かして重複・取りこぼし・誤った失敗が無いこと・毎朝は youtube_meta.json を読まないこと
- docs: `docs/notes/github-actions.md`（一覧の表に行・fetch-youtube の行・run-daily の行と並び・権限の表・入れ子の説明）、`docs/notes/video-wayhome.md`（「新しい回を追加する手順」の 1.、知らせの表に「出す実行」の列、仕組み）。同じ趣旨の記述は置き換え・拡張した（追記で二重にしていない）

### テスト

- `python3 -m unittest discover -s scripts/tests`: 2406件 OK（docs の表の行を足す前は `test_workflows_table` が1件失敗 → 表に `check-wayhome.yml` の行を足して OK）
- 修正前のコードで新しいテストが通らないこと: origin の HEAD（実装前）の `scripts/` に新しいテストだけを置いて回すと `ScopeTest` の4件が ERROR（`--scope` が無い）
- push の「公開対象の検査」: ace03111c success。一時のコミット ba486d94c は failure（`test_morning_report` の2件が run-daily のジョブ〈live・xcyber〉を読むため。一時の変更による想定内）。戻した 9394d24a9 は success

### 作業ブランチでの手動実行（書かない道筋）

新しいワークフローは既定ブランチに無いので直接の手動実行は 404 になる（docs/notes/github-actions.md「ワークフローを変更したとき」）。run-daily.yml を作業ブランチで手動実行すると、ほかの本（saikyo の再生成のコミット、道場部の Claude API、シートの読み取り）も動くため、
一時のコミット ba486d94c で run-daily のジョブを `wayhome` だけにし（`needs`・`if` を外しただけで、ジョブの中身は同じ）、`POST .../workflows/run-daily.yml/dispatches`（ref work/1201-whd、`scheduled` なし）で2回起動し、9394d24a9 で戻した（ace03111c と同じ木）。
起動の前に、実行中・待ちの実行が無いことを `actions/runs?status=in_progress|queued` で確かめた（0件）。

| 回 | run | ジョブ `wayhome / check` | 所要（開始〜終了） | 手順ごと（秒） | 判定 |
|---|---|---|---|---|---|
| 1 | 46543871410 | success | 24秒（00:16:50〜00:17:14Z） | checkout 5・resolve-mode 0・Python 3・前回の知らせを読む 10・調べる 2・書く skipped | 新しい回 0件 / 知らせる: False / 失敗にする: False |
| 2 | 46543987695 | success | 25秒（00:17:40〜00:18:05Z） | checkout 4・resolve-mode 0・Python 4・前回の知らせを読む 10・調べる 2・書く skipped | 同上 |

- 2回とも `event: workflow_dispatch / scheduled: false / apply: false`、`#545(open) を読んだ`、Sheets API の呼び出し 3回（spreadsheets.get 1・values.get 2）、429 なし
- 書くはずの本文: なし（知らせない。見込み「新しい回なし（書かない）」と一致）。組み立てた本文（ログに出たもの）は次のとおり（注記の波括弧は GitHub のログのマスクで `***` に見える）:

  ```
  帰り道の取り込み（2026-12-01 の毎朝の確かめ）

  知らせることはありません（前回の知らせから変わったため、今の状態を記録します）。

  ---
  _[実行ログ](https://github.com/retroeater/mj/actions/runs/46543871410)。関連: #194_
  <!-- wayhome-state: {"missing_json": [], "new": [], "unavailable": []} -->
  ```
- 書き込みの有無: #545 のコメント数は 17（着手前の16＋この指示の着手中1）のまま、最後のコメントは 2026-12-01T00:10:57Z（着手中）。2回の実行の後、作業ブランチの先頭は ba486d94c のまま（実行によるコミット・push なし）
- 使用量: 課金はジョブごとに1分へ切り上げ（#298 の数え方、docs/notes/github-actions.md「Actions の使用量」）。24〜25秒なので 1日1分・月に約30分（31日の月は31分）の見込み。「前回の知らせを読む」の10秒は issue の全件の取得（upsert-issue の題での探し方）

### 作業中の誤り（解決済み）

- 一時のコミットを戻すとき、`git revert --no-edit -q` が何も出さずに働かず、続けた `git commit --amend` が未 push の手元で一時のコミットを書き換えた（push は non-fast-forward で拒否され、リモートは無事）。`git reset --soft origin/work/1201-whd` で手元をリモートに合わせ、run-daily.yml を ace03111c の版に戻すコミット 9394d24a9 を作って push した
- 一時のコミット ba486d94c のメッセージは `git commit -am` の `-m` で渡した（文中に `$`・バッククォートは無く、内容は意図どおり）。以降は `-F - <<'EOF'` で渡した

### 自己レビュー（docs/notes/self-review.md）

1回目（新しい文脈のサブエージェント、差分 `origin/cloudflare...9394d24a9`。テスト 2406件 OK を確かめたうえで要修正なし）:

| 指摘 | 扱い |
|---|---|
| 提案: 初回（注記なし）と旧形式の注記のテストが無い | 直した（fb2143e28、`test_first_run_records_state`・`test_old_marker`） |
| 提案: 毎朝（upsert-issue `read`、閉じた常設も選ぶ）と週次（github-script、open だけ）で issue の選び方が違い、#545 が閉じられると注記の共有が分かれる | 意図どおり（#545 は「閉じずに使い続ける」常設。週次の道筋を書き換えると差分が増えるため寄せない） |
| 提案: static-generation.md の check_wayhome.py の説明が「週次の再生成が呼び」のまま | 直した（fb2143e28） |
| 提案: wayhome_intake.py の docstring が週次だけ | 直した（fb2143e28） |
| 提案: ISSUE_BODY の「毎週は知らせない」。#545 の今の本文は週次だけの説明のまま | 文言は直した（fb2143e28、「次の日からは知らせない」）。#545 の本文は変えていない（差分の範囲外。#545 にコメントで移した） |
| 提案: regenerate-page.yml のコメントの文が分断 | 直した（fb2143e28、行の並べ替え） |
| 提案: check-wayhome.yml の実行サマリの囲み ``` が貼る1行の ``` で切れる | 直した（fb2143e28、`~~~~`。手動実行2回はこの前の版。変わったのは echo の文字だけ） |
| 提案: 週次のコメントに未登録の新しい回が出ない | 意図どおり（決定: 毎日の知らせは新しい回、週次は残り2種類） |
| 未確認: 60秒以内の実測 | 実測済み（上の表、24秒・25秒。レビューの時点ではログに未記入だった） |
| 提案: テストのクラス間の空行 | 直した（fb2143e28） |
| 提案: github-actions.md の「2026-12-02 の朝から」はマージの日に依る | 意図どおり（今日マージする） |

2回目（fb2143e28 の差分だけ。テスト 2408件 OK）:

| 指摘 | 扱い |
|---|---|
| 要修正: static-generation.md の行で4種類（やめた「決勝動画IDが空の回」を含む）と「残りの2種類」が食い違う | 直した（docs のみ、9e9b91b84） |
| 提案: `test_first_run_records_state` の docstring「記録する」は、issue が無いとき upsert-issue `notice` が作るだけでコメントしないので、実際の記録は次の実行 | 見送り（2回目の後にコードを直すとマージできなくなるため。#545 は常にあるので今の運用では起きない。#545 にコメントで移した） |
| 提案: `test_old_marker` で empty_final を落とすことを assert していない | 見送り（同上。`merge_state` が STATE_KEYS だけで組むので落ちる。#545 にコメントで移した） |
| 提案: 別の新しい回が出た日は、放っておいた帰り道でない動画も一覧に再び載る | 意図どおり（前の文言「毎週は知らせない」と同じ動き） |

### cloudflare の取り込み

マージの前に `git fetch` で origin/cloudflare が進んでいた（他セッションの docs・再生成）。`git merge origin/cloudflare` は衝突なし（30e84793a。重なったのは github-actions.md の別の行だけ）。取り込み後のテスト 2408件 OK。

### 決定の記録

docs/decisions/wayhome.md に 2026-12-01（CHAT-1201-WHD-01）を足した。

### マージ

- `git push origin work/1201-whd:cloudflare` の出力: `0eb4b2167b..0dcd8e545d  work/1201-whd -> cloudflare`（直前に再 fetch し、`git merge-base --is-ancestor origin/cloudflare HEAD` が真）
- #545 に完了のコメント（issuecomment-7296323162。#545 の本文が週次だけの説明のままの件・issue が無いときの初回の件・見送ったテストの直し2つを移した）

## 報告

- 状態: 完了
- ブランチ: work/1201-whd
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1201-WHD-01.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1201-whd
- 確認用URL: なし（ページは変えていない。ワークフロー・スクリプト・docs のみ）
- マージ: 済（0dcd8e545）
- issue: #545（着手中・完了のコメント。本文は変えていない）
- 判断が必要なこと: なし（#545 に移した）
- 未確認の項目: マージ後の最初の run-daily（2026-12-02 04:00 JST）のジョブ `wayhome / check` の結果（チャット側が mj-logs の actions/status.md で見る）。最初の週次（2026-12-07 月曜 03:00 JST の run-weekly）の `--scope weekly` の動き。run-daily 全体（ほかの本と並べた形）での手動実行はしていない（ジョブの中身は手動実行の版と同じで、`needs`・`if` と `logs` の needs だけが違う。YAML の解析と needs の参照はローカルで確かめた）
- エラー: なし

新しいジョブ: `check-wayhome.yml`（run-daily のジョブ名 `wayhome`、実行の中のジョブ名 `wayhome / check`）。手動実行2回の所要は 24秒・25秒。使用量の見込みは1日1分・月に約30分（ジョブごとの1分への切り上げ、#298 の数え方）。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 74107e1a）: https://github.com/retroeater/mj-logs/tree/main/guide/74107e1a

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/74107e1a/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/74107e1a/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/74107e1a/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/74107e1a/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/74107e1a/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/74107e1a/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/3f9ebd3e.md
