# CHAT-1204-PRP-56

- 着手日時: 2026-12-04
- 対象issue: #641
- ブランチ: work/1204-prp
- 着手時HEAD: fcf4bcb4c（origin/cloudflare）

## 指示

【Claude作成】Claude Code 向け指示：pro/ の書籍の面を「書籍」シートの「登録名」の列で読む形に直し、隠れた行で止める・ISBN の13桁の検査を入れる
Chat-Ref: CHAT-1204-PRP-56
マージ: 承認済み（条件: 手順1 のシートの読み取りで止まる条件に当たらず、テスト〈CLAUDE.md の Python・Node すべて〉が通り、pro/ と `data/` 以外の公開中のページの生成物が変わらないこと）
貼る時機: いつでも（CHAT-1204-PRP-55 は完了・マージ済み）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1204-prp の作成と push、cloudflare へのマージを許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1204-prp を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1204-prp origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる。
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
pro/ の個別ページの書籍の面を、平野さんが直した「書籍」シートの形で出し直す。あわせて、シートの隠れた行で面が黙って消えないようにし、楽天の週次の取り直し（12/7 から本番で動く）が ISBN の打ち間違いで止まらないようにする。pro/ は未公開のまま。

### 決定（2026-12-03〜04、平野さん）
- 「書籍」シート（R_その他）の列「著者等」を「登録名」に変えた（2026-12-03、平野さんが直した）。その登録名の選手の個別ページにだけ本を出す（同日の「著者の列は『著者等』のまま」を置き換え）
- 「役職」「書籍」シートにフィルタ・非表示の行があるときは、生成を止める（#432 と同じ形。CHAT-1203-PRP-53 の F-5、CHAT-1203-PRP-54 で記録済み）
- 楽天の取り直しの前に ISBN が13桁かを検査し、13桁の数字でない行は飛ばして警告する（CHAT-1203-PRP-49 への回答。PRP-53 の F-11）
- このマージは承認済み（上の条件つき）

### 前提（チャット側。平野さんの決定ではない）
- 1つの「登録名」のセルには1人の名前、と読んでいる（共著は行を分ける想定）。セルに「・」「、」「/」などで2人以上がある行があれば、その一覧を出して止まる（平野さんに扱いを聞く）
- 当て方: 「登録名」の値を、在籍者の現在の登録名と完全一致で当てる（今の「・」で分ける・「別名」で今の名前に直す処理は外す）。当たらない値（旧名・連盟プロ以外・表記の違い）があれば、値と冊数の一覧を出して止まる（平野さんに扱いを聞く。旧名を「別名」で直すかもそこで決める）
- 今のコード: `scripts/generate_pro_pages.py` の `BOOK_AUTHOR = "著者等"`・`load_books()`・`book_table()`（CHAT-1203-PRP-53 の F-5・F-9・F-10 の行番号は公開のブランチの時点。今の cloudflare で探し直す）。`scripts/fetch_rakuten_books.py` の `FETCH_HEADERS = ("ISBN13", "タイトル")`・`check_isbns()`。books/（凍結中）の `BOOK_HEADERS` は読まないので触らない
- 同じ面の小さな直しも一緒に入れてよい: 表紙は https のときだけ使う（F-9）、同じ人の本の重複を ISBN で除く（F-10）
- 生成で止まるかを先に見るときは、`regenerate-page.yml` を作業ブランチの ref・入力 `check` で手動実行する（docs/notes/static-generation.md「平野さんがシートを用意した・直した…」。Code の環境には鍵が無い）

## 手順
1. シートの読み取りと報告: `regenerate-page.yml` を作業ブランチの ref・`check` で手動実行するなど、生成と同じ経路で「書籍」シートを読み、見出し・行数・空の行・1つのセルに2人以上がある行・在籍者の現在の登録名に当たらない値（値と冊数）をログに書く。選手の名前と書名を結び付けた一覧はログに書かず、件数と、当たらない値（名前だけ）にとどめる。上の前提の止まる条件に当たれば、ここで止まる
2. 実装: `load_books()` を「登録名」の列の完全一致に直す（前提のとおり）。`load_posts()`・`load_books()` で `sheets.FilteredSheetError` を先に通して止める形にする（F-5）。`fetch_rakuten_books.py` に13桁の数字でない ISBN の行を飛ばして警告する検査を足す（F-11）。F-9・F-10 を直す。それぞれテストを足し、`docs/notes/pro-pages.md` の書籍の面の説明と `docs/decisions/pros.md`（2026-12-04、CHAT-1204-PRP-56 の節。上の「決定」の1つ目と置き換えの印）を直す
3. 確かめとマージ: テストを全部回す。作業ブランチの ref で `regenerate-page.yml` を `target_page` に pro/ の生成を指定して手動実行し、書籍の面の出る選手の数（数だけ）と、pro/ と `data/` のほかに生成物が変わらないことを確かめる。条件を満たせば cloudflare へマージし、マージの push で動く作り直しが success かを見る

スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる。

## 止まる条件
- 手順1 で前提の止まる条件（2人以上のセル・当たらない値）に当たった
- 「書籍」シートに見出し「登録名」が無い、または ISBN13 の列が無い
- テストが落ちる（自分の変更で落ちると分かっているテストは直してよい）
- pro/ と `data/` のほかの公開中のページの生成物に差が出た
- 外のサイト・API に触れるワークフローの一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない
- 待機は、同じセッションで合計45分まで延長してよい

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1204-PRP-56.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 0章: ログの「指示」欄の末尾は指示文の最後の行と一致。冒頭の雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は欠けなし。同じ Chat-Ref のコミットなし。#641 は open。未マージの work/ ブランチで `generate_pro_pages.py`・`fetch_rakuten_books.py`・関係するテスト・`docs/notes/pro-pages.md` を変えているものはなし。work/1204-prp はリモートに無かったので origin/cloudflare（fcf4bcb4c）から作った
- 進め方: シートの読み取り（手順1）は生成と同じ経路で行うため、先に `load_books()` を「登録名」で読む形に直してから（986a68e22）、作業ブランチの ref・`target_page: pro_pages`・`check: true` で `regenerate-page.yml` を手動実行した（run 47162041669、success。起動前に in_progress・queued の実行が無いことを確かめた。check はシートを読むだけで書かない）
- 手順1 の結果（「書籍」シート）:
  - 見出し: 「ISBN13」「タイトル」「登録名」「発売日」はある（読み取りで欠けの警告なし。PRP-55 の実行のログの見出しは ISBN13・原題・タイトル・登録名・出版社・発売日・紙ASIN・Kindle ASIN・校正・表示・備考）
  - 行数 110、登録名の空の行 0
  - 1つのセルに2人以上がある行: 6行（どれも「、」で2人。値は「二階堂亜樹、二階堂瑠美」「佐々木寿人、高宮まり」「勝又健志、越野智紀」「勝又健志、高橋慧」「石田亜沙己、猿川真寿」「魚谷侑未、白鳥翔」、各1冊）
  - 在籍者の今の登録名に当たらない値（2人のセルを除く）: 「木村由佳」1冊
  - 当たった分で書籍の面の出る選手: 32名（最大13冊）
  - → 前提の止まる条件（2人以上のセル・当たらない値）に当たったので、ここで止まった。マージしていない
- 実装（作業ブランチにあり、未マージ）: 986a68e22 で `BOOK_AUTHOR = "著者等"` を `BOOK_NAME = "登録名"` にし、`book_table()` を完全一致に（「・」で分ける・「別名」で直す・`ORGANIZATION_AUTHORS` を外した）。当たらない値は値と冊数を警告し、区切りの文字（「・」「、」「,」「，」「/」「／」）があれば「1つのセルに2人以上?」と添える。同じ人の同じ ISBN13 は1冊（F-10）、表紙は画像が https のときだけ（F-9）。`load_posts()`・`load_books()` は `sheets.FilteredSheetError` を先に捕まえて `check.fail` で止める（生成は GenerationError、--check は止まる理由）（F-5）。`fetch_rakuten_books.py` の `check_isbns()` は空・重複で止めるのはそのままで、13桁の数字でない行を照会せずに警告して返す（F-11）。空の ISBN13 を止めるのは前からの規則なので変えていない。書籍の行の読み取りの件数（行数・登録名の空の行）を1行出すようにした
- テスト: test_pro_books（完全一致・当たらない値と2人のセルの警告・同じ ISBN・https）、test_pro_pages の `test_hidden_rows_stop`、test_fetch_rakuten_books の `test_not_13_digits_is_skipped_with_warning` を足した。修正前のコードでは新しいテストが落ちることを確かめた
- レビュー（新しい文脈のサブエージェント）: `scripts/check_unused_names.py` の `NAME_RESOLVERS` に `generate_pro_pages.book_table` が残り `test_name_resolvers` の2件が落ちる、との指摘 → 行を消した（6664af360）。`docs/notes/pro-pages.md`「7. 書籍」と `docs/notes/books-freeze.md` の見出しの記述が古い、との指摘 → 直した（974d458d8）。ほかは問題なし
- テスト（直した後）: Python すべて OK、Node は ask 243・pros-redirect 8・scheduler 47 がすべて pass
- 手順3（pro/ の生成を作業ブランチで手動実行・公開中のページの生成物の比べ・マージ）は、止まったので行っていない
- 範囲の外で見えたもの: check の実行で「役職」シートの役職のうち「理事」「副会長」「相談役」「〇〇副本部長」などが「支部長・本部長・副部長・役員で終わる値だけ」の警告で出ていない（前からの規則のまま。今回は触っていない）
- docs/decisions/pros.md に「2026-12-04（CHAT-1204-PRP-56）」の節を足した

## 報告

- 状態: 判断待ち / 続き: CHAT-1204-PRP-58
- ブランチ: work/1204-prp
- ログ: https://github.com/retroeater/mj/blob/work/1204-prp/docs/logs/CHAT-1204-PRP-56.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1204-prp
- 確認用URL: なし（手順1 で止まり、生成物を作っていない）
- マージ: 未（手順1 の止まる条件に当たった）
- issue: #641
- 判断が必要なこと:
  - 「書籍」シートの「登録名」に「、」で2人を書いた行が6行ある（「二階堂亜樹、二階堂瑠美」「佐々木寿人、高宮まり」「勝又健志、越野智紀」「勝又健志、高橋慧」「石田亜沙己、猿川真寿」「魚谷侑未、白鳥翔」、各1冊）。案: (1) シートで行を分ける（前提のとおり。コードは今のまま） (2) コードで「、」で分けて、それぞれを完全一致で当てる
  - 「木村由佳」（1冊）が在籍者の今の登録名に当たらない（旧名・連盟プロ以外・表記の違いのどれか）。出さないままにするか、「別名」で今の名前に直すか、シートの値を直すか
  - 上のどちらでもない今の扱いは、当たらない値を警告して面に出さない（当たった分の32名は出る）。この形でマージしてよいかも合わせて
- 未確認の項目:
  - 手順3（作業ブランチでの pro/ の生成、公開中のページの生成物が変わらないことの比べ、マージとその後の作り直し）は未実施
  - 楽天の取り直しの ISBN の検査は、12/7 の週次の all が cloudflare で動くまでは本番で動かない（マージ前のため）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 844ef82f）: https://github.com/retroeater/mj-logs/tree/main/guide/844ef82f

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/844ef82f/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/844ef82f/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/844ef82f/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/844ef82f/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/844ef82f/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/844ef82f/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/26f41230.md
