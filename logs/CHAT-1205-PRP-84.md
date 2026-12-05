# CHAT-1205-PRP-84

- 着手日時: 2026-12-05
- 対象issue: #645（ほかに #596・#547・#237・#135 に着手のコメント）
- ブランチ: work/1205-prp-retire
- 着手時HEAD: 65eac8235

## 指示

【Claude作成】Claude Code 向け指示：旧 jpml_pros.html を退役させる（要らなくなるページ・生成・CSS・JS・テスト・ワークフローと文書の片付け。#645）
Chat-Ref: CHAT-1205-PRP-84
マージ: 判断待ちで止まる
貼る時機: いつでも（CHAT-1205-PRP-83 と並行してよい。作業ブランチを分けてあるので、別のセッションに貼る）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1205-prp-retire の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1205-prp-retire を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1205-prp-retire origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
pro/ の公開（#641）と転送の Worker `mj-pros-redirect`（P1）が本番に入ったので、旧「連盟プロ」`jpml_pros.html` を退役させる。jpml_pros だけのために残っているページ・生成・CSS・JS・テスト・ワークフローの段と、それを今の状態として書いた文書を片付ける（#645）。この指示ではマージせず、差分を作って判断待ちで止まる。issue は閉じない（閉じるのはマージの指示）。

### 決定（2026-12-05、平野さん）
- 旧ページはもう退役してよい（#645 に今着手する）

### 前提（チャット側。平野さんの決定ではない）
- docs/decisions/pros.md の 2026-12-03（CHAT-1203-PRP-47）に「旧 jpml_pros.html の退役（#645）は公開 → P1 の直後に間を置かずに行う。告知動画はその後」と「#596・#547・#237・#135 は退役（#645）の日に閉じる（#135 は閉じる前に `abs.twimg.com` の件数を数え、0件なら CSP から外せるかを確かめ、外すかは平野さんに聞く）」がある（mj-logs guide/cff709f4 の写しで確かめた）
- 退役のきっかけ（#645 の本文「`jpml_pros.html` の 301 が本番に入ったこと」）は満たされている: P1 は CHAT-1205-PRP-78 で本番の 301 を確かめた（同ログの `## 報告`。要確認）
- #645 の本文に、範囲（CHAT-1101-PRP-01 の表8と「入るリンク」の一覧、2026-11-01 時点）と「あわせて見るもの」（`jpml_pros.js`・`jpml_pros.html` 自体・`scripts/lib/pro_stats.py`・`scripts/check_ampai.py`・`scripts/fetch_youtube_channels.py` とそれを呼ぶワークフロー・`img/ogp/pros/` の参照）がある。一覧は古いので、今の origin/cloudflare で数え直す
- チャット側が 2026-12-05 の origin/cloudflare（924085f99）で見た事実（要確認）:
  - `git grep -l jpml_pros`（docs/decisions・docs/logs・handover-archive・docs/gsc を除く）は約70ファイル。コードでは `scripts/regenerate.py`・`scripts/generate_jpml_pros.py`・`scripts/lib/pro_stats.py`・`scripts/check_ampai.py`・`scripts/fetch_youtube_channels.py`・`scripts/update_sns_book.py`・`scripts/lib/meibo.py`・`scripts/lib/page.py`・`scripts/lib/url.py`・ほかの大会の生成（houou・title・wayhome・dictionary）・`style.css`・`table.js`・`assets/pro.js`・テスト十数本・`.github/workflows/check-meibo.yml`・`fetch-youtube.yml`・`workers/pros-redirect/`
  - `scripts/fetch_youtube_channels.py`（`data/youtube_channels.json`）は `generate_jpml_pros.py` と `update_sns_book.py` から参照される。pro/ の YouTube のアイコンが使うかは見ていない
  - `table.js` は `rh_results.html`・`rh_results_detail.html`・`saikyo_mens.html` も読む（消さない。jpml_pros を名指しするコメントだけの扱い）
  - `workers/pros-redirect/` のルートは `ryoei.pro/jpml_pros.html*`。この Worker と、生成が書く名前 → slug の表（`workers/pros-redirect/data.json`）は退役の後も要る（消さない）
  - `_headers` の CSP の img-src は `'self' data: https:` で、`abs.twimg.com` を名指ししていない。`pro/` の HTML に `abs.twimg.com/sticky` は0件
- 消すか残すかの基準（チャット側の案）: jpml_pros.html を作る・読む・確かめるためだけにあるもの（ページ・その JS・生成・その生成だけが使う lib の関数や定数・それを試すテスト・それだけを動かすワークフローの段・CSS）は消す。ほかのページ・pro/・Worker・ほかのワークフローも使うものは残し、jpml_pros を名指しするコメント・説明だけを今の状態に直す。部品の一部だけを jpml_pros が使うなら、jpml_pros の分だけを消す
- `jpml_pros.html` の本体も消す案（転送は Worker がルートで返すので、ファイルが無くても 301 は変わらない見込み）。`docs/notes/pros-redirect-worker.md` に「ファイルを残す」趣旨の記述があれば消さずに止まる
- 文書: `docs/` 全体・CLAUDE.md・docs/handover.md・`llms.txt` で、jpml_pros を今あるもの・今動くものとして書いた記述を直す（消すか、pro/ と Worker の記述に置き換える）。過去の計測・経緯の記録（`docs/lighthouse-baseline.md` の計測値、`docs/decisions/`・`docs/logs/`・`docs/gsc/`・handover-archive の過去の行）は残す。CLAUDE.md「構成」の例「`jpml_pros.html`」は今あるページの例に替える
- `scripts/regenerate.py` からページ `jpml_pros` を外すと、`regenerate-page.yml` の入力（`target_page` の選択肢など）・all の段の並び・`docs/notes/static-generation.md`「ページの一覧」の件数が変わる見込み（要確認）

## 手順
1. 洗い出し: 今の origin/cloudflare で、`git grep -n -e 'jpml_pros' -e 'generate_jpml_pros' -e 'pro_stats' -e 'check_ampai' -e 'youtube_channels' -e 'img/ogp/pros'`（リポジトリ全体。docs/decisions・docs/logs・docs/gsc・handover-archive の過去の行は除く）と、`generate_jpml_pros.py`・`lib/pro_stats.py`・`check_ampai.py`・`fetch_youtube_channels.py` の関数・定数の呼び出し元（ほかのページの生成・pro/・Worker・ワークフロー）を調べる。ログの `## 経過` に表（場所 → 何に使われているか・ほかの使い手〈名前〉→ 処理〈消す・コメント／説明だけ直す・残す〉→ 理由）を全件で書く。前提の事実と食い違うものも表に書く。`git branch -r --no-merged origin/cloudflare` の各ブランチが同じファイルの同じ関数・節を変えていないかも見る
2. 片付け: 表のとおりに消す・直す。lib の部品を消す前に、ほかの使い手が無いことを `git grep` で確かめる。消した後、`python3 -m unittest discover -s scripts/tests` と `workers/pros-redirect/test/` と `python3 scripts/regenerate.py --list` が通ることを確かめる。`.github/workflows/` を変えたら、CLAUDE.md「ブランチ運用」のとおり docs/notes/github-actions.md「ワークフローを変更したとき」を読み、作業ブランチで変えたワークフローを手動実行して確かめる（regenerate-page.yml なら作業ブランチの ref・入力 `check`〈と dry_run があればそれ〉。本番に書き込まない形）。一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない。成果物とログは別のコミット
3. 文書と #135: 前提の「文書」のとおり直す（docs/notes/static-generation.md「ページの一覧」の件数、github-actions.md の一覧、handover.md の該当行を含む）。`git grep -n 'abs.twimg.com/sticky'` の件数と出た場所（ページ・スクリプト）を表に書き、`_headers` の CSP から外すものがあるか（img-src が `https:` で名指しが無いことを含む）を報告に書く。#596・#547・#237・#135・#645 には着手中のコメントだけを書き、本文・状態・ラベルは変えない。マージの後に閉じる issue の一覧と、閉じるときに付けるコメントの案（各1〜2行）を `## 報告` の「判断が必要なこと」に書く

スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる。

## 止まる条件
- 前提の事実が実物と食い違い、消すか残すかが変わる（例: `table.js` を jpml_pros しか読んでいない、Worker が `jpml_pros.html` のファイルを要る、pro/ が `fetch_youtube_channels.py` の出力を使う）。表に書いて、その項目は消さずに進め、報告の「判断が必要なこと」に書く。消す・残すの基準そのものが当てはまらない項目が出たときも同じ
- `docs/notes/pros-redirect-worker.md`・`docs/notes/redirects.md` に、`jpml_pros.html` のファイルを残すことを前提にした記述がある（ファイルは消さずに進め、報告に書く）
- jpml_pros 以外のページの生成物（HTML・JSON）が、再生成で変わる（`regenerate.py` で触った lib の分だけ全ページを作り直して比べ、変わったページと差分を報告に書いて止まる。sitemap の lastmod の揺れは除く）
- テスト・ワークフローの手動実行が、この変更で落ちる（直せるものは直してよい。直せなければ止まる）。変更と無関係な失敗は、原因を報告に書いて止まらない
- （未マージの work/ ブランチとの重なり）未マージの work/ ブランチが変えるファイルの同じ行・関数・節を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く。対象が複数なら重なる対象だけ外して進め〈外したものと理由を報告に書く〉、全部が重なるときだけ止まる、#277）
- issue #645 に他セッションの着手中コメントがある

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。判断が必要なことには、上の閉じる issue の一覧とコメントの案、残した項目と理由、CSP の扱いを書く
- マージは冒頭の「マージ:」の行のとおり（判断待ちで止まる）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1205-PRP-84.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 同じ Chat-Ref のコミット・ログは無し。`PRP` は同じセッションの続きの指示（このセッションに貼られた。指示文は別のセッションに貼る想定だったが、PRP-83 は完了済みで並行は無い）。指示欄の末尾は指示文の最後の行と一致。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）はそろっている。対象の issue #645・#596・#547・#237・#135 はすべて open。#645 に他セッションの着手中コメントは無い（コメントは 2026-11-16 の論点の移し1件だけ）
- 作業ブランチ: origin/work/1205-prp-retire は無い。`git checkout -b work/1205-prp-retire origin/cloudflare`（65eac8235）

## 報告
- 状態: 作業中
- ブランチ: work/1205-prp-retire
- ログ: https://github.com/retroeater/mj/blob/work/1205-prp-retire/docs/logs/CHAT-1205-PRP-84.md
- 比較URL: なし
- 確認用URL: なし
- マージ: 未
- issue: #645
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj cff709f4）: https://github.com/retroeater/mj-logs/tree/main/guide/cff709f4

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/cff709f4/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/cff709f4/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/cff709f4/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/cff709f4/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/cff709f4/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/cff709f4/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/420dd030.md
