# CHAT-1209-BKS-07

- 着手日時: 2026-12-09
- 対象issue: #692, #429
- ブランチ: work/1209-bks
- 着手時HEAD: 3f2e202fa6（origin/cloudflare）

## 指示

【Claude作成】Claude Code 向け指示：books/（書籍の一覧と個別ページ）を廃止する（消して 404。pro/・top/ の書籍の面と mj_書籍の同期は残す） Chat-Ref: CHAT-1209-BKS-07 マージ: 承認済み（チャットで）。ただし下の「止まる条件」を1つでも満たさなければマージせず止まる 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1209-bks の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1209-bks を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」） 取り込みの衝突: 両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
2026-09-22 から凍結していた books/（書籍の一覧と個別ページ、noindex）を廃止する。書籍は pro/ の個別ページと top/ に出ているので十分なため。books/ だけが使う生成・部品・文書の記述を外し、技術的負債を残さない。
決定（2026-12-09、平野さん）

* books/ は廃止する。書籍は連盟プロのページ（pro/ の個別ページ）とサイトのトップ（top/）に表示されれば十分なため（包括レビューのチャット〈系列 SRV〉での決定。平野さんの言葉「books/ は廃止します、書籍は連盟プロのページ（と top/ ）に表示されれば十分なので」）。対応は BKS の系列に任された
* 廃止の形: books/ のページは消して 404 にする（/pro/ などへの転送は足さない）
* 下の「止まる条件」に当たらなければ、プレビューの確認なしでマージしてよい
* （2026-12-08 の決定は変えない）mj_書籍のカレンダーの同期は残す（run-daily のジョブ books、リンク先は楽天ブックス）

前提（チャット側。平野さんの決定ではない）

* SRV のチャットが cloudflare cdf4ecd で確かめたこと（要確認）: books/ の下に 191 ファイル（全ページ noindex）。`navbar.js`・`llms.txt`・`sitemap.xml` に books の行は無い。`_redirects` に books を含む行が3行。`sitemap-books.xml` がある（`sitemap.xml` からは参照されていない）。books/ は今も古い黒いナビ（Bootstrap の navbar）を使う唯一の系統
* 消す範囲は「books/ だけが使うもの」すべて: books/ の HTML、`sitemap-books.xml`、`_redirects` の books の行（`/books` の末尾スラッシュ付けを含む）、`assets/books.js`、`style.css` の books/ 専用の節、`scripts/generate_books_pages.py`（と `scripts/regenerate.py` の `books_pages`・`FROZEN_FROM_ALL`）、books/ のための書き出し・テスト、`check-assets.yml` などの books/ の参照。範囲はファイル名で決めず「books/ を参照する箇所すべて（ワークフロー・部品・スクリプト・テスト・文書）」を `git grep` で洗い出して決める
* 残すもの: pro/・top/ の書籍の面と、mj_書籍の同期（`scripts/sync_books_calendar.py`、2026-12-08 に戻した）が使うもの。`data/rakuten_books.json`・`scripts/fetch_rakuten_books.py`・週次の楽天の取得・「書籍」シートの読み取り。今これらが `generate_books_pages.py` の定数・関数（`SHEET_NAME`・`isbn_digits()` など）を読んでいれば、`scripts/lib/` など残る場所へ移してから消す（振る舞いは変えない）
* 転送の一覧（docs/notes/redirects.md、常設 #568）に books の行があれば消す（末尾スラッシュ付けの「常設」の表の `/books` を含む）。`test_redirects_inventory.py` などのテストと一致させる
* 文書: docs/notes/books-freeze.md・books-covers.md は、books/ の廃止で役目を終える記述を消すか「廃止の記録」に縮める（楽天の規約・保存期限など pro/・top/ に効く記述は、pro/ か楽天の取得の文書へ移す）。docs/notes/books-calendar.md は同期の文書として残し、リンク先や books/ の記述を今に合わせる。ガイド文書（CLAUDE.md・docs/handover.md・docs/notes/ の各文書・docs/new-page-checklist.md の実例の表を除く）に残る books/ の記述も洗い出して直す。決定は docs/decisions/README.md に従って分野のファイルへ（BKS の系列は docs/decisions/cloudflare.md に書いてきた）
* issue: #429（書籍ページの公開）は廃止の理由と SHA を書いて not planned で閉じる。#692（書籍のリニューアル）はコメントだけで開けたまま（mj_書籍の同期の確認が 2026-12-10 まで残る。閉じるのはチャット側の次の指示）。#646（PRP の系列）・#97（閉じている）は変えない

手順

1. #692・#429 に他セッションの着手中コメントが無いことを確かめ、#692 に着手中のコメントを書く。`git grep` で books/・`books_pages`・`generate_books_pages`・`books.js`・`sitemap-books` を参照する箇所をすべて洗い出し、「消す」「移す」「残す」に分けた表（ファイル・行・理由）をログに書く。`git branch -r --no-merged origin/cloudflare` の各ブランチがその範囲を変えているかを確かめてログに書く。
2. 表のとおりに消す・移す・直す。pro/・top/ を作り直して差分が0であること、mj_書籍の同期を手動実行の dry-run（書き込まない）で動かして追加・更新・削除・警告の件数をログに書くこと、`scripts/tests/` を全部実行することで、残すものが壊れていないことを確かめる（スプレッドシートを読み書きする実行〈ほかのセッションの分を含む〉が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる）。
3. 「止まる条件」に当たらなければ cloudflare へマージし、本番の `https://ryoei.pro/books/` と個別ページ1枚（`?v=<未使用の値>` 付き）が 404、pro/ の個別ページ1枚と top/ の書籍の面が今までどおりであることを確かめる。#429 を閉じ、#692 に結果（消したもの・移したもの・マージの SHA）をコメントする。

止まる条件

* 残すもの（pro/・top/ の書籍の面、mj_書籍の同期、楽天の取得）を作り直した差分が0にならない、または移す前後で振る舞いが変わる
* mj_書籍の同期の dry-run が失敗する、または更新・削除・警告が1件でもある（追加は、2026-12-09 の初回の書き込みの後なので0の見込み。0でなければ件数と中身を書いて止まる）
* `scripts/tests/` のテストが1件でも失敗する
* 作業ブランチの差分に、手順1の表に無いファイルの変更が入る（取り込みで入るものを除く）
* 本番で `/books/` か個別ページが 404 にならない（キャッシュを外して3回まで確かめ直し、それでも 404 でなければ書いて止まる）
* 未マージの work/ ブランチが手順1の表の同じ箇所を変えている、または取り込みで両立しない衝突になる（同じファイルの別の箇所の変更では止まらず、ログに書く）
* 前提が実物と食い違い、消すか残すかの判断がつかない
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1209-BKS-07.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 対応中
- ブランチ: work/1209-bks
- ログ: https://github.com/retroeater/mj/blob/work/1209-bks/docs/logs/CHAT-1209-BKS-07.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1209-bks
- 確認用URL: なし
- マージ: 未
- issue: #692, #429
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 2eadc0aa）: https://github.com/retroeater/mj-logs/tree/main/guide/2eadc0aa

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/2eadc0aa/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/2eadc0aa/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/2eadc0aa/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/2eadc0aa/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/2eadc0aa/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/2eadc0aa/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/2eadc0aa.md
