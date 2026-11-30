# CHAT-1130-PRP-24

- 着手日時: 2026-11-30
- 対象issue: #641
- ブランチ: work/1130-prp-s8
- 着手時HEAD: 06fffb55b

## 指示

【Claude作成】Claude Code 向け指示：SNS の値と最強戦の予定が pro/ に出るまでの遅れを実行の記録で確かめ、最強戦の後に pro/ を作り直す場合の所要時間を見積もる（読むだけ）
Chat-Ref: CHAT-1130-PRP-24
マージ: ドキュメントのみ（ログ）なので完了報告のうえ cloudflare へ入れてよい（変えるのは docs/logs と docs/decisions だけ）
貼る時機: いつでも（CHAT-1130-PRP-22・23 と同時に動かしてよい〈ブランチが別〉）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1130-prp-s8 を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1130-prp-s8 origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1130-PRP-21 のレビューの表の S8（毎朝の順番で、pro/ が最強戦のページより1日遅れる）について、平野さんは 2026-11-30 に一度「順番を変える」と決めたが、チャット側が伝えた前提の一部が実物と違っていた。実行の記録で事実を確かめ、直す場合に毎朝かかる分数を出して、平野さんが決め直せるようにする。ワークフロー・コード・生成物は変えない。

### 決定（2026-11-30、平野さん）
- S8 は、まず Code に実行の記録で事実を確かめさせ、最強戦の作り直しの後に pro/ をもう一度作り直す場合の所要時間を測らせる。数字を見てから決める（同じ日の先の決定「毎朝の順番を変えて、SNS ブックの更新の後に pro/ を作り直す」を置き換える。docs/decisions/pros.md に CHAT-1130-PRP-22 がその行を書いていれば、置き換えたことを足す）

### 前提（チャット側。平野さんの決定ではない。どれも要確認）
- チャット側が 2026-11-30 に origin/cloudflare で読んだ範囲: `.github/workflows/update-sns-book.yml` のジョブ `regenerate` は `needs.update.outputs.pages_changed == 'true'` のときだけ `regenerate-page.yml` を `target_page: all` で呼ぶ。`scripts/regenerate.py` の `all` は `pro_pages` を含む（`RUN_LAST` に `pro_pages`）。このとおりなら、SNS の ID・画像の URL が変わった日は、その日のうちに pro/ も作り直される
- 残る遅れの見込みは、pro/ の「今後の予定」の最強戦の分だけ（`scripts/generate_pro_pages.py` が `saikyo/players/index.html` の生成物を読み、その生成物は `run-daily.yml` の並びで pro/ より後の `regenerate-saikyo` が作り直す）
- 月の Actions の含まれる分は 3,000分（`docs/notes/github-actions.md`「Actions の使用量」）

## 手順
1. 上の前提を、ワークフローとスクリプトの実物（ファイルと行）で確かめる。次に実行の記録で確かめる: 直近30日の `run-daily.yml` の実行のうち、`update-sns-book` の `pages_changed` が真だった日を全部挙げ、その日に pro/ の生成物が変わったコミット（SNS の ID・写真の差分）があるかを表にする。最強戦の予定が pro/ に1日遅れて出た例を、`pro/plans.json` と `saikyo/` の生成物のコミットの日付で1つ以上探す（無ければ「見つからない」と探した範囲を書く）
2. 所要時間: 直近30日の `regenerate-page.yml` の実行から、`pro_pages` を含む実行のジョブの所要時間（中央値・最大。切り上げた課金の分数も）を出す。「`regenerate-saikyo` の後に `pro_pages` だけをもう一度作り直す」案と、ほかに小さい案があればそれ（例: 最強戦の予定だけを pro/ より先に確定させる並びの入れ替え）について、毎朝・毎月に増える分数、Sheets API の読み取りの上限（429、#662）への影響、変えるファイルを表にする。実装はしない
3. 結果を `## 経過` に書き、`## 報告` の「判断が必要なこと」に、事実（遅れるもの・遅れないもの）と案ごとの分数を3行以内でまとめる。上の「決定」を docs/decisions/pros.md に足す

## 止まる条件
- この指示で変えてよいのは docs/logs・docs/decisions だけ。ほかを変える必要が出たら、変えずに「判断が必要なこと」に書く
- 実行の記録を読めない（権限・件数の上限）ときは、読めた範囲と読めなかった理由を書いて、見積もりは「要確認」としたまま報告する（推測で数字を埋めない）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1130-PRP-24.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 作業中
- ブランチ: work/1130-prp-s8
- ログ: https://github.com/retroeater/mj/blob/work/1130-prp-s8/docs/logs/CHAT-1130-PRP-24.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1130-prp-s8
- 確認用URL: なし
- マージ: 未
- issue: #641
- 判断が必要なこと: 作業中
- 未確認の項目: 作業中
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 06fffb55）: https://github.com/retroeater/mj-logs/tree/main/guide/06fffb55

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/06fffb55/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/06fffb55/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/06fffb55/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/06fffb55/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/06fffb55/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/06fffb55/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/0084b298.md
