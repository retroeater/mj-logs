# CHAT-1205-TOP-29

- 着手日時: 2026-12-05
- 対象issue: #101
- ブランチ: work/1205-top（TOP-28 から続けて使う）
- 着手時HEAD: 2eedfdbcb

## 指示

【Claude作成】Claude Code 向け指示：新トップの公開のブランチ work/1205-top に canonical を足し、マージの直前の状態で待たせる（#101）
Chat-Ref: CHAT-1205-TOP-29
マージ: 判断待ちで止まる（公開の日に、チャット側が別のマージの指示を出す。この指示ではマージしない）
貼る時機: CHAT-1205-TOP-28 の判断待ちの後（TOP-28 と同じセッションの続きで可）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1205-top への push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。未マージの work/1205-top を続けて使う（新トップの公開のブランチのため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。取り込みで生成物でない文書が衝突したとき、両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。生成されたページの衝突は取り込んだ後のスクリプトで生成し直して解く。それ以外の衝突は解かずに止まる

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。
   CHAT-1205-TOP-28 のログの `## 報告` の状態が「判断待ち」であることを確かめ（違えば何もせず止まる）、その状態の末尾に ` / 続き: CHAT-1205-TOP-29` を足す。

## 目的

TOP-28 で作った新トップの公開（`index.html` への切り替え）は、公開の日までマージしない。それまでに、チャット側のプレビューの確かめで見つかった canonical の欠けを直し、cloudflare を取り込んでマージの直前の状態（テスト・差分・作り直しの確かめが済んだ状態）にして待たせる。

### 決定（2026-12-05、平野さん。TOP 系列のチャットで）

- TOP-28 のマージは承認する。ただし新トップの公開はまだなので、公開の準備は直前まで進め、マージは公開の日に行う（公開の日は平野さんが後で決める）
- 進め方は「公開のブランチ work/1205-top を、マージの直前の状態で待たせる」（案A）。pro/ のときの「公開の段」を戻すコミットで分ける形（案B）は採らない
- canonical を付けてからマージする（自分自身を指す canonical。docs/notes/cloudflare.md の canonical の基準）
- TOP-28 の「判断が必要なこと」のうち、`top/birthdays.json` の置き場所（今の URL のまま）・ナビのロゴの href（`/index.html` のまま）は、そのままでよい

### 前提（チャット側。平野さんの決定ではない。実物で確かめてから進める）

- チャット側がプレビュー（`/`、2026-12-05）で見た: noindex は無く、`og:url` は `https://ryoei.pro/`、サイトマップに `/` があるが、`<link rel="canonical">` が無い（houou/ は付いている）。新トップはクエリで中身を選ばない見込み（`?…` を読むなら canonical の基準に当てはめて判断し、ログに書く）
- canonical は `lib/page.py` の `PageMeta.canonical` で渡し、値は og:url と同じ `https://ryoei.pro/` にする見込み（要確認）。検査を1本足す
- `docs/notes/redirects.md` の `/top`・`/top/` の「入れた日」は、この指示では「公開の日（未定）」の形にし、公開のマージの指示で日付を入れる
- 公開の日のマージの指示で、もう一度 cloudflare を取り込み、確かめ直してからマージする。この指示の確かめは、そのときの手間を減らすためのもの

## 手順

1. canonical を足し、検査と docs（`docs/notes/top-page.md`、`docs/decisions/top.md` に上の決定）を直す。`docs/notes/redirects.md` の日付を上のとおりにする
2. origin/cloudflare を取り込み、次を確かめてログに書く: テスト（`python3 -m unittest discover -s scripts/tests`）が通る／cloudflare との差分（`git diff --name-only origin/cloudflare...HEAD`）が TOP-28 とこの指示の変更・ログ・決定だけ／`regenerate-page.yml` の作業ブランチでの手動実行（dry_run・all・compare_ref＝その時点の origin/cloudflare）の差の出た生成物の一覧（楽天の書影の取り直しによる差は、同じコードどうしの比べでも出るなら分けて書く）
3. 自己レビュー（docs/notes/self-review.md）をし、ブランチ名の別名 URL でプレビューできる状態にして（`/` の canonical を画面のソースで確かめる）、cloudflare との差分の一覧をログに書いて止まる。#101 に「公開の日まで work/1205-top で待つ」とコメントし、着手中を解除する

スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる

## 止まる条件

- TOP-28 が判断待ちでない、または work/1205-top がすでにマージ済み
- `PageMeta.canonical` の仕組みが上の前提と違い、新トップに付けられない（違いを書いて止まる）
- 上の扱いで解けない衝突が出た
- 未マージの work/ ブランチが TOP-28 の変えたファイル（`scripts/generate_top_page.py`・`index.html`・`_redirects`・`llms.txt`・サイトマップの生成）の同じ行・関数を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
- #101 に他セッションの着手中コメントがある

## 完了条件

- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、行が無くても完了報告のうえマージしてよい）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1205-TOP-29.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認（2026-12-05）

- Chat-Ref の重複: `git log --all --grep=CHAT-1205-TOP-29` は0件
- 指示欄の末尾は指示文の最後の行と一致
- 冒頭の雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし
- TOP-28 のログの状態は「判断待ち」。末尾に ` / 続き: CHAT-1205-TOP-29` を足した
- work/1205-top: リモートにあり（2eedfdbcb、ローカルと同じ）、cloudflare にマージされていない
- #101: 他セッションの着手中コメントなし（直近は TOP-28 の判断待ち）。着手中コメントを付けた

### 手順1: canonical（b2b01bfb7）

- 前提の確かめ: `scripts/lib/page.py` の `PageMeta.canonical`（既定 `None`）を `_render_canonical()` が `<link rel="canonical">` にする。前提どおり
- 新トップはクエリを読まない: `assets/top.js`・`assets/top_ask.js`・`assets/nav.js`・`navbar.js` に `location.search`・`location.hash`・`URLSearchParams` は0件（`location` は `origin` と `pathname` だけ）。docs/notes/cloudflare.md の canonical の基準で「自分自身を付ける」側
- `generate_top_page.py` の `render()` に `canonical=PAGE_URL`（`https://ryoei.pro/`、og:url と同じ）
- 検査: `test_panel_order_and_head` に canonical が1件だけあることを足した。修正前のコード（07f1bff7a の worktree に新しい検査だけ写す）では FAIL、修正後は全 2690 件 OK
- `index.html` は鍵が無くローカルで生成できないので、`render()` の `<head>` に合わせて canonical の1行を足した（差は `+<link rel="canonical" href="https://ryoei.pro/">` の1行だけ。足した後 `<head>` は一致）
- `docs/notes/top-page.md`（配信の行・切り替えの節）と `docs/decisions/top.md`（指示の決定）を直した
- `docs/notes/redirects.md` の `/top`・`/top/` の「入れた日」: 指示は「公開の日（未定）」の形だが、`scripts/tests/test_fetch_redirect_counts.py` の `test_real_inventory_added_dates_are_dates` が先頭の日付を求めて FAIL した。規則（検査）の側を優先し、`2026-12-05（仮。公開の日〈未定〉に、公開のマージの指示でその日付に直す…）` の形にした（下の「判断が必要なこと」）

### 手順2: cloudflare の取り込みと確かめ

- origin/cloudflare（c10510937、19コミット先）を merge（3d4a0800d）。`git merge-tree` で衝突なし。`docs/notes/pro-pages.md` は自動の取り込み（別の箇所）
- テスト: 2690 件 OK
- 未マージの work/ ブランチで `scripts/generate_top_page.py`・`index.html`・`_redirects`・`llms.txt`・サイトマップの生成・`scripts/lib/page.py` を変えているもの: 0本
- 起動前に実行中・待機中の run: 無し
- `regenerate-page.yml`（作業ブランチ、dry_run・all）:
  - run 47490613036（compare_ref＝origin/cloudflare c10510937）: 成功、「compare: 差分なし」
  - run 47490621835（compare_ref＝作業ブランチ自身 3d4a0800d、同じコードどうし）: 成功、「compare: 差分なし」
  - 楽天の書影による差は、どちらの比べにも出なかった。手で足した `index.html` の canonical の行も、生成し直した結果と一致した（違えば比べに `index.html` が出る）
- その後 origin/cloudflare が 65eac8235 に進んだ（ほかのセッションのログと `regenerate-page.yml` のタイムアウトを30分にする変更。生成スクリプトは変えていない）ので取り込んだ（f733e93b0）。テスト 2690 件 OK。生成に関わる変更が無いので比べは回し直していない

### 手順3: 自己レビュー・プレビュー

自己レビュー（新しい文脈のサブエージェント、b2b01bfb7 の差分）: 要修正0件、提案2件

| 指摘 | 扱い |
|---|---|
| docs/notes/cloudflare.md の canonical の基準で「付けないページ: トップ階層」が新トップと紛らわしく、付けているページにトップが無い | 直した（「トップ階層の旧ページ」にし、付けているページにサイトのトップを足した、f7117baaa） |
| docs/notes/redirects.md の仮の日付の間、「最後の棚卸し」の初回もその日を起点にしている | 直した（公開のマージで初回も直すと注記、f7117baaa） |

プレビュー（ブランチ名の別名 URL、3d4a0800d のビルド。f7117baaa 以降は docs のみ）: `curl`（UA に mj-internal）で `/` のソースの8行目に `<link rel="canonical" href="https://ryoei.pro/">`、14行目に og:url `https://ryoei.pro/`、`name="robots"` は無し。`/top`・`/top/` は 301 → `/`、`/top/birthdays.json` 200。見た目は変えていないので画面は撮り直していない

#### cloudflare との差分（`git diff --name-only origin/cloudflare...HEAD`）

TOP-28 の一覧（TOP-28 のログ「cloudflare との差分」）に、この指示の変更（`scripts/generate_top_page.py`・`scripts/tests/test_top_page.py`・`index.html` の canonical、docs/notes の top-page・redirects・cloudflare、`docs/decisions/top.md`）とログ（`docs/logs/CHAT-1205-TOP-28.md`・同 `CHAT-1205-TOP-28/` の画面・`docs/logs/CHAT-1205-TOP-29.md`）を足したもの。生成物は `index.html`・`top/index.html`（削除）・`data/rakuten_books.json`（TOP-28 の生成し直しでの楽天の書影の取り直し）だけ

## 報告

- 状態: 取り下げ（2026-12-09 の決定、CHAT-1209-TOP-62。work/1205-top の公開の準備は CHAT-1209-TOP-53〜55 で cloudflare から作り直した） / 続き: CHAT-1206-TOP-38
- ブランチ: work/1205-top
- ログ: https://github.com/retroeater/mj/blob/work/1205-top/docs/logs/CHAT-1205-TOP-29.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1205-top
- 確認用URL: プレビューあり（URL は最終報告）。`/` のソースに `<link rel="canonical" href="https://ryoei.pro/">`
- マージ: 未（公開の日のマージの指示を待つ）
- issue: #101
- 判断が必要なこと:
  - 公開の日のマージ（公開の日は平野さんが決める。その指示で cloudflare を取り込み直して確かめ直す）
  - `docs/notes/redirects.md` の `/top`・`/top/` の「入れた日」は、検査（`test_fetch_redirect_counts.py`）が先頭の日付を求めるため「公開の日（未定）」だけにできず、仮の `2026-12-05` に注記を付けた。公開のマージの指示で、その日付と「最後の棚卸し」の初回を直す
- 未確認の項目:
  - 本番での見え方（マージ前のため）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 4047670f）: https://github.com/retroeater/mj-logs/tree/main/guide/4047670f

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/4047670f/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/4047670f/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/4047670f/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/4047670f/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/4047670f/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/4047670f/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/d1387058.md
