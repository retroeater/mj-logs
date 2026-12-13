# CHAT-1213-TOP-89

- 着手日時: 2026-12-13
- 対象issue: #748
- ブランチ: work/1213-top2
- 着手時HEAD: 2fd1556a6f

## 指示

【Claude作成】Claude Code 向け指示：#748 の第1段（データ側）— 記事・番組・書籍の新しい行を「R_更新情報」に自動で書き足し、トップが読む JSON を作る Chat-Ref: CHAT-1213-TOP-89 マージ: 判断待ちで止まる（毎朝の運行のジョブとスプレッドシートへの書き込みを足すため。作業ブランチでの手動実行の結果をチャット側が見てから、マージの可否を平野さんに単独で伺う） 貼る時機: いつでも（スプレッドシートの ID は、Code が求めたときに平野さんが Code の画面へ別に貼る） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1213-top2 の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1213-top2 を新しく作る（work/1213-top は CHAT-1213-TOP-88 が使っているため）。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
#748（更新情報と新着の未読・既読）の第1段のうち、データ側を作る。記事・番組・書籍に新しい行が出たら、スプレッドシート「R_更新情報」に自動で1行書き足し、トップが読む JSON を生成する。トップの見せ方（新着の印・「お知らせ」の面）は次の指示で作る。
決定（2026-12-13、平野さん）

* 「R_更新情報」の行は、自動を基本に、手動でも足せる（毎朝の仕組みが変更を見つけて1行足す。新しいページの公開のような節目の知らせは平野さんがシートに直接書く）
* 未読・既読はトップだけで管理する（トップを見た時点で既読）
* 自動で書く種類は、記事・番組・書籍から始める。成績は次の段
* トップでの見せ方: 今の書籍・番組・記事の面の行に「新着」の印を付ける。新しい「お知らせ」の面は手動の知らせ（と後の成績）だけを出す。「R_更新情報」の行は、印の判定と RSS（#275）の元データに使う
* 既読は「最後にトップを見た日時」を端末に持つ。記録の無い端末には直近7日の行にだけ印を出す（7日は定数）
* 以前の決定（2026-12-11、#748 の本文）: 元はスプレッドシート「R_更新情報」。列は ID・日時・種類・題・URL・表示・更新者。既読は localStorage。スプレッドシートの ID は issue・ログに書かない

前提（チャット側。平野さんの決定ではない）

* スプレッドシートの ID: 着手したら最初に止まって平野さんに Code の画面へ貼ってもらう。ログの `## 経過` に「URL 待ち」と書いて push してから待つ。ID はログ・issue・コミットに書かず、ほかのスプレッドシートと同じ置き方（Secret か定数か。docs/notes/sheets-reader.md・既存の書き込みの仕組みに合わせる）にする
* 書き込みと読み取りのサービスアカウントには、平野さんが 2026-12-11 に共有済み（#748 の本文。要確認。権限が無ければ止まる）
* 作り方の案（チャット側の案。Code が実物に合わせて選び、理由をログに書く）: 各ジョブを直すのではなく、毎朝の運行（run-daily）の中に1段足し、今の記事（「記事」シートの表示 Y）・番組（各番組の一覧のデータ）・書籍（「書籍」シート）を読んで、「R_更新情報」にまだ無い URL を新しい行として書き足す（冪等。何度動いても同じ行を二重に書かない）。新しいワークフローのファイルは足さない（CLAUDE.md「コード規約」）
* 最初の1回で、今ある全件が「新しい行」として書かれないようにする（最初の1回は、今ある行を日時つきで種として書くか、日時の境を定数にする。どちらにしたかと理由をログに書く。種の行の日時が今日になると、記録の無い端末で直近7日の印が全件に付くので避ける）
* 列の値の案（#748 の本文の案。要確認）: 種類は 記事・番組・書籍・ページ・成績、表示は Y・N・空（空は出さない）、更新者は 自動・手動。自動の行の表示は Y。ID は行を見分ける値（RSS の各項目にも使う）
* トップが読む JSON: 生成の置き場所と形は既存の形（pro/ の json など）に合わせる。トップの生成（`scripts/generate_top_page.py`）はこの指示では変えない（次の指示）
* 未マージの work/ との重なり（2026-12-13 20:31、チャット側が未マージの各ブランチの親が1つのコミットの変更ファイルを REST で確かめた）: `.github/workflows/run-daily.yml` と `scripts/lib/sheets_write.py` を work/1115-rsc-autowrite（RSC、2026-11-15 から未マージ）が変えている。着手時に `git branch -r --no-merged origin/cloudflare` で確かめ直し、同じ行・関数を変えるなら止まる
* 2026-12-09 の決定（docs/decisions/features.md）: 新しいデータの入力が要る機能は作る前に平野さんに伺う。この指示は平野さんが作ったスプレッドシートへの自動の書き込みで、平野さんの手作業の入力は「手動の知らせ」だけ（任意）

手順

1. #748 に着手中のコメントを書く。スプレッドシートの ID を平野さんに求めて待つ（上の前提）。貼られたら、シートの列と共有を確かめ、前提と食い違えば止まる
2. 書き足す仕組みと JSON の生成を作り、テストを足す（冪等・最初の1回・表示 N や空の扱い・種類ごとの読み取り）。`.github/workflows/` を変えるので `.claude/rules/workflows.md` を読み、作業ブランチで手動実行して、実際に「R_更新情報」に書かれた行（件数・種類ごと・日時の範囲）と、2回目の実行で行が増えないことを確かめる（書いた行の題・URL はログに写さず、件数だけ書く）
3. 差分のレビュー（docs/notes/self-review.md）の後、判断待ちで止まる。docs/notes に仕組みの説明（どこが何を書くか・手動の行の書き方）を足し、docs/decisions/top.md にこの指示の「決定」節を足す。#748 に進み具合をコメントする（本文・状態は変えない）

止まる条件

* スプレッドシートの ID が貼られない（ログに「URL 待ち」と書いて待つ。15分を超えたら状態を書いて止まる）
* 前提が食い違う（列・共有・権限が違う、#748 が Open でない、他セッションの着手中コメントがある 等）
* 新しい依存（パッケージ・外部 API・新しいワークフローのファイル）が要る
* 作業ブランチでの手動実行が通らない、2回目の実行で行が増える、最初の1回で今ある全件が「今日」の日時で書かれる
* `python3 -m unittest discover -s scripts/tests` と `node --test scripts/tests/js/*.test.js` のどちらかが通らない
* （未マージの work/ ブランチとの重なり）未マージの work/ ブランチが、この指示で変えるファイルの同じ行・関数を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1213-TOP-89.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 同じ Chat-Ref のコミット 0 件。#748 は open、着手中のコメントなし。指示欄の末尾は指示文の最後の行と一致。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）の欠けなし。work/1213-top2 はリモート・ローカルとも無く、`origin/cloudflare`（2fd1556a6f）から作った。#748 に着手コメント 7673081919
- **URL 待ち**: スプレッドシート「R_更新情報」の ID を平野さんに求めた（Code の画面へ貼ってもらう）。貼られるまで実装に入らない
- 待つ前に確かめたこと（読むだけ）:
  - ID の置き方: 既存のスプレッドシートはどれも `scripts/lib/<名前>.py` の定数 `SPREADSHEET_ID`（Secret は鍵だけ）。書き込み先は `scripts/lib/sheets_write.py` の `WRITABLE` に足す形。同じ置き方（定数）にする
  - 未マージの work/ との重なり: `.github/workflows/run-daily.yml` と `scripts/lib/sheets_write.py` を変えているのは work/1115-rsc-autowrite だけ。そのブランチは `sheets_write.py` の `WRITABLE`（書き込み先の一覧）に1行足し、`check_writable()` の文言の末尾を変え、`append_rows()` に引数を足している。この指示でも `WRITABLE` に1行足し、`check_writable()` の文言に足し、`append_rows()` を呼ぶ（変えない）ことになる。追記どうしで両立するが、同じ一覧・同じ関数の同じ行なので、止まる条件「同じ行・関数を変えている」に当たる（判断が必要なこと）

## 報告

- 状態: 中断（URL 待ち）
- ブランチ: work/1213-top2
- ログ: https://github.com/retroeater/mj/blob/work/1213-top2/docs/logs/CHAT-1213-TOP-89.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1213-top2
- 確認用URL: なし
- マージ: 未（ログだけ）
- issue: #748（着手 7673081919）
- 判断が必要なこと:
  - スプレッドシート「R_更新情報」の ID を Code の画面へ貼ってほしい（ログ・issue には書かない）
  - `scripts/lib/sheets_write.py` の書き込み先の一覧（`WRITABLE`）と `check_writable()` の文言は、未マージの work/1115-rsc-autowrite も同じ箇所に足している。この指示でも同じ箇所に1行ずつ足すことになる（追記どうしで両立する。先にマージした側に、後の側が取り込みで合わせる）。止まる条件の文言には当たるので、このまま進めてよいか
- 未確認の項目: シートの列・共有・権限（ID が貼られてから確かめる）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 2fd1556a）: https://github.com/retroeater/mj-logs/tree/main/guide/2fd1556a

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/2fd1556a/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/2fd1556a/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/2fd1556a/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/2fd1556a/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/2fd1556a/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/2fd1556a/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/f41e2de5.md
