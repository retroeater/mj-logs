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
- 平野さんの回答（Code の画面、2026-12-13）: スプレッドシートの ID が貼られた。`scripts/lib/sheets_write.py` の `WRITABLE` と `check_writable()` の文言に足して進めてよいかを選択肢で伺い、「足して進める」の回答
- 同じ指示文がもう一度貼られた（中身は同じ）。着手済みなのでやり直さず、URL 待ちのまま ID を待った
- シートの確かめ（check-sheets-reader.yml を作業ブランチで手動実行、headers あり。run 49117693585、success）: ログインなしでは読めない・読み取り用のサービスアカウントで読める（期待どおり）。シートは「更新情報」の1つ、1行・7列（見出しだけ）、見出しは ID・日時・種類・題・URL・表示・更新者（2026-12-11 の決定と同じ）。書き込み用のサービスアカウントの共有は、下の書く実行が通ったことで確かめた
- 作り方（選んだものと理由）:
  - **置き場所**: チャット側の案は run-daily.yml に1段足す形。実物の run-daily.yml は「書く手動実行は各本の画面で行う（入力を scheduled 以外に設けない）」と決めていて、run-daily に直接足すと、作業ブランチで更新情報だけを書いて確かめる入口が作れない。**update-sns-book.yml に job を足した**（毎朝 run-daily の `sns` から動く。書き込みの鍵が同じという理由で note の新着の job `note` が既に同じワークフローにある。手動の mode に `updates` を足し、更新情報だけを動かせる）。run-daily.yml は変えていない。新しいワークフローのファイルは足していない
  - **元の読み方**: トップの面と同じ（`scripts/generate_top_page.py` の `load_new_episodes()`・`load_books()`・`load_articles()` を呼ぶ。`generate_top_page.py` は変えていない）。記事は「記事」シートの「表示」が Y の行、番組は3番組の公開済みで各話のページのある回、書籍は在籍者の本
  - **冪等**: 行の ID（記事は `a-` + URL の SHA-1 の先頭12桁、番組は `e-` + 動画ID、書籍は `b-` + ISBN13）がシートに無い行だけを末尾に追記する。既にある行は書き換えない
  - **最初の1回**: 「今ある行を日時つきで種として書く」にした（日時の境を定数にする案は採らない。境の定数は、境より前の行を持たないので、後の段の RSS や「いつからあるか」に使えず、境の前後で扱いが分かれるため）。種の行の日時は元の日付（記事は公開日、番組は公開日時、書籍は発売日）。元の日付が今より後（未発売の本）だけ今の時刻。種にするのは、その種類の自動の行がまだ無いときと、一度に10件（`SEED_OVER`）を超えて見つけたとき（番組のシートが読めなかった翌日にまとめて見つかる分を新着にしないため）。ふだんの新着の日時は見つけた時刻（「表示」を後から Y にした記事も、見つけた朝の時刻）
  - **JSON**: `top/updates.json`（トップの JSON の置き場所 `top/birthdays.json` と同じ場所・同じ形〈名前つきの配列の配列〉）。`{"updates": [[ID, 日時, 種類, 題, URL, 更新者], …]}`、「表示」が Y・日時が今以前・直近90日（`JSON_DAYS`。`簡略化:`）。push は依存を入れない job `updates_json`（#668 の形。check-image-links.yml の `gone_list` と同じ）
  - **ID の置き方**: 既存のスプレッドシートと同じく `scripts/lib/updates_book.py` の定数（リポジトリは private。コミットのメッセージ・ログ・issue には書いていない）
- 手動実行（update-sns-book.yml、作業ブランチ、mode: updates）:

  | 回 | dry_run | run | シートの行（実行の前） | 足した行 | 種類ごと | 日時の範囲 |
  | --- | --- | --- | --- | --- | --- | --- |
  | 1 | あり | 49118411482 | 0 | （書かない）333 | 書籍 156・番組 120・記事 57（どれも種） | — |
  | 2 | あり | 49118510470 | 0 | （書かない）333 | 同じ | 今日の日付になる行は書籍の1件（未発売の本）だけ |
  | 3 | なし | 49118596531 | 0 | 333 | 書籍 156・番組 120・記事 57（どれも種） | 書籍 1978-12-01 〜 2026-12-13（今日の日付は1件）、番組 2016-08-08 〜 2026-12-03、記事 2025-01-13 〜 2026-12-04 |
  | 4 | なし | 49118708516 | 333（自動 333） | 0 | — | — |

  - 3回目で job `updates_json` が `top/updates.json`（18件: 番組 8・記事 7・書籍 3。直近7日は1件）を作業ブランチにコミットした（8fd3fdd385）。4回目は行が増えず、JSON も変わらずコミットなし
  - 書いた行の題・URL はログに写していない。実行のログ・実行サマリにも件数と日時の範囲だけが出る
- テスト: `scripts/tests/test_feed_updates.py`（17件: 種類ごとの読み取り・冪等・最初の1回・一度に多いとき・種類ごとの種・「表示」N と空・日時の読めない行・今より後・古い行・見出しが違うと止まる・書いてよい先）。`python3 -m unittest discover -s scripts/tests` Ran 3297、OK (skipped=1)。`node --test scripts/tests/js/*.test.js` 174 pass。commit-push の呼び出し元を固定する検査（test_push_credentials.py）に `update-sns-book.yml:updates_json` を足した。docs/notes に文書を足すと handover.md の表の行を求める検査（test_handover_notes_table.py）が落ちたので、表に1行足した（規則の追加ではない）
- docs: docs/notes/updates-feed.md（シートの列・手で書く行の書き方・書き足し・JSON）を足し、github-actions.md（update-sns-book の行）・static-generation.md（トップの行）・live-channel-write.md（書き込みを許す先）に1か所ずつ足した
- 未マージの work/ との重なり（確かめ直し）: `scripts/lib/sheets_write.py` は work/1115-rsc-autowrite と同じ箇所（平野さんの回答のとおり足した。そのブランチは cloudflare との間で既に `sheets_write.py` を含む6ファイルが衝突している）。`.github/workflows/update-sns-book.yml`・`scripts/check_sheets_reader.py`・`scripts/tests/test_push_credentials.py`・docs/handover.md を変えている未マージのブランチは無い。docs/notes/github-actions.md は work/1103-ryo5（別の行。cloudflare との間で既に衝突）、static-generation.md は work/1212-fcs-pub・work/1213-sug・work/1213-top（別の行。試しのマージで衝突なし）
- 差分のレビュー（新しい文脈のサブエージェント。docs/notes/self-review.md）:
  - 1回目（対象: `git diff origin/cloudflare...HEAD` のログを除く13ファイル）: 要修正1件、提案いくつか。要修正は「『日時』に 20261220 のような数を打つと `parse_time()` が OverflowError で落ち、その1セルを直すまで毎朝止まる」。冪等・`generate_top_page.py` の関数の戻り値の形・書き込みの安全・既存の job の動く条件・権限と Secret・出力の受け渡しは問題なし。検査は21通りに壊して15を検出・6が素通り
  - 直した（75125ebed1）: 数の日時は読めない値として扱う／JSON に同じ ID の行を2回出さない／検査を足した（手の行だけでは最初の1回が終わらない・dry-run で書かない・書く回は1回だけ追記して同じ回の JSON に入る・番組の時刻を日本時間で書く・追記の並び）／`SEED_OVER` に `簡略化:`／コメントと docs の食い違い（動かす job の場所・読む鍵・書く条件の文言・元を取り下げたときの扱い）。レビューが挙げた壊し方のうち4つで、足した検査が落ちることを確かめた
  - 2回目（対象: 75125ebed1）: 要修正なし、軽い提案5件。その後コードは変えていない。docs の文言だけ直した（日時に数を打ったときの出方、手で書く ID は `m-` で始めない、重なった行を隠すときは両方を N に）。直していない提案: 6桁以下の数の日時（`202612` など）は遠い日付として読め警告が出ない（コードで範囲を限る案）、検査の関数の中の import、NaN（Sheets は返さない）
- 直した版の確かめ: `python3 -m unittest discover -s scripts/tests` Ran 3302、OK (skipped=1)。`node --test scripts/tests/js/*.test.js` 174 pass。check-assets（75125ebed1、run 49119959907）success。update-sns-book.yml の手動実行（mode: updates、dry_run なし、run 49119957926）success: シートの行 333（自動 333）、足した行 0、JSON 18件（コミットなし）
- #748 に進み具合をコメントした（7673885710。本文・状態は変えていない）。docs/decisions/top.md に節を足した

## 報告

- 状態: 判断待ち
- ブランチ: work/1213-top2
- ログ: https://github.com/retroeater/mj/blob/work/1213-top2/docs/logs/CHAT-1213-TOP-89.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1213-top2
- 確認用URL: なし（見た目の変更なし。見るのは手動実行の結果: update-sns-book.yml の run 49118596531〈333行を書いた回〉・49118708516 と 49119957926〈行が増えない回〉の job `updates` の実行サマリと、作業ブランチの `top/updates.json`。印: `{"updates":[…]}` が 18件で、各行は [ID, 日時, 種類, 題, URL, 更新者]）
- マージ: 未（指示どおり判断待ち）
- issue: #748（着手 7673081919、進み具合 7673885710。本文・状態は変えていない）
- 判断が必要なこと:
  - マージの可否（チャット側が手動実行の結果を見てから）。止まる条件のうち「未マージの work/ と同じ行・関数」は、`scripts/lib/sheets_write.py` の `WRITABLE` と `check_writable()` の文言で当たり、平野さんの回答「足して進める」で進めた。ほかは当たっていない。レビューは2回で、2回目の後にコードは変えていない
  - 「R_更新情報」には、作業ブランチの手動実行で種の 333行（書籍 156・番組 120・記事 57）を既に書いてある（指示の手順2）。マージしない場合も行は残る。マージすれば、次の朝から新しい行だけが足される
  - 置き場所はチャット側の案（run-daily.yml に1段）と違い、update-sns-book.yml の job にした（run-daily.yml は「書く手動実行は各本の画面で行う」と決めていて、更新情報だけを書いて確かめる入口が作れないため。毎朝 run-daily の `sns` から動くのは同じ）。これでよいか
  - `top/updates.json` は公開のディレクトリ `top/` に置いたので、マージすると `/top/updates.json` が公開される（中身は公開しているページ・記事・本の題と URL。トップはまだ読まない）。次の段まで公開しないなら `.assetsignore` に足す
  - 毎朝、`top/updates.json` が変わる日（行が足された日・90日の窓から行が落ちた日）は bot の push が cloudflare に1つ増え、本番のビルドが1回増える
  - 元を取り下げても（「記事」の「表示」を N に戻した・本を外した）、更新情報の行は自動では消えない（最長90日 JSON に出る。出したくなければ更新情報の行の「表示」も N にする。docs/notes/updates-feed.md に書いた）。自動で合わせるかは次の段で
  - 種の後、一度に10件以下でまとめて見つかった分（最初の種の日に読めなかった元が戻ったとき・在籍者が増えてその人の既刊が入ったとき）は「見つけた時刻」で入り、新着になる（`簡略化:`）。11件以上は元の日付で入り、新着にならない
  - スプレッドシートの ID は、既存のスプレッドシートと同じくコードの定数（`scripts/lib/updates_book.py`）に置いた（リポジトリは private。指示の「コミットに書かず」は、コミットのメッセージに書かないと読んだ。ログ・issue・コミットのメッセージには書いていない）
  - 同じ指示文が2回貼られた（2回目はやり直さず、ID を待った）
- 未確認の項目:
  - 予約の起動（scheduled）からの経路と、`updates_json` の push が再生成の push と重なったときの押し直し（rebase）: 手動実行では通らない道。cloudflare に入って最初の朝が初回
  - 本番での `/top/updates.json` の配信（未マージのため）
  - シートの333行の中身は、件数と日時の範囲（実行のログ）だけを見た。画面では見ていない
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj e24df93b）: https://github.com/retroeater/mj-logs/tree/main/guide/e24df93b

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/e24df93b/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/e24df93b/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/e24df93b/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/e24df93b/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/e24df93b/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/e24df93b/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/f41e2de5.md
