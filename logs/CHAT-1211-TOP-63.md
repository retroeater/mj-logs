# CHAT-1211-TOP-63

- 着手日時: 2026-12-10
- 対象issue: #734
- ブランチ: work/1211-top
- 着手時HEAD: 7ad3a271

## 指示

【Claude作成】Claude Code 向け指示：navbar.js が古いナビを書かずに、帯のナビの項目を JS のデータで持つ形にする（見た目は変えない。古いナビの片付けの①）
Chat-Ref: CHAT-1211-TOP-63
マージ: 承認済み（チャットで）。ただし下の「止まる条件」を1つでも満たせばマージせず止まる
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1211-top の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1211-top を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
navbar.js は今、古い黒地のナビを `document.write` で書き、直後に `mjNavBand()` がその HTML（`.nav-link`・`.dropdown-item`）から項目を拾って帯のナビに置き換えている。古いナビを書かずに、帯のナビの項目を navbar.js の中の JS のデータとして持つ形に直す。見た目と ≡ のメニューの中身は変えない。古いナビ向けの `style.css` の規則と、ほかの JS・生成スクリプトのコードの片付けは、この指示の後の②（別の指示）で行う。

### 決定（2026-12-11、平野さん）
- 古いナビの片付けは2本に分ける。①（この指示）は navbar.js の作りだけを変え、見た目は変えない。②で `style.css`・JS・生成スクリプトに残った古いナビ向けの規則とコードを消す（1本にまとめる案は採らない）
- この指示は、下の「止まる条件」をすべて満たさなければ、プレビューを見ずに cloudflare へマージしてよい（マージの可否を単独で聞いた答え）

### 前提（チャット側。平野さんの決定ではない）
- 依頼の元: SRV の系列からの伝言（2026-12-10）。古いナビの片付けは navbar.js の受け持ちの TOP が行う（docs/decisions/site-review.md の CHAT-1210-SRV-22 の節。要確認）。SRV の `style.css` への Bootstrap の規則の移し（CHAT-1210-SRV-23〜25）は cloudflare に入った（2bfe08a16f。CHAT-1210-SRV-25 のログの `## 報告`）
- CHAT-1210-SRV-21 のログの `## 報告` によれば、古いナビのまま見えるページは0（全ページで帯のナビに置き換わる）。帯の `<nav>` に `navbar`・`navbar-expand-lg` のクラスが残っている
- チャット側が 2026-12-11 に origin/cloudflare（0a7e2d9c）で読んだ形（要確認）:
  - navbar.js: `showSearchIcon`・`searchIconHtml`（`#searchBoxes` を開閉する古い虫眼鏡）→ `document.write` で古いナビ（`.navbar-nav` の `.nav-item`、番組・リソース・良栄はドロップダウン）→ `newNavCurrent` の分岐 → `mj-nav-race`・`mj-nav-only-page` の印 → `.mj-nav-new` と `aria-current` → `mjNavBand(nav, current)` が `window.mjNavItems` を作り、`nav.replaceChildren(logo, actions)` で帯にして `/assets/nav.js` を読む → 末尾に `nav.navbar a[role="button"]` の Space キーの処理
  - `assets/nav.js` の冒頭のコメントは「項目は navbar.js の document.write の1か所から読み」
  - navbar.js を文字列として読むテストがある: `scripts/tests/test_navbar.py`（項目）・`scripts/tests/test_new_site_column.py`（分岐の正規表現）
- 未マージの work/ との重なり（チャット側が 2026-12-11 に見た結果）: navbar.js・`assets/nav.js` を変えている未マージのブランチは無かった。`style.css` を変えているのは work/1210-fcs（昇降級予測の規則の追加）と work/1204-prp-nenpyo だが、この指示は `style.css` を変えない
- チャット側の判断:
  - 帯は、今と同じく `<body>` 直下の `<script>` の位置に同期で書く（後から差し込むと、一瞬ナビの無い画面が出るため）。`document.write` で帯の骨組み（ロゴ・AI 検索・≡ のボタン）を書く形でも、`document.currentScript` の前に DOM で差し込む形でもよい。実物に合わせて選び、選んだ理由をログに書く
  - 項目のデータは navbar.js の1か所に置く（≡ のメニュー・`aria-current` の印・`window.mjNavItems` は、そこから作る）。`window.mjNavItems` の形（`label`・`href`・`target`・`current`・`children`）は変えない
  - 帯の `<nav>` が今持っているクラス（`navbar`・`navbar-expand-lg`・`mj-nav-new`・`mj-nav-band`）は、この指示では残す（`style.css` と `table.js` などが `nav.navbar` を頼るため。外すのは②）
  - `newNavCurrent` が空になるページ（今は古いナビのまま見えるはずのページ）は、SRV-21 の調べでは0。①の後は、空でも帯のナビ（印なし）を出す形にしてよい。ただし、空になるページが実物で1つでもあれば止まる（下の「止まる条件」）
  - 古い虫眼鏡（`searchIconHtml`・`showSearchIcon`）と、`nav.navbar a[role="button"]` の Space キーの処理は、古いナビと一緒に navbar.js から消す。ページ側の `data-search="off"` の属性・`#searchBoxes`・`style.css` の規則・`scripts/lib/page.py` のコメントは②で扱うので、この指示では触らない

## 手順
1. 上の「前提」の navbar.js・`assets/nav.js` の形と、CHAT-1210-SRV-21・25 の報告を実物で確かめ、食い違えば止まる。`git branch -r --no-merged origin/cloudflare` で、navbar.js・`assets/nav.js` を変えている未マージの work/ が無いことを確かめる。`newNavCurrent` が空になるページが無いことを、方法を決めて確かめる（例: 全 HTML の `<body>` の class とパスを、分岐の条件に当てる）。方法と結果（空になるページの一覧。0件ならそう書く）をログに書く。変える前の確かめの材料（下の 3 の比較の前の側）も、ここで取る
2. navbar.js を直す（上の「チャット側の判断」のとおり）。navbar.js を読むテスト（`test_navbar.py`・`test_new_site_column.py` など）を新しい形に合わせて直す。足したテスト・直したテストは、確かめる対象を外すと落ちることを確かめる。`assets/nav.js` は、冒頭のコメントの「document.write の1か所から読み」だけを今の形に直す（動きは変えない）。docs/notes/ の navbar.js の作りの記述（docs/notes/static-generation.md「navbar.js と検索欄」、docs/notes/design.md「共通ナビ（新しい形）」など。実物で探す）のうち、この指示で変わる所を直す（②で変わる所は直さない）
3. 確かめる:
   (a) `python3 -m unittest discover -s scripts/tests` がすべて通る
   (b) 代表ページ（SRV-23〜25 と同じ代表13ページ。無ければ、帯のナビの分岐ごとに1ページ以上〈トップ・pro/・houou/・ouka/・jwrc/・wrcr/・saikyo/ の新旧・title/・live/ のトップと個別・番組・log/・辞書・calendar/・about/・牌効率・良栄の成績・404〉）を、明暗×390px・1280px で、前後のスクリーンショットを撮って比べる。同じコードを2回撮った差（ノイズ）と同じか、それより小さい差だけなら可。≡ のメニューを開いた画面と AI 検索の欄を開いた画面も、少なくとも390px・明で前後を比べる
   (c) 上の代表ページすべてで、`window.mjNavItems` を JSON にして前後で一致する（ずれた項目は全件ログに書く）
   (d) `git diff origin/cloudflare...HEAD --stat` の変更が、navbar.js・`assets/nav.js`（コメント1か所）・scripts/tests/・docs/notes/・docs/decisions/・docs/logs/ だけ
   (e) 差分を新しい文脈のサブエージェントに1回レビューさせる（docs/notes/self-review.md。観点: 見た目と ≡ のメニューの中身が変わらないこと、帯を書く時機〈一瞬ナビの無い画面が出ないか〉、`newNavCurrent` の分岐の取りこぼし、テストが確かめる対象を外すと落ちること）。要修正が出たら直さずに止まる
   すべて満たしたら、CLAUDE.md「ブランチ運用」の手順で cloudflare へマージする。マージの後、#734 に「①（navbar.js の作り）を済ませた。②（style.css・JS・生成スクリプトの古いナビ向けの規則とコードの片付け）は TOP が続けて行う」旨をコメントする（`#searchBoxes` 向けのコードは②で扱うので、SRV の段4以降で重ねて触らなくてよい、と添える）

## 止まる条件
- 「前提」の navbar.js・`assets/nav.js`・SRV のログの形が実物と食い違う
- `newNavCurrent` が空になるページが1つでもある（一覧を書いて止まる。直さない）
- 3 の (a)〜(e) のどれかを満たさない（(b) で差がノイズを超えたら、差の出たページ・幅・明暗・範囲を書いて止まる）
- `style.css`・`table.js`・生成スクリプト・ページの HTML など、3 の (d) の範囲の外を変える必要が出た（マージせずに止まる）
- 未マージの work/ ブランチが navbar.js・`assets/nav.js` の同じ箇所を変えている（`style.css` だけを変えているブランチでは止まらず、ログに書く）
- #734 に、ほかの系列の着手中のコメントが解除されずに残っている
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1211-TOP-63.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 7ad3a271）: https://github.com/retroeater/mj-logs/tree/main/guide/7ad3a271

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/7ad3a271/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/7ad3a271/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/7ad3a271/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/7ad3a271/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/7ad3a271/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/7ad3a271/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/7ad3a271.md
