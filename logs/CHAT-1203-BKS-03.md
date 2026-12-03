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

## 報告

- 状態: 対応中
- ブランチ: work/1203-bks
- ログ: https://github.com/retroeater/mj/blob/work/1203-bks/docs/logs/CHAT-1203-BKS-03.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1203-bks
- 確認用URL: なし
- マージ: 未
- issue: #692, #429
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 8e17f69e）: https://github.com/retroeater/mj-logs/tree/main/guide/8e17f69e

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/8e17f69e/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/8e17f69e/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/8e17f69e/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/8e17f69e/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/8e17f69e/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/8e17f69e/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/00c214b7.md
