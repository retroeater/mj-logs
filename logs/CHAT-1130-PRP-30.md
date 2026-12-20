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

### 0. 着手前の確認

- 「指示」欄の末尾は指示文の最後の行と一致（貼られた指示文は冒頭の雛形の行の改行が詰まって1段落になっていたので、そのまま写した。雛形の行〈Chat-Ref・マージ・貼る時機・共通手順〉はそろっている）。同じ Chat-Ref のコミットは無い。#641・#298 は open で、ほかのセッションの着手中のコメントは無い
- 作業ブランチ: origin/work/1130-prp-wf は origin/cloudflare の祖先（マージ済み）。ローカルの work/1130-prp-wf も祖先だったので、`git checkout work/1130-prp-wf` のうえ `git merge --ff-only origin/cloudflare`（cloudflare と同じ 49f1685db だった）
- PRP-27 のログの状態に「 / 続き: CHAT-1130-PRP-30」を足し、このログと同じコミット（2c03b5dbf）で push
- 重なり: 未マージの work/ のうち `scripts/regenerate.py` を変えるもの（1028-lgn・1101-prp-pub・1104-lgn-policy）は `SHARED_GENERATORS`・`OUTPUT_OVERRIDES` の行で、`RUN_LAST` のコメントとは別の行。`regenerate-saikyo.yml` を変えるものは無い。`docs/notes/ask-worker.md` を変える 1130-prp-pre（PRP-29）は別の節
- 着手中のコメント: #641（issuecomment-7274400351）・#298（issuecomment-7274400669）

### 1. 前提の確かめと変更

- 前提のとおり: `regenerate-saikyo.yml` のジョブ `regenerate` の `target_page: saikyo_pages pro_pages`（PRP-27 の行）。`update-live-channel.yml` は `live_pages title_pages pro_pages ryoei_pages top_page ask_data_schedule`。`regenerate.py` の `RUN_LAST = ("pro_pages", "ask_data_schedule", "top_page")` が並びを決めるので、`saikyo_pages pro_pages ask_data_schedule` と書けば saikyo/ → pro/ → 予定のデータの順（pro/plans.json を読む順）になる
- `generate_ask_data_schedule.py` が読むのは pro/plans.json・title/search.json と `sync_live_calendar.load_desired()`（予定表の【2】【3】・層2・【4】・層1。pro_pages が同じ実行で読む物）。書くのは `workers/ask/data-schedule.json` だけ。スプレッドシートへの書き込みは無い
- 変えたもの（8b000c8d3）: `regenerate-saikyo.yml` の `target_page` と冒頭のコメント、`regenerate.py` の `簡略化:` のコメント（ワークフローの呼び出しでは pro/ を作り直さないが、regenerate-saikyo は並べて続けて作り直す、と直した）、`test_regenerate.py`（ワークフローの `target_page` が3つで、`run_order` がその順になる）。`test_workflows_table.py` は表の名前だけを見るので変えていない
- docs（fd4ba423a・eeecf9cca・最後の直し）: `github-actions.md`「ワークフローの一覧」の `regenerate-saikyo.yml` の行、`ask-worker.md` の生成スクリプトの表と「作り直しの時機」、`pro-pages.md` の plans.json の行（「作り直すのは update-live-channel.yml だけ」が古くなった）
- 修正前のワークフロー（origin/cloudflare の版）では新しい検査が落ちる（FAILED failures=1）ことを確かめた

### 2. 手動実行（作業ブランチ、入力 abema=dry_run・regenerate=true）

起動の前に、動いている・待っている実行が無いことを確かめた（1回目の前は cloudflare の「ページの再生成」が動いていたので終わるのを待った）。ABEMA ブックへの書き込みを避けるため `abema` は `dry_run`（読むだけ）。再生成はスプレッドシートを読むだけ。

| 実行 | コミット | 結果 | ジョブ `regenerate` の所要 | PRP-27 の後の実測 86秒との差 |
|---|---|---|---|---|
| 1回目 run 46392302323 | fd4ba423a | success（`abema` 29秒） | 89秒（09:38:10〜09:39:39） | +3秒 |
| 2回目 run 46393624326（cloudflare の取り込みの後） | 0e06fbcdc | success（`abema` 41秒） | 85秒（09:46:42〜09:48:07） | −1秒 |

- 作り直されたページ（両方とも）: ログの「対象: saikyo_pages, pro_pages, ask_data_schedule」の順。`saikyo_pages` は Sheets API 27回・キャッシュ 0回、`pro_pages` は 15回・キャッシュ 19回、`ask_data_schedule` は **0回・キャッシュ 29回**（同じ実行の pro_pages が読んだ結果に当たった。経過 1.5秒）。429 の待ちは0回。予定のデータは「大会の予定 74件、選手の予定 195件」、51,170バイト
- 生成物の差分: **0件**（ログの「変更なし」。最強戦のシート・予定の元が前の生成から変わっていない。コミットは無く、`mj-ask` のビルドも動いていない）

| 種類 | 件数 |
|---|---|
| saikyo/ | 0 |
| pro/ | 0 |
| workers/ask/data-schedule.json | 0 |
| ほか | 0 |

- pro/ の noindex: 1,099ページすべてにある（欠け0件。差分が0件なので、生成物はリポジトリの pro/ と同じ）

### 3. 差分レビュー（新しい文脈のサブエージェント、2回）

- 1回目（2c03b5dbf..fd4ba423a）: must-fix なし。should-fix 1件: `docs/notes/pro-pages.md` の plans.json の行が「予定のデータを作り直すのは update-live-channel.yml だけ」のまま → 直した。nit: (1) `asof` は日本時間の今日なので、日付が変わった後の最初の作り直しで差分が出る (2) 予定表が朝の sync-yotei で変わった日は、最強戦の回でも `mj-ask` がビルドされる（pro/ と一致させる意図どおり）(3) `regenerate-page.yml` の冒頭のコメントの呼び出し元に最強戦の再生成が無い（この変更の前から。変えてよいファイルの外なので触らない）(4) 検査の `run_order` の入力が既に正しい順 → 逆順の入力の1行を足した（181010a62）
- 2回目（fd4ba423a..eeecf9cca）: must-fix なし。should-fix 1件: 1回目の nit (1) を ask-worker.md に「コミットとビルドが1回増える」と書いたのは不正確（手動の作り直しが日付の変わった後の最初の作り直しになるだけで、後に来る朝の取り込みは差分を出さないので、回数は増えず前倒しになる）→ その括弧書きを消した。nit: 逆順の行は修正前でも通る（RUN_LAST の並びの回帰の防止）
- 確かめられたこと（レビュー）: 出力のパスは `OUTPUT_OVERRIDES` から `git add` に入る。secrets・permissions は update-live-channel の呼び出しと同じ形。`workers/` は `.assetsignore` で公開の外。本番の `mj` の Build watch paths は `workers/**` を除外（申告値）なので、予定のデータだけの変更では mj はビルドされない

### 4. 取り込み

- レビューの後、cloudflare が CHAT-1130-LVP-66 のマージで進んでいたので `git merge origin/cloudflare`（0e06fbcdc）。衝突なし。取り込んだ変更に `generate_live_pages.py`・`regenerate.py`（別の行）があったので、取り込みの後に2回目の手動実行を行った
- テスト: `python3 -m unittest discover -s scripts/tests` 全件 OK・`node --test 'workers/ask/test/*.test.mjs'` 226件 OK（取り込みの後）
- 止まる条件の確かめ（マージの前）: 手動実行は2回とも成功し、3つとも作り直された／差分は0件（範囲の外に出ていない）／noindex の欠け0／所要の延び +3秒・−1秒（60秒以内）／変わったファイルは `regenerate-saikyo.yml`・`regenerate.py` のコメント・docs・テスト・docs/logs・docs/decisions だけ／テスト全件 OK／取り込みの衝突なし・同じ行を変える未マージのブランチなし。どれにも当たらない

### 5. マージと確かめ

- push の直前に再 fetch し、`git merge-base --is-ancestor origin/cloudflare HEAD` が真であることを確かめて `git push origin work/1130-prp-wf:cloudflare`（c48669882..765db9682）
- cloudflare の push で動いた実行: Workers Builds: mj success（765db9682）・「本番ビルド失敗の検知」skipped（失敗が無いため）。`regenerate-page.yml` は push の paths（`scripts/generate_*.py` など）に当たらないので動いていない。`workers/ask/` は変わっていないので mj-ask のビルドは動いていない
- #641（issuecomment-7274761100）・#298（issuecomment-7274761413）にコメント。#298 には、前と後の所要時間・30日の見積もり（53分 → 61分、+8分は PRP-27 の分で、PRP-30 では増えない）・Sheets API の回数・mj-ask のビルドが増える条件を書いた

### 報告から移した項目（CHAT-1221-ACF-61）

- 判断が必要なこと:
  - `regenerate-page.yml` の冒頭のコメントの workflow_call の呼び出し元に、最強戦の再生成が書かれていない（PRP-27 の前から。この指示で変えてよいファイルの外なので触っていない。直すなら別の指示で）

## 報告

- 状態: 完了（マージ済み）
- ブランチ: work/1130-prp-wf
- ログ: https://github.com/retroeater/mj/blob/work/1130-prp-wf/docs/logs/CHAT-1130-PRP-30.md
- 比較URL: https://github.com/retroeater/mj/compare/c48669882...765db9682
- 確認用URL: なし（ワークフローの変更で、ページの見た目は変わらない）
- マージ: 済（765db9682。止まる条件に1つも当たらなかった）
- issue: #641・#298（どちらにもコメント。閉じない）
- 判断が必要なこと: なし
- 未確認の項目:
  - 毎朝の run-daily の中での所要時間（手動実行の3回で見積もった。明日の朝の `saikyo / regenerate / regenerate` で確かめられる）
  - 予定のデータに差分が出た日の mj-ask のビルド（今日は新しい卓が無く差分0件で、ビルドは動いていない）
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
