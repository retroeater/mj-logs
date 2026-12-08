# CHAT-1208-TOP-46

- 着手日時: 2026-12-08
- 対象issue: #101
- ブランチ: work/1208-top
- 着手時HEAD: 0695c0865c

## 指示

【Claude作成】Claude Code 向け指示：トップの道場部ゲストの行・楽天のクレジットの位置・今日は何の日？の元を直す（#101） Chat-Ref: CHAT-1208-TOP-46 マージ: 判断待ちで止まる（チャット側がプレビューを見てから、平野さんにマージを分けて聞く） 貼る時機: CHAT-1208-TOP-45 の中断の後（TOP-45 と同じセッションの続きで可） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1208-top の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。TOP-45 の work/1208-top を続けて使う（TOP-45 の最後のログと決定が cloudflare に入ってマージ済みなら、origin/cloudflare から作り直す）。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。 CHAT-1208-TOP-45 のログの `## 報告` の状態が「中断」であることを確かめ（違えば何もせず止まる）、その状態の末尾に `/ 続き: CHAT-1208-TOP-46` を足し、「判断が必要なこと」を下の決定への回答済みに直す。

目的
未公開のサイトのトップ top/（TOP-41〜44 で作り直し、cloudflare 8783e90090）を、平野さんが本番で見たうえでの要望に合わせて直す。
決定（2026-12-08、平野さん。TOP 系列のチャットで）

* 「本日の道場ゲスト」の見出しを「道場部ゲスト」に変える
* 今日の人の上に「今日・12月8日（火）」の形の小見出しを足す（明日の人の上の「明日 · 12月9日（水）」と同じ形）
* 名前の下の「本部道場」は出さない。代わりに「東京本部 · 28期 · 8/29生 · 東京都出身」の形（所属の正式な書き方・期・誕生日の月日・出身地）にする。区切りはほかの行と同じ「 · 」
* 書籍の面の下の「Supported by Rakuten Developers」を、ページの一番下に移す（楽天の案内は下の前提）
* 今日は何の日？から番組の公開日を外す（タイトル戦の決勝の日と書籍の発売日だけにする）
* 番組を外すと出来事のある日が年に180日（1年の半分に満たない）になるが、そのまま進め、出来事の無い日は面を隠す（TOP-45 の止まる条件への回答。対局日が埋まれば〈#408〉増える）

前提（チャット側。平野さんの決定ではない。実物で確かめてから進める）

* 小見出しの「今日」と「明日」の書き方（「今日・」か「今日 · 」か）は、今ある明日の小見出しの形にそろえてよい
* 所属の正式な書き方（「東京」→「東京本部」）は pro/ の表（`scripts/generate_pro_pages.py` の所属の表、「書籍」と同じブック）、誕生日・出身地（都道府県まで）は pro/ の個別ページと同じ元を使う見込み。PRP 系列の担当のファイルは読む・関数や定数を使うだけにする。値の無い項目は飛ばす（区切りを重ねない）
* 楽天のクレジット: チャット側が楽天ウェブサービスのクレジットの案内（https://webservice.rakuten.co.jp/guide/credit。規約 https://webservice.rakuten.co.jp/guide/rule 第13条からのリンク）を読んだ。楽天 API を使うときはバッジでクレジットを示す義務があり（"if you are using the Rakuten API in your app, you must give credit by displaying one of our badges."）、位置は "you may place them anywhere on your site or app."（サイトのどこでもよい）。データの近くに置く決まりは無い。提供の HTML の断片は改変しない・楽天の一部と誤解させない、とある。コンテナからはこのページに届かない（TOP-45）ので、この引用を根拠に、今の表示の文と HTML を変えずにトップのページの一番下へ移す。pro/ のクレジットの位置は変えない（PRP 系列の担当）
* 今日は何の日？から番組を外した後の使える日は、TOP-45 の数えで 180日（タイトル戦の決勝 140日・書籍 77日、重なりを除く）。出来事の無い日に面を隠す扱いは TOP-41 の形（0件で面を出さない）のまま
* 道場部ゲストの2段目の元は、TOP-45 の見込みのとおり `workers/ask/data-profile.json`（所属の正式な書き方・期・誕生日・出身地）でよい。Worker の担当（AIC 系列）のファイルなので読むだけにする
* 選手名の一覧はログに書かず、件数だけにする（CLAUDE.md「作業ログ」）
* 新しいトップの公開のブランチ work/1205-top との衝突は、この指示では扱わない

手順

1. 上の前提を実物で確かめ、`## 経過` に書く（各項目の元、未マージの work/ ブランチで `scripts/generate_top_page.py`・`assets/top.js`・`assets/top.css`・`scripts/tests/test_top_page.py` を変えているものの一覧）。#101 に着手中コメント
2. 直し、検査を足す・直す（見出し・今日の小見出し・道場部ゲストの行の文・値が欠けたときの区切り・今日は何の日？に番組が出ないこと）。修正前のコードでは新しい検査が落ちることを先に確かめる。上の決定を `docs/decisions/top.md` に足し、docs/notes/top-page.md を直す
3. 自己レビュー（docs/notes/self-review.md）・`regenerate-page.yml` の作業ブランチでの手動実行（dry_run・all・compare_ref＝origin/cloudflare。差の出た生成物の一覧。見込みは top/ 配下だけ。楽天の書影の取り直しによる差は分けて書く）・画面の確かめ（`/top/` を 390px と 1280px、明暗で）。ブランチ名の別名 URL でプレビューできる状態にし、cloudflare との差分の一覧をログに書いて止まる

スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる
止まる条件

* 所属の正式な書き方・誕生日・出身地を得るのに、PRP 系列の担当のファイル（`assets/pro.js`・`scripts/generate_pro_pages.py`・pro/ 配下）を読む・関数や定数を使う以外に変える必要が出た
* Worker（`workers/ask/`）のファイルを、読む以外に変える必要が出た
* 未マージの work/ ブランチ（work/1205-top を除く）が `generate_top_page.py`・`assets/top.js`・`assets/top.css` の同じ面の箇所を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く）
* 新しい外部ドメイン・新しい依存が要る
* #101 に他セッションの着手中コメントがある

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1208-TOP-46.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認・ブランチ（手順0・1）

- 「指示」欄の末尾は指示文の最後の行（「この行が指示文の最後の行です。」）と一致。同じ Chat-Ref のコミット: なし。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし
- TOP-45 の `## 報告` の状態は「中断」→ 末尾に `/ 続き: CHAT-1208-TOP-46` を足し、「判断が必要なこと」を回答済みに直した
- work/1208-top は TOP-45 の最後のログと決定でマージ済み。ローカルも origin/cloudflare の祖先なので `git merge --ff-only origin/cloudflare` で進めた（a244d01f72..0695c0865c）
- #101: ほかのセッションの着手中なし。着手中のコメントを置いた
- 未マージの work/ ブランチで `scripts/generate_top_page.py`・`assets/top.js`・`assets/top.css`・`scripts/tests/test_top_page.py` を変えているもの: work/1205-top（`generate_top_page.py`・`test_top_page.py`。除外）だけ。ほか（1103-ryo5・1115-rsc-autowrite・1130-prp-pre・1204-prp-nenpyo・1208-aic-404・1208-gdv-decisions・1208-prp-note・1208-snb）は4ファイルとも変えていない

### 前提の確かめ（手順1）

- 小見出し: 今ある明日の小見出しは「明日 · 12月9日（水）」（区切り「 · 」）。今日の分も「今日 · 12月8日（火）」にそろえた
- 道場部ゲストの2段目の元: `workers/ask/data-profile.json` の `profiles`（pro/ の生成 `ask_profiles()` が、個別ページの名前の面のチップと同じ `office_label()`〈所属の正式な書き方、「所属」シートの表〉・`joined_label`・`birthday_parts()`・`hometown_label()` で書く）。1,098名。誕生日は「8月27日」の形（値のある 1,071件はすべてこの形）、出身地は「東京都」の形（693件）。読むだけで、PRP 系列・Worker のファイルは変えていない。生成の順は `scripts/regenerate.py` の `RUN_LAST` で pro_pages → top_page、`SHARED_GENERATORS["top_page"]` にも pro_pages がある
- 楽天のクレジット: 前提の引用（webservice.rakuten.co.jp/guide/credit の "you may place them anywhere on your site or app."）による。コンテナからは届かない（TOP-45）。文と HTML は pro/ と同じ `RAKUTEN_CREDIT_HTML`・`NEW_TAB_HINT` のまま
- 今日は何の日？に使える日: TOP-45 の数えで 180日（タイトル戦の決勝 140日・書籍 77日、重なりを除く）

### 直し（手順2）

- ab3c79571d（`scripts/generate_top_page.py`・`assets/top.js`・`scripts/tests/test_top_page.py`・docs/notes の3文書）
  - 見出し「道場部ゲスト」（`DOJO_TITLE`）、0人の日の1行「今日の道場部ゲストはいません」（見出しの改名に合わせた）
  - 2段目: `dojo_note()` が「所属 · 期 · 8/29生 · 東京都出身」を作る（値の無い項目は飛ばす。誕生日が「M月D日」に読めなければ出さない）。`dojo_rows(plans, profiles, by_slug, today)` はプロフィールを名前（plans.json の現在名）で引く。`DOJO_PLACE`（本部道場）は消した。`load()` は `workers/ask/data-profile.json` を `guarded()` で読む（読めなければ警告して2段目なし）
  - 今日の小見出し: 生成は焼く日ごとに「今日 · 」（`data-day-today`）と「明日 · 」の両方を焼き、`assets/top.js` の `dayLabelShown()`（`setupDays()` から呼ぶ。テストのため書き出した）が、今日の分は今日の日だけ・明日の分は今日でない日だけ出す（生成が1日古くても見る日の今日・明日で出る）
  - 楽天のクレジット: `books_panel()` から外し、`rakuten_credit()` でページの一番下に
  - 今日は何の日？: 出来事を `onthisday_events(titles, books)`（タイトル戦の決勝と書籍だけ）にし、`episode_events()`・`KIND_EPISODE` を消した。番組の回のタプルから、今日は何の日？だけが使っていた選手の名前（5番目）を外した
- 7ba47aa3a1: 画面の確かめで、1280px でクレジットがページの左端（x=0）に出た（`.mj-lead` の中央寄せは `.mj-lead` だけに効き、その外の兄弟には効かない）。説明文の囲み `.mj-lead` の末尾に移した
- 858c2c4e85（`day_label()` への整理と旧称のコメントの直し、自己レビュー1回目の提案）・b69bf1423b（docs の参照の追記、2回目の提案）は下の表
- 修正前のコードで新しい検査が落ちることの確かめ: 検査を先に書き、修正前（0695c0865c の generate_top_page.py・top.js）で流して 8件が落ちた（ERROR 6: DojoTest 4件〈dojo_rows の引数・dojo_note が無い〉・`test_events_are_title_finals_and_books_only`〈onthisday_events が無い〉・`test_day_label_shown_for_today_or_tomorrow`〈dayLabelShown が無い〉、FAIL 2: 書籍の面の下にクレジットがある・ページの一番下に無い）
- 既存の検査で番組を出来事に使っていたもの（`test_day_events_are_past_years_of_the_same_day`・`test_same_player_once_a_day_and_old_names`）は、番組の出来事をタイトル戦・書籍に替えた
- テスト: `python3 -m unittest discover -s scripts/tests` → OK（2829件、ca4c8c0375 で）

### 自己レビュー（docs/notes/self-review.md）

1回目（対象 `git diff origin/cloudflare...HEAD -- scripts/ assets/ docs/notes/ top/`、レビュー中に 7ba47aa3a1 まで）:

| 指摘 | 扱い |
|---|---|
| top/index.html が 7ba47aa3a1 の前の生成のまま（クレジットが `.mj-lead` の外）（要修正） | 直した（作業ブランチで top_page を生成し直した 174f97b8db） |
| 旧称「道場ゲスト」がコメントに残る（assets/top.js・assets/top.css・scripts/tests/test_player_parts.py）（提案） | 直した（858c2c4e85。下の2回目の対象） |
| 今日の小見出しの組み立てが `day_label()` と二重（提案） | 直した（858c2c4e85。`day_label(date, text, today_label=False, shown=False)`） |
| 番組を出来事から外したことの検査が関数の有無を見るだけ（提案） | 意図どおり（`onthisday_events()` の引数が番組を持てない形で、検査はその出力の種類を見ている） |

2回目（対象 `git diff 2dd16532d8 174f97b8db`）:

| 指摘 | 扱い |
|---|---|
| docs/notes/top-page.md の面の並びの8番（説明文）にクレジットが書かれていない（提案） | 直した（docs のみ。b69bf1423b） |

- 2回目の確かめ: `day_label()` の既定の引数で誕生日の面の出力が変わらないこと（旧と新を同じ入力で比べて一致）、top/index.html が今の生成スクリプトの組み立てと合うこと

### 生成・比べ・画面の確かめ（手順3）

- 起動前のスプレッドシートを読み書きする実行: 別のセッションの「SNS ブックの更新」（work/1208-snb、48004759349）が動いていたので終わるのを待った（06:45 に完了）。「候補の調べもの」（47899610594）は動き続けていたが、regenerate が使う鍵は読み取り用（`SHEETS_READER_SA_KEY`）だけでシートに書かないので起動した（TOP-40 の回答と同じ扱い）
- top_page の生成（dry_run=false、作業ブランチ）: run 48004975148 → 2dd16532d8、run 48006404610 → 174f97b8db（`chore: regenerate top/`）。ログ: 道場部ゲストの行 7件、書籍 108冊（表紙あり 70冊）、今日は何の日？の出来事 352件・焼く日のうち出来事のある日 4日
- 比べ（dry_run・all・compare_ref＝その時点の origin/cloudflare）:
  - run 48005243289（e4499c5310、compare_ref 0ce2acd7ed）: `compare: 差分なし`
  - run 48006567758（174f97b8db、compare_ref 6af21306b8）: `compare: 差分なし`。楽天の書影は取り直した（書影あり 70冊 / 無し 38冊）が、ワークフローが比べる側にも写すので取り直しの差は出ない（除いたファイルなし）。生成し直して中身の変わるファイルはどちらの木にも無く、cloudflare との生成物の差はコミット済みの top/index.html だけ
  - その後の取り込み（6af21306b8 以降）で入ってきたのはログだけ
- 画面（Playwright、手元の http.server で作業ブランチの top/。外部の画像は代わりの画像に差し替え）: 390px・1280px × 明暗、日本時間 12/8・12/9（生成が1日古い場合）・12/12 の7通り
  - 12/8: 面の並び（お気に入りの予定・道場部ゲスト・誕生日・書籍・番組。今日は何の日？は出来事が無い日なので隠れる）。道場部ゲストは「今日 · 12月8日（火）」「明日 · 12月9日（水）」と2人、2段目はどちらも4項目
  - 12/9: 小見出しは「今日 · 12月9日（水）」「明日 · 12月10日（木）」に切り替わる。今日は何の日？が出る（2件）
  - 12/12: 道場部ゲストは今日も明日もいないので面を隠す
  - クレジットは説明文と同じ列の一番下（390px・1280px とも）。JS のエラー 0、横のはみ出しなし（7通りとも）
- プレビュー（ブランチ名の別名 URL。URL は最終報告にだけ書く）: `/top/` の `<h2>` が「お気に入りの予定・道場部ゲスト・誕生日・書籍・番組・今日は何の日？」、道場部ゲストの面に「本部道場」なし、クレジットは `.mj-lead` の中の最後

### cloudflare との差分（`git diff --name-only origin/cloudflare...HEAD`、ca4c8c0375）

`assets/top.css`（コメントのみ）・`assets/top.js`・`docs/logs/CHAT-1208-TOP-45.md`・`docs/logs/CHAT-1208-TOP-46.md`・`docs/notes/design.md`・`docs/notes/static-generation.md`・`docs/notes/top-page.md`・`scripts/generate_top_page.py`・`scripts/tests/test_player_parts.py`（コメントのみ）・`scripts/tests/test_top_page.py`・`top/index.html`（と、この後のコミットで `docs/decisions/top.md`）

## 報告

- 状態: 判断待ち / 続き: CHAT-1208-TOP-47
- ブランチ: work/1208-top
- ログ: https://github.com/retroeater/mj/blob/work/1208-top/docs/logs/CHAT-1208-TOP-46.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1208-top
- 確認用URL: プレビューあり（URL は最終報告）。確認したページ: `/top/`。この版の印: 2つ目の面の見出しが「道場部ゲスト」で、名前の下に「本部道場」が無い
- マージ: 未（指示のとおりプレビューで止まる。チャット側がプレビューを見てから平野さんに聞く）
- issue: #101
- 判断が必要なこと: なし（回答済み。2026-12-08、平野さん: 道場部ゲストは「今日」と「次回」〈今日より後で次にゲストのいる日。小見出し「次回 · 1月5日（月）」〉を出す。今日が0人の日は「今日の道場部ゲストはいません」の1行〈この文のまま〉の下に次回を出す。直したうえで cloudflare へマージしてよい）
- 未確認の項目:
  - 実機のブラウザでの見え方（手元の Playwright とプレビューの HTML までを見た。X・楽天の画像は代わりの画像で見た）
  - 楽天のクレジットの案内のページ（コンテナから届かない。チャット側の引用による）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 8835cac0）: https://github.com/retroeater/mj-logs/tree/main/guide/8835cac0

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/8835cac0/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/8835cac0/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/8835cac0/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/8835cac0/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/8835cac0/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/8835cac0/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/fee69778.md
