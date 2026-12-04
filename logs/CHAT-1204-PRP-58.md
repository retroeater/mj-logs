# CHAT-1204-PRP-58

- 着手日時: 2026-12-04
- 対象issue: #641
- ブランチ: work/1204-prp
- 着手時HEAD: 38fcc8080（origin/cloudflare 844ef82fd）

## 指示

【Claude作成】Claude Code 向け指示：pro/ の書籍の面の続き（「登録名」を「、」で分ける・「別名」で今の名前に直す）と、隠れた行で止める・ISBN の13桁の検査を入れてマージする Chat-Ref: CHAT-1204-PRP-58 マージ: 承認済み（条件: CHAT-1204-PRP-56 と同じ。手順1 で当たらない値が残らず、テスト〈CLAUDE.md の Python・Node すべて〉が通り、pro/ と `data/` 以外の公開中のページの生成物が変わらないこと） 貼る時機: いつでも（CHAT-1204-PRP-57 は欠番。渡したが貼られていない。この指示が置き換える） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → 下の「作業ブランチ」の行 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、作業ブランチ work/1204-prp への push と cloudflare へのマージを許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1204-prp を続けて使う（CHAT-1204-PRP-56 の続き。リモートにあり未マージのはず）。リモートに無い、またはマージ済み（`git merge-base --is-ancestor origin/work/1204-prp origin/cloudflare` が真）なら止まる。origin/cloudflare が先に進んでいれば取り込んでから始める。 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1204-PRP-56 が止まった2点に平野さんが答えたので、書籍の面を「書籍」シートの今の形で出す実装を仕上げてマージする（PRP-56 の手順2・3 の続き）。pro/ は未公開のまま。
決定（2026-12-04、平野さん）

* 「登録名」のセルに「、」で2人以上を書いた行（共著。6行）は、コードで「、」で分け、それぞれを当てる（両方の選手のページに出す。PRP-56 の前提「1つのセルに1人」を置き換え）
* 「登録名」の値が在籍者の今の登録名に当たらないときは、「別名」シートに旧名としてあれば今の登録名に直して当てる。無ければ出さずに警告する（改名に手作業なしで追いつくため。live/・AI 検索と同じ「別名」の元）
* 「書籍」シートの「表示」が N の行は、読み取りの検査の対象外にする（当たらない値・ISBN の誤りなどがあっても警告も止まりもしない）。書籍の面にも出さず、楽天の取り直しの対象にもしない。「掲載しない」と決めた履歴をシートに残すため（将来、判断を変えるかもしれない）。例: 「木村由佳」の行（連盟プロ以外の人が瀬戸熊直樹について書いた本）は、行を消さずに「表示」を N にする（同日の「平野さんが行を消す」を置き換え）
* 引き続き: 隠れた行で止める（F-5）、ISBN の13桁の検査（F-11）、F-9・F-10 は PRP-56 の指示のとおり
* マージは承認済み（上の条件つき）

前提（チャット側。平野さんの決定ではない）

* 区切りは「、」だけ。ほかの区切り（「・」「,」「/」など）や前後の空白は、分けずに1つの値として当て、当たらなければ警告に出る（空白は前後を取り除いてから当ててよい）
* 「別名」での直し方は、今の `generate_pro_pages.py` の `current_name()`（登録名・「別名」を現在名に直す）と同じものを使う
* 「表示」の値は N のときだけ外す（空・Y・ほかの値は今までどおり読む。前後の空白は取り除いて比べる）。「表示」が N の行の数は、ログに数だけ書く
* 「表示」が N の行を外した後は、当たらない値は0のはず（「木村由佳」の行は「表示」が N の見込み。そうなっていなければ、当たらない値として止まる）。1つでも残れば止まる（値と冊数だけを書く。選手の名前と書名を結び付けた一覧はログに書かない）
* PRP-56 の手順の注意（生成で止まるかを先に見るときは `regenerate-page.yml` の作業ブランチの ref・`check`、スプレッドシートを読み書きする実行が無いことを見てから起動）はそのまま

手順

1. 読み取りの確かめ: 作業ブランチの ref・`check` などで「書籍」シートを読み直し、行数・「表示」が N の行の数・「、」で分けた後の値の数・当たった選手の数・「別名」で直した値の数・当たらない値（0のはず）をログに書く
2. 実装: PRP-56 の手順2 を上の決定のとおりに仕上げる（「表示」が N の行を外す〈`generate_pro_pages.py` の読み取りと `fetch_rakuten_books.py` の取り直し・ISBN の検査の両方。`BOOK_COLUMNS`・`FETCH_HEADERS` に「表示」を足す〉、「、」で分ける、「別名」で直す、F-5・F-11・F-9・F-10、テスト、`docs/notes/pro-pages.md`・`docs/decisions/pros.md` に 2026-12-04〈CHAT-1204-PRP-56・58〉の節）。前のログ `docs/logs/CHAT-1204-PRP-56.md` の `## 報告` の状態の末尾に `/ 続き: CHAT-1204-PRP-58` を足す
3. 確かめとマージ: PRP-56 の手順3 のとおり（テスト、作業ブランチの ref で pro/ の生成、書籍の面の出る選手の数〈数だけ〉、pro/ と `data/` のほかに生成物が変わらないこと、cloudflare へマージ、マージの push で動く作り直しが success）

止まる条件

* 手順1 で当たらない値が1つでも残る
* 「書籍」シートに見出し「登録名」「ISBN13」「表示」のどれかが無い
* テストが落ちる（自分の変更で落ちると分かっているテストは直してよい）
* pro/ と `data/` のほかの公開中のページの生成物に差が出た
* 外のサイト・API に触れるワークフローの一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない
* 待機は、同じセッションで合計45分まで延長してよい

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1204-PRP-58.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 0章: ログの「指示」欄の末尾は指示文の最後の行と一致。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は欠けなし（指示文は改行が詰まった形で貼られたが、各行の中身はある）。同じ Chat-Ref（PRP-57・58）のコミットなし。origin/work/1204-prp は 38fcc8080 で未マージ。#641 は open
- 取り込み: origin/cloudflare（844ef82fd）が28件進んでいた（TRP のログ・毎日の生成など）。触るファイルとの重なりは無く、merge で衝突なし（808fdfd4e）
- 実装（9989cc5b6）: `lib/other_book.py` に「表示」の列名・N・`book_shown()` を置き、`generate_pro_pages.py` の `BOOK_COLUMNS` と `fetch_rakuten_books.py` の `FETCH_HEADERS` に「表示」を足した。`book_table()` は「表示」が N の行を検査の前に外し、「登録名」を「、」だけで分けて前後の空白を除き、在籍者の今の登録名に無い値は `current_name()`（「別名」）で直して当てる。当たらない値は値と冊数を警告。読み取りの件数を1行出す。楽天の取り直しは N の行を外してから `check_isbns()` に渡す。F-5・F-9・F-10・F-11 は PRP-56 の 986a68e22 のまま
- テスト: test_pro_books（「、」で分ける・「別名」・ほかの区切りは1つの値・「表示」が N の行は警告もしない）、test_other_book（`book_shown()`）、test_fetch_rakuten_books（FETCH_HEADERS）を直し・足した。修正前（38fcc8080）のコードでは test_pro_books の6件と test_other_book が落ちることを確かめた
- 手順1（run 47258467382、作業ブランチの ref・`target_page: pro_pages`・`check`、success。起動前に Sheets を読み書きする実行なし）: 「書籍」シート 110行、「表示」が N の行 2、「、」で分けた後の登録名の値 114、「別名」で直した値 0、当たらない値 0、当たった選手 35名（最大14冊）。止まる理由なし。見出し「登録名」「ISBN13」「表示」はある（欠けの警告なし）
- docs（bd90ca3b2）: `docs/notes/pro-pages.md`「7. 書籍」、`docs/decisions/pros.md` の節を「2026-12-04（CHAT-1204-PRP-56・58）」にして決定を足した、`docs/logs/CHAT-1204-PRP-56.md` の状態に「 / 続き: CHAT-1204-PRP-58」
- 手順3 の生成（run 47258722317、作業ブランチの ref・`target_page: pro_pages`、success）: 生成のコミット e628fbaa5 は35ファイル（すべて pro/ の個別ページ）。pro/ と `data/` のほかの生成物の差は0。書籍の面のある個別ページ 35
- レビュー（新しい文脈のサブエージェント、差分 38fcc8080..9989cc5b6 と docs）: 問題なし。任意の点として、`fetch_rakuten_books.main()` の N の行を外す1行を直接確かめるテストは無い（`book_shown()` と `FETCH_HEADERS` は確かめている）
- テスト（全部）: Python 2,605 件 OK。Node は pros-redirect 8・scheduler 47 が pass、**ask は 243 件中 1 件が fail**（`workers/ask/test/week3.test.mjs` の「データに無い期: 5大会とも最新の期はデータから取り…」。WRC-R の最新の期を 7 と固定で期待しているが、データから取ると 8）
- ask の失敗の切り分け: origin/cloudflare（844ef82fd）の作業ツリーでも同じテストが落ちる（今回の変更は workers/ask に触れていない）。`workers/ask/data-wrcr.json` は 12/3 の毎日の作り直し（e7410ae9d）で変わっている（`asof` は「第7期まで」「第7期終了時点」のまま）。指示の止まる条件「テストが落ちる」に当たり、自分の変更で落ちたテストではないので直さず、マージせずに止めた

## 報告

- 状態: 判断待ち / 続き: CHAT-1204-PRP-59
- ブランチ: work/1204-prp
- ログ: https://github.com/retroeater/mj/blob/work/1204-prp/docs/logs/CHAT-1204-PRP-58.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1204-prp
- 確認用URL: プレビューあり（URL は最終報告。作業ブランチの生成 e628fbaa5 の pro/ の個別ページ。書籍の面は「表示」が N でない共著の本が両方の選手に出る）
- マージ: 未（Node の ask のテスト1件が落ちる。cloudflare でも同じく落ちる既存の失敗）
- issue: #641
- 判断が必要なこと:
  - `workers/ask/test/week3.test.mjs:111` が cloudflare の現行でも落ちる（WRC-R の最新の期をテストは 7、データは 8。12/3 の作り直し e7410ae9d の後から）。今回の変更とは無関係。案: (1) このままマージしてよいことにする（マージで悪化しない） (2) 先に AI 検索の担当（AIC・TRP）がテストかデータを直してから、この指示のマージをする。どちらにするか
  - 書籍の面の実装自体は条件を満たしている（当たらない値 0、Python のテストは通る、pro/ 以外の生成物の差 0）
- 未確認の項目:
  - マージの後の作り直しの success（マージしていないため未実施）
  - 楽天の取り直しで「表示」の列を読む `fetch_rakuten_books.py` は、週次の all（12/7）でまだ動いていない（マージ前）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj fa2dd83e）: https://github.com/retroeater/mj-logs/tree/main/guide/fa2dd83e

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/fa2dd83e/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/fa2dd83e/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/fa2dd83e/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/fa2dd83e/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/fa2dd83e/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/fa2dd83e/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/26f41230.md
