# CHAT-1209-BKS-08

- 着手日時: 2026-12-09
- 対象issue: #692, #429
- ブランチ: work/1209-bks
- 着手時HEAD: 9133c11b64（origin/cloudflare。work/1209-bks を fast-forward）

## 指示

【Claude作成】Claude Code 向け指示：（CHAT-1209-BKS-07 の続き）work/1208-prp-note のマージを受けて、books/ の廃止をやり直す Chat-Ref: CHAT-1209-BKS-08 マージ: 承認済み（チャットで）。ただし下の「止まる条件」を1つでも満たさなければマージせず止まる 貼る時機: CHAT-1209-PRP-133 のマージ（work/1208-prp-note が origin/cloudflare に入っていること）の後。BKS-07 と同じセッションでよい 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1209-bks の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。未マージの work/1209-bks を続けて使う（BKS-07 のログと洗い出しの表が載っているため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」） 取り込みの衝突: 両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1209-BKS-07（books/ の廃止）は、未マージの work/1208-prp-note と同じ行に当たって判断待ちで止まった。その work/1208-prp-note が cloudflare に入ったので、BKS-07 の決定・前提・手順・止まる条件のまま、取り込み後の実物で廃止をやり直す。
決定（2026-12-09、平野さん）

* BKS-07 の判断が必要なこと1つめは (a): work/1208-prp-note のマージを待ってからやり直す（PRP のチャットから、CHAT-1209-PRP-133 でマージ済みと知らせがあった）
* 順番: BKS の廃止を先にする。PRP は、楽天の照会に品切れ・販売終了も含める直し（CHAT-1209-PRP-135）を、この廃止のマージの後に始める
* 廃止しても、楽天の取り直し（書籍と CD）と pro/ の個別ページの書籍・CD・記事の面は今のまま動くこと
* BKS-07 の「決定」（books/ は廃止、消して 404、条件を満たせばプレビューなしでマージ、mj_書籍の同期は残す）は変えない

前提（チャット側。平野さんの決定ではない）

* PRP の知らせ（要確認）: work/1208-prp-note で `scripts/generate_pro_pages.py` の `load_covers()` が `data/rakuten_cds.json` も読み、`generate_books_pages` の `COVERS_PATH`・`RAKUTEN_CREDIT_HTML` を使う。`scripts/fetch_rakuten_books.py` は「CD」シートを読み、楽天の CD 検索で `data/rakuten_cds.json` を書く（`fetch_book()`・`fetch_all()`・`write_json()`）。`.github/workflows/regenerate-page.yml` は `data/rakuten_cds.json` があるときだけコミットに足す
* BKS-07 の手順1の表（消す・移す・残す）を、取り込み後の実物で作り直す。`COVERS_PATH`・`RAKUTEN_CREDIT_HTML` など `generate_books_pages` から読まれている定数・関数は、`scripts/lib/` など残る場所へ移し、呼ぶ側（`generate_pro_pages.py`・`fetch_rakuten_books.py`・`sync_books_calendar.py`・top/ の生成）の import を付け替える。別名で逃がさない（技術的負債を残さない）
* BKS-07 の判断が必要なこと2つめ（`/resource_books.html` → booklog）は、Code の分け方のとおり残す（2026-11-27 の決定で棚卸しの対象、#568）。3つめ（古い黒いナビ）は SRV のチャットへ伝えた。どちらもこの指示では扱わない
* 12/9 の run-daily（run 48136908545）のジョブ books（mj_書籍の初回の書き込み）の件数は、チャット側から読めていない。ついでに run のログのサマリから読んでログに書く（見込み: 追加 108・更新 0・削除 0・警告 0）

手順

1. CHAT-1209-BKS-07 のログの `## 報告` の状態の末尾に `/ 続き: CHAT-1209-BKS-08` を足す。origin/cloudflare に work/1208-prp-note が入っていることを確かめ（入っていなければ止まる）、取り込む。BKS-07 の手順1の洗い出しを取り込み後の実物でやり直し、表（消す・移す・残す、ファイル・行・理由）をログに書く。run 48136908545 のジョブ books のサマリの件数をログに書く。
2. BKS-07 の手順2のとおり、表のとおりに消す・移す・直し、残すものが壊れていないことを確かめる。pro/（書籍・CD・記事の面を含む）と top/ を作り直して差分が0、楽天の取得（書籍と CD）を書き込まずに動かして `data/rakuten_books.json`・`data/rakuten_cds.json` の読み書きの経路が通ること、mj_書籍の同期の dry-run（追加 0・更新 0・削除 0・警告 0 の見込み）、`scripts/tests/` の全件。スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる。
3. BKS-07 の手順3のとおり、マージして本番で `/books/` と個別ページ1枚が 404、pro/ の個別ページ1枚（書籍・CD の面のあるもの）と top/ の書籍の面が今までどおりであることを確かめ、#429 を閉じ、#692 に結果（消したもの・移したもの・マージの SHA・12/9 の books の件数）をコメントする。

止まる条件

* CHAT-1209-BKS-07 の「止まる条件」のどれか（未マージの work/ ブランチとの重なりは、取り込み後の実物で見る）
* 楽天の取得（書籍と CD）、pro/ の書籍・CD・記事の面、top/ の書籍の面のどれかの振る舞いが、移す前後で変わる
* 別名の import でしか付け替えられない箇所がある（箇所と理由を書いて止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1209-BKS-08.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 対応中
- ブランチ: work/1209-bks
- ログ: https://github.com/retroeater/mj/blob/work/1209-bks/docs/logs/CHAT-1209-BKS-08.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1209-bks
- 確認用URL: なし
- マージ: 未
- issue: #692, #429
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 72e0ac08）: https://github.com/retroeater/mj-logs/tree/main/guide/72e0ac08

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/72e0ac08/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/72e0ac08/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/72e0ac08/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/72e0ac08/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/72e0ac08/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/72e0ac08/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/9133c11b.md
