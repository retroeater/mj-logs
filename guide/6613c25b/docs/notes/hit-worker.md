# 自ドメインの計測（Worker mj-hit、#550）

改善案の効果を「変える前と後」で比べるための、自ドメインだけの軽い計測。外部ドメインは足さない（CSP は今の `connect-src 'self'` のまま）。
決定は `docs/decisions/cloudflare.md`「2026-12-15（CHAT-1215-ANL-01）」「2026-12-15（CHAT-1215-ANL-02）」「2026-12-17（CHAT-1217-ANL-05）」。AI 検索の送信は数えない（D1 `mj-ask` の記録を使う、`docs/notes/ask-worker.md`）。
cloudflare へのマージは CHAT-1218-ANL-06（結果は同じ指示のログ）。平野さんの手作業は H5（2026-12-19）・H6 の6（2026-12-20）まで済み、本番では 2026-12-20 から数えている（下の「平野さんの手作業」「プレビューと本番での確かめ」）。残りは月次の集計の有効化（`ENABLED`）と施策の公開日の一覧（下の「残りの予定」）。

## 構成

| ファイル | 役割 |
|---|---|
| `assets/hit.js` | 送信の部品。生成するページはすべて `<head>` で読む（`scripts/lib/page.py` の `HEAD_TEMPLATE`。辞書・牌効率・良栄の成績を含む）。読まないのは `404.html` と手書きの /start/（未公開。生成の対象外。#771 の公開か計測のマージの遅い方で1行足す、2026-12-16 の決定） |
| `workers/hit/wrangler.jsonc` | Worker `mj-hit` の設定（ルート `ryoei.pro/hit`、D1 `mj-hit`、vars）。cron・Secret は持たない |
| `workers/hit/src/hit.mjs` | 受け口 POST `/hit`（値の一覧・検査・D1 への書き込み） |
| `workers/hit/schema.sql` | D1 の表（H2 で D1 の Console に貼る） |
| `workers/hit/test/` | `node --test 'workers/hit/test/*.test.mjs'`。D1 は `fake-d1.mjs`（`workers/ask/test/fake-d1.mjs` と同じ形）。`names.test.mjs` が受け口の一覧と送る側（`assets/hit.js`・`assets/nav.js`・`index.html` の面）、クローラーの語と `scripts/fetch_redirect_counts.py` を比べる |
| `scripts/tests/js/hit.test.js` | 送信の部品の区分・名前の決め方と、ほかのページの JS と最上位の名前がぶつからないこと |
| `scripts/fetch_hit_counts.py`・`.github/workflows/fetch-hit-counts.yml` | 月次の集計（下の「月次の集計」）。テストは `scripts/tests/test_fetch_hit_counts.py`（D1 の応答は作り物） |

ページを配るサイトの Worker `mj` は変えない。`mj-hit` は送信の受け口のパス1つだけのルートで動くので、#19 で見送った形（本番の経路に Worker を挟み `run_worker_first` で `_headers`・`_redirects` が効かなくなる）には当たらない。

## 数えるもの

送る値は名前・ページの系統・画面幅の区分と、来訪だけは再訪・★の有無・ホーム画面から開いたかの区分。端末や個人を見分ける ID は持たない・送らない。Worker は IP・UA・リファラを読まず書かない。
1件ずつの記録は持たず、日ごとの件数（`daily_counts`）だけを残す（2026-12-16 の決定）。Workers Logs の呼び出しのログ（要求のヘッダを含み、`cf-connecting-ip` などの IP が残りうる。公式の Workers Logs のページ）は `wrangler.jsonc` で切る（`observability.logs.invocation_logs: false`）

| 名前 | いつ送るか |
|---|---|
| `visit` | 1端末で1日（日本時間）1回。その日に初めて開いた生成ページの `load` で送る。再訪・★の有無・ホーム画面から開いたかの区分を付ける |
| `top-open` | トップ（`index.html`）を開いたとき。1端末で1日1回（2026-12-16 の決定。面のクリックの分母） |
| `top-<面>` | トップの面（`<nav aria-labelledby="top_<面>">`: news・favorites・quiz・dojo・books・episodes・articles・onthisday。誕生日の面〈birthdays〉は 2026-12-19 にやめ、数えた件数は D1 に残る）の中のリンクを押したとき（中ボタンで新しいタブに開いたときも。長押しのメニューから開いたときは数えない） |
| `top-<面>-more` | 同じ面の「もっと見る」（`[data-top-more]`）を押したとき |
| `quiz-hit-prev-yes`・`quiz-hit-prev-no`・`quiz-miss-prev-yes`・`quiz-miss-prev-no` | 今日の問いを答え終えたとき（/quiz/ か今日の日ごとのページで）（当てた・5回とも外れた）。`prev` は前の日（日本時間）の問いも答え終えていたか（localStorage `mj:quiz-days` を読むだけ）。答え終えた後は答えられないので1端末1日1回（2つのタブで同じ日を答え終えると2回。`assets/quiz.js` の `簡略化:`）。どの選手か・何個目のヒントで当てたかは送らない（2026-12-19 の決定32）。`assets/quiz.js` が保存に書けたときだけ `document` に `mj:quiz-answered`〈`detail` は `{hit, prev}`〉を出し、`assets/hit.js` が受けて送る。過去の日のページで答えたときは送らない |
| `fav` | pro/ の個別ページの ☆ を押して★にしたとき（押す前の `aria-pressed` が `false`。外すときは数えない） |
| `cal-app`・`cal-google`・`cal-copy` | カレンダーのシート（pro/ の個別ページの予定・calendar/ の各行。`.mj-pro-ics-menu`）の「カレンダーのアプリ」（`webcal:`）・「Google カレンダー」・「URL をコピー」（`[data-ics-copy]`）を押したとき |
| `cal-prompt` | pro/ の個別ページで ☆ を足した直後の帯（`.mj-pro-ics-prompt-open`、CHAT-1215-PRP-184）を押したとき（帯の ✕ は数えない、2026-12-19 の決定） |
| `cal-prompt-app`・`cal-prompt-google`・`cal-prompt-copy` | 帯から開いたシートで上の3つを押したとき（`cal-*` には入れない。登録の合計は両方の和。帯から開いたかは、シートを開くボタン〈`aria-haspopup="dialog"`〉を押したときに `assets/hit.js` の `sheetFromPrompt()` が決める） |

- ページの JS（`assets/top.js`・`pro.js`・`calendar.js`）は変えず、`assets/hit.js` が `document` の `click` を capture で先に拾う（★の押す前の状態を読むため）。面・ボタンの部品の印（上の属性・class）を変えると数えなくなる
- ページの系統は `assets/nav.js` の `askSection()`（AI 検索の `section` と同じ値）。`navbar.js` が読む `nav.js` を読み終えた後（`load`）に決める。読めなければ空
- 画面幅は `window.innerWidth`（CSS の px）を区分にする: `0-359`・`360-374`・`375-389`・`390-429`・`430-480`・`481-767`・`768-1199`・`1200-`。
  360px は最小の画面幅（`docs/notes/design.md`「3. 文字・寸法」）、375px は前の最小、480px・1200px は `style.css` の区切り。#550 の「375px 未満がどれくらいあるか」は `0-359` と `360-374` の和で読む。文字の拡大は分からない
- 再訪の区分: 前回の来訪日（日本時間の日付）を localStorage `mj:last-visit` に持ち、`first`・`d7`（7日以内）・`d30`（30日以内）・`older`（それ以上）だけを送る。
  `first` は文書と月次のコメントで「**初回、または保存が消えた端末**」と書く（2026-12-16 の決定）: 前回の来訪日を持たない（読めない値を含む）端末で、初めての端末と、保存が消えた端末を見分けられない。
  保存を消した端末・プライベートモード（閉じると消える）のほか、Safari はサイトを7日使わないと localStorage を消すことがあるため、iPhone の8日以上空いた再訪は `older` ではなく `first` に入りうる（`d7` は影響を受けにくい）。
  保存が使えない端末（読み書きが例外）は来訪を送らない（読み込みのたびに初回と数えてしまうため）。クリックは送る
- ★の有無の区分（2026-12-15 の決定。主な指標「7日以内の再訪」を★の登録者とそれ以外で分けて見るため）: localStorage `mj:favorites`（書くのは pro/ の個別ページの ☆〈`assets/pro.js`〉と /start/〈`start/start.js`〉。どちらも同じキー）を読むだけで、
  `slug` のある項目が1件以上なら `yes`、キーが無い・空の配列・`slug` のある項目が無ければ `no`、JSON が壊れている・配列でなければ `unknown`。どの選手かは送らない。
  壊れた値を `no` に混ぜないのは、★の登録者の再訪が少なく見えないようにするため（ページの JS は壊れた値を空として扱い、次の ☆ で書き直す）。保存が使えない端末は上のとおり来訪そのものを送らない。
  値はその日に最初に開いたページの `load` の時点のもの（初回の来訪の日に★を登録した人は、その日は `first`・`no` で数え、次の来訪から `yes`）
- ホーム画面から開いたか（2026-12-17 の決定）: `matchMedia('(display-mode: standalone)')` が合うか、iOS の `navigator.standalone` が真なら `yes`、ほかは `no`（読めないときも `no`）
- `top-open` の1日1回: 前回トップを開いた日（日本時間の `YYYY-MM-DD`）を localStorage `mj:last-top` に持ち、今日と同じなら送らない。保存に書けなければ送らない（開くたびに数えないため）。
  キーは日付の文字列1つだけで、ほかには使わない（`docs/new-page-checklist.md` の保存の一覧に載せた）
- 送らない端末: 自動の閲覧（`navigator.webdriver` が真。Playwright など）と、UA がクローラーらしい端末（2026-12-16 の決定。UA が空か、`assets/hit.js` の `CRAWLER_UA` の語を含む。
  語は `scripts/fetch_redirect_counts.py` の `BOT_UA_PATTERNS` と同じで、`names.test.mjs` が比べる。判定は端末の中だけで、UA は送らず残さない）。JS を動かすクローラーで UA に語を含まないものは、描画のたびに `visit`（`first`）を送りうる
- 送信は `navigator.sendBeacon`（無ければ `fetch` の `keepalive`）で同じドメインの `/hit` へ。本文は JSON を `text/plain` で送る。失敗はページに影響させず、応答も見ない

## 名前の足し方

改善案の効果を見るために名前を足すとき（`docs/new-page-checklist.md` の「効果を何で見るか」）は、次をそろえる。どれかが欠けると受け口が 400 を返して数えない（`names.test.mjs` が落ちる）。

1. `workers/hit/src/hit.mjs` の `NAMES` に足す（トップの面なら `TOP_FACES`。系統が新しいなら `SECTIONS`）
2. `assets/hit.js` で送る（クリックなら `clickName()` に部品の印〈属性・class〉を足す。ページの JS は変えない）
3. `workers/hit/test/names.test.mjs` の比べ方で拾えない名前（`clickName()` の外で送る名前など）は、比べる検査を足す。`scripts/tests/js/hit.test.js` に決め方の検査を足す
4. /about/ の「アクセスの計測」（`scripts/generate_about_page.py`）の文で読めるかを見る（「どの欄・ボタンが押されたか」に入る押す数なら直さない。新しい種類の値〈端末の状態など〉を送るなら文を直し、決定に残す）
5. 月次のコメントに出すなら `scripts/fetch_hit_counts.py` の `summarize`・`comment_text` に足す（CSV には足さなくても全部の名前が入る）

Worker（`workers/hit/`）と送信の部品は別々にデプロイされる（Worker は Workers Builds の `mj-hit`、部品はサイトの再生成）。受け口に先に入れる（同じマージなら差は数分で、その間の新しい名前は 400 で捨てられる）。

## 受け口（POST /hit）

1. `Origin` が `ALLOWED_ORIGIN`（`https://ryoei.pro`）でなければ 403（何も書かない）
2. 本文が 256 字（`BODY_MAX`）を超えれば 413。本文は読みながらバイトを数え、768 バイト（`BODY_BYTES_MAX`。256字は UTF-8 で最大 768 バイト）を超えたところで残りを読まずに 413 にする（`Content-Length` は見ない）。JSON でない・一覧に無い値（名前・系統・画面幅・再訪・★の有無・ホーム画面の区分。再訪・★・ホーム画面の区分は `visit` だけで、`visit` には3つとも要る）なら 400（数えない）。一覧は `src/hit.mjs`
3. D1 か `DAILY_LIMIT` が無ければ 503
4. 1日（JST）の全体の件数（`day_totals.n`）が `DAILY_LIMIT`（20000）に達していれば、捨てた数（`day_totals.dropped`）だけ1つ足して 204
5. 1回の batch で、全体の件数と日ごとの件数（`daily_counts`: 日・系統・名前・画面幅・再訪・★・ホーム画面ごと）を1つ足し、204。D1 の失敗は 503
- POST 以外は 405（`Allow: POST`）。応答はどれも本文なしで `cache-control: no-store`・nosniff
- IP ごとの上限は設けない（IP を元に戻せない形でも扱わないため）。上限で止まるのは保存の量（`daily_counts`）で、超えた後も要求ごとに D1 の読み1回・書き込み1行（`dropped`）と Worker の要求が続く。
  `Origin` は偽装できるので、1つの送り元が上限を埋めると、その日の正規の来訪者の件数は捨てられる（月次のコメントの `dropped` で気づく）。防ぐなら `mj-ask` と同じ IP ごとの上限（元に戻せない値・翌日以降に消す）を足す

## 月次の集計

`.github/workflows/fetch-hit-counts.yml`（毎月1日に `run-monthly.yml` のジョブ `hits` から、`fetch-redirect-counts` の後。手動実行は入力 `dry_run` 既定真・`month`）が、`scripts/fetch_hit_counts.py` で D1 の API（`POST /accounts/{account_id}/d1/database/{database_id}/query`。D1 Read で呼べる）を呼び、
前月分（JST の暦日）の `daily_counts` と `day_totals.dropped` を `docs/hit-counts/<YYYY-MM>.csv`（列: day・section・name・width・visit・star・home・n。捨てた件数は name が `dropped` の行。公開しない〈`.assetsignore` の `docs`〉）にコミットし、
常設 issue #304（月次運用チェック）にコメントする（2026-12-16 の決定。#304 の本文・項目・ラベルは変えない）。Worker は集計しない。

- コメントの数字（前の月の CSV があれば前月との差つき）: 来訪の数・**7日以内の再訪の割合**（主な指標）・初回、または保存が消えた端末の割合・★の有無ごとの7日以内の再訪の割合・ホーム画面から開いた割合・トップを開いた数・★の登録・カレンダー登録の3つ・今日の一問（答えた数・当てた割合・前の日も答えた割合〈どちらも答えた数のうち〉・トップのカードを押した `top-quiz`、2026-12-20 の決定38）・上限で捨てた件数・画面幅の分布（`0-359`・`360-374` で 375px 未満を読む）・トップの面ごとの「押した数 ÷ トップを開いた数」
- 来訪の数は Web Analytics の訪問と同じではない（1端末1日1回・自動の閲覧・クローラーらしい UA・保存の使えない端末を除く）
- 有効化: ファイル冒頭の `ENABLED` が `'true'` でないあいだは予約実行も dry-run。リポジトリの変数 `CF_ACCOUNT_ID`・`HIT_D1_ID` が無ければ API を呼ばず、対象の月だけ出す（Secret も確かめない。D1・トークンを作る前の予約の起動を失敗にしない）。
  H6 の後、`cloudflare` での手動実行（dry-run）で API が通ることを確かめてから `'true'` にする
- 新しいワークフローは既定のブランチに入るまで手動実行できない（`.claude/rules/workflows.md`）。`cloudflare` での手動実行（dry-run）は 2026-12-20 に通った（H6 の6）
- 毎月のコメントは、#304 の (17) で、付いたか・`dropped` が 0 か・7日以内の再訪の割合を見る（2026-12-20 の決定。当たれば ANL の系列へ伝言）

### 残りの予定

決定は `docs/decisions/cloudflare.md`「2026-12-20（CHAT-1220-ANL-08）」（実装はまだ）。

1. 2026-12-27 ごろ: `cloudflare` で `month=2026-12`・dry_run のまま手動実行し、行のある月を読めることを確かめる
2. その後の ANL の指示（年内）: `ENABLED` を `'true'` にする。施策の公開日の一覧を実装する（`scripts/fetch_hit_counts.py` の定数〈公開日・施策の名前・関係する計測の名前〉と `comment_text()`、docs/new-page-checklist.md「効果を何で見るか」の行に公開日をここへ足す旨を書き添える）。以後、施策を公開する指示でこの定数に1行足す
3. 2027-01-01 02:00（JST）の run-monthly: 最初のコメント（2026-12 分。Worker ができた 2026-12-19 からの一部の月）

- 未確認（1 の手動実行で分かる見込み）: D1 Read のトークンで行のある月を読めるか／2026-12-21 以降も記録が続いているか
- #550 を閉じる時機は未決定（チャット側の案は、最初の月次のコメントが出た後に閉じ、以後は #304 で見る）

## 費用と量

アカウントは Workers Paid。D1 の書き込みは1件につきおよそ4行（全体の件数・日ごとの件数の2行と、`daily_counts` の主キーの索引の更新）。上限 20000 件の日が30日続いても月 240万行ほどで、月の含まれる量（5,000万行。2026-12-15 にチャット側が料金の文書で確かめた）に収まる。
`daily_counts` の行の数は日ごとの値の組の数で、期限を決めずに残す。

## プレビューと本番での確かめ

- work/ ブランチのプレビュー（`*.workers.dev`）のページも `/hit` へ送るが、ルートは `ryoei.pro/hit` だけなので `mj-hit` には届かない（プレビューのサイトの Worker が答える。送ったことはブラウザの開発者ツールの Network で見る）。
  プレビューのドメインから本番の `https://ryoei.pro/hit` へ送ると `Origin` が合わず 403（`hit.test.mjs` で確かめる）。部品は同じドメインにしか送らないので、プレビューの来訪が本番の記録に入ることはない
- 本番の受け口は、記録を書かない要求で確かめる: `Origin` なしの POST → 403（WAF の遮断のページ「Attention Required!」ではなく本文なしの 403）、`Origin: https://ryoei.pro` で一覧に無い名前 → 400、GET → 405。
  2026-12-20 に3つとも見込みどおり（どれも本文なし。CHAT-1220-ANL-07 のログ）
- 記録は D1 の Console で `SELECT * FROM daily_counts ORDER BY day DESC LIMIT 20;`・`SELECT * FROM day_totals ORDER BY day DESC LIMIT 5;`
- 数え始め: 2026-12-20 に平野さんが Console で上の1つ目を実行し、2026-12-20 の行が20行出た（チャット側が結果を見た。セッションからは検証できない）。`section` は `top`・`title`・`wayhome`、`name` は `visit` と `top-*`（`top-open` など）、`visit` は `first`・`d7`、`star`・`home` は `no`（`top-*` の行は `visit`・`star`・`home` が空）

## 平野さんの手作業（H1・H2・H4〜H6）

画面の名前は Cloudflare の公式の文書（D1 の Get started・Workers Builds・WAF の custom rules は 2026-12-15、Account API tokens の作り方・権限の一覧・D1 の query は 2026-12-17 に取得）と、`mj-ask` を作ったときの実際の画面（`docs/notes/ask-worker.md`「B1〜B4 の実際の結果」、申告値）から。両方が違うときは両方を書いた。
**H1〜H6 は済んだ**: H1・H2・H4 と H6 の1〜5は 2026-12-18（チャット側がスクリーンショットで確かめた。H4 の Deploy を押したことは平野さんの申告）、H5 は 2026-12-19（チャット側がスクリーンショットと REST で確かめた）、H6 の6は 2026-12-20（CHAT-1220-ANL-07）。順序は、H1・H2・H4 はマージの前、H5 はマージの後（Workers Builds の最初のビルドは本番のブランチ `cloudflare` を読むので、`workers/hit/` が入る前に作るとビルドが失敗する）。H6 の1〜5はいつでもよく、6 はマージの後（新しいワークフローは既定のブランチに入るまで手動実行できない）。どちらも `ENABLED` を `'true'` にする前に要った。
H3（書き出し先のブックとサービスアカウント）は、ブックへの書き出しをやめたので要らない（2026-12-16 の決定）。

### H1: D1 を作る

1. D1 の画面 https://dash.cloudflare.com/?to=/:account/workers/d1 （ダッシュボードの **D1 SQL database**）→ **Create Database**
2. 名前 **`mj-hit`**（場所の指定〈location hint〉は付けない）→ **Create**
3. 正しく済んだとき: 一覧に `mj-hit` が出て、開くと **Database ID**（`xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx` の形）が見える。これをマージの指示で `workers/hit/wrangler.jsonc` の `database_id` に書く（秘密の値ではないが、作業ログ・文書には書かない。空のままではデプロイが失敗する）。H6 の変数 `HIT_D1_ID` にも同じ値を入れる

### H2: D1 に表を作る

1. 同じ D1 の画面 → `mj-hit` → **Console**
2. `workers/hit/schema.sql` の中身をすべて貼り、**Execute**（何度実行してもよい。`mj-ask` のときは1行にまとめて実行した）
3. 正しく済んだとき: **Tables** に `daily_counts`・`day_totals` の2つだけが出る（`AUTOINCREMENT` を使っていないので `mj-ask` のときの `sqlite_sequence` は出ない）。
   Console で `SELECT sql FROM sqlite_master WHERE name = 'daily_counts';` を実行すると、`PRIMARY KEY (day, section, name, width, visit, star, home)` が見える

### H4: WAF のカスタムルールに例外を足す

1. ryoei.pro の Security rules の画面 https://dash.cloudflare.com/?to=/:account/:zone/security/security-rules （開いたらゾーン `ryoei.pro` を選ぶ）→ カスタムルール `Block non-GET/HEAD methods` を開く
2. 「Edit expression」で式の末尾に ` and not (http.request.uri.path eq "/hit")` を足す（今の式は `docs/notes/cloudflare.md`「カスタムルール「Block non-GET/HEAD methods」」）→ **Deploy**（「Save」と出ていればそれ）
3. 正しく済んだとき: ルールの一覧で `Block non-GET/HEAD methods` が有効のまま、式に `"/hit"` が入っている。足した後の式の全体（スクリーンショット）をチャットに伝える（マージの指示で cloudflare.md の表を直す）

マージの前に足しても害は無かった（`mj-hit` を作る前の `/hit` は静的なサイトの Worker が答えるだけ）。足さないと、ページからの送信は Worker に届く前に 403 になる。

### H5: Worker を作る（マージの後。2026-12-19 に済み）

1. Workers & Pages https://dash.cloudflare.com/?to=/:account/workers-and-pages → **Create application** → リポジトリから作る（公式の文書は「Select **Artifacts**, **GitHub**, or **GitLab**」。`mj-ask` のときの画面は **Import a repository** の **Get started**）→ `retroeater/mj` を選ぶ
2. 設定（`mj-ask` と同じ形）:
   - Project name: **`mj-hit`**（`wrangler.jsonc` の `name` と同じ。違うとビルドが失敗する）
   - Build command: 空。Deploy command: `npx wrangler deploy`（既定のまま）
   - Root directory: `/workers/hit`（`mj-ask` のときは「Advanced settings」の「Path」）
   - API token: 既存の `mj build token`。プレビュー（Enable Preview Builds）が出ていれば OFF
3. **Save and Deploy**。正しく済んだとき: ビルドの結果（Deployments → View build history）が成功で、ルート `ryoei.pro/hit` と D1 のバインディング `DB` が出る
4. Settings → Build → **Build watch paths** の Include を `workers/hit/**` の1つだけにする（既定の `*` を消す）。サイトの Worker `mj` の Exclude に `workers/**` があることも見る
5. Secret・変数の登録は要らない（`wrangler.jsonc` の vars だけ）。上の「プレビューと本番での確かめ」の3つの要求で受け口を確かめる

実際の結果（2026-12-19〜20。チャット側がスクリーンショットと REST で見た）:

- 作るときの画面: Project name `mj-hit`、Build command 空、Deploy command `npx wrangler deploy`、Path `/workers/hit`、API token は既存の `mj build token`、Enable Preview builds は OFF、Protect with Cloudflare Access は OFF
- 「`mj build token` に artifacts_read・artifacts_write が無い」の注意書きが出たが、トークンは触らずに Deploy した。ビルドは通った（2026-12-20 の cloudflare のコミットの check-run `Workers Builds: mj-hit` が success）
- Settings（2026-12-20 の画面）: Production branch `cloudflare`、Build watch paths の Include は `workers/hit/**` の1つだけ、Exclude は `node_modules/**, .git/`。画面に「Unsaved changes」が出ていて、Save を押したかは画面では未確認。
  check-runs では保存された見込み: 2026-12-20 03:02（UTC）までは `workers/hit/` を変えないコミットにも `Workers Builds: mj-hit` が出ていたが、04:25（UTC）に push された同じく変えないコミット（`Workers Builds: mj` は出た）には出ていない
- 受け口の3つの要求は 2026-12-20 に見込みどおり（上の「プレビューと本番での確かめ」）

### H6: 月次の集計のトークンと変数（1〜5は 2026-12-18、6 は 2026-12-20 に済み。別のトークンの案で作った）

D1 の API は、アカウントの権限 **D1 Read**（読み取りだけ）のトークンで呼べる。D1 Read はアカウントのすべての D1（質問欄の `mj-ask` を含む）を読める（2026-12-18 にトークンを作ったときの画面で、範囲の選択肢はアカウントの単位で、D1 のデータベースごとには絞れなかった）。
そのため、ほかの本（転送の件数・Web Analytics の訪問数）と共有の `CF_ANALYTICS_TOKEN` には足さず、この本だけに渡す別のトークンにした（作ったトークンは `docs/notes/cloudflare.md`「APIトークンの棚卸し」の表。`fetch-hit-counts.yml` は Secret `HIT_D1_TOKEN` を読む）。`CLOUDFLARE_API_TOKEN` は使わない。

1. https://dash.cloudflare.com でアカウントを選び、**Manage account** → **Account API tokens**（新しい設定の画面なら **Manage account** → **Settings** の「Account settings」→ **Account API tokens**。公式の文書に直接のリンクは無い）→ **Create token**
2. 名前の案「mj Actions 計測の集計（読み取り専用）」。Permission policies はテンプレートを使わず（Start from scratch）、**D1** の **Read** の1行だけ（公式の権限の一覧の名前は「D1 Read」。「D1 Edit」〈API では D1 Write〉は選ばない）。範囲は自分のアカウント。期限・IP の制限は付けない → **Review token** → **Create token**
3. 正しく済んだとき: `cfat_` で始まるトークンの値が1度だけ出る。値はチャットにも PC にも残さず、すぐ次の 4 に貼る。一覧に新しいトークンが「Active」で出る
4. GitHub の Secrets https://github.com/retroeater/mj/settings/secrets/actions → **New repository secret** → Name **`HIT_D1_TOKEN`**、Secret に 3 の値 → **Add secret**。正しく済んだとき: 一覧に `HIT_D1_TOKEN` が出る（値は見えない）
5. 同じ画面の **Variables** タブ https://github.com/retroeater/mj/settings/variables/actions → **New repository variable** を2回: **`CF_ACCOUNT_ID`**（ダッシュボードのアカウントの Account ID。Workers & Pages の画面の右に出る）と **`HIT_D1_ID`**（H1 の Database ID）。
   正しく済んだとき: 一覧に2つが出る。値は作業ログ・文書に書かない（秘密ではなく、ワークフローの実行のログには出る）
6. マージの後、`cloudflare` で「自ドメインの計測の集計」を手動実行（dry_run の印を付けたまま）。正しく済んだとき: 実行サマリに「対象の月」「行の数」とコメントの本文が出る（401・403 ならトークンの権限、`変数が無い` の notice なら 5 を見る）。これを見て `ENABLED` を `'true'` にする指示を出す。
   2026-12-20 の結果（CHAT-1220-ANL-07、run 50583643043、成功）: 対象の月 2026-11・行の数 0（Worker を作る前の月）。401・403・`変数が無い` の notice は無し。コメントの本文は数字が 0 か「—」（dry-run なので #304 には書いていない）。`ENABLED` は `'false'` のまま

2026-12-18 の作業ブランチの run-monthly の手動実行（`scheduled` なし）で、ジョブ `hits / fetch` が D1 の API を呼んで「行の数: 0」を出した（401・403 は無し。Worker の前なので行は無い）。
