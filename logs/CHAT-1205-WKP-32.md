# CHAT-1205-WKP-32

- 着手日時: 2026-12-05
- 対象issue: #564
- ブランチ: work/1205-wkp
- 着手時HEAD: 5770db691

## 指示

【Claude作成】Claude Code 向け指示：働かなくなった github.event_name の 'schedule' の分岐（SCHEDULE_EVENT を含む）を片付ける
Chat-Ref: CHAT-1205-WKP-32
マージ: 承認済み（チャットで。下の「止まる条件」をすべて満たしたときだけ。2026-12-05 に平野さんがこの条件でのマージを単独の問いで認めた）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1205-wkp の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1205-wkp を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1205-wkp origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
予約の実行は Worker（mj-scheduler）からの workflow_dispatch（入力 `scheduled`）になり、ワークフローの `schedule` の契機はすべて外した（#504・#564）。`github.event_name` が `schedule` であることを見る分岐は、もう真にならない。動きを変えずにそれを片付ける（#564 の残り「働かない schedule の分岐の残りの片付け」。PRP・PCR-06 のブランチとの重なりを待っていたが、2026-12-05 に両方マージ済みで重なりは無くなった）。

### 決定（2026-12-05、平野さん）
- この片付けに今日着手する
- 下の「止まる条件」をすべて満たしたら、Code が cloudflare へマージしてよい

### 前提（チャット側。平野さんの決定ではない）
- 2026-12-05 に cloudflare で読んだ箇所（行番号は動いていれば実物に従う）:
  - .github/workflows/check-image-links.yml 183行: ジョブ saikyo の `if: ${{ github.event_name != 'schedule' }}`（今はいつも真）
  - .github/workflows/regenerate-page.yml 34行: コメント「github.event_name・github.ref は呼んだ側のもの(schedule・workflow_dispatch と実行ブランチ)」
  - scripts/sync_live_calendar.py 31行 `SCHEDULE_EVENT = "schedule"`、78〜92行 `delete_limit(value, event_name)`（`event_name == SCHEDULE_EVENT` なら入力を見ず MAX_DELETES）、156行で `GITHUB_EVENT_NAME` を渡す。テストは scripts/tests/test_sync_live_calendar.py（要確認: SCHEDULE_EVENT・schedule の場合のテストの有無）
  - sync-yotei.yml の入力 `calendar_max_delete` は既定が空（28〜32行）。空なら MAX_DELETES なので、Worker からの予約の起動で入力が渡らない限り、分岐を外しても毎朝の上限は今と同じ（2026-10-03 の決定「毎朝はいつも既定の上限」は保たれる）。予約の起動の経路（Worker の schedule.json・run-daily など呼ぶ側）が calendar_max_delete を渡していないことは（要確認）
- 範囲は「外す仕組み（`github.event_name` の `'schedule'` を見る分岐と `SCHEDULE_EVENT`）を参照する箇所すべて（ワークフロー・部品・スクリプト・テスト・文書。CLAUDE.md・docs/handover.md を含む）」。docs/decisions・docs/logs・handover-archive の過去の行は直さない。scripts/morning_report.py の `SCHEDULED_EVENTS` など、実行の種類を数える側で `schedule` を挙げているものは、過去の実行を読むため残してよい（外すかは実物を読んで判断し、理由をログに書く）
- `delete_limit` は引数 `event_name` を外して入力だけを見る形を案とする（実物に合わせて変えてよい）。決定の記録先は docs/decisions/automation.md（要確認）

## 手順
1. 同じ論点の open issue を検索し（クローズ済みも含めて確認）、#564 以外にあれば止まって報告する。`git branch -r --no-merged origin/cloudflare` の各ブランチと cloudflare の差に、手順2で変えるファイルがあるかを見てログに書く。`git grep -n -E "event_name[^\n]*schedule|'schedule'|\"schedule\"|SCHEDULE_EVENT"`（リポジトリ全体。docs/decisions・docs/logs・handover-archive の過去の行は除く）の結果を全件の表（ファイル・行・中身・処理〈外す／直す／残す と理由〉）でログに書く。上の「前提」の行と、予約の起動の経路が calendar_max_delete を渡していないことを実物と突き合わせ、違えば実物に従ってログに書く
2. 表の「外す・直す」を直す（check-image-links の saikyo の if を外す、regenerate-page.yml のコメントを今の契機〈workflow_dispatch・workflow_call・push〉に合わせる、`SCHEDULE_EVENT` と分岐を外してテストを合わせる、文書を直す）。全部のテストを回す。docs/notes/github-actions.md「ワークフローを変更したとき」を読み、作業ブランチで check-image-links を `dry_run=true` で手動実行して success を確かめる（run の URL とジョブごとの結論をログに書く。saikyo ジョブが動いたことも）。決定を docs/decisions/automation.md に記録する
3. 止まる条件を満たしたらマージし、#564 にこの残りが済んだことを短くコメントする（本文・状態・ラベルは変えない）

## 止まる条件
- 差分に、手順1の表の「外す・直す」の箇所とそのテスト・docs/decisions/automation.md・このログ以外が入った
- 手順1で、今も真になりうる schedule の分岐（`on: schedule` が残るワークフローや、外すと動きが変わる箇所）が見つかった。予約の起動の経路が calendar_max_delete を渡していた
- テストが1件でも落ちる（自分の変更で落ちると分かっているテストは直してよい）
- check-image-links の手動実行が success でない（一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない）
- 未マージの work/ ブランチが手順2で変えるファイルの同じ行・関数を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1205-WKP-32.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 指示欄の末尾は指示文の最後の行（「この行が指示文の最後の行です。」）と一致
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）の欠け: なし
- 同じ Chat-Ref のコミット: なし。#564 は open
- 作業ブランチ: origin/work/1205-wkp もローカルも origin/cloudflare の祖先（マージ済み）なので、`git merge --ff-only origin/cloudflare` で 5770db691 に進めた
- 0章ゲート: #564 の残り（働かない schedule の分岐）と指示は合う。CLAUDE.md・handover.md は変えない

### 手順1

- 同じ論点の issue（`search/issues` で「SCHEDULE_EVENT」「schedule 分岐 片付け」「event_name schedule」、closed を含む）: 片付けを扱うのは #564 だけ。#514・#641・#504・#505 が語で当たったが、分岐の片付けの issue ではない
- 未マージの work/ ブランチで、変えるファイル（check-image-links.yml・regenerate-page.yml・sync_live_calendar.py・test_sync_live_calendar.py・docs/decisions/automation.md）を変えているもの: origin/work/1115-rsc-autowrite が docs/decisions/automation.md の末尾に CHAT-1115-RSC-31 の節を足している（最後のコミット 2026-12-01）。この指示も末尾に別の節を足すので、同じ節ではない。ほかは無し
- `on: schedule`（`cron:`）が残るワークフロー: 無し（`git grep -n -E "^\s*schedule:|- cron:" .github/` は .github/dependabot.yml の `schedule:`〈Dependabot の更新の間隔で、ワークフローの契機ではない〉だけ）

`git grep -n -E "event_name[^\n]*schedule|'schedule'|\"schedule\"|SCHEDULE_EVENT" -- . ':!docs/logs' ':!docs/decisions' ':!docs/notes/handover-archive-2026.md'` の全件:

| ファイル | 行 | 中身 | 処理と理由 |
|---|---|---|---|
| .github/workflows/check-image-links.yml | 183 | ジョブ saikyo の `if: ${{ github.event_name != 'schedule' }}` | 外す（いつも真。手動では workflow_dispatch、run-daily の `images` から呼ばれても呼ぶ側の workflow_dispatch） |
| .github/workflows/regenerate-page.yml | 34 | コメント「github.event_name・github.ref は呼んだ側のもの(schedule・workflow_dispatch と実行ブランチ)」 | 直す。呼ぶ側（fetch-youtube・regenerate-saikyo・run-daily・update-live-channel・update-sns-book）の `on:` はどれも workflow_dispatch と workflow_call だけで、event_name は最上位の workflow_dispatch になる |
| scripts/actions_dashboard.py | 29 | `PLAIN_TRIGGERS = {'workflow_dispatch', 'workflow_call', 'schedule'}` | 残す。ワークフローのファイルの `on:` の鍵を流れ図で「push・イベント」に分けないための一覧で、event_name の分岐ではない。schedule が無くなっても害は無い |
| scripts/actions_dashboard.py | 167 | `out.add((f'cron {expr}', file, 'schedule'))` | 残す。ファイルの cron を読む部分で、cron が無ければ動かない（流れ図の辺の種類の名前） |
| scripts/morning_report.py | 34・223 | `SCHEDULED_EVENTS = {'schedule', 'workflow_dispatch'}`、`is_scheduled` の `run.get('event') == 'schedule'` | 残す。実行の一覧（過去の実行）の種類を読む側（指示の前提のとおり） |
| scripts/sync_live_calendar.py | 31・82・156 | `SCHEDULE_EVENT = "schedule"`、`delete_limit(value, event_name)` の `event_name == SCHEDULE_EVENT`、`GITHUB_EVENT_NAME` を渡す呼び出し | 外す（下の「予約の起動の経路」のとおり動きは変わらない）。`os` は `GITHUB_EVENT_NAME` を読むためだけに使っていたので import も外す |
| scripts/tests/test_actions_dashboard.py | 112 | cron の辺の種類 `'schedule'` | 残す（actions_dashboard.py の 167 のテスト） |
| scripts/tests/test_actions_status.py | 23・50・93 | 実行のデータ・書き出しの契機に `'schedule'` | 残す。過去の実行の形のテストの値で、分岐ではない |
| scripts/tests/test_check_sheets_reader.py | 136 | `for trigger in ("schedule", "push", "workflow_call", "pull_request")`（手動だけのワークフローであることの確かめ） | 残す。schedule の契機が無いことを確かめる側 |
| scripts/tests/test_morning_report.py | 302 | `is_scheduled(run(event='schedule'))` | 残す（morning_report.py の 223 のテスト） |
| scripts/tests/test_sync_live_calendar.py | 117 | `test_schedule_ignores_input` | 外す（分岐が無くなる）。ほかの `delete_limit` のテストは引数を1つに直す |
| workers/ask/src/schedule.mjs | 6 | `SCHEDULE = 'schedule'` | 残す。質問欄の Worker の問いの種類（予定）の名前で、Actions と無関係 |
| workers/scheduler/test/scheduler.test.mjs | 135 | schedule の契機の実行は予約の起動に数えない | 残す。過去の実行を読む側のテスト |

- 文書（docs/notes・CLAUDE.md・docs/handover.md）: 外す分岐を前提にした記述は無い。docs/notes/yotei-sheet.md 124〜125 は「毎朝の実行では使わない（Worker の起動〈`scheduled`〉ではワークフローが空の値を渡して既定に戻す）」で、すでに今の形
- 前提の行番号（check-image-links 183、regenerate-page 34、sync_live_calendar 31・78〜92・156、sync-yotei の入力 28〜32）は実物と一致。test_sync_live_calendar.py には schedule の場合のテスト（`test_schedule_ignores_input`）があった

### 予約の起動の経路と calendar_max_delete

- run-daily.yml のジョブ `live` は update-live-channel.yml を `apply`・`scheduled` だけで呼ぶ。update-live-channel.yml の `calendar_max_delete` は workflow_dispatch の入力だけに宣言（既定 30）で、workflow_call には無い。呼ばれたときは `format('{0}', inputs.calendar_max_delete)` が空になる
- sync-yotei.yml の「放送対局の公開カレンダーへ同期する」（194行）は `if [ "$SCHEDULED" = "true" ]; then CALENDAR_MAX_DELETE=""; fi` で、予約の起動では入力を必ず空にしてから `--max-deletes` に渡す
- 本番で確かめた: 2026-12-05 04:00 JST の run-daily（run 47403704907）のジョブ「live / yotei / sync」のログで `CALENDAR_MAX_DELETE:` は空
- 結論: 予約の起動の経路は calendar_max_delete を渡していない（空）。`delete_limit` が入力だけを見ても、毎朝の上限は MAX_DELETES（30）のまま。止まる条件に当たらない

### 手順2

- 98b010072: check-image-links.yml の saikyo の `if` を外した。regenerate-page.yml 34 のコメントを「呼ぶ側はどれも workflow_dispatch〈予約の起動を含む〉か、その下の workflow_call」に直した。sync_live_calendar.py の `SCHEDULE_EVENT`・`event_name` の引数・`import os` を外し、docstring を「毎朝はいつも既定の上限（2026-10-03 の決定。予約の起動では sync-yotei.yml が空の値を渡す）」にした。テストは `test_schedule_ignores_input` を外し、ほかの呼び出しを引数1つに直した
- `python3 -m unittest discover -s scripts/tests`: 2676 件 OK（最初の実行で `test_invalid_values_stop` の呼び出しを直し忘れて ERROR 4 件〈subTest の4つ〉、直して OK）
- docs/notes/github-actions.md「ワークフローを変更したとき」を読み、作業ブランチで check-image-links を `dry_run=true` で手動実行した: https://github.com/retroeater/mj/actions/runs/47469485044 （98b010072、2026-12-05T02:46:22Z〜02:54:55Z）success

| ジョブ | 結論 |
|---|---|
| check | success |
| saikyo | success（「選手写真を確認」「実行サマリに表示」「結果をissueに反映」が success、確かめ用の X ID の解決は skipped） |
| sns_book | success |
| gone_list | skipped（dry_run で書かない回） |

- docs/decisions/automation.md に「2026-12-05（CHAT-1205-WKP-32）」の節を足した

### 自己レビュー（新しい文脈のサブエージェント、1回）

- 対象: `git diff 1d9458532..98b010072`（4ファイル）。観点: 動きが変わらないか（削除の上限の経路・saikyo の呼ばれ方）、コメントが実物と合うか、schedule を見る分岐・文書の残り、`import os`、テスト
- 結果: 要修正 1 件、提案 2 件。証跡: 削除の上限は run-daily → update-live-channel（workflow_call に `calendar_max_delete` が無く空）→ sync-yotei（194行で scheduled なら空）で MAX_DELETES のまま、手動では入力が効く。saikyo は `needs` が無く `if` の有無で動きは同じ。schedule と比べる分岐の残りなし。`os` はほかで使っていない。全テスト OK

| # | 区分 | 指摘 | 扱い |
|---|---|---|---|
| 1 | 要修正 | regenerate-page.yml 34 のコメントが文として壊れ（「…workflow_call。と実行ブランチ」）、event_name が workflow_call になりうると読める（入れ子でも最上位の workflow_dispatch） | 直した（51c5cc01e。「event_name は入れ子でも最上位の workflow_dispatch〈予約の起動を含む〉、ref は実行ブランチ」） |
| 2 | 提案 | sync_live_calendar.py の `--max-deletes` の help に「schedule の実行では使わない」が残る（手順1の grep は引用符付きの 'schedule' を探したので当たらなかった） | 直した（51c5cc01e。「予約の起動では sync-yotei.yml が空を渡す」）。外した分岐を説明する文で、手順1の表の sync_live_calendar.py の「外す」に含める |
| 3 | 提案・任意 | `test_schedule_ignores_input` を外したので、「予約の起動では入力を使わない」は sync-yotei.yml 194 の1行だけが担い、検査が無い。sync-yotei.yml を読んでその行を確かめる検査を足す案 | 足さない。範囲（手順1の表の箇所とそのテスト）を広げることになり、今回の差分で動きは変わらない。残った分岐（空・数・不正な値）の検査はある |

- 51c5cc01e はコメントと help の文だけで、再レビューはしていない（自分で読み直し、全テスト 2676 件 OK、`--help` が動くことを確かめた）。ワークフローの変更はコメント1行なので、手動実行はやり直していない
- 手順1の表の追記: scripts/sync_live_calendar.py 139（`--max-deletes` の help「schedule の実行では使わない」）→ 直す（上の2）。ほかに語だけで schedule を指す行は、.github/workflows/ask-weekly.yml 4・check-sheets-reader.yml 5（「schedule…を持たず」で、契機が無いことを書いた文）と scripts/morning_report.py 437（過去の実行を数える側の文）で、どれも残す

### マージ

- push の前に origin/cloudflare が進んでいた（PRP-77 など）ので `git merge --no-edit origin/cloudflare` で取り込んだ。衝突なし、取り込み後のテスト OK、cloudflare との差は手順1の表の箇所・そのテスト・docs/decisions/automation.md・このログだけ
- 再 fetch の後 `git merge-base --is-ancestor origin/cloudflare HEAD` が真、`git push origin work/1205-wkp:cloudflare` で 6a864dbec..a40488fc2
- マージ後の check-run（a40488fc2）: 「Workers Builds: mj」success、`check` success、check-build-failure の `patrol`・`notify` は skipped。失敗なし
- #564 にコメント: https://github.com/retroeater/mj/issues/564#issuecomment-7430699371

## 報告

- 状態: 完了
- ブランチ: work/1205-wkp
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1205-WKP-32.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1205-wkp
- 確認用URL: なし（ワークフロー・スクリプト・テストの変更で、ページは変えていない）
- マージ: 済（a40488fc2。マージ後の check-run に失敗なし）
- issue: #564（済んだことのコメント。本文・状態・ラベルは変えていない）
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 5001d2a1）: https://github.com/retroeater/mj-logs/tree/main/guide/5001d2a1

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/5001d2a1/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/5001d2a1/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/5001d2a1/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/5001d2a1/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/5001d2a1/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/5001d2a1/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/6c393be0.md
