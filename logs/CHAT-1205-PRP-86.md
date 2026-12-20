# CHAT-1205-PRP-86

- 着手日時: 2026-12-05
- 対象issue: #135
- ブランチ: work/1205-prp-audit
- 着手時HEAD: 31aad4178

## 指示

【Claude作成】Claude Code 向け指示：もう使われていない関数・スクリプト・画像・CSS・JS・データをリポジトリ全体で洗い出す（読むだけ）。あわせて #135 を閉じる
Chat-Ref: CHAT-1205-PRP-86
マージ: ドキュメントのみ（ログ）なので完了報告のうえ cloudflare へ入れてよい
貼る時機: いつでも（CHAT-1205-PRP-85 は完了・マージ済み）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1205-prp-audit の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1205-prp-audit を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1205-prp-audit origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
旧 jpml_pros.html の退役（#645、CHAT-1205-PRP-84・85）の後に、リポジトリ全体で、もうどこからも使われていない関数・スクリプト（.py・.mjs・.js）・画像・CSS・データのファイル・ワークフロー（の段）を洗い出し、消す候補の表を作る。この指示では何も消さない（消すのは表を見て平野さんが決めた後の指示）。あわせて、平野さんが閉じると決めた #135 を閉じる。

### 決定（2026-12-05、平野さん）
- #135 は閉じる（20:54）
- `generate_title_pages.final_counts()`（CHAT-1205-PRP-84 で呼び手が無くなった）は今消してよい（20:55）。`scripts/check_unused_names.py` の名指し（69行のあたり）も一緒に消す。未マージの work/1115-rsc-autowrite との衝突は、そちらを取り込むときに解く。実際に消すのは、この洗い出しの後の片付けの指示（この指示では消さない）
- ほかに、もう使われていない関数・.py・画像・CSS 等が無いかを包括的に確かめる（20:55）

### 前提（チャット側。平野さんの決定ではない）
- CHAT-1205-PRP-84 の `## 報告` の「判断が必要なこと」の 5 に、残した項目がある: `final_counts()`・`lib/pro_stats.fetch_sources()` が今は使わない「最強戦」タブ・旧「対局」・「鳳凰」の組も読む（毎朝の check_ampai）・`.github/workflows/check-meibo.yml`・`fetch-youtube.yml` のコメントに jpml_pros が残る・`fetch_youtube_channels.py`・`data/youtube_channels.json`（SNS ブックの YouTube の画像と帰り道の動画の情報のため）。これらも表に入れる。4 の work/1205-top と重なる文書5か所は、この指示の対象外（そちらのマージの後）
- `scripts/check_unused_names.py` はシートの登録（「連盟プロ以外」「別名」）の未使用を調べるもので、コードの未使用を調べる道具ではない（2026-12-05 に先頭の docstring で確かめた）
- 「使われていない」の判定で取りこぼしやすい参照（チャット側の案。実物に合わせて足してよい）: 文字列で組み立てた参照（`f"img/ogp/{page}..."`・`getattr`・ワークフローの `run:` の中のパス・`regenerate.py` の表）、HTML・JS・CSS・Python・ワークフロー・`_headers`・`_redirects`・`llms.txt`・サイトマップ・`wrangler.jsonc`・`.assetsignore`・`workers/` の参照、テストからだけの参照（テストだけが呼ぶ関数は「テストだけ」と分けて書く）、`docs/` の手順に書かれた手動のスクリプト（docs/notes/static-generation.md「メンテナンス用スクリプトの詳細」など。手で使う道具は未使用に数えない）
- 公開しているファイル（画像・ページ・JSON）は、サイトの中から参照が無くても外から参照されていることがある（過去の X の投稿の OGP 画像、検索エンジン・ほかのサイトからのリンク）。これは「消すと外の参照が切れうる」と分けて書く
- `books/`（凍結中、docs/notes/books-freeze.md）と `gh-pages` ブランチは消す候補にしない（凍結のため。表には「凍結」と書いて残す）
- 既に消すと決まって issue があるもの（例: 共有ボタンの部品 #530）は、表に issue 番号を添える

## 手順
1. 同じ論点の issue を検索する（`gh issue list --state all --search` で「未使用」「使われていない」「片付け」「削除」「unused」など。クローズ済みも）。見つかったら番号と状態を表の前に一覧で書く（止まらない）。#135 に CHAT-1205-PRP-85 の中断のコメントがあることを確かめ、上の決定のとおり、閉じる理由（配信するページの `abs.twimg.com/sticky` は0件、CSP の img-src は `'self' data: https:` で名指しが無く外す行も無い。CHAT-1205-PRP-84 の `## 報告` の 3）を1〜2行のコメントにして `gh issue close` で閉じる（「状況:」ラベルがあれば外す）
2. 今の origin/cloudflare で、種類ごとに使われていないものを洗い出す: (a) Python・JS・Worker の関数・定数・クラス (b) スクリプトのファイル（`scripts/`・`workers/`・ルートと `assets/` の .js）(c) 画像（`img/` ほか）(d) CSS のセレクタ（`style.css` ほか。HTML の焼き込みと JS・生成スクリプトの文字列の両方で引く）(e) データのファイル（`data/` ほか）(f) ワークフローとその段。調べ方（grep の語・道具）はログの `## 経過` に書く。新しい依存（pip・npm のパッケージ）は入れない（標準ライブラリと既にある道具で調べる）
3. ログの `## 経過` に表を全件で書く（略さない）: 種類・場所（ファイルと行）・最後に使っていたもの（分かれば、退役・置き換えたページや issue）・調べた参照（どこを見て無かったか）・処理の案（消す／残す／要判断）・理由。`git branch -r --no-merged origin/cloudflare` の各ブランチが使っているものは、その名前を書いて「要判断」にする。`## 報告` の「判断が必要なこと」には、表の「消す」「要判断」の件数と、平野さんが決める項目を短く書く（表への参照でよい）。#135 を閉じたことも書く

## 止まる条件
- 同じ論点の open issue に、他セッションの着手中コメントがある（表を作らずに止まり、番号を報告する）
- 洗い出しに新しい依存（パッケージ）が要ると分かった（入れずに、標準の道具でできた範囲の表を書いて止まる）
- 1つのセッションで全部を調べ切れない（調べた種類の表を書き、残った種類を報告に書いて止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（変わるのは docs/logs と docs/decisions だけ）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1205-PRP-86.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 同じ Chat-Ref のコミット・ログは無し。`PRP` は同じセッションの続き。指示欄の末尾は指示文の最後の行と一致。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）はそろっている。origin/work/1205-prp-audit は無い → `git checkout -b work/1205-prp-audit origin/cloudflare`（31aad4178）。実装を含まない（読むだけ・ログのみ）ため 0章ゲートの対象外
- 手順1（同じ論点の issue）: `search/issues` を `in:title` で「未使用」「使われていない」「片付け」「削除」「unused」「不要」「消す」「廃止」「棚卸し」（クローズ済みを含む）で引いた。この作業に関わるもの:
  - open: #530（共有ボタンの共通部品を消す。2026-10-24 の決定。着手中のコメント2件は 2026-10-10・10-23 のもので、どちらのブランチ〈work/1010-whs・work/1024-shr〉もリモートに無くマージ済み＝今の着手ではない）・#637（S15: saikyo 側の未使用クラス。着手中なし）・#280（JS の棚卸し）・#259（Bootstrap CSS を絞る）・#104（Bootstrap JS の依存の棚卸し）・#330（fetch_youtube_channels.py の取得失敗時。着手中なし）・#442（saikyo_mens.html の廃止の検討）
  - closed（同じ種類の片付けの前例）: #31・#56（未使用の CSS クラス）・#59（vendor の未使用）・#582（鳳凰戦の旧4ページ）・#645（jpml_pros）・#441・#613 相当の退役（jpml_titles・jpml_test）・#616・#617・#673・#531
  - 他セッションの着手中コメントのある open issue は無い（止まる条件に当たらない）
- #135: PRP-85 の中断のコメント（id 7434690848）があることを確かめた。閉じる理由のコメントを付け（件数0・CSP の img-src に名指しが無く外す行も無い）、「状況: 待ち」ラベルを外して閉じた（`gh issue close` はこの環境で使えないため `gh api -X PATCH .../issues/135 -f state=closed`）
- 手順2 の調べ方（標準ライブラリと git だけ。新しい依存は入れていない。スクリプトは scratchpad の audit/）:
  - (a) Python: `ast` で `scripts/` のテスト以外の各 .py の最上位の def・class・定数を集め、テスト以外の全 .py の AST の Name・Attribute・import の名前・キーワード引数と、.yml・.js・.mjs・.sh の字句（行頭の `#`・`//` のコメントを除く）で参照を数えた。自分のファイルの中でも外でも0なら候補。テストの中だけの参照は「テストだけ」、文字列の中だけの参照（`NAME_RESOLVERS` のキーなど）は別に記した。未使用の import は同じく AST で各ファイルを見た
  - (a) JS: assets・ルート・workers の .js・.mjs で `function 名前`・`const/let/var 名前 =`（入れ子を含む）を集め、コメントを除いた全 .js・.mjs・.py とルート・top/・r/ の HTML の字句で数えた
  - (b) ファイル: `scripts/` の各スクリプトをワークフロー・`workers/scheduler/schedule.json`・ほかのスクリプトの import・`regenerate.py`（`generate_*.py` はファイル名で拾う）で引き、無いものは docs の手順（手で使う道具）を見た。ルートと `assets/` の .js・.css は HTML（焼き込み）と生成スクリプトと JS の動的な読み込み（`script.src = '/assets/…'`）で引いた
  - (c) 画像・(e) データ: ファイル名とパス（`img/ogp/<区分>/` はディレクトリで）を、全ての追跡ファイル（vendor を除く）で引き、コード・配信するページ・テスト・docs・記録に分けて数えた。jpml_pros.html が使っていたものは `git show 0b2305a4b -- jpml_pros.html` の件数で確かめた
  - (d) CSS: style.css ほか（vendor を除く）の各セレクタのクラス・id を取り、HTML（配信するページ全件）・.js・.mjs・.py・.json・.xml の字句（テスト・docs・コメント・消す候補の share.py・share.js を除く）に無いものを候補にした。組み立てる名前（`'is-' + s[0]`・`` `z-${b.cls}` ``・`'ink' + t`・`'mj-houou-lg-' + pt.move`）と実行時に付くもの（typed.js の `.typed-cursor`）は外した
  - (f) ワークフロー: 各 .yml の `on:` と、ほかの .yml・schedule.json からの呼び出しを並べた。`run:` の中の `scripts/`・`data/`・`workers/` のパスが実在するか、`target_page` の値が `regenerate.py --list` にあるかを見た
  - 消す候補が未マージのブランチに使われていないかは、`git branch -r --no-merged origin/cloudflare` の13本の差分の追加・削除の行で候補の名前を引いた
- 訂正（PRP-84）: PRP-84 の洗い出しの表で「`img/note.svg`・`img/x.png`・`img/youtube.svg` は `lib/sns_icons` とその検査が使う」としたのは誤り。`lib/sns_icons.py` は形を写したインラインの SVG を持ち、ファイルはコメントで名指すだけ。3つとも旧 `jpml_pros.html` だけが使っていた（`git show 0b2305a4b -- jpml_pros.html` で x.png 857件・note.svg 205件・youtube.svg 82件）。`.mj-blank-line` と `pro_sheet.UPDATED` も旧 `generate_jpml_pros.py` だけが使っていた取りこぼし。下の表の 5〜9 に入れた

### 表（origin/cloudflare 31aad4178）

処理の案: 消す＝使い手が無く、消してよい根拠がある／残す＝使っている・意図して置いている／要判断＝平野さんの決定が要る・未マージのブランチやワークフローの手動実行に関わる。「外の参照」は、配信しているファイルで、消すと外（過去の X の投稿・検索エンジン・ほかのサイト）からの参照が切れうるもの。

| # | 種類 | 場所 | 最後に使っていたもの | 調べた参照（無かった所） | 処理の案 | 理由 |
|---|---|---|---|---|---|---|
| 1 | 関数 | `scripts/generate_title_pages.py:1257` `final_counts()`・`scripts/check_unused_names.py:69` の行 | 旧 jpml_pros.html の「決勝進出」（#645 で退役） | コードの呼び出し0（`check_unused_names.NAME_RESOLVERS` のキーの文字列だけ）・テスト0 | 消す | 2026-12-05 の決定。`check_unused_names.py` の行は work/1115-rsc-autowrite の変更の範囲（65〜73行）。衝突はそちらの取り込みで解く（決定どおり） |
| 2 | スクリプト | `scripts/lib/share.py`（全体: `SHARE_STATUS_HTML`・`build_share_button()`・`script_tag()`） | live/ の共有ボタン（1ad5f2bc8 で live/ の一覧から外れた、#362 は closed） | import 0・テスト0・HTML 0 | 消す | #530 の 2026-10-24 の決定（#362 のマージの後に消す）。#530 はこの片付けで閉じられる |
| 3 | スクリプト | `assets/share.js` | 同上 | 配信するページの読み込み0・JS の動的読み込み0（ほかの JS のコメントだけ） | 消す（外の参照） | #530。`/assets/share.js` は配信しているが、ページから読まれていない |
| 4 | CSS | `style.css:971-1036`「共有ボタン(共通部品、#409)」（`.mj-share`・`.mj-share-btn-round`・`.mj-share-toast`・`.mj-share .dropdown-menu …`） | 同上 | share.py・share.js のほかに使い手なし（`.mj-book-share` は凍結の books/ で別） | 消す | #530 |
| 5 | 画像 | `img/x.png` | 旧 jpml_pros.html（857件、#645） | コード0・配信するページ0（テスト `test_safe_url.py` の引数の文字列だけ） | 消す（外の参照） | PRP-84 の取りこぼし（上の訂正） |
| 6 | 画像 | `img/note.svg` | 旧 jpml_pros.html（205件、#645） | コード0（`lib/sns_icons.py:7` のコメントだけ）・配信するページ0 | 消す（外の参照） | 同上。`sns_icons.py` のコメントは形の出典として残すか、消すときに直す |
| 7 | 画像 | `img/youtube.svg` | 旧 jpml_pros.html（82件、`YOUTUBE_FALLBACK_IMG`、#645） | 同上 | 消す（外の参照） | 同上 |
| 8 | CSS | `style.css:248` `.mj-table .mj-blank-line` | 旧 generate_jpml_pros.py の所属のセル（405件、#645） | HTML・JS・py 0 | 消す | PRP-84 の取りこぼし |
| 9 | 定数 | `scripts/lib/pro_sheet.py:24` `UPDATED = "最終更新"` | 旧 generate_jpml_pros.py（0b2305a4b で使い手が消えた、#645） | コード0・テスト0 | 消す | PRP-84 の取りこぼし。あわせて同じファイル28行のコメント「成績の8列は lib/pro_stats.py」も古い（成績の8列は読まない） |
| 10 | 画像 | `img/box-arrow-up-right.svg` | 旧 rh_links.html・jpml_links.html（a08a54fc3・fc2798f31、#531・#616） | どこにも0（docs・記録を含む） | 消す（外の参照） | 廃止したページの名残 |
| 11 | 画像 | `img/download.svg` | 辞書のダウンロードボタン（0b8e700ce で外した、#377） | どこにも0 | 消す（外の参照） | 同上 |
| 12 | CSS | `style.css:434-438`（`#titles_table`・`#test_table`・`#live_table`・`#wayhome_table`・`#en_table` の td:nth-child(2)）・`445-446`（#titles_table）・`498-506`（#titles_table 固有）・`508-517`（#test_table）・`530-539`（#live_table）・`541-548`（#wayhome_table）・`550-557`（#en_table） | 旧 jpml_titles.html（#441）・jpml_test.html（#613）・video_live.html（live/ へ）・旧 video_wayhome.html の表・video_en.html（#617） | 配信するページ・JS・py に id 0（`table_id` で組み立てるのは rh_results・rh_results_detail・mens の3つだけ） | 消す | 廃止・作り直したページの名残。216・263・561行のコメントの例「#titles_table」も直す（216行は PRP-84 で私が例に替えた行） |
| 13 | CSS | `style.css:450-467` `.mj-table-3col`・`469-485`・`569-576` `#mtsuku_table` | 旧 video_mtsuku.html（db1267462 で mtsuku/ へ、#570） | HTML・JS・py 0 | 消す | 同上 |
| 14 | CSS | `style.css:519-528` `#logs_table` | 旧 resource_logs.html（log/ へ） | 同上 | 消す | 同上 |
| 15 | CSS | `style.css:11-13` `.google-visualization-table-table`・`158` `.googlechart` | Google Charts を使っていた旧ページ（#7・#35・#582） | 同上 | 消す | Google Charts の依存は解消済み |
| 16 | CSS | `style.css:122` `img.rectangle` | 不明（旧テンプレートの名残と見る。推測） | 同上 | 消す | 使い手なし |
| 17 | CSS | `style.css:2072` `.mj-saikyo-n-hit-head`・`2142-2149` `.mj-saikyo-n-menu`（`.mj-saikyo-n-menu .mj-saikyo-n-row` を含む）・`2151` `.mj-saikyo-n-menu-title` | 最強戦の旧トップ（fdb8ae69c の前） | HTML・JS・py 0。`promo_video/saikyo/capture.mjs` が使うのは `-hit-toggle` だけ | 消す | #637 の S15 の残り（S15 の7種のうち `-search`・`-search-input`・`-hit-toggle`・`-toggle` は今も字句がある） |
| 18 | CSS | `style.css:4692` のセレクタの並びの `.mj-houou-lg,` | 不明（`mj-houou-lg-card` などの接頭辞だけが使われる） | 単独の `mj-houou-lg` は HTML・JS・py 0（`'mj-houou-lg-' + pt.move` は別の名前） | 消す | 並びから1つ外すだけ |
| 19 | 定数 | `scripts/check_saikyo_unregistered.py:39` `WARNING_TARGETS` | 作ったとき（662723d4c）から使い手なし | コード0・テスト0 | 消す | 使い手なし |
| 20 | 定数 | `scripts/lib/abema_book.py:69-71` `ROLE_HOST`・`ROLE_PLAY_BY_PLAY`・`ROLE_COMMENTARY` | 作ったとき（1b0830a60、#425）から使い手なし | コード0・テスト0 | 消す | 同上 |
| 21 | 定数 | `scripts/lib/live_extract.py:43` `TARGET_WARS` | UT-04 の転記用のファイル（961313e83 で削除、#438） | コード0・テスト0 | 消す | 同上 |
| 22 | 関数 | `scripts/generate_resource_dictionary.py:124` `check_text()` | `--check` の追加（27be2a941、#533）で呼び手が外れた | コード0・テスト0 | 消す | 同上 |
| 23 | 関数 | `scripts/lib/sheets_write.py:180` `add_sheet()` | 会報のリーグの一回きりの読み手（0ba5fe03b で削除） | コード0・テスト0 | 消す | 同上 |
| 24 | 関数 | `scripts/lib/sheets.py:249` `_sheet_gids()` | gviz で読んでいたとき（8bcb3a6e2 で Sheets API に替えて呼び手が消えた、#557） | コード0。テスト `test_sheets_filter.py:173` だけ | 消す（テストも） | テストだけ。`check_sheets_reader.py:120` のコメントも直す |
| 25 | 関数 | `scripts/lib/abema_book.py:343` `video_urls()` | 4791a154c（#425）で呼び手が替わった | コード0。テスト `test_abema_book.py` だけ（4件） | 消す（テストも） | テストだけ |
| 26 | import | `scripts/check_wayhome.py:27` の `live` | 25c2299db（タブの確かめを替えた） | ファイルの中で使っていない・テストも差し替えていない | 消す | 未使用の import |
| 27 | 関数 | `scripts/actions_dashboard.py:159` `edges()` | 作ったとき（a3d324a45）からコードの呼び手なし | コード0。テスト `test_actions_dashboard.py:105` だけ | 要判断 | 運行表の流れ図の辺を返す関数で、図は `flow()` が別に描く。作りかけを残したのか分からない |
| 28 | 定数 | `scripts/fetch_x_posts.py:71` `STATUS_RE` | 一回きりのログ直しのモード（2135b970f で削除） | cloudflare のコード0・テスト0 | 要判断 | 未マージの **work/1103-ryo5** の追加のコード（`fx.STATUS_RE.search`）が使う。消すならそのブランチの扱いとあわせて |
| 29 | 関数・読み込み | `scripts/lib/pro_stats.py` の `fetch_sources()` が読む「リーグ」（`league_maps()`）・旧「対局」（`LIVES`・`LIVES_HEADERS`・`lives_cells`）・「最強戦」（`SAIKYO`・`SAIKYO_NAME`）・「鳳凰」の組（`houou_groups()`・`houou_tab.fetch_rows(GROUP_KEYS)`） | 旧 jpml_pros の成績の8列・Ampai の URL（#645 で消した `build()`・`ampai_urls()`） | `check_ampai.py` が使うのは `periods()`（「鳳凰」「桜花」の期だけ）と `missing_ampai_periods()`。`Sources` のほかの項目を読むコードは0 | 要判断 | 毎朝の check_ampai（`check-meibo.yml`）で要らないタブを4つ読む。消すとシートを読む回数が減り、旧「対局」などを消してもこの検査が落ちなくなる。直すと `check-meibo.yml` の手動実行（dry_run 既定）で確かめる |
| 30 | ワークフロー | `.github/workflows/check-meibo.yml:12`・`fetch-youtube.yml:6` のコメントの jpml_pros | 旧 jpml_pros.html（#645） | — | 要判断 | コメントだけだが、ワークフローを変えると手動実行が要る。`fetch-youtube.yml` は未マージの **work/1203-prp-yt**（#330 の確かめ用）が変える。そのブランチは `target_page: jpml_pros`（もう無いページ）を指しているので、#330 の確かめをやり直すなら直す |
| 31 | ワークフローの段 | `.github/workflows/check-assets.yml:94-96` の `allowed()` の `houou_race`・`houou_leagues_data.json`・`ouka_leagues_data.json` | 鳳凰戦の旧4ページ（#582 で消した） | ルートにそのディレクトリ・ファイルは無い | 要判断 | 許可の一覧に残っているだけで害は無い。直すと check-assets の手動実行が要る |
| 32 | スクリプト | `scripts/promo_video/houou_race/`（setup.sh・build.sh・capture.mjs・compose.py） | 順位変動の告知動画（撮るのは `ryoei.pro/houou_race.html`。旧ページは #582 で消した） | ワークフロー0・import 0（手で使う。docs/notes/houou-race.md） | 要判断 | 同じ動画を作り直すことはもうできない（撮る先が無い）。型として残すか |
| 33 | ファイル | `scripts/fetch_youtube_channels.py`・`data/youtube_channels.json`・`fetch-youtube.yml` の channels の段 | — | `update_sns_book.load_youtube_icons()`（SNS ブックの YouTube の画像）が読む | 残す | 使っている（#330 は取得失敗時の確かめ） |
| 34 | 定数 | `scripts/generate_saikyo_pages.py:163` `VS_REDIRECT_LINES`・`181` `MENU_DIRS`・`221` `MENU_REDIRECT_LINES` | — | テストだけ（`test_saikyo_redirects.py` ほか） | 残す | `_redirects` に手で書く行の正としてテストが照らす（意図して置いている） |
| 35 | 定数 | `scripts/lib/pro_sheet.py:30` `RETIRED`・`33` `RETIRED_AMPAI`・`scripts/lib/live.py:37` `RETIRED_OTHER_HEADERS` | — | テストだけ | 残す | 廃止した列を読み戻していないことをテストで確かめるために置く（コメントのとおり） |
| 36 | 定数 | `scripts/lib/live.py:28` `MATCH_HEADERS`・`32` `VIDEO_HEADERS` | 旧「放送対局」「連盟ch」シート（#438） | コードは `live_layer3.py` のコメント・docstring だけ。テスト1件 | 残す | レコードの形の説明として docstring が名指す。消すなら説明を書き換える（優先は低い） |
| 37 | 定数 | `scripts/check_unused_names.py:49` `NAME_RESOLVERS` | — | テスト `test_name_resolvers.py` だけ | 残す | テストが名前を解決する関数とこの表を比べる（意図して置いている） |
| 38 | 定数 | `scripts/check_sheets_reader.py:24` `VERIFY_ONLY_SPREADSHEET_ID` | — | 同じファイル49行が名前を文字列で使い、テストが照らす | 残す | 使っている（ID の出所の表） |
| 39 | 関数 | `scripts/lib/sheets.py:114` `_print_summary()` | — | `@atexit.register` で呼ばれる | 残す | 使っている |
| 40 | 定数 | `workers/ask/src/ask.mjs:140` `ANSWER_SYSTEM`・`query.mjs:35` `SEAT_NOTE` | — | テストだけ（`ask.test.mjs`・`query.test.mjs`） | 残す | 鳳凰戦の既定の文をテストが照らす（本体は `answerSystem()`・`seatNote()` を呼ぶ） |
| 41 | JS | `index.js:221` `portfolioLightbox` | — | 代入の後に使わない | 残す | テンプレート（iPortfolio）の初期化で、代入は副作用のため |
| 42 | CSS | `index.css:315-319` `.typed-cursor` | — | typed.js が実行時に付ける | 残す | 使っている |
| 43 | CSS | `style.css` の `.ink0`〜`.ink13`（4785-4798）・`.z-up`・`.z-down`（3616-3622）・`.z-play-up`・`.z-play-down`（5121-5125）・`.is-draw`（2376）・`.mj-houou-lg-up`・`-down`（4890） | — | 名前を組み立てて付ける（league.js の `'ink' + t`・`'mj-houou-lg-' + pt.move`、league_race.js の `` `z-${b.cls}` ``、saikyo.js の `'is-' + s[0]`） | 残す | 使っている |
| 44 | スクリプト | `scripts/build_ogp_image.py`・`build_station_list.py`・`chat_ids.py`・`sync_all_logs.py`・`sync_books_calendar.py` | — | ワークフロー0・import 0 | 残す | 手で使う道具（docs/notes/ogp.md・log-stations.md・cloud-sessions.md・books-calendar.md） |
| 45 | スクリプト | `scripts/promo_video/` の dictionary・houou・jwrc・live・log・ouka・saikyo・saikyo_renewal・title・wrcr | — | ワークフロー0（手で使う） | 残す | 告知動画の型（docs/notes/page-announcement.md）。撮る先のページは今もある |
| 46 | 画像 | `img/ogp.png` | — | books/（凍結）・`build_ogp_image.py`・配信するページ201件 | 凍結 | books/ が使う（docs/notes/ogp.md） |
| 47 | CSS・JS | books/ の `.mj-book-share`・`assets/books.js` ほか | — | — | 凍結 | books/ は開発凍結（docs/notes/books-freeze.md）。#530 の決定でも対象外 |
| 48 | 画像 | `img/hero-bg.webp`・`img/profile-img.webp`・`img/twitter.svg`・`img/125_arr_hoso.png`・`img/Mind_Games_…webp`・`img/avatar.svg`・`img/ogp/*/index-white.png`（10区分）・`img/ogp/wayhome/index-20261122.jpg`・`favicon.ico`・`apple-touch-icon.png` | — | どれも配信するページか生成・CSS が使う（wayhome の画像は名前を組み立てる） | 残す | 使っている |
| 49 | データ | `data/` の9ファイル（broken_images・live_channel_raw・live_pages・live_thumbs・rakuten_books・security/known-history-hits・stations_n02・youtube_channels・youtube_meta） | — | どれもワークフローか生成・検査のスクリプトが読み書きする | 残す | 使っている |
| 50 | ワークフロー | 29本すべて | — | 手動だけの3本（ask-weekly・check-sheets-reader・security-check）は先頭のコメントで手動だけと決めている。ほかは run-daily・weekly・monthly・push・ほかのワークフローから呼ばれる。`run:` の中のパスはすべて実在、`target_page` の値はすべて `--list` にある | 残す | 使っている（コメントの古さは 30・31） |
| 51 | 配信設定 | `.assetsignore` の `.youtube_api_key`・`_headers` の `/pro/:slug/plans.ics` | — | 前者は鍵のファイルを誤って公開しない予防、後者は pro/ の1,098件に当たる | 残す | 意図して置いている |

### 報告から移した項目（CHAT-1221-ACF-61）

- 判断が必要なこと:
  1. 表（`## 経過`「表」）は51行。「消す」26行（1〜26）、「要判断」6行（27〜32）、ほかは残す・凍結
  2. 「消す」のうち、既に決まっているもの: 1（final_counts、2026-12-05）・2〜4（共有ボタンの共通部品、#530。#362 は closed なので条件を満たした）・17（#637 の S15 の残り）。ほかは使い手が無いという根拠だけなので、まとめて消してよいか
  3. 「消す（外の参照）」の画像5つ（x.png・note.svg・youtube.svg・box-arrow-up-right.svg・download.svg）と assets/share.js: サイトの中の参照は0だが、配信しているので外からの直リンクは切れうる。消してよいか
  4. 要判断: 27 `actions_dashboard.edges()`（テストだけ）・28 `fetch_x_posts.STATUS_RE`（work/1103-ryo5 が使う）・29 `pro_stats.fetch_sources()` の要らない4タブの読み込み（毎朝の check_ampai）・30 ワークフローのコメント2か所（work/1203-prp-yt が `target_page: jpml_pros` を指したまま）・31 check-assets.yml の旧ディレクトリ・ファイルの許可・32 promo_video/houou_race（撮る先のページが無い）
  5. PRP-84 の訂正: 表の 5〜9（img/x.png・note.svg・youtube.svg・.mj-blank-line・pro_sheet.UPDATED）は PRP-84 で消すべきだった jpml_pros 専用の取りこぼし。PRP-84 のログの「lib/sns_icons が使う」は誤り（`## 経過` の訂正）

## 報告
- 状態: 完了（消す・要判断の項目は平野さんの判断待ち）
- ブランチ: work/1205-prp-audit
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1205-PRP-86.md
- 比較URL: なし
- 確認用URL: なし
- マージ: 済（docs/logs・docs/decisions のみ。指示の「マージ:」の行のとおり）
- issue: #135 を閉じた（閉じる理由のコメント、「状況: 待ち」ラベルを外した）
- 判断が必要なこと: なし
- 未確認の項目: なし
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
