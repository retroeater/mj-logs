# CHAT-1210-SRV-23

- 着手日時: 2026-12-10
- 対象issue: #734（段3②）
- ブランチ: work/1210-srv
- 着手時HEAD: cb7420441d（origin/cloudflare と同じ）

## 指示

【Claude作成】Claude Code 向け指示：全体の直しの段3②　Bootstrap の CSS（bootstrap.min.css）を全ページから外し、使っている規則を `style.css` へ移す
Chat-Ref: CHAT-1210-SRV-23
マージ: 承認済み（チャットで）
作業ブランチ: クラウドセッションで実行する。work/1210-srv を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）
貼る時機: CHAT-1210-SRV-22 のマージの後（cloudflare に 50307073fd が入っていること）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1210-srv を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1210-srv の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確かめ、一致しなければ作業せず報告する。`git merge-base --is-ancestor 50307073fd origin/cloudflare` が偽なら、何もせず止まる。

## 目的

全体の直し（#734）の段3の2本目。全ページから Bootstrap の CSS を外し、ページが頼っている規則だけを `style.css` へ移す。見た目は変えない。

### 決定（2026-12-10、平野さん）

- この指示のマージは、下の「止まる条件」に当たらなければ承認済みとする（CHAT-1210-SRV-22 と同じ形。撮り比べでノイズのほかの違いが出たら止まる。ほかの問いと分けて伺った）
- 古いナビの片付けはこの指示ではしない（2026-12-10 の決定。docs/decisions/site-review.md の CHAT-1210-SRV-22 の節に記録済み。TOP の系列へは平野さんが伝言を渡す）

### 前提（チャット側。平野さんの決定ではない）

- チャット側の判断: 移す規則は CHAT-1210-SRV-21 のログの表 (b) のもの（Reboot・`:root` の変数〈`--bs-*`〉・`.visually-hidden(-focusable)`・`.navbar` と、古いナビの規則が頼る Bootstrap の規則）。Bootstrap の規則をそのまま写さず、ページが実際に当たっている宣言だけに絞ってよい（絞った結果で撮り比べが変わったら、絞り方を戻す）。移した規則には出どころ（Bootstrap 5.x の Reboot など）とライセンス（MIT）の一行コメントを付ける。ライセンスの表記の要否は「このサイトについて」のクレジットの表との兼ね合いを含めて報告に書く（直さない）
- `--bs-*` の変数を名前ごと残すか、`--mj-*` に替えるかは、置き換えの範囲が `style.css` と生成物の中で閉じるなら替えてよい。ほかの系列の受け持ちのファイル（TOP の `navbar.js`・`assets/nav.js` など）に及ぶなら、`--bs-*` のまま残して報告に書く
- 変えるのは、(1) bootstrap.min.css を読む箇所（生成スクリプト・テンプレート・手書きの HTML。CHAT-1210-SRV-21 の表 (d)）の削除と、それによる全ページの再生成 (2) `style.css` への規則の追加 (3) bootstrap.min.css を名指しするテスト・`_headers`・`.assetsignore`・docs の記述の直し (4) どこからも読まれなくなった `assets/vendor/bootstrap/` の削除（残るものが無いこと、`rh_links.html` の Bootstrap のリンク〈外部の公式サイト〉は別物であることを確かめる）
- ほかの系列の受け持ちのファイルは、読み込みの1行を消すことのほかは変えない。navbar.js の古いナビと `style.css` の古いナビの規則（`.navbar .nav-link`・ドロップダウン・`#searchBoxes` の開閉・`.mj-nav-new` の `--bs-navbar-*`）は残す
- `style.min.css`・`theme-color`・範囲の外に残った古い記述3つは、この指示ではしない（次の指示）
- 全ページの再生成は CLAUDE.md「判断・作業の原則」のとおり。再生成で変わる範囲をログに書く

## 手順

1. CHAT-1210-SRV-21 の表 (b)(d) を今の実物で確かめ直し、食い違いをログに書く。`git branch -r --no-merged origin/cloudflare` の未マージの work/ ブランチで、変えるファイルと重なるものを見る。
2. 外す前に、CHAT-1210-SRV-22 と同じ代表13ページを、同じ幅（390px・1280px）と配色（明・暗）でスクリーンショットに撮り、ブラウザのコンソールのエラーを控える。あわせて、キーボードで Tab を押して最初に出る「本文へ移る」のリンク（`.visually-hidden-focusable`）がフォーカスで見えることを、代表の3ページで撮る。
3. 「前提」の (1)〜(4) を行い、全ページを再生成する。`python3 -m unittest discover -s scripts/tests` を回す。
4. 外した後に、手順2と同じページ・幅・配色・フォーカスで撮り、前後を比べる（CHAT-1210-SRV-22 で分かった live/ のノイズは、同じコードで2回撮って差が同じなら、ノイズとして扱ってよい）。コンソールのエラーを前後で比べる。docs/notes/self-review.md のとおり、差分をサブエージェントに1回レビューさせる（観点: 移し漏れ・ページの見た目が変わる所・受け持ちの外の変更・コメントとライセンスの書き方）。要修正が出たら、直さずに止まる。
5. 確かめる: (a) テストがすべて通る (b) 前後のスクリーンショットで、ノイズのほかに違いが無い（フォーカスの見え方を含む） (c) コンソールに新しいエラーが無い (d) `git grep -n "bootstrap.min.css\|assets/vendor/bootstrap"` が、経緯の記録（docs/decisions・docs/logs・docs/notes の経緯の行）のほかで0件 (e) 差分が「前提」の (1)〜(4) と、再生成の生成物と docs/logs・docs/decisions だけ。すべて満たしたら、docs/decisions/site-review.md に `## 2026-12-10（CHAT-1210-SRV-23）` の節で「決定」を書き、CLAUDE.md「ブランチ運用」の手順で cloudflare へマージする。マージの後に、本番の `/` と `/pro/` で bootstrap.min.css を読んでいないことと、そのファイルが 404 になることを確かめる。

## 止まる条件

- 「指示」欄の末尾がこの指示文の末尾と一致しない。cloudflare に 50307073fd が入っていない
- 手順4のレビューで要修正が出た。手順5の (a)〜(e) のどれかを満たさない
- ほかの系列の受け持ちのファイルを、読み込みの1行を消すほかに変える必要が出た（変えずに止まる）
- 未マージの work/ ブランチが、変える同じ箇所を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く。両方の変更が両立する衝突〈追記どうし・隣り合う行〉は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる）
- 再生成で、Sheets API の 429 などによりページが欠けた
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件

- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（前後のスクリーンショットを比べた結果の表と、`style.css` に足したバイト数・ページあたりの読み込みの減りを含める）
- マージは冒頭の「マージ:」の行のとおり。#734 に段3②の完了をコメントする
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1210-SRV-23.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 0章: 指示欄の末尾が指示文の最後の行と一致。50307073fd は origin/cloudflare の祖先。同じ Chat-Ref のコミットなし。雛形の行の欠けなし。work/1210-srv は origin/cloudflare の祖先だったので `git merge --ff-only origin/cloudflare` で進めた
- 着手中のコメントを #734 に書いた（issuecomment-7578722074）
- 手順1（表 (b)(d) の確かめ直し）:
  - (d): bootstrap.min.css を読むのは `scripts/lib/page.py` の HEAD_TEMPLATE（109行）と `404.html`（10行）だけ（ほかは生成物）。`_headers`・`.assetsignore`・`llms.txt`・`scripts/tests` に名指しなし。食い違いなし
  - 食い違い: 指示文の「`rh_links.html` の Bootstrap のリンク〈外部の公式サイト〉」の `rh_links.html` は今のリポジトリに無い（`git ls-files` に無い）。`getbootstrap.com` を書くのは bootstrap.min.css の先頭のコメントだけだった
  - (b): 描いた後の DOM（代表13ページ×明暗×2幅、`body *` と擬似要素）にある Bootstrap のクラスは `navbar`・`navbar-expand-lg`・`visually-hidden`・`visually-hidden-focusable` の4つだけ。静的にも、配信の HTML の class に Bootstrap のクラスはこの4つのほかに無い（`card`・`row`・`figure` などは JS の変数名・要素名で、クラスではない）。`.h1`〜`.h6`・`.small`・`.mark` のクラスも0件。表と食い違いなし
  - 未マージの work/ ブランチ: `work/1204-prp-nenpyo` が `style.css` の 5506 行目付近（`.mj-pro-timeline` の規則）に追記している。この指示は `style.css` の先頭に足すので同じ箇所ではない（止まる条件の「同じファイルの別の箇所」）。ほかに page.py・404.html・`_headers`・`.assetsignore`・assets/vendor・CLAUDE.md・design.md と重なるものは無い
- 手順2: 代表13ページ×明暗×390/1280 を、画面の高さ（900px）と全体（fullPage）の2通りで撮った。あわせて、各ページの全要素（4,000 個まで）と擬似要素の計算済みスタイル（`getComputedStyle` の全プロパティ）を書き出した（見えない所の違いも拾うため）。同じコードで2回（before・before2）撮り、差は全体の撮影の pro/ayumu.shikata.39（暗 1280、0.001%）と title/（明 390、0.002%）の画素だけ、計算済みスタイルの差は0。フォーカス: index・pro/・houou/（明 1280）で Tab を1回押し、フォーカスが「本文へスキップ」のリンクに来て帯の上に見えることを撮った。コンソールのエラーは外部への要求を止めた `net::ERR_FAILED` だけ
- 手順3（b38b0c374e）: `style.css` の先頭に Bootstrap v5.3.8 から写した規則を足した（9,313 バイト・518 行）。中身:
  - `:root` の変数 18 個（下の規則と `style.css`・ページの JS が `var()` で読む `--bs-*` を、`:root` の定義から芋づるでたどったもの。`--bs-link-color-rgb`・`--bs-body-*`・`--bs-emphasis-color-rgb` など）
  - Reboot の全部（`*`・`body`・見出し・`a`・表・フォームの部品・`[hidden]` など）。代表のページに無い要素（`hr`・`code`・`dl` など）もほかのページにありうるので、要素の規則は絞らなかった。クラスの `.h1`〜`.h6`・`.small`・`.mark` は使っていないので外した
  - `.visually-hidden`・`.visually-hidden-focusable` の3規則、`.navbar` の規則（変数と flex の並び）と `@media (min-width: 992px)` の `.navbar-expand-lg`
  - 置き場所は `style.css` の先頭。前は bootstrap.min.css を style.css より先に読んでいたので、詳細度と順番の関係は変わらない。値は写したまま（書式だけ1行1宣言に広げた）
  - 変数の名前は `--bs-*` のまま残した。`style.css` の古いナビの規則（受け持ちは TOP。指示で残すと決まっている）が `--bs-navbar-*`・`--bs-dropdown-*` を置き、`--bs-link-*` の上書きの仕組み（`style.css` 冒頭のリンクの節）も名前に頼るので、`--mj-*` に替えると受け持ちの外の規則に及ぶ
  - 出どころとライセンスのコメント: 塊の頭に `/*!` で Bootstrap の版・著作権の行・MIT の行（bootstrap.min.css の先頭のコメントと同じ3行）、各まとまりの頭に「出どころ: Bootstrap v5.3.8(MIT) の …」の1行
  - `scripts/lib/page.py`・`404.html` から bootstrap.min.css の `<link>` を消し、`assets/vendor/bootstrap/`（css だけが残っていた）を消した。page.py の SKIP_LINK のコメントの「index.html以外はbootstrap.min.cssを読む」を、style.css の先頭の規則を使う旨に直した
  - docs（4abccabd4c）: CLAUDE.md「構成」の「Bootstrap 5.3.8 をローカル配信（assets/vendor）」を「Bootstrap は読まない（使う規則は style.css の先頭へ移した、#734）」に、docs/notes/design.md の本文色の行の「`style.css` に定義なし」を移した変数の場所に直した。CLAUDE.md は 21,541 バイト（上限 25,600）
  - テスト 2989 件 OK。`scripts/check_asset_limits.py` は OK
  - 全ページの再生成: 作業ブランチで regenerate-page.yml（target_page=all）を回した（run 48498611245）

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj cb742044）: https://github.com/retroeater/mj-logs/tree/main/guide/cb742044

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/cb742044/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/cb742044/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/cb742044/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/cb742044/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/cb742044/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/cb742044/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/2abef613.md
