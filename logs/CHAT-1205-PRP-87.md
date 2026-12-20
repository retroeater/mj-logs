# CHAT-1205-PRP-87

- 着手日時: 2026-12-05
- 対象issue: #530
- ブランチ: work/1205-prp-clean
- 着手時HEAD: 6e8a876b4

## 指示

【Claude作成】Claude Code 向け指示：使われていない関数・定数・CSS・画像・JS を消す（CHAT-1205-PRP-86 の表の #1〜#27。#28 は残す）。あわせて #530 を閉じる
Chat-Ref: CHAT-1205-PRP-87
マージ: 承認済み（チャットで。2026-12-05 21:47、平野さん。条件つき: 下の「止まる条件」に1つでも当たればマージせずに止まる）
貼る時機: いつでも（CHAT-1205-PRP-86 は完了・マージ済み）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1205-prp-clean の作成と push、cloudflare へのマージを許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1205-prp-clean を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1205-prp-clean origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1205-PRP-86 で洗い出した、もうどこからも使われていない関数・定数・import・CSS・画像・JS を消す（同ログの `## 経過`「表」の #1〜#27）。ワークフローを変えるもの（#29〜#31）と告知動画のスクリプト（#32）は次の指示（CHAT-1205-PRP-88）で行う。

### 決定（2026-12-05、平野さん）
- 表の「消す」で外から参照されないもの（#1・#2・#4・#8・#9・#12〜#26）はまとめて消してよい（21:24）
- 「消す（外の参照）」の6つ（#3 `assets/share.js`・#5 `img/x.png`・#6 `img/note.svg`・#7 `img/youtube.svg`・#10 `img/box-arrow-up-right.svg`・#11 `img/download.svg`）も消す（21:25）
- #27 `actions_dashboard.edges()` はテストと一緒に消す（21:26）
- #28 `fetch_x_posts.STATUS_RE` は残す。未マージの work/1103-ryo5（CHAT-1103-RYO-05、判断待ち）が使うため、その扱いが決まるまで（21:39）
- #1 `final_counts()` は `check_unused_names.py` の名指しの行も消す。未マージの work/1115-rsc-autowrite との衝突は、そちらを取り込むときに解く（20:55）
- 条件（下の止まる条件）を満たせば cloudflare へのマージまで進めてよい（21:47）

### 前提（チャット側。平野さんの決定ではない）
- 消す対象・場所・理由は CHAT-1205-PRP-86 のログ（cloudflare の docs/logs/CHAT-1205-PRP-86.md）の `## 経過`「表」の各行が正。表の「理由」の欄に書かれた付随の直し（#6 の `lib/sns_icons.py` のコメント、#9 の `pro_sheet.py` 28行のコメント、#12 の `style.css` 216・263・561行のコメントの例、#24 の `check_sheets_reader.py:120` のコメント）も行う
- #530（共有ボタンの見直し）は、#2〜#4 を消すと共通部品の扱いが終わる見込み（PRP-86 の表 #2「#530 はこの片付けで閉じられる」）。#530 の本文の「決めること」と、2026-10-24 の決定（表 #2 の理由）を含むコメントを読み、残りが無いかを確かめる（要確認）
- 表を作った時点（origin/cloudflare 31aad4178）から cloudflare が進んでいる。消す前に、各対象の参照が今も0か（`git grep`、テストを含む）を確かめ直す

## 手順
1. 表の #1〜#27（#28 を除く）の各対象について、今の origin/cloudflare で参照が0（表の「調べた参照」と同じ範囲）であることを確かめ直し、ログの `## 経過` に行ごとの結果を書く。参照が増えていたものは消さずに表に書く。そのうえで消し、付随のコメントを直す。テストだけが使う関数（#24・#25・#27）はそのテストも消す。docs で消すファイル名・関数名を名指ししている所を `git grep`（docs/decisions・docs/logs・docs/gsc・handover-archive の過去の行を除く）で探し、今あるもののように書いた記述を直す
2. 確かめ: `python3 -m unittest discover -s scripts/tests` と、変えた Worker があれば `workers/<名前>/test/`。全ページの dry run の比べ（`regenerate-page.yml` を作業ブランチの ref・target_page all・dry run・比べの相手は `origin/cloudflare`〈`cloudflare` と書くと参照の誤りで落ちる。CHAT-1205-PRP-84 の `## 報告` のエラー〉）で、配信するページの差が無いことを確かめる（sitemap の lastmod の揺れは除く）。CLAUDE.md の自己レビュー（docs/notes/self-review.md）を行う
3. CLAUDE.md「ブランチ運用」のとおり cloudflare へマージし、push 検知の再生成の結果（変わったページの有無）と、本番で消した画像・JS の URL が 404 になったこと（UA に mj-internal）を確かめる（15分で終わらなければ「未確認の項目」に回して完了にする）。#530 は、残りが無ければ消したもの・マージの SHA を書いたコメントを付けて `gh issue close` で閉じる（「状況:」ラベルがあれば外す）。残りがあれば閉じずに、残りをコメントと報告に書く

スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる。

## 止まる条件（1つでも当たればマージせずに止まる）
- 全ページの dry run の比べで、配信するページに差が出た（sitemap の lastmod の揺れは除く）
- テストが落ちる（この変更で落ちるテストのうち、消した関数を試すものは消してよい。それ以外は直せなければ止まる）。変更と無関係な失敗は、原因を報告に書いて止まらない。一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない
- 対象の参照が0でなくなっていて、消すか残すかの判断が要る（その対象は消さずに進め、報告に書く。全部が当たるときだけ止まる）
- 決定に無い形を選ぶ必要が出た（消す範囲を表の外に広げる、など）
- （未マージの work/ ブランチとの重なり）未マージの work/ ブランチが同じ行・関数・節を変えている（#1 の `check_unused_names.py` と work/1115-rsc-autowrite は決定のとおり進めてよい）。ほかは重なる対象だけ外して進め、外したものと理由を報告に書く。全部が重なるときだけ止まる
- origin/cloudflare の取り込みで衝突した: `docs/decisions/*.md`・`docs/logs/` の末尾の追記どうしと生成物は docs/notes/branch-operations.md のとおり解く。両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1205-PRP-87.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 同じ Chat-Ref のコミット・ログは無し。`PRP` は同じセッションの続き。指示欄の末尾は指示文の最後の行と一致。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）はそろっている。origin/work/1205-prp-clean は無い → `git checkout -b work/1205-prp-clean origin/cloudflare`（6e8a876b4）
- #530 の確かめ: 本文の「決めること」は3つ（ページ全体の共有ボタンを外す・残すページ／共通部品の扱い／#526 の G3-07・G4-09）。2026-10-24 の決定（最後のコメント）で、1は各ページで外し終え（title/ #277・帰り道・saikyo/ #549・live/ の作り直し）、2は「#362 のマージの後に消す」（#362 は closed）、3は「共通部品を消すので直さない」。books/ は凍結のまま対象外。決定のコメントにある「`assets/league.js` の2行目のコメントの share.js の名残（消す指示の中で直す）」もこの指示で直した。残りは無い
- 参照の確かめ直し（origin/cloudflare 6e8a876b4。31aad4178 からの差は docs/logs・docs/decisions だけ）: 表 #1〜#27 のすべてで `git grep -nwF <名前>`（docs を除く、テストを含む）の結果は PRP-86 の表と同じ。増えたものは無い:
  - #1 `final_counts`: 定義と `check_unused_names.py:69` だけ／#2 share.py の3つ: 定義だけ／#3 `share.js`: `league.js:2`・`pro.js:423` のコメント、share.py、テストの「無いこと」の検査だけ／#5 `x.png`: `test_safe_url.py` の引数の文字列だけ／#6・#7: `sns_icons.py:7` のコメントだけ／#8・#9・#19〜#23: 定義だけ／#10・#11: 0件／#12〜#18: style.css の中だけ／#24 `_sheet_gids`: 定義・`check_sheets_reader.py:120` のコメント・テスト1件／#25 `video_urls`: 定義・テスト4件／#26: import の行だけ／#27 `edges`: 定義・テスト1件
- 未マージのブランチとの重なり: work/1115-rsc-autowrite（`check_unused_names.py`〈決定どおり進める〉・`sheets_write.py` の 167〜173行〈`add_sheet` の180行とは別〉）、work/1204-prp-nenpyo（style.css 5506行・pro.js 893行。こちらの変更と離れている）、work/1205-top（img/hero-bg.webp。対象外）。`git merge-tree` で、各ブランチとの衝突のファイルは origin/cloudflare との衝突と同じで、この変更で増えたものは無い（1205-top は衝突なし）
- 消したもの（コミット「chore: remove unused functions, CSS, images and share parts」）:
  - Python: #1 `final_counts()` と `check_unused_names.py` の名指しの行、#9 `pro_sheet.UPDATED`、#19 `WARNING_TARGETS`（上のコメントごと）、#20 `ROLE_*` 3つ、#21 `TARGET_WARS`、#22 `check_text()`、#23 `add_sheet()`、#24 `_sheet_gids()` とテスト `test_sheet_gids`、#25 `video_urls()`、#26 `check_wayhome.py` の `live` の import、#27 `edges()` とテスト `test_edges`
  - #25 の検査4件（`test_override`・`test_key_is_same_as_generator`・`test_year_read_as_date_is_skipped`・`test_missing_header_stops`）は `table_cells()` の上書き・鍵・年度の飛ばし・見出しの欠けを試すものなので消さず、テストの中の関数 `table_urls()`（`table_cells()` の URL だけ）を呼ぶ形に替えた
  - ファイル: #2 `scripts/lib/share.py`、#3 `assets/share.js`、#5〜#7 `img/x.png`・`img/note.svg`・`img/youtube.svg`、#10 `img/box-arrow-up-right.svg`、#11 `img/download.svg`
  - CSS: #4 共有ボタンの節、#8 `.mj-blank-line`、#12 `#titles_table`・`#test_table`・`#live_table`・`#wayhome_table`・`#en_table` の規則、#13 `.mj-table-3col`・`#mtsuku_table`、#14 `#logs_table`、#15 `.google-visualization-table-table`（とその説明のコメント）・`.googlechart`、#16 `img.rectangle`、#17 `.mj-saikyo-n-hit-head`・`.mj-saikyo-n-menu`・`-menu-title`、#18 `.mj-houou-lg`（並びの2か所。2か所目〈`.is-ouka .mj-houou-lg`〉は自己レビューの指摘で別のコミット）
  - 付随のコメント: #6 `sns_icons.py:7`、#9 `pro_sheet.py:28`、#12 style.css の例を `#mens_table` に（216・263行）・`#mens_table` の説明から「#titles_tableと同じ値」を外した・`.mj-table-auto` の説明の「/ 3col」、#24 `check_sheets_reader.py:120`、#530 の決定どおり `league.js:2`、ほかに `pro.js:423` の share.js の言及、style.css の saikyo の節の見出しの「トップの入口の行」、凍結の books/ の CSS のコメント2か所（「共通部品の…と同じ」→「旧共通部品の…〈#530 で消した〉と同じ」。規則は変えていない）
  - `.github/workflows/`・Worker は変えていない。#28 `STATUS_RE` は残した
- 文書（コミット「docs: update references to removed code」）: handover.md（共有ボタンの行「#530 で消す」→「2026-12-05 に消した」）・new-site-design.md（§12 の #409 の行に消したことを注記）・abema-book.md・saikyo-page-design.md:285（`video_urls()` → `table_cells()`）・design.md（共有ボタンの行）・static-generation.md「style.css の共通クラス」（`.mj-table-3col`）・title-pages.md（関数も消した）。経緯の節（static-generation.md の #7 の記録、saikyo-page-design.md の SK-19 の旧年度ページの仕様、video-wayhome.md、new-site-design.md:767）はそのまま
- 確かめ: `python3 -m unittest discover -s scripts/tests` 2654 件 OK（前は 2656。消した `test_sheet_gids`・`test_edges` の2件）。node: pros-redirect 7・scripts/tests/js 29 pass。消した後に AST で、新しく使われなくなった名前・import が無いことを確かめた
- 全ページの dry run（run 47522001747、作業ブランチ・all・dry run・compare_ref=origin/cloudflare）: success、注釈「compare: 差分なし」。警告はタマシュ・エルドス（帰り道の既存のデータ、PRP-84 と同じ）だけ
- 自己レビュー（新しい文脈のサブエージェント、1回）: 指摘3件。
  - (1) style.css 4565行の `.is-ouka .mj-houou-lg,` も #18 と同じ使われないセレクタ → 消した（別のコミット。CSS だけで生成物は変わらない）
  - (2) docs/notes/design.md の表の `style.css:NNN` の行番号が、先頭側の削除でさらにずれた → 前から古かった行番号で、この指示では直さない（判断へ）
  - (3) 消した部品を説明する経緯の記述（saikyo-page-design.md 382〜385行・static-generation.md の #7 の記録・new-site-design.md:767）→ 経緯として残す
  - 問題なしと確かめた点: 消したものへの参照は0（組み立ての参照を含む）、style.css の括弧の数がそろう、`--lg-*` の継承は変わらない、テストはすべて pass
- マージ: 再 fetch して祖先を確かめ、`git push origin work/1205-prp-clean:cloudflare`（6e8a876b4..a85fe38fc、12:59 UTC ごろ）。直前に動いていたのは作業ブランチの「公開対象の検査」（シートを読まない）だけで、後に success
  - push 検知: 「ページの再生成」（run 47522704728）success、コミットを足していない（`git log a85fe38fc..origin/cloudflare` は空）＝配信するページの差なし。HTML が変わらないので sitemap の同期は動かない
  - check-runs（a85fe38fc）: Workers Builds: mj success（13:02:09Z）
  - 本番（UA mj-internal、13:04 UTC）: `/assets/share.js`・`/img/x.png`・`/img/note.svg`・`/img/youtube.svg`・`/img/box-arrow-up-right.svg`・`/img/download.svg` はすべて 404（比べに残した `/img/avatar.svg` は 200）。`/style.css` に `.mj-share-btn-round {`・`googlechart` は0件。ブラウザでの見え方は確かめていない（使われていない規則だけを消したので見た目は変わらない見込み）
- #530: 消したもの・マージの SHA・決定の3項目の結末を書いたコメントを付けて閉じた（`gh api -X PATCH`。「状況:」ラベルは無かった）

### 報告から移した項目（CHAT-1221-ACF-61）

- 判断が必要なこと:
  1. 次の指示（CHAT-1205-PRP-88）の対象は PRP-86 の表 #29〜#32（pro_stats.fetch_sources の要らない読み込み・ワークフローのコメント・check-assets の許可の一覧・promo_video/houou_race）。この指示では触っていない
  2. docs/notes/design.md の表の `style.css:NNN` の行番号は前から古く、この削除でさらにずれた（自己レビューの指摘2）。直すか、行番号の参照をやめるか
  3. #28 `fetch_x_posts.STATUS_RE` は決定どおり残した（work/1103-ryo5 の扱い待ち）

## 報告
- 状態: 完了
- ブランチ: work/1205-prp-clean
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1205-PRP-87.md
- 比較URL: https://github.com/retroeater/mj/compare/6e8a876b4...a85fe38fc
- 確認用URL: なし
- マージ: 済（cloudflare a85fe38fc。承認済み〈チャットで、21:47〉。止まる条件には当たらなかった）
- issue: #530 を閉じた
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
