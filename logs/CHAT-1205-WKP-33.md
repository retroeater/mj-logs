# CHAT-1205-WKP-33

- 着手日時: 2026-12-05
- 対象issue: #564
- ブランチ: work/1205-wkp
- 着手時HEAD: 5001d2a10

## 指示

【Claude作成】Claude Code 向け指示：Worker のテスト（workers/*/test/）を check-assets と run-daily で回し、run-daily で落ちたら新しい常設 issue に知らせる
Chat-Ref: CHAT-1205-WKP-33
マージ: 判断待ちで止まる
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1205-wkp の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1205-wkp を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1205-wkp origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
Worker のテストはどのワークフローも回しておらず、2026-12-04 に毎日の作り直し（bot のコミット）で `workers/ask/data-wrcr.json` が進んで `workers/ask/test/week3.test.mjs` が落ちたのに気づけなかった（#564 の https://github.com/retroeater/mj/issues/564#issuecomment-7406954409 ）。人の変更はマージ前に、データの進みで落ちる型は翌朝に拾う。

### 決定（2026-12-05、平野さん）
- Worker のテストは両方で回す: (1) check-assets.yml（work/** への push）、(2) run-daily.yml の最後のほうに足すジョブ
- check-assets では、今の検査と同じくジョブの失敗で止める
- run-daily で落ちたときは、ジョブを失敗にせず、新しい常設 issue にコメントで知らせる（ほかの常設 issue と同じく目的は1つ）
- コメントは落ちた朝ごとに1件（落ちたテストの名前と run の URL）。通った朝は書かない
- マージは判断待ちで止める（run-daily の組み方を変えるので、マージ前に平野さんが作業ブランチで run-daily を手動実行する）

### 前提（チャット側。平野さんの決定ではない）
- Worker のテストは workers/ask・workers/pros-redirect・workers/scheduler の test/ にあり、31件の .mjs（2026-12-05 に cloudflare のツリーで数えた）。workers/ の下に package.json は無い。依存なしの `node --test` で回る（要確認。実物で回して確かめる）。workers/ask は 2026-12-04 に 243 件・約5秒（上のコメント）
- check-assets.yml には既に「共通の部品のテスト」の段（`node --test .github/actions/upsert-issue/test/*.test.js scripts/tests/js/*.test.js`、2026-12-05 の 190〜192行）があり、そこに足すか段を分けるかは実物に合わせてよい。check-assets は work/** への push で docs/ だけの push では動かない（ファイル冒頭のコメント）
- run-daily のジョブ: 新しいジョブは、`workers/` のデータを書くジョブ（例: live〈update-live-channel.yml。workers/ask/data-schedule.json を書く〉ほか。要確認、`git grep -n 'workers/ask/data'` で洗う）の後に置き、テストはそれらが push した後の cloudflare の最新（github.sha ではない）を checkout して回す。ほかのジョブの失敗で飛ばない形（`if: always()` など）にする。置き場所の手本は builds（check-build-failure.yml の patrol、logs の前）
- 知らせ方の手本: #572（`DETECT_ISSUE` で番号を持つ常設 issue。本文に「何が・いつ知らせるか」。ラベル「分野: 自動化」「種類: 常設」）と `.github/actions/upsert-issue`。手動実行では知らせず実行サマリに出すだけにする（#572 と同じ）
- 新しい常設 issue の題の案:「Worker のテストの失敗（毎朝の運行）」。親は #564
- 古くなる記述: CLAUDE.md の「`workers/<名前>/`…（CI では回っていない）」の行、docs/notes/github-actions.md のワークフローの一覧と run-daily の項、check-assets.yml の冒頭のコメント（要確認。手順1で洗う）
- 本番に書き込む段（issue へのコメント）を試すときは chat-routines.md の規則に合わせ、書き込みを止めた形で落ちる道筋を確かめ、戻すコミットの差分がその分だけであることを確かめる

## 手順
1. 同じ論点の open issue を検索し（クローズ済みも含めて確認）、#564 以外にあれば止まって報告する。`git branch -r --no-merged origin/cloudflare` の各ブランチと cloudflare の差に run-daily.yml・check-assets.yml・CLAUDE.md・docs/notes/github-actions.md があるかを見てログに書く。`node --test` で workers/*/test/ を回し、Worker ごとの件数・所要・成否を表で書く。`workers/` を書くワークフローとジョブを `git grep` で全件洗い、表で書く。上の「前提」の行を実物と突き合わせ、違えば実物に従ってログに書く。docs/notes/github-actions.md「ワークフローを変更したとき」を読む
2. 新しい常設 issue を起票する（本文は #572 の形。ラベルは「分野: 自動化」「種類: 常設」。無いラベルは付けずに報告に書く）。決定のとおり check-assets と run-daily に足し、知らせの段を作る。古くなる記述を直し、決定を docs/decisions/automation.md に記録する。Python・node のテストを全部回す
3. 確かめ: (a) 作業ブランチへの push で check-assets が動き、Worker のテストの段が success（run の URL）(b) 足したワークフローを単体で手動実行して success (c) 落ちる道筋: 一時的にテストを1つ落とすコミットで、check-assets が失敗すること・知らせの段が書き込みを止めた形で本文を実行サマリに出すことを確かめ、戻すコミットの差分がその分だけであることを確かめる (d) Actions の使用量の見込み（1日の分数・月の分数）を書く。#564 に、平野さんに頼む run-daily の手動実行（Actions の「Run workflow」、ブランチは work/1205-wkp、`scheduled` は付けない、起動のリンク https://github.com/retroeater/mj/actions/workflows/run-daily.yml ）と、そのとき確かめること（新しいジョブの結論、ほかのジョブとの順序）をコメントする（本文・状態・ラベルは変えない）。そこで判断待ちで止まる

## 止まる条件
- 同じ論点の open issue が #564 以外にある、他セッションの着手中コメントがある
- Worker のテストが cloudflare の今の状態で落ちる（落ちたテストの名前を書いて止まる。直さない）
- 未マージの work/ ブランチが run-daily.yml・check-assets.yml の同じジョブ・段を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く）
- 確かめ (a)〜(c) のどれかが通らない（一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない）
- 差分に、手順1で洗った古い記述の箇所・足した・変えたワークフローとテスト・docs/decisions/automation.md・このログ以外が入った

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1205-WKP-33.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 0. 着手前の確認

- ログの「指示」欄の末尾は指示文の最後の行（「不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。」）と一致
- 同じ Chat-Ref のコミット: なし。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし
- work/1205-wkp: WKP-32 のマージ済み（cloudflare 5001d2a10 と同じ）。origin/cloudflare の上でそのまま続けた

### 1. 調べたこと

- 同じ論点の issue: Worker のテストを CI で回す課題は #564 にだけある（#711 の残りとして移したもの）。ほかに open の issue なし。#564 の最近のコメントはこのシリーズのもので、他セッションの着手中コメントなし
- 未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare`）で、cloudflare との差に対象のファイルがあるもの:

| ブランチ | ファイル | 中身 | 判断 |
| --- | --- | --- | --- |
| origin/work/1115-rsc-autowrite | `.github/workflows/run-daily.yml` | ジョブ saikyo の `needs: [sns, sokuho]`・sokuho の `issues: write`・冒頭のコメント | 別のジョブ。止まらない（取り込むときに冒頭のコメントが近い） |
| origin/work/1115-rsc-autowrite | `docs/decisions/automation.md` | 末尾の追記（CHAT-1115-RSC-31） | 末尾の追記どうし（衝突の解き方は決まっている） |
| origin/work/1103-ryo5 | `docs/notes/github-actions.md` | 1行（2026-11-03） | 別の箇所 |

  check-assets.yml・CLAUDE.md を変えている未マージのブランチはなし

- Worker のテスト（cloudflare 5001d2a10 の上、ローカルの Node v22、依存なし、package.json なし）:

| Worker | テストのファイル | 件数 | 所要 | 成否 |
| --- | --- | --- | --- | --- |
| ask | 25 | 257 | 約5.4秒 | すべて通った |
| pros-redirect | 1 | 7 | 約0.1秒 | すべて通った |
| scheduler | 2 | 47 | 約0.1秒 | すべて通った |

  前提の「31件の .mjs」は test/ の下の .mjs の数で、テストのファイル（`*.test.mjs`）は28、残り3つは補助（`cross-body.mjs`・`fake-d1.mjs`・`frozen.mjs`）。まとめて `node --test workers/*/test/*.test.mjs` で 311件・約5.8秒

- `workers/` を書くワークフローとジョブ（`git grep` と `scripts/regenerate.py` の対応表から。`ask_data*` → `workers/ask/data*.json`、`pro_pages` → `workers/pros-redirect/data.json`）:

| 起動 | ジョブ | 呼ぶ本 | 書く workers/ |
| --- | --- | --- | --- |
| run-daily | live | update-live-channel → regenerate-page（`live_pages title_pages pro_pages ryoei_pages top_page ask_data_schedule`） | ask/data-schedule.json・pros-redirect/data.json |
| run-daily | sns | update-sns-book → regenerate-page（`all`） | ask/data*.json・pros-redirect/data.json（例: e7410ae9d が data-wrcr.json を進めた） |
| run-daily | saikyo | regenerate-saikyo → regenerate-page（`saikyo_pages pro_pages ask_data_schedule`） | ask/data-schedule.json・pros-redirect/data.json |
| run-weekly | youtube | fetch-youtube → regenerate-page（`all`） | ask/data*.json・pros-redirect/data.json |
| push（生成スクリプトの変更） | regenerate-page | — | 変えたページの分 |

  run-daily の logpage は log_pages だけで workers/ を書かない。前提の「live の後に置く」は実物では live・sns・saikyo の3つ。新しいジョブは builds と同じ needs（すべての本の後）にした。run-weekly の youtube の後の進みは翌朝の run-daily で拾う

- docs/notes/github-actions.md「ワークフローを変更したとき」を読んだ。run-daily.yml は既定ブランチにあるので作業ブランチで手動実行できる。新しいワークフローのファイルは足さず、部品（composite action）にしたので、404 になる初回の扱いは当たらない
- 古くなる記述（`git grep` で洗った）: CLAUDE.md の「（CI では回っていない）」の行、docs/notes/github-actions.md の check-assets の行・run-daily の項（`logs` の needs）・共通の部品・権限の表。check-assets.yml の冒頭のコメントはテストの段に触れておらず古くならない（直さない）。docs/notes/security.md・scheduler-worker.md・ask-worker.md の `node --test 'workers/…'` は手で回すときの書き方で、古くならない

### 2. 作ったもの（d0dea4f24）

- 常設 issue #713「Worker のテストの失敗（毎朝の運行）」を起票（#572 の形。ラベル「分野: 自動化」「種類: 常設」、どちらもあった。#564 の sub-issue に登録）
- 部品 `.github/actions/worker-tests`（`action.yml`・`report.js`・`test/report.test.js`）: `node --test` を spec（ログ）と TAP（ファイル）の2つの出力で回し、`report.js` が TAP の `not ok` から落ちたテストの名前と場所を拾う（落ちた describe・TODO・SKIP・エラーの本文の中の行は除く）。落ちたら本文を実行サマリに出し、出力 `body`（base64）で返す。入力 `fail` が真なら段を失敗にする。issue は書かない
  - `report.js` のテストを書いたとき、最初の形（YAML の塊を読み飛ばさない）ではエラーの本文の中の `not ok` の行を拾って、テスト「…YAML の中の行は外す」が落ちた。読み飛ばす形に直して通った
- check-assets.yml: 「共通の部品のテスト」に `worker-tests` のテストを足し、その後に段「Worker のテスト」（`fail: 'true'`）
- run-daily.yml: ジョブ `workers`（needs は builds と同じ12本、`!cancelled()`、contents: read、checkout は `ref: github.ref_name`・`persist-credentials: false`）と `workers_notice`（`workers` の後、予約の起動で本文があるときだけ。issues: write だけで checkout しない。`DETECT_ISSUE: '713'` に `gh issue comment`。#572 の `abema_notice` と同じ形）。`logs` を `needs: [builds, workers, workers_notice]` に
- CLAUDE.md の行を「`workers/<名前>/test/`は check-assets（作業ブランチへの push）と毎朝の run-daily が回す（#713）」に（ワークフローで確かめるようにした規則は参照だけ残す、#492）。docs/notes/github-actions.md を合わせた。決定を docs/decisions/automation.md に記録
- テスト: Python 2676件 OK、node の共通の部品 48件（worker-tests の 7件を含む）・Worker 311件すべて通った

### 3. 確かめ

- (a) push（5c7a0b083）の check-assets https://github.com/retroeater/mj/actions/runs/47474271604 : success。段「共通の部品のテスト」48件 pass、段「Worker のテスト」success（ランナーの Node v24.22.3、311件 pass・fail 0、段の所要 17秒）
- (b) 新しいワークフローのファイルは足していない（部品と既存の2本の変更）。足した部品を単体で動かす check-assets を作業ブランチで手動実行 https://github.com/retroeater/mj/actions/runs/47474411793 : success。run-daily のジョブ `workers` は平野さんの手動実行で確かめる（指示の決定どおり、自分では起動していない）
- (c) 一時コミット bff0e9326（`workers/pros-redirect/test/redirect.test.mjs` の期待値を1つ `/pro/TEMP-FAIL/` に変え、check-assets に `workers_notice` の本文の受け渡しを `gh issue comment` の代わりに echo とサマリにした一時の段を足した）の check-assets https://github.com/retroeater/mj/actions/runs/47475060957 : failure（段「Worker のテスト」が failure、`::error::Worker のテストが落ちた`）。一時の段は success で、本文「### Worker のテストが落ちました（1件）／- 在籍者でない名前・表に無い名前・空はトップ（`workers/pros-redirect/test/redirect.test.mjs:18:1`）／実行: …/runs/47475060957」をログとサマリに出した。#713 のコメント数は 0 のまま
  - 戻すコミット b251705ba（`git revert`）: `git diff bff0e9326^ HEAD` は空、`diff <(git diff bff0e9326^ bff0e9326) <(git diff HEAD bff0e9326)` は一致（戻す差分は一時の分だけ）。戻した後の check-assets https://github.com/retroeater/mj/actions/runs/47475156127 : success
- (d) Actions の使用量の見込み（mj は private。ジョブごとに1分へ切り上げ）:
  - run-daily: ジョブ `workers` は checkout（深さ1）とテスト約17秒で1分に収まる見込み → 1日 1分、月 約30分。落ちた朝は `workers_notice` が +1分。run-daily は今 1日 約39分（docs/notes/github-actions.md「Actions の使用量」）なので約 +2.5%
  - check-assets: 1回 +17秒。直近200回（2026-12-02〜04）の所要に17秒を足して切り上げ直すと 329分 → 402分（1回あたり +0.37分）。11月の実行は 970回なので、月 約 +350分
  - 合計 月 約 +380分（含まれる 3,000分を超えた分は1分 $0.006 で 約 $2.3）。check-assets の分が大きい。所要はランナーの Node で ローカル（約6秒）の約3倍

### 4. 自己レビュー（新しい文脈のサブエージェント、2回）

1回目（origin/cloudflare...61740eba1 の差分。要修正なし・提案5件。サブエージェントは Python 2676件・node 48件・Worker 311件を回し、作り物の TAP〈describe・フック・入れ子・TODO・SKIP・タイムアウト・import できないファイル・差分〉を Node 22 で report.js に食わせた。zizmor で増えたのは self-repository〈low〉2件だけ）:

| 指摘 | 扱い |
|---|---|
| check-assets で Worker のテストが落ちると後ろの Python のテストが skipped になり結果が隠れる（実行 47475060957）。データの進みで cloudflare の上で落ちた日は、取り込んだ作業ブランチの check-assets がすべて落ち、マージが止まる | 直した（d6ceffa63。段を Python のテストの後ろへ）。マージが止まる帰結は決定どおりで、#564 のコメントと「判断が必要なこと」に書いた |
| report.js の YAML の塊が、エラー本文の中の差分の省略 `...` で閉じ、本文中の `not ok` 行を拾う | 直した（d6ceffa63。`---` と同じ字下げの `...` だけで閉じる）。足したテストは直す前のコードで2件落ちることを確かめた |
| checkout の `ref: github.ref_name` を既存の本と同じ `github.ref` に | 直した（d6ceffa63。github-actions.md も） |
| 本文の「すること: #713 …」が check-assets のサマリにも出て、案内がずれる。番号が2か所にある | 直した（d6ceffa63。行を外した。知らせは #713 自身に付くので要らない） |
| docs/notes/security.md の道具の表の「Worker のテスト」の行（ask と scheduler だけ・1秒未満）が実物（3つの Worker・約6秒）と合わない | 見送り（差分の外。この指示の差分の範囲に入らない。「判断が必要なこと」に書いた） |

2回目（d6ceffa63 の差分だけ。要修正なし・提案1件。サブエージェントは直す前の report.js に新しいテストを当てて2件落ちること、Node 22 の実の TAP で偽の `not ok` を拾わないことを確かめた）:

| 指摘 | 扱い |
|---|---|
| github-actions.md の check-assets の行のテストの並びが段の順（共通の部品 → Python → Worker）と合わない | 直した（b0a54bb13、docs のみ） |

- d6ceffa63 の check-assets https://github.com/retroeater/mj/actions/runs/47475805255 : success（共通の部品・Python・Worker のテストの順にすべて success）

### 5. #564 へのコメント

- https://github.com/retroeater/mj/issues/564#issuecomment-7431472787 （作業ブランチの run-daily の手動実行の依頼と、そのとき確かめること）。#564 の状態（open）とラベル（分野: 自動化・分野: 整理・保守）は前後で変わらない
- ここで判断待ちで止まる

## 報告

- 状態: 判断待ち / 続き: CHAT-1205-WKP-34
- ブランチ: work/1205-wkp
- ログ: https://github.com/retroeater/mj/blob/work/1205-wkp/docs/logs/CHAT-1205-WKP-33.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1205-wkp
- 確認用URL: https://github.com/retroeater/mj/actions/workflows/run-daily.yml （作業ブランチ work/1205-wkp で、`scheduled` なしで Run workflow）
- マージ: 未（指示の「マージ: 判断待ちで止まる」のとおり）
- issue: #564（コメント https://github.com/retroeater/mj/issues/564#issuecomment-7431472787 ）・#713（起票。常設の知らせ先、#564 の sub-issue）
- 判断が必要なこと:
  - 作業ブランチ work/1205-wkp での run-daily の手動実行（`scheduled` なし）と、その結果を見てのマージの承認。見る点は #564 のコメント（`workers` が success でほかの本の後に始まる・`workers_notice` が skipped・`logs` がその後・#713 にコメントが無い）
  - データの進みで cloudflare の上の Worker のテストが落ちた日は、cloudflare を取り込んだ作業ブランチの check-assets がすべて失敗し、直すまでほかの指示のマージも止まる（決定どおり。自己レビューの指摘）
  - Actions の使用量は月 約 +380分（check-assets 約 +350分・run-daily 約 +30分、約 $2.3）の見込み
  - docs/notes/security.md の道具の表の「Worker のテスト」の行（ask と scheduler だけ・1秒未満）が実物（3つの Worker・約6秒）と合わない。差分の範囲の外なので直していない
- 未確認の項目: run-daily のジョブ `workers`・`workers_notice` の実際の動き（平野さんの手動実行で確かめる。予約の起動で落ちた朝の #713 へのコメントは、マージの後に落ちる朝が来るまで確かめられない）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj a64d340e）: https://github.com/retroeater/mj-logs/tree/main/guide/a64d340e

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/a64d340e/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/a64d340e/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/a64d340e/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/a64d340e/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/a64d340e/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/a64d340e/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/5001d2a1.md
