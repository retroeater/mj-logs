# CHAT-1209-SRV-12

- 着手日時: 2026-12-09
- 対象issue: #739（作る）・#740（公開）・#734（親）
- ブランチ: work/1209-srv
- 着手時HEAD: 2ef87fc423（origin/cloudflare を取り込んだ後）

## 指示

【Claude作成】Claude Code 向け指示：「このサイトについて」/about/ を未公開で作る（noindex・メニュー未掲載。公開は別の issue） Chat-Ref: CHAT-1209-SRV-12 マージ: 承認済み（チャットで。条件つき。条件は「止まる条件」の「マージの条件」） 作業ブランチ: クラウドセッションで実行する。work/1209-srv を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」） 貼る時機: CHAT-1209-SRV-11 のマージの後（cloudflare に 5c2a3e59dd が入っていること） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1209-srv を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1209-srv の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。`git merge-base --is-ancestor 5c2a3e59dd origin/cloudflare` が偽なら、何もせず止まる。0章ゲート（docs/notes/branch-operations.md）を確かめる。

目的
運営者・データの出どころ・誤りの連絡先・記録の扱い・クレジットを1枚で示す「このサイトについて」を作る（全体の直し #734 の段2）。今のサイトには、運営者も連絡先も載っていない。この指示では未公開（noindex・どこからも辿れない）で本番に入れ、平野さんが本番で文面を確かめる。公開（メニュー・サイトマップ・`llms.txt`・`security.txt`）は別の issue で行う。
決定（2026-12-09、平野さん）

* 「このサイトについて」のページを作る。URL は `/about/`
* 載せる項目は5つ: (1) 運営者（平野さんの個人サイトで、日本プロ麻雀連盟の公式サイトではないこと）(2) データの出典と反映の時点 (3) 誤りの連絡先 (4) 記録の扱い (5) クレジット
* 誤りの連絡先は、平野さんの X への案内にする（フォームは作らない）
* 運営者・断りを載せる共通フッターは作らない。公開のときに、共通ナビのメニューに「このサイトについて」を足す（この指示では足さない）
* 各ページに今あるクレジットの表記は、そのまま残す（まとめのページは一覧を足すもので、置き換えではない）
* 楽天のクレジットは、配られた HTML を変えない（2026-09-21 の決定。`scripts/lib/other_book.py` の `RAKUTEN_CREDIT_HTML` のコメント）。包括レビューの指摘 A1（「新しいタブで開く」の読み上げを `<a>` の中へ入れる）は、この決定により直さない
* 未公開で本番に入れ、平野さんが本番の `/about/` で文面を確かめ、直しが無くなったら公開する（期日は決めない。条件で公開する）
* `/.well-known/security.txt` は、`/about/` の公開と同じ指示で入れる（連絡先に `/about/` の URL を書くため。この指示では入れない）
* マージは条件つきで承認済み（未公開のページが足されるだけで、既にあるページが変わらないとき）

前提（チャット側。平野さんの決定ではない）

* 作り方: docs/new-page-checklist.md の「作る段の確かめ」と「段1 未公開で本番に入れる」に従う。既存の形（同じ型のページ・`scripts/lib/page.py` などの共通関数・新しい形のナビ）で足りるかを先に確かめ、足りればそれを使う。手書きの HTML にするか生成にするかは、実物を見て決めてよい（文面だけで変わるデータが無いなら手書きでよい。その場合は docs/notes/static-generation.md「navbar.js と検索欄」を先に読む。理由を報告に書く）。新しい依存・外部ドメイン・新しいワークフローは足さない。ページのための JS は、要らなければ作らない
* 見た目: 新しい形のページ（OS の明暗に従う、`--mj-n-*` の色）に合わせる。見出しと短い段落、クレジットは表。新しい部品は作らず、既にあるクラスで組む。足す CSS は最小にする
* 文面の案（です・ます。実物と食い違う点は、実物に合わせて直し、直した箇所を報告に書く。確かめられない事実は書かずに「判断が必要なこと」に挙げる）
   1. 運営者: 「ryoei.pro は、日本プロ麻雀連盟所属のプロ雀士・平野良栄が個人で運営しているサイトです。日本プロ麻雀連盟の公式サイトではありません。」公式サイトへのリンクを1つ置く（URL は既にサイト内で使っているものを使う）
   2. データの出典と反映の時点: 連盟の公式の発表・放送・公開されている記録をもとに、手作業と自動の取り込みで作っていること。更新の頻度（毎朝の再生成など）は、docs/notes/github-actions.md・docs/notes/static-generation.md の実際の運行に合わせて書く。「公式の記録と食い違うときは、公式の記録が正しいです」の1文を入れる。スプレッドシートなど内部の仕組みの名前・ID は書かない
   3. 誤りの連絡先: 「誤りや掲載についてのご連絡は、X の @〈アカウント〉 へお願いします。」アカウントは、サイトに既に載っている平野さんの X（pro/ の平野さんの個別ページなど）を使う（要確認。見つからなければ書かずに止まる）
   4. 記録の扱い: 「何を・どこに・いつまで」を短く。AI 検索の質問（docs/notes/ask-worker.md の実際の保存の内容と期間。質問欄の注意書きと食い違わないこと）／端末だけに保存するもの（お気に入り・最近見た選手などの localStorage。サーバーには送らない。消し方）／log/ の現在地（使うときだけ、どこへ送るか・送らないか）／アクセスの計測（Cloudflare Web Analytics。Cookie を使うかどうかは実物と docs の記録で確かめる）。同意のバナーは作らない（既決）
   5. クレジット: 表（何に・どこのものを・表記）。楽天ブックス（配られたクレジットの HTML をそのまま使う。`RAKUTEN_CREDIT_HTML` を読み込む形にし、写して書き直さない）／Google マップ・国土数値情報（log/ の今の表記と同じ文）／ABEMA（saikyo/ の今の表記と同じ文）／YouTube のサムネイル／X のプロフィール画像／アイコン（Bootstrap Icons 由来のパス、MIT）／Bootstrap（MIT。全体の直しで外す予定なので、外す段で行を消す）／three.js（使っていれば）。各行は、今のページの表記と docs/decisions の記録を根拠にし、根拠が見つからない行は書かずに「判断が必要なこと」に挙げる
* 権利の出どころがリポジトリから分からない画像（`img/` の写真・絵など）は、このページに書かない。一覧を報告の「判断が必要なこと」に挙げる
* title・description・h1・OGP: title は「このサイトについて | ryoei.pro」、h1 は「このサイトについて」。description は 120 字以内（docs/notes/mj-lead.md の決まりに合わせる）。OGP の画像は、既にある共通の画像を使う（新しく作らない）
* AI 検索の欄（共通ナビ）は、ほかのページと同じ扱いでよい
* 段1のチェックリスト: `noindex`、navbar・サイトマップ・`llms.txt` に載せない、既存のページからリンクしない、docs/notes/static-generation.md「ページの一覧」に「noindex・メニュー未掲載、公開は #NNN」と書く、`_redirects`・`.assetsignore`・`check-assets.yml` の許可リストに要る行を足す、公開の issue を起票する
* issue: 作る issue「『このサイトについて』/about/ を作る（未公開）」と、公開の issue「『このサイトについて』/about/ を公開する」を起票し、どちらも #734 の子にする（REST）。#734 の本文の段2の行に番号を足す。公開の issue の本文には、段2のチェックリストに加えて次を書く: 公開の条件（平野さんが本番で文面を確かめ、直しが無い）／メニューの位置（≡ のメニューの末尾。TOP の系列に依頼する）／`/.well-known/security.txt` を同じ指示で入れる（`Contact:` は `/about/` の URL、`Expires:` は1年後、`Preferred-Languages: ja, en`。更新の期日はカレンダーに入れる）／包括レビューの J1・J2
* カレンダー「ryoei.pro」への予定（文面を確かめる）は、チャット側が入れる

手順

1. 0章の確かめ。同じ目的の issue（クローズ済みを含む）と未マージの work/ ブランチを確かめ、issue を2件起票して着手中のコメントを書く。docs/new-page-checklist.md・docs/notes/static-generation.md・docs/notes/design.md・docs/notes/ask-worker.md と、記録の扱い・クレジットの根拠になる決定を読む。
2. ページを作る。文面の事実を1つずつ実物で確かめ、`## 経過` に「文・根拠（ファイルと箇所）」の表を書く。段1のチェックリストを済ませる。テストを回し（先に、変える前に通ることを確かめる）、既にあるページの生成物に差が出ないことを確かめ、見え方を狭い幅（360px）・PC の幅・明暗の両方で確かめる。CLAUDE.md「判断・作業の原則」のとおり、新しい文脈のサブエージェントに差分をレビューさせる（docs/notes/self-review.md）。
3. 「マージの条件」をすべて満たせば cloudflare へマージし、本番の `/about/` が 200 で `noindex` が付いていること、サイトマップ・`llms.txt`・メニューに載っていないことを確かめる（確かめられる範囲は docs/notes/cloudflare.md「ビルド成否と本番の確認範囲（check-runs）」）。作る issue を閉じ、公開の issue に本番の URL と「文面の確かめ待ち」を書く。docs/decisions/site-review.md に決定を記録する。

止まる条件

* 「指示」欄の末尾がこの指示文の末尾と一致しない。cloudflare に 5c2a3e59dd が入っていない。0章ゲートに当たる
* 同じ目的の issue か、未マージの work/ ブランチに同じ目的の作業がある
* 平野さんの X のアカウントがサイトの中に見つからない（連絡先を空のまま作らない）
* 新しい依存・外部ドメイン・CSP の許可の追加が要る
* 決定に無い形を選ぶ必要が出た（載せる項目を増やす・減らす、連絡先の手段を替えるなど）
* 未マージの work/ ブランチが、変えるファイルの同じ行・節を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く）
* マージの条件（1つでも満たさなければ、マージせずに報告して止まる）
   * 差分が、`/about/` の新しいファイル（ページ・要るなら生成スクリプトとそのテスト）と、その登録に要る箇所（docs/notes/static-generation.md「ページの一覧」、`_redirects`、`.assetsignore`、`check-assets.yml` の許可リスト、`scripts/regenerate.py` などの登録、`style.css` への追記）と docs/decisions/・docs/logs/ に限られる
   * 既にあるページの HTML・JS に差が出ない（全ページを再生成できる環境なら再生成して確かめ、できなければ変えたファイルから影響が及ばないことを示す）。`style.css` に足した規則は `/about/` だけに当たる
   * `python3 -m unittest discover -s scripts/tests` がすべて通る
   * ページに `noindex` があり、navbar・サイトマップ・`llms.txt`・既存のページのどこからもリンクされていない
   * サブエージェントのレビューで、直しが残っていない
   * 文面の事実がすべて根拠つきで、根拠の無い文が残っていない
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。「判断が必要なこと」に、平野さんに確かめてほしい文（運営者の書き方・連絡先・記録の扱い・クレジット）と、書かなかった項目（根拠が無かったもの、権利の出どころが分からない画像の一覧）を挙げる
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1209-SRV-12.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 0章: 指示欄の末尾が指示文の最後の行と一致。`5c2a3e59dd` は origin/cloudflare の祖先。同じ Chat-Ref のコミットなし。work/1209-srv は origin/cloudflare（2ef87fc423）へ早送りした。
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は欠けなし。
- 0章ゲート: handover.md 23,063 バイト・CLAUDE.md 21,615 バイト（警告域の外）。#734 の本文・コメントと指示の範囲に食い違いなし。
  未マージの work/ ブランチのうち、触るファイルを変えているのは work/1205-top（`_redirects` の `/top` の2行・`check-assets.yml` の `top` の行のコメント・static-generation.md「ページの一覧」）。
  これは新トップの公開の古いブランチで、docs/decisions/top.md の「公開の変更は、work/1205-top に cloudflare を取り込んで衝突を解くのではなく、今の cloudflare から新しいブランチで作り直す（案 A）」のとおり作り直されて cloudflare に入っている（cloudflare の `_redirects` は既に `/top  /  301`）。同じ目的の作業ではないので止まらない。ほかのブランチ（1204-prp-nenpyo・1209-aic-dupname ほか）は触るファイルと重ならない
- 同じ目的の issue: 「このサイトについて」「運営者」「security.txt」「クレジット」「連絡先」で検索（クローズ済みを含む）。同じ目的のものは無い（#100 はフッターの iPortfolio の表記、#91・#447 は Cloudflare の設定）。未マージのブランチの件名・ファイルに about は無い
- issue を起票: #739「『このサイトについて』/about/ を作る（未公開）」（分野: UI/UX・状況: 対応中）、#740「『このサイトについて』/about/ を公開する」（分野: UI/UX・状況: 待ち）。どちらも #734 の子にした。#734 の本文の段2の行に「（作る #739、公開と `security.txt` #740）」を足した（書き換えの直前に updated_at が読んだときと同じことを確かめた）。#739 に着手中と公開の issue の番号をコメントした
- 包括レビューの J1・J2 の中身はリポジトリに無い（チャット側の記録）。#740 にはそう書いた
- 作り方: 生成にした（`scripts/generate_about_page.py`）。楽天のクレジットを `RAKUTEN_CREDIT_HTML` から読み込む（写さない）ことと、log/・saikyo/ の今の表記と同じ文を定数から読むために、Python から作る必要があるため。形は同じ型の近いページ `generate_calendar_page.py`（`render_content()`・`.mj-race mj-houou mj-pro`・`mj-pro-heading`・`mj-pro-table`）。JS は作らない。シートは読まない
- 変更前のテスト: `python3 -m unittest discover -s scripts/tests` → 2915件 OK
- 変更後に1件落ちた: `test_top_page.NavTest.test_ask_section_from_the_page`（「最上位の index.html のあるフォルダはどれも系統を持つ〈フォルダを足したら表と SECTIONS も足す〉」）。AI 検索の質問の記録の「ページの系統」（CHAT-1209-AIC-109）の決まりに従い、`about` を `assets/nav.js` の `ASK_SECTION_DIRS`・`workers/ask/src/ask.mjs` の `SECTIONS`・docs/notes/ask-worker.md「ページの系統」の表・このテストの一覧に足した。答え方は変わらない（記録の `section` に `about` が入るだけ）
- 共通ナビ: navbar.js はパスで新しい形の帯を決めるので、`/about/` の分岐（`newNavCurrent = 'このサイトについて'`。どの項目にも当たらないので印は付かない）と `NAV_RACE_PAGES` への追加を足した。足さないと古い黒地のナビになる（calendar/ も作る段で同じ分岐を足した、#727）
- 変更後: `python3 -m unittest discover -s scripts/tests` → 2922件 OK（足した `test_about_page.py` 7件を含む）。`node --test workers/*/test/*.test.mjs` → 371件 pass・0 fail
- 見え方: ローカルの http.server と Playwright で 360×800・1280×900 の明暗4枚（全体）。横あふれなし（scrollWidth＝innerWidth）、帯は新しい形（`.mj-nav-band`、body は `mj-nav-race`）、コンソールの失敗は Web Analytics のビーコンの読み込み（外部、ローカルでは届かない）だけ。クレジットの表は最初の版で1列目が2字ずつ折り返したので、列の幅（30%・24%）を足した
- 既にあるページへの影響: 生成物は `about/index.html` だけ（ほかのページの生成は変えていない。全ページの再生成は鍵が無く、この環境ではできない）。`style.css` の規則はすべて `.mj-about` の下（ほかの HTML に `mj-about` は無い: `git grep -l mj-about -- '*.html'` → about/index.html だけ）。navbar.js は `/about/` のパスと、その値の時だけ働く `NAV_RACE_PAGES` の要素。`assets/nav.js`・`ask.mjs` は一覧に1語足しただけ
- check-assets.yml を変えたので、作業ブランチで手動実行した（結果は下に書く）
- Web Analytics の Cookie: 本番（/calendar/ と /pro/）を Playwright（UA に mj-internal）で開き、ビーコンの読み込みの後に `context.cookies()` が空・`document.cookie` が空だった（2026-12-09）

文・根拠:

| 文 | 根拠（ファイルと箇所） |
|---|---|
| ryoei.pro は、日本プロ麻雀連盟所属のプロ雀士・平野良栄が個人で運営しているサイトです | CLAUDE.md「概要」（個人サイト）、`pro/ryoei.hirano.30/index.html` の JSON-LD（Person・affiliation 日本プロ麻雀連盟） |
| 日本プロ麻雀連盟の公式サイトではありません | 決定（2026-12-09） |
| 公式サイトへのリンク `https://www.ma-jan.or.jp/` | docs/notes/pro-pages.md「連盟の公式の発信先: 公式 HP https://www.ma-jan.or.jp/」。ページで使っているのは同じドメインの個別のページ（`lib/dojo_guest.py` の `dojo_guest.html` など）で、トップの URL そのものはページに無い（下の「判断が必要なこと」） |
| データは、各団体・大会の公式の発表、放送、公開されている記録をもとに、手作業と自動の取り込みで作っています | CLAUDE.md「データの流れ」（スプレッドシートが正本）、`sync-yotei.yml`（連盟の予定表の取り込み）・`update-live-channel.yml`（放送対局）・`regenerate-saikyo.yml`（最強戦・ABEMA）。指示の案の「連盟の公式の発表」は、最強戦（ABEMA・竹書房）・Mリーグの予定もあるので「各団体・大会の」に直した |
| 放送対局・タイトル戦・連盟プロ・最強戦などは毎朝4時ごろ、すべてのページは毎週月曜に作り直す | docs/notes/github-actions.md「ワークフローの一覧」: `run-daily.yml`（毎日04:00 JST）が `update-live-channel`（/live・title/・pro/ を再生成）と `regenerate-saikyo` を呼ぶ。`fetch-youtube.yml`（毎週月曜 `run-weekly.yml` から）が `regenerate-page.yml` の `all` を呼ぶ |
| 公式の記録と食い違うときは、公式の記録が正しいです | 指示の文面の案（決定の範囲の断り書き） |
| 誤りや掲載についてのご連絡は、X の @retroeater へ | 決定（X への案内）、`pro/ryoei.hirano.30/index.html` の X のアイコン `https://x.com/retroeater`（`r/index.html` も同じ） |
| 質問の文は AI の提供元（Anthropic の Claude API）へ送ります | docs/notes/ask-worker.md「Claude の呼び出しの設定」（`https://api.anthropic.com/v1/messages`） |
| 質問の文と答えは、サービス改善のためにこのサイトで記録し、90日を過ぎたら消します | ask-worker.md 手順7（`questions` に日時・質問文・結果・型・答え・引数・ページの系統）、「週次の cron」2・3（ブックと D1 の90日を過ぎた行の削除）。質問欄の注意書き「ご質問の内容はサービス改善のため利用させていただく場合があります」（`assets/nav.js` の `ASK_NOTICES`）と食い違わない |
| IP アドレスは記録しません（1日の回数の上限のために、元に戻せない形に変えた値をその日のうちだけ使います） | ask-worker.md 手順3（`ip_counts` は「Secret の塩・日付・IP」の SHA-256 だけ）・手順7（IP は書かない）、`workers/ask/src/ask.mjs` 329行（`DELETE FROM ip_counts WHERE day < ?`） |
| お気に入り（★）・最近見た選手などは、この端末のブラウザにだけ保存し、保存した内容はサーバーに送りません | `scripts/generate_pro_pages.py` の `FAV_NOTE_HTML`、docs/new-page-checklist.md「localStorage の規約」、`assets/top_ask.js` の `askBody()`（送るのは質問・大会・文脈・ページの選手・系統だけ） |
| 最近見た選手は ✕、お気に入りは ★ をもう一度押すと消えます | localStorage の規約（「1件ずつ ✕ で消せる」）、`assets/pro.js` 11行（個別ページの「お気に入り」で足す・外す） |
| ログの現在地: ボタンを押したときだけ位置を尋ね、端末の中で使い、送らず保存しない | `assets/log.js` 4行（「位置は、現在地のボタンを押したときだけ聞く。送らず、保存しない」）・549〜563行 |
| Cloudflare Web Analytics でページの閲覧の数などを数えています。Cookie は使いません | 全ページの `beacon.min.js`、docs/notes/cloudflare.md（Web Analytics〈RUM〉有効）、上の本番の Cookie の確かめ |
| クレジット: 楽天ブックス | `lib/other_book.py` の `RAKUTEN_CREDIT_HTML`（読み込み）。pro/・トップと同じく予告は `<a>` の外 |
| クレジット: Google マップ | `generate_log_pages.py` の `TERMS_HTML` の最初の段落（正規表現で取り出して読み込む。テストが log/ の文と同じことを確かめる） |
| クレジット: 国土数値情報 | `generate_log_pages.py` の `SOURCE_HTML`（読み込み） |
| クレジット: ABEMA「画像: ABEMA」 | `generate_saikyo_pages.py` の `THUMB_CREDIT`（読み込み） |
| クレジット: YouTube のサムネイル | `lib/wayhome.py` の `THUMB_BASE`（img.youtube.com）、docs/decisions/live.md（og:image の YouTube のサムネイル）。今のページに表記は無いので「YouTube から表示しています」と出どころだけ書いた |
| クレジット: X のプロフィール画像 | 各ページの `pbs.twimg.com/profile_images/`、docs/decisions/houou.md（選手の画像は X の画像）。表記は無いので出どころだけ |
| クレジット: Bootstrap Icons（MIT License） | `lib/sns_icons.py` 7行（X は Bootstrap Icons の twitter-x）・`lib/wayhome.py` 258行（arrow-left）。ライセンスは twbs/icons の LICENSE（The MIT License） |
| クレジット: Bootstrap（MIT License） | `assets/vendor/bootstrap/css/bootstrap.min.css` の先頭（Licensed under MIT） |
| クレジット: three.js（MIT License） | `assets/vendor/three-0.169.0/three.module.min.js` の先頭（SPDX-License-Identifier: MIT）。使うのは r/（未公開）だけ |
- check-assets.yml の手動実行: run 48252870974（workflow_dispatch、4fc83dbfbb）→ success。「除外後に配信される最上位の項目」に about が出て許可リストを通った。同じ run の Python のテスト 2922件 OK。push の run 48252867174 も success
- 1回目のレビュー（新しい文脈のサブエージェント、差分 `git diff origin/cloudflare...HEAD`）:

| 指摘 | 扱い |
|---|---|
| log/ の行「店の地図」は誤り（出すのは ID とリンクだけ） | 直した（771605fbc8。「ログの店（Google マップの ID とリンク）」） |
| log/ の文「このページは…」を写すと /about/ を指す | 直した（771605fbc8。表の前に断り書き。4e5bec7edc で範囲を写した4行に絞った） |
| 楽天は CD にも掛かる（`generate_pro_pages.py` 1321行 `if books or cds`） | 直した（771605fbc8。「書籍・CD の表紙・情報」） |
| 「IP アドレスは記録しません」は Workers Logs の要求のメタデータまでは言えない | 直した（771605fbc8。「質問の記録には IP アドレスを書きません」に範囲を絞った） |
| 「90日を過ぎたら消します」は週次の削除なので最長約97日、記録の項目も質問と答えだけではない | 直した（771605fbc8。「90日を過ぎたものを週に1度まとめて消します」、項目を挙げた） |
| ip_counts は翌日以降の最初の質問のときに消える | 直した（771605fbc8。「翌日以降に消します」） |
| 「Cookie は使いません」の根拠がリポジトリに無い | 意図どおり（本番で Cookie が付かないことを確かめた。上の経過。Cloudflare の仕様の原文は確かめていない） |
| 「毎朝4時ごろ」は起動の時刻 | 直した（771605fbc8。「毎朝4時ごろから」） |
| note の記事の見出し画像（pro/ の23ページ）が表に無い | 直した（771605fbc8。行を足した）。r/ の YouTube の埋め込みは r/ が未公開なので載せない（判断が必要なこと） |
| `GOOGLE_MAPS_HTML` を正規表現で切り出している（log/ の定数を分けるべき） | 見送り（log/ の生成スクリプトはこの指示の差分の範囲の外。テストが log/ の文と同じことを確かめる） |
| 未リンクの検査が相対リンク・JS を見ない | 直した（771605fbc8・4e5bec7edc） |
| 列名「表記」が説明の行に合わない、表に名前が無い | 直した（771605fbc8。「表記・説明」、`aria-labelledby`） |
| 押したときの色がリンクの無い行にも付く | 意図どおり（見た目だけ。`.mj-pro-table` の今の規則） |

- 2回目のレビュー（771605fbc8 の差分だけ）:

| 指摘 | 扱い |
|---|---|
| 断り書き「各ページにある表記をそのまま」は言い過ぎ（写しているのは4行） | 直した（4e5bec7edc） |
| 記録の項目は全部ではない（結果・型・引数、失敗のときは拠点と国） | 直した（4e5bec7edc。「など」を足した）。失敗のときの国・スプレッドシートへの書き出しを書くかは判断が必要なこと |
| 検査の navbar.js の二重の走査、assets/ の下の階層の見逃し、`./about/` | 直した（4e5bec7edc） |
| JS の代入（`a.href = '/about/'`）は拾わない | 見送り（今のナビは HTML の文字列で書いている） |

- 4e5bec7edc は2回目のレビューの後の直しで、レビューを受けていない（docs/notes/self-review.md「収束」）
- 4e5bec7edc の後: `python3 -m unittest discover -s scripts/tests` → 2922件 OK、`node --test workers/*/test/*.test.mjs` → pass 371・fail 0。見え方は 771605fbc8 で 360px・1280px の明暗4枚を撮り直した（横あふれなし）
- マージしない: 「マージの条件」の1つ目（差分の範囲）を満たさない。範囲の外の変更は `navbar.js`（`/about/` の分岐と `NAV_RACE_PAGES`）・`assets/nav.js`・`workers/ask/src/ask.mjs`（ページの系統に about）・`docs/notes/ask-worker.md`（系統の表）・`scripts/tests/test_top_page.py`（系統の一覧）。どれも既にあるページの出力は変えないが、`ask.mjs` は cloudflare に入ると Worker `mj-ask` が作り直される。あわせて 4e5bec7edc がレビューを受けていない。#739 は開いたまま
- 差分が成果物を含むので、ログと決定も cloudflare へは入れない（docs/notes/branch-operations.md「マージするとき」のマージしない指示のログは、差がログと決定だけのとき）

## 報告

- 状態: 判断待ち / 続き: CHAT-1209-SRV-13
- ブランチ: work/1209-srv
- ログ: https://github.com/retroeater/mj/blob/work/1209-srv/docs/logs/CHAT-1209-SRV-12.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1209-srv
- 確認用URL: なし（未マージ。ローカルでの見え方は経過に書いた）
- マージ: 未（マージの条件の「差分の範囲」を満たさない。最後の直し 4e5bec7edc は自己レビューを受けていない）
- issue: #739（作る。起票・状況: 対応中・#734 の子・着手中のコメント）、#740（公開。起票・状況: 待ち・#734 の子。本文に公開の条件・メニューの位置・security.txt・J1・J2）、#734（本文の段2の行に番号を足した）
- 判断が必要なこと:
  - マージの可否: 差分に、指示の範囲に無い `navbar.js`（新しい形の帯を出す `/about/` の分岐。足さないと古い黒地のナビになる）と、AI 検索の質問の記録の「ページの系統」に about を足す4か所（`assets/nav.js`・`workers/ask/src/ask.mjs`・`docs/notes/ask-worker.md`・`scripts/tests/test_top_page.py`。「最上位の index.html のあるフォルダはどれも系統を持つ」のテストが求める）がある。`ask.mjs` を入れると mj-ask の Worker が作り直される（答え方は変わらない）。このまま入れてよいか
  - 4e5bec7edc（2回目のレビューの後の文言と検査の直し）のレビュー
  - 平野さんに確かめてほしい文: 運営者の書き方（「日本プロ麻雀連盟所属のプロ雀士・平野良栄が個人で運営」）／データの出典の「各団体・大会の公式の発表、放送、公開されている記録」（指示の案の「連盟の」を、最強戦・Mリーグの予定もあるので直した）と「毎朝4時ごろから、すべてのページは毎週月曜」／連絡先 X の @retroeater／記録の扱いの4段落（AI 検索・端末の保存・ログの現在地・アクセスの計測）／クレジットの表の11行
  - 公式サイトのリンク `https://www.ma-jan.or.jp/`: 根拠は docs/notes/pro-pages.md の「連盟の公式の発信先」。ページで今使っているのは同じドメインの個別のページだけで、トップの URL はページに無い
  - 記録の扱いで書かなかったこと: AI 検索の記録が週に1度スプレッドシート（Google）にも写ること（指示の「内部の仕組みの名前は書かない」に合わせて「このサイトで記録」とした）、失敗のときの記録に Worker の拠点と国が入ること、Anthropic 側の保存、Cloudflare Web Analytics の保存期間（根拠が無い）
  - 「質問したページの種類」は 2026-12-09 に足した記録の列（CHAT-1209-AIC-109）。本番の Worker と D1 に入っているかは、このセッションから確かめていない
  - クレジットに載せなかったもの: r/ の YouTube の埋め込み（r/ が未公開のため）。three.js は r/ だけが使うが、出どころの行として載せた
  - 権利の出どころがリポジトリから分からない画像（ページに書かなかった）: `img/125_arr_hoso.png`（exam/）、`img/Mind_Games_KEY_VIS_4.3_RYOEI_PRIME_CLEAN_JAPANESE.webp`（r/）、`img/profile-img.webp`（r/）、`img/avatar.svg`（exam/ ほか）、`img/twitter.svg`（rh_results_detail.html）、`img/ogp.png`、`favicon.ico`・`apple-touch-icon.png`。`img/ogp/wayhome/index-20261122.jpg` は YouTube のサムネイルの合成（三田さんの許可、docs/decisions/mtsuku.md）
  - docs/notes/mj-lead.md に description の120字の決まりは見つからなかった（120字以内にはした）
  - 包括レビューの J1・J2 の中身はリポジトリに無い。#740 には番号だけ書いた
  - work/1205-top（新トップの公開の古いブランチ）が `_redirects`・`check-assets.yml`・static-generation.md「ページの一覧」を変えたまま未マージで残っている。作り直しで不要になったもので、触っていない
- 未確認の項目: 本番の `/about/`（未マージ）。Cloudflare Web Analytics が Cookie を使わないことの公式の文書（本番で Cookie が付かないことだけ確かめた）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 41414066）: https://github.com/retroeater/mj-logs/tree/main/guide/41414066

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/41414066/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/41414066/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/41414066/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/41414066/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/41414066/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/41414066/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/d1387058.md
