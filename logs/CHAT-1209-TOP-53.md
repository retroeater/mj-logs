# CHAT-1209-TOP-53

- 着手日時: 2026-12-09
- 対象issue: #101
- ブランチ: work/1209-top
- 着手時HEAD: abdbf037aa

## 指示

【Claude作成】Claude Code 向け指示：新しいトップ（#101）の公開の変更を、今の cloudflare から作り直してプレビューで止まる Chat-Ref: CHAT-1209-TOP-53 マージ: 判断待ちで止まる（cloudflare へはマージしない。チャット側がプレビューを見てから、平野さんにマージの可否を聞く） 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1209-top を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1209-top の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1209-top を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
未公開の新しいトップ top/ を、サイトのトップ（`index.html`、URL は `/`）として公開する準備をする。前の公開のブランチ work/1205-top（CHAT-1205-TOP-28・29・CHAT-1206-TOP-38、判断待ち）は cloudflare から大きく離れたので使わず、その差分を手本に、同じ変更を今の cloudflare のコードに当て直す。あわせて小さい直し（楽天のクレジットの span、TOP-44・TOP-47 の自己レビューの提案6件）を入れる。マージはせず、プレビューで止まる。
決定（2026-12-09、平野さん）

* 新しいトップ（#101）は、告知を待たずに、いまできているところまでを最速で公開する。告知アニメーションと「はじめての方へ」は、公開の後で追加する（包括レビューのチャット〈系列 SRV〉で決め、伝言で TOP に渡った。平野さんの言葉:「B、告知アニメ・『はじめての方へ』は後で追加する、いまできているところまでを最速で公開する、伝言をお願いします」）
* 公開の変更は、work/1205-top に cloudflare を取り込んで衝突を解くのではなく、今の cloudflare から新しいブランチで作り直す（TOP のチャットで、案 A）
* 共通ナビのロゴ「R」の行き先を `/index.html` から `/` に替える（案 A）
* 小さい直しは全部この指示に入れる: 楽天のクレジットの span と、TOP-44・TOP-47 の自己レビューの提案6件（案 B）
* 公開は今日（2026-12-09）すぐ進める（案 A）。マージは、チャット側がプレビューを見た後に別に聞く
* 60秒のアニメーション（2026-12-09、初版を見て）: 「観る雀」「打つ雀」のくだりは削除。流れは AI 検索「現鳳凰位は？」→ 白鳥翔 → 白鳥翔について8つの面がつながる → お気に入りに登録 → カレンダーも登録 → 推しの情報が自動的に自分のところに次々と流れ込む → ラストの引きにつながる。3D フラクタル・流体・重力・衛星軌道など計算可能なアニメーションモデルを取り入れ、リアリティのある世界観・表現にする（動画はチャットの中で作っており、リポジトリには入れない）

前提（チャット側。平野さんの決定ではない）
チャット側が 2026-12-09 に mj の clone で確かめたこと（cloudflare 9133c11b6、work/1205-top 5bc45ebef の時点）:

* work/1205-top と cloudflare の merge-base から work/1205-top までの差分（`git diff $(git merge-base origin/cloudflare origin/work/1205-top) origin/work/1205-top --stat`）が、公開の変更の手本になる。中身は次のとおり
   * `scripts/generate_top_page.py`: 出力先を top/ から `index.html` に（`OUTPUT_DIR`・`OUTPUT_NAME` を `OUTPUT = REPO_ROOT / "index.html"` と `DATA_DIR = REPO_ROOT / "top"` に）、`ASSET_PREFIX` を `""` に、`PAGE_URL` を `SITE_URL` に、`NOINDEX_TAG` を外す、`PageMeta` に `canonical=PAGE_URL` を足す。誕生日の JSON は `top/birthdays.json` のまま（`BIRTHDAYS_URL` は `/top/birthdays.json` のまま。理由は CHAT-1205-TOP-28 のログの「top/ 配下のデータの置き場所」）
   * `scripts/regenerate.py`: `OUTPUT_OVERRIDES["top_page"]` を `"index.html top/"` に
   * `navbar.js`: `/top/` の分岐を `location.pathname === '/' || location.pathname === '/index.html'` に
   * `_redirects`: `/top /top/ 301` と `/top/ /top/index.html 200` を、`/top / 301` と `/top/ / 301` に（完全一致なので `/top/birthdays.json` には当たらない）。先頭の `/ /index.html 200` は消さない
   * `.github/workflows/check-assets.yml`: top/ の許可のコメントを直す
   * 消すもの: `top/index.html`、古いトップの `index.css`・`index.js`・`img/hero-bg.webp`、`assets/vendor/` の aos・glightbox・isotope-layout・purecounter・typed.js・waypoints
   * `llms.txt` の冒頭の説明とトップページの行、`scripts/tests/test_top_page.py`、文書（docs/handover.md・docs/new-site-design.md・docs/notes/ の a11y-manual-check・cloudflare・design・pro-pages・redirects・saikyo-page-design・site-findings・static-generation・top-page）
* 今の cloudflare の `scripts/generate_top_page.py` には、43〜48 行目と 74 行目に「切り替えの指示で〜にする」のコメントの付いた定数がある（`OUTPUT_DIR`・`OUTPUT_NAME`・`ASSET_PREFIX`・`PAGE_URL`・`NOINDEX_TAG`・`BIRTHDAYS_URL`）。cloudflare の側は merge-base の後に TOP-39〜47 で大きく変わっている（このファイルが 437 行、テストが 473 行の差）ので、手本の差分をそのまま当てず、今のコードに合わせて書く
* 今の cloudflare で、上の vendor 6つと `index.css`・`index.js` を参照するのは `index.html` と `index.css` だけ、`img/hero-bg.webp` を参照するのは `index.css` だけ（`git grep` で確かめた。生成物の pro/・live/・title/・log/・houou/・ouka/・saikyo/・jwrc/・wrcr/ は除いて見たので、手順1で全体を確かめ直す）
* `navbar.js` の `/index.html` は 24 行目の `<a class="navbar-brand" href="/index.html">R</a>` の1か所。白いナビのロゴは 174 行目でこの href を写す
* `sitemap-pages.xml` には `https://ryoei.pro/` の行がすでにある
* 今の top/index.html に「はじめての方へ」の入口は無い。この指示でも足さない（決定のとおり、公開の後）
* 楽天のクレジットは、リンクの外に読み上げ用の span がある（`<a …>Supported by Rakuten Developers</a><span class="visually-hidden">…</span>`。SRV のチャットの確かめ。場所は要確認）
* 小さい直しの出どころ（mj-logs の `logs/`）
   * CHAT-1208-TOP-44 の `## 経過` の自己レビューの表の「提案」3件: (a) `book_list()` の `warn` を1行ずつ呼ぶので、当たらない登録名の警告が行ごとに「1冊」で出る (b) `redirect_stdout` はプロセス全体の stdout を差し替えるので、将来 stdout に書く warn を渡すと消える（注意点） (c) タイトル・ISBN の欠けた行が前にある場合の検査が無い
   * CHAT-1208-TOP-47 の `## 経過` の自己レビューの表の2回目の「提案」3件: (d) `test_no_next` に「表に出る次回の小見出しが無い」という一般形の検査を戻す (e) 検査の `{**self.plan(...), "kind": "道場部"}` の kind の上書きを消す (f) `generate_top_page.py` の警告の語「道場部ゲストの行(1日前〜8日後)」を、焼く範囲に合わせる
* 公開の日付は 2026-12-09 と書く。マージの日がずれたら、マージの指示で直す
* docs/handover.md は、今の cloudflare の側を土台に、トップの切り替えの記述を当て直す（手本の差分では「最終更新」の #101 の行・2章の系統の行・4章の「新サイトの第一弾」の段落・6章の top-page.md の行の4か所）。SRV のチャットが公開のマージの後に handover.md を書き直すので、ここでは切り替えに要る行だけを直す
* SRV のチャットは、この公開のマージまで `navbar.js`・`assets/nav.js`・`index.html`・`top/`・`scripts/generate_top_page.py` を変えない
* pro/ の個別ページの楽天のクレジットの span は PRP の受け持ちなので、この指示では変えない

手順

1. 着手前の確かめ（食い違えば止まる）
   * #101 が Open で、他のセッションの着手中のコメントが無い。#101 に着手中のコメントを書く
   * `origin/work/1205-top` があり、上の「前提」の手本の差分が出る。「前提」の事実（定数の行・参照元・`navbar.js` の行・`sitemap-pages.xml`）を実物で確かめる。vendor 6つ・`index.css`・`index.js`・`img/hero-bg.webp` の参照元は、生成物も含めてリポジトリ全体で確かめる（docs/logs・docs/decisions は除く）
   * `git branch -r --no-merged origin/cloudflare` の各ブランチが、この指示で変えるファイルの同じ行・関数・節を変えていないか（work/1205-top 自身は除く）
   * docs/new-page-checklist.md「段2 公開する」を読む。`regenerate-page.yml` を作業ブランチの ref・入力 `check`・`target_page: top_page` で手動実行し、生成が止まらないことを確かめる
2. 公開の切り替え（成果物のコミット。小さい直しとは分ける）
   * 「前提」の手本と同じ変更を、今の cloudflare のコードに当てる。ロゴの行き先は `/` にする。「公開していない」「切り替えの指示で」と書いたコメント・docstring も直す
   * `index.html` と `top/birthdays.json` を作り直す。Code の環境に鍵が無ければ、CHAT-1205-TOP-28 と同じく `regenerate-page.yml` を作業ブランチで手動実行して生成のコミットを入れる（やり方は docs/notes/github-actions.md「regenerate-page.yml」）
   * テストを今の形に合わせて直す（手本の `test_top_page.py` の差分と同じ趣旨: noindex が無い、og:url と canonical が `https://ryoei.pro/`、`assets/top.js` の相対パス、`_redirects` の2行、`OUTPUT_OVERRIDES`、ナビの分岐の `/`）。ロゴの行き先 `/` の検査を1本足す
   * `llms.txt` のトップページの行は、今の面（生成したページの見出し）に合わせて書く。`docs/notes/static-generation.md`「ページの一覧」と「3系統」の記述、`docs/notes/redirects.md` の `/top`・`/top/` の行（入れた日は 2026-12-09）、`docs/notes/cloudflare.md`、`docs/notes/top-page.md`、`docs/handover.md`、ほかの文書の古いトップの記述を直す。直す文書は名指しに限らず、旧トップ（iPortfolio・`index.css`・`index.js`・`hero-bg`・「top/（未公開）」）の語で docs 全体（docs/logs・docs/decisions・docs/gsc などの記録を除く）を検索して決める
   * work/1205-top にだけあるログ3本（docs/logs/CHAT-1205-TOP-28.md とその画像のディレクトリ・CHAT-1205-TOP-29.md・CHAT-1206-TOP-38.md）を、この作業ブランチへ写す。CHAT-1206-TOP-38 のログの `## 報告` の状態の末尾に `/ 続き: CHAT-1209-TOP-53` を足す。work/1205-top の docs/decisions/top.md にだけある節（TOP-28・29・38 の決定）を、今の docs/decisions/top.md に足す
3. 小さい直し（切り替えとは別のコミット）
   * 楽天のクレジット: トップのクレジットの読み上げ用の span を `<a>` の中へ入れる（pro/ の生成は変えない。部品を pro/ と共有していて分けられないなら、変えずに報告する）
   * 「前提」の (a)〜(f) を、TOP-44・TOP-47 のログの表を読んでから入れる。(b) は注意点なので、コメントか docs/notes/top-page.md に1行で残す。足した検査は、確かめる対象を外すと落ちることを確かめる
   * 画面の表示は変えない（変わるのは警告の語・テスト・コメント・span の位置だけ）
4. 確かめて止まる
   * `python3 -m unittest discover -s scripts/tests` がすべて通る
   * 差分を新しい文脈のサブエージェントにレビューさせる（docs/notes/self-review.md のとおり。往復は2回まで）。手順3の小さい直しのレビューは1回だけにし、要修正が出たら直さずに止まる
   * ブランチ名の別名 URL のプレビューで、`/`（新しいトップ。noindex が無く canonical が `https://ryoei.pro/`）、`/top`・`/top/`（`/` へ 301）、`/top/birthdays.json`（200）、ほかのページ1つ（ロゴの行き先が `/`）を curl で確かめる。360px・400px・1280px の明暗の画面写真を docs/logs/CHAT-1209-TOP-53/ に置く
   * マージせずに止まる。`## 報告` に、マージで動く自動処理の見込み（push 検知の再生成で変わる範囲）と、マージの日に直す箇所（日付など）があれば書く

止まる条件

* 手順1の確かめが食い違う、#101 が Closed、他のセッションの着手中のコメントがある
* vendor 6つ・`index.css`・`index.js`・`img/hero-bg.webp` に、古い `index.html`・`index.css` のほかの参照元がある（消さずに止まる）
* 未マージの work/ ブランチ（work/1205-top を除く）が、変えるファイルの同じ行・関数・節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
* 差分が、手本の変更・決定（ロゴの `/`・小さい直し）・シートの変化で説明できる範囲を超える。生成物は `index.html`（新しいトップに替わる）・`top/index.html`（消える）・`top/birthdays.json` だけが変わる見込みで、ほかのページの生成物が変わったら、シートの変化で説明できるもののほかは止まる
* 生成した `index.html` の面の並び・中身が、同じ時点の cloudflare の `top/index.html` と、パス（`../` の有無）・noindex・canonical・og:url のほかで違う（シートの変化で説明できる差は除く）
* 画面の表示を変えないと入れられない小さい直しがある（その1件を入れずに報告する。全体は止めない）
* 決定に無い形を選ぶ必要が出た（「はじめての方へ」の入口を足す、面を変える、など）
* 取り込みで文書が衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突は除く）
* `regenerate-page.yml` の手動実行が、今回の変更による理由で失敗した（一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない。無関係な失敗は原因を報告に書いて進めてよい）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり（マージしない）
* 上の「決定」を docs/decisions/top.md に足す（SRV のチャットでの決定は、出どころを書く）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1209-TOP-53.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 0章: ログの「指示」欄の末尾が指示文の最後の行（「この行が指示文の最後の行です。」）と一致することを確かめた
- 着手前の確認: `git log --all --grep CHAT-1209-TOP-53` は0件。work/1209-top は origin/cloudflare（abdbf037aa）へ早送りして使った。冒頭の雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は揃っている
- 手順1の確かめ（前提と一致したもの）
  - #101 は Open。直近のコメントに他セッションの着手中は無い（最後は CHAT-1209-TOP-52 の完了の報告）
  - `origin/work/1205-top`（5bc45ebef7）と merge-base 3b3b33d882 の差分は前提の列挙どおり（42ファイル。ほかに `data/rakuten_books.json` の生成物の差がある）
  - `scripts/generate_top_page.py` の 43〜48 行目（`OUTPUT_DIR`・`OUTPUT_NAME`・`ASSET_PREFIX`・`PAGE_URL`・`NOINDEX_TAG`）と 74 行目（`BIRTHDAYS_URL`）に「切り替えの指示で」のコメント。ただし 74 行目のコメントは「`f"/{BIRTHDAYS_NAME}"` にする」で、前提（`/top/birthdays.json` のまま）と逆。切り替えのときにコメントを直す箇所として扱う予定だった
  - `navbar.js` の 24 行目が `<a class="navbar-brand" href="/index.html">R</a>`、174 行目で `logo.href = brand.getAttribute('href')`
  - `sitemap-pages.xml` の 30 行目に `https://ryoei.pro/`
  - vendor 6つ・`img/hero-bg.webp`・`index.css`・`index.js` の参照元は、生成物を含む全体（docs/logs・docs/decisions を除く）で `index.html` と `index.css` だけ。ほかの一致は `docs/review-followup-instructions.md` の過去の記述1行（参照ではない）と、クラス名 `mj-video-hero-bg`（`img/hero-bg` ではない）だけ
- 手順1の確かめ（止まる条件に当たったもの）: `git branch -r --no-merged origin/cloudflare`（work/1205-top を除く）のうち、この指示で変える箇所と同じ行・関数・節を変えているブランチがある
  - work/1209-bks（CHAT-1209-BKS-08、ログの状態は「対応中」。books/ の廃止）
    - `scripts/generate_top_page.py` の `rakuten_credit()` の return の行（`pro_pages.books_pages.RAKUTEN_CREDIT_HTML` → `other_book.RAKUTEN_CREDIT_HTML`）。手順3の楽天のクレジットの span は同じ関数の同じ行を変える
    - `scripts/tests/test_top_page.py` の `BooksTest` のクレジットの検査の行（402 行目）。span の直しで同じ行を変える
    - `docs/handover.md` の「最終更新」の日付の行と箇条（1行足し・1行消し）。切り替えも同じ節に行を足す
    - `docs/notes/cloudflare.md` の canonical の「付けないページ」（560 行目、noindex の books/）・「付けているページ」（563 行目）。手本は同じ箇条の続きの行（561・564 行目相当）を変える。行は別で、節（箇条）が同じ
  - work/1209-prp-thumb（CHAT-1209-PRP-137）
    - `docs/notes/cloudflare.md` の 573 行目（CSP の `img-src`・`style-src-attr` の行）。手本はこの行から「・glightbox」と typed.js の文を消す。同じ行
  - 同じファイルの別の箇所（止まる条件ではない。記録）
    - work/1209-bks: `scripts/regenerate.py`（`SHARED_GENERATORS` の books の行・`OUTPUT_OVERRIDES` の `books_pages` の行・`FROZEN_FROM_ALL`。`top_page` の行は変えていない）、`_redirects`（`/books` の2行）、`.github/workflows/check-assets.yml`（94 行目の許可の列挙。top/ のコメントの 98 行目付近は変えていない）、`docs/handover.md` の 2章 63 行目・124 行目・6章の books の3行、`docs/notes/static-generation.md`（books/ の行など）、`docs/notes/design.md`、`docs/notes/redirects.md` 15 行目、`docs/notes/pro-pages.md` 54 行目
    - work/1209-lvp: `docs/notes/static-generation.md` 281 行目（calendar/ の行。トップの行の隣）、`docs/notes/pro-pages.md`
    - work/1204-prp-nenpyo・work/1209-aic-reach・work/1209-rsc・work/1103-ryo5: この指示で変える箇所と重ならない
- 止まった。手順1の残り（docs/new-page-checklist.md「段2 公開する」を読む・`regenerate-page.yml` の check の手動実行）と手順2〜4は行っていない。成果物のコミットは無い
- #101 に着手と中断のコメントを書いた

## 報告

- 状態: 中断（止まる条件: 未マージの work/1209-bks・work/1209-prp-thumb が、この指示で変える行・関数・節を変えている） / 続き: CHAT-1209-TOP-54
- ブランチ: work/1209-top
- ログ: https://github.com/retroeater/mj/blob/work/1209-top/docs/logs/CHAT-1209-TOP-53.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1209-top
- 確認用URL: なし
- マージ: 未（成果物なし。ログと決定だけを docs/logs・docs/decisions の追いの push で cloudflare へ入れる）
- issue: #101（Open のまま。着手と中断をコメントした）
- 判断が必要なこと:
  - 重なり（詳細は `## 経過`）: (1) work/1209-bks が `generate_top_page.py` の `rakuten_credit()` の return の行と、そのテストの行を変えている（楽天のクレジットの span の直しと同じ行） (2) work/1209-bks が `docs/handover.md`「最終更新」の箇条と、`docs/notes/cloudflare.md` の canonical の「付けないページ」「付けているページ」の箇条を変えている (3) work/1209-prp-thumb が `docs/notes/cloudflare.md` の CSP の行（「・glightbox」と typed.js の文を消す行）を変えている
  - 進め方の案: (A) work/1209-bks・work/1209-prp-thumb を先に cloudflare へマージしてから、この指示を貼り直す（重なりが消える） (B) 重なる3か所（楽天の span・cloudflare.md の CSP の行・canonical の箇条）をこの指示から外して進め、残りを後の指示に回す（handover の「最終更新」は取り込みのときに両方の行を残して解く） (C) 重なりを承知で全部入れ、後でマージする側が衝突を解く
  - `scripts/generate_top_page.py` 74 行目の `BIRTHDAYS_URL` のコメントは「切り替えの指示で `f"/{BIRTHDAYS_NAME}"` にする」で、指示文の前提（`/top/birthdays.json` のまま）と逆。前提のとおり値は変えずコメントを直す予定（作り直すときもこのまま進めてよいか）
- 未確認の項目: 手順1の docs/new-page-checklist.md「段2 公開する」の読み込みと、`regenerate-page.yml` の check の手動実行（止まったため行っていない）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj ba32b3b8）: https://github.com/retroeater/mj-logs/tree/main/guide/ba32b3b8

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/ba32b3b8/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/ba32b3b8/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/ba32b3b8/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/ba32b3b8/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/ba32b3b8/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/ba32b3b8/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/9133c11b.md
