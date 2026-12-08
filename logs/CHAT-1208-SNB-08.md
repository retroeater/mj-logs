# CHAT-1208-SNB-08

- 着手日時: 2026-12-08
- 対象issue: #724
- ブランチ: work/1208-snb
- 着手時HEAD: 1ea3081bda（マージ済みの work/1208-snb を origin/cloudflare へ fast-forward）

## 指示

【Claude作成】Claude Code 向け指示：Mつくの出演者も X の表示の対象にし、帰り道で連盟プロ以外しか出ない新しい回を知らせる（例外の一覧つき） Chat-Ref: CHAT-1208-SNB-08 マージ: 承認済み（チャットで。条件つき: 下の「止まる条件」のマージの4条件をすべて満たすときだけ。1つでも外れたらマージせずに止まる） 貼る時機: いつでも（CHAT-1208-SNB-07 は実装をマージ済みで、判断待ちで止まっている） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1208-snb の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1208-snb を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」） 未マージの作業ブランチを続けるときの衝突: 両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突は除く）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1208-SNB-07（#724）の判断待ちへの回答。Mつくは最強戦と同じく連盟と直接関係のない番組なので、出演者も X の表示の対象にする。帰り道は、連盟プロ以外しか出ない新しい回を知らせ、平野さんが認めた回は例外の一覧で知らせから外す。2026-12-09 04:10 JST の SNS ブックの更新より前にマージできるのが望ましい（間に合わなければ下の扱い）。
決定（2026-12-08、平野さん）

* Mつくは、最強戦と同じく連盟と直接関係のない番組。出演者が誰でも問題ない（連盟プロ以外しか出ない回の検知はしない）
* X の表示の決まりの「最強戦に出場あり」と同じく、Mつくの出演者（作る人・指名選手）も X を表示する（現役の他団体プロでなくても「-」にしない）
* 帰り道: 連盟プロ以外しか出ていない回を検知して知らせ、平野さんが例外として認めた回は出す。今ある「ワールド・リーチ・プロ タマシュ・エルドス」の回（o28svvuVI0M）は例外として認めた
* プロテスト: 出演者のいない2回を含め、今のままでよい（検知しない）
* 例外の一覧はリポジトリに置き、足すときは平野さんがチャットで認め、チャット側が Code への指示にして足す（シートの手作業は増やさない）
* SNB-07 の「マージの条件2の読み方」（2回目のレビューの任意の指摘を直さずに #724 に移してマージした）は、docs/notes/self-review.md「収束」のとおりでよい
* マージは条件つきで承認する（下の4条件をすべて満たすとき）

前提（チャット側。平野さんの決定ではない）

* SNB-07 の検知の読み方（#724 のコメント 7511873533）: 帰り道は見出しの選手を出演者とし、在籍の連盟プロは `pro/search.json` の名前で見分けた。常設の検知では、生成のデータ（シートを「別名」で直した値）から同じ判定をする形を案とする（要確認）
* 知らせ方は既存の仕組みに合わせる（帰り道の生成・再生成の知らせ〈`regenerate-page.yml` の wayhome_notice など〉、または毎朝の運行の検知の issue。どれを使うかは Code が決め、理由をログに書く。新しいワークフローは足さない）
* 例外の一覧の置き場所（`data/` の小さなファイルか、生成スクリプトの定数）は Code が決める。一覧には動画の ID と、認めた日・Chat-Ref を残す
* Mつくの出演者の読み方は `generate_mtsuku` の `resolve_people()`（作る人と指名選手、「別名」で現在名に直す。docs/notes/video-mtsuku.md）と同じにする（要確認）。SNS ブックの更新のジョブから Mつくのシートを読めるかは要確認（読めなければ止まる）
* 2026-12-09 04:10 JST の更新より前にマージできなかったときは、その更新で Mつくの出演者の X の空欄に「-」が入る。その場合は、入った「-」の人数と名前を #724 のコメントに書き（ログには数だけ）、消すかは平野さんの判断にする（この指示では【2】を直さない）

手順

1. CHAT-1208-SNB-07 のログの `## 報告` の状態を「完了」に、「判断が必要なこと」を「なし（回答: CHAT-1208-SNB-08）」に直す。#724 に着手中のコメントを書く。未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare`）が `scripts/update_sns_book.py`・`scripts/lib/sns_book.py`・`update-sns-book.yml`・帰り道の生成のスクリプトを変えていないかを確かめる
2. SNS ブックの「最強戦に出場あり」の判定に Mつくの出演者を足す。帰り道の検知と例外の一覧（最初は o28svvuVI0M の1件）を実装する。検査を `scripts/tests/` に足す（Mつくの出演者は「-」にしない・例外の回は知らせない・新しい該当の回は知らせる）。docs（sns-book.md・video-wayhome.md・video-mtsuku.md の該当の節）と決定を合わせ、新しい文脈のサブエージェントに差分をレビューさせる（docs/notes/self-review.md。往復は2回まで）
3. 作業ブランチで `update-sns-book.yml` の dry-run と、帰り道の検知を動かすワークフローの手動実行を行い、件数を確かめる。マージの4条件がそろえばマージする

止まる条件

* マージの4条件（1つでも外れたらマージせずに止まり、外れた条件を報告に書く）:
   1. `python3 -m unittest discover -s scripts/tests` がすべて通る
   2. 2回目までのレビューで、要修正の指摘が残らない（書き方の提案は docs/notes/self-review.md「収束」のとおり #724 に移してよい）
   3. dry-run の「-」にする件数（X・note・YouTube ごと）が、別に数えた件数と一致し、SNB-07 の dry-run（X 368）から、Mつくにだけ出ている人の数だけ減っている（両方の数と差をログに書く）
   4. 帰り道の検知が、今の回で0件（例外の o28svvuVI0M を除いて）
* SNS ブックの更新のジョブから Mつくのシートを読めない
* 前提の関数・決まりが実物と食い違う
* 未マージの work/ ブランチが、変えるファイルの同じ関数・節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
* 一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。報告には次を数で書く（名前・アカウントはログに書かない）: 区分ごと（現役の他団体プロ・最強戦〈対局者〉あり・最強戦の司会・実況・解説だけ・Mつくだけ・どれもなし）の人数、空欄→「-」の数（X・note・YouTube ごと）、入力済みの X で対象に当たる人の数、帰り道の検知の数と例外の数、知らせ方に選んだ仕組み、マージの4条件のそれぞれの結果、マージが 2026-12-09 04:10 JST の前か後か（後なら入った「-」の数と #724 のコメントの URL）
* 決定を docs/decisions/ の分野のファイルに足す
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1208-SNB-08.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 0章ゲート: 「指示」欄の末尾は指示文の最後の行（「この行が指示文の最後の行です。」）と一致
- Chat-Ref: CHAT-1208-SNB-08 のコミットは無い（重複なし）。SNB は続きの8本目
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし
- 作業ブランチ: origin/work/1208-snb（3269a9aa13）は origin/cloudflare の祖先（SNB-07 でマージ済み）。ローカルも祖先なので `git merge --ff-only origin/cloudflare` で 1ea3081bda に進めた（docs/notes/cloud-sessions.md「作業ブランチの用意」の「リモートにあり、マージ済み」）
- issue #724: open。他セッションの着手中なし。着手中のコメント: https://github.com/retroeater/mj/issues/724#issuecomment-7513454751 （ラベル「状況: 待ち」→「状況: 対応中」）
- 未マージの work/ ブランチ: `work/1115-rsc-autowrite` が `scripts/check_unused_names.py` の `NAME_RESOLVERS` に `research_candidates.*` の3行を足している（この指示で足した行〈`lib.wayhome_intake.non_pro_episodes`〉とは別の行）。止まらずに記す。ほかに `scripts/update_sns_book.py`・`scripts/lib/sns_book.py`・`update-sns-book.yml`・`check-wayhome.yml`・帰り道の生成と確かめのスクリプト・`scripts/lib/mtsuku.py`・`scripts/lib/name_book.py` を変えているブランチは無い

### 手順1

- CHAT-1208-SNB-07 のログの `## 報告` を、状態「完了」・判断が必要なこと「なし（回答: CHAT-1208-SNB-08）」に直した（3d235a9df6）

### 手順2: 実装（7aa6cbeb5d）

前提の確かめ:

- Mつくの出演者の読み方: `lib/mtsuku.py` の `resolve_people(rows, book)` が作る人と指名選手を `NameBook.resolve()`（「別名」で現在名）で直す。Mつくのページ（`mtsuku.prepare()`）は `fetch_rows()` → `resolve_people()` で読む。前提のとおり
- 帰り道の生成のデータ: 前提の「シートを「別名」で直した値」は実物と違う。帰り道の生成（`generate_video_wayhome.py`・`generate_wayhome_episodes.py`）は「名前」を「別名」で直さず、「プロ」（公開待ちを含む）の名前と同じかだけを見る（`wayhome.index_player_links()`）。前提は「案（要確認）」で、関数・決まりの前提ではないので止まらず、検知はシートの「名前」を「別名」で直して（`lib/name_book.py` の `load()`、Mつく・最強戦と同じ辞書）「プロ」にいるかで見ることにした（直さないと、改名前の名前で書かれた連盟プロの回を誤って知らせるため）
- 知らせ方: 毎朝の `check-wayhome.yml`（`check_wayhome.py --scope daily`、常設 issue「帰り道の新しい回」）を選んだ。理由: 新しい回の知らせと同じ issue・同じ朝の実行で、シートに貼った翌朝に知らせられる（週次の再生成の知らせだと最長1週、ページが出た後になる）。前回の状態の注記（`wayhome-state`）と「変わったときだけ知らせる」仕組みをそのまま使え、新しいワークフローも新しい issue も要らない
- 例外の一覧の置き場所: `scripts/check_wayhome.py` の定数 `NON_PRO_ALLOWED`（{動画ID: 認めた日・Chat-Ref}）。理由: 使うのはこのスクリプトだけで、`data/` に置くと読み込みと形の確かめが増える。`scripts/` は公開されない

実装:

- SNS ブック（`update_sns_book.py`）: 区分「現役の他団体プロ以外・Mつくだけ」（`KIND_MTSUKU`）を足し、`load_kinds()` で `mtsuku.resolve_people(mtsuku.fetch_rows()[0], book)` の現在名にいる人を数える。優先は 対局者 > 司会・実況・解説 > Mつく > なし。X に「-」を入れるのは「最強戦も Mつくもなし」（`KIND_NO_SAIKYO`、文言を「現役の他団体プロ以外・最強戦も Mつくもなし」に直した）だけで、`none_targets()`・`fill_none()` は変えていない。表示する側の区分を `SHOWN_X_KINDS` にまとめ、「X が「-」で区分が表示する側の人」の一覧に Mつくだけを足した。「Mつく」が読めない日は、ほかの区分と同じく X に「-」を入れずに警告して進める（`mtsuku.fetch_rows()` の例外は `SheetsReadError`・`ValueError`・`OSError` で、既存の except が受ける）
- 帰り道（`check_wayhome.py`・`lib/wayhome_intake.py`）: `non_pro_episodes(records, book, allowed)` が、シートの回のうち「名前」を直した先が「プロ」（在籍者、公開待ちを含む）でない回（登録の無い名前・空を含む）を、例外の一覧を除いて返す。daily の鍵に `non_pro` を足し、状態の鍵 `STATE_KEYS` にも足した（週次は前回の値を写す。古い注記に `non_pro` が無いときは空とみなすので、マージ後の最初の朝に例外の回だけなら知らせない）。ジョブは失敗にしない（`should_fail()` は変えていない）。知らせのコメントに節「連盟プロ以外しか出ていない回 N件」（動画IDと名前、すること）を足した。生成は変えない（例外の一覧に関わらずシートの全行を載せる）
- `check_unused_names.NAME_RESOLVERS` に `lib.wayhome_intake.non_pro_episodes`（外す: ページに出さない）を足した（`test_name_resolvers` が求める）
- 検査: `OtherKindTest`（Mつくだけの区分と優先順、`load_kinds()` が Mつくの作る人・指名選手を別名で直して数える）、`RunUpdateNoneTest`（Mつくだけの人の X に「-」を入れない、表の行、表示する側の一覧）、`ScopeTest.test_daily_reports_non_pro_episodes_once`（新しい該当の回を知らせる・例外の回と別名で連盟プロに直る回は知らせない・同じ回は繰り返さない・週次は知らせない・例外だけになれば1回記録する）、`NonProEpisodesTest`（判定と、例外の一覧に日付と Chat-Ref があること）。既存の検査の状態の比較に `non_pro` を足した
- docs: docs/notes/sns-book.md（「-」の意味、毎日の更新の区分・読めない日・出力・戻さない例）、docs/notes/video-wayhome.md（知らせの表と判定）、docs/notes/video-mtsuku.md（登録漏れの知らせの項に SNS ブックの扱い）
- `python3 -m unittest discover -s scripts/tests`: 2857件 OK（7aa6cbeb5d）

### レビュー（新しい文脈のサブエージェント）

1回目（対象 `git diff 3d235a9df6 7aa6cbeb5d`。観点: 目的・区分の優先順・連盟プロの行や入力済みのセルに触れる経路・Mつくの読み方がページと同じか・在籍者だけの辞書で数え落としが無いか・例外の受け方・帰り道の判定と状態の鍵〈週次・古い注記・初回〉・ジョブがシートを読めるか・検査・規約・docs）: **要修正なし**、任意7

| # | 重さ | 指摘 | 扱い |
|---|---|---|---|
| 1 | 任意 | daily の説明（`--scope` の help・ISSUE_BODY・`check-wayhome.yml` の先頭のコメント）が連盟プロ以外の回を含んでいない | help と ISSUE_BODY は直した（98401ac566）。yml はコメントだけでもワークフローの規則に掛かるので変えず、#724 に移した |
| 2 | 任意 | ISSUE_BODY に足した行は既存の常設 issue の本文に載らない | 直さない（#724 に移した。本文を手で直すかは平野さんの判断） |
| 3 | 任意 | `name_book.load()` で毎朝 SNS ブックも読むようになり、読めない日は新しい回の検知ごと失敗する | 直さない（共有の読み方を使う。#724 に移した） |
| 4 | 任意 | 動画ID・名前の strip の検査が連盟プロの行にしか無い（変異が生き残った） | 直した（98401ac566） |
| 5 | 任意 | 出力「例外 N件を除く」が一覧の件数で、シートから除いた数でない | 直した（98401ac566。シートにある例外の回の数） |
| 6 | 任意 | 知らせのコメントの1か所だけ半角括弧 | 直した（98401ac566） |
| 7 | 任意 | `sns_book.py` の `簡略化:` の例に Mつくが無い | 直した（98401ac566） |

- サブエージェントが確かめたこと: 2857件 OK。新しい検査は修正前（3d235a9df6）のコードで落ちる。変異13本のうち12本で検査が落ちた（生き残りは上の4）。load_kinds の辞書はページの辞書の上位集合で、Mつくの連盟プロ以外の人を数え落とさない。`mtsuku.fetch_rows()` の例外は run_update() の except で受ける。古い注記（`non_pro` なし）で例外の回だけのとき、daily も weekly も知らせず失敗にもしない。`check-wayhome.yml` のジョブ check に `SHEETS_READER_SA_KEY` があり、`name_book.load()` の読むシートは既に読んでいた選手のブックにある
- 参考（近似。条件4の代わりにはしない）: サブエージェントが今の `wayhome/index.html` の名前を `pro/search.json` と照らし、連盟プロでないのは o28svvuVI0M の回だけだった

2回目（対象 `git diff 7aa6cbeb5d 98401ac566`）: **要修正なし**、任意2

| # | 重さ | 指摘 | 扱い |
|---|---|---|---|
| 1 | 任意 | 出力の検査は、例外の一覧の件数とシートにある例外の回の数が同じ1件で、数え方の違いを区別していない | 直さない（#724 に移した） |
| 2 | 任意 | 「例外の一覧にある回 N件」の N に、名前が連盟プロに直った例外の回も入る（文言とは合う） | 直さない（#724 に移した） |

- 2回目の指摘は直していない（docs/notes/self-review.md「収束」、SNB-07 の決定のとおり書き方・検査の提案は #724 に移す）: https://github.com/retroeater/mj/issues/724#issuecomment-7513937152
- 2回目の後にコード・docs は変えていない（後のコミットは docs/decisions と docs/logs だけ）
- `python3 -m unittest discover -s scripts/tests`: 2857件 OK（98401ac566）

### 手順3: 作業ブランチの dry-run（失敗）

- `update-sns-book.yml`（mode update・dry_run）: run 48037311919（HEAD 7aa6cbeb5d）。ジョブ update が失敗。`run_update()` の最初の【1】の読み取り（`sheets_write.get_values()`、この指示で変えていない箇所）で `ReadTimeoutError: HTTPSConnectionPool(host='sheets.googleapis.com', port=443): Read timed out. (read timeout=60)`（`net_retry` の繰り返しの後）
- `check-wayhome.yml`（dry_run）: run 48037316014（HEAD 7aa6cbeb5d）。ジョブ check が失敗。`lib/sheets.py` の `fetch_table()` → `check_not_filtered()` の読み取りで同じタイムアウト
- 止まる条件の「一時的な接続の失敗」として、失敗したジョブだけを1回再実行した（`rerun-failed-jobs`、attempt 2）。どちらも同じ箇所の同じタイムアウトで失敗した（SNS ブックの更新は `get_values()`、帰り道は `check_not_filtered()`）
- 2回目の失敗で止まる条件に当たったため、dry-run の件数（区分ごとの人数・「-」にする件数・帰り道の検知の数）は取れていない。新しく dry-run を起こし直すことはしていない（再実行は1回まで）
- この間のほかの実行（公開対象の検査・ページの再生成）は Sheets API を読まないものだけで、Sheets API の障害かは確かめられていない

### マージの4条件

| 条件 | 結果 |
|---|---|
| 1. テストがすべて通る | 満たす（98401ac566 で 2857件 OK） |
| 2. 2回目までのレビューで要修正の指摘が残らない | 満たす（1回目・2回目とも要修正なし。任意のうち直さないものは #724 に移した） |
| 3. dry-run の「-」の件数が別に数えた件数と一致し、SNB-07 の X 368 から Mつくにだけ出ている人の数だけ減っている | 確かめられない（dry-run が Sheets API のタイムアウトで2回とも失敗） |
| 4. 帰り道の検知が今の回で0件（例外の o28svvuVI0M を除く） | 確かめられない（同上。生成のページからの近似では0件だが、検知のワークフローの実行の代わりにしない） |

- マージしていない。2026-12-09 04:10 JST の SNS ブックの更新はマージ前の版（SNB-07 の版）で動くので、Sheets API が戻っていれば Mつくにだけ出ている人の X の空欄に「-」が入る。この指示では【2】を直さない（指示のとおり）。その朝の人数と名前は、続きの指示でその実行の出力から #724 に書く（このセッションは待たない）
- #724 に状態のコメントを書き、ラベルを「状況: 待ち」に戻した: https://github.com/retroeater/mj/issues/724#issuecomment-7513937152

## 報告

- 状態: 判断待ち / 続き: CHAT-1208-SNB-09
- ブランチ: work/1208-snb
- ログ: https://github.com/retroeater/mj/blob/work/1208-snb/docs/logs/CHAT-1208-SNB-08.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1208-snb
- 確認用URL: なし（ページは変えていない）
- マージ: 未（マージの4条件のうち 1・2 は満たし、3・4 は確かめられない。作業ブランチの dry-run 2本〈`update-sns-book.yml` run 48037311919・`check-wayhome.yml` run 48037316014〉が sheets.googleapis.com の読み取りのタイムアウトで失敗し、失敗したジョブの1回の再実行も同じく失敗したため、止まる条件に当たった）
- issue: #724（状態とレビューの提案 https://github.com/retroeater/mj/issues/724#issuecomment-7513937152 ）
  - 区分ごとの人数・空欄→「-」の数（X・note・YouTube）・入力済みの X で対象に当たる人の数・帰り道の検知の数: 未取得（dry-run の失敗）
  - 例外の数: 1（o28svvuVI0M）
  - 知らせ方に選んだ仕組み: 毎朝の `check-wayhome.yml`（`check_wayhome.py --scope daily`、常設 issue「帰り道の新しい回」へのコメント。新しい回と同じ朝・同じ前回の状態の注記を使い、新しいワークフローも issue も要らないため）
  - マージ: 2026-12-09 04:10 JST の前にはできていない（その朝の更新はマージ前の版で動く）
- 判断が必要なこと:
  1. 作業ブランチ（98401ac566。レビューは2回とも要修正なし）の dry-run 2本をやり直し、マージの条件3・4を確かめてマージする続きの指示を出すか。やり直しは Sheets API が戻った後
  2. 2026-12-09 04:10 JST の SNS ブックの更新（マージ前の版）で Mつくにだけ出ている人の X の空欄に「-」が入ったときの扱い（指示のとおり、この指示では【2】を直さない）。続きの指示で、その朝の実行の出力から人数と名前を #724 に書き、消すかを決める
  3. 前提の「帰り道の生成のデータ（シートを「別名」で直した値）」は実物と違った（帰り道の生成は「別名」で直さず「プロ」の名前と同じかだけを見る）。検知は「別名」で直して見る形にした（「案（要確認）」の前提のため止まらなかった）。この形でよいか
- 未確認の項目: 作業ブランチの dry-run の件数（マージの条件3・4）。2026-12-09 04:10 JST の SNS ブックの更新で入る「-」の数
- エラー: 作業ブランチの dry-run 2本が Google Sheets API の読み取りのタイムアウト（`ReadTimeoutError ... sheets.googleapis.com ... read timeout=60`）で失敗し、失敗したジョブの1回の再実行も同じく失敗した（run 48037311919・48037316014、attempt 1・2）

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 59e92999）: https://github.com/retroeater/mj-logs/tree/main/guide/59e92999

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/59e92999/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/59e92999/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/59e92999/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/59e92999/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/59e92999/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/59e92999/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/fee69778.md
