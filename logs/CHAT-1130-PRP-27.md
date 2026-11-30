# CHAT-1130-PRP-27

- 着手日時: 2026-11-30
- 対象issue: #641
- ブランチ: work/1130-prp-wf
- 着手時HEAD: e723bd7d4

## 指示

【Claude作成】Claude Code 向け指示：最強戦の再生成のジョブの中で、続けて pro/ も作り直すようにする（最強戦の予定が pro/ に出るまでの遅れを無くす） Chat-Ref: CHAT-1130-PRP-27 マージ: 承認済み（チャットで。2026-11-30 に平野さんが、下の「止まる条件」〈手動実行の成功・差分が saikyo/ と pro/ の中だけ・noindex が残る・所要時間の延びが60秒以内・変わるファイルの範囲・テスト〉でマージしてよいと単独の問いで答えた。1つでも当たればマージしない） 貼る時機: いつでも（新しいセッションを推奨。CHAT-1130-PRP-25・26 と同時に動かしてよい〈ブランチが別〉） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1130-prp-wf を使う（公開の前に入れる変更の work/1130-prp-pre、公開の準備の work/1101-prp-pub とは分ける。その2つはこの指示では変えない）。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1130-prp-wf origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる。取り込みで両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。生成されたページだけの衝突は、取り込んだ後のスクリプトで生成し直して解く。それ以外の衝突は解かずに止まる 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。CHAT-1130-PRP-24 のログの `## 報告` の状態の末尾に `/ 続き: CHAT-1130-PRP-27` を足して push する。

目的
CHAT-1130-PRP-24 の調べで、最強戦の予定が pro/ に遅れて出るのは、昼・夜に最強戦だけを作り直したとき（直近30日で3回、2.1〜16.5時間）と分かった。最強戦の作り直しに続けて pro/ も作り直し、この遅れを無くす。
決定（2026-11-30、平野さん）

* S8: PRP-24 の案 B にする（`regenerate-saikyo.yml` の作り直しの対象に `pro_pages` を足し、同じジョブの中で最強戦の後に pro/ を作り直す）。案 A（毎朝 saikyo の後に pro_pages の job を足す）・案 C（変えない）は採らない
* マージは冒頭の「マージ:」の行のとおり（下の止まる条件に1つも当たらなければ、Code がそのままマージしてよい）

前提（チャット側。平野さんの決定ではない）

* 変える場所は PRP-24 のログの案 B の行のとおり（`regenerate-saikyo.yml` の `target_page` を `saikyo_pages pro_pages` に。`scripts/regenerate.py` の `RUN_LAST` で pro/ が後になる。要確認）。ほかの呼び出し元（`run-daily.yml` のジョブ `saikyo`・手動実行・`workflow_call`）のどれから動いても同じになること
* 所要時間の見積もりは +15〜25秒（PRP-24。ジョブに入れての実測ではない）
* `docs/notes/github-actions.md`「ワークフローの一覧」の `regenerate-saikyo.yml` の行と、PRP-21 の表の S8 が指す文書（`docs/notes/pro-pages.md` の、最強戦の予定が遅れる旨の記述があれば）を今の形に直す
* Actions の整理のチャット（MIN・WFL）へはチャット側が伝言する

手順

1. `docs/notes/github-actions.md`「ワークフローを変更したとき」を読む。上の前提を実物で確かめ、`regenerate-saikyo.yml` を変える。ワークフローの表と実物の一致のテスト（`scripts/tests/test_workflows_table.py`）ほか、関係するテストを直す・足す
2. 作業ブランチで「最強戦の再生成」（`regenerate-saikyo.yml`）を手動で実行する。結果を `## 経過` に書く: 成否・ジョブの所要時間（変える前の直近30日の中央値 69.5秒・最大 108秒〈PRP-24〉との差）・作り直されたページ・生成物の差分を種類ごとに数えた表・pro/ の noindex の数
3. 下の止まる条件に当たらなければ cloudflare へマージする（CLAUDE.md「ブランチ運用」）。マージの後、cloudflare の push で動く実行（Workers Builds・`regenerate-page.yml` など）が success になることを確かめる（15分で終わらなければ「未確認の項目」へ）。上の「決定」を docs/decisions/pros.md と automation.md に足す。#641 にコメントする

スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる
止まる条件（1つでも当たればマージしない）

* 手動実行が失敗した（一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない）、または最強戦と pro/ のどちらかが作り直されなかった
* 生成物の差分が saikyo/ と pro/ の外に出た（毎朝の生成などで動いた差分として分けられるものは除き、分けたものを書く）
* 生成した pro/ の全ページに `<meta name="robots" content="noindex">` が残っていない（1件でも無い）
* ジョブの所要時間が、変える前の中央値（69.5秒）より60秒を超えて延びた（同じ実行をもう1回行い、それでも超えたら止まる）
* 変わるファイルが `regenerate-saikyo.yml`・docs・テスト・saikyo/ と pro/ の生成物のほかに出た
* テストが1つでも落ちる
* 未マージの work/ ブランチが `regenerate-saikyo.yml` の同じ行・節を変えている、または取り込みで衝突する（生成物だけの衝突は作り直して解く）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1130-PRP-27.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 作業中
- ブランチ: work/1130-prp-wf
- ログ: https://github.com/retroeater/mj/blob/work/1130-prp-wf/docs/logs/CHAT-1130-PRP-27.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1130-prp-wf
- 確認用URL: なし
- マージ: 未
- issue: #641
- 判断が必要なこと: 作業中
- 未確認の項目: 作業中
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 9fdbc2b6）: https://github.com/retroeater/mj-logs/tree/main/guide/9fdbc2b6

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/9fdbc2b6/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/9fdbc2b6/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/9fdbc2b6/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/9fdbc2b6/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/9fdbc2b6/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/9fdbc2b6/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/d5676a12.md
