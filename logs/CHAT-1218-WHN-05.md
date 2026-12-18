# CHAT-1218-WHN-05

- 着手日時: 2026-12-18（UTC）
- 対象issue: #545
- ブランチ: work/1218-whn
- 着手時HEAD: d38d03b（origin/cloudflare）

## 指示

【Claude作成】Claude Code 向け指示：帰り道の新しい回（75tPZb88shs）を取り込み、再生成して本番で確かめる Chat-Ref: CHAT-1218-WHN-05 マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい（ページと data は fetch-youtube.yml の実行が cloudflare へ直接コミットする） 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1218-whn の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1218-whn を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
常設 issue #545「帰り道の新しい回」の 2026-12-17 の毎朝の知らせ（2026-12-16T19:07Z の github-actions のコメント）の1回 `75tPZb88shs`（山脇千文美・第2期昇龍戦、2026-12-16 公開）を、平野さんが帰り道シートに貼った。次の週次を待たずに、docs/notes/video-wayhome.md「新しい回を追加する手順」の 3. のとおり `fetch-youtube.yml` を手動実行して取り込み、本番まで確かめる。
決定（2026-12-18、平野さん）

* 新しい回を帰り道シートに追加した。再生成してほしい

前提（チャット側。平野さんの決定ではない）

* 平野さんが貼った行は知らせの1行（`75tPZb88shs 山脇千文美 第2期昇龍戦`）（要確認。手順1で確かめる）
* 2026-12-18 時点の origin/cloudflare（チャット側が読んだ版）: `data/youtube_meta.json` に `75tPZb88shs` が無い・一覧の OGP は `img/ogp/wayhome/index-20261122.jpg` の1枚・`title/search.json` に「第2期昇龍戦」（`/title/shouryu/2.html`）がある
* 見込み: `data/youtube_meta.json` にこの回が入り、各話 `wayhome/75tPZb88shs.html` ができ、一覧の最新話がこの回になり、一覧の OGP が `index-20261216.jpg`（同じ公開日の回が複数なら `-N` 付き）に替わって `index-20261122.jpg` が消える。前の最新話 `bD_I1lc9uZE` の各話は前後のエピソードと「最新話」の印だけ変わる。`title/shouryu/2.html` の節「帰り道」にこの回が出る。`sitemap-wayhome.xml`・`sitemap-title.xml`・`top/index.html`（新着の番組）にも差分が出うる
* 手動の fetch-youtube.yml は `regenerate-page.yml` を `all` で呼ぶので、帰り道以外のページにもシートの変化による差分が出うる（止めない。種類を報告に書く）
* 2026-12-18 13:30 の mj-logs の actions/morning.md の失敗（check-assets・fetch-redirect-counts・regenerate-page）は、いずれも別の作業ブランチの手動実行で、この指示とは無関係

手順

1. #545 が Open で、最新の知らせのコメントが上の1回であることを確かめ、食い違えば止まる。続けて `regenerate-page.yml` を作業ブランチの ref・入力 `check`・`target_page: video_wayhome wayhome_episodes`（入力の形は実物に合わせる）で手動実行し、止まる理由と警告を全部ログに書く。帰り道シートにこの回の行が読めていること（`data/youtube_meta.json` に無い回の警告がこの回について出るのは見込みどおり）を確かめる
2. `fetch-youtube.yml` を cloudflare で手動実行し（`scheduled` は付けない）、呼ばれる `regenerate-page.yml` まで終わるのを待つ（全ページの再生成なので、待機は同じセッションで合計45分まで延長してよい）。コミットの一覧と、変わったファイルを種類別に（帰り道の一覧・各話・OGP 画像・title/ の期のページ・サイトマップ・ほか）表でログに書く
3. Workers Builds の後、本番で `https://ryoei.pro/wayhome/75tPZb88shs.html`・`https://ryoei.pro/wayhome/`・新しい OGP 画像の URL・`https://ryoei.pro/title/shouryu/2.html` が HTTP 200 で、一覧の最新話と期のページの節「帰り道」にこの回が出ていることを HTML で確かめる（URL に `?v=<未使用の値>` を付ける）。#545 に新しいコメント（帰り道の知らせ）が付いていればログの `## 経過` に引用し、取り込みが本番まで済んだことを #545 に1〜2行でコメントする（末尾に `Chat-Ref: CHAT-1218-WHN-05`。本文・状態・ラベルは変えない。常設なので閉じない）

スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる。
止まる条件

* 手順1で帰り道シートにこの回の行が読めない、または check で止まる理由が1件以上出た（一覧を書いて止まる。2. は起動しない）
* `fetch-youtube.yml` の YouTube の取得で `75tPZb88shs` の情報が返らない。一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない
* 呼ばれた `regenerate-page.yml` が `video_wayhome`・`wayhome_episodes`・`title_pages` のどれかを飛ばした。ほかのページだけを飛ばしたときは止めず、ページ名と理由を報告に書いて手順3へ進む
* 見込みに無い帰り道の差分（この回と前の最新話以外の各話の変化など）が出た（全部書いて止まる。本番の確かめまでは行う）
* 手順3で HTTP 200 でない、またはこの回が出ていない（Workers Builds の反映待ちの間は15分まで待つ）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1218-WHN-05.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 指示0: ログの「指示」欄の末尾の行が指示文の最後の行（「不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。」）と一致
- 同じ Chat-Ref のコミット: 全ブランチに無し。`WHN` は連番05なので識別子の重複は見ない
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠け無し（指示文は改行が詰まった形で貼られたので、そのまま写した）
- #545: open。最新の知らせは 2026-12-16T19:07:47Z の github-actions[bot] のコメント（下に引用）で、指示文の1回と一致
- 作業ブランチ: `origin/work/1218-whn` はローカル・リモートとも無し → `git checkout -b work/1218-whn origin/cloudflare`（d38d03b）
- #545 に着手中のコメント: https://github.com/retroeater/mj/issues/545#issuecomment-7830452340

> 帰り道の取り込み（2026-12-17 の毎朝の確かめ）
> ### 新しい回 1件
> `75tPZb88shs	山脇千文美	第2期昇龍戦`
> - `75tPZb88shs` 2026-12-16「《第２期昇龍戦 山脇千文美 編》帰り道ついていってイイっすか」
> `<!-- wayhome-state: {"missing_json": [], "new": ["75tPZb88shs"], "non_pro": [], "unavailable": []} -->`

### スプレッドシートを読み書きする実行

- `fetch-youtube.yml`・`regenerate-page.yml` が使う鍵は `SHEETS_READER_SA_KEY`（読むだけ）。書くのは YouTube の情報の JSON とページのコミットだけ
- 起動前の実行中・待ちの run: in_progress は0件。queued は `research-candidates.yml`（候補の調べもの、cloudflare、2026-12-07T19:13Z 作成、run 47899610594）の1件だけで、11日間待ちのまま動いていない（候補タブを live-channel-writer で読み書きするが、帰り道の動画のブックではない）。起動の妨げにならないと見た

### 手順1: regenerate-page.yml の check（作業ブランチ）

run: https://github.com/retroeater/mj/actions/runs/50226919317 （ref `work/1218-whn`、`target_page: video_wayhome wayhome_episodes`・`check: true`）→ success。`##[notice]check: 止まるページなし`

- 止まる理由: 0件
- 警告（3件、全部）:
  - video_wayhome: youtube_meta.json に無い動画を外して生成します(...): 75tPZb88shs(第2期昇龍戦 山脇千文美)
  - wayhome_episodes: 同じ警告（75tPZb88shs）
  - wayhome_episodes: 「プロ」シートに該当する選手がいないため、Xの写真を出しません: タマシュ・エルドス（既知。docs/decisions/pros.md・automation.md で今のまま出すと決めた回）
- 帰り道シートにこの回の行が読めている（JSON に無い回の警告に `75tPZb88shs(第2期昇龍戦 山脇千文美)` が出る。名前・タイトルとも知らせの1行と一致）。検査は 46回

## 報告

- 状態: 作業中
- ブランチ: work/1218-whn
- ログ: https://github.com/retroeater/mj/blob/work/1218-whn/docs/logs/CHAT-1218-WHN-05.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1218-whn
- 確認用URL: なし
- マージ: 未
- issue: #545
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj d38d03bd）: https://github.com/retroeater/mj-logs/tree/main/guide/d38d03bd

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/d38d03bd/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/d38d03bd/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/d38d03bd/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/d38d03bd/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/d38d03bd/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/d38d03bd/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/d38d03bd.md
