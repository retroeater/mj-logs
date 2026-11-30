# CHAT-1130-PRP-30

- 着手日時: 2026-11-30
- 対象issue: #641・#298
- ブランチ: work/1130-prp-wf
- 着手時HEAD: 49f1685db

## 指示

【Claude作成】Claude Code 向け指示：最強戦の再生成のジョブで、AI 検索の予定のデータも作り直すようにする（pro/ と AI 検索が同時に新しくなるように）。PRP-27 の実測を #298 に残す Chat-Ref: CHAT-1130-PRP-30 マージ: 承認済み（チャットで。2026-11-30 に平野さんが、下の「止まる条件」〈手動実行の成功・差分が saikyo/ と pro/ と `workers/ask/data-schedule.json` の中だけ・noindex が残る・所要時間の延びが60秒以内・変わるファイルの範囲・テスト・マージ後の mj-ask のビルド〉でマージしてよいと単独の問いで答えた。1つでも当たればマージしない） 貼る時機: いつでも（PRP-27 と同じセッションでも、新しいセッションでもよい。CHAT-1130-PRP-29 と同時に動かしてよい〈ブランチが別〉） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1130-prp-wf を使う（公開の前に入れる変更の work/1130-prp-pre、公開の準備の work/1101-prp-pub とは分ける。その2つはこの指示では変えない）。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1130-prp-wf origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる。取り込みで両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。生成されたページだけの衝突は、取り込んだ後のスクリプトで生成し直して解く。それ以外の衝突は解かずに止まる 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。CHAT-1130-PRP-27 のログの `## 報告` の状態の末尾に `/ 続き: CHAT-1130-PRP-30` を足して push する。

目的
CHAT-1130-PRP-27 で、最強戦の再生成に続けて pro/ も作り直すようにした。その報告で、AI 検索が答えに使う予定のデータ（`ask_data_schedule`、`workers/ask/data-schedule.json`）は `update-live-channel.yml` だけが作り直すため、昼・夜に最強戦を作り直したときは、pro/ に出た卓が AI 検索には次の live/ の作り直しまで出ない、と分かった。これも同じジョブで作り直す。
決定（2026-11-30、平野さん）

* 最強戦の再生成の対象に、AI 検索の予定のデータ（`ask_data_schedule`）も足す（pro/ と AI 検索が同時に新しくなる）
* マージは冒頭の「マージ:」の行のとおり（下の止まる条件に1つも当たらなければ、Code がそのままマージしてよい）
* PRP-27 の Actions の使用量への影響は、#298 にコメントで残す（MIN のチャットの助言。#298 は BIL 系列が 2026-12-02 に扱う）

前提（チャット側。平野さんの決定ではない）

* 変える場所は `regenerate-saikyo.yml` の `target_page`（PRP-27 で `saikyo_pages pro_pages` にした行。要確認）に `ask_data_schedule` を足す形の見込み。作る順番（pro/ の予定と AI 検索の予定が同じ元から同じ中身になる順）は `scripts/regenerate.py` と `update-live-channel.yml` の今の並びを読んで合わせる
* `scripts/regenerate.py` の 115行目あたりの `簡略化:` のコメント（ほかのワークフローの呼び出しでは pro/ は作り直さない）は、regenerate-saikyo が例外になったので古い。コメントだけ今の形に直す（PRP-27 の報告の2点目。チャット側の判断で入れる）
* `workers/ask/data-schedule.json` が変わると `mj-ask` のビルドが動く。今日は新しい卓が無いので、中身は変わらず、ビルドは動かない見込み（要確認。動いたら成否を書く）
* 実行中の CHAT-1130-PRP-29（work/1130-prp-pre）は `workers/ask/` のコードを変える。この指示が触るのはワークフロー・コメント・予定のデータだけで、重ならない見込み
* `docs/notes/github-actions.md`「ワークフローの一覧」と `docs/notes/ask-worker.md` の、予定のデータを作り直す場所の記述を今の形に直す

手順

1. `docs/notes/github-actions.md`「ワークフローを変更したとき」を読む。上の前提を実物で確かめ、`regenerate-saikyo.yml` を変え、`regenerate.py` のコメントを直す。ワークフローの表と実物の一致のテスト（`scripts/tests/test_workflows_table.py`）ほか、関係するテストを直す・足す
2. 作業ブランチで「最強戦の再生成」（`regenerate-saikyo.yml`）を手動で実行する。結果を `## 経過` に書く: 成否・ジョブの所要時間（PRP-27 の後の実測 86秒との差）・作り直されたページ・生成物の差分を種類ごとに数えた表・pro/ の noindex の数
3. 下の止まる条件に当たらなければ cloudflare へマージする（CLAUDE.md「ブランチ運用」）。マージの後、cloudflare の push で動く実行（Workers Builds・`regenerate-page.yml` など）が success になることを確かめる（15分で終わらなければ「未確認の項目」へ）。`mj-ask` のビルドが動いたら成否を確かめる。上の「決定」を docs/decisions/pros.md と automation.md に足す。#641 にコメントする。#298 に、PRP-27 とこの指示の実測（ジョブの所要時間の前と後・30日に増える分数の見積もり・Sheets API の回数・`mj-ask` のビルドが増える条件）をコメントする（コメントの末尾に `Chat-Ref:` の行）

スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる
止まる条件（1つでも当たればマージしない）

* 手動実行が失敗した（一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない）、または最強戦・pro/・AI 検索の予定のデータのどれかが作り直されなかった
* 生成物の差分が saikyo/・pro/・`workers/ask/data-schedule.json` の外に出た（毎朝の生成などで動いた差分として分けられるものは除き、分けたものを書く）
* 生成した pro/ の全ページに `<meta name="robots" content="noindex">` が残っていない（1件でも無い）
* ジョブの所要時間が、PRP-27 の後の実測（86秒）より60秒を超えて延びた（同じ実行をもう1回行い、それでも超えたら止まる）
* 変わるファイルが `regenerate-saikyo.yml`・`scripts/regenerate.py` のコメント・docs・テスト・上の生成物のほかに出た
* テストが1つでも落ちる（`node --test 'workers/ask/test/*.test.mjs'` を含む）
* マージの後、`mj-ask` のビルドが失敗した（マージのコミットを revert して push し、止まる。戻す指示は待たない）
* 未マージの work/ ブランチが `regenerate-saikyo.yml`・`scripts/regenerate.py` の同じ行・節を変えている、または取り込みで衝突する（生成物だけの衝突は作り直して解く）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1130-PRP-30.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 作業中
- ブランチ: work/1130-prp-wf
- ログ: https://github.com/retroeater/mj/blob/work/1130-prp-wf/docs/logs/CHAT-1130-PRP-30.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1130-prp-wf
- 確認用URL: なし
- マージ: 未
- issue: #641・#298
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj eab4a32d）: https://github.com/retroeater/mj-logs/tree/main/guide/eab4a32d

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/eab4a32d/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/eab4a32d/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/eab4a32d/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/eab4a32d/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/eab4a32d/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/eab4a32d/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/d5676a12.md
