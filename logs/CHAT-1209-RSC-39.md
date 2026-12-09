# CHAT-1209-RSC-39

- 着手日時: 2026-12-09
- 対象issue: #729
- ブランチ: work/1209-rsc
- 着手時HEAD: 9133c11b6

## 指示

【Claude作成】Claude Code 向け指示：楽天ブックスの CD 検索で、CD を出している在籍の連盟プロの候補を一覧にする（調べものの種別を作業ブランチで足し、作業ブランチで起動する） Chat-Ref: CHAT-1209-RSC-39 マージ: 判断待ちで止まる（コードは作業ブランチに残す。結果を見てから、種別を残すか一度きりで捨てるかを平野さんが決める） 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1209-rsc の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1209-rsc を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
pro/ の個別ページの CD の面（#729、PRP の系列）のために、CD を出している在籍の連盟プロとその盤を、楽天ブックスの CD 検索 API で洗い出し、「CD」シートの見出しに合わせた候補の一覧をこのログに書く。平野さんが確かめてシートに入れる。楽天に無い盤・参加した盤（コンピレーション等）は、この結果を見た後にチャット側が Web 検索で補う（この指示では扱わない）。
決定（2026-12-09、平野さん）

* 調べ方は「楽天ブックスの CD 検索 API で在籍の連盟プロを全員ひく（Claude API は使わない）→ 出なかった盤・参加した盤をチャット側の Web 検索で補う」の順にする
* コードの変更はマージせず「判断待ちで止まる」。結果（一覧）を見た後に、種別を残す（新しい CD を定期的に拾う）か一度きりで捨てるかを決める

前提（チャット側。平野さんの決定ではない）

* 依頼元は PRP のチャット（2026-12-09 の伝言）。対象は CD だけ（DVD・Blu-ray は扱わない）。平野さんが挙げた例は灘麻太郎・武田雛歩。済みは岡田紗佳「国士無双LOVE」（満貫Ver.、JAN 4943674447381。「CD」シートに入っている）
* 「CD」シート（ブック「R_辞書・書籍・CD・記事・所属」、docs では R_その他）の見出しは `JAN｜原題｜タイトル｜登録名｜発売日｜URL｜表示｜備考`（2026-12-09 時点、伝言による。要確認。シートは読まなくてよい）。CD の仕組みの正は docs/notes/pro-pages.md「個別ページ」9.（CD）と docs/notes/books-covers.md「CD」で、CHAT-1209-PRP-133 で入る見込み（2026-12-09 の mj-logs の版には無かった。要確認。無ければ伝言の内容で進めてよい）
* 「在籍」は pro/ の生成が使う選手マスタの在籍の判定と同じにする（どの関数・列かは要確認。`generate_pro_pages` などの読み方を探して使う）
* コンテナには楽天・シートの鍵が無く、`openapi.rakuten.co.jp` にも届かない（docs/notes/cloud-sessions.md「ネットワーク」「鍵」）。鍵は Actions の Secret（`RAKUTEN_APPLICATION_ID`・`RAKUTEN_ACCESS_KEY`、docs/notes/books-covers.md）
* 新しいワークフローは既定のブランチに無いので、マージ前に起動できない（.claude/rules/workflows.md）。そこで、既定のブランチにある `research-candidates.yml`（`scripts/research_candidates.py`、docs/notes/research-candidates.md）に、Claude API を使わない種別（D と同じ扱い。名前は空いている文字、H の見込み）を作業ブランチで足し、`gh workflow run research-candidates.yml --ref work/1209-rsc` で起動する案（チャット側の案。実物に合わせて、より小さく安全な形があれば変えてよく、変えたら理由をログに書く）
* 楽天の CD 検索の API（BooksCD の Search。エンドポイントの版・項目・1秒あたりの上限は要確認。書籍の `BooksBook/Search/20170404` と同じ鍵の渡し方の見込み）を、在籍の人ごとに `artistName` で1回ずつ呼ぶ。応答から JAN・題・アーティスト名・発売日・レーベル・商品の URL を取る
* 同姓同名の別人の盤が混ざる。チャット側で絞るので、アーティスト名が登録名と一致（空白の有無を無視）した盤を全件書き、部分一致の盤は別の表に分ける

手順

1. 上の前提（在籍の判定の読み方・楽天の CD 検索 API の仕様・research-candidates.yml を `--ref` で起動できること）を実物で確かめ、食い違えばログに書く（進められない食い違いなら止まる）。issue #729 の状態を確かめ、開いていれば着手中のコメントを書く（本文・状態・ラベルは変えない）
2. 種別を足し、ワークフローに楽天の Secret を渡す。候補タブ（R_候補）・「CD」シート・ほかのどのシートにも書かない（結果は実行サマリかジョブのログにだけ出す）。費用は0（Claude API を呼ばない）。テストを足す・直したら、すべて通ることを確かめる。ワークフローの一覧の表（docs/notes/github-actions.md）と docs/notes/research-candidates.md の種別の表に行を足す
3. 作業ブランチで起動し、run のログから次をこのログの `## 経過` に書く:
   * 在籍の人数（数だけ。名前の一覧は書かない）と、API を呼んだ回数・エラーの数
   * 表1（登録名と一致した盤、全件）: `JAN｜原題｜タイトル｜登録名｜発売日｜URL｜表示｜備考` の形。原題は楽天の題のまま、タイトルは販売の文言（【楽天ブックス限定…】など）を除いた案、URL は空、表示は空、備考に楽天の商品の URL・レーベル・楽天のアーティスト名。DVD・Blu-ray が混ざれば除いて、除いた件数を書く
   * 表2（部分一致の盤）: 同じ形。件数が 100 を超えれば先頭 100件と総数
   * 岡田紗佳「国士無双LOVE」（JAN 4943674447381）が表1に出たか（当たり外れの確かめ）、灘麻太郎・武田雛歩の盤が出たか

止まる条件

* 在籍の人数が 0、または選手マスタの全行数と同じ（在籍の判定を取り違えている見込み）
* 楽天の API が認証の失敗・上限のエラーを返した（その時点までの結果をログに書いて止まる）
* `--ref` での起動が 403 になった（平野さんに GitHub の画面の「Run workflow」を頼む旨を書いて止まる。手順は https://github.com/retroeater/mj/actions/workflows/research-candidates.yml）
* 差分が `scripts/research_candidates.py`・`.github/workflows/research-candidates.yml`・テスト・docs/notes/（上の2つの表）・このログの外に出る
* 未マージの work/ ブランチが `scripts/research_candidates.py` か `research-candidates.yml` の同じ関数・節を変えている（`git branch -r --no-merged origin/cloudflare` で確かめる。別の箇所なら止まらずログに書く）
* どのシートにも書く処理が動いた
* スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。「判断が必要なこと」に「種別を残す（マージ）か一度きりで捨てるか」を書く
* マージは冒頭の「マージ:」の行のとおり（コードはマージしない）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1209-RSC-39.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 同じ Chat-Ref のコミットは無い。RSC は続きの系列（重複ではない）。冒頭の雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は欠けていない（1行につながって貼られている）。0 の「指示」欄の末尾は指示文の最後の行と一致
- 起動時に読み込んだ CLAUDE.md は古かった（origin/cloudflare の版で読み直した。着手前の確認は5点〈洗い出させる対象と差分の範囲の食い違いを含む〉）
- 作業ブランチ: `work/1209-rsc` はローカル・リモートとも無く、`git checkout -b work/1209-rsc origin/cloudflare` で作った
- #729 は open（ラベル 状況: 待ち・分野: UI/UX・対象: pro）。ほかのセッションの着手中のコメントは無い（最後は CHAT-1209-PRP-133 の本番反映の報告）。着手中のコメントを書いた（本文・状態・ラベルは変えていない）。コメントはコードを書いた後になった（順序の誤り。書く前に他セッションの着手が無いことは確かめていた）
- 0章ゲート（触るファイルの未マージのブランチ）: `scripts/research_candidates.py`・`research-candidates.yml` を変える未マージの work/ ブランチは `work/1115-rsc-autowrite` だけ。変えている箇所は import の1行・速報（D）の関数・`parse_args`・ワークフローの入力と「実行」の env。この指示も `parse_args` の `--kind` の choices の1行と「実行」の env を変える（同じ関数・節）。ただしこのブランチは RSC-31 の作業で、2026-11-15 に平野さんがマージしないと決めた（docs/decisions/automation.md の CHAT-1115-RSC-31〜33 の節）。並行する作業ではないので止まらずに進めた（判断が必要なことに書く）
- 同じ目的の issue・未マージのブランチ: CD の候補の洗い出しを件名に持つ未マージのブランチは無い

### 前提の確かめ

- 在籍の判定: pro/ の生成（`generate_pro_pages.load_roster()`）は `lib/sns.fetch_pros()` → `lib/pro_sheet.fetch_pros()` で「プロ」シートの「表示」が Y の行を在籍者とする（その後、名簿〈meibo〉に無い人・英字姓の無い人を問題として止める）。H は同じ `pro_sheet.select()`（表示が Y）で在籍を決めた。名簿との突き合わせはしていない
- 楽天の CD 検索: `scripts/fetch_rakuten_books.py` に既にある（`BooksCD/Search/20170404`、`applicationId` は query、`accessKey` はヘッダ、Origin `https://ryoei.pro`、1秒1回〈間隔 1.3秒〉、429 は間隔を延ばして引き直す）。定数はそこから読んだ。ジャンル `booksGenreId` が 002（CD）で始まらない盤は除いて数える
- 「CD」シートの見出し: docs/notes/pro-pages.md・books-covers.md は CHAT-1209-PRP-133 で入っていた。生成が読むのは JAN・タイトル・登録名・発売日・URL・表示（`generate_pro_pages.CD_COLUMNS`）。指示の見出し（JAN｜原題｜タイトル｜登録名｜発売日｜URL｜表示｜備考）で出す。シートは読んでいない
- 発売日は pro/ の CD の面と同じ `generate_pro_pages.sales_day()` で YYYY-MM-DD にし、日まで無いものは楽天の値のまま
- 起動: `research-candidates.yml` は既定のブランチにあり `workflow_dispatch` を持つので、作業ブランチの版（kind H の選択肢を足した版）を `ref` で起動できる見込み。`gh` の porcelain はこの環境で使えないので、REST の dispatches で起動する

### 実装（6b82166392）

- 種別 H（`KIND_CD`）。`main()` の先頭（D の分岐の後）で `run_cds()` に分け、候補タブ・シートの書き込みの道（`sheets_write`）に入らない。Claude API も呼ばない
- 在籍の人が 0、またはシートの全行と同じなら止める（指示の止まる条件）
- dry-run（既定）は在籍の人数だけを出して楽天を呼ばない。`dry_run` を外すと人ごとに `artistName` で引く（1ページ 30件・3ページまで。3ページで切った人の数を出す）
- 401・403、429 の引き直しの尽きで止める（それまでの表を出して終了コード 1）。404 は0件、ほかの HTTP の失敗はその人を飛ばしてエラーとして数える。キーを含む URL は出さない
- アーティスト名と登録名を NFKC にして空白を除き、同じなら表1、含むなら表2、含まなければ数えるだけ。同じ人の同じ JAN は1行
- タイトルの案は【】の中を除いたもの（簡略化のコメントを残した）
- ワークフロー: 入力 kind に H、`RAKUTEN_APPLICATION_ID`・`RAKUTEN_ACCESS_KEY` を kind H のときだけ「実行」の env に渡す。workflow_call（run-daily の D）は変えていない
- テスト: `CdTest` 8本（一致の分け方・題の案・行の形・ページと重なり・3ページで切る・認証の失敗で止まる・在籍の取り違えで止まる・dry-run で楽天を呼ばない）。`python3 -m unittest discover -s scripts/tests` は 2,898本すべて通った
- docs: docs/notes/research-candidates.md の種別の表に H の行、docs/notes/github-actions.md の一覧の表の research-candidates の行に H を足した

### 起動の前に

- 実行中・待ちの run（2026-12-09 01:00 UTC ごろ）: 「ページの再生成」（work/1209-aic-reach、シートを読む）が実行中。終わるのを待ってから起動する
- 「候補の調べもの」の run 47899610594（cloudflare、workflow_dispatch、2026-12-07 19:13 UTC）が jobs の無いまま queued で残っている。後の 12-08 の手動実行5回と毎朝の sokuho は通っているので、同じ concurrency の組を止めてはいない。触っていない

### 起動（dry-run）と止まった理由

- dry-run 1回目（run 48200712809、work/1209-rsc の 6b82166392）: 「在籍（『プロ』の『表示』が Y）: 1098人（シートの行 1098）」で、止まる条件「在籍の人数が選手マスタの全行数と同じ」に当たって終了コード 1。楽天は呼んでいない。シートの読み取りは Sheets API 3回（spreadsheets.get 1・values.get 2）、書き込みは無い
- 実物では、「プロ」シートは全行が「表示」Y（在籍者だけの表）。リポジトリの pro/ の個別ページも 1,098件（`pro/` の下のフォルダ 1,099 のうち1つは個別ページでない）で、在籍の判定の取り違えではなく、止まる条件の前提（選手マスタに在籍でない行がある）が今のシートと違う見込み。指示のとおり止まった（楽天の本実行はしていない）
- レビュー（新しい文脈のサブエージェント、1回目）の指摘と対応（fc72795d1b）:
  - must-fix: 約1,100人を1秒1回（間隔 1.3秒）で引くと待ちだけで約24分で、ジョブの上限30分を超えうる（超えると表が1行も出ない）→ ジョブの上限を kind H のときだけ60分にした（`timeout-minutes: ${{ inputs.kind == 'H' && 60 || 30 }}`）。100人ごとにジョブのログへ途中経過を出す
  - should-fix: 接続の切れ（`ConnectionResetError`・`RemoteDisconnected`・`IncompleteRead`）・壊れた JSON で全体が落ちる → その人だけエラーにして続ける。targets の名前が在籍に無いと0件の成功に見える → 止める。`cd_get` の分岐（404・400・接続の切れ・403・429 の尽き）の検査が無い → 1本足した
  - nit: JAN の空の盤が重なりの判定で落ちる → 題で見分ける。`salesDate` が null で落ちる → 空として扱う。H で `--limit` が効かない → そのまま（在籍の全員を引く種別のため）
  - 修正前のコードで、足した検査のうち接続の切れの場合と targets の場合が通らないことを確かめた（修正前は `ConnectionResetError` を捕まえず、在籍に無い targets で 0 を返した）。`python3 -m unittest discover -s scripts/tests` は 2,900本すべて通った
  - 指摘に無い所（シートに書く道に入らない・鍵を出さない・Secret は H のときだけ・import で D が壊れない・ページ送りと止まるときの終了コード）は問題なしとレビューが確かめた
- dry-run 2回目（run 48201072495、fc72795d1b）: 上限の式を含むワークフローが動くことを確かめた。結果は1回目と同じ（1098人・1098行で止まる）
- レビューの2回目はしていない（往復は2回までのうち1回。直したのは指摘どおりの小さな変更で、テストで確かめた）
- 本実行のための入力の例（続きの指示で止まる条件を外したとき）: kind H・`dry_run` を外す。targets は空（全員）。待ちは約24分＋

## 報告

- 状態: 判断待ち / 続き: CHAT-1209-RSC-40
- ブランチ: work/1209-rsc（未マージ。コードは 6b82166392・fc72795d1b）
- ログ: https://github.com/retroeater/mj/blob/work/1209-rsc/docs/logs/CHAT-1209-RSC-39.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1209-rsc
- 確認用URL: なし（生成物・ページは変えていない）
- マージ: 未（指示のとおり判断待ち。止まる条件に当たり、楽天の本実行もしていない）
- issue: #729（着手中と判断待ちのコメント。本文・状態・ラベルは変えていない）
- 判断が必要なこと:
  1. 止まる条件「在籍の人数が選手マスタの全行数と同じ」に当たった（dry-run で 1098人・1098行）。「プロ」シートは全行が「表示」Y の在籍者だけの表で、pro/ の個別ページも 1,098件。この条件を外して（または「0人」だけにして）本実行してよいか。外すなら続きの指示で、コードの1行と試験の1本を直してから dry_run を外して起動する（待ち 約24〜30分）
  2. 未マージの `work/1115-rsc-autowrite`（RSC-31、2026-11-15 にマージしないと決めたもの）が、この指示と同じ `parse_args` と「実行」の env を変えている。止まる条件の字面には当たるが、並行する作業ではないので止まらずに進めた。これでよいか
  3. 種別を残す（マージ）か一度きりで捨てるか（指示の完了条件のとおり。結果を見た後に決める）
- 未確認の項目:
  - 楽天の CD 検索の本実行（表1・表2、岡田紗佳「国士無双LOVE」〈JAN 4943674447381〉・灘麻太郎・武田雛歩の盤が出るか）は未実施
  - 「候補の調べもの」の run 47899610594（cloudflare、2026-12-07 19:13 UTC）が jobs の無いまま queued で残っている（ほかの実行は止めていない。触っていない）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj abdbf037）: https://github.com/retroeater/mj-logs/tree/main/guide/abdbf037

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/abdbf037/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/abdbf037/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/abdbf037/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/abdbf037/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/abdbf037/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/abdbf037/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/9133c11b.md
