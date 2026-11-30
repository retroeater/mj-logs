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

### 0. 着手前の確認

- 「指示」欄の末尾は指示文の最後の行と一致。同じ Chat-Ref のコミットは無い。冒頭の雛形の行（Chat-Ref・マージ・貼る時機・共通手順）はそろっている。読むだけの指示で 0章ゲートは対象外
- 作業ブランチ: work/1130-prp-s8 はローカルにもリモートにも無かったので `git checkout -b work/1130-prp-s8 origin/cloudflare`（06fffb55b）。ログを先に push（ca95531b9）
- 本番（ryoei.pro）へのリクエストは0件。読んだのはリポジトリと GitHub Actions の実行・ジョブ・ログ（`gh api`）

### 1. 前提の確かめ（ファイルと行、origin/cloudflare 06fffb55b）

- 前提1 は合っている: `.github/workflows/update-sns-book.yml` の job `regenerate`（124〜132行）は `if: needs.update.outputs.pages_changed == 'true'` で `regenerate-page.yml` を `target_page: all` で呼ぶ。`scripts/regenerate.py` の `RUN_LAST = ("pro_pages", "ask_data_schedule", "top_page")`（118行）で、`all` では saikyo_pages の後に pro_pages が動く
- 前提2 は合っている: `scripts/generate_pro_pages.py` の `load_saikyo_plans()`（337〜343行）は生成物 `saikyo/players/index.html` の `saikyo_players_data` を読む。毎朝の `run-daily.yml` の並びは `live`（43行、`update-live-channel.yml`。job `regenerate` が `target_page: live_pages title_pages pro_pages ryoei_pages top_page ask_data_schedule`）→ `sns`（54〜60行、`needs: live`）→ `saikyo`（83〜89行、`needs: sns`、`regenerate-saikyo.yml` は `target_page: saikyo_pages` だけ、148行）。pro/ は saikyo/ より先に作り直される
- 前提3: 月の含まれる分は 3,000分（`docs/notes/github-actions.md`「Actions の使用量」の morning.md の行と `scripts/actions_usage.py` の定数の記述）
- Sheets API の読み取りの上限（429）は #662 で対策して閉じた（`docs/notes/google-cloud.md`。キャッシュ〈同じ再生成の中で前のページが読んだ結果〉と、読まずに終わる条件）

### 2. 実行の記録（直近30日、cloudflare の run-daily.yml 30回: 2026-11-01〜11-30 の毎朝 04:00）

SNS ブックの更新で `pages_changed` が真（job `sns / regenerate / regenerate` が動いた）だった日は17日。その日のうちに、SNS の全ページ作り直し（同じジョブの時間帯）で pro/ の生成物が変わったコミット:

| 日（JST） | pro/ のコミット | pro/ の変わったファイル | 差分の中身 |
|---|---|---|---|
| 11-02 | なし（pro/ に差分なし） | 0 | — |
| 11-03 | cf7053c8e（04:18） | 4 | X の写真の URL の行 10 |
| 11-07 | f451ca9f8（04:11） | 3 | 写真の URL 6 |
| 11-08 | 65cdd58e1（04:09） | 3 | 写真の URL 6 |
| 11-09 | 69469d948（04:11） | 3 | 写真の URL 6 |
| 11-10 | 9df3ca3ca（04:10） | 4 | 写真の URL 10 |
| 11-15 | 6891686c9（04:10） | 3 | 写真の URL 6 |
| 11-16 | 6272db913（04:10） | 3 | 写真の URL 6 |
| 11-17 | 2e4dd08c7（04:10） | 3 | 写真の URL 6 |
| 11-18 | なし（pro/ に差分なし） | 0 | — |
| 11-19 | 38bf35ca6（04:11） | 3 | 写真の URL 6 |
| 11-20 | なし（pro/ に差分なし） | 0 | — |
| 11-21 | e8c14af9e（04:09） | 3 | 写真の URL 6 |
| 11-25 | 2a1c87497（04:11） | 4 | 写真の URL 10 |
| 11-26 | c19c2147d（04:11） | 4 | 写真の URL 10 |
| 11-27 | 888add4c6（04:10） | 4 | 写真の URL 10 |
| 11-29 | 6591c16c1（04:11） | 3 | 写真の URL 6 |

- 「写真の URL」は差分の行のうち `pbs.twimg.com` を含む行（足した行と消した行の和）。SNS の ID（x.com・note.com・YouTube のリンク）の差分は30日で0行。**SNS の値は、変わった日の朝のうちに pro/ に出ている（遅れなし）**
- 調べ方: 毎朝の実行のジョブ（`actions/runs/<id>/jobs`）の始まりと終わりと、`git log origin/cloudflare -- pro/` のコミットの時刻を突き合わせた

最強戦の予定が pro/ に遅れて出た例（`saikyo/players/index.html` か `pro/plans.json` を変えた cloudflare のコミットを 2026-10-31 から古い順に全部たどり、各コミットの時点の `saikyo_players_data` から `generate_pro_pages.saikyo_plans()` で作った在籍者の最強戦の予定と、同じ時点の `pro/plans.json` の最強戦の行を比べた）: 3回・12行

| 最強戦の作り直し（saikyo/） | 起動 | 出た予定 | pro/plans.json に出たコミット | 遅れ |
|---|---|---|---|---|
| 9de2db7b0（11-13 11:18） | 昼の作り直し（起動の run は特定できず） | 佐藤凌 11-15 全日本プロ選手権 ベスト8 A卓 | d1a3ab3c8（11-13 13:23、live/ の作り直し） | 2.1時間 |
| 7145b5a8f（11-28 11:34） | 「最強戦の再生成」の手動実行（run 46098597449） | 11-29 ザ・リベンジ～文豪合戦 ベスト8 A卓・B卓の4名 | 9961c3db3（11-29 04:07、翌朝の live/ の作り直し） | 16.5時間 |
| 7e2e63661（11-29 21:13） | 「最強戦の再生成」の手動実行（run 46261026607） | 12-13 ファイナルトーナメント 1st Stage ベスト16 の7名 | a27ab3715（11-30 00:08、live/ の作り直し） | 2.9時間 |

- **毎朝の並び（04:09〜04:11 の最強戦の作り直し）で遅れた例は30日で0回**（その時刻の saikyo/ のコミット 4回〈11-18・11-20・11-25・11-26〉は、どれも在籍者の未来の卓が0件）。遅れはどれも、昼・夜に最強戦だけを作り直したときで、次に pro/ が作り直されるまで（次の live/ の作り直し。手動・翌朝）続いた
- 未解消（今も pro/ に出ていない行）は0件

### 3. 所要時間（直近30日の毎朝の実行のジョブの実測）

| ジョブ | 回数 | 中央値 | 最大 | 課金（1分に切り上げ）の30日の計 |
|---|---|---|---|---|
| `live / regenerate`（pro_pages を含む6ページ） | 30 | 113秒 | 379秒 | 77分 |
| `sns / regenerate`（all。動いた日だけ） | 17 | 189秒 | 636秒 | 78分 |
| `saikyo / regenerate`（saikyo_pages だけ） | 30 | 69.5秒 | 108秒 | 53分 |

- ページごとの生成の秒と Sheets API の呼び出し（ジョブのログの `Sheets API の呼び出し:` の行）: 毎朝の live の中の `pro_pages` は 10.3秒・12回（live_pages の読んだ結果のキャッシュ 22回に当たる、11-30 の朝）。単独で `pro_pages` だけを作り直した実行（run 46357849019、11-30、作業ブランチ）は生成 14.2秒・34回（キャッシュなし）、ジョブ全体 83秒（checkout 24秒・lastmod の付け直し 33秒を含む）。最強戦の作り直しの中の `saikyo_pages` は 27回
- `regenerate-page.yml` の手動実行（30日で226回）は、一覧の API に入力 `target_page` が出ないので、pro_pages だけの実行を全部は拾えなかった。単独の pro_pages の実測は上の1回（**要確認: 回数を増やすなら、ジョブのログを1本ずつ読む**）

案ごとの見積もり（実装はしない）:

| 案 | 中身 | 毎朝に増える分 | 30日に増える分（月の 3,000分に対して） | Sheets API | 直る遅れ | 変えるファイル |
|---|---|---|---|---|---|---|
| A | `run-daily.yml` に、`saikyo` の後に `regenerate-page.yml`（`target_page: pro_pages`）を呼ぶ job を足す | 約83秒のジョブ1本 → 課金 2分（単独の実測1回から） | 約60分（2%） | +34回（キャッシュなし。#662 の対策の後で 429 の待ちは30日の毎朝のログで0回の範囲） | 毎朝の最強戦の作り直しで出た卓だけ（30日で0回）。昼・夜の手動の作り直しの遅れ（3回）は直らない | `.github/workflows/run-daily.yml`、`docs/notes/github-actions.md` |
| B | `regenerate-saikyo.yml` の `target_page` を `saikyo_pages pro_pages` にする（同じジョブの中で saikyo の後に pro/。`RUN_LAST`） | 生成 約14〜25秒（ジョブは1本のまま） | 課金 +7〜8分（30日の実測の秒に 15〜25秒を足して切り上げ直した数。40秒なら +16分） | 同じジョブで +34回（saikyo の 27回と合わせて約60回） | 毎朝の分と、手動の「最強戦の再生成」の分（30日の3回のうち2回は手動実行と特定、1回は起動が特定できず） | `.github/workflows/regenerate-saikyo.yml`、`docs/notes/github-actions.md`・`docs/notes/pro-pages.md` |
| C | 変えない | 0 | 0 | 0 | 直らない（遅れは次の pro/ の作り直しまで。翌朝の 04:0x までで最大およそ17時間〈30日の最大 16.5時間〉） | なし |

- 補足: どの案でも、`ask_data_schedule`（AI 検索の予定の答え。生成のときに `pro/plans.json` を読む）は次の live/ の作り直しまで古いまま。top/ のお気に入りの予定は、開いたときに `pro/plans.json` を読むので、pro/ が作り直された時点で新しくなる
- A・B ともワークフローの変更なので、入れるときは `docs/notes/github-actions.md`「ワークフローを変更したとき」のとおり作業ブランチで手動実行して確かめる
- 上の秒・分はどれも実測から（B の +15〜25秒は、単独の pro_pages の生成 14.2秒〈キャッシュなし〉と、毎朝の live の中の 10.3秒から置いた幅で、ジョブに入れての実測ではない）

### 4. 決定の記録

- docs/decisions/pros.md に「2026-11-30（CHAT-1130-PRP-24）」を足し、CHAT-1130-PRP-22 の S8 の行に「→ 置き換え」を付けた。docs/decisions/automation.md の PRP-22 の参照の行にも同じ印を付け、参照の見出しを足した

### 5. マージ

- cloudflare（06fffb55b）が作業ブランチの祖先であることと、変えたのが docs/logs・docs/decisions だけであることを確かめ、`git push origin work/1130-prp-s8:cloudflare` で入れた（06fffb55b..d51c75f4a）

## 報告

- 状態: 判断待ち / 続き: CHAT-1130-PRP-27
- ブランチ: work/1130-prp-s8
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1130-PRP-24.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1130-prp-s8
- 確認用URL: なし（docs のみ）
- マージ: 済（docs/logs・docs/decisions のみ。SHA は経過の末尾）
- issue: #641（この指示ではコメントしていない）
- 判断が必要なこと:
  - 事実: SNS の値（写真の URL）は変わった日の朝のうちに pro/ に出る（17日で遅れ0）。最強戦の予定は毎朝の並びでは30日で遅れ0回で、遅れたのは昼・夜に最強戦だけを作り直した3回（2.1・16.5・2.9時間）
  - 案: A 毎朝 saikyo の後に pro_pages の job を足す（+約60分/30日、手動の作り直しの遅れは直らない）／B 最強戦の再生成のジョブに pro_pages を足す（+約7〜8分/30日、毎朝と手動の両方が直る）／C 変えない（最大およそ17時間の遅れのまま）
  - どの案にするか（A・B はワークフローを変えるので、別の指示で作業ブランチの手動実行で確かめてから入れる）
- 未確認の項目: 単独の pro_pages のジョブの所要は1回の実測（83秒）だけ。B の増える秒（15〜25秒）は見積もりで、ジョブに入れての実測ではない。11-13 11:18 の最強戦の作り直しの起動の run は特定できなかった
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
