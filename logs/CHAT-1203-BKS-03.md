# CHAT-1203-BKS-03

- 着手日時: 2026-12-03
- 対象issue: #692, #429
- ブランチ: work/1203-bks
- 着手時HEAD: 00c214b7e

## 指示

【Claude作成】Claude Code 向け指示：books/（凍結中）の HTML から楽天の書影と楽天へのリンクを外す（12-22 の保存期限の前に） Chat-Ref: CHAT-1203-BKS-03 マージ: 承認済み（チャットで）。ただし下の「止まる条件」を1つでも満たさなければマージせず止まる 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1203-bks の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1203-bks を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1203-bks origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」） 取り込みの衝突: 両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
books/（2026-09-22 から開発凍結、noindex）の HTML に焼き込まれた楽天の書影と楽天ブックスへのリンクは 2026-09-22 の取得のままで、楽天の規定の保存期間（3か月）が 2026-12-22 に切れる。books/ はリニューアル（#692）で作り直す予定なので生成は直さず、今の HTML から楽天のデータだけを外す。
決定（2026-12-03、平野さん）

* books/ の HTML に焼き込まれた楽天の書影と楽天へのリンクを、2026-12-22 までに外す。書名などの文字は残す
* 今の生成（`scripts/generate_books_pages.py`）を直して作り直すことはしない（リニューアルで作り直すため）
* `data/rakuten_books.json` は pro/ が使うので消さない・変えない。外すのは books/ の HTML の書影・リンクだけ
* 書籍のシートの著者の列の見出しは「著者等」のままにし、books/ は再開のときに「著者等」に合わせる
* 下の「止まる条件」に当たらなければ、プレビューの確認なしでマージしてよい

前提（チャット側。平野さんの決定ではない）

* 背景（PRP のチャットからの伝言、2026-12-03）: 楽天のデータは pro/ の公開のブランチ（work/1101-prp-pub、未マージ。CHAT-1203-PRP-49）で週次に取り直し、`fetched_on` を持たせる。今のシート（ISBN13 にハイフン、110行、見出し「著者等」）では books/ の生成と `scripts/sync_books_calendar.py` は動かない（要確認）。この指示は `data/rakuten_books.json`・`scripts/fetch_rakuten_books.py`・`.github/workflows/regenerate-page.yml`・`scripts/` を変えない
* 外し方の案: 生成を使わず、cloudflare 上の books/ の HTML を直接書き換える（使い捨ての書き換えはコミットしないか、するなら作業ログの経過に中身を引用するだけにして `scripts/` に残さない）。外すもの: 楽天の書影の `<img>`（`thumbnail.image.rakuten.co.jp` など楽天のホスト）、楽天ブックスへのリンク（`books.rakuten.co.jp` など）、`og:image`・JSON-LD など `<head>` の中の楽天の画像・URL、楽天のデータが無くなるページの「Supported by Rakuten Developers」の表記。書影が無い本と同じ見た目（books/ に書影の取れなかった本が既にある）に寄せる。Amazon のリンク・書名・著者などの文字は残す（要確認。実物に合わせてよい）
* books/ のために書き出したほかのファイル（`sitemap-books.xml` など、要確認）に楽天の URL があれば、同じく外す
* books_pages は `scripts/regenerate.py` の `FROZEN_FROM_ALL` で週次の `all` から外れているので、マージ後の自動再生成で books/ が作り直されて楽天のデータが戻ることは無い見込み（要確認。戻る経路があれば止まる）
* 文書: docs/notes/books-freeze.md「楽天の期限」と「本番・生成物」に、2026-12-03 の決定と外した日・外したもの（books/ の HTML から。`data/rakuten_books.json` は pro/ が使い続ける）を足し、「再開するときに戻す手順」の1に見出しを「著者等」に合わせる旨を足す。docs/notes/books-covers.md に books/ の書影の記述があれば、今は外してある旨を添える。決定は docs/decisions/README.md に従って分野のファイルへ

手順

1. #692・#429 に他セッションの着手中コメントが無いことを確かめ、#692 に着手中のコメントを書く。origin/cloudflare の books/ と books/ のために書き出したファイルを楽天のホスト名（`rakuten` を含む URL すべて）で検索し、ファイル別の件数の表（全件）と、外す前の「書影あり」「書影なし」のページ数をログに書く。`git branch -r --no-merged origin/cloudflare` の各ブランチが books/・docs/notes/books-freeze.md・books-covers.md を変えているかを確かめてログに書く。
2. 上の「前提」の案で books/ の HTML から楽天の書影・リンク・表記を外す。外した後、同じ検索で楽天の URL が0件であること、ページの本文の文字（楽天の部分と書影の要素を除く）が外す前と同じであること（書き換えたページすべてで機械的に比べる）、変わったファイルの数を、ログに表で書く。文書を「前提」のとおり直し、`scripts/tests/` のテストを全部実行して結果をログに書く。
3. 「止まる条件」に当たらなければ cloudflare へマージし、本番の books/ の一覧と、外す前に書影のあった個別ページ1枚（`?v=<未使用の値>` 付き）に楽天の URL が無いことを確かめる（URL はログに書いてよい。books/ は本番に置いてある既存のページ）。#692 と #429 に、この変更（外したもの・件数・マージの SHA・`data/rakuten_books.json` は pro/ のため残したこと）をコメントする。

止まる条件

* 外した後も books/ と books/ のために書き出したファイルに楽天の URL が1件でも残る
* 楽天の部分を除いたページの本文の文字が、外す前と1ページでも違う
* 作業ブランチの差分（origin/cloudflare との比較）のファイルが、books/ の HTML、books/ のために書き出したファイルのうち楽天の URL を持っていたもの、docs/notes/books-freeze.md・docs/notes/books-covers.md・docs/decisions/ の1ファイル・docs/logs/CHAT-1203-BKS-03.md と、origin/cloudflare の取り込みで入るものの範囲を超える（`data/rakuten_books.json`・`scripts/`・`.github/workflows/` が変わったら止まる）
* `scripts/tests/` のテストが1件でも失敗する（books/ の HTML と生成の一致を見るテストが落ちるときも、テストを直さずに止まる）
* マージ後の自動再生成など、books/ に楽天のデータが戻る経路が見つかった
* 未マージの work/ ブランチが books/ の HTML、または docs/notes/books-freeze.md・books-covers.md の同じ節を変えている、または取り込みで両立しない衝突になる（同じファイルの別の箇所の変更では止まらず、ログに書く）
* 前提が実物と食い違い、外すものの判断がつかない
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1203-BKS-03.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 同じ Chat-Ref のコミット: 無し。識別子 BKS は CHAT-1127-BKS-01・02 からの続きの系列
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 4行ともある。ただし貼られた指示文は冒頭の雛形の行から「取り込みの衝突」までが改行の無い1行にまとまっていた（中身は読める。指示欄にはそのまま写した）
- 0. 指示欄の末尾は指示文の最後の行と一致
- 作業ブランチ: work/1203-bks はローカル・リモートとも無かったため `git checkout -b work/1203-bks origin/cloudflare`（00c214b7e）
- issue: #692 open・#429 open（状況: 保留）。どちらにも他セッションの着手中コメントは無い。#692 に着手中コメントを書いた

### 手順1: 外す前

楽天の URL（`git grep -i -o 'https\?://[^" ]*rakuten'`、origin/cloudflare の books/）:

| ホスト | 件数 | 中身 |
|---|---|---|
| `thumbnail.image.rakuten.co.jp` | 644 | 書影の `<img>`（一覧 123・個別ページの本の書影 123・「他の書籍」の格子 398） |
| `books.rakuten.co.jp` | 123 | 個別ページの「Rakuten」のリンク |
| `developers.rakuten.com` | 191 | 「Supported by Rakuten Developers」（一覧と個別ページすべて） |

ファイル別（books/ の191ファイル、`git grep -c -i rakuten` の行数）: 4行 89ファイル・3行 34・2行 48・1行 20。全191ファイルに楽天が1件以上ある（`git grep -L` は0件）。行の位置は 37・38（一覧）、39（書影）、44（ストアのリンク）、47〜51（「他の書籍」とクレジット）。
`<head>`（og:image・JSON-LD）には楽天は無い（og:image はサイト共通の画像、JSON-LD は書誌だけ）。books/ のために書き出したほかのファイル `sitemap-books.xml` にも無い。books/ の外で楽天を含むのは `.github/workflows/regenerate-page.yml` と `data/rakuten_books.json` だけ（変えない対象）。

書影: 個別ページ190枚のうち、本の書影ありが123・なし（書名の枠）67。一覧は書影123・枠67。

未マージの work/ ブランチ（books/・books-freeze.md・books-covers.md と、戻る経路として regenerate.py・generate_books_pages.py・regenerate-page.yml）:

| ブランチ | 変更 |
|---|---|
| origin/work/1101-prp-pub | **docs/notes/books-freeze.md の「楽天の期限」節の末尾に2行**（data/rakuten_books.json を週次で取り直す・books/ の HTML は 2026-09-22 の取得のまま、作り直すか外すかは別に決める）。regenerate-page.yml で楽天の取得の `if: false` を外す、generate_books_pages.py に `isbn_digits()` を足す（books/ の生成では未使用）、regenerate.py は pro_pages の出力の行だけ。books/ の HTML・`FROZEN_FROM_ALL` は変えない |
| origin/work/1203-prp-yt | regenerate-page.yml・regenerate.py（pro_pages の出力の行）。books は無関係 |
| ほか（1009-swp-526・1011-swp-hnd・1011-swp-nav・1015-skd-notes・1103-ryo5・1115-rsc-autowrite・1130-prp-pre・1130-prp-wf・1201-prp-pg・1203-lvp・1203-trp） | 該当なし |

1101-prp-pub が books-freeze.md の同じ節（「楽天の期限」）を変えているので、止まる条件「未マージの work/ ブランチが … books-freeze.md・books-covers.md の同じ節を変えている」に当たる。期限（2026-12-22）が近いため、変更とレビューまで作業ブランチで済ませ、マージせずに止めた。

### 手順2: 外す

使い捨ての書き換え（コミットしない。scratchpad に置いた）:

```python
COVER = re.compile(r'<span class="mj-book-cover"><img class="mj-book-cover-image" src="https://thumbnail\.image\.rakuten\.co\.jp/[^"]*" alt="([^"]*)" loading="lazy"></span>')
STORE = re.compile(r'<a class="mj-book-store" href="https://books\.rakuten\.co\.jp/[^"]*" target="_blank" rel="noopener">Rakuten<span class="visually-hidden">（新しいタブで開く）</span></a>')
EMPTY_STORES = '<p class="mj-book-stores"></p>\n'
CREDIT = '<p class="mj-book-credit"><a href="https://developers.rakuten.com/" target="_blank">Supported by Rakuten Developers</a><span class="visually-hidden">（新しいタブで開く）</span></p>\n'
# 各 books/*.html で: COVER → '<span class="mj-book-cover mj-book-cover-blank"><span class="mj-book-cover-text">\1</span></span>'
#（generate_books_pages.py の cover_html() の書影なしの形。alt は書名を esc したもの）、STORE → ''、EMPTY_STORES → ''、CREDIT → ''
```

出力: `{'cover': 644, 'store': 123, 'empty_stores': 0, 'credit': 191, 'files': 191}`（楽天だけのストア欄は元から無く、Amazon・Kindle は全ページ残った）

外した後:

| 確かめ | 結果 |
|---|---|
| books/・sitemap-books.xml の `rakuten`（大小を問わない） | 0件 |
| `mj-book-cover-image` が残る個別ページ | 0（外す前 170 は「他の書籍」を含む） |
| 本文の文字（`html.parser` で書影の要素〈class `mj-book-cover`〉・クレジット・href に rakuten を含むリンクを除いた文字を、origin/cloudflare の版と比べる） | `compared=191 differ=0` |
| 比べ方が差を拾うか（同じ関数で著者の文字を変えた例が不一致、書影の要素だけを変えた例が一致） | `False True` |
| 変わったファイル | books/ の HTML 191（`191 files changed, 383 insertions(+), 574 deletions(-)`） |

戻る経路: `scripts/regenerate.py` の `FROZEN_FROM_ALL = {"books_pages"}` は `all` と `--changed`（`pages_for_changes`）の両方から外す。`.github/` に `books_pages` を名指しする行は無い。名指しの手動実行でだけ作り直され、今のシートでは見出しと行数で止まる。1101-prp-pub も `FROZEN_FROM_ALL` を変えない。戻る自動の経路は見つからなかった。

文書: books-freeze.md「本番・生成物」「楽天の期限」「再開するときに戻す手順」の1、「見出しの現状」に 2026-12-03 時点の「著者等」を足した。books-covers.md の冒頭に外した旨。決定は docs/decisions/cloudflare.md（BKS-01・02 と同じ系列。書籍の分野のファイルは無く、新しく作ると README の表も変わり差分の範囲を超えるため）。

テスト: `python3 -m unittest discover -s scripts/tests` → `Ran 2443 tests … OK`（文書の直しの前後とも。テストは books/ の HTML を読まない）

取り込み: `git merge-tree --write-tree --name-only HEAD <branch>` で全未マージブランチと books/・docs/notes/books*・decisions/cloudflare.md の衝突は無し（1101-prp-pub とも衝突なし）

### 自己レビュー（新しい文脈のサブエージェント、2回）

1回目（3コミット）:

| 指摘 | 扱い |
|---|---|
| 楽天の残り0件・生成の書影なしと同じ形・本文の差0（レビュー側でも base に同じ置き換えを当てて `mismatch 0`）・JS/CSS への影響なし・戻る経路なし・テスト成功 | 問題なし |
| 要修正: books-freeze.md の「見出しの現状（著者）」・再開手順1の「著者」と、新しい「著者等」が同じ文書で食い違う | 直した（b0391bb1a。再開手順1は置き換え、「見出しの現状」に 2026-12-03 時点の値を足した） |
| 「data/rakuten_books.json は pro/ が使い続ける」は cloudflare の実物では pro/ が読んでいない（1101-prp-pub で読む） | 直した（b0391bb1a。「pro/ の書籍の面〈#641 の公開のブランチ・#646〉が使うので残す」） |
| 「期限までに再取得しない場合、books/ の…」の行に books/ が残る | 直した（b0391bb1a） |
| decisions は features.md などのほうが近いかも | 見送り（上の理由） |

2回目（b0391bb1a だけ）:

| 指摘 | 扱い |
|---|---|
| 1101-prp-pub とテキストの衝突なし。直した3点は解消 | 問題なし |
| 取り込むと、1101-prp-pub が足す「books/ は 2026-09-22 の取得のまま、作り直すか外すかは別に決める」と、この変更の「books/ の分は外した」が同じ節に並ぶ。1101-prp-pub は `if: false` も外すので再開手順3も古くなる | 判断が必要なことへ |
| 「見出しの現状（2026-09-29）: 『著者』」の見出しの行自体を 2026-12-03 の値に変えるほうがよい（軽微） | 見送り（2回目の後に直すと未レビューになるため。食い違い自体は解消済み） |

#692 に判断待ちのコメントを書いた。#429 にはコメントしていない（マージ後に書く）。

## 報告

- 状態: 判断待ち / 続き: CHAT-1203-BKS-04
- ブランチ: work/1203-bks
- ログ: https://github.com/retroeater/mj/blob/work/1203-bks/docs/logs/CHAT-1203-BKS-03.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1203-bks
- 確認用URL: プレビューは使っていない。書影を外した後の見た目は、書影の無い本と同じ書名の枠（既存のスタイル）
- マージ: 未（止まる条件に当たったため）
- issue: #692（着手中・判断待ちのコメント）, #429（state の確認のみ）
- 判断が必要なこと:
  - 未マージの work/1101-prp-pub（PRP-49）が docs/notes/books-freeze.md の同じ節「楽天の期限」の末尾に2行足している（止まる条件）。テキストの衝突は無いが、両方が入ると「books/ は 2026-09-22 の取得のまま、作り直すか外すかは別に決める」と「books/ の分は 2026-12-03 に外した」が並ぶ。このままマージしてよいか（後から入る側でその1行を直す）。books/ の HTML の変更は期限 2026-12-22 までにマージが要る
  - 1101-prp-pub は楽天の取得の `if: false` を外すので、入ると books-freeze.md「再開するときに戻す手順」の3が古くなる（1101-prp-pub 側の扱い）
  - `data/rakuten_books.json` 自体も 2026-12-22 に3か月の期限が来る。1101-prp-pub の週次の取り直しが期限までに入らなければ、残すことは期限を過ぎて保存することになる
- 未確認の項目: 本番の books/ に楽天の URL が無いこと（マージ後に確かめる）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj e5468d3b）: https://github.com/retroeater/mj-logs/tree/main/guide/e5468d3b

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/e5468d3b/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/e5468d3b/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/e5468d3b/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/e5468d3b/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/e5468d3b/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/e5468d3b/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/00c214b7.md
