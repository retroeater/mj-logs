# CHAT-1211-WKP-53

- 着手日時: 2026-12-11
- 対象issue: #564
- ブランチ: work/1211-wkp-all
- 着手時HEAD: 1276789db3

## 指示

【Claude作成】Claude Code 向け指示：作業ブランチの全ページの再生成（all）を減らす周知と、朝の報告の6節での見える化を入れる
Chat-Ref: CHAT-1211-WKP-53
マージ: 承認済み（チャットで）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1211-wkp-all を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1211-wkp-all の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1211-wkp-all を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
作業ブランチでの regenerate-page.yml の手動実行（とくに全ページの all）が Actions の使用量の大きな部分を占める（docs/decisions/automation.md の CHAT-1211-WKP-46 の節）。all をマージ前の1回に寄せるため、(1) 文書と入力の説明で知らせ、(2) 朝の報告の6節に、前日の分数の多い作業ブランチと作業ブランチごとの all の回数を出す。止める仕組みは入れない。issue は #564。

### 決定（2026-12-11、平野さん）
- 作業ブランチでの all はマージ前の1回に限り、途中は対象ページを指定した dry_run で確かめる。守らせ方は、まず雛形の1行と朝の報告での見える化だけを入れる（docs/decisions/automation.md「2026-12-11（CHAT-1211-WKP-52、#298・#564）」）
- 周知は、指示文の雛形に1行・朝の報告に分数の多い作業ブランチ上位3本、を入れる
- この指示は、下の「止まる条件」のマージの条件 (1)〜(4) をすべて満たせばマージしてよい

### 前提（チャット側。平野さんの決定ではない）
- チャット側が origin/cloudflare（1276789d の時点）で読んだ実物:
  - regenerate-page.yml に `run-name` は無い。手動実行の入力は `target_page`（既定 `all`）・`dry_run`・`check`・`compare_ref`。REST の実行の一覧には `workflow_dispatch` の入力が出ないので、all かどうかを後から数えるには実行の題（`display_title`）に入力を出す必要がある、とチャット側は見ている（要確認）
  - 朝の報告の6節は scripts/morning_report.py の `usage_lines`。日ごとの値は scripts/actions_usage.py が mj-logs の `actions/usage.json` の `days` に `minutes` と `runs` だけを貯めている（ブランチごとの内訳は無い）
  - 6節は、前日が閾値未満で月の累計も閾値を超えていなければ「なし」になる
  - docs/instruction-template.md は 11,185 バイト（check-assets.yml の警告域 12,288・上限 14,336）
- チャット側の案（実物に合わせて変えてよい。変えたらログに書く）:
  - regenerate-page.yml: `workflow_dispatch` のときだけ `run-name` に `target_page`（と dry_run・check の別）を出す。push と `workflow_call` の実行の題は今のまま。`target_page` の description に「作業ブランチでは、途中の確かめは対象ページを指定した dry_run、all はマージ前の1回」を足す
  - scripts/actions_usage.py: 日を締めるときに、その日の `cloudflare` 以外のブランチごとの分（ジョブごとに1分へ切り上げた今の数え方のまま）と、作業ブランチごとの「regenerate-page.yml の手動実行のうち題から all と読める回数」「題から入力を読めない手動実行の回数」を `days` のその日に足して貯める。既存のキー（`minutes`・`runs`）と締めた日は変えない
  - scripts/morning_report.py の `usage_lines`: 6節に行が出る日に、前日の分数の多い作業ブランチ上位3本（ブランチ名と分。同じ分はブランチ名の順）と、作業ブランチごとの all の回数（0回のブランチは出さない。全部0なら「なし」。題から読めない手動実行があればその回数も）を足す。内訳を貯めていない日（この変更より前に締めた日）は「内訳なし」と出す。6節が「なし」の日は「なし」のまま
  - docs/instruction-template.md: 箇条書きに1行「作業ブランチで regenerate-page.yml を手動実行させる指示は、途中の確かめを対象ページを指定した dry_run にし、all はマージ前の1回にする（docs/notes/github-actions.md「ワークフローを手動実行するとき」）」
  - docs/notes/github-actions.md: 「ワークフローを手動実行するとき」に同じ使い分けと理由（Actions の使用量）、「run-daily.yml」の節の6節の説明（morning.md の「6. Actions の使用量（mj）」の項）に足した行の説明
- 知見 → 選んだ層 → 理由:

| 知見 | 選んだ層 | 理由 |
| --- | --- | --- |
| 作業ブランチの all が何回走ったかを誰も見ていない | 計算的センサー（朝の報告の6節・usage.json） | 実行の題とブランチから数えられる。止める仕組みは 2026-12-19 の実測の後に決める（平野さんの決定） |
| Code が手動実行するときに all を選びやすい | 計算的センサーに近い場所（regenerate-page.yml の入力の description）とガイド文（docs/notes/github-actions.md） | 実行する場面で目に入る。使い分けの理由は文書に置く |
| チャット側の指示文が途中の all を求める | ガイド文（docs/instruction-template.md の1行） | 指示文の文面は機械で確かめられない（平野さんの決定） |

## 手順
1. 同じ論点の open issue を検索し（クローズ済みも含めて確認）、あれば止まって報告する。#564 に着手中のコメントを書く（本文・状態・ラベルは変えない）。「前提」の実物（run-name が無い・usage.json の形・`usage_lines`）を確かめ、食い違えば止まる。regenerate-page.yml の実行の題に依る箇所（scripts/ の `display_title`・`SCHEDULED_TITLE` の参照、ほかのワークフロー、文書）を洗い出し、`run-name` を足しても動きが変わらないことを確かめてログに書く。.claude/rules/workflows.md と .claude/rules/guide-docs.md、docs/instruction-template.md と docs/notes/github-actions.md の追記先の今の内容を読む。
2. 実装する（regenerate-page.yml の `run-name` と description、actions_usage.py、morning_report.py）。検査を scripts/tests/ に足す: 上位3本の並び（同じ分のとき・3本未満のとき）、all の数え方（題が all・ページ指定・読めない・`cloudflare` の実行は数えない）、内訳の無い日と6節が「なし」の日の表示、古い形の usage.json（`pending` を含む）を読んでも落ちず既存のキーが変わらないこと。足した検査は、確かめる対象を外すと落ちることを確かめる。GitHub の API の呼び出しは増やさない（今取っている実行の一覧とジョブの応答にある値だけを使う）。
3. 文書を直す（docs/instruction-template.md の1行、docs/notes/github-actions.md の2か所）。成果物と別のコミットにしなくてよいが、ログとは分ける。
4. 確かめる: `python3 -m unittest discover -s scripts/tests` と node のテスト。作業ブランチで regenerate-page.yml を手動実行する（対象は軽いページ1つ・`dry_run` 真・1回だけ。all は回さない）。実行の題に入力が出ること、success であること、実行サマリが今までと同じ形であることを確かめる。差分を新しい文脈のサブエージェントにレビューさせる（docs/notes/self-review.md）。条件を満たせばマージし、マージの後、公開の mj-logs で次の sync-from-mj の実行が success で、`actions/morning.md` の6節のほかの節が壊れていないことを確かめる（6節の新しい行が実際に出るのは、変更の後に締めた日の翌朝。チャット側が 2026-12-12 の朝に確かめるので、待たない）。

## 止まる条件
- マージの条件（1つでも満たさなければマージせずに止まる）:
  - (1) Python と node のテストがすべて通り、手順2の検査が足されている
  - (2) 朝の報告のほかの節（1〜5・7〜10節）と status.md・運行表の出力が変わらない（既存のテストが通り、6節の既存の2行の文面も変わらない）
  - (3) origin/cloudflare との差分が、scripts/actions_usage.py・scripts/morning_report.py・それらの scripts/tests/ のテスト・.github/workflows/regenerate-page.yml（`run-name` の行と入力の description だけ）・docs/instruction-template.md・docs/notes/github-actions.md・docs/logs/・docs/decisions/ だけ
  - (4) 自己レビューで、直していない要修正が残らない（往復は2回まで）
- 同じ論点の open issue がある、#564 に他セッションの着手中コメントがある
- 実行の題に入力を出しても all を数えられない（`run-name` に入力を使えない等）。別の方法（ログを読む・API の呼び出しを増やす）に替えずに止まる
- `run-name` を足すと、実行の題に依る既存の動き（朝の報告の判定・運行表・ほかのワークフロー）が変わる
- regenerate-page.yml の生成・コミット・サイトマップの段を変える必要が出た
- 作業ブランチでの手動実行が failure、または起動が 403（.claude/rules/workflows.md のとおり報告する）
- docs/instruction-template.md が check-assets.yml の警告域に入る（上限は上げない）
- 追記先の記述と矛盾していて、どちらが正か判断が要る（同じ趣旨の記述があるだけなら止めず、既存の記述を置き換え・拡張して報告に書く）
- 未マージの work/ ブランチが、変えるファイルの同じ行・関数・節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。`git branch -r --no-merged origin/cloudflare` で確かめる）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。`run-name` の式、usage.json に足したキーの名前と形、6節に足した行の文面（例）、手動実行の run の URL と題、洗い出した「題に依る箇所」の一覧を `## 経過` に書く
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1211-WKP-53.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj d89cba0a）: https://github.com/retroeater/mj-logs/tree/main/guide/d89cba0a

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/d89cba0a/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/d89cba0a/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/d89cba0a/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/d89cba0a/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/d89cba0a/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/d89cba0a/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/4c5b8a07.md
