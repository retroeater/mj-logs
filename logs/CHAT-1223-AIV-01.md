# CHAT-1223-AIV-01

- 着手日時: 2026-12-23
- 対象issue: なし
- ブランチ: work/1223-aiv
- 着手時HEAD: 43ce22eb

## 指示

【Claude作成】Claude Code 向け指示：AI に読み違えられる HTML の直し3点（写真代わりの頭文字・優勝の無い選手の「獲得タイトル」・歴代優勝者の年）（プレビューで止まる）

Chat-Ref: CHAT-1223-AIV-01

マージ: 判断待ちで止まる

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-aiv を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-aiv の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1223-aiv を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
AIO の改善案20個（2026-12-22 のチャット、識別子 AIV）の3・4・5。HTML の文字だけを読む AI やクローラーが、選手名・優勝の有無・優勝の年を正しく読み取れるようにする。

### 決定（2026-12-23、平野さん）
- 案3: 写真代わりの頭文字を HTML の本文から外し、CSS で描く（採用）
- 案4: 決勝には出たが優勝の無い選手について、説明文と面の見出しの「獲得タイトル」を直す。見出しは「決勝進出」に変える（採用。docs/decisions/pros.md の PRO-05 の仮置き G2〈優勝0回でも「獲得タイトル」の下に「すべての決勝進出」の1行だけ〉の見出しを置き換える）
- 案5: 大会ごとの歴代優勝者の一覧に年を足す（採用）
- 同じ20案の残りへの回答（この指示では作らない。docs/decisions/aio.md に記録する）: 2（Search Console の生成 AI レポートを月次で見る）・12（AI での言及の計測の再開、#230）・19（選手の構造化データに職業や受賞歴）は採用。7（大会トップに現状の一文）・8（選手ページの説明文を事実の要約に）・9（歴代一覧に決勝の2〜4位）・10（選手ページに通算成績と順位）・11（大会の説明文）・13（順位変動の最終順位の静的な表）・15（記録集のページ）は検討。17（一次情報のコラム）は却下

### 前提（チャット側。平野さんの決定ではない）
- 確かめた版は cloudflare の 43ce22eb。関数・行は動くので、実物で確かめ直す
- 記録の補足: 案2 は、#304 の (1) に「生成 AI」レポートのページ別の表示回数が既にある。残るのはクリックを足すかだけなので、この指示では #304 を変えない。案1・6・14・16・18・20 は確認中なので記録しない
- 案3:
  - 今は `<span class="… is-initial" …>荒</span>` の直後に名前の要素が続き、タグを落とした文字が「荒荒正義」になる
  - 生成で頭の1字を中身に書いている所（is-initial の検索で見つけた分）: `scripts/generate_pro_pages.py` の `photo_html()`、`scripts/generate_houou_pages.py` の `avatar_html()`、`scripts/generate_title_pages.py` の `photo_card_html()`・`row_avatar_html()`、`scripts/generate_saikyo_pages.py`（483・696行付近）、`scripts/generate_live_pages.py`（939行付近）、`scripts/lib/wayhome.py` の `card_photo_html()`。ほかに無いかも確かめる
  - 直し方の案: `player_photo_html()`（`scripts/lib/wayhome.py`）と同じく、中身を空にして `data-initial` に持たせ、CSS の `::before { content: attr(data-initial) }` で描く。`role="img"`・`aria-label`・`aria-hidden`・`data-slug` は今のまま残す
  - CSS は、`.mj-saikyo-photo`・`.mj-title-holder-photo` には `[data-initial]::before` の規則が既にある。`.mj-saikyo-n-avatar`・`.mj-houou-avatar`・`.mj-houou-suggest-photo`・`.mj-houou-player-photo`・`.mj-pro-photo` で、同じ字が同じ位置に出るようにする。`style.min.css` も決まりのとおり作り直す
  - 画面の JS が後から作る丸（`assets/*.js` の textContent）は、HTML の本文に入らないので変えない。JS が作った丸と生成した丸が、同じ見た目のまま並ぶことを確かめる
- 案4:
  - 該当は、「獲得タイトル」の面のある298人のうち179人（2026-12-23 に pro/ の生成物を数えた値。シートの変化で動く）。例は pro/ryoei.hirano.30/ と pro/taku.ayukawa.19/
  - 直す所は `scripts/generate_pro_pages.py` の `description_of()`（`held` の「獲得タイトル」の条件）と `titles_panel()`（見出し）。優勝の無い人は、どちらも「決勝進出」にする。description・og:description・ページ末尾の段落が同じ関数から出ることを確かめる
  - 「すべての決勝進出（N件）」の行・行き先・面の位置・面の id は変えない。優勝のある人と、決勝に出ていない人の表示は変えない
  - AI 検索のプロフィール（`ask_profiles()`・`workers/ask/`）は変えない
- 案5:
  - 対象は `scripts/generate_title_pages.py` の大会ページ（`taikai_holders()` → `row_html()`）だけ。期ページの行は変えない
  - 年は `period_year()`（決勝日の年、無ければ西暦の期の数字、どちらも無ければ空）を使う。期が西暦の大会（麻雀日本シリーズなど）は同じ数字が2回並ぶので足さない。年が空の期には何も出さない
  - 出し方の案: 行の右端（› の手前）に灰色で「2026年」。期ページの順位と同じ部品（`.mj-saikyo-n-place`）の見た目にそろえる。期の列を広げて「第42期（2026年）」とする形は、360px で名前の幅が狭くなるので第2案とする
- この指示の識別子 AIV は、chat-ids と logs/ に無いことを確かめて選んだ

## 手順
1. 受け入れの検査を先に書き、直す前のコードで落ちることを示す: (a) 生成した HTML の `.is-initial` の中身が空で `data-initial` がある (b) 優勝の無い人の説明文と見出しに「獲得タイトル」が出ず「決勝進出」が出る。優勝のある人は今と同じ (c) 大会ページの行に年が1回だけ出て、西暦の期には足されない。続けて案3・4・5を入れ、頭の1字を期待している既存のテストも直す
2. 影響するページの生成物を作業ブランチに入れ、プレビューで見えるようにする（シートの鍵が無いときの作り方は docs の決まりに従う）。直す前と後の差分を種類に分けて数え、想定外の行は全部ログに書く。sitemap の lastmod が動くページの数も書く
3. 撮り比べる。案3 は、頭文字の丸・四角のある型ごと（pro/ のトップと個別、鳳凰戦のランキング、タイトル戦の大会ページと入口、最強戦の行とカード、放送対局、番組の各話）に直す前と後を比べ、字・位置・大きさが同じことを確かめる。案5 は 360・390・1280px と文字の拡大 200% で、いちばん長い名前の行の折り返しと切れを見る。WebKit の 390px を入れ、無ければ docs/notes/cloud-sessions.md「WebKit（Safari 相当）で撮る」のとおり入れて試す。案4・5 の画像は作業ブランチの `docs/logs/CHAT-1223-AIV-01/` に置く。docs/notes/pro-pages.md・title-pages.md・design.md の当たる行を直し、自己レビュー（docs/notes/self-review.md）を受けてから止まる

## 止まる条件
- 前提の関数・要素が実物に無い
- 同じ論点の open issue か、着手中のコメントがある
- 案4 の対象が 179人から ±5人を超えてずれる
- 案3 で、頭文字の字・位置・大きさ・色が直す前と変わる型が残る（その型だけ外して進め、外した型と理由を報告に書く）
- 差分が次のほかに出る: 頭文字の span の中身と `data-initial`、優勝の無い人の説明文と見出し、大会ページの年、それに伴う CSS・テスト・docs・sitemap の lastmod、シートの変化で説明できる行
- （未マージの work/ ブランチとの重なり）未マージの work/ ブランチが、上に挙げた関数・CSS の規則の同じ行を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。重なる案だけ外して進め〈外したものと理由を報告に書く〉、全部が重なるときだけ止まる）。タイトル戦の入口の写真カードは CHAT-1223-UIX-02 が変えていると知っている

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（氏名と優勝の有無を結びつけた一覧は書かず、人数だけにする。例に挙げた2人は書いてよい）
- 上の決定を docs/decisions/aio.md に記録し、案4 は pros.md、案5 は title.md にも書く。pros.md の G2 に置き換えの印を付ける
- マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-AIV-01.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 指示欄の末尾は指示文の最後の行と一致。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）の欠けなし
- 識別子 AIV・同じ Chat-Ref: 全ブランチのコミットと docs/logs の履歴に無し。work/1223-aiv はローカル・リモートとも無く、origin/cloudflare（43ce22eb）から作った
- 指示文が着手・コメント・クローズの対象にする issue は無い（#230・#304 は参照だけ）。同じ論点の open issue も見つからない（「頭文字」「獲得タイトル」「決勝進出」「歴代優勝者 年」「data-initial」「AIO」で検索。題と更新日で見た）
- 4文書のうち CLAUDE.md 22,315・handover.md 22,336 バイト（この指示では触らない）
- 未マージの work/ との重なり（同じ行は無いので3案とも進めた）
  - work/1223-uix（CHAT-1223-UIX-02）: `photo_card_html()` の引数・帯と `.mj-saikyo-name`・`.mj-title-holder-name` を変更。頭文字の行・規則とは別の行
  - work/1222-uix: `generate_pro_pages.py` の `row_link()` など。1222-pfm: `generate_live_pages.py` の検索（作業中に cloudflare へマージされた）。1221-eks・1221-top・1204-prp-nenpyo: 別の箇所
- 前提の確かめ: 挙がった関数・クラスはすべて実物にある。案4 の対象は生成物を数えて、面のある298人のうち179人（指示文と同じ）。頭の1字を中身に書く所は、挙がった分のほかに無い（`pro/sns/` は `houou` の `avatar_html()` を使うので同時に直る）

### 直したこと

- 案3: 生成の8か所で字を `data-initial` に移し、`style.css` の既にある `[data-initial]::before` の規則に4クラス（`.mj-saikyo-n-avatar`・`.mj-houou-avatar`・`.mj-houou-suggest-photo`・`.mj-houou-player-photo`）を足した。`.mj-pro-photo` は `.mj-houou-player-photo` と必ず一緒に付くので足していない
- 案4: `titles_heading()` を足し、`description_of()` と `titles_panel()` が使う。description・og:description・末尾の段落は同じ関数から出る（検査で3回出ることを確かめる）
- 案5: `Holder.year` を足し、`taikai_holders()` だけが入れる。部品は `.mj-saikyo-n-place`
- 指示文に無い追加（案5）: 文字の拡大 200% で名前が1字ずつ縦に折れた（5字の名前が5行、行の高さ 288px）ので、面の幅が 19rem 以下のときだけ年を次の段の右端へ回す規則（`@container`）を足した。字の大きさ 100% では 360px でも当たらない

### 検査

- 新しい `scripts/tests/test_text_only_reading.py`（11件）を先に書き、直す前のコードで 21 の失敗（subTest を含む。案3・4・5の検査がすべて落ち、「優勝のある人」「決勝に出ていない人」「西暦の期」「期ページの行」の変えない側は通る）。直した後は通る
- 既存のテストで期待値を変えたもの: 字の置き場所（決定の案3）で test_live_pages・test_x_images・test_pro_pages・test_mtsuku・test_pro_broken_images・test_title_years・test_saikyo_pages・test_study・test_exam、語（決定の案4）で test_pro_pages の2つ
- 生成物を入れた後の全件: `run_tests_parallel.py` 3840件 OK、`node --test scripts/tests/js/*.test.js` 375件 pass、`workers/*/test` ask 416・hit 16・pros-redirect 7・scheduler 47 件 pass（失敗0）

### 生成物と差分

- `regenerate-page.yml` を作業ブランチで手動実行（run 51106787972: 12ページ、run 51107081567: pro_sns）。どちらも success
- 直す前（43ce22eb）との差分の種類:

| 種類 | 行 | ファイル |
|---|---|---|
| 頭文字の span（中身 → `data-initial`） | 2,128 | 1,487 |
| 「決勝進出」説明文（3か所ずつ） | 537 | 179 |
| 「決勝進出」見出し | 179 | 179 |
| 大会ページの年（1行に全部の期が入る。うち11ファイルは頭文字と同じ行） | 19 | 19 |
| sitemap の lastmod | 1,670 | 6 |
| 想定外（下） | 119 | 29 |

- 想定外の119行は、すべて生成した日が 12-22 から 12-23 に進んだ分: サイトのトップ `index.html` の「今日・次回」と「今日は何の日？」、`pro/marks.json`（今日の誕生日）、`pro/plans.json` と、12-22 の予定が終わった選手13人の個別ページ・`plans.ics`（予定の行、予定が無くなった人の面・説明文の「今後の予定」）。
  コードの変更でないことは、同じ日に今のコードで再生成された cloudflare（2df2b86aab・a94f587d06）との比べで確かめた: `pro/`・`index.html` の想定外の行は 0。残る違いは cloudflare 側の新しい変更（`live/`・`log/`・`quiz/` など）だけ
- 年: 21大会・368行のうち 345行に1回ずつ。残る23行は期が西暦の2大会（日本シリーズ・女流日本シリーズ）。年が空の期は無かった
- 全 HTML で、`.is-initial` の中身に字が残る所・`data-initial` の無い所は 0
- all の dry_run（`compare_ref: origin/cloudflare`、run 51107796909）: 変わったのは日付で動く4件（クイズ3・予定のデータ1）だけ。`compare` の「差分なし」はこの4件どうしの比べで、生成物全体の新旧の比べではない（両方のブランチの生成物が最新だと、変わらないファイルは比べる対象に入らない）。新旧の比べは上の表で見た
- 作業ブランチは cloudflare の後ろにいる（PFM-02 のマージなど）。`git merge-tree` では衝突なし。`live/index.html` は PFM-02 で形が変わったので、マージの指示で取り込んだ後に live_pages を生成し直す

### 撮り比べ

- 案3（Chromium、390px 明・暗、360px、1280px の4通り × 16ページ: pro/ のトップ・個別・sns、鳳凰戦・女流桜花・WRC・WRC-R・最強戦のランキング、title/ の大会ページと入口、最強戦の日・対戦・卓、放送対局、Mつく、サイトのトップ）。
  外の写真を全部読めなくし、JS が作る丸と CSS が描く丸を同じ画面に並べた。直す前の HTML に案3だけを当てた比べで、丸の字・位置・大きさ・字の大きさ・色は全ページ・全幅で同じ、画素も同じ（二重・空の丸 0。例: pro/ のトップは1,097個のうち CSS 252・JS 845）。
  画素が違ったのは `saikyo/vs/` の1枚だけで、直す前どうしでも違いが出るページの揺れ（丸の値は同じ）
- 案3（WebKitGTK 2.52.6、390px）: 個別・ランキング・大会ページ・入口・最強戦の日と卓・放送対局・Mつくで、丸の字・位置・大きさが同じ。画素の差は、案4の見出しと案5の年の範囲だけ
- 外した型は無い
- 案5（21大会の368行を全部測った）: 360・390・1280px は折り返し・切れ・はみ出しとも0、行の高さは 56px のまま。いちばん長い6字の名前も360pxで1行。拡大 200% は切れ・重なり0で、名前が2行に折れる行の数は直す前と同じ（360px 293行・390px 73行）。年は次の段
- 画像（左が直す前、右が後）: `docs/logs/CHAT-1223-AIV-01/` の `title-houou-360-100-200.jpg`・`title-houou-390-100-200.jpg`（100% の前後、200% の前後）・`title-houou-1280.jpg`・`pro-titles-390.jpg`（例の2人）・`webkit-390.jpg`
- プレビュー: Workers Builds は success。個別ページ・大会ページ・最強戦の卓・`style.min.css` の4つが 200 で手元と同じ中身

### 自己レビュー（サブエージェント、往復1回）

要修正は無し。提案2件はどちらも反映した（文書とコメントだけ。`style.min.css` と生成物は変わらない。反映後に新しい検査11件が通る）。

| 指摘 | 扱い |
|---|---|
| 320px では字の大きさ 100% でも年が次の段へ回る。文書とコメントは「文字を大きくしたときだけ」と書いている | `docs/notes/title-pages.md` と `style.css` のコメントを「面の幅が 19rem 以下のとき（文字の拡大か、320px ほどの狭い画面）」に直した |
| `test_no_generator_writes_letter_in_body` は、`is-initial` と中身が同じ行にある形しか見ない | 上限を `簡略化:` のコメントで残した |

- レビューが描いていないと書いた入口の検索結果（`/title/?q=荒`）を、直す前後で撮り比べた。行の位置・大きさは3幅とも同じ。390・1280px は画素も同じ。360px は直した後の3回のうち1回だけ、丸の範囲の43画素が各色 1/255 以内で違った（残り2回は直す前と同じ）。目に見えない大きさなので、描画の揺れと見た（直す前の3回では同じ揺れは出ていない）
- all の dry_run（run 51107796909）は最後まで success

## 報告

- 状態: 判断待ち
- ブランチ: work/1223-aiv
- ログ: https://github.com/retroeater/mj/blob/work/1223-aiv/docs/logs/CHAT-1223-AIV-01.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1223-aiv
- 確認用URL: プレビューあり（URL は最終報告）。見るページは `/title/houou/`（印: 第42期の行の右端に灰色の「2026年」）と、`/pro/ryoei.hirano.30/`・`/pro/taku.ayukawa.19/`（面の見出しが「決勝進出」）
- マージ: 未（平野さんの判断待ち）
- issue: なし
- 判断が必要なこと:
  - 案3・4・5をマージしてよいか。3案とも入れた。外した型は無い
    - 案3: 丸の字・位置・大きさ・色は、撮り比べた全ページで直す前と同じ
    - 案4: 優勝の無い179人の説明文と見出しが「決勝進出」になった
    - 案5: 21大会の345行に年が付いた。期が西暦の2大会（23行）には付けていない
  - 指示文に無い追加を1つ入れた: 幅が足りないとき（文字の拡大か、320px ほどの狭い画面）は、年を名前の次の段の右端へ回す。回さないと、文字の拡大 200% で名前が1字ずつ縦に折れるため
  - 差分の「想定外」が119行（29ファイル）ある。シートの変化ではなく、生成した日が1日進んだ分（今日の誕生日・終わった予定など）と確かめたので、止めずに進めた。内訳は「経過」の「生成物と差分」
  - マージの指示では、cloudflare を取り込んだ後に live_pages の再生成が要る（作業中に cloudflare 側で放送対局のページの形が変わったため。今の時点で衝突は無い）
- 未確認の項目:
  - iPhone の実機の Safari での見え方（WebKitGTK の 390px では確かめた）。平野さんがプレビューを見るときに、大会ページの丸と年を見れば済む
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 52785d34）: https://github.com/retroeater/mj-logs/tree/main/guide/52785d34

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/52785d34/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/52785d34/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/52785d34/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/52785d34/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/52785d34/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/52785d34/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/52785d34.md
