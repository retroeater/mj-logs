# CHAT-1203-PRP-49

- 着手日時: 2026-12-03
- 対象issue: #641・#646・#219・#494・#257・#276・#236・#695・#696
- ブランチ: work/1101-prp-pub
- 着手時HEAD: 2a08c0b83

## 指示

【Claude作成】Claude Code 向け指示：PRP-48 の仮置きへの平野さんの回答を、公開のブランチに入れる（プレビューまで）
Chat-Ref: CHAT-1203-PRP-49
マージ: 判断待ちで止まる
貼る時機: いつでも（CHAT-1203-PRP-48 は判断待ちで止まっている）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → 下の「作業ブランチ」の行 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ（下の行のブランチ）への push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。未マージの work/1101-prp-pub を続けて使う（このブランチのマージが pro/ の公開のため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。取り込みで生成物でない文書が衝突したとき、両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解いてよい（解いた後の該当箇所をログに引用する）。それ以外の衝突は解かずに止まる。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1203-PRP-48 の `## 報告` の仮置き・食い違い・範囲の外の変更に、平野さんが1件ずつ答えた。その答えを公開のブランチに入れ、プレビューで見られるところまで進める。カード・行の全面統一（#696）と放送対局の日付（#695）の pro/ 側は、この指示に入れない（別の指示で出す）。

### 決定（2026-12-03、平野さん）
PRP-48 の仮置きへの回答
- 11番（note・YouTube の ID の処理の共通化）は取り下げる。PRP-41（cf6f3f215）で対象の処理が無くなったため
- 末尾「/」の無い個別ページの URL の 301 は、`_redirects` でなく Worker で返す（PRP-48 が `_redirects` に書いた 1,098行は外す）。P1（転送の Worker）が入るまでの間は 404 のままでよい
- 説明文の獲得タイトルは、新しい順に3件まで＋「ほかN件」（仮置きのまま）
- 役職は「プロ」と同じブックのシート「役職」に置く。列は「登録名」「役職」の2つだけ（所属の列は作らない。所属は役職の欄に書く。例「関西本部 本部長」）。1人が複数の役職を持つときは行を分ける。シートは平野さんが作る
- 楽天の書籍データを定期的に取り直す仕組みを、公開の前に入れる（2026-12-22 以降も表紙・楽天へのリンクを出し続ける）
- 書籍のシートの著者の列は「著者等」のまま。books/ は再開のときに「著者等」に合わせる（#646 に書き足す）
- 画像のリンク切れの反映（#257）の設定は仮置きのまま
- 指示の範囲の外の3つ（`run-daily.yml` の images の権限・`check_unused_names.py` の1行・`docs/new-page-checklist.md`）は受け入れる。`run-daily.yml` の書き込みの権限が検知の job だけに絞られているかは、公開のマージのレビューで確かめる
- `fetch-gsc.yml`・`update-live-channel.yml` の #668 と同じ形は、PRP では直さない（SEC に伝言済み）
- #219 の要件6: 個別ページのタイトル戦の欄は今のまま（決勝進出は年表と title/ で見る）
- 予定の .ics: リンクは `webcal://` にし、横に「URL をコピー」（https の URL）を置く。予定の無い選手にも入口を出す（文言は「出演の予定をカレンダーで受け取る」のように、今は空でも意味が通る形）
- 「きょう」・絞り込みの B 案・年表の節目・書籍の面の置き場所・「最近見た選手」のチップ・検索欄の候補（名前だけ）は仮置きのまま
- 個別ページの「ランキング」の面はやめ、成績の各大会の行に「順位を見る」のリンクとして入れる。最強戦の行にも付ける。今リーグに居ない鳳凰戦・女流桜花の経験者にも成績の行を出す（仮置きのまま）
- 比較ページ（pro/compare/）の「獲得タイトル」の行は削除する。ほかの行と強調は仮置きのまま
- 「最近見た選手」の localStorage のキーは、ページごと・大会ごとに分け、名前を `mj:recent-players:<ページの slug>` にそろえる。鳳凰戦は `mj:recent-players` → `mj:recent-players:houou`（一度だけの引っ越し付き）、pro/ は `mj:recent-players:pro`。`assets/league.js` の既定のキーを無くし、どのページも設定でキーを渡す（TTL に伝言済み。title/ は `mj:recent-players:title`）
- 12番（#695）: 案 D（並びは最後の動画の日付の順、日付は最初と最後の両方）。3か所（live/ のトップ・live/ の「他の対局」・pro/ の「放送対局」）をそろえる（LVP に伝言済み。live/ は CHAT-1203-LVP-75）
- 7番（#696）: 案1（行を基準に、写真の大きさ・押した先・代わりの画像まで全ページでそろえる）。押した先の規則は「連盟プロは pro/ の個別ページ → 個別ページの無い人はその大会の個人成績のページ（写真が出ているページの大会）→ どちらも無ければ X → X も無ければリンクなし」。公開の前に PRP が全部のページに当てる

これまでの判断待ちへの回答
- CHAT-1201-PRP-44（Safari の固定ヘッダ）: ステータスバーの透けと、行が通るときの二重線は、どちらも受け入れる（直さない）（2026-12-01）
- CHAT-1202-PRP-46: 同姓同名の添え書きは「同じ名前の山口哲也（17期）さんの記録は、鳳凰戦にあります。」の言い方でよい（2026-12-02）

### 前提（チャット側。平野さんの決定ではない）
- 決定のうち PRP-48 の「決定」節と重なるものは、`docs/decisions/pros.md` には PRP-48 の決定を置き換える形で書く（「→ 置き換え」の印）
- この指示に入れないもの: #696 の全面統一（別の指示で、先に各系列への伝言を出してから）・#695 の pro/ 側（LVP-75 が cloudflare に入り、日付の幅の書き方の関数が使えるようになってから。同じ処理を2か所に書かない）
- 301 の Worker: どの Worker で返すか（P1 の転送の Worker `mj-pros-redirect` か、ほかか）を案として出し、仮置きで作る。新しい Worker を足すことになるなら作らずに止まり、案だけ報告する（新しい依存）。`/pro/search.json` などのファイルに当てないこと、`/pro/compare`（「/」なし）も対象にするかは Code の案で
- 楽天の取り直し: 前に楽天からデータを取ったスクリプト・キー（Secret）があるか、楽天の API の規約が求める取り直しの間隔、毎朝の運行のどこに入れるかを先に確かめる。**新しいワークフローを足す・Secret を足す必要があるなら、作らずに止まり、案（どこに何を足すか）を報告する**（CLAUDE.md「コード規約」。判断は平野さん）。既存のワークフローの1段として足せるならそれでよい
- 鳳凰戦のキーの引っ越し: 新しいキーが空で古いキーに履歴があれば、新しいキーへ移して古いキーを消す。検査を1本残す（`node --test` の置き場所が無ければ、ブラウザで確かめた手順をログに書く）。`league.js` は houou/・ouka/・jwrc/・wrcr/ が使う共通の部品なので、全ページを作り直して差分を確かめる（見た目は変わらないこと）
- 試しのブランチを作るときは、このログ（`docs/logs/CHAT-1203-PRP-49.md`）を含まない形で分ける（同じログが複数のブランチにあると mj-logs の写しが古い版で上書きされる。BIL が直すまで）
- 見た目の確かめ: 「きょう」・絞り込みのシート・比較ページ・個別ページの成績の行を、390px と 1280px、明暗の両方でスクリーンショットに撮り、作業ブランチの `docs/logs/CHAT-1203-PRP-49/` に置く（公開されない）。.ics の `webcal://` と「URL をコピー」は、Chromium で押したときの動き（開く URL・クリップボードの中身）までを確かめ、iPhone・Android の実機は「未確認の項目」に回す
- 平野さんの手作業（シート「役職」を作る）が済むまでは、役職は誰にも出ない。生成はシートが無い・空でも止まらないこと（PRP-48 のまま）

## 手順
1. 個別ページ（`generate_pro_pages.py`・`assets/pro.js`）: 「ランキング」の面をやめて成績の行に「順位を見る」（最強戦を含む。最強戦のランキングが `?name=` で選手の行を開けなければ先頭へのリンク）／.ics の入口を全員に・`webcal://`・「URL をコピー」／役職を2列のシートから読む
2. 比較ページ: 「獲得タイトル」の行を削除
3. 「最近見た選手」のキーの統一と鳳凰戦の引っ越し（`assets/league.js`・各ページの設定・pro/）。`docs/new-page-checklist.md`「localStorage の規約」に `mj:recent-players:<ページの slug>` の規則を書く（`mj:recent-pros` の記述は直す）
4. 301: `_redirects` の 1,098行を外し、Worker で返す（前提の止まる条件のとおり）。docs/notes/redirects.md を直す
5. 楽天の取り直しの仕組み（前提の止まる条件のとおり）
6. issue: #646 に「書籍のシートの著者の列は『著者等』のまま。books/ は再開のときに合わせる」「楽天の取り直しを公開の前に入れる」をコメント。#219 に要件6の扱い（今のまま）をコメント
7. 見た目の確かめ（前提のとおり）。全ページの作り直しの差分の確かめ
8. 新しい文脈のサブエージェントに差分をレビューさせる（docs/notes/self-review.md）

スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる。

## 止まる条件
- 前提（ファイル・関数・issue の状態）が実物と食い違い、どちらが正か判断が要る（その項目だけ止めて残りを進めてよい）
- 新しいワークフロー・Secret・Worker・パッケージが要る（その項目は作らずに案を報告し、残りを進める）
- 全ページの作り直しで、見込みに無いページ（pro/・共通の部品を使う houou/・ouka/・jwrc/・wrcr/ とその JSON の外）に差分が出た
- 生成の行数の止まる条件（docs/notes/static-generation.md「生成を止める条件の設計」）に当たった
- テスト（`python3 -m unittest discover -s scripts/tests`）が落ち、自分の変更で直せない
- サブエージェントのレビューが2回の往復で収まらない

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。「判断が必要なこと」に、仮置きの一覧（何を・どう置いたか・ほかの案・プレビューのどこで見られるか）、止めた項目の案、プレビューで平野さんが見るところ（ページと見どころの表）を書く
- マージは冒頭の「マージ:」の行のとおり（cloudflare へは入れない。公開のマージは別の指示）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1203-PRP-49.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 識別子確認: `CHAT-1203-PRP-49` のコミット・ログは全ブランチに無し（PRP はこのセッションで使用中の系列で、最初の指示ではない）
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）はすべてあり
- 0. 指示欄の末尾は指示文の最後の行と一致
- 作業ブランチ: ローカルの work/1101-prp-pub は origin と同じ 2a08c0b83。`origin/cloudflare` は祖先でない（3件先行）→ ログの push の後に merge で取り込む
- 取り込み（e26196318）: 衝突は4件。生成物の `title/pro-queen/15.html`・`houou/results/小笠原樹.json`・`pro/index.html` は cloudflare 側を採った（後で作業ブランチで生成し直す）。`sitemap-pages.xml`（cloudflare 側が `jpml_pros.html` の項の lastmod を更新、作業ブランチ側は項を外した）は、PRP-45 で平野さんが認めた解き方（作業ブランチ側を採る）と同じ型として作業ブランチ側を採った。衝突の印は0。解いた後の該当箇所: `<loc>https://ryoei.pro/</loc>` の後に `<lastmod>2026-11-01</lastmod>` で、`jpml_pros.html` の項は無い
- 手順4（301）: c3229e826 で `_redirects` の pro の区画（1,098行）と生成の処理・検査を外した（`_redirects` は cloudflare と同じ 165行に戻った）。abb0b3882 で転送の Worker `mj-pros-redirect` の `targetPath()` に `/pro/<slug>`（表の slug）と `/pro/compare` を「/」付きへ送る分岐を足した（クエリは残す。`/pro/search.json` など・知らない slug・「/」付きは素通し）。`node --test 'workers/pros-redirect/test/*.test.mjs'` 8件 OK。**ルート `ryoei.pro/pro/*` は足していない**（足すと pro/ の全要求が Worker を通り、Spend limits に達すると pro/ 全体が止まる。判断が必要なことに）
- 手順5（楽天の取り直し）: 前のスクリプト `scripts/fetch_rakuten_books.py` と `regenerate-page.yml` の段「楽天の書影を取得」（凍結で `if: false`）、Secret の名前 `RAKUTEN_APPLICATION_ID`・`RAKUTEN_ACCESS_KEY`（ワークフローが宣言。登録はセッションの API〈actions/secrets〉が 403 で見られない）がある。規約の保存は「その他の情報」3か月（docs/notes/books-freeze.md）。毎朝でなく週次の `all`（run-weekly → fetch-youtube → regenerate-page）の段を戻す形で足せたので作った（981189a34）。新しいワークフロー・Secret は足していない。スクリプトは books/ の `BOOK_HEADERS`（「著者」を含む）で読むと今のシート（「著者等」）で止まるので、ISBN13・タイトルだけを読むようにした。取得日 `fetched_on` を JSON に持たせ、中身が同じなら30日ごとにだけ書き直す（毎週のコミット＝本番反映を起こさない）。検査 `test_fetch_rakuten_books.py` 6件
- 手順6: #646（著者の列は「著者等」のまま・books/ は再開のときに合わせる・取り直しを入れた）と #219（要件6は今のまま）にコメント
- 手順1・2（サブエージェント）: cdd1f16db（「ランキング」の面をやめ、成績の各行の右に兄弟のリンク「順位を見る」。鳳凰戦・女流桜花・WRC・WRC-R は `/<大会>/ranking/total/?name=`、最強戦は `/saikyo/ranking/appearances/?name=`〈最強戦のランキングも league.js の `initRanking()` で `?name=` の行に印が付くことを確かめた〉）・89077cc45（全員に「出演の予定をカレンダーで受け取る」〈`webcal://ryoei.pro/pro/<slug>/plans.ics`〉と「URL をコピー」〈https の URL。写せないときは選んだ入力欄〉。予定の面の外に置き、過ぎた予定だけの面が隠れても残る）・1e03b4513（役職のシートを「登録名」「役職」の2列に。値が4種類のどれかで終わるかで判定）・03811bbe0（比較ページの「獲得タイトル」の行を削除）。Playwright（Chromium）で、リンクの href が `webcal://…`・押すと Chromium が webcal へのナビゲーションを要求してページは残る、「URL をコピー」でクリップボードが `https://ryoei.pro/pro/<slug>/plans.ics`、読み上げの文「カレンダーの URL をコピーしました」、JS なしではボタンが出ないことを確かめた
- 10412f448: pro/ の楽天の保存期限を、JSON の取得日 `fetched_on` の89日後（3か月の最も短い長さ）から決める。取得日の無い前の JSON は 2026-12-22 のまま
- 手順3（サブエージェント）: 30ef97e7e（`league.js` の既定のキーを無くし、キーが渡されないページでは記録も表示もしない。鳳凰戦は `recentKey: mj:recent-players:houou`・`recentFrom: mj:recent-players` を渡し、`moveRecent()` で新しいキーが無く古いキーに値があれば移して古いキーを消す。ouka・jwrc・wrcr は前から `mj:recent-players:<dir>`、saikyo は `mj:recent-players:saikyo` で変更なし。title/ は未実装。検査 `RecentKeyTest` 4件〈修正前の league.js では4件とも落ちる〉）・7a1b577a7（pro/ のキーを `mj:recent-players:pro` に。`docs/new-page-checklist.md` の localStorage の項目を規則 `mj:recent-players:<ページの slug>` に）
  - 引っ越しの確かめ（Playwright、houou/players/ の今の生成物に生成で増える `#league_contest` の1行を足した写し）: 古いキーに2人を入れて開く → 新しいキーへ移り古いキーは null、欄に2人／もう一度開いても変わらない／古いキーと新しいキーの両方に値 → どちらも変わらず欄は新しいキーの分／`?name=` で開く → 新しいキーに記録、古いキーはそのまま／ouka/players/ を開いても古いキーは消えない。JS のエラー0件
  - 生成で変わる見込み: houou/ の league.js を読む13ページに `<script type="application/json" id="league_contest">{"recentKey":…,"recentFrom":…}</script>` の1行。ouka/・jwrc/・wrcr/・pro/ は変わらない

### 全ページの作り直しとレビュー

- dry_run `all`・compare_ref `origin/cloudflare`（run 47028857454）: 新旧のコードで中身の違うファイルは 1,117件。pro/ 1,099・houou/ 13（`#league_contest` の1行、見込みどおり）のほかは `title/pro-queen/15.html`（取り込みの衝突で cloudflare 側を採ったもの）と `workers/ask/data-schedule.json`（この指示の前から公開のブランチにある fe8bd647c〈PRP-45、AI 検索の名簿を pro/search.json から作る〉による差。この指示の変更の外）。見込みの外の差分は無いと判断した。同じ実行で楽天の取得が「書籍」シートの行数（110行）が books/ の範囲（150〜300）に合わず止まった → ca54d7fee（取得は ISBN の空・重複だけを見る）。ログで楽天の Secret 2つが伏せ字で渡っていることも確かめた（登録済み）
- 1回目のレビュー（e26196318..a6c7eb32c、生成物とログを除く30ファイル）: 要修正2・提案4

| 指摘 | 扱い |
|---|---|
| 取得の検査が books/ の `check_rows()` で、2列のレコードでは「発売日」で KeyError | 直した（ca54d7fee。上の dry_run で別の理由〈行数〉でも止まっていた） |
| `update-sns-book.yml` の `all` でも取得の段が動き、楽天の Secret が無いので必ず失敗 | 直した（a2f61b6e9。帰り道の OGP 画像と同じく週次・直接の `all` だけ、check では動かさない） |
| houou/ の生成物が作業ブランチに無く、league.js だけ先に出ると最近見た選手が消える | 直した（下の作り直しで houou/ をコミット） |
| 未来の `fetched_on` を受け入れる | 直した（a2f61b6e9。取得の側は残さず、生成の側は期限を延ばさない） |
| コメント（rakuten_books.json は取得日時を持たない）が古い | 直した（a2f61b6e9） |
| `timeout-minutes: 20` に楽天の約4分が足される | 意図どおり（dry_run `all`＋新旧の比べで約5分、取得を含む dry_run `all` も20分に収まった） |

- dry_run `all`（run 47029839509）: 楽天の API が「HTTP 400」（シートの ISBN13 にハイフンが入るようになっていた）→ 8a80df9ac（`isbn_digits()` で数字だけにして取得と pro/ の照合に使う）
- dry_run `all`（run 47030463886）: success。楽天の取得「110件を照会」「書影あり 72冊 / 無し 38冊」、pro/ の「書籍の面のある在籍者: 34名・最大 14冊」。dry_run なので `data/rakuten_books.json` はコミットしていない（公開のマージの後の週次で取り直す）
- 作り直し（run 47031111296、`houou_pages title_pages pro_pages`）: Actions が 896115d37 をコミット。差分は houou/ 13ページ（`#league_contest`）と取り込みで採った `houou/results/小笠原樹.json`、pro/ 1,101ファイル、`title/pro-queen/15.html`（取り込み分）、`sitemap-pages.xml`（lastmod）。テストは全件 OK（`test_og_image` の既知の1件も消えた）

- 1回目の後の直し: a2f61b6e9・8a80df9ac（上の表）
- 2回目のレビュー（a6c7eb32c..HEAD、生成物とログを除く6ファイル）: 要修正なし。提案1件（`isbn_digits()` の X と13桁の検査）は直していない（判断が必要なことに）。「楽天の書影を取得」の if の真偽を経路ごとに確かめた（週次・直接の all は真、update-sns-book の all・ほかの workflow_call・push は偽）。`data/rakuten_books.json` の鍵と books/ のファイル名はすべて13桁の数字。テスト 2,583件 OK、`node --test` 8件 OK
- 見た目の確かめ（Playwright、ローカルの配信、外部の画像は手元の PNG）: 「きょう」（2026-12-08 に時計を合わせ、誕生日6名・放送1行）・絞り込みのシート（カテゴリの一覧・段位の値）・比較ページ（hisato.sasaki.22 と kazunori.takizawa.16）・個別ページの成績の行・.ics の入口を 390px・1280px × 明暗で24枚（`docs/logs/CHAT-1203-PRP-49/`）。`webcal://ryoei.pro/pro/hisato.sasaki.22/plans.ics` を押すと Chromium は webcal へのナビゲーションを要求して `net::ERR_ABORTED`、ページは残る。「URL をコピー」でクリップボードは `https://ryoei.pro/pro/hisato.sasaki.22/plans.ics`。JS のエラー0件、横のはみ出し無し
- プレビュー（896115d37 のビルド success）で、上の URL の応答と、成績の行の「順位を見る」・webcal の入口・houou/players/ の新しいキーの設定を確かめた
- docs/decisions/pros.md に 2026-12-03（CHAT-1203-PRP-49）の決定を足し、PRP-48 の「今回の公開に乗せる」の行に置き換えの印を付けた
- issue #494・#276・#236 に判断待ちのコメント

## 報告

- 状態: 判断待ち / 続き: CHAT-1203-PRP-50
- ブランチ: work/1101-prp-pub（指示どおり。試しのブランチは作っていない）
- ログ: https://github.com/retroeater/mj/blob/work/1101-prp-pub/docs/logs/CHAT-1203-PRP-49.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1101-prp-pub
- 確認用URL: プレビューあり（URL は最終報告）。896115d37 のビルドは success。確かめたページ: pro/・pro/hisato.sasaki.22/（「順位を見る」2行・`webcal://…/plans.ics`・「URL をコピー」）・pro/hisato.sasaki.22（末尾「/」なしは決定どおり 404）・pro/compare/・pro/hisato.sasaki.22/plans.ics（text/calendar）・houou/players/（`mj:recent-players:houou` の設定）。この版で見える印: 個別ページの成績の行の右に「順位を見る」があり、「ランキング」の面が無い
- マージ: 未（指示の「マージ: 判断待ちで止まる」のとおり）
- issue: #641・#646（コメント）・#219（コメント）・#494（コメント）・#276（コメント）・#236（コメント）・#257・#695・#696
- 判断が必要なこと:
  - **プレビューで見るところ**

    | ページ | 見どころ |
    |---|---|
    | pro/<slug>/ | 成績の各行の右の「順位を見る」（最強戦は出場数のランキング）、「出演の予定をカレンダーで受け取る」（webcal）と「URL をコピー」（予定の無い選手にも出る） |
    | pro/compare/?a=<slug>&b=<slug> | 「獲得タイトル」の行が無い |
    | houou/players/ | 最近見た選手が今までどおり出る（前のキーの履歴は初めて開いたときに新しいキーへ移る） |
    | pro/<slug>（末尾「/」なし） | 404（下の「止めた項目の案」） |

  - **止めた項目の案: 末尾「/」の無い URL の 301 の Worker のルート**: 決定どおり `_redirects` の 1,098行は外し、転送の Worker `mj-pros-redirect` に `/pro/<slug>`（表の slug）と `/pro/compare` を「/」付きへ送る分岐を入れた（abb0b3882、検査あり）。ただし **ルート `ryoei.pro/pro/*` は足していない**。足すと pro/ のすべての要求（個別ページ・JSON・.ics）がこの Worker を通ってサイトへ渡され、Workers の要求の数が増え、Spend limits に達すると pro/ 全体が止まる（今は jpml_pros.html だけ）。案: (a) ルート `ryoei.pro/pro/*` を足す（上のリスクを受け入れる）、(b) 404 のまま（公開の後にアクセスの記録を見て決める）、(c) サイトの Worker `mj` に Worker のコードを足して `run_worker_first` で `/pro/*` の「/」なしだけを拾う（新しい Worker のコードになる。2026-11-01 の調べでは静的アセットに当たらない要求すべてで Worker が動く）。どれにするか
  - **仮置きの一覧**
    - 仮置き: 「順位を見る」は成績の行の右に縦の線で分けた小さな紺のリンク。最強戦は出場数の部門（`/saikyo/ranking/appearances/?name=`）。ランキングの表に居ない選手は押しても印の無い表が開く。ほかの案: 行の下の2段目・表に居る選手にだけ出す（pro/<slug>/ の成績の面）
    - 仮置き: .ics の入口は、今後の予定の面があればその直後、無ければ「ほかの選手と比べる」と成績の間の独立の1行。写せたらボタンの字を2秒「コピーしました」。写せないときは選んだ入力欄。390px で文言が2行に折り返す（pro/<slug>/）
    - 仮置き: 役職は値が4種類のどれかで終わるかで判定（「副支部長」「副本部長」は外す。「関西本部本部長」のように空白なしでも出る）
    - 仮置き: 最近見た選手のキーが渡されないページでは欄そのものを出さない（今はすべての大会が渡しているので画面は変わらない）。pro/ のプレビューで溜まった `mj:recent-pros` は使わずに残る
    - 仮置き: 楽天の取り直しは毎朝でなく週次の `all`（run-weekly → fetch-youtube → regenerate-page。保存の規定3か月に対して週1）。取得日 `fetched_on` は中身が同じなら30日ごとにだけ書き直し、pro/ はその89日後から使わない（週次が止まれば期限が来て表紙・楽天へのリンクが消える）
  - **楽天の取り直しで分かったこと**: 新しいワークフロー・Secret は要らなかった（凍結で止めていた段を戻し、登録済みの Secret 2つを渡した。ログで伏せ字で渡っていることを確かめた）。シートの ISBN13 にハイフンが入るようになり、行数が110行（books/ の範囲 150〜300 の外）になっていたので、取得と pro/ の照合は数字だけの ISBN で行う。**books/ の HTML に焼き込んだ書影・リンクは 2026-09-22 の取得のまま**で、2026-12-22 を過ぎても残る（books/ は凍結中。作り直すか外すかは別に決める。#646 に書いた）。`scripts/sync_books_calendar.py` も今のシート（ハイフン・110行）では動かない（ワークフローからは呼ばれていない）
  - **取り込みの衝突の解き方**: `sitemap-pages.xml`（cloudflare 側が `jpml_pros.html` の lastmod を更新、作業ブランチ側は項を外した）は、PRP-45 で平野さんが認めた解き方と同じ型として作業ブランチ側を採った。これでよいか
  - **2回目のレビューの提案（直していない）**: `isbn_digits()` が X を残し、取得の前の検査が13桁かを見ていない。13桁でない値があると楽天の API が 400 を返して、その回の取得が途中で止まる（週次の失敗の通知で分かる）。直すなら `\d{13}` の検査を足す（直すとレビュー未済の変更になるので、この指示では入れていない）
  - **#695 の pro/ 側と #696 の全面統一**: 指示どおりこの指示に入れていない（別の指示）
  - **`workers/ask/data-schedule.json` の新旧の差**: 全ページの比べで出たが、この指示の前から公開のブランチにある fe8bd647c（PRP-45）によるもので、この指示の変更の外と判断した
- 未確認の項目:
  - iPhone・Android の実機で `webcal://` を押したときの動き（Chromium では webcal へのナビゲーションを要求してページは残る。「URL をコピー」はクリップボードに https の URL が入る）
  - 週次の楽天の取り直しの本番での初回（公開のマージの後の最初の月曜 03:00 JST の run-weekly）で、`data/rakuten_books.json` に `fetched_on` が入りコミットされること
  - 鳳凰戦の最近見た選手の引っ越しの本番での動き（公開のマージの後、houou/players/ を初めて開いたとき）
  - 本番の .ics の Content-Type（プレビューは text/calendar）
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
