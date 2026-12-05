# CHAT-1206-LVP-80

- 着手日時: 2026-12-06
- 対象issue: なし
- ブランチ: work/1206-lvp
- 着手時HEAD: 846f456dd4

## 指示

【Claude作成】Claude Code 向け指示：12/4〜12/6 の毎朝の再生成のコミットで、Workers Builds（mj・mj-ask）が成功しているかを確かめる（調査だけ）
Chat-Ref: CHAT-1206-LVP-80
マージ: ドキュメントのみ（ログ）なので完了報告のうえ cloudflare へ入れてよい
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1206-lvp を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1206-lvp origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
AIC 系列からの知らせ（2026-12-03）: live/ の再生成のコミット d3424b3f3（2026-12-02 19:06 UTC）で、Workers Builds の mj と mj-ask が失敗した（mj-ask は Cloudflare 側の一時的な不調の見込みで、平野さんが画面でやり直して成功。根拠は CHAT-1203-AIC-59 のログの `## 経過`）。その後の毎朝の再生成で、同じ失敗が続いていないかを確かめる。読むだけで、ビルドのやり直しやコードの変更はしない。

### 決定（2026-12-03、平野さん）
- なし（AIC 系列の依頼による確認。続けて失敗していれば、平野さんに知らせる）

### 前提（チャット側。平野さんの決定ではない）
- 毎朝の運行（run-daily.yml）は 12/4・12/5・12/6 の 04:00 JST の回がどれも success（mj-logs の actions/status.md、2026-12-06 04:18 JST の書き出し）
- check-run の読み方は docs/notes/cloudflare.md の「チャット側が成否を確かめるとき」と「ビルドが Cloning で失敗したとき」（Worker ごと・本番とプレビューの別で複数付く）

## 手順
1. CHAT-1203-AIC-59 のログの `## 経過` の表を読み、d3424b3f3 と 00c214b7e の check-run の記録をこのログに引用する
2. origin/cloudflare の 2026-12-03 15:00 UTC（12/4 00:00 JST）以後のコミットのうち、Workers Builds の check-run が付いたものを全部挙げる（再生成のコミット〈`chore: regenerate` など〉と、それ以外のマージを分けて書く）。コミットごとに、`Workers Builds: mj` と `Workers Builds: mj-ask` の本番の check-run の結論・完了時刻・Build ID を表にする（略さず全件。付いていないものは「なし」と書く）
3. failure・cancelled・timed_out が1件でもあれば、Worker 名・Build ID・本番かプレビューか・コミット・check-run の出力（`.output.summary` と `.output.text` の失敗の行）をログに書く。ビルドのやり直しはしない。続けて失敗しているか（同じ Worker で2回以上）を `## 報告` の「判断が必要なこと」に書く

## 止まる条件
- check-run を読む手段（GitHub MCP・`gh api`）が無い・権限が無い。別の手段は試さずに止まる
- 手順2の範囲に、check-run が付いていると見込まれるコミット（docs 以外を変えた cloudflare への push）が1件も無い

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、行が無くても完了報告のうえマージしてよい）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1206-LVP-80.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 同じ Chat-Ref のコミット: 無し（`git log --all --grep='CHAT-1206-LVP-80'`、`CHAT-*-LVP-80` も無し）。LVP は既存のチャットの80番
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし
- 作業ブランチ: work/1206-lvp はローカル・リモートとも無かったので `git checkout -b work/1206-lvp origin/cloudflare`（846f456dd）
- 0: ログの「指示」欄の末尾は指示文の最後の行と一致
- 指示文に着手・コメントの対象の issue は無い。調査だけなので 0章ゲートは対象外
- check-run は `gh api repos/retroeater/mj/commits/<sha>/check-runs` で読めた（止まる条件に当たらない）

### 手順1: CHAT-1203-AIC-59 の記録（`## 経過` の参考の表から引用）

| SHA | 時刻（UTC） | 件名 | `workers/ask/` を変えたか | Workers Builds の check-run |
|---|---|---|---|---|
| d3424b3f3 | 2026-12-02 19:06:39 | chore: regenerate live/ _redirects …（6a3314656 の後で `workers/ask/` を変えた唯一のコミット。`workers/ask/data-schedule.json`） | 変えた | mj: failure（19:37:57）・mj-ask: success（2026-12-03 04:53:22） |
| 00c214b7e | 2026-12-02 19:10:54 | chore: regenerate workers/ask/data.json … | 変えていない（件名に挙がるが差分なし） | mj: success |

- 同じログの注記: 「d3424b3f3 の mj-ask の success（04:53 UTC）は、平野さんが画面でやり直した分の見込み（この指示の範囲外）」

### 手順2: 2026-12-03 15:00 UTC 以後の cloudflare のコミットの Workers Builds

読み方:

- 対象: `git log origin/cloudflare --since='2026-12-03T15:00:00Z'`（コミットの日時。2026-12-05 22:20 UTC に fetch した時点の 846f456dd まで）543件。全件の check-run を `gh api repos/retroeater/mj/commits/<sha>/check-runs?per_page=100` で読み、名前が「Workers Builds:」で始まる check-run が付いたのは233件（mj 232・mj-ask 18・mj-scheduler 6・mj-pros-redirect 1）。どのコミットも check-run は100本未満で、ページは1枚で足りた
- 状態はすべて completed（in_progress のまま残ったものは無い）。結論は success と failure だけで、cancelled・timed_out は0件。failure は `Workers Builds: mj` の5件だけ
- 本番とプレビューの見分け（docs/notes/cloudflare.md「ビルドが Cloning で失敗したとき」）: 成功は `.output.summary` に `Preview URL` があればプレビュー、無ければ本番。失敗は summary が Build ID と Script の2行だけで見分けられないので、失敗の検知（check-build-failure.yml の notify）の判定を読んだ（下の手順3）
- 再生成のコミット（作者 github-actions[bot]、または件名が `chore: regenerate`）42件と、それ以外（セッションのコミット・マージ）191件に分けた。それ以外の多くは作業ブランチでプレビューとして作られ、後で cloudflare に fast-forward で入ったもので、本番の check-run は push の先頭のコミットにだけ付く（本番の mj が付いたのは56件、mj-ask は18件、本番が1本も無いのは174件）
- 毎朝の運行（04:00 JST）の再生成のコミット: 12/4 は 388656308（mj・mj-ask とも本番 success）、12/5 は c571e9db8（mj 本番 success、mj-ask は付いていない）と続く 168fc7987（`workers/ask/data*.json`、mj・mj-ask とも本番 success）、12/6 は 846f456dd（mj・mj-ask とも本番 success）。d3424b3f3 と同じ失敗は続いていない
- 表の「ほかの check-run」はプレビューと mj-scheduler・mj-pros-redirect。プレビューの URL は書かない（非公開の扱い）

#### 再生成のコミット（42件、古い順）

| コミット | 時刻（UTC） | 件名 | mj 本番（結論・完了時刻・Build ID） | mj-ask 本番 | ほかの check-run |
|---|---|---|---|---|---|
| 9a6ee9ac6 | 12-03 15:20 | chore: regenerate workers/ask/data.json workers/ask/data-jwrc.json wor… | success 12-03 15:21 `780b745d-cd92-48b8-862d-d8d54e4dc287` | success 12-03 15:21 `5cba42cd-ae17-4c19-ad38-efff3613d322` | - |
| 627da22a2 | 12-03 19:02 | chore: fetch live channel raw data | success 12-03 19:04 `914b3bbb-1376-4464-bb4a-e9cf60e2d01a` | なし | - |
| 388656308 | 12-03 19:07 | chore: regenerate live/ _redirects data/live_pages.json data/live_thum… | success 12-03 19:08 `897d4047-258d-4c3a-a634-fcfb2a50d592` | success 12-03 19:08 `c24df382-5642-490f-af20-d19072dff9ad` | - |
| e7410ae9d | 12-03 19:11 | chore: regenerate workers/ask/data.json workers/ask/data-jwrc.json wor… | success 12-03 19:12 `4b5ccdf4-f82a-4178-97f3-8fd8543bc0d6` | success 12-03 19:12 `0eb26beb-1107-415e-8a11-40b579a0ad27` | - |
| 26f41230e | 12-03 19:15 | chore: update broken image list via GitHub Actions | success 12-03 19:16 `f5e83bad-86c6-40fd-ba79-b73047912851` | なし | - |
| 2087d55f7 | 12-04 03:18 | chore: regenerate workers/ask/data.json workers/ask/data-jwrc.json wor… | success 12-04 03:19 `3165efd3-74c5-45d4-8359-086fa68f9d19` | なし | - |
| e628fbaa5 | 12-04 03:24 | chore: regenerate pro/ workers/pros-redirect/data.json via GitHub Acti… | なし | なし | mj プレビュー success |
| fa882bacb | 12-04 03:48 | chore: regenerate workers/ask/data.json workers/ask/data-jwrc.json wor… | success 12-04 03:49 `d5a7c125-477e-4906-8162-9c203e54e5bf` | なし | - |
| 71ba0bec4 | 12-04 03:54 | chore: regenerate title/ via GitHub Actions | なし | なし | mj プレビュー success |
| 986cc3016 | 12-04 04:17 | chore: regenerate pro/ workers/pros-redirect/data.json via GitHub Acti… | なし | なし | mj プレビュー success |
| b7aee6b57 | 12-04 04:31 | chore: regenerate title/ via GitHub Actions | success 12-04 04:35 `1f116bd9-e8ec-4b5f-95d0-e10d17378e47` | なし | - |
| 3c3863d40 | 12-04 04:44 | chore: regenerate pro/ workers/pros-redirect/data.json via GitHub Acti… | なし | なし | mj プレビュー success |
| 2672bbd8c | 12-04 07:37 | chore: regenerate pro/ workers/pros-redirect/data.json via GitHub Acti… | なし | なし | mj プレビュー success |
| 1711489cd | 12-04 08:07 | chore: regenerate pro/ workers/pros-redirect/data.json via GitHub Acti… | なし | なし | mj プレビュー success |
| 7e72ab3ea | 12-04 08:14 | chore: regenerate pro/ workers/pros-redirect/data.json via GitHub Acti… | なし | なし | mj プレビュー success |
| 37b5c69cb | 12-04 09:26 | chore: regenerate workers/ask/data.json workers/ask/data-jwrc.json wor… | success 12-04 09:27 `0aad3259-a8b6-4214-86a2-f63838ecbda1` | なし | - |
| 44c52eace | 12-04 09:55 | chore: regenerate saikyo/ via GitHub Actions | なし | なし | mj プレビュー success |
| add391252 | 12-04 10:45 | chore: regenerate pro/ workers/pros-redirect/data.json via GitHub Acti… | なし | なし | mj プレビュー success |
| d1390f704 | 12-04 11:14 | chore: regenerate pro/ workers/pros-redirect/data.json _redirects via … | なし | なし | mj プレビュー success |
| d746e139a | 12-04 12:01 | chore: regenerate houou/ ouka/ jwrc/ wrcr/ saikyo/ pro/ workers/pros-r… | なし | なし | mj プレビュー success |
| 0320ce3b6 | 12-04 12:25 | chore: regenerate r/ via GitHub Actions | なし | なし | mj プレビュー success |
| cd913d5c3 | 12-04 12:28 | chore: regenerate r/ via GitHub Actions | なし | なし | mj プレビュー success |
| 2a1ceb9d9 | 12-04 12:39 | chore: regenerate pro/ workers/pros-redirect/data.json _redirects via … | なし | なし | mj プレビュー success |
| dc5504f05 | 12-04 14:46 | chore: regenerate pro/ workers/pros-redirect/data.json _redirects via … | なし | なし | mj プレビュー success |
| ca7ca2c67 | 12-04 15:06 | chore: regenerate houou/ ouka/ jwrc/ wrcr/ saikyo/ title/ live/ _redir… | なし | なし | mj プレビュー success |
| 688814ae7 | 12-04 15:11 | chore: regenerate pro/ workers/pros-redirect/data.json _redirects via … | なし | なし | mj プレビュー success |
| 42326b946 | 12-04 15:24 | chore: regenerate workers/ask/data.json workers/ask/data-jwrc.json wor… | success 12-04 15:25 `d5d65e42-1f53-414c-83ad-5ad1cef3267d` | なし | - |
| d249dc0f3 | 12-04 19:02 | chore: fetch live channel raw data | success 12-04 19:03 `0eca0b7c-1b91-4621-9f94-d0b048a4ddd4` | なし | - |
| c571e9db8 | 12-04 19:09 | chore: regenerate live/ _redirects data/live_pages.json data/live_thum… | success 12-04 19:10 `60fc78b2-fe95-43be-a27c-4824edfd4734` | なし | - |
| 168fc7987 | 12-04 19:14 | chore: regenerate workers/ask/data.json workers/ask/data-jwrc.json wor… | success 12-04 19:14 `abb746bb-b8b3-4fca-bca7-b45396f60a8e` | success 12-04 19:14 `8192b053-2460-4372-9024-367c9d9c9ca2` | - |
| df47b8a6e | 12-04 23:42 | chore: regenerate pro/ workers/pros-redirect/data.json _redirects via … | なし | なし | mj プレビュー success |
| d18e4940a | 12-05 00:14 | chore: regenerate pro/ workers/pros-redirect/data.json _redirects via … | なし | なし | mj プレビュー success |
| b7cce8651 | 12-05 02:48 | chore: regenerate pro/ workers/pros-redirect/data.json _redirects via … | なし | なし | mj プレビュー success |
| e000b1100 | 12-05 04:31 | chore: regenerate pro/ workers/pros-redirect/data.json _redirects via … | なし | なし | mj プレビュー success |
| 100dd9b11 | 12-05 05:03 | chore: regenerate saikyo/ pro/ workers/pros-redirect/data.json _redire… | success 12-05 05:04 `f4b32506-41a4-4bc1-b8d9-9c6138f44326` | なし | - |
| 46b2c35a7 | 12-05 05:11 | chore: regenerate pro/ workers/pros-redirect/data.json _redirects via … | なし | なし | mj プレビュー success |
| e91d4369c | 12-05 05:30 | chore: regenerate live/ _redirects data/live_pages.json data/live_thum… | なし | なし | mj プレビュー success |
| dacb40330 | 12-05 05:43 | chore: regenerate pro/ workers/pros-redirect/data.json _redirects via … | なし | なし | mj プレビュー success |
| 59b0e99ed | 12-05 06:10 | chore: regenerate pro/ workers/pros-redirect/data.json _redirects via … | なし | なし | mj プレビュー success |
| dfa24757d | 12-05 14:41 | chore: regenerate pro/ workers/pros-redirect/data.json _redirects via … | なし | なし | mj プレビュー success |
| 9d7a020c0 | 12-05 19:02 | chore: fetch live channel raw data | success 12-05 19:04 `16d3f081-3935-4c40-a609-fc54da0efe50` | なし | - |
| 846f456dd | 12-05 19:06 | chore: regenerate live/ _redirects data/live_pages.json data/live_thum… | success 12-05 19:07 `87582bf7-2da7-4508-823d-25f086b8c75d` | success 12-05 19:07 `3a6ebef2-2e8d-47fc-b217-1c063af44d3e` | - |

#### それ以外のコミット（191件、古い順）

| コミット | 時刻（UTC） | 件名 | mj 本番（結論・完了時刻・Build ID） | mj-ask 本番 | ほかの check-run |
|---|---|---|---|---|---|
| a8f31210d | 12-03 15:16 | docs: log fix and tests for CHAT-1204-PRP-55 | success 12-03 15:18 `d919b920-9a2d-48c0-8870-3fdd11792198` | success 12-03 15:18 `79c778e5-ffca-49ae-9feb-00d662a0ac93` | mj-scheduler success |
| cd74d057a | 12-03 15:21 | Merge remote-tracking branch 'origin/cloudflare' into work/1203-trp | なし | なし | mj プレビュー success |
| fcf4bcb4c | 12-03 15:30 | docs: report results for CHAT-1204-PRP-55 | なし | なし | mj プレビュー success |
| 986a68e22 | 12-03 17:24 | fix: read pro book panel by registered name and guard sheets | なし | なし | mj プレビュー success |
| 38fcc8080 | 12-03 17:29 | docs: report CHAT-1204-PRP-56 (stopped at sheet check) | なし | なし | mj プレビュー success |
| 746bb548a | 12-03 17:35 | docs: describe per-card restore and press flags on saikyo/vs/ | なし | なし | mj プレビュー success |
| f598b08ee | 12-03 17:42 | fix: recheck vs cards on pointercancel without press flags | なし | なし | mj プレビュー success |
| 6ebc284b5 | 12-03 17:46 | docs: clarify comments on vs press flags and their checks | なし | なし | mj プレビュー success |
| 25ae99d83 | 12-04 00:11 | docs: note the two workflows that pass push credentials per step | なし | なし | mj プレビュー success |
| 176bd989c | 12-04 00:14 | fix: give the live channel token only to a separate push step | なし | なし | mj プレビュー success |
| 5e3c24e23 | 12-04 00:21 | docs: log manual runs, zizmor counts and review for CHAT-1204-PCR-01 | なし | なし | mj プレビュー success |
| 844ef82fd | 12-04 03:15 | docs: record merge prep in CHAT-1204-TRP-07 log | success 12-04 03:16 `b717729b-c583-4622-adc4-a36d414c04ca` | success 12-04 03:16 `ad44cb49-9fd7-4c64-81c8-9473d614ca72` | mj-scheduler success |
| 9989cc5b6 | 12-04 03:20 | feat: split co-authors, resolve aliases and skip hidden book rows | なし | なし | mj プレビュー success |
| 70cb1e085 | 12-04 03:23 | docs: finish CHAT-1204-TRP-07 log and record decisions | なし | なし | mj プレビュー success |
| 6965fff6a | 12-04 03:29 | docs: log progress and the blocked step for CHAT-1204-PCR-02 | なし | なし | mj プレビュー success |
| fcc24ec23 | 12-04 03:35 | docs: report CHAT-1204-PCR-02 and stop for decisions | なし | なし | mj プレビュー success |
| fa2dd83ed | 12-04 03:44 | docs: log pre-merge checks for CHAT-1204-PRP-59 | success 12-04 03:46 `a2115203-e2ee-4985-81a0-8ef123c2f90d` | success 12-04 03:46 `69782780-bdf6-444f-9154-183f36db9902` | - |
| 9cd912e88 | 12-04 03:49 | docs: report CHAT-1204-PRP-59 and record decision | なし | なし | mj プレビュー success |
| 30fbb0b3b | 12-04 03:50 | test: read the latest term and year from the data in ask tests | なし | なし | mj プレビュー success |
| d465c80d8 | 12-04 03:51 | feat: show title/ search results as rows like other searches | なし | なし | mj プレビュー success |
| d0a8575e0 | 12-04 03:52 | test: derive the final asof and use made-up data for the no-final term | なし | なし | mj プレビュー success |
| 6d2179c43 | 12-04 03:53 | Merge remote-tracking branch 'origin/cloudflare' into work/1204-aic | success 12-04 03:54 `9cf676b5-8f8a-4630-833b-c211bede503c` | success 12-04 03:54 `ba45f1af-8f9e-4907-9680-6d20fa2a9319` | - |
| 54adb697a | 12-04 03:57 | fix: describe what hiding the empty result list avoids | なし | なし | mj プレビュー success |
| f26998d65 | 12-04 03:59 | fix: drop the hidden toggle on the empty result list | なし | なし | mj プレビュー success |
| d5f52b6bf | 12-04 04:06 | docs: start log for CHAT-1204-PRP-60 | なし | なし | mj プレビュー failure `b3e976b8-54fc-4378-adc9-e22b2ad0d275` |
| 2833f39d6 | 12-04 04:15 | feat: move pro calendar and compare entries to face icons | なし | なし | mj プレビュー success |
| 71d4fb1fb | 12-04 04:18 | docs: drop the removed today box from the pro/ page list | なし | なし | mj プレビュー success |
| dd7d922fe | 12-04 04:25 | docs: point CHAT-1204-PCR-03 log to its continuation | なし | なし | mj プレビュー success |
| 595116a67 | 12-04 04:26 | docs: record merge prep in CHAT-1204-TRP-09 log | failure 12-04 04:34 `459a2dc5-ad0c-4988-b1f2-210df3ffd5e1` | success 12-04 04:31 `f4602079-e91c-4f11-bfac-eaf24af9efc6` | - |
| dce383c6c | 12-04 04:32 | docs: separate PENDING jobs from the default-token steps | なし | なし | mj プレビュー success |
| 2837fcf08 | 12-04 04:35 | test: pin ask player-answer tests to data that won't advance | なし | なし | mj プレビュー success |
| 5ee982baf | 12-04 04:36 | docs: name upsert-issue as the default-token item | なし | なし | mj プレビュー success |
| c1d708a6f | 12-04 04:38 | docs: finish CHAT-1204-TRP-09 log and record decisions | なし | なし | mj プレビュー success |
| 4601bd969 | 12-04 04:41 | feat: move pro face icons to the end of the SNS row | なし | なし | mj プレビュー success |
| 872098ada | 12-04 04:45 | fix: scope the gapless SNS row to pro/ face only | なし | なし | mj プレビュー success |
| 652946353 | 12-04 04:48 | test: apply review round 1 to frozen ask test data | なし | なし | mj プレビュー success |
| e55382b91 | 12-04 04:51 | docs: log CHAT-1204-AIC-63 reviews and checks | success 12-04 04:52 `825b594b-708d-49e9-81e8-8e9132dff46d` | success 12-04 04:52 `a78206d7-48d0-4092-844e-319b3627219e` | - |
| 3e411ce02 | 12-04 07:21 | Merge remote-tracking branch 'origin/cloudflare' into work/1204-pcr | なし | なし | mj プレビュー success |
| 5934cb4ac | 12-04 07:22 | docs: record the three scan exceptions and the deferred list | なし | なし | mj プレビュー success |
| 4ba6cf090 | 12-04 07:26 | test: name the decision entry and the next step for permissions | なし | なし | mj プレビュー success |
| b169e6670 | 12-04 07:27 | docs: log checks for CHAT-1204-PCR-05 before merge | success 12-04 07:28 `7cb3421d-2506-4f30-a660-f5c6db94da83` | success 12-04 07:28 `43ec7dd1-b9eb-41da-a121-4ae63c275d83` | mj-scheduler success |
| 82bda7357 | 12-04 07:29 | test: keep ask surname tests independent of roster changes | なし | なし | mj プレビュー success |
| 5e5222232 | 12-04 07:33 | docs: start CHAT-1204-TRP-10 log | なし | なし | mj プレビュー success |
| ac684ef44 | 12-04 07:35 | feat: move pro VS to the top and refresh the calendar sheet | なし | なし | mj プレビュー success |
| 32b53a964 | 12-04 07:36 | docs: add TRP retrospective rules and build failure record | なし | なし | mj プレビュー success |
| 5467d1124 | 12-04 07:37 | test: apply review round 1 to tiny-roster ask tests | なし | なし | mj プレビュー success |
| aa0fa3994 | 12-04 07:39 | Merge remote-tracking branch 'origin/cloudflare' into work/1204-aic | success 12-04 07:40 `20910db8-2a2a-4e36-921f-45fd293c8713` | success 12-04 07:40 `192028cd-48cd-4dfb-89bd-6f13e4fbf8c3` | - |
| da73cb4ce | 12-04 07:40 | docs: report CHAT-1204-AIC-64 and note tiny-roster ask tests | なし | なし | mj プレビュー success |
| 2a8d8458c | 12-04 07:40 | docs: say the failed build commit was the merged tip | なし | なし | mj プレビュー success |
| 4983c66e8 | 12-04 07:41 | docs: report CHAT-1204-PRP-62 and add screenshots | なし | なし | mj プレビュー success |
| 095539136 | 12-04 07:44 | docs: log cloudflare intake for CHAT-1204-TRP-10 | なし | success 12-04 07:45 `eda6f58a-96be-4092-8323-5c2e8cf032c8` | mj プレビュー success |
| 0053c21a3 | 12-04 08:01 | docs: start log for CHAT-1204-AIC-65 | なし | なし | mj プレビュー success |
| 10a9d1236 | 12-04 08:05 | docs: log progress of CHAT-1204-AIC-65 | なし | なし | mj プレビュー success |
| fb4874417 | 12-04 08:06 | feat: fold the pro calendar sheet into one heading line | なし | なし | mj プレビュー success |
| 550425245 | 12-04 08:08 | Merge remote-tracking branch 'origin/work/1204-prp' into work/1204-prp | なし | なし | mj プレビュー success |
| a80f3b918 | 12-04 08:08 | docs: log review round 1 of CHAT-1204-AIC-65 | なし | なし | mj プレビュー success |
| 7d6ff27fb | 12-04 08:12 | docs: note why the copy status sits beside the button | なし | なし | mj プレビュー success |
| 93b0ee2e7 | 12-04 08:17 | fix: shade the whole copy row when pressed | なし | なし | mj プレビュー success |
| 78dc4fb92 | 12-04 08:20 | docs: log progress of CHAT-1204-AIC-66 | なし | なし | mj プレビュー success |
| b6bbb1a21 | 12-04 08:21 | docs: log review of CHAT-1204-AIC-66 | なし | success 12-04 08:22 `3bd75ee9-d821-46b3-bcf6-1dccb364a850` | - |
| 22ba65f28 | 12-04 08:45 | docs: describe compare row names and value links | なし | なし | mj プレビュー failure `7744f39a-20be-4548-97c5-930b09f03798` |
| 16704d61a | 12-04 09:11 | chore: restore four sitemaps to the cloudflare version | なし | なし | mj プレビュー success |
| 3a03d4561 | 12-04 09:13 | Merge remote-tracking branch 'origin/cloudflare' into work/1204-prp | success 12-04 09:25 `d5f784e9-d82b-4751-8ee2-ba4e4fcc19c0` | success 12-04 09:25 `2a869634-9694-44d6-b2e6-e6b1c521213c` | mj-scheduler success |
| c324432d8 | 12-04 09:28 | docs: report CHAT-1204-PRP-65 and the merge | なし | なし | mj プレビュー success |
| f32f850e9 | 12-04 09:34 | Merge remote-tracking branch 'origin/cloudflare' into work/1204-wkp | success 12-04 09:36 `6eb9dcfc-cd70-4ffc-aaf9-a818af7ce25c` | なし | - |
| c350d3e66 | 12-04 09:38 | docs: start log for CHAT-1204-PRP-66 | なし | なし | mj プレビュー success |
| 4d1fd8110 | 12-04 09:40 | feat: close the shared nav sheet with an X icon | なし | なし | mj プレビュー success |
| 8532b65c0 | 12-04 09:47 | chore: say the nav sheet closes with the X in its header comment | なし | なし | mj プレビュー success |
| a5b236ede | 12-04 10:44 | feat: VS icon on pro compare, link color apart from bold | なし | なし | mj プレビュー success |
| 8c09e3ae3 | 12-04 10:46 | chore: say the saikyo VS shares MARK_SIZE with pro compare | success 12-04 10:49 `f0181255-de95-4948-87ca-5073a07cde0b` | なし | - |
| 570cf6a55 | 12-04 10:49 | feat: patrol bot commits' production builds after run-daily | なし | なし | mj プレビュー success |
| 44dee9b34 | 12-04 11:02 | fix: address review of the bot-commit build patrol | なし | なし | mj プレビュー success |
| a5e148115 | 12-04 11:07 | docs: report CHAT-1204-WKP-27 awaiting the run-daily manual run | なし | なし | mj プレビュー success |
| addb632c5 | 12-04 11:13 | feat: show sheet roles as is and gate the ranking link on the table | なし | なし | mj プレビュー success |
| 1f1a60e87 | 12-04 11:15 | Merge remote-tracking branch 'origin/work/1204-prp' into work/1204-prp | なし | なし | mj プレビュー success |
| fe6f65147 | 12-04 11:19 | test: check the saikyo division index against the real data | success 12-04 11:22 `b73ddfff-0372-4a0e-ad3c-fcb827612491` | なし | - |
| 25101c99b | 12-04 11:58 | docs: describe the compare picker, shared matching and broadcast dates | なし | なし | mj プレビュー success |
| 3160e262b | 12-04 12:02 | Merge remote-tracking branch 'origin/work/1204-prp' into work/1204-prp | なし | なし | mj プレビュー success |
| febb844dc | 12-04 12:08 | fix: keep compare input on clear and style its change button | なし | なし | mj プレビュー success |
| 686ccf2de | 12-04 12:11 | fix: skip hidden compare input and match change focus ring | success 12-04 12:14 `eae69138-f503-4024-99e8-eaf83b6daa78` | なし | - |
| e4a2624c9 | 12-04 12:21 | fix: measure the check-run grace from the start of the wait | なし | なし | mj プレビュー success |
| 3480afae2 | 12-04 12:23 | feat: use the pro/ close icon in the r/ world viewer | なし | なし | mj プレビュー success |
| 9647c4d5e | 12-04 12:24 | test: pin the check-run grace boundary at exactly 30 minutes | なし | なし | mj プレビュー success |
| 259cf1d31 | 12-04 12:26 | Merge remote-tracking branch 'origin/cloudflare' into work/1204-wkp | なし | なし | mj プレビュー success |
| c370c12f6 | 12-04 12:27 | chore: keep the r/ close icon in world.js like nav.js | なし | なし | mj プレビュー success |
| 2374ff733 | 12-04 12:28 | docs: record CHAT-1204-WKP-28 fixes, checks and decisions | success 12-04 12:29 `d61c4934-b094-4b64-9af7-7f4fcf438e1d` | なし | - |
| db6fbd136 | 12-04 12:29 | Merge remote-tracking branch 'origin/cloudflare' into work/1204-ryo | なし | なし | mj プレビュー success |
| 868c83bff | 12-04 12:30 | Merge remote-tracking branch 'origin/cloudflare' into work/1204-ryo | success 12-04 12:32 `fe82a899-4fbd-47e1-bdbc-8613664b6144` | なし | - |
| 829ccec6a | 12-04 12:32 | docs: start PRP-70 log | なし | なし | mj プレビュー success |
| 417da6fee | 12-04 12:37 | docs: record PRP-70 compare, calendar and review decisions | なし | なし | mj プレビュー success |
| c589e34c4 | 12-04 12:45 | fix: align plan dedupe with UID and tighten count and copy status | なし | なし | mj プレビュー success |
| 783c5ec9e | 12-04 12:48 | Merge remote-tracking branch 'origin/cloudflare' into work/1204-prp | success 12-04 12:48 `dfbb0edc-2387-42c7-bb86-5e49f7d7a39e` | なし | - |
| b71d6bac8 | 12-04 13:06 | docs: start log of CHAT-1204-AIC-69 | なし | なし | mj プレビュー success |
| 2e05cc5bc | 12-04 13:10 | docs: record PRP-71 decisions and fix pro and ask notes | なし | なし | mj プレビュー success |
| abb156f6f | 12-04 13:13 | fix: ignore a non-object previous Rakuten JSON | なし | なし | mj プレビュー success |
| 5d58ee66c | 12-04 13:16 | Merge remote-tracking branch 'origin/cloudflare' into work/1204-prp | success 12-04 13:17 `92b2426e-b661-4a21-9635-6f8c4323cba2` | なし | - |
| f0f4b2d75 | 12-04 14:44 | docs: record timeline left out of the pro launch | なし | なし | mj プレビュー success |
| 278d410db | 12-04 14:48 | docs: log PRP-73 removal, issue and checks | success 12-04 14:49 `f3737efb-3995-4515-92db-30f237726fd5` | なし | - |
| 5c2d29ee7 | 12-04 15:04 | feat: publish pro/ by reverting the held-back publish stage | なし | なし | mj プレビュー success |
| da1bf6c14 | 12-04 15:10 | fix: read saikyo divisions from index 9 after the SNS column left | なし | なし | mj プレビュー failure `6d101613-1c01-4888-bf51-444224ce6ce2` |
| 31eec1a8b | 12-04 15:19 | docs: pro/ の公開に合わせて「未公開」の記述を直す | なし | なし | mj プレビュー success |
| 295f0b6c5 | 12-04 15:20 | docs: log the review round for CHAT-1205-PRP-74 | success 12-04 15:21 `fa1f4f2b-c7b2-4330-aad2-5de426f6c82b` | success 12-04 15:21 `0335ad52-a255-4132-9593-a7790a6f3c1b` | mj-scheduler success |
| 92ab205f9 | 12-04 15:27 | docs: finish the log for CHAT-1205-PRP-74 | なし | なし | mj プレビュー success |
| 353185561 | 12-04 23:39 | docs: start the log for CHAT-1205-PRP-75 | なし | なし | mj プレビュー success |
| f58dbd9f6 | 12-04 23:41 | docs: pro/ の書籍の行き先の記述を楽天だけに直す | なし | なし | mj プレビュー success |
| 4381a39b8 | 12-04 23:44 | fix: keep the write token from dependencies in commit-push and abema | なし | なし | mj プレビュー success |
| 1ae5092bd | 12-04 23:45 | fix: 楽天の期限の後の書籍の行の説明を直し、予告なしを検査する | なし | なし | mj プレビュー success |
| 1f9aa7710 | 12-04 23:47 | Merge remote-tracking branch 'origin/cloudflare' into work/1205-prp | success 12-04 23:47 `00f898de-3be7-4ede-9ea2-300de3ea5597` | なし | - |
| 4fa3a3ada | 12-04 23:54 | Merge remote-tracking branch 'origin/cloudflare' into work/1205-pcr | なし | なし | mj プレビュー success |
| ac044af21 | 12-04 23:54 | docs: start log for CHAT-1205-WKP-30 | なし | なし | mj プレビュー success |
| c226de5f3 | 12-05 00:00 | docs: name abema_notice as the job that writes to #572 | なし | なし | mj プレビュー success |
| 052ffb171 | 12-05 00:03 | docs: tidy the regenerate-saikyo row | なし | なし | mj プレビュー success |
| ab7c0c8ee | 12-05 00:04 | docs: log reviews and merge prep for CHAT-1205-PCR-06 | success 12-05 00:05 `ccd98c03-a262-4065-aa03-cc02451fdf0a` | なし | - |
| 4a18c940c | 12-05 00:08 | docs: start the log for CHAT-1205-PRP-76 | なし | なし | mj プレビュー success |
| 79fef10f4 | 12-05 00:08 | docs: start log for CHAT-1205-WKP-31 | なし | なし | mj プレビュー success |
| e58d56be1 | 12-05 00:10 | fix: lower the morning report's schedule grace to one hour | なし | なし | mj プレビュー success |
| 51a828105 | 12-05 00:12 | docs: pro/ の検索欄・順位を見る・説明文のリーグの記述を直す | なし | なし | mj プレビュー success |
| a1ebb9f2f | 12-05 00:13 | docs: record CHAT-1205-WKP-31 review and report | success 12-05 00:14 `5262f997-ccb6-4f96-baa3-29ac73a09c75` | なし | - |
| 4c250bcee | 12-05 00:17 | Merge remote-tracking branch 'origin/work/1205-prp' into work/1205-prp | なし | なし | mj プレビュー success |
| 11d254a04 | 12-05 00:19 | Merge remote-tracking branch 'origin/cloudflare' into work/1205-prp | success 12-05 00:22 `b4202a8a-a4e4-465d-a350-f119a4339256` | なし | - |
| 1d9458532 | 12-05 02:43 | docs: start log for CHAT-1205-WKP-32 | なし | なし | mj プレビュー success |
| 98b010072 | 12-05 02:46 | chore: remove branches on the schedule event that can no longer fire | なし | なし | mj プレビュー success |
| 3de3bca28 | 12-05 02:46 | docs: pro/ の説明文のタイトル保持者の書き方を記す | なし | なし | mj プレビュー success |
| 7e8f5e0ee | 12-05 02:49 | docs: pro-pages.md の並びの仮置きを明記する | なし | なし | mj プレビュー success |
| 3b0702dea | 12-05 02:51 | docs: log progress and decisions for CHAT-1205-PRP-77 | success 12-05 02:52 `9a563021-f4a7-44ad-ae9b-c40dfde91da0` | なし | - |
| 51c5cc01e | 12-05 02:57 | chore: fix wording left by the schedule branch cleanup | なし | なし | mj プレビュー success |
| a40488fc2 | 12-05 02:58 | Merge remote-tracking branch 'origin/cloudflare' into work/1205-wkp | なし | なし | mj プレビュー success |
| f213221a5 | 12-05 03:25 | docs: record the progress of CHAT-1204-TOP-26 | なし | なし | mj プレビュー success |
| d38647e4a | 12-05 03:28 | docs: record the self-review of CHAT-1204-TOP-26 | なし | なし | mj プレビュー success |
| 5c7a0b083 | 12-05 03:37 | docs: log CHAT-1205-WKP-33 steps 1-2 | なし | なし | mj プレビュー success |
| bff0e9326 | 12-05 03:46 | test: temporarily fail a Worker test to check the notice path | なし | なし | mj プレビュー success |
| b251705ba | 12-05 03:47 | test: revert the temporary Worker test failure | なし | なし | mj プレビュー success |
| d6ceffa63 | 12-05 03:54 | ci: apply self-review suggestions to Worker tests | なし | なし | mj プレビュー success |
| 4805b0e13 | 12-05 04:04 | docs: start the log for CHAT-1205-PRP-78 | なし | なし | mj プレビュー success |
| 773c769eb | 12-05 04:09 | ci: run Worker tests in check-assets only when workers/ changed | なし | なし | mj プレビュー success |
| 576a662b3 | 12-05 04:10 | test: temporarily touch workers/ to check the check-assets condition | なし | なし | mj プレビュー success |
| b12641f31 | 12-05 04:12 | test: revert the temporary workers/ change | なし | なし | mj プレビュー success |
| 6b9c32b3e | 12-05 04:21 | docs: mark the WKP-33 check-assets decision as replaced | なし | なし | mj プレビュー success |
| aa4c58cc0 | 12-05 04:24 | feat: write offices in the official form on pro pages | なし | なし | mj プレビュー success |
| 8031a4aac | 12-05 04:26 | fix: read the 日本語 column of the 所属 sheet | なし | なし | mj プレビュー success |
| dcbdda794 | 12-05 04:29 | test: cover the official office form on pro pages | なし | なし | mj プレビュー success |
| b6f4a9939 | 12-05 04:36 | fix: skip office warnings when the 所属 sheet was not read | なし | なし | mj プレビュー success |
| 8f469c51d | 12-05 04:37 | docs: log the review and builds for CHAT-1205-PRP-79 | success 12-05 04:39 `50c36dd2-1809-4da8-8978-7579364e21a4` | なし | - |
| 6eec46699 | 12-05 04:45 | Merge remote-tracking branch 'origin/cloudflare' into work/1204-top | なし | なし | mj プレビュー success |
| 1d3fd3b54 | 12-05 05:01 | docs: record the second re-check for CHAT-1205-TOP-27 | success 12-05 05:02 `5289fd36-646a-4384-ba20-e72030b65fff` | なし | - |
| 40ace1ae5 | 12-05 05:06 | docs: start the log for CHAT-1205-PRP-80 | なし | なし | mj プレビュー success |
| 18016ab89 | 12-05 05:09 | feat: add birth month and SNS filters to the pro top page | なし | なし | mj プレビュー success |
| 84eb3bb5d | 12-05 05:16 | docs: use the glossary term for the SNS spreadsheet | なし | なし | mj プレビュー success |
| 9e1d2b266 | 12-05 05:18 | docs: log the review for CHAT-1205-PRP-80 | success 12-05 05:19 `d27aba1d-8284-4d58-82fb-1488c71b8397` | なし | - |
| 3bd51a13c | 12-05 05:26 | feat: filter live/ rows by caster or commentator with ?staff= | なし | なし | mj プレビュー success |
| f6748a9bc | 12-05 05:37 | docs: log the review of CHAT-1205-LVP-79 and record the decision [sync… | success 12-05 05:38 `e904476f-08bc-47e3-a9b9-5a433af86c49` | なし | - |
| dc6982f39 | 12-05 05:39 | docs: log CHAT-1205-WKP-35 checks before merge | なし | なし | mj プレビュー success |
| 7de8a9ee9 | 12-05 05:39 | docs: start the log for CHAT-1205-PRP-81 | なし | なし | mj プレビュー success |
| f226285d6 | 12-05 05:41 | feat: count casting roles in the pro page staff link | なし | なし | mj プレビュー success |
| 13623fcef | 12-05 05:41 | docs: log the second cloudflare merge for CHAT-1205-WKP-35 | なし | success 12-05 05:42 `c9d4db7f-ea62-4198-94c7-467a30462177` | mj プレビュー success・mj-pros-redirect success・mj-scheduler success |
| ed5af20f3 | 12-05 05:43 | Merge remote-tracking branch 'origin/work/1205-prp' into work/1205-prp | なし | なし | mj プレビュー success |
| d6a5c4302 | 12-05 05:46 | test: pin that the staff count is not capped at three | なし | なし | mj プレビュー success |
| 04433287c | 12-05 05:47 | Merge remote-tracking branch 'origin/cloudflare' into work/1205-prp | success 12-05 05:50 `656ad15a-ed07-492b-9040-2dea76e6d21c` | なし | - |
| 5005d01ef | 12-05 05:54 | docs: start log for CHAT-1205-WKP-36 | なし | なし | mj プレビュー success |
| 3caa7b135 | 12-05 05:56 | docs: log CHAT-1205-WKP-36 steps 1-2 and record decisions | なし | なし | mj プレビュー success |
| c334538c2 | 12-05 06:08 | pro: link all staff appearances to live/ ?staff= | なし | なし | mj プレビュー success |
| bfa87453e | 12-05 06:16 | docs: update the log for CHAT-1205-PRP-82 | success 12-05 06:18 `36f016db-c690-4db7-bc55-07c1c815c5a9` | なし | - |
| 437d652fb | 12-05 06:22 | docs: log CHAT-1205-WKP-36 checks and review | success 12-05 06:23 `0a1b7bc0-8394-4d69-bfc8-0655ff9a84db` | なし | - |
| 14804501c | 12-05 06:23 | Merge remote-tracking branch 'origin/cloudflare' into work/1205-prp | success 12-05 06:24 `3ba61d5b-a5a4-4472-a4de-3bf671a080ed` | なし | - |
| 924085f99 | 12-05 06:24 | Merge remote-tracking branch 'origin/cloudflare' into work/1205-wkp | なし | なし | mj プレビュー success |
| 6140d7294 | 12-05 06:40 | docs: log CHAT-1205-WKP-37 steps 1-2 and record decisions | なし | なし | mj プレビュー success |
| 0ba4c6db1 | 12-05 06:43 | docs: align the regenerate-page timeout notes with 30 minutes | なし | なし | mj プレビュー success |
| cff709f41 | 12-05 06:46 | Merge remote-tracking branch 'origin/cloudflare' into work/1205-wkp | success 12-05 06:48 `f33e668a-6b61-4b0d-9dd3-fa160892577f` | なし | - |
| 65eac8235 | 12-05 06:54 | Merge remote-tracking branch 'origin/cloudflare' into work/1205-prp | なし | なし | mj プレビュー success |
| 0b2305a4b | 12-05 08:17 | chore: retire jpml_pros.html and its generator | なし | なし | mj プレビュー success |
| cb69a0496 | 12-05 08:21 | docs: drop jpml_pros from current-state docs | なし | なし | mj プレビュー success |
| ad0daefcc | 12-05 09:16 | docs: link CHAT-1205-PRP-84 log to its follow-up | success 12-05 09:17 `54b01a4e-8266-4ef1-93ff-65d765390165` | なし | - |
| 842ab9fee | 12-05 12:52 | docs: update references to removed code | なし | なし | mj プレビュー success |
| 839c71d25 | 12-05 13:00 | chore: drop the other unused .mj-houou-lg selector | なし | なし | mj プレビュー success |
| a85fe38fc | 12-05 13:01 | docs: log progress for CHAT-1205-PRP-87 | success 12-05 13:02 `1b5c01e9-0184-4eb2-afc8-207b63d005d4` | なし | - |
| 71789f213 | 12-05 13:17 | chore: delete the houou_race promo video scripts | なし | なし | mj プレビュー success |
| 314d04efe | 12-05 13:22 | docs: report CHAT-1205-PRP-88 (waiting on fetch-youtube run) | なし | なし | mj プレビュー success |
| 4cae4d29c | 12-05 13:41 | docs: note PRP-88 continuation and merge decision | success 12-05 13:41 `85c0e557-1685-45ef-a1ba-ebc0e6d12683` | なし | - |
| 4c9eed5be | 12-05 14:03 | fix: reset Rakuten backoff after success and cap the step time | なし | なし | mj プレビュー failure `89d35ce0-a3b6-4745-a51f-4ada619a4307` |
| ca7ba625e | 12-05 14:11 | end | なし | なし | mj プレビュー success |
| c5ddeedfb | 12-05 14:13 | docs: report CHAT-1205-PRP-91 (Rakuten fetch fix) | success 12-05 14:15 `0909eb29-a0e2-4bd6-8cc7-69cfad9ea230` | なし | - |
| bf83a5557 | 12-05 14:16 | feat: align the nav band contents with the page column on PC | なし | なし | mj プレビュー success |
| d924927c0 | 12-05 14:17 | Merge remote-tracking branch 'origin/cloudflare' into work/1205-top-na… | なし | なし | mj プレビュー success |
| 8cfbf600b | 12-05 14:25 | feat: move the pro/ filter entry to an icon in the search row | なし | なし | mj プレビュー success |
| 218c6b8bc | 12-05 14:32 | fix: update pro filter sheet docstring for the icon entry | なし | なし | mj プレビュー success |
| 4e476f54a | 12-05 14:42 | docs: record PRP-92 progress and decisions | success 12-05 14:44 `bf0d9fd5-fa2d-403d-ac27-f06d2c1f9cff` | なし | - |
| 11d957274 | 12-05 14:46 | Merge remote-tracking branch 'origin/cloudflare' into work/1205-top-na… | なし | なし | mj プレビュー success |
| d170522e6 | 12-05 14:56 | docs: add PRP-93 screenshots of the pro/ top gaps | なし | なし | mj プレビュー success |
| 08cab7635 | 12-05 15:04 | docs: record CHAT-1205-TOP-31 second merge check | success 12-05 15:05 `e1893b9f-b3da-4ae0-bd54-414eee587450` | なし | - |
| 9051d1a9d | 12-05 15:06 | Merge remote-tracking branch 'origin/cloudflare' into work/1205-prp-ga… | なし | なし | mj プレビュー success |
| 38398ae51 | 12-05 15:07 | Merge remote-tracking branch 'origin/cloudflare' into work/1205-prp-ga… | success 12-05 15:09 `f3b15aa9-56bd-45a6-abed-e35eea178d4c` | なし | - |

### 手順3: failure の5件

| Worker | Build ID | 本番かプレビューか | コミット | check-run の完了（UTC） | 根拠（check-build-failure.yml の notify の注釈・ログ） |
|---|---|---|---|---|---|
| mj | `b3e976b8-54fc-4378-adc9-e22b2ad0d275` | プレビュー | d5f52b6bf（docs: start log for CHAT-1204-PRP-60） | 12-04 04:14:13 | run 47265065924: 「cloudflare に入っていないコミット(プレビュー)のため知らせない」 |
| mj | `459a2dc5-ad0c-4988-b1f2-210df3ffd5e1` | **本番** | 595116a67（docs: record merge prep in CHAT-1204-TRP-09 log） | 12-04 04:34:39 | run 47267587051（failure）: compare は behind、Cloudflare のビルドの API で「トリガー: 17d935c17aef4a0eb3b81addbbf8e3d0、ブランチ: cloudflare」。「本番に入っているコミットの Workers Builds が失敗した」として知らせた |
| mj | `7744f39a-20be-4548-97c5-930b09f03798` | プレビュー | 22ba65f28（docs: describe compare row names and value links） | 12-04 08:48:59 | run 47300834084: 「cloudflare に入っていないコミット(プレビュー)のため知らせない」 |
| mj | `6d101613-1c01-4888-bf51-444224ce6ce2` | プレビュー | da1bf6c14（fix: read saikyo divisions from index 9 after the SNS column left） | 12-04 15:11:47 | run 47362121731: 「cloudflare に入っていないコミット(プレビュー)のため知らせない」 |
| mj | `89d35ce0-a3b6-4745-a51f-4ada619a4307` | プレビュー | 4c9eed5be（fix: reset Rakuten backoff after success and cap the step time） | 12-05 14:36:20 | run 47531478367: 「本番のトリガーのビルドではない(トリガー: Deploy non-production branches、ブランチ: work/1205-prp-rakuten)ため知らせない」 |

- 5件とも `.output.summary` は Build ID と Script（mj）の2行だけで、`.output.text` は空（失敗の段階・エラー文は check-run に出ない。読むならダッシュボードの Build history）
- 本番の失敗は 595116a67 の mj の1件だけ。同じコミットの mj-ask の本番（`f4602079-e91c-4f11-bfac-eaf24af9efc6`、04:31:07）は success。直後の再生成のコミット b7aee6b57（chore: regenerate title/）の mj の本番は 04:35 に success（`1f116bd9-e8ec-4b5f-95d0-e10d17378e47`）で、その後の本番の mj・mj-ask に failure は無い。同じ Worker の本番で2回以上続けての失敗は無い
- 595116a67 の失敗は再生成のコミットではなく、TRP-09 のマージの push の分。失敗の原因は check-run からは分からない（ビルドのやり直しはしていない）
- 失敗の検知のジョブは run 47267587051 で失敗になっている（本番の失敗の知らせ。仕組みのとおり）



### マージ

- ログだけ（docs のみ）を cloudflare へ。push 直前に再 fetch し `git merge-base --is-ancestor origin/cloudflare HEAD` を確かめた。範囲は `846f456dd4..703d9d4d7d`

## 報告

- 状態: 完了
- ブランチ: work/1206-lvp
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1206-LVP-80.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1206-lvp
- 確認用URL: なし
- マージ: 済（ログのみ、703d9d4d7d）
- issue: なし
- 判断が必要なこと: なし（12/4〜12/6 の毎朝の再生成は mj・mj-ask とも本番 success。範囲の本番の失敗は 12/4 04:34 UTC の mj の1件〈595116a67、TRP-09 のマージの push〉だけで、続けての失敗は無い）
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 2a4ba750）: https://github.com/retroeater/mj-logs/tree/main/guide/2a4ba750

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/2a4ba750/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/2a4ba750/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/2a4ba750/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/2a4ba750/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/2a4ba750/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/2a4ba750/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/846f456d.md
