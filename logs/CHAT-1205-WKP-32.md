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

## 報告

- 状態: 対応中
- ブランチ: work/1205-wkp
- ログ: https://github.com/retroeater/mj/blob/work/1205-wkp/docs/logs/CHAT-1205-WKP-32.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1205-wkp
- 確認用URL: なし
- マージ: 未
- issue: #564
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 11d254a0）: https://github.com/retroeater/mj-logs/tree/main/guide/11d254a0

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/11d254a0/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/11d254a0/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/11d254a0/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/11d254a0/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/11d254a0/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/11d254a0/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/6c393be0.md
